# ADR-003: Retry com backoff exponencial e Dead Letter Queue

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:17] e [09:19] por Larissa.

## Contexto

Com o worker processando a `webhook_outbox` por polling (ver [ADR-002](./ADR-002-worker-processo-separado-polling.md)), Larissa levantou a questão do que fazer quando o cliente que deveria receber o webhook está offline ou indisponível ([09:14] Larissa: "Vamos pra retry. Se o cliente tá offline, o que a gente faz?").

Diego propôs backoff exponencial: tentar novamente após um intervalo, aumentando esse intervalo a cada nova falha, até um teto de tentativas — esgotado o teto, o evento é considerado falha permanente ([09:15] Diego). Bruno perguntou quantas tentativas seriam feitas; Diego sugeriu 5, citando que retry indefinido com backoff traria o risco de um evento "ficar pendurado pra sempre" caso o cliente tenha desaparecido definitivamente, e que 5 tentativas já cobrem uma janela de até 12–24 horas ([09:15] Diego).

Bruno contrapôs sugerindo 3 tentativas, argumentando que seria mais agressivo ([09:16] Bruno). Diego descartou essa sugestão citando um caso real: um cliente já teve indisponibilidade de duas horas durante uma manutenção planejada, e com apenas 3 tentativas em uma janela de 30 minutos o webhook teria sido descartado antes do cliente voltar ao ar ([09:16] Diego). Larissa fechou em 5 tentativas ([09:16] Larissa: "Cinco fica bom.") e perguntou a progressão do backoff. Diego propôs 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas — um total de aproximadamente 15 horas entre a primeira falha e a última tentativa ([09:17] Diego). Marcos considerou aceitável: se um cliente ficar fora do ar por 15 horas, ele já está com um problema sério do lado dele ([09:17] Marcos). Larissa fechou a decisão: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h." ([09:17] Larissa).

Na sequência, Larissa perguntou o que acontece com o evento após esgotar as tentativas: uma tabela separada, ou marcar como "failed" na própria outbox? ([09:17] Larissa). Diego propôs uma tabela separada, `webhook_dead_letter`, armazenando a payload, o motivo da falha e o timestamp — argumentando que isso mantém a leitura da outbox principal mais limpa e serve como evidência para debug e reprocessamento ([09:18] Diego). Bruno concordou e perguntou quem reprocessa esses eventos e se existe um endpoint para isso ([09:18] Bruno). Diego propôs reprocessamento manual via endpoint administrativo, `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego). Larissa registrou a decisão ([09:19] Larissa: "Anota também. Endpoint admin pra replay manual de DLQ.").

## Decisão

A entrega de eventos de webhook segue a seguinte estratégia de retry e falha permanente:

1. **Backoff exponencial com teto de 5 tentativas**, na progressão: 1 minuto, 5 minutos, 30 minutos, 2 horas, 12 horas — totalizando aproximadamente 15 horas entre a primeira falha e a última tentativa ([09:17] Diego/Larissa).
2. Esgotadas as 5 tentativas, o evento é movido para uma **tabela separada `webhook_dead_letter`**, contendo a payload do evento, o motivo da falha e o timestamp ([09:18] Diego).
3. O reprocessamento de eventos na DLQ é **manual**, via endpoint administrativo `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na `webhook_outbox` como pendente ([09:18] Diego).

Restrições de autorização e auditoria sobre esse endpoint (exigência de role ADMIN e registro de quem executou o replay) foram decididas em discussão posterior ([09:35]–[09:36]) e não fazem parte desta decisão — ver documentação de segurança/autorização correspondente.

## Alternativas Consideradas

### 3 tentativas de retry

Bruno propôs um número mais agressivo de tentativas, 3 em vez de 5 ([09:16] Bruno). Diego descartou essa alternativa citando um incidente real: um cliente já teve indisponibilidade de duas horas durante uma manutenção planejada, e um esquema de 3 tentativas concentradas em uma janela de apenas 30 minutos teria descartado o evento como falha permanente muito antes do cliente voltar a responder ([09:16] Diego).

**Trade-off do descarte:** 3 tentativas liberariam recursos do worker mais rapidamente e reduziriam o tempo em que eventos problemáticos ficam pendentes na outbox, mas ao custo de descartar prematuramente eventos de clientes com indisponibilidades legítimas e temporárias, gerando perda de notificações que poderiam ter sido entregues com mais paciência.

### Retry indefinido com backoff

Diego mencionou que "algumas pessoas defendem retry indefinido com backoff" como alternativa a um teto fixo de tentativas ([09:15] Diego), mas descartou essa abordagem pelo risco de um evento "ficar pendurado pra sempre" caso o cliente tenha desaparecido definitivamente (por exemplo, encerrado a integração sem descadastrar o webhook) ([09:15] Diego).

**Trade-off do descarte:** retry indefinido maximizaria a chance de entrega eventual para qualquer cliente que volte a ficar disponível, mas manteria recursos do worker e da outbox ocupados indefinidamente com eventos que talvez nunca sejam entregues, sem um mecanismo natural de detecção de falha permanente.

## Consequências

### Positivas

- A janela de aproximadamente 15 horas entre a primeira falha e a última tentativa cobre casos reais de indisponibilidade prolongada já observados pelo time (ex.: manutenção planejada de 2 horas), reduzindo a chance de descartar eventos que ainda poderiam ser entregues ([09:16] Diego).
- A separação da DLQ em tabela própria (`webhook_dead_letter`) mantém a tabela `webhook_outbox` mais limpa para o worker, já que eventos definitivamente falhos saem do fluxo de polling ([09:18] Diego).
- A DLQ funciona como evidência para debug: payload, motivo da falha e timestamp ficam disponíveis para investigação posterior ([09:18] Diego).
- O reprocessamento manual via endpoint administrativo dá controle explícito sobre quando um evento falho é reintroduzido no fluxo, evitando reenvios automáticos indesejados após um cliente já ter sido classificado como offline.

### Negativas

- Um evento com falha permanente pode levar até ~15 horas para ser efetivamente movido para a DLQ, período em que ele permanece ocupando a `webhook_outbox` e sendo retentado.
- O reprocessamento de eventos na DLQ é manual — não existe, pela decisão desta reunião, nenhum mecanismo automático de nova tentativa após o evento cair na DLQ; alguém precisa identificar o problema e acionar o endpoint de replay.
- Clientes com indisponibilidade superior a 15 horas terão seus eventos definitivamente movidos para a DLQ, exigindo intervenção manual para reentrega, mesmo que o cliente volte ao ar depois desse prazo.
