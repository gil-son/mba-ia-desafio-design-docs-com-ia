# Sistema de Webhooks de Notificação de Pedidos — Design Docs

Este repositório documenta a produção, com IA como ferramenta principal, do pacote de design docs de uma nova feature (Sistema de Webhooks de Notificação de Pedidos) para um Order Management System já em produção. O enunciado completo do desafio original está preservado em [`docs/ENUNCIADO-ORIGINAL.md`](./docs/ENUNCIADO-ORIGINAL.md).

## Sobre o desafio

O desafio consiste em transformar a transcrição de uma reunião técnica (`TRANSCRICAO.md`) — na qual Tech Lead, PM, dois engenheiros e uma engenheira de segurança já fecharam as decisões de arquitetura para um sistema de webhooks outbound — em um pacote completo de design docs: PRD, RFC, FDD, ADRs e um Tracker de rastreabilidade, sem alterar uma linha do código da aplicação existente (`src/`, `prisma/`, `tests/`).

A regra central do processo, que orientou toda a produção descrita abaixo, é que nenhuma afirmação registrada em qualquer documento pode existir sem uma origem identificável: um timestamp e falante em `TRANSCRICAO.md`, ou um caminho real de arquivo no código-fonte. Onde nenhuma das duas origens existia — e o documento precisava, ainda assim, preencher uma lacuna de especificação (por exemplo, parte da matriz de erros ou a seção de observabilidade do FDD) — a lacuna foi assumida explicitamente como proposta própria, não disfarçada de decisão da reunião.

## Ferramentas de IA utilizadas

- **Claude Code**: geração dos documentos propriamente dita, executada localmente com acesso direto ao repositório (código-fonte, `prisma/schema.prisma`, `tests/`) e à transcrição completa. Cada ADR, o RFC, o FDD, o PRD e o Tracker foram produzidos aqui, documento por documento (ou ADR por ADR), sempre com um prompt dirigido citando timestamps e caminhos de arquivo específicos.
- **Claude.ai**: planejamento da estratégia de execução antes de abrir o Claude Code, e revisão crítica de cada documento já gerado — comparando timestamps e caminhos de arquivo citados contra a transcrição e o código reais antes de aprovar a etapa seguinte.

## Workflow adotado

O trabalho seguiu a ordem definida em `PLANO-EXECUCAO.md`: **ADRs → RFC → FDD → PRD → Tracker → README**. Essa ordem não é arbitrária — cada documento consome o anterior: os ADRs formam o "esqueleto" das decisões fechadas; o RFC consolida esse esqueleto em uma proposta de arquitetura concisa; o FDD detalha a implementação em cima da proposta já revisada; o PRD, por operar em nível mais alto (produto/negócio), vira essencialmente uma consolidação depois que RFC, FDD e ADRs já existem; o Tracker varre tudo isso ao final para garantir a rastreabilidade; e o README fecha o processo, documentado com clareza porque já está completo.

Dentro de cada etapa, a interação com a IA seguiu um padrão de **um item por vez**: cada ADR foi pedido individualmente (nunca "gere os 6 ADRs"), com o contexto da decisão específica (recorte de timestamps) informado explicitamente no prompt. Documentos maiores (RFC, FDD, PRD) foram pedidos como um todo, mas com requisitos não-negociáveis explicitados no prompt (seções obrigatórias, mínimos de itens, o que não repetir de outro documento). Depois de cada geração, o documento foi revisado contra a transcrição e o código antes de seguir para a etapa seguinte — em pelo menos dois pontos do processo, essa revisão levou a correções pontuais antes de aprovar (ver "Iterações e ajustes").

### Fluxo de branches Git

Cada documento (ou grupo de documentos, no caso dos ADRs) foi produzido em uma feature branch própria a partir de `develop`, seguindo o padrão:

```
feature/adrs    → 6 commits (um por ADR) → merge --no-ff em develop
feature/rfc     → merge --no-ff em develop
feature/fdd     → merge --no-ff em develop
feature/prd     → merge --no-ff em develop
feature/tracker → merge --no-ff em develop
feature/readme  → merge --no-ff em develop
```

Cada merge para `develop` preserva um commit de merge explícito (histórico de `git log --graph` mostra `Merge branch 'feature/adrs' into develop`, `Merge branch 'feature/rfc' into develop`, e assim por diante), o que deixa visível no histórico onde cada documento foi integrado. O merge final de `develop` para `main` é feito depois que todo o pacote — incluindo este README — está revisado e completo, fechando o processo de produção.

## Prompts customizados

Dois exemplos reais usados durante a produção (adaptados dos prompts sugeridos em `PLANO-EXECUCAO.md` para o contexto específico de cada etapa):

**Prompt #1 — calibração inicial de sessão** (usado no Claude Code antes de gerar qualquer documento, para fixar a regra de rastreabilidade e o ritmo de trabalho):

```
Leia estes dois arquivos deste repositório:

README.md — contém o enunciado completo do desafio: cenário, requisitos de cada documento
(PRD, RFC, FDD, ADRs, Tracker, README) e os critérios de aceite que serão usados pra avaliar
a entrega. É a fonte de verdade sobre O QUE precisa ser produzido.
PLANO-EXECUCAO.md — é o meu plano de trabalho: define a ordem de execução (ADRs → RFC → FDD
→ PRD → Tracker → README), o fluxo de branches Git, e um checklist + prompt sugerido para cada
etapa. É a fonte de verdade sobre COMO e EM QUE ORDEM vamos trabalhar.

REGRA MAIS IMPORTANTE DESTE PROJETO: toda informação registrada em qualquer documento deve ser
rastreável à transcrição, em TRANSCRICAO.md (com timestamp e falante), ou ao código-fonte
(com caminho de arquivo real). É proibido inventar requisitos, decisões, restrições ou detalhes
técnicos. Se você não conseguir apontar a origem exata de uma afirmação, não escreva essa
afirmação — sinalize como incerta.

IMPORTANTE SOBRE RITMO: mesmo tendo lido o plano inteiro em PLANO-EXECUCAO.md, NÃO gere nenhum
documento além do que eu pedir explicitamente a cada mensagem.

RESTRIÇÃO ABSOLUTA: não altere nenhum arquivo em src/, prisma/ ou tests/. A entrega é puramente
documental, dentro de docs/.
```

**Prompt #2 — geração de um ADR individual** (exemplo real usado para o ADR-001, com o recorte exato de timestamps e a restrição sobre nomes de tabela não confirmados):

```
Com base em TRANSCRICAO.md, produza o arquivo docs/adrs/ADR-001-outbox-no-mysql.md no formato MADR.

Contexto da decisão: entre [09:06] e [09:08], Diego propõe e Larissa fecha o uso do padrão Outbox
no MySQL para persistir eventos de webhook, em vez de fila externa (Redis Streams foi cogitado e
descartado em [09:06]-[09:07] por overengineering frente ao tamanho do time).

Seções obrigatórias: Status, Contexto, Decisão, Alternativas Consideradas (inclua a fila externa
descartada, com o motivo real do descarte), Consequências (positivas e negativas — inclua a
limitação de ordering discutida em [09:12]-[09:13] como consequência negativa conhecida).

Referencie o método changeStatus em src/modules/orders/order.service.ts como o ponto de integração
onde a inserção no outbox vai ocorrer (dentro da mesma transação, [09:40]-[09:41]).

Não invente nome de tabela para configuração de webhook nem para histórico de deliveries — apenas
webhook_outbox e webhook_dead_letter têm origem confirmada na transcrição ([09:06], [09:18]).
```

O mesmo padrão do Prompt #2 — um ADR por vez, com o recorte de timestamps já delimitado e uma restrição explícita contra invenção de detalhes não confirmados — foi repetido para os ADR-002 a ADR-006, trocando apenas o recorte da decisão e as restrições específicas de cada uma.

## Iterações e ajustes

Três ajustes concretos feitos durante a produção, identificados por verificação direcionada contra o código real (não por acaso):

1. **Inconsistência de citação de linha no FDD.** O método `changeStatus` em `src/modules/orders/order.service.ts` foi citado com três ranges de linha diferentes ao longo do FDD: duas ocorrências corretas ("linhas 126–179") e uma incorreta ("linhas 131–178", na seção de Fluxos Detalhados — na verdade o range do corpo interno da transação, não do método completo). Uma verificação linha a linha contra o arquivo real confirmou o range correto e localizou exatamente onde estava a divergência. A correção foi feita com um prompt cirúrgico, trocando apenas a citação errada, sem regenerar o documento inteiro.
2. **Lacuna de verificação identificada tardiamente entre PRD e Tracker.** A seção de Estratégia de Testes do PRD citava arquivos e ferramentas específicas (`tests/orders.test.ts`, uso de Vitest e Supertest) que foram commitadas sem uma checagem prévia contra o código. A lacuna só ficou visível quando o Tracker foi gerado e tratou essa informação como `CODIGO` confirmado sem verificação real correspondente. Foi necessária uma verificação retroativa — que confirmou toda a informação como correta — e o processo de revisão foi ajustado para exigir essa checagem sempre **antes** do commit do documento, não depois.
3. **Evolução do critério de origem não identificada no Tracker.** O plano original (`PLANO-EXECUCAO.md`, Etapa 5) previa marcar itens sem origem clara como `"ORIGEM NÃO IDENTIFICADA"`. Durante a produção, esse critério foi refinado para uma categoria `PROPOSTA`, sempre acompanhada de uma justificativa textual explícita de por que aquele item não tem origem na transcrição nem no código — por exemplo, os códigos de erro complementares da matriz `WEBHOOK_*` e a seção de observabilidade do FDD, pontos que a reunião não chegou a discutir. Essa mudança deixa claro que a ausência de origem, nesses casos, não é uma falha do processo — é uma lacuna de especificação preenchida conscientemente pela documentação, e sinalizada como tal.

## Rastreabilidade: o papel do Tracker

`docs/TRACKER.md` é o mecanismo central contra alucinação de IA neste processo. Toda linha do tracker classifica a origem de um item registrado em algum dos outros documentos em uma de três categorias:

- **`TRANSCRICAO`**: o item tem um timestamp e falante identificáveis em `TRANSCRICAO.md`, copiados no formato `[hh:mm] Nome`.
- **`CODIGO`**: o item corresponde a um caminho de arquivo real no repositório, verificado por leitura direta do código (não assumido).
- **`PROPOSTA`**: o item não tem origem nem na transcrição nem no código — é uma lacuna de especificação preenchida pela documentação (matriz de erros complementar, seção de observabilidade, ou uma consequência/alternativa de análise própria em algum ADR), sempre com uma justificativa explícita de por que a lacuna existe.

Como descrito em "Iterações e ajustes" (item 3), a categoria `PROPOSTA` é uma evolução do critério original do plano de trabalho, que previa apenas `"ORIGEM NÃO IDENTIFICADA"`. Sempre que uma verificação contra o código real (como as descritas no item 1 e 2 acima) confirmava ou corrigia uma afirmação, o Tracker era o primeiro lugar consultado para saber quais outros documentos citavam a mesma informação e precisavam de atenção.

## Como navegar a entrega

Ordem sugerida de leitura, do mais alto nível ao mais detalhado:

1. [`docs/PRD.md`](./docs/PRD.md) — por que a feature existe, para quem, e o que precisa ser entregue (nível de produto).
2. [`docs/RFC.md`](./docs/RFC.md) — a proposta técnica de arquitetura, alternativas descartadas e questões em aberto.
3. [`docs/adrs/`](./docs/adrs/) — as 6 decisões arquiteturais isoladas (`ADR-001` a `ADR-006`), cada uma com contexto, alternativas e consequências.
4. [`docs/FDD.md`](./docs/FDD.md) — a especificação de implementação: fluxos, contratos de API, matriz de erros e a seção "Integração com o sistema existente".
5. [`docs/TRACKER.md`](./docs/TRACKER.md) — a tabela de rastreabilidade cruzando cada item dos documentos acima com sua origem real.

Arquivos de apoio ao processo, não à feature em si:

- [`PLANO-EXECUCAO.md`](./PLANO-EXECUCAO.md) — o plano de trabalho seguido, com o checklist e os prompts sugeridos por etapa.
- [`TRANSCRICAO.md`](./TRANSCRICAO.md) — a fonte primária de todas as decisões e requisitos (não alterada).
- [`docs/ENUNCIADO-ORIGINAL.md`](./docs/ENUNCIADO-ORIGINAL.md) — o enunciado original deste desafio, preservado na íntegra.

`src/`, `prisma/` e `tests/` contêm a aplicação existente, usada apenas como contexto e referência — nenhum arquivo nesses diretórios foi alterado durante a produção deste pacote de documentação.
