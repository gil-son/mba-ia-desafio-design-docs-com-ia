# Plano de Execução — Desafio "Da Reunião ao Documento"

Guia de trabalho para produzir o pacote de design docs com o Claude Code. Siga a ordem abaixo — ela não é arbitrária: ADRs → RFC → FDD → PRD → Tracker → README, porque cada documento consome o anterior.

---

## Etapa 0 — Setup e leitura inicial

- [x] Fork feito, clone local, repo aberto no Claude Code
- [ ] Ler `TRANSCRICAO.md` inteira ao menos uma vez, manualmente, antes de qualquer prompt — **confirme você mesmo**, esta é uma ação pessoal que não aparece no histórico desta conversa
- [x] Rodar a aplicação / navegar pela estrutura de `src/`, `prisma/schema.prisma`, `tests/` — feito pelo Claude Code na exploração inicial (módulos de orders, customers, erros, middlewares, logger)

**Prompt de contextualização inicial (Claude Code, com acesso ao repo):**
```
Leia TRANSCRICAO.md e explore a estrutura do repositório (src/, prisma/schema.prisma).
Não gere nenhum documento ainda. Produza apenas um resumo estruturado com:
1. Lista de todas as decisões técnicas fechadas na reunião, com timestamp e quem decidiu
2. Lista de requisitos funcionais explícitos, com timestamp
3. Lista de itens explicitamente descartados ou adiados, com timestamp e motivo
4. Pontos técnicos deixados em aberto (sem decisão)
5. Arquivos/módulos do código existente que a nova feature de webhooks vai precisar tocar ou referenciar (ex: máquina de estados de pedido, classes de erro, padrão de service)
Não invente nada que não esteja na transcrição ou no código. Se não tiver certeza da origem de um item, marque como "ORIGEM INCERTA".
```
Guarde essa saída — ela vira a base de tudo (e o rascunho do Tracker).

---

## Etapa 1 — ADRs primeiro (o esqueleto)

Cobrir no mínimo 5 das 6 decisões:
- [x] ADR-001 — Padrão Outbox no MySQL
- [x] ADR-002 — Worker em processo separado em polling
- [x] ADR-003 — Retry com backoff exponencial e DLQ
- [x] ADR-004 — Autenticação HMAC-SHA256 com secret por endpoint
- [x] ADR-005 — Garantia at-least-once com `X-Event-Id`
- [x] ADR-006 — Reuso dos padrões existentes do projeto
- [ ] (opcional) ADR-007/008 para decisões secundárias — não utilizado, 6 ADRs cobriram as 6 decisões principais
- [x] Cada ADR tem: Status, Contexto, Decisão, Alternativas Consideradas (mín. 1 real), Consequências (positivas e negativas)
- [x] Pelo menos 1 ADR cita arquivos/módulos/classes reais do código (ADR-001 e ADR-006 em especial)

**Prompt por ADR (repita, um de cada vez — não peça os 6 de uma vez):**
```
Com base em TRANSCRICAO.md, produza o ADR-00X no formato MADR sobre a decisão: [nome da decisão].
Use apenas o que foi dito na reunião: cite o timestamp e o falante no Contexto quando relevante.
Seções obrigatórias: Status, Contexto, Decisão, Alternativas Consideradas (pelo menos 1 alternativa
que foi de fato mencionada ou é plausível dado o contexto), Consequências (positivas E negativas,
com o trade-off explícito).
Se a decisão tem relação com código existente (ex: [arquivo específico]), referencie o caminho real do arquivo.
Não adicione seções extras. Não infle o texto — seja direto.
```

---

## Etapa 2 — RFC (consolidação da proposta)

- [x] Metadados (autor, status, data, revisores = participantes da reunião)
- [x] TL;DR
- [x] Contexto e problema
- [x] Proposta técnica (visão geral — SEM nível de FDD)
- [x] Alternativas consideradas (2 reais descartadas, com trade-off)
- [x] Questões em aberto (2 pontos não decididos/adiados)
- [x] Impacto e riscos
- [x] Links para os ADRs correspondentes

**Prompt:**
```
Com base em TRANSCRICAO.md e nos ADRs já escritos em docs/adrs/, produza docs/RFC.md.
O RFC é um documento de arquitetura, conciso (2-4 páginas), que PROPÕE e abre para revisão —
não repita o nível de detalhe de implementação (isso é do FDD).
Inclua pelo menos 2 alternativas que foram realmente discutidas e descartadas na reunião,
cada uma com o motivo/trade-off do descarte (cite timestamp).
Inclua pelo menos 2 questões que ficaram em aberto ou foram adiadas (cite timestamp).
Referencie os ADRs pelo caminho relativo (ex: [ADR-001](./adrs/ADR-001-outbox-no-mysql.md)).
```
⚠️ Depois de gerado: releia e corte qualquer parágrafo que descreva payload/endpoint/contrato em detalhe — isso pertence ao FDD.

---

## Etapa 3 — FDD (o "como construir")

- [x] Contexto e motivação técnica
- [x] Objetivos técnicos
- [x] Escopo e exclusões
- [x] Fluxos detalhados: outbox → worker → retry → DLQ
- [x] Contratos públicos: 8 endpoints HTTP (acima do mínimo de 4), incluindo correção posterior do endpoint de rotação de secret
- [x] Matriz de erros com códigos `WEBHOOK_*`
- [x] Resiliência: timeouts, retries, backoff, fallback
- [x] Observabilidade: métricas, logs, tracing (sinalizada como proposta própria)
- [x] Dependências e compatibilidade
- [x] Critérios de aceite técnicos
- [x] Riscos e mitigação
- [x] **Seção obrigatória "Integração com o sistema existente"**: 6 caminhos de arquivo reais (acima do mínimo de 4)

**Prompt:**
```
Com base em TRANSCRICAO.md, docs/RFC.md, docs/adrs/*.md e no código-fonte real do repositório,
produza docs/FDD.md — o documento de implementação técnica.
Requisitos não-negociáveis:
1. Seção "Contratos públicos" com no mínimo 4 endpoints HTTP reais, cada um com payload de
   exemplo completo (request e response em JSON) e status codes.
2. Matriz de erros usando exclusivamente códigos no padrão WEBHOOK_* (ex: WEBHOOK_INVALID_SIGNATURE).
3. Seção "Integração com o sistema existente" citando no MÍNIMO 4 caminhos de arquivo reais
   do repositório (verifique que existem antes de citar) e descrevendo concretamente como o
   módulo de webhooks se conecta a cada um — ex: como o método que muda status do pedido
   passa a publicar na outbox, quais classes de erro existentes são reaproveitadas.
4. Seção "Observabilidade" com métricas, logs e tracing nomeados especificamente.
Não repita a narrativa de "por que decidimos X" — isso já está nos ADRs, apenas referencie-os.
```
⚠️ Confira manualmente cada caminho de arquivo citado — critério de aceite exige que existam de verdade.

---

## Etapa 4 — PRD (consolidação de produto)

- [x] Resumo e contexto
- [x] Problema e motivação
- [x] Público-alvo e cenários de uso
- [x] Objetivos e métricas de sucesso (meta quantitativa: 95% em até 10s)
- [x] Escopo incluso / fora de escopo (7 itens descartados/adiados, acima do mínimo de 2)
- [x] Requisitos funcionais (10, acima do mínimo de 8)
- [x] Requisitos não funcionais
- [x] Decisões e trade-offs principais
- [x] Dependências
- [x] Riscos e mitigação (3 riscos, acima do mínimo de 2)
- [x] Critérios de aceitação
- [x] Estratégia de testes e validação (verificada contra o código real)

**Prompt:**
```
Com base em TRANSCRICAO.md, docs/RFC.md, docs/FDD.md e docs/adrs/*.md, produza docs/PRD.md.
O PRD fala em nível de produto/negócio (por que e o quê), não em arquitetura ou implementação.
Requisitos não-negociáveis:
- Liste no mínimo 8 requisitos funcionais, cada um rastreável a um trecho da transcrição.
- Ao menos 1 objetivo com métrica e meta numérica concreta (ex: "reduzir X para Y% em Z tempo").
- Seção "Fora de escopo" com no mínimo 2 itens que foram EXPLICITAMENTE descartados ou adiados
  na reunião — cite o timestamp e o motivo do descarte.
- Seção "Riscos" com no mínimo 2 riscos, cada um com probabilidade, impacto e mitigação.
Não invente requisito que não tenha origem na transcrição.
```

---

## Etapa 5 — Tracker de Rastreabilidade

- [x] Tabela com colunas: ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização
- [x] Cobertura ≥ 80% dos itens identificáveis nos documentos (atingiu ~85–90%, depois recalculado para 140 linhas após correções)
- [x] ≥ 70% das linhas com Fonte = TRANSCRICAO e timestamp válido `[hh:mm] Nome` (atingiu 75%)
- [x] ≥ 5 linhas com Fonte = CODIGO e caminho de arquivo real (atingiu 20)

**Prompt:**
```
Varra docs/PRD.md, docs/RFC.md, docs/FDD.md e docs/adrs/*.md item por item (cada requisito
funcional, decisão, alternativa, questão em aberto, restrição, trade-off).
Para cada item, produza uma linha em docs/TRACKER.md com as colunas:
ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização
- ID no padrão PRD-FR-01, RFC-ALT-02, FDD-CONTRATO-03, ADR-002, etc.
- Fonte é TRANSCRICAO (com [hh:mm] Nome) ou CODIGO (com caminho real do arquivo)
- Se você não conseguir identificar a origem exata de um item, NÃO invente uma localização —
  liste o item com Localização = "ORIGEM NÃO IDENTIFICADA" para que eu possa revisar e decidir
  se o item deve ser removido do documento correspondente.
```
⚠️ Qualquer linha "ORIGEM NÃO IDENTIFICADA" = provável alucinação. Volte ao documento fonte e remova ou corrija.

> **Nota de evolução do critério**: durante a produção, o critério acima foi refinado de `"ORIGEM NÃO IDENTIFICADA"` para uma categoria própria, `PROPOSTA`, sempre acompanhada de justificativa textual explícita de por que o item não tem origem na transcrição nem no código (ex: parte da matriz de erros complementar e a seção de observabilidade do FDD). Isso deixa claro que a ausência de origem, nesses casos, é uma lacuna de especificação preenchida conscientemente, não uma falha do processo. Ver `docs/TRACKER.md` e `README.md`.

---

## Etapa 6 — README do processo

- [x] Substituir README.md (enunciado original preservado em `docs/ENUNCIADO-ORIGINAL.md`)
- [x] Listar ≥ 1 ferramenta de IA usada (Claude.ai e Claude Code)
- [x] Mostrar ≥ 2 prompts customizados em blocos de código
- [x] Descrever ≥ 2 iterações/ajustes concretos feitos durante a produção (3 documentadas)

Dica: enquanto trabalha nas etapas 1-5, mantenha um bloco de notas com "erros que a IA cometeu e como corrigi" — isso vira o conteúdo do README direto, sem precisar reconstruir a memória no fim.

---

## Etapa 7 — Revisão final

Passe pela checklist completa de critérios de aceite do enunciado, documento por documento, antes do push. Pontos de maior risco de reprovação:

> Nota: os itens abaixo são **riscos verificados**, não tarefas — marcar `[x]` significa que o risco foi checado e não se concretizou (ou foi corrigido quando encontrado).

- [x] Algum caminho de arquivo citado no FDD/ADRs não existe de fato no repo — verificado, todos existem (incluindo checagem adicional de `order.status.ts`, `app.ts`, `server.ts`)
- [x] RFC duplicando detalhe de implementação do FDD (sinal: parágrafos sobre payload/schema no RFC) — verificado, não duplica
- [x] Itens no PRD/FDD sem linha correspondente no Tracker — cobertura de 80%+ atingida
- [x] Algo descartado na reunião aparecendo como requisito em algum documento — não encontrado
- [x] Menos de 3 ciclos de iteração (documentos genéricos demais) — muito mais que isso: revisão documento por documento, mais correções pontuais (linha do FDD, prefixo de rota, contrato de rotação de secret)

**Problemas encontrados e corrigidos durante a Etapa 7:**
- Prefixo de rota inconsistente no endpoint de replay de DLQ (ADR-003 e FDD seção 4.d sem `/api/v1`) — corrigido
- Lacuna: endpoint de rotação de secret ausente no FDD, apesar de ser decisão fechada (ADR-004) e requisito funcional (PRD RF-09) — corrigido, com contrato adicionado e Tracker atualizado

---

## Lembretes gerais
- Não altere `src/`, `prisma/`, `tests/` — a entrega é puramente documental. **Confirmado**: `git diff --stat main -- src/ prisma/ tests/` retornou vazio.
- Peça um ADR por vez, não os 6 de uma vez — melhora a qualidade e facilita revisão. **Seguido**.
- Sempre que a IA não conseguir apontar timestamp/arquivo para uma afirmação, trate como suspeita de alucinação — critério evoluído para a categoria `PROPOSTA` no Tracker.
- Guarde as saídas intermediárias e os prompts reais que funcionaram — viram o README, usados na seção "Prompts customizados".
