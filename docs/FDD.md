# FDD: Sistema de Webhooks de Notificação de Pedidos

> Documento de especificação de implementação. Complementa [`docs/RFC.md`](./RFC.md) (proposta e decisão) e os ADRs em [`docs/adrs/`](./adrs/) (justificativa de cada decisão isolada). Este documento não repete o "por quê" já registrado nesses documentos — apenas referencia — e foca no "como construir".

## 1. Contexto e Motivação Técnica

A motivação de negócio e a proposta de arquitetura estão detalhadas no [RFC](./RFC.md): clientes B2B precisam de notificação em menos de 10 segundos quando o status de um pedido muda, e a solução escolhida combina outbox transacional, worker dedicado, retry/DLQ, HMAC e garantia at-least-once ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md) a [ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes.md)).

Do ponto de vista técnico, o desafio central é que o único ponto do sistema onde uma mudança de status de pedido é conhecida com certeza é dentro da transação de `changeStatus` em `src/modules/orders/order.service.ts` (linhas 126–179). Este documento detalha exatamente como essa transação passa a alimentar o pipeline de webhooks sem comprometer sua atomicidade existente, e como o restante do pipeline (worker, retry, DLQ, entrega HTTP) processa esses eventos até a entrega final ao cliente.

## 2. Objetivos Técnicos

- Garantir que todo evento de mudança de status elegível seja persistido de forma atômica junto com a própria mudança de status, sem exceção ([09:40]–[09:41] Bruno/Diego).
- Entregar eventos ao cliente com latência mínima compatível com o requisito de negócio de <10s ([09:02] Marcos), respeitando o ciclo de polling de 2s do worker ([ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md)).
- Garantir autenticidade e integridade de cada entrega via HMAC-SHA256 ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)).
- Garantir que falhas de entrega sejam retentadas de forma previsível e, ao se esgotarem, fiquem auditáveis e reprocessáveis manualmente ([ADR-003](./adrs/ADR-003-retry-backoff-dlq.md)).
- Implementar o módulo novo (`src/modules/webhooks`) sem introduzir nenhum padrão de código, erro ou infraestrutura divergente do restante do projeto ([ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes.md)).

## 3. Escopo e Exclusões

Fora do escopo desta implementação, por decisão explícita da reunião:

- **Rate limiting de envio ao cliente**: nenhum mecanismo de limitação de taxa de disparo por cliente/endpoint será implementado nesta fase. O time decidiu observar o comportamento em produção antes de decidir se é necessário ([09:38]–[09:39] Diego/Larissa).
- **Arquivamento de eventos entregues na outbox**: não há, nesta implementação, nenhuma rotina de arquivamento ou purga de linhas com status "entregue" na `webhook_outbox` após 30 dias ou qualquer outro prazo. Foi mencionado como necessidade futura, mas está fora do escopo desta feature ([09:08] Diego).
- **Notificação por e-mail em falhas repetidas**: não há envio de e-mail ao cliente quando um webhook falha repetidamente (por exemplo, 3 falhas seguidas). Foi explicitamente adiado para uma fase futura, após medição de impacto ([09:37]–[09:38] Larissa/Marcos).
- **Dashboard visual**: não há interface visual para o cliente acompanhar seus webhooks. A feature expõe exclusivamente endpoints de API; um painel visual seria um projeto separado do time de frontend ([09:39]–[09:40] Larissa).
- **Escalabilidade multi-worker**: esta implementação assume um único processo worker ativo. Particionamento ou lock pessimista para múltiplos workers em paralelo não fazem parte do escopo ([09:13] Diego).

## 4. Fluxos Detalhados

### 4.a Criação do evento na outbox

Ocorre inteiramente dentro da transação já existente no método `changeStatus` de `src/modules/orders/order.service.ts` (linhas 126–179):

1. A transação lê o pedido, valida a transição de status (`canTransition`, em `src/modules/orders/order.status.ts`) e executa débito/reposição de estoque conforme já implementado.
2. Antes do commit, o service consulta os webhooks ativos cadastrados para o `customerId` do pedido cujo filtro de eventos inclui o `toStatus` da transição atual. **O filtro é aplicado nesta etapa (na inserção), não no momento do envio** — se nenhum webhook do cliente estiver interessado no novo status, nenhuma linha é inserida na outbox, economizando espaço na tabela ([09:33]–[09:34] Bruno/Diego).
3. Para cada webhook interessado, uma linha é inserida em `webhook_outbox` contendo, no mínimo: um `id` UUID (seguindo o padrão de identificadores do projeto — todas as entidades usam UUID, [09:51] Larissa), o `webhookId` de destino, o status `PENDING`, e o **payload já renderizado (snapshot)** — não apenas uma referência ao `orderId` a ser resolvida depois. Isso garante que o evento reflita o estado do pedido no momento exato da mudança de status, mesmo que o pedido seja alterado novamente depois ([09:52] Larissa/Diego/Bruno).
4. Se a inserção na outbox falhar por qualquer motivo, toda a transação sofre rollback — a mudança de status não é persistida sem o evento correspondente ([09:41] Diego: "Se ficar fora da transação, perde a garantia toda.").

Essa lógica é encapsulada em uma função proposta na reunião, `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o `Prisma.TransactionClient` (`tx`) já aberto pela transação de `changeStatus` — uma função pura, sem precisar receber um repository inteiro injetado ([09:41] Bruno/Diego).

### 4.b Processamento pelo worker

1. O processo `src/worker.ts` inicia em paralelo à API, abrindo sua própria instância de `PrismaClient` apontando para a mesma `DATABASE_URL` ([ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md)).
2. A cada **2 segundos**, o worker consulta a `webhook_outbox` pelos eventos com status `PENDING` mais antigos (ordenados por `created_at`), em lotes pequenos ([09:08]–[09:09] Diego).
3. Para cada evento do lote, o worker monta a requisição HTTP (payload + headers, ver seção 5) e a envia para a `url` cadastrada no webhook de destino, com **timeout de 10 segundos** — se o cliente não responder dentro desse prazo, a chamada é tratada como falha e o evento segue para retry ([09:42] Diego/Sofia).
4. Em caso de resposta HTTP de sucesso (2xx), o evento é marcado como `DELIVERED` na outbox.
5. Em caso de timeout, erro de rede ou resposta não-2xx, o evento é marcado para retry (seção 4.c).

### 4.c Retry com backoff exponencial

Detalhado em [ADR-003](./adrs/ADR-003-retry-backoff-dlq.md). Em caso de falha de entrega:

1. O número de tentativas já realizadas é incrementado no registro do evento.
2. O evento permanece `PENDING`, mas com um campo de "próxima tentativa não antes de" (`nextAttemptAt`) calculado pela progressão: **1 minuto** após a 1ª falha, **5 minutos** após a 2ª, **30 minutos** após a 3ª, **2 horas** após a 4ª, **12 horas** após a 5ª ([09:17] Diego). O worker só considera o evento elegível para nova tentativa quando `nextAttemptAt` já tiver passado.
3. Após a 5ª tentativa falhar, o evento não é mais retentado automaticamente — segue para o fluxo de DLQ (4.d).

### 4.d Dead Letter Queue e replay manual

1. Esgotadas as 5 tentativas, o evento é movido da `webhook_outbox` para a tabela `webhook_dead_letter`, junto com a payload, o motivo da última falha e o timestamp ([09:18] Diego).
2. O reprocessamento é **manual**, via `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (contrato detalhado na seção 5). Este endpoint:
   - Exige que o usuário autenticado tenha **role `ADMIN`**, reaproveitando o middleware `requireRole` já existente em `src/middlewares/auth.middleware.ts` ([09:35]–[09:36] Sofia/Larissa).
   - **Registra em log de auditoria quem executou o replay** (id/email do usuário autenticado, id do evento, timestamp), usando o logger Pino já existente, sem necessidade de infraestrutura de auditoria nova ([09:36] Sofia).
   - Ao ser acionado, recoloca o evento na `webhook_outbox` com status `PENDING` e contador de tentativas zerado, permitindo que o worker o processe novamente no próximo ciclo de polling.

## 5. Contratos Públicos

Todos os endpoints abaixo são montados sob o prefixo já existente `/api/v1` (`src/app.ts`, linha 67), autenticados via o middleware `authenticate` (`src/middlewares/auth.middleware.ts`), seguindo o padrão dos demais módulos (ex.: `src/modules/customers/customer.routes.ts`).

> Os nomes exatos de campos JSON (camelCase) e o uso do formato de resposta paginado (`paginated()`, em `src/shared/http/response.ts`) para listagens são propostas de implementação alinhadas ao padrão já existente no código — não foram literalmente especificados na reunião.

### `POST /api/v1/webhooks`

Cadastra um novo webhook para um customer. Endpoint autenticado normal (qualquer role), `customerId` vem do corpo da requisição, não do JWT ([09:32]–[09:33] Bruno/Larissa). A secret é gerada pelo servidor e devolvida apenas nesta resposta ([09:31] Marcos).

Request:
```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://client.example.com/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response `201 Created`:
```json
{
  "id": "b6e1a2d4-9d3a-4b8e-8f2a-1e6c2f9a7c11",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://client.example.com/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "secret": "whsec_9f1c3a2b7e4d4a3aa2b1c9d8e7f6a5b4",
  "active": true,
  "createdAt": "2026-08-31T14:02:00.000Z"
}
```

Erros possíveis: `400 WEBHOOK_INVALID_URL` (URL não é https, [09:23] Sofia), `400 VALIDATION_ERROR` (payload inválido, tratado pelo middleware `validate` existente).

### `PATCH /api/v1/webhooks/:id`

Edita um webhook existente ([09:33] Bruno). Campos parciais (mesmo padrão de `updateCustomerSchema`, em `src/modules/customers/customer.schemas.ts`, que usa `.partial()` sobre o schema de criação).

Request:
```json
{
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

Response `200 OK`:
```json
{
  "id": "b6e1a2d4-9d3a-4b8e-8f2a-1e6c2f9a7c11",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "url": "https://client.example.com/webhooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "updatedAt": "2026-08-31T15:10:00.000Z"
}
```

A secret **não** é retornada nesta resposta (proposta de implementação — evitar reexposição de segredo fora do momento de criação/rotação; não discutido explicitamente na reunião).

Erros possíveis: `404 WEBHOOK_NOT_FOUND` ([09:28] Bruno), `400 WEBHOOK_INVALID_URL`, `400 VALIDATION_ERROR`.

### `POST /api/v1/webhooks/:id/rotate-secret`

> **Path e nome exato deste endpoint não têm origem literal na reunião.** Apenas o comportamento foi decidido — rotação de secret via API, com a secret antiga permanecendo válida em paralelo por 24 horas ([09:21]–[09:22] Sofia, [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)) — o método HTTP e o path abaixo são uma **proposta deste documento**, seguindo a convenção REST já usada nos demais endpoints deste módulo.

Gera uma nova secret para o webhook. A secret anterior permanece válida em paralelo por 24 horas a partir deste momento, dando tempo para o cliente migrar seus sistemas ([09:21]–[09:22] Sofia); passado esse prazo, apenas a nova secret é aceita nas validações de `X-Signature`.

Request: sem corpo.
```
POST /api/v1/webhooks/b6e1a2d4-9d3a-4b8e-8f2a-1e6c2f9a7c11/rotate-secret
```

Response `200 OK`:
```json
{
  "id": "b6e1a2d4-9d3a-4b8e-8f2a-1e6c2f9a7c11",
  "secret": "whsec_3d7f2a1b9c8e4d6a5b0c1d2e3f4a5b6c",
  "previousSecretValidUntil": "2026-09-01T14:02:00.000Z",
  "rotatedAt": "2026-08-31T14:02:00.000Z"
}
```

Erros possíveis: `404 WEBHOOK_NOT_FOUND`. Nenhum código de erro novo é necessário na matriz da seção 6 — `WEBHOOK_NOT_FOUND` já cobre o único caso de falha previsto para esta operação.

### `DELETE /api/v1/webhooks/:id`

Remove um webhook ([09:33] Bruno).

Response: `204 No Content`.

Erros possíveis: `404 WEBHOOK_NOT_FOUND`.

### `GET /api/v1/webhooks`

Lista os webhooks de um customer ([09:33] Bruno). `customerId` como query param, seguindo o padrão de filtros já usado em `listOrdersQuerySchema` (`src/modules/orders/order.schemas.ts`).

Request: `GET /api/v1/webhooks?customerId=3fa85f64-5717-4562-b3fc-2c963f66afa6&page=1&pageSize=20`

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "b6e1a2d4-9d3a-4b8e-8f2a-1e6c2f9a7c11",
      "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "url": "https://client.example.com/webhooks/orders",
      "events": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-08-31T14:02:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

### `GET /api/v1/webhooks/:id/deliveries`

Histórico de entregas de um webhook — sucesso/falha, payload, response, tempo de resposta ([09:34]–[09:35] Marcos/Larissa). Retorna, por padrão, as últimas 100 entregas, refletindo o volume mencionado na reunião ([09:34] Marcos).

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "d41d8cd9-8f00-4b3f-9d6f-2e1c8a3b7f00",
      "eventId": "0e8f1b2a-6c3d-4a9e-8b7f-1d2c3e4f5a6b",
      "attemptNumber": 2,
      "status": "FAILED",
      "httpStatusCode": 503,
      "responseBody": "Service Unavailable",
      "durationMs": 9820,
      "attemptedAt": "2026-08-31T14:06:00.000Z"
    },
    {
      "id": "a3e2f1d0-4b5c-6d7e-8f9a-0b1c2d3e4f5a",
      "eventId": "0e8f1b2a-6c3d-4a9e-8b7f-1d2c3e4f5a6b",
      "attemptNumber": 3,
      "status": "DELIVERED",
      "httpStatusCode": 200,
      "responseBody": "OK",
      "durationMs": 340,
      "attemptedAt": "2026-08-31T14:11:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

Erros possíveis: `404 WEBHOOK_NOT_FOUND`.

### `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

Reprocessa manualmente um evento da DLQ ([09:18]–[09:19] Diego/Larissa). Exige role `ADMIN` ([09:35]–[09:36] Sofia/Larissa).

Response `200 OK`:
```json
{
  "deadLetterId": "6f5e4d3c-2b1a-4f6e-9d8c-7b6a5f4e3d2c",
  "requeuedEventId": "9c8b7a6f-5e4d-3c2b-1a09-8f7e6d5c4b3a",
  "status": "PENDING",
  "replayedBy": "1d2c3b4a-5e6f-7a8b-9c0d-1e2f3a4b5c6d",
  "replayedAt": "2026-08-31T16:00:00.000Z"
}
```

Erros possíveis: `403 FORBIDDEN` (reaproveitado de `src/shared/errors/http-errors.ts`, quando role ≠ ADMIN), `404 WEBHOOK_DEAD_LETTER_NOT_FOUND`.

### Payload do evento entregue ao cliente

Enviado pelo worker no corpo de cada chamada HTTP para a `url` do webhook. Não inclui os itens do pedido — o cliente busca detalhes via `GET /orders/:id` se precisar ([09:43]–[09:44] Diego):

```json
{
  "event_id": "0e8f1b2a-6c3d-4a9e-8b7f-1d2c3e4f5a6b",
  "event_type": "order.status_changed",
  "timestamp": "2026-08-31T14:05:00.000Z",
  "order_id": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
  "order_number": "ORD-000123",
  "from_status": "PAID",
  "to_status": "SHIPPED",
  "customer_id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "total_cents": 15900
}
```

Headers enviados junto ([09:44]–[09:45] Diego/Sofia):

| Header | Conteúdo |
| --- | --- |
| `X-Event-Id` | UUID único do evento (mesmo `event_id` do payload) |
| `X-Signature` | HMAC-SHA256 do corpo, usando a secret do endpoint ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)) |
| `X-Timestamp` | Timestamp do envio, para o cliente detectar replay attack |
| `X-Webhook-Id` | Id do cadastro de webhook que originou o envio, útil para clientes com múltiplos webhooks |
| `Content-Type` | `application/json` |

## 6. Matriz de Erros (`WEBHOOK_*`)

Códigos com origem direta na transcrição, citados por Bruno como exemplos do padrão a seguir ([09:28] Bruno): `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`. A reunião não esgotou a lista de erros necessária para cobrir todos os fluxos — os demais códigos abaixo são **propostas deste documento** para completar a cobertura, sinalizadas na coluna Origem.

| Código | HTTP Status | Descrição | Origem |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook não encontrado para o `id` informado | Transcrição [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL cadastrada não é `https` ou é malformada | Transcrição [09:28] Bruno (código) + [09:23] Sofia (regra https) |
| `WEBHOOK_SECRET_REQUIRED` | 400 | Operação exige secret e ela não foi informada/gerada | Transcrição [09:28] Bruno |
| `WEBHOOK_INVALID_EVENT_TYPE` | 400 | Um dos status informados na lista de eventos não é um `OrderStatus` válido | Proposta (para validar o campo `events` contra `src/modules/orders/order.status.ts`) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 400 | Payload do evento excede 64KB no momento do envio | Proposta, cobrindo decisão de [09:23]–[09:24] Sofia/Diego/Larissa |
| `WEBHOOK_DELIVERY_TIMEOUT` | — (interno, não retornado ao cliente do CRUD) | Chamada HTTP ao endpoint do cliente excedeu 10s | Proposta, cobrindo [09:42] Diego — usado internamente no registro de tentativa, não como resposta HTTP de um endpoint da nossa API |
| `WEBHOOK_INVALID_SIGNATURE` | — (validação do lado do cliente) | Assinatura HMAC não corresponde ao payload recebido | Proposta — documentado aqui como referência para o portal do desenvolvedor ([09:26] Marcos), pois é validado pelo cliente, não pela nossa API |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Id de DLQ informado no replay não existe | Proposta |
| `WEBHOOK_ALREADY_INACTIVE` | 409 | Tentativa de desativar um webhook já inativo (se a operação for feita via campo dedicado, e não via PATCH genérico) | Proposta |

## 7. Estratégias de Resiliência

- **Timeout de entrega**: 10 segundos por chamada HTTP do worker ao endpoint do cliente; excedido esse prazo, a tentativa é tratada como falha ([09:42] Diego).
- **Retry com backoff exponencial**: 5 tentativas, progressão 1m/5m/30m/2h/12h ([ADR-003](./adrs/ADR-003-retry-backoff-dlq.md)).
- **Fallback para DLQ**: esgotadas as tentativas, o evento não é descartado — fica retido em `webhook_dead_letter` para reprocessamento manual ([09:18] Diego).
- **TLS obrigatório**: URLs de webhook devem ser `https`; URLs `http` são rejeitadas na validação de schema (Zod), retornando `WEBHOOK_INVALID_URL` ([09:23] Sofia).
- **Limite de tamanho de payload**: 64KB. Se o payload renderizado exceder esse limite, o envio falha explicitamente (`WEBHOOK_PAYLOAD_TOO_LARGE`) em vez de ser truncado ([09:23]–[09:24] Sofia/Diego/Larissa).

## 8. Observabilidade

> **Esta seção é uma proposta técnica deste documento.** A reunião não discutiu observabilidade especificamente — nenhuma métrica, log estruturado específico ou estratégia de tracing para o módulo de webhooks foi mencionada na transcrição. As sugestões abaixo aplicam a infraestrutura de logging já existente no projeto (`src/shared/logger/index.ts`, Pino) a este novo módulo, por analogia ao reuso decidido em [ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes.md).

**Métricas propostas:**
- Contagem de eventos na `webhook_outbox` por status (`PENDING`, `DELIVERED`) — para detectar acúmulo.
- Contagem de eventos em `webhook_dead_letter` — para detectar picos de falha permanente.
- Taxa de sucesso de entrega (entregas com sucesso / total de tentativas) por webhook/cliente.
- Duração da chamada HTTP de entrega (histograma), para acompanhar o comportamento frente ao timeout de 10s.

**Logs propostos (via logger Pino existente):**
- Log estruturado a cada tentativa de entrega (sucesso ou falha), incluindo `eventId`, `webhookId`, `attemptNumber`, `httpStatusCode`, `durationMs` — seguindo o padrão de logs estruturados já usado em `src/middlewares/error.middleware.ts` e `src/shared/logger/index.ts`.
- Log de auditoria específico para o endpoint de replay de DLQ, com o id do usuário ADMIN que executou a ação ([09:36] Sofia).
- Atenção: a lista de `redactPaths` em `src/shared/logger/index.ts` deveria ser estendida para incluir o campo de secret do webhook, evitando que a secret apareça em logs de erro ou debug — reforçado pelo incidente real de vazamento de secret em log citado por Diego em [09:22].

**Tracing proposto:**
- Nenhum mecanismo de tracing distribuído existe hoje no projeto. Caso a organização já utilize alguma solução (não identificada na exploração do código-fonte), propõe-se propagar um identificador de correlação entre a criação do evento na outbox e o processamento pelo worker (por exemplo, reutilizando o próprio `event_id` como correlation id nos logs de ambos os processos).

## 9. Dependências e Compatibilidade

- **Geração de UUID**: o projeto já depende do pacote `uuid` (`package.json`, dependência `"uuid": "11.0.3"`), atualmente usado em `src/middlewares/request-logger.middleware.ts` para gerar `requestId`. O mesmo pacote pode ser reaproveitado para gerar `event_id` e demais identificadores do módulo de webhooks, mantendo consistência com o padrão de UUID já adotado ([09:51] Larissa).
- **HMAC-SHA256**: pode ser implementado com o módulo nativo `crypto` do Node.js — nenhuma dependência nova é necessária.
- **Chamadas HTTP do worker**: o `package.json` declara `"engines": { "node": ">=20" }`, versão que já inclui a API `fetch` global nativa — não é necessário adicionar uma biblioteca HTTP cliente nova para o worker.
- **Banco de dados**: nenhuma dependência nova; usa o MySQL e o `@prisma/client` (5.22.0) já configurados em `prisma/schema.prisma`. Serão necessárias novas migrations Prisma para as tabelas de configuração de webhook, `webhook_outbox` e `webhook_dead_letter`.
- **Nova entry point de processo**: será necessário adicionar um script `worker` ao `package.json` (hoje contém apenas `dev`, `build`, `start`, `db:*`, `test*`, `lint`, `format`), análogo ao script `dev`/`start` já existentes para `src/server.ts` ([09:11] Larissa).

## 10. Critérios de Aceite Técnicos

- Uma mudança de status de pedido que corresponda a um filtro de evento de um webhook ativo resulta em exatamente uma linha inserida em `webhook_outbox`, dentro da mesma transação de `changeStatus`, com o payload já renderizado.
- Uma falha ao inserir na outbox durante `changeStatus` provoca rollback completo da transação (mudança de status não persiste sem o evento correspondente).
- O worker processa eventos pendentes em ciclos de no máximo 2 segundos e aplica timeout de 10s em cada chamada HTTP.
- Uma entrega falha é retentada conforme a progressão 1m/5m/30m/2h/12h, e movida para `webhook_dead_letter` somente após a 5ª tentativa falhar.
- O endpoint de replay de DLQ rejeita, com `403 FORBIDDEN`, qualquer usuário sem role `ADMIN`, e registra em log quem executou o replay.
- Toda entrega ao cliente inclui os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`, com `X-Signature` calculado corretamente sobre o corpo enviado.
- Um payload de evento que exceda 64KB não é enviado; a falha é registrada explicitamente, sem truncamento.
- Uma URL de webhook cadastrada com esquema diferente de `https` é rejeitada na validação, antes de qualquer persistência.

## 11. Riscos e Mitigação (nível técnico)

- **Acúmulo de eventos pendentes na outbox** sob indisponibilidade prolongada de um cliente com muitos pedidos ativos: mitigado pelos índices em status e `created_at` já previstos para a tabela ([09:08] Diego) e pelo fato de retries malsucedidos não bloquearem o processamento de outros eventos (o worker segue para o próximo evento pendente).
- **Worker travado ou reiniciado no meio do processamento de um evento**: risco de um evento ficar em estado inconsistente (nem `PENDING` nem `DELIVERED`). Não foi discutido na reunião; **proposta deste documento**: usar apenas os estados `PENDING`/`DELIVERED` (sem estado intermediário "processando" persistido) e tratar cada tentativa como atômica do ponto de vista do worker, de forma que um crash simplesmente deixe o evento como `PENDING` para ser retomado no próximo ciclo — o pior efeito é uma tentativa adicional, o que é seguro dado que a garantia de entrega já é at-least-once ([ADR-005](./adrs/ADR-005-at-least-once-event-id.md)).
- **Vazamento de secret** (incidente já ocorrido com um cliente, [09:22] Diego): mitigado pela rotação com grace period de 24h já decidida ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)); adicionalmente, **proposta deste documento**: garantir que a secret nunca apareça em log (ver seção 8) e que só seja retornada nas respostas de criação/rotação, nunca em `GET`/`PATCH`.
- **Divergência entre o filtro de eventos e a máquina de estados real**: se o campo `events` de um webhook aceitar valores que não existem em `OrderStatus` (`src/modules/orders/order.status.ts`), o filtro pode silenciosamente nunca disparar. Mitigado pela validação `WEBHOOK_INVALID_EVENT_TYPE` proposta na seção 6, que valida `events` contra o enum real do Prisma.

## 12. Integração com o Sistema Existente

- **`src/modules/orders/order.service.ts`** (método `changeStatus`, linhas 126–179): ponto de integração central. A transação já existente, que atualiza `order.status`, cria o registro em `orderStatusHistory` e ajusta `stockQuantity`, passa a chamar a função proposta `publishWebhookEvent(tx, order, fromStatus, toStatus)` antes do commit, inserindo o evento correspondente em `webhook_outbox` usando o mesmo `tx` (client de transação) já aberto pelo método ([09:40]–[09:41] Bruno/Diego). Nenhuma alteração é necessária na lógica de validação de transição (`canTransition`, em `src/modules/orders/order.status.ts`) ou nas regras de estoque já implementadas — a integração é aditiva.
- **`src/shared/errors/app-error.ts`** e **`src/shared/errors/http-errors.ts`**: as novas classes de erro do módulo de webhooks estendem `AppError` (`app-error.ts`) seguindo o mesmo padrão de subclasses já existentes em `http-errors.ts` (ex.: `NotFoundError`, `ConflictError`). Por exemplo, um erro `WebhookNotFoundError` seguiria o mesmo formato de `NotFoundError`, mas com o código `WEBHOOK_NOT_FOUND`; um `WebhookInvalidUrlError` seguiria o formato de `BadRequestError`/`ValidationError`, com código `WEBHOOK_INVALID_URL`. Essas classes são então exportadas via `src/shared/errors/index.ts`, no mesmo padrão dos erros de `orders` já exportados ali.
- **`src/middlewares/error.middleware.ts`**: nenhuma alteração é necessária. O middleware já captura qualquer instância de `AppError` (linha 15) e monta a resposta HTTP a partir de `err.statusCode` e `err.errorCode` — como as novas classes `Webhook*Error` estendem `AppError`, são tratadas automaticamente, incluindo os erros `WEBHOOK_*` da matriz da seção 6.
- **`src/middlewares/auth.middleware.ts`**: o middleware `authenticate` é aplicado a todas as rotas do novo router de webhooks, no mesmo padrão de `buildCustomerRouter`/`buildOrderRouter` (`router.use(authenticate)`). O middleware `requireRole('ADMIN')` é aplicado especificamente à rota `POST /api/v1/admin/webhooks/dead-letter/:id/replay`, reaproveitando a mesma função usada, por exemplo, para restringir operações administrativas em outros módulos ([09:35]–[09:36] Sofia/Larissa).
- **`src/shared/logger/index.ts`** (referência estrutural): o logger Pino já configurado é reaproveitado sem alterações de configuração para os logs estruturados do worker e dos endpoints do módulo de webhooks (ver seção 8 sobre a necessidade de estender `redactPaths` para o campo de secret).
- **`src/modules/customers/*.ts`** (referência estrutural): o módulo `webhooks` (`src/modules/webhooks/`) segue a mesma divisão em `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts` e `webhook.schemas.ts` observada em `src/modules/customers/`, incluindo o mesmo estilo de schemas Zod com `.partial()` para updates (`customer.schemas.ts`) e o mesmo padrão de resposta paginada (`src/shared/http/response.ts`) usado em `customer.service.ts`/`order.service.ts` para as listagens.
