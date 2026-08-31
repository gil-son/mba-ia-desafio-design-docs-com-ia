# ADR-002: Worker em processo separado, lendo a outbox por polling

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:10] e [09:11] por Larissa.

## Contexto

Com o padrão Outbox já decidido para persistir eventos de webhook (ver [ADR-001](./ADR-001-outbox-no-mysql.md)), a discussão avançou para dois pontos: como o worker lê a tabela `webhook_outbox`, e onde esse worker roda ([09:08] Larissa: "Tá decidido então: outbox em MySQL. Próximo ponto: como o worker lê isso?").

Diego propôs polling em loop: a cada 2 segundos, o worker busca os eventos pendentes mais antigos, processa e marca como entregue ([09:09] Diego). Bruno questionou se não seria possível usar um trigger de banco para tornar o processamento mais reativo, evitando a espera do polling ([09:09] Bruno). Diego descartou essa alternativa: o MySQL não tem um mecanismo nativo equivalente ao `NOTIFY`/`LISTEN` do Postgres; um trigger de banco só executa SQL, não notifica um processo externo, e improvisar uma notificação (por exemplo, escrevendo em arquivo ou chamando um endpoint a partir do trigger) foi descrito por Diego como algo que "fica esquisito" ([09:09] Diego). Diego argumentou ainda que o polling de 2 segundos já atende com folga o requisito de latência abaixo de 10 segundos levantado por Marcos em [09:02], e Marcos confirmou que 2 segundos é suficiente ([09:10] Marcos: "2 segundos serve, perfeito.").

Em seguida, Diego levantou um ponto operacional: o worker precisa rodar como processo separado da API, não dentro da mesma instância — caso contrário, um restart da API derrubaria o worker junto ([09:11] Diego). Larissa observou que o projeto já tem um padrão de entry point em `src/server.ts`, e que o worker poderia seguir o mesmo modelo, com uma nova entry point `src/worker.ts` e um script `npm run worker` ([09:11] Larissa). Bruno alertou que essa nova entry point precisaria se conectar ao mesmo banco e usar o mesmo `PrismaClient` (no sentido de mesma configuração/`DATABASE_URL`) ([09:11] Bruno), e Diego confirmou: mesmo banco, mesma stack, mas processo diferente. Bruno reforçou mais adiante, ao discutir reuso de infraestrutura compartilhada, que `PrismaClient` é instanciado por processo — o worker abre sua própria instância, não compartilha a instância em memória usada pela API ([09:30] Bruno).

## Decisão

O processamento da `webhook_outbox` é feito por um worker que:

1. Roda em **loop de polling, verificando eventos pendentes a cada 2 segundos** ([09:09] Diego, fechado em [09:10] Larissa: "Vamos registrar isso como uma decisão. Worker em polling, 2s. A latência mínima vai ser 2 segundos no pior caso. Aceitamos.").
2. Roda como **processo separado da API**, com uma nova entry point `src/worker.ts` (seguindo o padrão já existente em `src/server.ts`) e um script dedicado (`npm run worker` a ser adicionado ao `package.json`) ([09:11] Larissa/Diego).
3. Conecta-se ao **mesmo banco de dados** usado pela API (mesma `DATABASE_URL`), mas instancia sua **própria instância de `PrismaClient`**, já que `PrismaClient` é escopado por processo Node — API e worker não compartilham a instância em memória, apenas o mesmo banco ([09:11] Bruno/Diego, [09:30] Bruno).

O worker herda a limitação de ordering decorrente de rodar como instância única, discutida e registrada em [ADR-001](./ADR-001-outbox-no-mysql.md#consequências).

## Alternativas Consideradas

### Trigger de banco para notificação reativa

Bruno propôs usar um trigger de banco de dados para tornar o processamento mais reativo, evitando a espera inerente ao polling ([09:09] Bruno). Diego descartou essa alternativa: o MySQL não oferece um mecanismo nativo de notificação de processos externos (como o `NOTIFY`/`LISTEN` do Postgres); um trigger de banco só é capaz de executar SQL, não de acionar um processo externo, e contornar essa limitação exigiria uma solução improvisada (por exemplo, escrever em um arquivo ou fazer o trigger chamar um endpoint HTTP), o que Diego classificou como algo "esquisito" de se manter ([09:09] Diego).

**Trade-off do descarte:** um mecanismo reativo reduziria a latência mínima de notificação a praticamente zero, mas exigiria uma solução de integração fora do SQL padrão do MySQL, aumentando a complexidade e a fragilidade da solução sem necessidade real, já que o polling de 2 segundos atende com folga ao requisito de latência de 10 segundos.

## Consequências

### Positivas

- Implementação simples, usando apenas SQL padrão (`SELECT` de eventos pendentes em batch) sem depender de recursos específicos de versão do MySQL ou de infraestrutura adicional.
- Latência de processamento previsível e limitada superiormente pelo intervalo de polling (2 segundos), com folga confortável frente ao requisito de negócio de "abaixo de 10 segundos" ([09:02] Marcos, [09:10] Marcos).
- Isolamento operacional: o worker sobrevive a reinícios da API e vice-versa, pois são processos independentes ([09:11] Diego).
- Reaproveita o padrão de entry point já estabelecido pelo projeto em `src/server.ts`, reduzindo a curva de aprendizado para quem for implementar `src/worker.ts`.

### Negativas

- Latência mínima de 2 segundos é inerente ao modelo de polling — mesmo que um evento entre na outbox imediatamente após uma leitura, ele só será pego no próximo ciclo ([09:10] Larissa: "A latência mínima vai ser 2 segundos no pior caso. Aceitamos.").
- Rodar como processo único introduz a limitação de ordering descrita em [ADR-001](./ADR-001-outbox-no-mysql.md#consequências): a garantia de ordem de entrega por `order_id` depende diretamente de haver apenas um worker ativo.
- Escalar para múltiplos workers em paralelo no futuro exigiria resolver particionamento (por exemplo, por `order_id`) ou lock pessimista — problema explicitamente deixado para o futuro, sem decisão tomada nesta reunião ([09:13] Diego).
- Precisa de operação e monitoramento próprios como processo de longa duração (ex.: reinício automático em caso de crash), à parte do processo da API — ponto não detalhado na reunião.
