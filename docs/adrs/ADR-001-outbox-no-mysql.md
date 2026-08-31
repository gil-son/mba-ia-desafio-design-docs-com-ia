# ADR-001: Padrão Outbox no MySQL para eventos de webhook

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:08] por Larissa.

## Contexto

O sistema de Order Management precisa notificar clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) em tempo real (< 10 segundos, conforme requisito levantado por Marcos em [09:02]) quando o status de um pedido muda, eliminando a necessidade de polling em `GET /orders` ([09:00]–[09:02] Marcos).

A primeira pergunta de arquitetura levantada por Larissa foi se o disparo do webhook deveria ser síncrono dentro do service de orders ou assíncrono via fila/outbox ([09:03] Larissa). Bruno descartou o disparo síncrono: a transação de `changeStatus` já é pesada — atualiza `orders`, insere em `order_status_history` e movimenta `stock_quantity` — e adicionar uma chamada HTTP nesse fluxo faria com que um cliente lento ou indisponível travasse a mudança de status de outros pedidos, além de não haver uma forma sensata de fazer rollback da transação principal por causa de uma falha externa ([09:04] Bruno).

Diego então propôs o padrão Outbox: dentro da mesma transação SQL que atualiza `orders` e `order_status_history`, uma linha é inserida em uma tabela `webhook_outbox` com o evento. Um worker separado lê essa tabela e dispara as chamadas HTTP de forma assíncrona. Se a transação principal falhar e sofrer rollback, o evento correspondente também é revertido — não existe caso de inconsistência entre o estado do pedido e o evento enfileirado ([09:06] Diego).

O banco de dados já em uso pelo projeto é MySQL (`prisma/schema.prisma`), o que tornou natural reaproveitar a infraestrutura existente em vez de introduzir um novo componente.

## Decisão

Adotar o padrão **Outbox** implementado como uma tabela no MySQL já utilizado pelo projeto (`webhook_outbox`), em vez de uma fila/broker externo. A inserção do evento nessa tabela ocorre dentro da mesma transação SQL que já executa a mudança de status do pedido, garantindo atomicidade entre a mudança de estado e o registro do evento a ser notificado.

O ponto de integração é o método `changeStatus` em `src/modules/orders/order.service.ts` (linhas 126–179), que hoje abre uma transação via `this.prisma.$transaction` para atualizar `order`, criar o registro em `orderStatusHistory` e ajustar o estoque via `debitStock`/`replenishStock`. A inserção na `webhook_outbox` passa a ocorrer dentro desse mesmo bloco de transação, antes do commit ([09:40]–[09:41] Bruno/Diego).

Um worker separado, lendo essa tabela de forma assíncrona, é responsável por processar e enviar os eventos (detalhado em ADR próprio sobre o worker em polling).

## Alternativas Consideradas

### Fila externa (ex.: Redis Streams)

Larissa levantou a alternativa de usar Redis Streams ou solução equivalente de fila externa ([09:07] Larissa). Diego descartou essa alternativa: o time é pequeno, e subir e operar um novo componente de infraestrutura (ex.: Redis Cluster) apenas para esta feature seria overengineering frente ao problema real — o outbox sobre o MySQL já existente resolve a necessidade sem infraestrutura adicional ([09:07] Diego: "a gente é um time pequeno. Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve.").

**Trade-off do descarte:** uma fila dedicada ofereceria throughput e desacoplamento maiores em cenários de alto volume, mas ao custo de operar um componente de infraestrutura adicional que o time não tem capacidade de manter agora.

### Disparo síncrono no service de orders

Considerada implicitamente na primeira pergunta de Larissa em [09:03] e descartada logo em seguida por Bruno em [09:04]: acoplar a chamada HTTP à transação de `changeStatus` faria com que a disponibilidade de um cliente externo afetasse diretamente a capacidade do sistema de processar mudanças de status de outros pedidos, e não há uma estratégia sensata de rollback para uma falha de rede em uma chamada HTTP externa.

**Trade-off do descarte:** disparo síncrono seria mais simples de implementar (sem worker, sem tabela intermediária), mas introduz acoplamento direto entre a disponibilidade do cliente externo e a operação crítica de mudança de status de pedido.

## Consequências

### Positivas

- Atomicidade garantida entre a mudança de status do pedido e o registro do evento: se a transação principal falhar, o evento nunca é persistido; se ela for bem-sucedida, o evento está garantidamente registrado para processamento ([09:06] Diego).
- Nenhuma infraestrutura nova é introduzida — reaproveita o MySQL e o `PrismaClient` já existentes no projeto.
- O disparo do webhook fica completamente desacoplado da latência ou disponibilidade do cliente externo, resolvendo o problema identificado por Bruno em [09:04].

### Negativas

- **Limitação de ordering conhecida**: a garantia de que os eventos são entregues na ordem em que ocorreram depende de um único worker processando a `webhook_outbox` em ordem de `created_at`. Essa garantia é válida apenas por `order_id` e apenas enquanto a arquitetura permanecer single-worker; não há garantia de ordering global entre pedidos diferentes. Caso o sistema evolua para múltiplos workers em paralelo no futuro, essa garantia se perde, exigindo particionamento por `order_id` ou uso de lock pessimista — problema explicitamente deixado para o futuro, sem decisão tomada nesta reunião ([09:12]–[09:13] Diego/Larissa).
- A leitura da `webhook_outbox` por polling depende de um worker externo ativo; um acúmulo de eventos pendentes (por exemplo, por indisponibilidade prolongada de um cliente) exige índices adequados na tabela — Diego menciona índice nos campos de status e `created_at` para que o worker continue performático mesmo com volume acumulado ([09:08] Diego).
- Arquivamento de eventos já entregues (por exemplo, após 30 dias) foi identificado como necessidade futura, mas está fora do escopo desta decisão e desta feature ([09:08] Diego).
