# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Redator técnico do processo de documentação (com base na reunião técnica registrada em `TRANSCRICAO.md`) |
| Status | Em revisão |
| Data da reunião de definição | Quinta-feira, 09:00 (ver `TRANSCRICAO.md`) |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |

## Resumo Executivo (TL;DR)

Propomos um sistema de webhooks outbound para notificar clientes B2B em tempo real quando o status de um pedido muda, eliminando a necessidade de polling em `GET /orders`. A entrega é assíncrona via padrão **Outbox no MySQL**, processada por um **worker em processo separado, em polling de 2 segundos**, com **retry exponencial (5 tentativas) e DLQ** para falhas persistentes. Cada entrega é autenticada por **HMAC-SHA256 com secret por endpoint** e identificada por um **`event_id` único**, sob garantia **at-least-once**. O módulo novo (`src/modules/webhooks`) reaproveita integralmente os padrões já estabelecidos no projeto (erros, logger, middlewares, estrutura de módulo). As seis decisões centrais estão detalhadas em ADRs individuais, referenciados na seção "Decisões relacionadas".

## Contexto e Problema

Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — formalizaram um pedido para serem notificados em tempo real quando o status de seus pedidos muda na plataforma. Hoje eles fazem polling manual em `GET /orders`, o que Marcos descreveu como uma integração "lenta e cara" para eles ([09:00] Marcos). A Atlas sinalizou risco de migrar para um concorrente caso a entrega não ocorra até o fim do trimestre ([09:00] Marcos).

O requisito de latência é concreto: qualquer notificação entregue em menos de 10 segundos é considerada "tempo real" pelos clientes; o requisito central é não deixar o cliente dependente de atualização manual ([09:02] Marcos).

O escopo é exclusivamente **outbound**: a plataforma envia eventos para os clientes; os clientes não enviam nada para a plataforma ([09:02]–[09:03] Sofia/Marcos).

## Proposta Técnica

A proposta combina seis decisões arquiteturais, cada uma detalhada em um ADR próprio:

- **Persistência assíncrona via Outbox no MySQL**: a mudança de status do pedido, dentro da mesma transação que já atualiza `orders` e `order_status_history`, insere um evento na tabela `webhook_outbox`. Isso garante atomicidade entre a mudança de estado do pedido e o registro do evento a ser notificado, sem exigir infraestrutura de fila externa ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
- **Worker dedicado em polling**: um processo separado da API (`src/worker.ts`), lendo a outbox a cada 2 segundos e disparando as entregas HTTP de forma assíncrona, desacoplando a disponibilidade de clientes externos da operação crítica de pedidos ([ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md)).
- **Retry com backoff exponencial e Dead Letter Queue**: até 5 tentativas de entrega (1m/5m/30m/2h/12h); eventos que esgotam as tentativas são movidos para uma tabela `webhook_dead_letter`, com reprocessamento manual via endpoint administrativo ([ADR-003](./adrs/ADR-003-retry-backoff-dlq.md)).
- **Autenticação HMAC-SHA256 com secret por endpoint**: cada endpoint de webhook cadastrado tem sua própria secret, rotacionável via API com grace period de 24h, garantindo que o cliente possa validar a origem e a integridade do payload ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)).
- **Garantia at-least-once com deduplicação por `event_id`**: cada evento recebe um identificador único gerado na inserção na outbox; a deduplicação de eventuais reentregas é responsabilidade do cliente ([ADR-005](./adrs/ADR-005-at-least-once-event-id.md)).
- **Reuso dos padrões já existentes no projeto**: o módulo `src/modules/webhooks` segue a mesma estrutura (controller/service/repository/routes/schemas) dos demais domínios, reaproveitando `AppError`, o error middleware centralizado, o logger Pino e os middlewares de autenticação/autorização já existentes ([ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes.md)).

O detalhamento de contratos de API, formato de payload, matriz de erros e fluxos passo a passo de implementação fica reservado ao FDD da feature, ainda a ser produzido.

## Alternativas Consideradas

### Disparo síncrono no service de orders

Considerada como primeira opção na reunião ([09:03] Larissa), foi descartada porque acoplar uma chamada HTTP à transação de `changeStatus` faria com que a latência ou indisponibilidade de um cliente externo travasse a mudança de status de outros pedidos, sem uma estratégia sensata de rollback para uma falha de rede ([09:04] Bruno). **Trade-off do descarte:** menor complexidade de implementação, ao custo de acoplar a disponibilidade de terceiros a uma operação de negócio crítica. Detalhado em [ADR-001](./adrs/ADR-001-outbox-no-mysql.md).

### Fila externa (Redis Streams ou equivalente)

Proposta por Larissa como alternativa ao outbox ([09:07] Larissa), foi descartada por Diego por representar overengineering para o tamanho atual do time: subir e operar um novo componente de infraestrutura não se justifica quando o MySQL já existente resolve o problema ([09:07] Diego). **Trade-off do descarte:** maior throughput e desacoplamento potencial, ao custo de operar infraestrutura adicional sem necessidade real demonstrada. Detalhado em [ADR-001](./adrs/ADR-001-outbox-no-mysql.md).

## Questões em Aberto

- **Rate limiting de envio ao cliente**: se um cliente tiver muitos pedidos mudando de status em um curto intervalo, a plataforma pode gerar um volume alto de chamadas HTTP concorrentes para o mesmo destino. Diego levantou o ponto, mas o grupo decidiu não tratá-lo nesta fase — a decisão registrada foi "observar e decidir depois" ([09:38]–[09:39] Diego/Larissa).
- **Escalabilidade para múltiplos workers em paralelo**: a arquitetura atual assume um único worker processando a outbox. Uma eventual necessidade de escalar horizontalmente exigiria resolver particionamento (por exemplo, por `order_id`) ou lock pessimista, mas isso foi explicitamente classificado como "problema do futuro, não agora" ([09:13] Diego).

## Impacto e Riscos

- **Prazo comercial**: a Atlas sinalizou risco de migração para um concorrente caso a entrega não ocorra até o fim do trimestre ([09:00] Marcos), o que coloca pressão de cronograma sobre a feature.
- **Estimativa de esforço**: Larissa estimou 3 sprints de trabalho, incluindo modelagem de outbox/DLQ, worker e retry, CRUD de configuração e deliveries, integração no `order.service` e testes ponta a ponta, HMAC e validações — com a revisão de segurança da Sofia incluída no fim do ciclo ([09:45]–[09:47] Larissa/Sofia).
- **Dependência de revisão de segurança**: Sofia solicitou reservar pelo menos dois dias úteis dedicados à revisão do código de segurança (HMAC e geração de secret) antes do deploy ([09:46] Sofia). Não cumprir essa janela é um risco direto ao cronograma comprometido com a Atlas.
- **Risco de latência mínima**: a garantia de entrega depende de um worker em polling de 2 segundos; qualquer degradação nesse processo (ex.: acúmulo de eventos pendentes) impacta diretamente o requisito de "tempo real" percebido pelos clientes ([ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md)).

## Decisões Relacionadas

- [ADR-001 — Padrão Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado, polling](./adrs/ADR-002-worker-processo-separado-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](./adrs/ADR-003-retry-backoff-dlq.md)
- [ADR-004 — Autenticação HMAC-SHA256 com secret rotacionável por endpoint](./adrs/ADR-004-autenticacao-hmac-sha256.md)
- [ADR-005 — Garantia at-least-once com deduplicação via X-Event-Id](./adrs/ADR-005-at-least-once-event-id.md)
- [ADR-006 — Reuso dos padrões estruturais e de erro já existentes no projeto](./adrs/ADR-006-reuso-de-padroes-existentes.md)
