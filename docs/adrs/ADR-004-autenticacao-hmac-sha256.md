# ADR-004: Autenticação HMAC-SHA256 com secret rotacionável por endpoint

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:22] por Sofia.

## Contexto

Com o disparo de webhooks já definido em termos de persistência e entrega (ver [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-processo-separado-polling.md), [ADR-003](./ADR-003-retry-backoff-dlq.md)), Sofia (engenheira de segurança) trouxe a questão de autenticação e integridade: o sistema passa a expor eventos com dados de pedidos para endpoints fora da infraestrutura da empresa, e o cliente precisa conseguir validar que a requisição realmente veio da empresa e que ninguém adulterou o payload no caminho ([09:19] Sofia).

Sofia propôs o padrão HMAC: o payload é assinado com uma secret compartilhada entre a empresa e o cliente, e a assinatura é enviada em um header (`X-Signature`); o cliente verifica a assinatura do lado dele ([09:20] Sofia). Bruno perguntou qual algoritmo de HMAC usar; Sofia respondeu HMAC-SHA256, justificando como o padrão de mercado, com suporte amplo em bibliotecas de qualquer stack ([09:20] Sofia: "SHA-256. HMAC-SHA256 é o padrão de mercado, todo cliente sério tem biblioteca pra isso.").

Sofia então levantou um segundo ponto: cada endpoint de webhook cadastrado por um cliente deve ter uma secret própria, e não uma secret global da plataforma — se uma secret global vazasse, todos os clientes seriam comprometidos de uma vez ([09:21] Sofia: "Não é uma secret global da nossa plataforma. Senão se vaza uma, vaza tudo."). Bruno confirmou, nesse contexto, que a tabela de configuração de webhook armazena `url`, `secret`, `customer_id` e um estado ativo ([09:21] Bruno).

Sofia acrescentou que a secret precisa ser rotacionável via API — o cliente deve poder solicitar uma nova secret — e que, ao rotacionar, a secret antiga deve permanecer válida em paralelo por um grace period de 24 horas, dando tempo para o cliente migrar seus sistemas para a nova secret ([09:21] Sofia). Diego reforçou a importância dessa exigência citando um incidente real: um cliente já vazou uma secret em log de aplicação do lado dele ([09:22] Diego: "A gente já teve cliente que vazou secret em log de aplicação dele uma vez."). Sofia fechou a decisão: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h." ([09:22] Sofia).

**Nota de contexto adicional (fora desta decisão):** em discussão posterior sobre o formato de headers do envio ([09:44] Diego), foi decidido incluir também um header `X-Timestamp` com o momento do envio, que entre outras funções permite ao cliente detectar replay attacks. Essa decisão sobre o conjunto completo de headers (incluindo `X-Timestamp`, `X-Event-Id` e `X-Webhook-Id`) foi tomada junto com o formato de payload, em [09:43]–[09:45], e não faz parte da decisão de autenticação fechada aqui em [09:19]–[09:22]. Está registrada separadamente (ver FDD).

## Decisão

Toda entrega de webhook para clientes externos é autenticada via **HMAC-SHA256**:

1. O corpo (payload) do request é assinado com HMAC-SHA256 usando uma secret compartilhada entre a empresa e o cliente; a assinatura resultante é enviada no header `X-Signature` ([09:20] Sofia).
2. Cada **endpoint de webhook cadastrado tem sua própria secret**, gerada pela empresa — não existe secret global compartilhada entre clientes ou endpoints ([09:21] Sofia). A configuração do webhook armazena `url`, `secret`, `customer_id` e estado ativo ([09:21] Bruno).
3. A secret é **rotacionável via API**. Ao rotacionar, a secret anterior permanece válida em paralelo por um **grace period de 24 horas**, após o qual deixa de ser aceita ([09:21]–[09:22] Sofia).

## Alternativas Consideradas

### Secret global única da plataforma

Uma secret global compartilhada entre todos os clientes/endpoints de webhook foi implicitamente considerada e rejeitada por Sofia ao justificar a escolha de secret por endpoint: "Não é uma secret global da nossa plataforma. Senão se vaza uma, vaza tudo." ([09:21] Sofia).

**Trade-off do descarte:** uma secret global seria mais simples de gerenciar (uma única credencial para todos os destinos), mas concentraria o risco de segurança em um único ponto de falha — o vazamento de uma única secret comprometeria a autenticidade de eventos enviados para todos os clientes da plataforma, não apenas para um. Secret por endpoint isola o raio de impacto de um vazamento a um único cliente/endpoint, ao custo de mais registros de secret para gerenciar e rotacionar.

## Consequências

### Positivas

- O cliente pode verificar, do seu lado, que a requisição realmente veio da empresa e que o payload não foi adulterado em trânsito, usando um algoritmo (HMAC-SHA256) amplamente suportado por bibliotecas em qualquer stack ([09:20] Sofia).
- O isolamento de secret por endpoint limita o impacto de um vazamento a um único cliente, em vez de comprometer toda a base de clientes de uma vez ([09:21] Sofia).
- O suporte a rotação com grace period de 24h permite reagir a um vazamento de secret (cenário já ocorrido, segundo Diego em [09:22]) sem interromper a entrega de eventos para o cliente durante a transição.

### Negativas

- A gestão de uma secret por endpoint (em vez de uma única secret global) aumenta a superfície de dados sensíveis armazenados pela plataforma — cada registro de configuração de webhook passa a guardar uma credencial própria que precisa ser protegida.
- O grace period de 24 horas mantém a secret antiga válida mesmo após a rotação ter sido solicitada, o que significa que, em um cenário de vazamento, a secret comprometida ainda pode ser usada para forjar assinaturas válidas durante até 24 horas após a rotação ser iniciada.
- A responsabilidade de acionar a rotação em caso de suspeita de vazamento depende do cliente perceber e agir — a plataforma não tem, pela decisão registrada nesta reunião, um mecanismo de detecção automática de vazamento de secret.
