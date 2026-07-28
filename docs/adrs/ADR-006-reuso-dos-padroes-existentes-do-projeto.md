# ADR-006: Reuso dos Padrões Existentes do Projeto

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

O "Sistema de Webhooks de Notificação de Pedidos" será adicionado a um OMS existente em Node.js + TypeScript (Express, Prisma, MySQL). A base de código já expõe um padrão claro por domínio (controller/service/repository/routes/schemas) e uma infraestrutura transversal madura de erros, autenticação, logging e resposta HTTP. Ao propor a feature, Bruno observou que "O middleware de erro centralizado já trata AppError, Zod e Prisma. Vai pegar nossos erros sem precisar mudar nada." `[09:29] Bruno`, e ainda antes já mapeava o padrão de módulos e o template de nomes de erro `[09:27] Bruno`, `[09:28] Bruno`.

A questão é: introduzimos novos frameworks/infra para os webhooks, ou construímos a feature reaproveitando ao máximo as convenções já estabelecidas?

## Decisão

Construir a feature de webhooks **reutilizando ao máximo** as convenções existentes, sem introduzir novos frameworks ou infraestrutura. Os webhooks passam a ser um módulo como os demais — `src/modules/webhooks/` — com códigos de erro prefixados por `WEBHOOK_`. Larissa consolidou: "reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros." `[09:30] Larissa`.

Componentes reais reaproveitados:

- **Padrão de módulo** (`src/modules/*`): cada módulo tem `{nome}.controller.ts`, `{nome}.service.ts`, `{nome}.repository.ts`, `{nome}.routes.ts` e `{nome}.schemas.ts` (referência: `src/modules/orders/order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts`, `order.schemas.ts`). O novo `src/modules/webhooks/` segue exatamente essa forma.
- **Hierarquia de erros**: `src/shared/errors/app-error.ts` (`AppError` base com `statusCode`, `errorCode`, `details`) e `src/shared/errors/http-errors.ts` (subclasses como `NotFoundError`, `ConflictError`, `InvalidStatusTransitionError`). Os novos erros `WEBHOOK_*` estendem essas classes com códigos em `UPPERCASE_SNAKE_CASE` — ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` `[09:28] Bruno`. O template de nome vem de `InvalidStatusTransitionError` / código `INVALID_STATUS_TRANSITION` `[09:28] Bruno`.
- **Handler central de erros**: `src/middlewares/error.middleware.ts` — já formata `AppError`/Zod/Prisma no envelope `{ error: { code, message, details } }` e absorve os novos erros de webhook sem alteração alguma `[09:29] Bruno`.
- **Autenticação/roles**: `src/middlewares/auth.middleware.ts` — reuso de `authenticate` e `requireRole('ADMIN')` (função em `auth.middleware.ts:49`) nos endpoints administrativos e de replay `[09:36] Larissa`.
- **Validação**: `src/middlewares/validate.middleware.ts` + padrão Zod `*.schemas.ts` para validar a entrada dos webhooks.
- **Logger**: `src/shared/logger/index.ts` — reuso do Pino existente (com sua config de redaction); nada novo para logging `[09:29] Bruno`.
- **Envelope de resposta + paginação**: `src/shared/http/response.ts` (`paginated()` em `response.ts:22`) para endpoints de listagem (ex.: entregas/deliveries).
- **Composição de rotas**: `src/routes/index.ts` (`buildApiRouter`) + factory por módulo (`buildXxxRouter(controller)`); adicionar `router.use('/webhooks', buildWebhookRouter(...))`.
- **Persistência**: `prisma/schema.prisma` + `src/config/database.ts` (`createPrismaClient`) — novos models de webhook via nova migration Prisma, sem novo datastore.
- **Config**: `src/config/env.ts` — env validado por Zod; variáveis de webhook são adicionadas aqui.

## Alternativas Consideradas

### Introduzir novo logging/infra/framework para o módulo de webhooks — descartada

Cogitou-se adotar uma stack própria (novo logger, nova camada de HTTP client/infra ou um micro-framework dedicado) para os webhooks. Rejeitada explicitamente por Bruno: "Não vamos botar nada novo" `[09:29] Bruno`. **Trade-off:** aumentaria a carga cognitiva do time, adicionaria dependências e produziria uma base inconsistente, na qual um mesmo comportamento (erros, auth, logs) teria duas formas de ser feito.

## Consequências

### Positivas

- Base de código consistente; um módulo novo é indistinguível dos existentes.
- Baixo custo de onboarding — quem já conhece `src/modules/orders/` conhece webhooks.
- Entrega mais rápida: erro, autenticação e logging "simplesmente funcionam" via middleware existente.
- Revisão de código facilitada: os revisores já dominam os padrões.

### Negativas e Trade-offs

- O módulo de webhooks herda quaisquer limitações dos padrões atuais.
- Algumas necessidades específicas de webhooks não se encaixam no formato padrão request/response de um módulo — notadamente o processo worker separado (ADR-002), o retry/DLQ (ADR-003) e a outbox transacional (ADR-001). Esses pontos exigem convenções que vão além do template de módulo e são tratados nos ADRs correspondentes.

## Referências

- [ADR-001: Outbox transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002: Worker em processo separado com polling](./ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- Transcrição: `[09:27] Bruno`, `[09:28] Bruno`, `[09:29] Bruno`, `[09:30] Larissa`, `[09:36] Larissa`
- Código: `src/modules/orders/`, `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`, `src/middlewares/error.middleware.ts`, `src/middlewares/auth.middleware.ts`, `src/middlewares/validate.middleware.ts`, `src/shared/logger/index.ts`, `src/shared/http/response.ts`, `src/routes/index.ts`, `prisma/schema.prisma`, `src/config/database.ts`, `src/config/env.ts`
