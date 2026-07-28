# ADR-007: Filtragem de Eventos e Snapshot de Payload na Inserção da Outbox

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

O "Sistema de Webhooks de Notificação de Pedidos" grava eventos na tabela `webhook_outbox` (ver ADR-001) para posterior entrega pelo worker. Ao definir *como* o evento é escrito na outbox, surgiram duas questões acopladas:

1. **Quando aplicar o filtro de assinatura?** Cada endpoint/cliente escolhe quais eventos e status deseja receber `[09:33] Bruno` `[09:33] Marcos`. Precisamos decidir se esse filtro é aplicado na inserção ou no envio.
2. **De onde vem o conteúdo do payload?** O worker poderia reler o estado atual do pedido no momento do envio, ou o payload poderia ser congelado no momento da mudança de status.

Ambas afetam o custo de armazenamento da outbox e a semântica do evento ("descrever o que aconteceu").

## Decisão

**A — Filtragem na inserção.** O filtro de assinatura (quais status cada webhook do cliente deseja) é aplicado **ao inserir** em `webhook_outbox`, e não no envio `[09:34] Diego` `[09:34] Bruno`. Se **nenhum** webhook daquele cliente assina aquele status, **nada é inserido**, mantendo a outbox enxuta.

**B — Snapshot do payload na inserção.** O JSON do payload é renderizado e **congelado no momento da inserção** na outbox, refletindo o estado do pedido exatamente quando o status mudou — o worker **não** relê o pedido depois `[09:52] Larissa` `[09:52] Diego`.

O snapshot é montado dentro da transação de `changeStatus` em `src/modules/orders/order.service.ts` (linhas ~126-179), que já possui os status `from`/`to` e os dados frescos do pedido, via a função proposta `publishWebhookEvent(tx, order, fromStatus, toStatus)` `[09:41] Bruno` (ainda não implementada; ver ADR-001). Os valores de `from_status`/`to_status` derivam das transições definidas em `src/modules/orders/order.status.ts`. A linha resultante é persistida no model `WebhookOutbox` (a ser adicionado em `prisma/schema.prisma` por ADR-001, ainda inexistente no schema), que armazena o payload renderizado (coluna JSON/Text) junto de `event_type`, `event_id` e `created_at`.

Campos do payload (JSON) `[09:43] Diego`: `event_id` (UUID), `event_type` (ex.: `"order.status_changed"`, namespace pontuado), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos do pedido (ex.: `total_cents`). O payload **exclui explicitamente `items`** para evitar inflar a mensagem; o consumidor busca o detalhe via `GET /orders/:id`. Payload acima de 64KB gera **erro**, não truncamento `[09:24] Diego` `[09:23] Sofia`.

## Alternativas Consideradas

### Filtragem no envio (worker decide destinatários) — descartada
Aplicar o filtro no momento do envio gravaria linhas na outbox mesmo sem nenhum assinante, desperdiçando armazenamento e ciclos do worker. Filtrar na inserção mantém a outbox enxuta `[09:34] Bruno`. **Trade-off:** o worker perde a flexibilidade de reavaliar destinatários dinamicamente, mas ganha em custo e simplicidade.

### Worker relê o estado atual do pedido no envio — descartada
Reler o pedido no envio arriscaria enviar um estado diferente daquele do momento da mudança de status, quebrando a semântica de "o evento descreve o que aconteceu" `[09:52] Larissa` `[09:52] Diego`. **Trade-off:** o snapshot pode ficar defasado frente ao estado atual (aceito por design) em troca de verdade *point-in-time*.

### Incluir `items` completos no payload — descartada
Rejeitado para não inflar o payload; o consumidor busca o detalhe sob demanda via `GET /orders/:id` `[09:43] Diego`. **Trade-off:** consumidores que precisam do detalhe completo fazem uma chamada extra.

## Consequências

### Positivas
- Outbox enxuta: apenas eventos que alguém realmente assina são gravados.
- Cada evento descreve fielmente o estado no momento em que aconteceu (verdade *point-in-time*).
- Payloads menores e contrato de evento claro e estável.

### Negativas e Trade-offs
- Mudanças de assinatura feitas **após** a inserção não afetam retroativamente eventos já enfileirados.
- O snapshot armazenado pode ficar **defasado** frente ao estado atual do pedido (por design).
- Consumidores que precisam do detalhe completo (ex.: `items`) devem fazer uma chamada complementar a `GET /orders/:id`.

## Referências

- ADR-001-outbox-transacional-no-mysql.md — tabela `webhook_outbox` e escrita transacional.
- ADR-005-entrega-at-least-once-com-x-event-id.md — `event_id` e entrega *at-least-once*.
- `src/modules/orders/order.service.ts` — `changeStatus` (linhas ~126-179); função `publishWebhookEvent(tx, order, fromStatus, toStatus)` proposta, a ser adicionada.
- `src/modules/orders/order.status.ts` — status e transições (`from_status`/`to_status`).
- `prisma/schema.prisma` — model `WebhookOutbox` (payload, `event_type`, `event_id`, `created_at`) a ser adicionado por ADR-001, ainda inexistente no schema.
- Transcrição: `[09:23] Sofia`, `[09:24] Diego`, `[09:33] Bruno`, `[09:33] Marcos`, `[09:34] Diego`, `[09:34] Bruno`, `[09:41] Bruno`, `[09:43] Diego`, `[09:52] Larissa`, `[09:52] Diego`.
