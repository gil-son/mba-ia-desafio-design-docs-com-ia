# ADR-005: Garantia at-least-once com deduplicação via X-Event-Id

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:26] por Larissa.

## Contexto

Voltando à discussão sobre a entrega dos eventos, Diego afirmou que a garantia oferecida pela plataforma é **at-least-once**: é possível que o cliente receba o mesmo evento mais de uma vez, e o cliente precisa estar preparado para lidar com isso ([09:24] Diego: "a gente vai garantir at-least-once. Pode acontecer de o cliente receber o mesmo evento duas vezes. Ele tem que estar preparado.").

Bruno perguntou como o cliente diferenciaria eventos duplicados de eventos novos ([09:25] Bruno). Diego explicou que a plataforma envia um `X-Event-Id` no header de cada requisição, contendo um UUID gerado no momento em que o evento entra na `webhook_outbox` — esse UUID é único por evento. Caso o cliente receba o mesmo evento duas vezes, ele deve dedupicar do seu lado usando esse `event_id` ([09:25] Diego). Esse UUID é gerado no mesmo momento da inserção do evento na outbox descrita em [ADR-001](./ADR-001-outbox-no-mysql.md) — ou seja, a identidade do evento nasce junto com seu registro na outbox, dentro da transação de `changeStatus`.

Sofia observou que essa abordagem transfere a responsabilidade de deduplicação para o cliente ([09:25] Sofia: "Isso joga responsabilidade pro cliente."). Diego reconheceu o ponto, mas defendeu a escolha como padrão de mercado, citando Stripe e GitHub como exemplos de plataformas que adotam a mesma abordagem. Ele argumentou que garantir exactly-once exigiria coordenação entre os dois lados (empresa e cliente) e tornaria a solução muito mais complexa, enquanto at-least-once combinado com `event_id` já resolve, na visão dele, 99% dos casos práticos ([09:25] Diego).

Marcos se comprometeu a documentar esse comportamento de forma destacada no portal de desenvolvedor para os clientes, para que a necessidade de deduplicação do lado deles fique clara ([09:26] Marcos). Larissa fechou a decisão: "Beleza. At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." ([09:26] Larissa).

## Decisão

A entrega de eventos de webhook oferece garantia **at-least-once**: o mesmo evento pode ser entregue mais de uma vez ao cliente (por exemplo, em cenários de timeout seguido de retry onde a primeira tentativa na verdade foi processada pelo cliente). Cada evento recebe um **UUID único (`event_id`)**, gerado no momento em que é inserido na `webhook_outbox`, e esse identificador é enviado no header `X-Event-Id` em toda tentativa de entrega daquele evento — inclusive em reentregas. A responsabilidade de deduplicar eventos recebidos com o mesmo `event_id` é do cliente, do lado dele ([09:24]–[09:26] Diego/Larissa).

## Alternativas Consideradas

### Garantia exactly-once

Diego considerou e descartou explicitamente a garantia de entrega exactly-once ([09:25] Diego). Segundo ele, atingir exactly-once exigiria coordenação entre a plataforma e o cliente (por exemplo, um protocolo de confirmação bidirecional), o que aumentaria significativamente a complexidade da solução para um ganho que, na prática, at-least-once combinado com deduplicação por `event_id` já cobre — Diego estimou que essa combinação resolve 99% dos casos reais, citando Stripe e GitHub como exemplos de plataformas que adotam a mesma abordagem em produção.

**Trade-off do descarte:** exactly-once eliminaria a necessidade de o cliente implementar deduplicação, simplificando a integração do lado dele, mas exigiria um mecanismo de coordenação e confirmação significativamente mais complexo do lado da plataforma (e do cliente), sem ganho proporcional frente ao problema real que os clientes B2B haviam colocado (saber quando o status do pedido muda, não uma garantia formal de unicidade de entrega).

## Consequências

### Positivas

- A solução evita a complexidade de coordenação bidirecional que uma garantia exactly-once exigiria, mantendo o worker e o protocolo de entrega simples ([09:25] Diego).
- O identificador único por evento (`event_id`), gerado já na inserção na outbox, dá ao cliente uma forma padronizada e confiável de identificar duplicatas, seguindo um padrão já adotado por plataformas de referência do mercado (Stripe, GitHub) ([09:25] Diego).
- Marcos assumiu o compromisso de documentar esse comportamento de forma destacada no portal de desenvolvedor, reduzindo o risco de integrações de clientes não tratarem duplicatas corretamente por desconhecimento ([09:26] Marcos).

### Negativas

- **Transferência de responsabilidade para o cliente**: a deduplicação de eventos passa a ser uma responsabilidade da integração do lado do cliente, não da plataforma — um ponto levantado explicitamente por Sofia como uma preocupação de segurança/design ([09:25] Sofia: "Isso joga responsabilidade pro cliente."). Um cliente que não implementar a deduplicação corretamente pode processar o mesmo evento de negócio mais de uma vez do lado dele.
- Não há, pela decisão desta reunião, nenhuma verificação do lado da plataforma sobre se o cliente está de fato dedupicando — a garantia depende inteiramente da correta implementação da integração externa.
- Cenários de reentrega (por exemplo, após timeout do worker seguido de retry, ver [ADR-003](./ADR-003-retry-backoff-dlq.md)) podem gerar múltiplas chamadas HTTP para o mesmo evento de negócio, aumentando o volume de tráfego enviado ao endpoint do cliente em relação a uma garantia exactly-once.
