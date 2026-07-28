# ADR-002: Worker em Processo Separado com Polling

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

O Sistema de Webhooks de Notificação de Pedidos grava eventos pendentes na tabela `webhook_outbox` de forma transacional (ver [ADR-001](ADR-001-outbox-transacional-no-mysql.md)). É preciso um componente que consuma essa outbox e realize a entrega HTTP dos eventos aos endpoints assinantes.

O requisito de negócio exige latência de entrega "abaixo de 10 segundos" `[09:02] Marcos`. Além disso, o consumidor não pode ser derrubado sempre que a API for reiniciada ou sofrer redeploy `[09:11] Diego`. Precisamos decidir *como* a outbox é drenada e *onde* esse consumidor executa.

## Decisão

Um **worker dedicado** drena a `webhook_outbox`. Ele executa um **laço de polling a cada 2 segundos**, lê em pequenos lotes os eventos pendentes mais antigos (por `created_at`), processa a entrega HTTP e marca cada evento `[09:09] Diego` / `[09:08] Diego`, confirmado por `[09:10] Larissa`.

O worker **DEVE rodar como processo separado**, e não dentro da instância da API. Se a API reiniciar ou sofrer redeploy, o worker não é perdido `[09:11] Diego`.

O intervalo de 2s atende ao SLA de "abaixo de 10 segundos" `[09:02] Marcos` / `[09:09] Diego`; a latência de entrega no pior caso equivale ao intervalo de polling de 2s, trade-off explicitamente aceito `[09:10] Larissa`.

O worker usa o **mesmo banco / mesma `DATABASE_URL`**, porém com um **`PrismaClient` próprio**, já que é outro processo Node `[09:29] Diego` / `[09:30] Bruno`. A ordenação é feita por `created_at` da outbox; a ordem por `order_id` fica garantida enquanto houver um único worker (limitação conhecida) `[09:12] Diego` / `[09:13] Larissa`.

**Integração com o código:**
- `src/server.ts` é o entry-point existente da API; o worker ganha um **novo entry-point** (ex.: `src/worker.ts`) mais um script `npm run worker`, modelados a partir dele `[09:11] Larissa` / `[09:28] Bruno`.
- `src/config/database.ts` — o worker reutiliza o padrão `createPrismaClient()` existente para abrir seu próprio client.
- `prisma/schema.prisma` — o worker lê/escreve o modelo `WebhookOutbox`.

## Alternativas Consideradas

### Trigger de banco para reatividade em vez de polling — descartada

Usar um trigger no MySQL para reagir a inserções na outbox. O MySQL não possui listener nativo (não há `NOTIFY`/`LISTEN` como no PostgreSQL); um trigger só executa SQL, e improvisar uma notificação externa "fica esquisito". O polling de 2s já cumpre o SLA `[09:09] Diego`. Trade-off: ganharia reatividade imediata ao custo de complexidade e gambiarra sem suporte nativo.

### Worker dentro da instância da API / mesmo processo — descartada

Um redeploy ou crash da API derrubaria o worker junto `[09:11] Diego`. Trade-off: evitaria um novo processo, mas acopla o ciclo de vida da entrega ao da API.

## Consequências

### Positivas

- Ciclo de vida do worker desacoplado da API — redeploys/crashes da API não interrompem a entrega.
- Simples e sem nova infraestrutura.
- Um único worker preserva trivialmente a ordenação por pedido.
- Atende ao SLA de entrega abaixo de 10s.

### Negativas e Trade-offs

- Carga constante de polling no MySQL mesmo quando a outbox está ociosa.
- Piso mínimo de latência de 2s `[09:10] Larissa`.
- Teto de throughput de um único worker; escalonamento horizontal (ordenação com múltiplos workers) é questão em aberto/adiada `[09:13] Diego`.
- Um novo processo a implantar e monitorar.

## Referências

- [ADR-001: Outbox Transacional no MySQL](ADR-001-outbox-transacional-no-mysql.md)
- [ADR-003: Retry com Backoff Exponencial e DLQ](ADR-003-retry-com-backoff-exponencial-e-dlq.md)
- **Adiado:** múltiplos workers paralelos particionados por `order_id` / lock pessimista — tratado como "problema do futuro" e adiado `[09:13] Diego`.
- Código: `src/server.ts`, `src/config/database.ts` (`createPrismaClient()`), `prisma/schema.prisma` (modelo `WebhookOutbox`).
