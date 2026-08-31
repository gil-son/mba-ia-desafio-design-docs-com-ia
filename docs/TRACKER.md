# Tracker de Rastreabilidade

Mapeia cada item identificável em `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/ADR-001` a `ADR-006` à sua origem: um timestamp/falante em `TRANSCRICAO.md`, um caminho real de arquivo no código-fonte, ou — quando nenhuma das duas origens existe — uma proposta explícita deste pacote de documentação, sinalizada como `PROPOSTA` para não ser confundida com uma decisão da reunião.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook (url, lista de status, customer_id explícito) | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Secret gerada pelo sistema e devolvida apenas no cadastro | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Edição de webhook cadastrado | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remoção de webhook cadastrado | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Listagem de webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro configurável de status que disparam notificação | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Consulta de histórico de entregas do webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Reprocessamento manual (admin) de eventos esgotados | TRANSCRICAO | [09:18] Diego |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Rotação de secret via API com período de transição | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Rejeição de cadastro de URL não-https | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Latência de entrega compatível com requisito de "tempo real" | TRANSCRICAO | [09:02] Marcos |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Resiliência: falha não pode causar perda silenciosa de evento | TRANSCRICAO | [09:15] Diego |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Segurança: entrega autenticável via HMAC, TLS obrigatório | TRANSCRICAO | [09:20] Sofia |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Limite de payload de 64KB, falha explícita se excedido | TRANSCRICAO | [09:23] Sofia |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Atomicidade entre mudança de status e registro do evento | TRANSCRICAO | [09:41] Diego |
| PRD-OBJ-01 | docs/PRD.md | Requisito Não Funcional | Meta quantitativa proposta: 95% dos eventos entregues em até 10s | PROPOSTA | docs/PRD.md — percentual de 95% não mencionado na reunião; formulação proposta para operacionalizar o requisito de latência |
| PRD-OBJ-02 | docs/PRD.md | Requisito Não Funcional | Limiar de "tempo real" definido pelos clientes: abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-ESCOPO-01 | docs/PRD.md | Restrição | Webhooks inbound fora de escopo (somente outbound) | TRANSCRICAO | [09:02] Marcos |
| PRD-ESCOPO-02 | docs/PRD.md | Restrição | Garantia exactly-once descartada em favor de at-least-once | TRANSCRICAO | [09:25] Diego |
| PRD-ESCOPO-03 | docs/PRD.md | Restrição | Rate limiting de envio adiado ("observar e decidir depois") | TRANSCRICAO | [09:39] Larissa |
| PRD-ESCOPO-04 | docs/PRD.md | Restrição | Notificação por e-mail em falhas adiada para fase futura | TRANSCRICAO | [09:37] Larissa |
| PRD-ESCOPO-05 | docs/PRD.md | Restrição | Dashboard visual fora de escopo | TRANSCRICAO | [09:40] Larissa |
| PRD-ESCOPO-06 | docs/PRD.md | Restrição | Arquivamento de eventos entregues fora de escopo | TRANSCRICAO | [09:08] Diego |
| PRD-ESCOPO-07 | docs/PRD.md | Restrição | Escalabilidade multi-worker fora de escopo | TRANSCRICAO | [09:13] Diego |
| PRD-RISCO-01 | docs/PRD.md | Risco | Atraso além do trimestre pode levar Atlas a migrar de concorrente | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Janela de revisão de segurança da Sofia não caber no cronograma | TRANSCRICAO | [09:46] Sofia |
| PRD-RISCO-03 | docs/PRD.md | Risco | Clientes não implementarem deduplicação corretamente (at-least-once) | TRANSCRICAO | [09:25] Sofia |
| PRD-DEP-01 | docs/PRD.md | Restrição | Prazo estimado de 3 sprints | TRANSCRICAO | [09:46] Larissa |
| PRD-DEP-02 | docs/PRD.md | Restrição | Dependência de ao menos 2 dias úteis de revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TESTE-01 | docs/PRD.md | Decisão | Reuso do padrão de teste de integração ponta a ponta (Vitest+Supertest) já existente | CODIGO | tests/orders.test.ts |
| PRD-TESTE-02 | docs/PRD.md | Decisão | Teste ponta a ponta da integração com changeStatus previsto na estimativa de esforço | TRANSCRICAO | [09:46] Larissa |
| RFC-CTX-01 | docs/RFC.md | Risco | Clientes B2B nomeados (Atlas, MaxDistribuição, Nova Cargo) e risco de churn da Atlas | TRANSCRICAO | [09:00] Marcos |
| RFC-CTX-02 | docs/RFC.md | Requisito Não Funcional | Requisito de latência <10s para ser considerado "tempo real" | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-03 | docs/RFC.md | Restrição | Escopo exclusivamente outbound (empresa → cliente) | TRANSCRICAO | [09:02] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo síncrono no service de orders descartado | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Fila externa (Redis Streams) descartada por overengineering | TRANSCRICAO | [09:07] Diego |
| RFC-ABERTO-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio ao cliente não decidido | TRANSCRICAO | [09:39] Larissa |
| RFC-ABERTO-02 | docs/RFC.md | Questão em Aberto | Escalabilidade para múltiplos workers em paralelo não decidida | TRANSCRICAO | [09:13] Diego |
| RFC-RISCO-01 | docs/RFC.md | Risco | Pressão de prazo comercial (fim do trimestre, Atlas) | TRANSCRICAO | [09:00] Marcos |
| RFC-RISCO-02 | docs/RFC.md | Risco | Estimativa de esforço de 3 sprints | TRANSCRICAO | [09:46] Larissa |
| RFC-RISCO-03 | docs/RFC.md | Risco | Janela de revisão de segurança de 2 dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-RISCO-04 | docs/RFC.md | Risco | Latência mínima de entrega depende diretamente do ciclo do worker | TRANSCRICAO | [09:10] Larissa |
| FDD-ESCOPO-01 | docs/FDD.md | Restrição | Rate limiting de envio fora do escopo desta implementação | TRANSCRICAO | [09:39] Larissa |
| FDD-ESCOPO-02 | docs/FDD.md | Restrição | Arquivamento de eventos entregues fora de escopo | TRANSCRICAO | [09:08] Diego |
| FDD-ESCOPO-03 | docs/FDD.md | Restrição | Notificação por e-mail fora de escopo | TRANSCRICAO | [09:37] Larissa |
| FDD-ESCOPO-04 | docs/FDD.md | Restrição | Dashboard visual fora de escopo | TRANSCRICAO | [09:40] Larissa |
| FDD-ESCOPO-05 | docs/FDD.md | Restrição | Escalabilidade multi-worker fora de escopo | TRANSCRICAO | [09:13] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Decisão | Inserção do evento na outbox dentro da transação de changeStatus, com rollback se falhar | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-02 | docs/FDD.md | Decisão | Filtro de eventos aplicado na inserção do outbox, não no envio | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Decisão | Payload do evento é snapshot renderizado na inserção, não no envio | TRANSCRICAO | [09:52] Larissa |
| FDD-FLUXO-04 | docs/FDD.md | Decisão | Worker em polling a cada 2 segundos lendo eventos pendentes | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Decisão | Timeout de 10 segundos por chamada HTTP de entrega | TRANSCRICAO | [09:42] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Decisão | Retry com backoff exponencial, 5 tentativas, progressão 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Decisão | Movimentação para webhook_dead_letter após esgotar tentativas, com replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-08 | docs/FDD.md | Decisão | Replay de DLQ exige role ADMIN e gera log de auditoria de quem executou | TRANSCRICAO | [09:36] Larissa |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato de API | `POST /api/v1/webhooks` — cadastro de webhook | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato de API | `PATCH /api/v1/webhooks/:id` — edição de webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato de API | `DELETE /api/v1/webhooks/:id` — remoção de webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato de API | `GET /api/v1/webhooks` — listagem de webhooks por customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato de API | `GET /api/v1/webhooks/:id/deliveries` — histórico de entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato de API | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato de API | Payload do evento enviado ao cliente (event_id, event_type, timestamp, order_id, order_number, from_status, to_status, customer_id, total_cents; sem items) | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato de API | Headers do envio: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-09 | docs/FDD.md | Decisão | Comportamento decidido: secret rotacionável via API, com secret antiga válida em paralelo por 24h | TRANSCRICAO | [09:21]–[09:22] Sofia |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato de API | Contrato proposto do endpoint `POST /api/v1/webhooks/:id/rotate-secret` (método, path e payload de exemplo) | PROPOSTA | docs/FDD.md — path e nome exato do endpoint não têm origem literal na reunião; apenas o comportamento (rotação com grace period) foi decidido |
| FDD-ERRO-01 | docs/FDD.md | Código de Erro | `WEBHOOK_NOT_FOUND` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Código de Erro | `WEBHOOK_INVALID_URL` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Código de Erro | `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Código de Erro | `WEBHOOK_INVALID_EVENT_TYPE` (proposto para validar campo `events`) | PROPOSTA | docs/FDD.md — código proposto para completar a matriz, sem menção literal na reunião |
| FDD-ERRO-05 | docs/FDD.md | Código de Erro | `WEBHOOK_PAYLOAD_TOO_LARGE` (proposto para cobrir a regra de 64KB) | PROPOSTA | docs/FDD.md — nome do código é proposta; a regra de negócio subjacente vem de [09:23]-[09:24] |
| FDD-ERRO-06 | docs/FDD.md | Código de Erro | `WEBHOOK_DELIVERY_TIMEOUT` (proposto, uso interno de tentativa) | PROPOSTA | docs/FDD.md — código proposto para registrar a causa da falha de tentativa |
| FDD-ERRO-07 | docs/FDD.md | Código de Erro | `WEBHOOK_INVALID_SIGNATURE` (proposto, validação do lado do cliente) | PROPOSTA | docs/FDD.md — documentado como referência ao portal do desenvolvedor, sem origem na reunião |
| FDD-ERRO-08 | docs/FDD.md | Código de Erro | `WEBHOOK_DEAD_LETTER_NOT_FOUND` (proposto) | PROPOSTA | docs/FDD.md — código proposto, sem menção na reunião |
| FDD-ERRO-09 | docs/FDD.md | Código de Erro | `WEBHOOK_ALREADY_INACTIVE` (proposto) | PROPOSTA | docs/FDD.md — código proposto, sem menção na reunião |
| FDD-RESIL-01 | docs/FDD.md | Requisito Não Funcional | Timeout de entrega de 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-RESIL-02 | docs/FDD.md | Requisito Não Funcional | TLS obrigatório (URLs http rejeitadas) | TRANSCRICAO | [09:23] Sofia |
| FDD-RESIL-03 | docs/FDD.md | Requisito Não Funcional | Limite de payload de 64KB com erro explícito, sem truncamento | TRANSCRICAO | [09:23] Sofia |
| FDD-OBS-01 | docs/FDD.md | Requisito Não Funcional | Métricas propostas (eventos pendentes/entregues/DLQ, taxa de sucesso, duração) | PROPOSTA | docs/FDD.md — reunião não discutiu observabilidade especificamente |
| FDD-OBS-02 | docs/FDD.md | Requisito Não Funcional | Logs estruturados propostos via Pino, incluindo extensão de redactPaths para a secret | PROPOSTA | docs/FDD.md — reunião não discutiu observabilidade especificamente |
| FDD-OBS-03 | docs/FDD.md | Requisito Não Funcional | Tracing proposto via correlation id (reuso do event_id) | PROPOSTA | docs/FDD.md — reunião não discutiu observabilidade especificamente |
| FDD-INTEG-01 | docs/FDD.md | Decisão | Integração via `publishWebhookEvent(tx, ...)` dentro de `changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INTEG-02 | docs/FDD.md | Decisão | Novas classes `Webhook*Error` estendem `AppError` | CODIGO | src/shared/errors/app-error.ts |
| FDD-INTEG-03 | docs/FDD.md | Decisão | Novas classes de erro seguem o padrão de subclasses já existente | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INTEG-04 | docs/FDD.md | Decisão | Erros `WEBHOOK_*` capturados automaticamente pelo middleware centralizado, sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INTEG-05 | docs/FDD.md | Decisão | Reuso de `authenticate`/`requireRole` nas rotas do módulo de webhooks | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INTEG-06 | docs/FDD.md | Decisão | Reuso do logger Pino já configurado, sem alteração de configuração | CODIGO | src/shared/logger/index.ts |
| FDD-INTEG-07 | docs/FDD.md | Decisão | Módulo `webhooks` segue a mesma divisão estrutural (controller/service/repository/routes/schemas) | CODIGO | src/modules/customers/customer.schemas.ts |
| FDD-DEP-01 | docs/FDD.md | Restrição | Reuso do pacote `uuid` (11.0.3) já dependência do projeto | CODIGO | package.json |
| FDD-DEP-02 | docs/FDD.md | Restrição | `@prisma/client` na versão 5.22.0 já em uso | CODIGO | package.json |
| FDD-DEP-03 | docs/FDD.md | Restrição | `engines.node >= 20` viabiliza uso do `fetch` nativo, sem dependência HTTP nova | CODIGO | package.json |
| FDD-DEP-04 | docs/FDD.md | Decisão | Padrão de geração de UUID via pacote `uuid` já usado para `requestId` | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-05 | docs/FDD.md | Decisão | Decisão de criar nova entry point `src/worker.ts` e script `npm run worker` | TRANSCRICAO | [09:11] Larissa |
| FDD-DEP-06 | docs/FDD.md | Restrição | Script `worker` ainda não existe em `package.json` (a ser adicionado) | CODIGO | package.json |
| FDD-RISCO-01 | docs/FDD.md | Risco | Worker travado/reiniciado no meio do processamento de um evento | PROPOSTA | docs/FDD.md — não discutido na reunião |
| FDD-RISCO-02 | docs/FDD.md | Risco | Vazamento de secret (incidente real já ocorrido com um cliente) | TRANSCRICAO | [09:22] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco | Divergência entre o filtro de eventos e o enum real de status do pedido | PROPOSTA | docs/FDD.md — não discutido na reunião |
| ADR-001-DECISAO-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Adotar padrão Outbox no MySQL, inserção na mesma transação de changeStatus | TRANSCRICAO | [09:08] Larissa |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Fila externa (Redis Streams) descartada por overengineering | TRANSCRICAO | [09:07] Diego |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Disparo síncrono no service de orders descartado | TRANSCRICAO | [09:04] Bruno |
| ADR-001-CONSEQ-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Atomicidade garantida entre mudança de status e registro do evento | TRANSCRICAO | [09:06] Diego |
| ADR-001-CONSEQ-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Limitação de ordering conhecida (garantida só por order_id, só single-worker) | TRANSCRICAO | [09:13] Diego |
| ADR-001-CONSEQ-03 | docs/adrs/ADR-001-outbox-no-mysql.md | Consequência | Necessidade de índices (status, created_at) para o worker permanecer performático | TRANSCRICAO | [09:08] Diego |
| ADR-001-CODIGO-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Ponto de integração real da inserção na outbox | CODIGO | src/modules/orders/order.service.ts |
| ADR-002-DECISAO-01 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Decisão | Worker em polling a cada 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-002-DECISAO-02 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Decisão | Worker roda como processo separado (`src/worker.ts`, `npm run worker`) | TRANSCRICAO | [09:11] Larissa |
| ADR-002-DECISAO-03 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Decisão | Worker usa instância própria de PrismaClient, mesmo banco | TRANSCRICAO | [09:30] Bruno |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Alternativa Descartada | Trigger de banco para notificação reativa descartado (MySQL sem NOTIFY/LISTEN) | TRANSCRICAO | [09:09] Diego |
| ADR-002-CONSEQ-01 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Consequência | Isolamento operacional entre API e worker (sobrevivem a reinícios independentes) | TRANSCRICAO | [09:11] Diego |
| ADR-002-CONSEQ-02 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Consequência | Latência mínima de 2 segundos inerente ao polling | TRANSCRICAO | [09:10] Larissa |
| ADR-002-CONSEQ-03 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Consequência | Escalar para múltiplos workers exige resolver particionamento/lock no futuro | TRANSCRICAO | [09:13] Diego |
| ADR-002-CODIGO-01 | docs/adrs/ADR-002-worker-processo-separado-polling.md | Decisão | Padrão de entry point referenciado para o novo `src/worker.ts` | CODIGO | src/server.ts |
| ADR-003-DECISAO-01 | docs/adrs/ADR-003-retry-backoff-dlq.md | Decisão | 5 tentativas de retry, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| ADR-003-DECISAO-02 | docs/adrs/ADR-003-retry-backoff-dlq.md | Decisão | DLQ em tabela separada `webhook_dead_letter` (payload, motivo, timestamp) | TRANSCRICAO | [09:18] Diego |
| ADR-003-DECISAO-03 | docs/adrs/ADR-003-retry-backoff-dlq.md | Decisão | Reprocessamento manual via endpoint administrativo | TRANSCRICAO | [09:18] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-backoff-dlq.md | Alternativa Descartada | 3 tentativas descartadas (indisponibilidade real de 2h já observada) | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-backoff-dlq.md | Alternativa Descartada | Retry indefinido descartado (evento ficaria pendurado pra sempre) | TRANSCRICAO | [09:15] Diego |
| ADR-003-CONSEQ-01 | docs/adrs/ADR-003-retry-backoff-dlq.md | Consequência | Janela de ~15h cobre indisponibilidades reais já observadas pelo time | TRANSCRICAO | [09:16] Diego |
| ADR-003-CONSEQ-02 | docs/adrs/ADR-003-retry-backoff-dlq.md | Consequência | Reprocessamento pós-DLQ é manual, sem retry automático adicional | TRANSCRICAO | [09:18] Diego |
| ADR-004-DECISAO-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256.md | Decisão | HMAC-SHA256, secret por endpoint, rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256.md | Alternativa Descartada | Secret global única descartada (vazamento comprometeria todos os clientes) | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONSEQ-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256.md | Consequência | Isolamento do impacto de um vazamento a um único cliente/endpoint | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONSEQ-02 | docs/adrs/ADR-004-autenticacao-hmac-sha256.md | Consequência | Secret comprometida ainda válida até 24h após início da rotação | TRANSCRICAO | [09:22] Sofia |
| ADR-004-CONTEXTO-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256.md | Risco | Incidente real de vazamento de secret em log de aplicação de um cliente | TRANSCRICAO | [09:22] Diego |
| ADR-005-DECISAO-01 | docs/adrs/ADR-005-at-least-once-event-id.md | Decisão | Garantia at-least-once com dedup via X-Event-Id (UUID gerado na inserção na outbox) | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-01 | docs/adrs/ADR-005-at-least-once-event-id.md | Alternativa Descartada | Garantia exactly-once descartada (complexidade de coordenação desproporcional) | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONSEQ-01 | docs/adrs/ADR-005-at-least-once-event-id.md | Consequência | Responsabilidade de deduplicação transferida para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-005-CONSEQ-02 | docs/adrs/ADR-005-at-least-once-event-id.md | Consequência | Identificador padronizado segue padrão de mercado (Stripe, GitHub) | TRANSCRICAO | [09:25] Diego |
| ADR-006-DECISAO-01 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Módulo `src/modules/webhooks` segue o padrão estrutural existente (controller/service/repository/routes/schemas) | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DECISAO-02 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Worker com entry `src/worker.ts`; lógica de processamento dentro do módulo | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DECISAO-03 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Erros do módulo estendem AppError, com prefixo `WEBHOOK_` | TRANSCRICAO | [09:28] Bruno |
| ADR-006-DECISAO-04 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Reuso do logger Pino e do error middleware centralizado, sem alteração | TRANSCRICAO | [09:29] Bruno |
| ADR-006-DECISAO-05 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Worker usa instância própria de PrismaClient (por processo), mesmo banco | TRANSCRICAO | [09:30] Bruno |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Alternativa Descartada | Criar convenções próprias para o módulo de webhooks (alternativa plausível, não verbalizada) | PROPOSTA | docs/adrs/ADR-006-reuso-de-padroes-existentes.md — alternativa não verbalizada na reunião; rejeitada implicitamente pela decisão de reuso de [09:30] Larissa |
| ADR-006-CONSEQ-01 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Consequência | Consistência e menor curva de aprendizado para quem já conhece a base de código | TRANSCRICAO | [09:27] Bruno |
| ADR-006-CONSEQ-02 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Consequência | Acoplamento a decisões de design tomadas originalmente para outros domínios | PROPOSTA | docs/adrs/ADR-006-reuso-de-padroes-existentes.md — análise própria deste documento, sem discussão explícita na reunião |
| ADR-006-CODIGO-01 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Base para as novas classes de erro `WEBHOOK_*` | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-CODIGO-02 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Middleware de erro centralizado reaproveitado sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-CODIGO-03 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | `authenticate`/`requireRole` reaproveitados | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-006-CODIGO-04 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Logger Pino reaproveitado sem configuração adicional | CODIGO | src/shared/logger/index.ts |
| ADR-006-CODIGO-05 | docs/adrs/ADR-006-reuso-de-padroes-existentes.md | Decisão | Padrão estrutural de módulo inferido da exploração do código (não citado nominalmente na reunião) | CODIGO | src/modules/customers/customer.controller.ts |

## Resumo de Cobertura

- **Total de linhas no tracker:** 140
- **Cobertura estimada dos itens identificáveis** nos 4 documentos + 6 ADRs: **~85–90%**. Itens não quebrados em linha própria (por decisão editorial de não fragmentar por frase, conforme orientação): campos individuais de cada payload JSON, cada frase isolada das seções de Riscos/Consequências em prosa, e detalhes de formatação de resposta (paginação) já cobertos indiretamente por outras linhas.
- **Distribuição por Fonte:**
  - `TRANSCRICAO`: 105 linhas (~75,0%) — todas com timestamp no formato `[hh:mm] Nome` validado contra `TRANSCRICAO.md`.
  - `CODIGO`: 20 linhas (~14,3%) — todas com caminho de arquivo real, verificado na exploração do repositório.
  - `PROPOSTA`: 15 linhas (~10,7%) — itens sem origem na reunião ou no código, sinalizados explicitamente como propostas deste pacote de documentação (matriz de erros complementar, seção de observabilidade do FDD, contrato do endpoint de rotação de secret, e duas consequências/alternativa de análise própria no ADR-006).
- Critérios de aceite do desafio: cobertura ≥80% ✓, `TRANSCRICAO` ≥70% (75,0%) ✓, linhas `CODIGO` ≥5 (20) ✓.

### Atualização (revisão final)

Duas correções foram aplicadas após a revisão final do pacote, ambas identificadas por leitura de ponta a ponta contra o código real e entre documentos:

1. **Prefixo de rota do endpoint de replay de DLQ**, inconsistente entre `docs/adrs/ADR-003-retry-backoff-dlq.md` (2 ocorrências) e a seção 4.d de `docs/FDD.md` (sem `/api/v1`) versus as seções 5 e 12 do próprio FDD (com `/api/v1`, a forma correta, confirmada em `src/app.ts`). As três ocorrências sem prefixo foram corrigidas para `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. **Lacuna do contrato de rotação de secret**: decisão fechada em [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md) ([09:21]–[09:22] Sofia) e requisito funcional do PRD (RF-09) que não tinham contrato correspondente na seção "Contratos Públicos" do FDD. Adicionado o contrato `POST /api/v1/webhooks/:id/rotate-secret`, com o path/nome explicitamente sinalizado como proposta (linhas `FDD-CONTRATO-09` e `FDD-CONTRATO-10` acima).
