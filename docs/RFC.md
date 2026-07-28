# RFC — Sistema de Webhooks de Notificação de Pedidos

## 1. Metadados

| Campo | Valor |
|-------|-------|
| **Autor** | Time de Engenharia — Pedidos & Plataforma |
| **Status** | Em revisão |
| **Data** | 2026-07-25 |
| **Revisores** | Larissa (Tech Lead); Diego (Eng. Sênior — Plataforma); Bruno (Eng. Pleno — Pedidos); Sofia (Eng. Segurança); Marcos (PM) |

## 2. Resumo executivo (TL;DR)

Propomos adicionar ao OMS um mecanismo de **webhooks outbound** que notifica clientes B2B quando o status de um pedido muda. O evento é gravado numa tabela **outbox no MySQL dentro da mesma transação** do `changeStatus`, garantindo que evento e mudança de estado sejam atômicos. Um **worker em processo separado** faz *polling* a cada 2 segundos e entrega o evento via HTTP POST assinado com **HMAC-SHA256**, com **retry em backoff exponencial (5 tentativas) e DLQ** em caso de falha. A entrega é **at-least-once** (o consumidor deduplica pelo `X-Event-Id`). A solução reusa a infraestrutura e os padrões já existentes do projeto, sem introduzir novos componentes de infra.

## 3. Contexto e Problema

Três clientes B2B — **Atlas Comercial, MaxDistribuição e Nova Cargo** — pediram formalmente para serem notificados quase em tempo real quando o status de seus pedidos muda `[09:00] Marcos`. Hoje eles fazem *polling* contínuo no `GET /orders`, o que torna a integração lenta e cara para eles `[09:00] Marcos`. Para o cliente, "tempo real" significa latência **abaixo de 10 segundos** `[09:02] Marcos`. Trata-se de webhook **apenas outbound** — sai da nossa plataforma para o cliente `[09:02] Marcos` / `[09:03] Sofia`.

O OMS atual (Node.js + TypeScript, Express, Prisma, MySQL) **não possui nenhum mecanismo de webhooks, eventos ou filas**. A mudança de status vive em `changeStatus` (`src/modules/orders/order.service.ts`), que hoje executa um `prisma.$transaction` atualizando a order, inserindo no histórico e decrementando estoque `[09:04] Bruno`.

**Prazo comercial:** a Atlas quer a entrega até **fim de novembro** / fim do trimestre, sob risco de migração para um concorrente `[09:00] Marcos` / `[09:45] Marcos`.

## 4. Proposta técnica (visão geral)

- **Outbox transacional (MySQL).** Dentro da mesma transação SQL do `changeStatus`, além de order/histórico/estoque, inserimos uma linha em `webhook_outbox` com o evento. Se a transação comitar, o evento existe; se der rollback, o evento some junto — sem inconsistência possível `[09:06] Diego` / `[09:40] Bruno`. A integração se dá por uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `tx` da transação atual, sem injetar um repository inteiro no `OrderService` `[09:41] Bruno` / `[09:41] Diego`.
- **Worker em processo separado.** Novo entry-point `src/worker.ts` (script `npm run worker`), análogo ao `src/server.ts` atual `[09:11] Larissa`. Faz *polling* a cada **2s**, lendo os eventos pendentes mais antigos em batch pequeno via índice de status/`created_at` `[09:09] Diego` / `[09:08] Diego`. Precisa ser processo separado para não morrer junto com um restart da API `[09:11] Diego`; usa o mesmo banco e a mesma stack Prisma, porém instância própria `[09:30] Bruno`.
- **Assinatura HMAC-SHA256.** Cada endpoint tem um **secret próprio**, gerado por nós e devolvido na criação. O envio inclui a assinatura no header `X-Signature`, permitindo ao cliente validar origem e integridade do payload `[09:19] Sofia` / `[09:44] Diego`.
- **Entrega at-least-once + dedup.** Cada evento carrega um `X-Event-Id` (UUID). O consumidor deve deduplicar por esse id `[09:25] Diego`.
- **Retry + DLQ.** Falha (incl. timeout de 10s `[09:42] Diego`) dispara **backoff exponencial de 5 tentativas** (1m / 5m / 30m / 2h / 12h); esgotadas, o evento vai para a **Dead Letter Queue** (`webhook_dead_letter`), reprocessável por endpoint admin `[09:15] Diego` / `[09:17] Larissa` / `[09:18] Diego`.
- **Reuso de padrões existentes.** `AppError` e error middleware, `requireRole`/`authenticate` (`src/middlewares/auth.middleware.ts`), logger Pino (`src/shared/logger/index.ts`), padrão de módulos e de schemas Zod. O webhook vira um módulo como os demais `[09:30] Larissa`.

> Detalhamento de payload, headers, matriz de erros e contratos de endpoint ficam no **FDD** (ver `docs/FDD.md`).

**Fluxo:**

```
[API] changeStatus (prisma.$transaction)
        |  update order + history + stock
        |  INSERT webhook_outbox (mesmo tx)  -- commit atomico
        v
[webhook_outbox]  (status=pendente)
        ^ polling 2s
[Worker src/worker.ts]
        |  le pendentes -> assina HMAC (X-Signature, X-Event-Id, X-Timestamp)
        v
   HTTP POST --> cliente
        |
   +----+----------------------+
 2xx OK                falha / timeout 10s
   |                          |
marca entregue     retry backoff (5x: 1m/5m/30m/2h/12h)
                              |
                       esgotou -> [webhook_dead_letter] -> replay admin manual
```

## 5. Alternativas consideradas

| Alternativa | Trade-off que a descartou |
|-------------|---------------------------|
| **Dispatch síncrono dentro do service de orders** | A transação de mudança de status já é pesada (order + histórico + estoque). Um HTTP call no meio dela faria um cliente lento travar a mudança de status de outros pedidos; e se o cliente estivesse offline não haveria o que fazer — não dá para rollback na mudança de status `[09:04] Bruno` / `[09:06] Diego`. |
| **Redis Streams / Redis Cluster (broker externo)** | Exigiria subir nova infra para um time pequeno — *overengineering*. A outbox no MySQL existente resolve `[09:07] Larissa` / `[09:07] Diego`. |
| **Trigger de banco em vez de polling** | O MySQL não tem `NOTIFY`/`LISTEN` como o Postgres. Uma trigger só executa SQL, não avisa processo externo — teríamos que improvisar. *Polling* de 2s atende o requisito de <10s tranquilamente `[09:09] Diego`. |

## 6. Questões em aberto

- **Rate limiting de envio (outbound).** 50 pedidos mudando de status em 1 minuto viram 50 chamadas ao cliente? Fora de escopo desta fase — **"observar e decidir depois"** `[09:38] Diego` / `[09:39] Diego` / `[09:39] Larissa`.
- **Ordering com múltiplos workers no futuro.** Hoje single-worker garante ordem por `order_id` via `created_at`. Escalar para workers paralelos exigirá particionar por `order_id` ou lock pessimista — **"problema do futuro"** `[09:13] Diego`.
- **Endurecimento de roles no CRUD de configuração de webhook** além do autenticado genérico — postergado ("mais pra frente a gente pode endurecer") `[09:37] Sofia`.
- **Notificar o cliente por email em falhas repetidas.** Fora de escopo; adiado para eventual próxima fase, após medir o impacto `[09:37] Larissa` / `[09:38] Marcos`.

## 7. Impacto e Riscos

- **Transação de orders.** Passa a incluir mais uma escrita (`webhook_outbox`) dentro do `$transaction` do `changeStatus`; se a inserção na outbox falhar, faz rollback — não pode haver status mudado sem evento gerado `[09:40] Bruno` / `[09:41] Diego`.
- **Novo processo operacional.** Introduz um worker (`src/worker.ts`) a ser deployado, monitorado e operado separadamente da API `[09:11] Diego`.
- **Contrato com o consumidor.** O cliente precisa **deduplicar** (at-least-once via `X-Event-Id`) e **verificar a assinatura** HMAC `[09:25] Diego` / `[09:19] Sofia`.
- **Risco de prazo comercial.** Estimativa de **3 sprints incluindo a revisão de segurança** `[09:46] Larissa`; reservar **pelo menos 2 dias úteis** para a Sofia revisar HMAC e geração de secret antes do deploy `[09:46] Sofia`.

## 8. Decisões relacionadas (ADRs)

- [ADR-001 — Outbox transacional no MySQL](adrs/ADR-001-outbox-transacional-no-mysql.md)
- [ADR-002 — Worker em processo separado com polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003 — Retry com backoff exponencial e DLQ](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — Entrega at-least-once com X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007 — Filtragem e snapshot de evento na outbox](adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md)
