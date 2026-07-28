# ADR-005: Entrega At-Least-Once com X-Event-Id

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

O Sistema de Webhooks de Notificação de Pedidos precisa definir qual garantia de entrega oferece aos consumidores. Como o worker faz retries em caso de falha (ver [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md)), uma mesma notificação pode chegar mais de uma vez ao endpoint do cliente. É necessário decidir entre garantir entrega *exactly-once* (nunca duplicar) ou *at-least-once* (pode duplicar, mas nunca perde), e como o consumidor consegue identificar entregas repetidas do mesmo evento.

## Decisão

Adotamos entrega **at-least-once**. Cada evento carrega um header `X-Event-Id` contendo um UUID gerado no momento em que o evento entra na outbox (`[09:24] Diego`, `[09:25] Diego`; confirmado em `[09:26] Larissa`). Esse `event_id` é **estável e idêntico em todas as tentativas de retry** do mesmo evento — é justamente isso que permite ao consumidor deduplicar do seu lado. A geração do identificador na inserção da outbox segue o padrão de [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), e o mesmo `event_id` é reutilizado pelos retries de [ADR-003](./ADR-003-retry-com-backoff-exponencial-e-dlq.md).

*Exactly-once* exigiria coordenação bilateral entre produtor e consumidor e é muito mais complexo; *at-least-once* + `event_id` "resolve 99% dos casos" e é o padrão de mercado (Stripe, GitHub) (`[09:25] Diego`). O trade-off de empurrar a deduplicação para o consumidor foi levantado por Sofia (`[09:25] Sofia`) e explicitamente aceito por Marcos, que documentará essa responsabilidade no portal do desenvolvedor (`[09:26] Marcos`).

## Alternativas Consideradas

### Entrega exactly-once — descartada

Garantir que cada evento chegue exatamente uma vez ao consumidor exigiria coordenação bilateral (protocolo de confirmação/commit distribuído entre OMS e cliente), muito mais complexo de implementar e operar. O ganho não justifica o custo: *at-least-once* + `event_id` cobre 99% dos casos a uma fração do esforço (`[09:25] Diego`). **Trade-off:** abrimos mão da garantia teórica de não-duplicação em troca de simplicidade e robustez operacional.

## Consequências

### Positivas

- Semântica de entrega simples, robusta e alinhada ao padrão de mercado (Stripe, GitHub) (`[09:25] Diego`).
- Retries são seguros: o `event_id` estável permite ao cliente deduplicar entregas repetidas (`[09:25] Diego`).
- Nenhuma coordenação distribuída é necessária entre OMS e consumidor.

### Negativas e Trade-offs

- Consumidores **devem** implementar tratamento idempotente / deduplicação por `event_id`; essa responsabilidade é transferida ao cliente e será documentada externamente no portal do desenvolvedor (`[09:25] Sofia`, `[09:26] Marcos`).
- Entregas duplicadas são possíveis e esperadas por design.
- Um consumidor mal implementado pode processar o mesmo evento em duplicidade.

## Referências

- Transcrição: `[09:24] Diego`, `[09:25] Diego`, `[09:25] Sofia`, `[09:26] Larissa`, `[09:26] Marcos`, `[09:51] Larissa`.
- `prisma/schema.prisma` — o modelo `WebhookOutbox` (a ser adicionado por [ADR-001](./ADR-001-outbox-transacional-no-mysql.md), ainda inexistente no schema) armazenará o `event_id` (UUID) como identificador estável por evento; a convenção do projeto é usar ids UUID (`@id @default(uuid()) @db.Char(36)`), presente em todos os modelos existentes (`[09:51] Larissa`).
- `src/middlewares/request-logger.middleware.ts` — padrão existente que gera/propaga um id de requisição e define o header `X-Request-Id`; a entrega de webhooks reaproveita essa ideia de "header de id" para correlação de logs via `X-Event-Id`.
- [ADR-001: Outbox transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md) — geração do UUID na inserção da outbox.
- [ADR-003: Retry com backoff exponencial e DLQ](./ADR-003-retry-com-backoff-exponencial-e-dlq.md) — os retries reutilizam o mesmo `event_id`.
- [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint](./ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md) — headers de entrega do webhook.
