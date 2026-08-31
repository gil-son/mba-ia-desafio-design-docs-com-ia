# ADR-006: Reuso dos padrões estruturais e de erro já existentes no projeto

## Status

Aceito — decidido em reunião técnica de 09:00 (quinta-feira), registrado em [09:30] por Larissa.

## Contexto

Após fechar as decisões de outbox, worker, retry/DLQ e segurança, a discussão passou para a estrutura de código do novo módulo. Bruno descreveu o padrão já existente na codebase: cada domínio é organizado como um módulo em `src/modules`, com `controller`, `service`, `repository`, `routes` e `schemas`. Ele propôs que o módulo de webhooks siga exatamente essa estrutura, em uma pasta `src/modules/webhooks` ([09:27] Bruno: "A gente tem um padrão claro na codebase... Webhook vai seguir igual."). Diego concordou e perguntou onde ficaria o worker; Bruno propôs `src/worker.ts` como entry point separada (consistente com a decisão de processo separado do [ADR-002](./ADR-002-worker-processo-separado-polling.md)), com a lógica de processamento em si residindo dentro do módulo, em um arquivo como `webhook.worker.ts` ou `webhook.processor.ts` ([09:28] Bruno). Diego concordou.

Bruno trouxe então o padrão de tratamento de erros: o projeto já tem uma classe `AppError` e subclasses específicas com código próprio, como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`. Ele propôs seguir o mesmo modelo para o módulo de webhooks, com códigos usando o prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) ([09:28] Bruno). Larissa confirmou o prefixo `WEBHOOK_` para todo o módulo ([09:29] Larissa). Bruno acrescentou que o logger Pino, já usado no projeto inteiro, não precisa de nenhuma adição, e que o middleware de erro centralizado já trata `AppError`, `ZodError` e erros do Prisma — os erros do módulo de webhooks serão capturados por esse middleware sem qualquer alteração nele ([09:29] Bruno).

Diego perguntou sobre a infraestrutura compartilhada do Prisma: o worker abre o mesmo `PrismaClient` da API ou um separado? Bruno esclareceu que deve ser uma instância separada, já que `PrismaClient` é escopado por processo — mesmo banco e mesma `DATABASE_URL`, mas instância nova, porque o worker é outro processo Node ([09:29]–[09:30] Diego/Bruno), reforçando a decisão já tomada no [ADR-002](./ADR-002-worker-processo-separado-polling.md). Larissa fechou a decisão, listando o conjunto do que seria reaproveitado: `AppError`, Pino, error middleware, padrão de módulos, padrão de schemas Zod e padrão de códigos de erro ([09:30] Larissa: "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros.").

Nenhum participante propôs explicitamente, durante a reunião, criar convenções próprias e independentes para o módulo de webhooks — a discussão partiu direto da proposta de Bruno de seguir o padrão existente, sem debate sobre alternativas. A alternativa de não reaproveitar esses padrões é, portanto, tratada abaixo como uma alternativa **plausível e implicitamente descartada**, não como uma proposta que foi de fato verbalizada e rejeitada na call.

## Decisão

O módulo de webhooks reaproveita integralmente os padrões estruturais e de infraestrutura já estabelecidos no restante da aplicação, em vez de introduzir convenções próprias:

1. **Estrutura de módulo**: `src/modules/webhooks/` segue o mesmo padrão de organização usado pelos demais domínios (controller, service, repository, routes, schemas), no mesmo formato observado, por exemplo, em `src/modules/customers/customer.controller.ts`, `src/modules/customers/customer.service.ts`, `src/modules/customers/customer.repository.ts`, `src/modules/customers/customer.routes.ts` e `src/modules/customers/customer.schemas.ts` — este último conjunto de arquivos não foi citado nominalmente na reunião, mas representa o padrão estrutural descrito verbalmente por Bruno em [09:27], identificado por exploração direta do código-fonte.
2. **Worker**: entry point separada em `src/worker.ts` (consistente com [ADR-002](./ADR-002-worker-processo-separado-polling.md)); a lógica de processamento reside dentro do módulo (`webhook.worker.ts` ou `webhook.processor.ts`) ([09:28] Bruno).
3. **Erros**: novas classes de erro do módulo de webhooks estendem `AppError`, definida em `src/shared/errors/app-error.ts`, seguindo o mesmo padrão das subclasses existentes em `src/shared/errors/http-errors.ts` (ex.: `InsufficientStockError`, `InvalidStatusTransitionError`) e exportadas via `src/shared/errors/index.ts`. Todos os códigos de erro do módulo usam o prefixo **`WEBHOOK_`** (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) ([09:28]–[09:29] Bruno/Larissa).
4. **Error middleware**: nenhuma alteração no middleware centralizado em `src/middlewares/error.middleware.ts` — ele já captura instâncias de `AppError`, `ZodError` e erros conhecidos do Prisma (`PrismaClientKnownRequestError`), e os erros `WEBHOOK_*` são tratados automaticamente por já serem subclasses de `AppError` ([09:29] Bruno).
5. **Autenticação e autorização**: os middlewares `authenticate` e `requireRole`, definidos em `src/middlewares/auth.middleware.ts`, são reaproveitados sem alteração para proteger os endpoints do módulo de webhooks. A aplicação concreta de `requireRole` ao endpoint de replay de DLQ foi decidida em discussão posterior ([09:35]–[09:36]) e está registrada separadamente, mas o reuso do middleware em si é parte desta decisão de reaproveitamento de padrões.
6. **Logger**: reuso do logger Pino já configurado em `src/shared/logger/index.ts`, sem qualquer configuração adicional específica para o módulo ([09:29] Bruno).
7. **Acesso a dados no worker**: o worker instancia sua própria instância de `PrismaClient`, apontando para o mesmo banco/`DATABASE_URL` da API, respeitando o fato de que `PrismaClient` é escopado por processo Node ([09:29]–[09:30] Diego/Bruno).

## Alternativas Consideradas

### Criar convenções próprias de módulo, erro e infraestrutura para webhooks

Nenhum participante propôs esta alternativa explicitamente durante a reunião — ela não foi verbalizada como uma proposta concorrente. Ainda assim, é a alternativa natural que a decisão de reuso rejeita implicitamente: o módulo de webhooks poderia ter sua própria estrutura de pastas, sua própria hierarquia de classes de erro (sem herdar de `AppError`), seu próprio middleware de tratamento de erro, e até sua própria instância de logging, dado que webhooks têm características distintas dos demais domínios (é o único módulo com um processo worker associado, por exemplo).

**Trade-off do descarte (inferido a partir da decisão tomada):** convenções próprias dariam ao módulo de webhooks liberdade total de design, sem restrições herdadas de decisões tomadas para outros domínios (como o formato de código de erro ou a forma como o error middleware está estruturado). O custo seria duplicar infraestrutura já madura no projeto (tratamento de erro, logging, autenticação), aumentar a curva de aprendizado para quem já conhece a codebase e criar dois estilos de código dentro do mesmo repositório — exatamente o tipo de inconsistência que a decisão registrada em [09:30] Larissa buscou evitar.

## Consequências

### Positivas

- Qualquer desenvolvedor já familiarizado com os módulos existentes (`customers`, `orders`, `products`, `users`) reconhece imediatamente a estrutura do módulo `webhooks`, reduzindo a curva de aprendizado e o tempo de revisão de código.
- O middleware de erro centralizado (`src/middlewares/error.middleware.ts`) processa os erros do módulo de webhooks sem exigir nenhuma alteração — o prefixo `WEBHOOK_*` nos códigos de erro é suficiente para diferenciar a origem do erro nas respostas HTTP e nos logs.
- Reuso de `authenticate`/`requireRole` (`src/middlewares/auth.middleware.ts`) e do logger Pino (`src/shared/logger/index.ts`) evita reimplementar autenticação, autorização e logging — infraestrutura já testada e em produção nos demais módulos.
- Consistência de padrão de schemas Zod entre módulos facilita a manutenção de validações e a geração de tipos TypeScript inferidos (`z.infer`), como já ocorre em `src/modules/customers/customer.schemas.ts`.

### Negativas

- O módulo de webhooks fica **acoplado a decisões de design tomadas originalmente para outros domínios** (orders, customers, products), que podem não ser as ideais para as particularidades de webhooks — por exemplo, o padrão atual de módulo (`controller`/`service`/`repository`) foi pensado para domínios CRUD simples, sem um componente de processamento assíncrono contínuo (worker) associado; não há, na reunião, uma reflexão explícita sobre se esse padrão se encaixa perfeitamente também para a lógica do worker, apenas a decisão de que a lógica de processamento fica "dentro do módulo" ([09:28] Bruno).
- Qualquer limitação ou convenção discutível já existente nos padrões atuais (ex.: estrutura de `AppError`, forma como o error middleware trata Prisma) é herdada automaticamente pelo módulo de webhooks, mesmo que uma solução diferente pudesse ser mais adequada especificamente para o domínio de notificações externas.
- Evoluir os padrões compartilhados (ex.: mudar a estrutura de `AppError` ou do error middleware) no futuro passa a exigir considerar o impacto sobre todos os módulos que os reaproveitam, incluindo webhooks — reduzindo a liberdade de evolução isolada desse módulo específico.
