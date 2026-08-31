# PRD: Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e Contexto da Feature

Esta feature adiciona ao Order Management System a capacidade de notificar clientes B2B, via webhook outbound, sempre que o status de um pedido muda. Hoje o sistema não tem nenhum mecanismo de notificação externa, evento ou fila — os clientes acompanham pedidos consultando repetidamente `GET /orders`. A decisão de construir esta feature foi tomada em reunião técnica entre Tech Lead, PM, engenharia e segurança (ver `TRANSCRICAO.md`); a proposta de arquitetura está detalhada no [RFC](./RFC.md), as decisões isoladas nos [ADRs](./adrs/) e a especificação de implementação no [FDD](./FDD.md). Este documento descreve a feature em nível de produto: por que ela existe, para quem, e o que precisa ser entregue.

## 2. Problema e Motivação

Três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — fizeram um pedido formal para serem notificados em tempo real quando o status de seus pedidos muda na plataforma ([09:00] Marcos). Hoje, para saber se algo mudou, eles fazem polling periódico em `GET /orders`, o que Marcos descreveu como uma integração "lenta e cara" do lado deles ([09:00] Marcos).

Há um risco comercial concreto associado a essa lacuna: a Atlas sinalizou que, se a entrega não ocorrer até o fim do trimestre, pode considerar migrar para um concorrente ([09:00] Marcos). Isso torna esta feature uma prioridade com prazo de negócio definido, não apenas uma melhoria técnica incremental.

## 3. Público-alvo e Cenários de Uso

**Público-alvo**: sistemas de clientes B2B (inicialmente Atlas Comercial, MaxDistribuição e Nova Cargo) que integram programaticamente com a nossa plataforma via API. Não há usuário final humano operando uma interface visual para esta feature — o consumo é feito por integrações automatizadas do lado do cliente ([09:39]–[09:40] Larissa: painel visual está fora de escopo).

**Cenários de uso principais:**
- Um cliente cadastra um endpoint de webhook informando a URL do seu sistema e os status de pedido que deseja acompanhar ([09:31] Marcos).
- O sistema passa a notificar automaticamente esse endpoint sempre que um pedido do cliente muda para um dos status configurados, eliminando a necessidade de polling manual.
- O cliente consulta o histórico de entregas recebidas para auditar sucesso/falha das notificações ([09:34]–[09:35] Marcos).
- Em caso de falha persistente de entrega, um operador administrativo da nossa equipe pode reprocessar manualmente o evento pendente ([09:18]–[09:19] Diego).
- O cliente rotaciona sua secret de autenticação periodicamente ou em caso de suspeita de vazamento, sem perder eventos durante a transição ([09:21]–[09:22] Sofia).

## 4. Objetivos e Métricas de Sucesso

- **Latência de entrega**: os clientes definiram que qualquer notificação entregue em menos de 10 segundos após a mudança de status já é considerada "tempo real" ([09:02] Marcos). Meta quantitativa proposta: **95% dos eventos entregues com sucesso em até 10 segundos após a mudança de status do pedido**, medindo o intervalo entre a inserção do evento na outbox e a confirmação de entrega (ver [FDD](./FDD.md), seção de fluxos).
- Eliminar a necessidade de polling manual em `GET /orders` pelos clientes que adotarem o webhook, atendendo diretamente à queixa registrada em [09:00] Marcos.
- Reter os três clientes que solicitaram a feature (Atlas Comercial, MaxDistribuição, Nova Cargo), evitando o risco de churn sinalizado pela Atlas ([09:00] Marcos).

## 5. Escopo

### Incluso

- Cadastro, edição, remoção e listagem de webhooks por cliente, com filtro configurável de quais status de pedido cada webhook deseja receber ([09:31]–[09:34] Marcos/Bruno).
- Consulta do histórico de entregas de um webhook ([09:34]–[09:35] Marcos).
- Reprocessamento manual de eventos que esgotaram as tentativas de entrega, restrito a administradores ([09:18]–[09:19] e [09:35]–[09:36]).
- Rotação de secret de autenticação por endpoint, com período de transição ([09:21]–[09:22] Sofia).
- Entrega autenticada (HMAC-SHA256) e com garantia at-least-once ([09:20]–[09:26]).

### Fora de escopo (descartado ou adiado na reunião)

- **Webhooks inbound** (cliente enviando dados para a nossa plataforma): descartado — o escopo é exclusivamente outbound, pois os clientes "querem receber, não mandar" ([09:02]–[09:03] Sofia/Marcos).
- **Garantia de entrega exactly-once**: descartada em favor de at-least-once com deduplicação pelo cliente, porque exactly-once exigiria coordenação entre os dois lados e complexidade desproporcional ao ganho ([09:25] Diego).
- **Rate limiting de envio ao cliente**: adiado — o time decidiu observar o comportamento em produção antes de implementar qualquer limitação de taxa de disparo ([09:38]–[09:39] Diego/Larissa).
- **Notificação por e-mail em caso de falhas repetidas**: adiada para uma fase futura, após medição de impacto desta primeira entrega ([09:37]–[09:38] Larissa/Marcos).
- **Dashboard visual** para o cliente acompanhar seus webhooks: fora de escopo — a entrega é feita exclusivamente via API; um painel visual seria um projeto separado do time de frontend ([09:39]–[09:40] Larissa).
- **Arquivamento de eventos já entregues** na tabela de outbox: fora do escopo desta feature, identificado como necessidade futura ([09:08] Diego).
- **Escalabilidade para múltiplos workers em paralelo**: fora de escopo — a solução assume um único worker ativo; particionamento ou lock pessimista para escalar ficam como problema a resolver no futuro ([09:13] Diego).

## 6. Requisitos Funcionais

| # | Requisito | Origem |
| --- | --- | --- |
| RF-01 | Cliente deve conseguir cadastrar um webhook informando URL de destino e a lista de status de pedido que deseja receber; o `customer_id` é associado explicitamente (via body/path), não inferido do JWT | [09:31]–[09:33] Marcos/Bruno/Larissa |
| RF-02 | A secret de autenticação do webhook é gerada pelo sistema e devolvida ao cliente apenas no momento do cadastro | [09:31] Marcos |
| RF-03 | Cliente deve conseguir editar um webhook já cadastrado | [09:33] Bruno |
| RF-04 | Cliente deve conseguir remover um webhook cadastrado | [09:33] Bruno |
| RF-05 | Cliente deve conseguir listar os webhooks cadastrados para um customer | [09:33] Bruno |
| RF-06 | Cada webhook deve permitir configurar um filtro de quais status de pedido dispara notificação (ex.: apenas `SHIPPED` e `DELIVERED`) | [09:33]–[09:34] Marcos/Bruno |
| RF-07 | Cliente deve conseguir consultar o histórico de entregas de um webhook (sucesso/falha, payload, resposta, tempo de resposta) | [09:34]–[09:35] Marcos |
| RF-08 | Deve existir um mecanismo administrativo de reprocessamento manual de eventos que esgotaram as tentativas de entrega | [09:18]–[09:19] Diego |
| RF-09 | Cliente deve conseguir solicitar rotação da secret de um webhook via API, sem perder capacidade de validar entregas durante um período de transição | [09:21]–[09:22] Sofia |
| RF-10 | O sistema deve rejeitar o cadastro de URLs de webhook que não usem `https` | [09:23] Sofia |

## 7. Requisitos Não Funcionais

- **Latência**: entrega das notificações deve respeitar o requisito de "tempo real" definido pelos clientes (<10 segundos) ([09:02] Marcos); a arquitetura de outbox e worker em polling que sustenta esse requisito está detalhada no [RFC](./RFC.md) e no [ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md).
- **Resiliência/disponibilidade**: falhas de entrega (cliente indisponível, timeout) não podem resultar em perda silenciosa de evento — o sistema deve reter e reprocessar automaticamente por um período, e manter evidência de falhas permanentes para reprocessamento manual ([ADR-003](./adrs/ADR-003-retry-backoff-dlq.md)).
- **Segurança/integridade**: toda entrega deve ser autenticável pelo cliente via assinatura HMAC-SHA256, com secret exclusiva por endpoint e suporte a rotação segura ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md)); conexões devem usar TLS ([09:23] Sofia).
- **Limite de payload**: eventos individuais não devem exceder 64KB; um evento que ultrapasse esse limite deve falhar explicitamente, e não ser truncado ([09:23]–[09:24] Sofia/Diego/Larissa; detalhe técnico no [FDD](./FDD.md)).
- **Consistência**: não deve haver caso em que o status de um pedido muda sem o evento de notificação correspondente ser registrado (ou vice-versa) — atomicidade entre a mudança de status e o registro do evento ([09:40]–[09:41] Bruno/Diego; [ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).

## 8. Decisões e Trade-offs Principais

- **Persistência via padrão Outbox no MySQL**, em vez de fila/broker externo, para manter atomicidade com a mudança de status sem exigir infraestrutura adicional que o time não tem capacidade de operar. Ver [ADR-001](./adrs/ADR-001-outbox-no-mysql.md).
- **Worker dedicado em polling de 2 segundos**, em processo separado da API, trocando reatividade máxima por simplicidade operacional — folga suficiente frente ao requisito de <10s. Ver [ADR-002](./adrs/ADR-002-worker-processo-separado-polling.md).
- **Retry com backoff exponencial (5 tentativas) e DLQ**, equilibrando tolerância a indisponibilidades reais de clientes com um teto que evita eventos pendurados indefinidamente. Ver [ADR-003](./adrs/ADR-003-retry-backoff-dlq.md).
- **Autenticação HMAC-SHA256 com secret por endpoint e rotação com grace period**, priorizando isolamento do impacto de um vazamento de credencial sobre a simplicidade de uma secret única. Ver [ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256.md).
- **Garantia at-least-once com deduplicação via `event_id`**, trocando a simplicidade de exactly-once do lado da plataforma pela responsabilidade de deduplicação do lado do cliente — seguindo padrão adotado por Stripe e GitHub. Ver [ADR-005](./adrs/ADR-005-at-least-once-event-id.md).
- **Reuso integral dos padrões já existentes na base de código** (estrutura de módulos, tratamento de erro, logging, autenticação), priorizando consistência e velocidade de entrega sobre a liberdade de desenhar convenções específicas para webhooks. Ver [ADR-006](./adrs/ADR-006-reuso-de-padroes-existentes.md).

## 9. Dependências

- **Prazo**: estimativa de **3 sprints**, incluindo modelagem de outbox/DLQ, worker e retry, CRUD de configuração e deliveries, integração no `order.service` com testes ponta a ponta, e implementação de HMAC/validações ([09:45]–[09:46] Larissa).
- **Revisão de segurança**: a entrega depende de, pelo menos, dois dias úteis reservados para a revisão do código de segurança (HMAC e geração de secret) pela Sofia antes do deploy — essa revisão está incluída no fim das 3 sprints estimadas ([09:46]–[09:47] Sofia/Larissa).
- **Compromisso comercial**: Marcos confirma o prazo com os clientes após o fechamento da estimativa técnica ([09:47] Marcos), o que torna a comunicação de qualquer atraso uma dependência direta entre engenharia e o time de produto/comercial.

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| Atraso na entrega além do fim do trimestre leva a Atlas Comercial a migrar para um concorrente | Média | Alto — perda de cliente B2B que motivou a feature | Cronograma de 3 sprints já definido e comunicado ([09:45]–[09:47]); acompanhamento de progresso sprint a sprint; comunicação proativa de qualquer risco de atraso ao Marcos para gestão da expectativa do cliente |
| A janela de revisão de segurança da Sofia (mínimo de 2 dias úteis) não é reservada a tempo dentro do cronograma de 3 sprints, atrasando o deploy | Média | Alto — HMAC e geração de secret sem revisão adequada podem ir a produção com falha de segurança, ou o deploy é adiado | Reservar explicitamente a janela de revisão da Sofia no planejamento das sprints desde o início, conforme já acordado em [09:46]–[09:47]; não tratar a revisão como buffer opcional |
| Clientes não implementam corretamente a deduplicação de eventos pelo `event_id` (dado que a garantia é at-least-once, não exactly-once) e processam eventos duplicados do lado deles | Média | Médio — impacto no cliente, não na plataforma, mas pode gerar reclamações e desgaste da confiança na integração | Documentação clara e destacada no portal do desenvolvedor sobre a necessidade de deduplicação, conforme compromisso assumido por Marcos ([09:26]); ver também [ADR-005](./adrs/ADR-005-at-least-once-event-id.md) |

## 11. Critérios de Aceitação

- Um cliente autenticado consegue cadastrar, editar, remover e listar webhooks associados a um customer, recebendo a secret gerada apenas no momento do cadastro.
- Um cliente com webhook ativo e filtro configurado para um status específico recebe uma notificação autenticada (HMAC válido) sempre que um pedido dele muda para aquele status.
- Um cliente consegue consultar o histórico de entregas de um webhook, incluindo entregas com falha.
- Uma tentativa de cadastro com URL não-`https` é rejeitada.
- Um evento cuja entrega falhou repetidamente é reprocessável manualmente por um administrador, e essa ação fica registrada para auditoria.
- Um cliente consegue rotacionar a secret de um webhook sem que entregas em andamento com a secret anterior sejam invalidadas dentro do período de transição.

## 12. Estratégia de Testes e Validação

O projeto já possui uma suíte de testes automatizados em `tests/` (ex.: `tests/orders.test.ts`, `tests/auth.test.ts`), usando Vitest e Supertest contra a aplicação HTTP real (`tests/helpers/factories.ts`, `tests/setup.ts`). A feature de webhooks deve seguir o mesmo padrão de teste de integração ponta a ponta já estabelecido, cobrindo, no mínimo:

- Testes de integração dos endpoints CRUD de webhook (cadastro, edição, remoção, listagem), no mesmo estilo de `tests/orders.test.ts` (requisição HTTP real via Supertest, autenticação via JWT de teste).
- Teste de integração da alteração em `order.service.ts` (método `changeStatus`): verificar que uma mudança de status elegível gera exatamente um evento na outbox, e que uma falha na inserção do evento provoca rollback da mudança de status — este teste ponta a ponta foi explicitamente considerado na estimativa de esforço da feature ([09:45]–[09:47] Larissa).
- Testes do worker: processamento de evento pendente, timeout de entrega, avanço da lógica de retry/backoff, e movimentação para DLQ após esgotar tentativas (ver [FDD](./FDD.md), critérios de aceite técnicos).
- Testes de verificação de assinatura HMAC (geração correta do `X-Signature` e rejeição de payload adulterado), dado que essa área foi explicitamente marcada por Sofia como ponto de atenção da revisão de segurança ([09:46] Sofia).

O detalhamento técnico de fluxos, contratos e matriz de erros a validar está no [FDD](./FDD.md); este documento não repete esse nível de detalhe.
