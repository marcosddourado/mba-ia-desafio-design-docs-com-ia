# FDD — Sistema de Webhooks de Notificação de Pedidos

> **Documento:** Feature Design Document (FDD)
> **Feature:** Sistema de Webhooks de Notificação de Pedidos (outbound) para o Order Management System (OMS)
> **Altitude:** Implementação. Este é o documento mais profundo do pacote — descreve schema de banco, contratos de endpoint, payload, algoritmo de assinatura, laço do worker, retry/DLQ e mapa de arquivos, em nível acionável por um agente/engenheiro. O "porquê/o quê" está no [PRD](PRD.md); a visão de arquitetura no [RFC](RFC.md); as decisões pontuais nos [ADRs](adrs/).
> **Fontes de rastreabilidade:** transcrição (`TRANSCRICAO.md`, citada como `[hh:mm] Nome`) e código-fonte existente (caminhos reais). **Restrição absoluta:** este documento é projeto; nenhum arquivo em `src/`, `prisma/` ou `tests/` foi alterado.

---

## 1. Contexto, motivação e objetivo técnico

### 1.1 Contexto e motivação técnica

A transação de mudança de status de pedido (`changeStatus`, `src/modules/orders/order.service.ts:126-179`) já é pesada: dentro do mesmo `prisma.$transaction` ela atualiza `orders`, insere em `order_status_history` e ajusta o estoque dos produtos do pedido. Acrescentar uma chamada HTTP síncrona no meio dessa transação faria com que **um cliente lento travasse a mudança de status de outros pedidos**, e um cliente fora do ar forçaria a escolha ruim de dar rollback numa mudança de status legítima `[09:04] Bruno`. Por isso a emissão síncrona está descartada e adota-se o padrão **outbox**: dentro da mesma transação SQL grava-se o evento numa tabela; se a transação comita, o evento existe; se dá rollback, ele some junto — sem inconsistência possível `[09:06] Diego`. A entrega efetiva (HTTP) fica a cargo de um processo separado, o que também atende ao requisito de negócio de latência: para os clientes, **qualquer atraso abaixo de 10 segundos já é "tempo real"** `[09:02] Marcos`, folga suficiente para um worker em polling. O "porquê/o quê" de produto está no [PRD](PRD.md); a visão de arquitetura no [RFC](RFC.md).

### 1.2 Objetivo técnico e escopo

Adicionar ao OMS (Node.js + TypeScript, Express, Prisma, MySQL) um subsistema de **webhooks outbound** que:

1. grava um evento na tabela **outbox** (`webhook_outbox`) **dentro da mesma transação** de `changeStatus` (`src/modules/orders/order.service.ts:131`), garantindo atomicidade entre mudança de status e emissão do evento `[09:06] Diego` / `[09:40] Bruno`;
2. entrega o evento via HTTP POST assinado (HMAC-SHA256) por um **worker em processo separado** (`src/worker.ts`, novo) que faz *polling* a cada 2s `[09:09] Diego` / `[09:11] Larissa`;
3. reprocessa falhas com **backoff exponencial (5 tentativas)** e, esgotadas, move para a **DLQ** (`webhook_dead_letter`) `[09:15] Diego` / `[09:17] Diego`;
4. expõe um módulo `src/modules/webhooks/` com CRUD de endpoints, histórico de entregas e replay de DLQ, reusando integralmente os padrões do projeto `[09:30] Larissa`.

Fora de escopo (detalhado no [PRD §5.2](PRD.md)): rate limiting de saída, e-mail em falhas repetidas, painel visual, múltiplos workers, arquivamento de linhas antigas, endurecimento de roles do CRUD `[09:38] Diego` / `[09:37] Larissa` / `[09:40] Larissa` / `[09:12] Diego` / `[09:08] Diego` / `[09:37] Sofia`.

---

## 2. Visão de componentes

```
                         API (src/server.ts)                  Worker (src/worker.ts — NOVO)
  ┌───────────────────────────────────────────┐        ┌────────────────────────────────────────┐
  │ orders.changeStatus (order.service.ts:131) │        │ loop a cada 2s (POLL_INTERVAL_MS=2000)   │
  │   prisma.$transaction:                      │        │  1. SELECT outbox pendentes (batch)      │
  │     update order + history + stock          │        │  2. render + HMAC (X-Signature)          │
  │     publishWebhookEvent(tx, ...)  ──────────┼──┐     │  3. HTTP POST (timeout 10s)              │
  │       (filtra assinantes + snapshot)        │  │     │  4. sucesso → delivered + log delivery   │
  │                                             │  │     │     falha  → agenda retry / → DLQ        │
  │ webhooks.controller/service/repository      │  │     └────────────────────┬───────────────────┘
  │   CRUD endpoints, deliveries, replay DLQ    │  │                          │
  └───────────────────────────────────────────┘  │                          │
                                                  ▼                          ▼
                                      MySQL (Prisma, mesmo datastore — sem nova infra)
        webhook_endpoint · webhook_outbox · webhook_delivery · webhook_dead_letter
```

- **API** e **Worker** compartilham o mesmo banco e a mesma stack Prisma, mas são **instâncias/processos independentes** — o worker precisa sobreviver a restart da API `[09:11] Diego` / `[09:30] Bruno`. Ver [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md).
- Toda a superfície síncrona (CRUD, histórico, replay) é um **módulo comum** em `src/modules/webhooks/`, seguindo o template `controller/service/repository/routes/schemas` de `src/modules/orders/` `[09:27] Bruno` / `[09:30] Larissa`. Ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

---

## 3. Modelo de dados (Prisma / MySQL)

Novos models a adicionar em `prisma/schema.prisma` via **nova migration** (sem novo datastore) `[09:07] Diego`. Convenções seguem as dos models existentes: PK `String @id @default(uuid()) @db.Char(36)`, `@@map` para snake_case, `createdAt/updatedAt`, índices explícitos (ver `Order` em `prisma/schema.prisma:74-97`).

```prisma
enum WebhookOutboxStatus {
  PENDING      // aguardando entrega
  DELIVERED    // entregue com 2xx
  FAILED       // falhou; aguardando próxima tentativa (nextAttemptAt)
  DEAD         // esgotou tentativas; espelhado em webhook_dead_letter
}

model WebhookEndpoint {
  id            String   @id @default(uuid()) @db.Char(36)
  customerId    String   @db.Char(36)
  url           String   @db.VarChar(2048)          // https-only (validado no schema Zod)
  description   String?  @db.VarChar(255)
  subscribedStatuses Json                            // ex.: ["SHIPPED","DELIVERED"]  [09:33] Marcos
  secret        String   @db.VarChar(128)           // secret ATIVO (redigido em log)
  previousSecret String? @db.VarChar(128)           // secret anterior na janela de rotação
  previousSecretExpiresAt DateTime?                  // fim do grace period (24h)  [09:21] Sofia
  active        Boolean  @default(true)
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id])
  deliveries WebhookDelivery[]

  @@index([customerId])
  @@index([active])
  @@map("webhook_endpoint")
}

model WebhookOutbox {
  id           String              @id @default(uuid()) @db.Char(36)
  eventId      String              @unique @db.Char(36)   // = X-Event-Id (UUID)  [09:25] Diego
  eventType    String              @db.VarChar(64)        // "order.status_changed"
  endpointId   String              @db.Char(36)           // destinatário já resolvido na inserção
  orderId      String              @db.Char(36)
  payload      Json                                        // snapshot congelado  (ADR-007)
  status       WebhookOutboxStatus @default(PENDING)
  attempts     Int                 @default(0)
  nextAttemptAt DateTime           @default(now())         // quando o worker pode tentar de novo
  lastError    String?             @db.Text
  createdAt    DateTime            @default(now())
  updatedAt    DateTime            @updatedAt

  @@index([status, nextAttemptAt])   // índice que dirige o polling  [09:08] Diego
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  endpointId     String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int                                       // nº da tentativa (1..5)
  success        Boolean
  requestBody    Json                                      // payload enviado  [09:34] Marcos
  responseStatus Int?                                      // HTTP status recebido
  responseBody   String?  @db.Text                         // resposta (truncada p/ armazenamento)
  durationMs     Int                                       // tempo de resposta  [09:34] Marcos
  createdAt      DateTime @default(now())

  endpoint WebhookEndpoint @relation(fields: [endpointId], references: [id])

  @@index([endpointId, createdAt])   // histórico "últimas ~100" por endpoint
  @@index([eventId])
  @@map("webhook_delivery")
}

model WebhookDeadLetter {
  id           String   @id @default(uuid()) @db.Char(36)
  outboxId     String   @db.Char(36)
  eventId      String   @db.Char(36)
  endpointId   String   @db.Char(36)
  payload      Json
  attempts     Int                                         // total de tentativas feitas (5)
  lastError    String?  @db.Text
  movedAt      DateTime @default(now())
  replayedAt   DateTime?                                   // preenchido no replay
  replayedById String?  @db.Char(36)                       // auditoria: quem executou  [09:36] Sofia

  @@index([endpointId])
  @@map("webhook_dead_letter")
}
```

Adicionar a relação inversa `webhooks WebhookEndpoint[]` no model `Customer` (`prisma/schema.prisma:40`).

**Notas de projeto:**
- `subscribedStatuses` como `Json` (lista de `OrderStatus`); a validação de que cada item pertence ao enum `OrderStatus` (`prisma/schema.prisma:16-23`) é feita no schema Zod, não no banco.
- `attempts`/`nextAttemptAt` na própria outbox evitam uma tabela de agendamento separada; o índice `(status, nextAttemptAt)` é o que o worker varre. Ver [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).
- Não há tabela de arquivamento — arquivar linhas entregues (~30d) está fora de escopo `[09:08] Diego`.

---

## 4. Ponto de integração na transação (`publishWebhookEvent`)

A emissão ocorre **dentro** de `changeStatus` (`src/modules/orders/order.service.ts:126-179`), logo após `tx.order.update` e `tx.orderStatusHistory.create` (linhas 158-167) e **antes** do `refreshed`/commit. Integração por **função pura**, recebendo o `tx` da transação corrente — sem injetar um repository inteiro no `OrderService` `[09:41] Bruno` / `[09:41] Diego`. Ver [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md).

```ts
// src/modules/webhooks/webhook.outbox.ts  (NOVO)
// Chamada dentro do $transaction de changeStatus, com o tx atual.
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: OrderSnapshotInput,   // dados frescos já disponíveis na tx (from/to + order)
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  // 1. FILTRAGEM NA INSERÇÃO (ADR-007): só grava se algum endpoint ativo do customer
  //    assina toStatus. Sem assinante => nada é inserido (outbox enxuta).  [09:34] Bruno
  const endpoints = await tx.webhookEndpoint.findMany({
    where: { customerId: order.customerId, active: true },
  });
  const targets = endpoints.filter((e) =>
    (e.subscribedStatuses as string[]).includes(toStatus),
  );
  if (targets.length === 0) return;

  // 2. SNAPSHOT congelado do payload (ADR-007) — o worker NÃO relê o pedido depois.  [09:52] Larissa
  for (const endpoint of targets) {
    const eventId = randomUUID();
    const payload = buildEventPayload(eventId, order, fromStatus, toStatus); // ver §6
    assertPayloadWithin64KB(payload);   // > 64KB => WEBHOOK_PAYLOAD_TOO_LARGE  [09:24] Diego
    await tx.webhookOutbox.create({
      data: {
        eventId,
        eventType: 'order.status_changed',
        endpointId: endpoint.id,
        orderId: order.id,
        payload,
        status: 'PENDING',
        nextAttemptAt: new Date(),
      },
    });
  }
}
```

**Chamada mínima a adicionar em `order.service.ts` (apenas ilustrativa — não implementada):** uma linha `await publishWebhookEvent(tx, refreshed ?? order, from, to)` dentro do `$transaction`, após o histórico. Se qualquer `create` da outbox lançar (ex.: payload > 64KB), a exceção propaga e o `$transaction` faz **rollback** — status não muda sem evento `[09:40] Bruno`. Um endpoint com URL válida mas payload gigante é situação de erro de programação/contrato, não de runtime do cliente; a validação de 64KB protege contra isso.

> **Trade-off registrado:** uma linha de outbox **por endpoint assinante** (não uma linha compartilhada) simplifica retry/entrega independente por destinatário, ao custo de duplicar o snapshot quando vários endpoints do mesmo customer assinam o mesmo status. Aceito por simplicidade; alternativa (1 evento → N entregas) fica como evolução.

---

## 5. Worker de entrega (`src/worker.ts` + `webhook.dispatcher`)

Novo entry-point análogo a `src/server.ts`, iniciado por `npm run worker` `[09:11] Larissa`. Ver [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md).

### 5.1 Laço de polling

```
loop (a cada POLL_INTERVAL_MS = 2000):
  batch = SELECT * FROM webhook_outbox
          WHERE status IN ('PENDING','FAILED') AND nextAttemptAt <= now()
          ORDER BY createdAt ASC          -- ordering por order_id via created_at (single-worker)  [09:13] Diego
          LIMIT BATCH_SIZE                 -- batch pequeno  [09:09] Diego
  for evento in batch:
      deliver(evento)                      -- §5.2
```

- **Piso de latência ≈ 2s**, teto normal < 10s ponta a ponta `[09:02] Marcos` / `[09:10] Larissa`.
- `ORDER BY createdAt ASC` mais **single-worker** preserva a ordem por `order_id` sem lock; múltiplos workers/ordering global é **problema do futuro** `[09:12] Diego` / `[09:13] Diego`.
- **Isolamento de concorrência (recomendação de projeto):** marcar as linhas do batch como "em processamento" (ex.: `UPDATE ... SET nextAttemptAt = now() + LOCK_LEASE` antes de enviar) ou usar `SELECT ... FOR UPDATE SKIP LOCKED` na leitura, deixando o caminho pronto para escalar sem reentrega concorrente. Enquanto single-worker, é salvaguarda barata.

### 5.2 Entrega de um evento

```
deliver(evento):
  endpoint = webhook_endpoint[evento.endpointId]
  se endpoint ausente/inativo: marca DELIVERED-skip (log) e retorna
  body      = JSON.stringify(evento.payload)     -- snapshot congelado
  headers   = buildHeaders(endpoint, evento, body)   -- §6.2 (HMAC)
  t0 = now()
  resp = HTTP POST endpoint.url, body, headers, timeout = HTTP_TIMEOUT_MS (10000)   [09:42] Diego
  dur = now() - t0
  registra WebhookDelivery{ attempt=evento.attempts+1, success, responseStatus, responseBody(trunc), durationMs=dur }
  se resp.status in 2xx:
      outbox.status = DELIVERED
  senão (status != 2xx, timeout, erro de rede):
      onFailure(evento, motivo)              -- §7
```

- **Timeout de 10s** conta como falha e alimenta o retry `[09:42] Diego`.
- Cada tentativa gera **uma linha `webhook_delivery`** — é a base do histórico consultável (`GET .../deliveries`) `[09:34] Marcos`.
- O worker reusa o **logger Pino** (`src/shared/logger/index.ts`) `[09:29] Bruno`; como requisito de projeto, `secret`/`X-Signature` **nunca** devem ser logados — a lista `redact` atual cobre `authorization`/`token`/`password`, e deve ser estendida com `secret` para este módulo (derivado de `[09:22] Diego`, vazamento de secret em log). Ver [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).

---

## 6. Contrato de evento (payload + headers)

### 6.1 Payload (JSON, snapshot congelado — ADR-007)

Campos conforme `[09:43] Diego`; **exclui `items`** para não inflar (consumidor busca detalhe via `GET /orders/:id`).

```json
{
  "event_id": "3f2a...-uuid",
  "event_type": "order.status_changed",
  "timestamp": "2026-07-25T12:34:56.000Z",
  "order_id": "…-uuid",
  "order_number": "ORD-000123",
  "customer_id": "…-uuid",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "total_cents": 154900
}
```

- `event_id` é o mesmo do header `X-Event-Id` e da coluna `webhook_outbox.eventId` (chave de dedup at-least-once) `[09:25] Diego`. Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- `from_status`/`to_status` derivam das transições de `src/modules/orders/order.status.ts`.
- **Limite: 64KB.** Acima disso → erro `WEBHOOK_PAYLOAD_TOO_LARGE`, não truncamento `[09:23] Sofia` / `[09:24] Diego`.

### 6.2 Headers de entrega

| Header | Conteúdo | Fonte |
|--------|----------|-------|
| `Content-Type` | `application/json` | — |
| `X-Event-Id` | UUID do evento (dedup) | `[09:25] Diego` |
| `X-Timestamp` | timestamp de envio (ISO 8601) — anti-replay | `[09:44] Diego` |
| `X-Signature` | `sha256=` + HMAC-SHA256 do **corpo** com o secret do endpoint | `[09:20] Sofia` |

### 6.3 Algoritmo de assinatura (HMAC-SHA256)

```ts
// src/modules/webhooks/webhook.signing.ts  (NOVO) — usa node:crypto (sem dependência nova)
export function signBody(secret: string, rawBody: string): string {
  return 'sha256=' + createHmac('sha256', secret).update(rawBody, 'utf8').digest('hex');
}
```

- Assina-se o **corpo exatamente como enviado** (`rawBody`), para o cliente recomputar byte-a-byte `[09:20] Sofia`.
- **Rotação com grace period de 24h** (`[09:21] Sofia` / `[09:22] Diego`): ao rotacionar, o secret atual vira `previousSecret` com `previousSecretExpiresAt = now()+24h` e um novo `secret` é gerado. Durante a janela, **o envio assina com o secret novo**; a documentação do portal orienta o cliente a aceitar assinatura válida por *qualquer* secret ativo (novo **ou** anterior não expirado). Isso permite trocar sem downtime. Após 24h, `previousSecret` é ignorado.
- **URL https-only:** validada no schema Zod (§8.2); URL não-https → `WEBHOOK_INVALID_URL` `[09:23] Sofia`.
- Secrets nunca devem ir para log: reusa-se o mecanismo `redact` do Pino (`src/shared/logger/index.ts`, hoje com `authorization`/`token`/`password`), estendendo-o com `secret` para este módulo `[09:29] Bruno` (derivado de `[09:22] Diego`).

---

## 7. Retry, backoff e DLQ

Ver [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).

**Agenda fixa de backoff (5 tentativas, ≈15h):** `[09:17] Diego`

| Tentativa | Espera até a próxima | `nextAttemptAt` = falha + |
|-----------|----------------------|---------------------------|
| 1 → 2 | 1 minuto | +1m |
| 2 → 3 | 5 minutos | +5m |
| 3 → 4 | 30 minutos | +30m |
| 4 → 5 | 2 horas | +2h |
| 5 → (DLQ) | 12 horas | +12h, depois DEAD |

```
onFailure(evento, motivo):
  evento.attempts += 1
  evento.lastError = motivo
  se evento.attempts >= 5:
      evento.status = 'DEAD'
      INSERT webhook_dead_letter { outboxId, eventId, endpointId, payload, attempts, lastError }
  senão:
      evento.status = 'FAILED'
      evento.nextAttemptAt = now() + BACKOFF[evento.attempts]   // 1m/5m/30m/2h/12h
```

- `BACKOFF = [1m, 5m, 30m, 2h, 12h]` é **constante testável** (ver §11) `[09:17] Diego`.
- Item na DLQ é **reprocessável por ADMIN** (§8.1, replay) `[09:18] Diego` / `[09:35] Diego`.
- Rate limiting de saída (rajada de status changes) permanece **ponto em aberto** — observar e decidir depois `[09:39] Diego` / `[09:39] Larissa`.

---

## 8. Módulo síncrono `src/modules/webhooks/`

Estrutura idêntica ao template de `src/modules/orders/` `[09:27] Bruno` / `[09:30] Larissa` (ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)):

```
src/modules/webhooks/
  webhook.controller.ts   webhook.service.ts   webhook.repository.ts
  webhook.routes.ts       webhook.schemas.ts
  webhook.outbox.ts       webhook.signing.ts   webhook.errors.ts   (auxiliares)
```

Montagem em `src/routes/index.ts` (`buildApiRouter`): `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))`, seguindo o factory por módulo já existente. Base: `/api/v1`.

### 8.1 Endpoints

| Método & rota | Descrição | Auth | Rastreabilidade |
|---------------|-----------|------|-----------------|
| `POST /api/v1/webhooks` | Cadastra endpoint; **gera** e retorna o `secret` (única vez) | `authenticate` | `[09:31] Marcos` |
| `PATCH /api/v1/webhooks/:id` | Edita url/descrição/`subscribedStatuses`/`active` | `authenticate` | `[09:33] Bruno` |
| `DELETE /api/v1/webhooks/:id` | Remove endpoint | `authenticate` | `[09:33] Bruno` |
| `GET /api/v1/webhooks?customerId=` | Lista endpoints do customer (paginado) | `authenticate` | `[09:33] Bruno` |
| `POST /api/v1/webhooks/:id/rotate-secret` | Rotaciona secret (grace 24h); retorna novo secret | `authenticate` | `[09:21] Sofia` |
| `GET /api/v1/webhooks/:id/deliveries` | Histórico de entregas (~últimas 100: sucesso/falha, payload, response, `durationMs`) | `authenticate` | `[09:34] Marcos` |
| `GET /api/v1/webhooks/dead-letters` | Lista itens da DLQ (paginado) | `authenticate` + `requireRole('ADMIN')` | `[09:35] Diego` |
| `POST /api/v1/webhooks/dead-letters/:id/replay` | Reprocessa item da DLQ; grava `replayedById` (auditoria) | `authenticate` + `requireRole('ADMIN')` | `[09:35] Diego` / `[09:36] Sofia` |

- **Auth:** reuso de `authenticate` e `requireRole('ADMIN')` de `src/middlewares/auth.middleware.ts` (fábrica em `auth.middleware.ts:49`). CRUD fica no autenticado genérico — endurecimento de roles é postergado `[09:37] Sofia`. Replay e leitura da DLQ exigem **ADMIN** `[09:36] Larissa`.
- **Listagens** usam o envelope `paginated()` de `src/shared/http/response.ts` (`response.ts:22`).
- **Replay** (`POST .../replay`): recria uma linha em `webhook_outbox` (`status=PENDING`, `attempts=0`, `nextAttemptAt=now()`) a partir do payload da DLQ, marca `webhook_dead_letter.replayedAt/replayedById = req.user.id` e retorna 202. O worker entrega no próximo ciclo. A auditoria de "quem executou" é obrigatória `[09:36] Sofia`.

#### Exemplos de contrato (request/response + status codes)

**1) `POST /api/v1/webhooks`** — cadastra endpoint; secret devolvido **uma única vez**. `[09:31] Marcos`

```http
POST /api/v1/webhooks
Authorization: Bearer <jwt>
Content-Type: application/json

{
  "customerId": "b1e7...-uuid",
  "url": "https://cliente.example.com/hooks/oms",
  "description": "Integração Atlas Comercial",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"]
}
```
```http
201 Created
{
  "id": "c9a2...-uuid",
  "customerId": "b1e7...-uuid",
  "url": "https://cliente.example.com/hooks/oms",
  "subscribedStatuses": ["SHIPPED", "DELIVERED"],
  "secret": "whsec_9f3c8b...(mostrado só agora)",
  "active": true,
  "createdAt": "2026-07-25T12:00:00.000Z"
}
```
Erros: `422` `WEBHOOK_INVALID_URL` (URL não-https) `[09:23] Sofia`; `422` `VALIDATION_ERROR` (Zod, ex.: `subscribedStatuses` vazio).

**2) `POST /api/v1/webhooks/:id/rotate-secret`** — rotaciona com grace period de 24h. `[09:21] Sofia`

```http
POST /api/v1/webhooks/c9a2.../rotate-secret
Authorization: Bearer <jwt>
```
```http
200 OK
{
  "id": "c9a2...-uuid",
  "secret": "whsec_NEW...(novo, mostrado só agora)",
  "previousSecretExpiresAt": "2026-07-26T12:00:00.000Z"
}
```
Erros: `404` `WEBHOOK_ENDPOINT_NOT_FOUND`.

**3) `GET /api/v1/webhooks/:id/deliveries?page=1&pageSize=50`** — histórico (~últimas 100). `[09:34] Marcos`

```http
GET /api/v1/webhooks/c9a2.../deliveries?page=1&pageSize=50
Authorization: Bearer <jwt>
```
```http
200 OK   (envelope de src/shared/http/response.ts:22)
{
  "data": [
    {
      "id": "d01...-uuid",
      "eventId": "3f2a...-uuid",
      "attempt": 1,
      "success": true,
      "responseStatus": 200,
      "durationMs": 143,
      "createdAt": "2026-07-25T12:00:03.000Z"
    }
  ],
  "page": 1, "pageSize": 50, "total": 1
}
```

**4) `POST /api/v1/webhooks/dead-letters/:id/replay`** — reprocessa (somente ADMIN). `[09:35] Diego` / `[09:36] Sofia`

```http
POST /api/v1/webhooks/dead-letters/f77.../replay
Authorization: Bearer <jwt-admin>
```
```http
202 Accepted
{ "outboxId": "a55...-uuid", "status": "PENDING", "replayedById": "u12...-uuid" }
```
Erros: `403` `FORBIDDEN` (não-ADMIN, via `requireRole`); `404` `WEBHOOK_DEAD_LETTER_NOT_FOUND`; `409` `WEBHOOK_ALREADY_REPLAYED`.

**5) Entrega ao cliente (contrato outbound)** — o que o cliente recebe:

```http
POST https://cliente.example.com/hooks/oms
Content-Type: application/json
X-Event-Id: 3f2a...-uuid
X-Timestamp: 2026-07-25T12:00:03.000Z
X-Signature: sha256=9c1b...

{ "event_id": "3f2a...", "event_type": "order.status_changed", "to_status": "SHIPPED", ... }
```
Resposta esperada do cliente: **2xx** = sucesso; qualquer outro status ou timeout de 10s = falha → retry (§7).

### 8.2 Validação (Zod)

Schemas em `webhook.schemas.ts`, aplicados por `src/middlewares/validate.middleware.ts` (padrão de `src/modules/orders/order.schemas.ts`):

```ts
const statusEnum = z.enum([
  'PENDING','PAID','PROCESSING','SHIPPED','DELIVERED','CANCELLED', // = OrderStatus (order.status.ts)
]);

export const createWebhookSchema = z.object({
  body: z.object({
    customerId: z.string().uuid(),
    url: z.string().url().startsWith('https://', 'URL deve ser HTTPS'),  // https-only  [09:23] Sofia
    description: z.string().max(255).optional(),
    subscribedStatuses: z.array(statusEnum).min(1),                      // filtro por status  [09:33] Marcos
  }),
});
```

### 8.3 Erros (`WEBHOOK_*`)

Estendem `AppError`/subclasses de `src/shared/errors/` (código em `UPPERCASE_SNAKE_CASE`, template de `InvalidStatusTransitionError`) e são formatados sem alteração pelo `src/middlewares/error.middleware.ts`, no envelope `{ error: { code, message, details } }` `[09:28] Bruno` / `[09:29] Bruno`.

| Código | HTTP | Situação |
|--------|------|----------|
| `WEBHOOK_ENDPOINT_NOT_FOUND` | 404 | id inexistente (estende `NotFoundError`) |
| `WEBHOOK_INVALID_URL` | 422 | URL não-https (também barrada no Zod) `[09:23] Sofia` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | payload > 64KB — não trunca `[09:24] Diego` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | replay de item inexistente |
| `WEBHOOK_ALREADY_REPLAYED` | 409 | replay de item já reprocessado (estende `ConflictError`) |

---

## 9. Configuração (env)

Adicionar a `src/config/env.ts` (Zod), sem novos serviços de infra:

| Variável | Default | Uso |
|----------|---------|-----|
| `WEBHOOK_POLL_INTERVAL_MS` | `2000` | intervalo de polling do worker `[09:09] Diego` |
| `WEBHOOK_HTTP_TIMEOUT_MS` | `10000` | timeout por entrega `[09:42] Diego` |
| `WEBHOOK_BATCH_SIZE` | `50` | tamanho do batch por ciclo (batch pequeno) `[09:09] Diego` |
| `WEBHOOK_MAX_ATTEMPTS` | `5` | tentativas antes da DLQ `[09:17] Diego` |
| `WEBHOOK_MAX_PAYLOAD_BYTES` | `65536` | teto de 64KB `[09:24] Diego` |
| `WEBHOOK_SECRET_GRACE_HOURS` | `24` | grace period de rotação `[09:21] Sofia` |

`package.json`: adicionar script `"worker": "node dist/worker.js"` (e variante dev), espelhando o script da API.

---

## 10. Fluxos de sequência

**Emissão (atômica com a mudança de status):**

```
Operador → PATCH /orders/:id/status
  OrderService.changeStatus  →  prisma.$transaction:
       update order  →  orderStatusHistory.create
       publishWebhookEvent(tx, order, from, to)
           filtra endpoints ativos que assinam `to`   (nenhum ⇒ nada gravado)
           para cada endpoint: snapshot + webhook_outbox.create(PENDING)
       commit  ⇒  order + history + eventos existem juntos  (rollback ⇒ nada)
```

**Entrega + retry:**

```
Worker (2s)  →  SELECT outbox (PENDING/FAILED, nextAttemptAt<=now) ORDER BY createdAt LIMIT N
  para cada evento:
     POST url  (headers HMAC, timeout 10s)  →  registra webhook_delivery
        2xx    ⇒ outbox.status=DELIVERED
        falha  ⇒ attempts+1; se <5 → FAILED + nextAttemptAt=+BACKOFF; se =5 → DEAD + webhook_dead_letter
```

**Replay (ADMIN):**

```
ADMIN → POST /webhooks/dead-letters/:id/replay
  valida item (senão WEBHOOK_DEAD_LETTER_NOT_FOUND / WEBHOOK_ALREADY_REPLAYED)
  cria nova webhook_outbox(PENDING, attempts=0) a partir do payload
  webhook_dead_letter.replayedAt=now(), replayedById=req.user.id   (auditoria)
  → 202; worker entrega no próximo ciclo
```

---

## 11. Integração com o sistema existente

> Seção obrigatória do desafio. Descreve como o módulo de webhooks se acopla a arquivos **reais** do código base (todos verificados como existentes; **nenhum é alterado por este documento**). Ver [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

| # | Arquivo real | Como o módulo de webhooks se integra |
|---|--------------|--------------------------------------|
| 1 | `src/modules/orders/order.service.ts` (`changeStatus`, l.126-179) | A emissão é uma chamada `await publishWebhookEvent(tx, order, from, to)` **dentro** do `prisma.$transaction` existente, logo após `tx.orderStatusHistory.create` (l.159-167). Recebe o **mesmo `tx`** — atomicidade sem novo padrão de transação `[09:40] Bruno` / `[09:41] Diego`. |
| 2 | `src/modules/orders/order.status.ts` | Fonte da verdade de `from_status`/`to_status` e do enum `OrderStatus`. O filtro de assinatura e o `subscribedStatuses` validam contra esse enum; nenhuma nova máquina de estados é criada. |
| 3 | `src/shared/errors/app-error.ts` + `src/shared/errors/http-errors.ts` | Os erros `WEBHOOK_*` (§8.3) **estendem** `AppError`/`NotFoundError`/`ConflictError`, herdando `statusCode`/`errorCode`/`details`; o template de código vem de `InvalidStatusTransitionError` `[09:28] Bruno`. |
| 4 | `src/middlewares/error.middleware.ts` | **Nenhuma alteração**: já formata `AppError`/Zod/Prisma no envelope `{ error: { code, message, details } }`; absorve os novos erros de webhook automaticamente `[09:29] Bruno`. |
| 5 | `src/middlewares/auth.middleware.ts` (`requireRole`, l.49) | `authenticate` protege todos os endpoints; `requireRole('ADMIN')` protege leitura de DLQ e replay `[09:36] Larissa`. |
| 6 | `src/shared/logger/index.ts` | Worker e módulo reusam o Pino existente `[09:29] Bruno`; a lista `redact` atual (`authorization`/`token`/`password`) deve ser estendida com `secret` para garantir que o secret nunca vaze em log (derivado de `[09:22] Diego`). |
| 7 | `src/shared/http/response.ts` (`paginated`, l.22) | Listagens (deliveries, dead-letters) usam o envelope de paginação existente. |
| 8 | `src/routes/index.ts` (`buildApiRouter`) | Registro do módulo: `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))`, seguindo o factory por módulo. |
| 9 | `prisma/schema.prisma` + `src/config/database.ts` | Novos models via **nova migration** Prisma no mesmo datastore MySQL; sem novo banco/infra `[09:07] Diego`. |
| 10 | `src/server.ts` / `src/config/env.ts` | `src/server.ts` é o **modelo** do novo entry-point `src/worker.ts`; variáveis `WEBHOOK_*` entram no schema Zod de `env.ts` (§9). |

---

## 12. Observabilidade

Toda a observabilidade reusa a infraestrutura existente (logger Pino), sem nova stack `[09:29] Bruno`.

- **Logs (Pino — `src/shared/logger/index.ts`):**
  - **API:** cadastro/edição/rotação/replay logados com o `requestId` já gerado por `src/middlewares/request-logger.middleware.ts` (header `X-Request-Id`). Replay registra `replayedById` (auditoria) `[09:36] Sofia`.
  - **Worker:** por tentativa de entrega — `eventId`, `endpointId`, `attempt`, `responseStatus`, `durationMs`, e `outcome` (`delivered`/`retry`/`dead`). `secret`/`X-Signature` **nunca** devem ser logados — via `redact` do Pino, estendido com `secret` (a lista atual cobre `authorization`/`token`/`password`) `[09:29] Bruno`.
- **Métricas (derivadas de `webhook_delivery`/`webhook_outbox`, sem novo backend):**
  - latência ponta a ponta (`webhook_outbox.createdAt` → `webhook_delivery.createdAt`) vs. alvo **<10s** `[09:02] Marcos`;
  - taxa de sucesso por endpoint (`success=true` / total);
  - profundidade da fila (`count webhook_outbox WHERE status IN (PENDING,FAILED)`);
  - itens em DLQ (`count webhook_dead_letter`) — sinal de alerta operacional;
  - distribuição de tentativas até sucesso (histograma de `attempt`).
- **Tracing / correlação:** o `X-Event-Id` (UUID) correlaciona ponta a ponta — linha da outbox, cada `webhook_delivery` e a requisição recebida pelo cliente `[09:25] Diego`. O `X-Timestamp` permite ao cliente medir *skew*/replay `[09:44] Diego`. Não há APM/OpenTelemetry nesta fase (não discutido na reunião); o `requestId` + `eventId` cobrem a correlação necessária.

---

## 13. Dependências e compatibilidade

- **Runtime existente reaproveitado:** Node.js + TypeScript, Express, **Prisma/MySQL** (mesmo datastore), **Zod**, **Pino** — sem novas dependências de infra `[09:07] Diego` / `[09:29] Bruno`. Assinatura HMAC usa `node:crypto` (nativo); UUID via `crypto.randomUUID()` (nativo).
- **Compatibilidade de banco:** aditiva — apenas **novas** tabelas (`webhook_*`) + relação inversa em `Customer`; nenhuma coluna existente é alterada. Migração *forward-only* padrão Prisma.
- **Compatibilidade de API:** aditiva — novo prefixo `/api/v1/webhooks`; rotas existentes inalteradas.
- **Dependência de comportamento do consumidor (contrato externo):** o cliente **deve** verificar `X-Signature` e **deduplicar** por `X-Event-Id` (at-least-once) — documentado no portal do desenvolvedor `[09:25] Diego` / `[09:26] Marcos`. Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- **Dependência operacional:** novo processo `src/worker.ts` a deployar/monitorar separadamente da API `[09:11] Diego`.

---

## 14. Critérios de aceite técnicos

- **AC-T1** — Ao comitar `changeStatus`, existe **1 linha `webhook_outbox` por endpoint ativo que assina o `to_status`**; se nenhum assina, **0 linhas**. Rollback ⇒ **0 linhas** `[09:40] Bruno` / `[09:34] Bruno`.
- **AC-T2** — O worker entrega eventos `PENDING`/`FAILED` com `nextAttemptAt<=now()` em ciclos de **2s**; entrega bem-sucedida (2xx) marca `DELIVERED` e grava `webhook_delivery` `[09:09] Diego`.
- **AC-T3** — Cada entrega inclui `X-Signature` (`sha256=HMAC-SHA256(secret, body)`), `X-Event-Id` e `X-Timestamp`; assinatura reproduzível pelo cliente `[09:20] Sofia`.
- **AC-T4** — Falha/timeout(10s) reagenda com backoff **1m/5m/30m/2h/12h**; na **5ª** falha o evento vai para `webhook_dead_letter` `[09:17] Diego` / `[09:42] Diego`.
- **AC-T5** — Rotação de secret mantém o secret anterior válido por **24h**; após isso, expira `[09:21] Sofia`.
- **AC-T6** — URL não-https é rejeitada com `WEBHOOK_INVALID_URL`; payload > 64KB com `WEBHOOK_PAYLOAD_TOO_LARGE` (sem truncar) `[09:23] Sofia` / `[09:24] Diego`.
- **AC-T7** — Replay de DLQ só por **ADMIN**, recria a outbox e grava `replayedById` `[09:35] Diego` / `[09:36] Sofia`.
- **AC-T8** — Latência ponta a ponta observada **< 10s** no caminho normal `[09:02] Marcos`.

---

## 15. Riscos e mitigação (nível técnico)

| Risco | Impacto | Mitigação |
|-------|---------|-----------|
| Escrita extra na transação de `changeStatus` aumenta a duração da tx | Contenção sob carga | Insert único e barato por assinante; filtro na inserção evita linhas inúteis; sem I/O de rede na tx `[09:34] Bruno` |
| Rajada de mudanças de status ⇒ rajada de POSTs (rate limiting em aberto) | Sobrecarga do cliente | Batch pequeno + polling 2s suavizam; rate limiting de saída fica como ponto observado `[09:39] Diego` |
| Single-worker: teto de throughput e ordering só por `order_id` | Escala futura | `ORDER BY createdAt`; caminho de evolução com `SKIP LOCKED`/partição por `order_id` documentado (§5.1) `[09:13] Diego` |
| Reentrega concorrente se um 2º worker subir sem lock | Duplicidade além do at-least-once | Salvaguarda de lease/`FOR UPDATE SKIP LOCKED` recomendada em §5.1 antes de escalar |
| Secret vazado em log | Exposição | `redact` do Pino a estender com `secret` (hoje cobre `token`/`authorization`); secret por endpoint isola o raio; rotação 24h `[09:21] Sofia` / `[09:22] Diego` |
| Snapshot defasado vs. estado atual do pedido | Semântica | **Por design** (verdade point-in-time); cliente busca detalhe via `GET /orders/:id` `[09:52] Larissa` |

---

## 16. Estratégia de testes (base `tests/`)

Reusa a suíte existente (ex.: `tests/orders.test.ts`).

- **Unitários:**
  - `signBody()` — vetor fixo secret+body → assinatura esperada; e verificação de assinatura por secret **novo e anterior** dentro do grace period `[09:20] Sofia` / `[09:21] Sofia`.
  - `BACKOFF` — sequência `[1m,5m,30m,2h,12h]` e transição para DEAD na 5ª falha `[09:17] Diego`.
  - `publishWebhookEvent` — filtragem: 0 assinantes ⇒ 0 linhas; N assinantes do status ⇒ N linhas; status não assinado ⇒ 0 `[09:34] Bruno`.
  - `assertPayloadWithin64KB` — payload > 64KB lança `WEBHOOK_PAYLOAD_TOO_LARGE` `[09:24] Diego`.
- **Integração:**
  - **Atomicidade:** commit de `changeStatus` ⇒ evento existe; rollback (forçar erro após o insert) ⇒ evento **não** existe `[09:40] Bruno` / `[09:06] Diego`.
  - **Entrega:** worker envia ao endpoint (mock HTTP), grava `webhook_delivery` de sucesso.
  - **Retry → DLQ:** endpoint que sempre falha ⇒ 5 tentativas com backoff ⇒ linha em `webhook_dead_letter`; replay recoloca na outbox `[09:15] Diego` / `[09:18] Diego`.
  - **Timeout de 10s** conta como falha `[09:42] Diego`.
- **Revisão de segurança obrigatória (Sofia):** reservar **≥2 dias úteis** antes do deploy, foco em HMAC e geração/rotação de secret `[09:46] Sofia`.

---

## 17. Plano de implementação (ordem sugerida)

1. **Migration Prisma** — 4 models novos + relação em `Customer` (§3).
2. **Config** — variáveis `WEBHOOK_*` em `src/config/env.ts` (§9).
3. **Núcleo de domínio** — `webhook.signing.ts`, `webhook.errors.ts`, `webhook.outbox.ts` (`publishWebhookEvent`) + testes unitários (§11).
4. **Integração na transação** — chamada de `publishWebhookEvent` dentro de `changeStatus` (`order.service.ts`) + teste de atomicidade.
5. **Worker** — `src/worker.ts` + `webhook.dispatcher` (polling, entrega, retry/DLQ) + script `npm run worker` (§5, §7).
6. **Módulo síncrono** — controller/service/repository/routes/schemas; CRUD, rotate-secret, deliveries, DLQ, replay; montagem em `src/routes/index.ts` (§8).
7. **Testes de integração** entrega/retry/DLQ/replay (§11).
8. **Revisão de segurança (Sofia)** antes do deploy.

> Estimativa comunicada: **3 sprints incluindo a revisão de segurança**, prazo de negócio **fim de novembro** `[09:46] Larissa` / `[09:45] Marcos`.

---

## 18. Referências

- **Decisões:** [ADR-001](adrs/ADR-001-outbox-transacional-no-mysql.md) · [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) · [ADR-003](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md) · [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) · [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) · [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) · [ADR-007](adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md)
- **Produto / arquitetura:** [PRD.md](PRD.md) · [RFC.md](RFC.md)
- **Código existente (contexto, não alterado):** `src/modules/orders/order.service.ts` (`changeStatus`, l.126-179) · `src/modules/orders/order.status.ts` (máquina de estados) · `src/modules/orders/order.schemas.ts` (padrão Zod) · `src/middlewares/auth.middleware.ts` (`authenticate`/`requireRole`, l.49) · `src/middlewares/error.middleware.ts` · `src/middlewares/validate.middleware.ts` · `src/shared/errors/app-error.ts` · `src/shared/errors/http-errors.ts` · `src/shared/logger/index.ts` (Pino/redação) · `src/shared/http/response.ts` (`paginated`, l.22) · `src/routes/index.ts` (`buildApiRouter`) · `src/server.ts` (modelo p/ `src/worker.ts`) · `src/config/env.ts` · `src/config/database.ts` · `prisma/schema.prisma`
- **Transcrição:** `TRANSCRICAO.md`
</content>
