# ADR-004: Assinatura HMAC-SHA256 com Secret por Endpoint

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

O Sistema de Webhooks de Notificação de Pedidos entrega requisições HTTP para endpoints de clientes externos. O consumidor precisa de garantia de que a requisição partiu genuinamente da plataforma e de que o corpo (payload) não foi adulterado em trânsito `[09:19] Sofia`. TLS sozinho protege o transporte, mas não fornece prova de integridade do payload verificável pelo próprio cliente `[09:19] Sofia`. É preciso, portanto, um mecanismo de autenticação de origem e integridade que seja padrão de mercado e simples de implementar em qualquer cliente sério `[09:20] Sofia`.

## Decisão

Assinar o **corpo (body)** de cada requisição de webhook com **HMAC-SHA256**, enviando a assinatura no header `X-Signature` `[09:20] Sofia` `[09:22] Sofia`.

- O **secret é único por endpoint** de webhook: um vazamento isolado não compromete os demais clientes ("Senão se vaza uma, vaza tudo") `[09:21] Sofia`.
- Suporte a **rotação de secret com grace period de 24h**: o secret antigo permanece válido em paralelo ao novo por 24h e depois expira; o cliente solicita um novo secret via API `[09:21] Sofia`. Decisão consolidada em `[09:22] Sofia`. Motivado por caso real de cliente que vazou um secret em logs `[09:22] Diego`.
- URLs de webhook devem ser **`https` apenas**; URL não-https é rejeitada na validação do schema Zod `[09:23] Sofia`.
- Header adicional anti-replay `X-Timestamp` (timestamp de envio) permite ao cliente detectar ataques de replay `[09:44] Diego`.

Confirmado no fechamento `[09:48] Larissa`.

**Integração com o código existente:**
- O logger Pino em `src/shared/logger/index.ts` já redige secrets/tokens (paths de redação incluem `*.token`, `*.password`, `*.passwordHash`). Os secrets de webhook devem ser cobertos por essa redação para nunca chegarem aos logs.
- O schema de registro de webhook segue o padrão Zod de `src/modules/*/*.schemas.ts` (ex.: `src/modules/orders/order.schemas.ts`), aplicando `z.string().url()` + restrição https-only.
- Qualquer configuração relacionada à assinatura é declarada no padrão de env validado por Zod em `src/config/env.ts`.

## Alternativas Consideradas

### Secret global único da plataforma — descartada
Usar um único secret compartilhado por toda a plataforma em vez de um por endpoint. **Trade-off:** se um único cliente vaza o secret, todos os webhooks de todos os clientes ficam comprometidos `[09:21] Sofia`. O isolamento por endpoint elimina esse raio de explosão.

### TLS sem assinatura de payload — descartada
Confiar apenas no TLS, sem header de assinatura. **Trade-off:** o cliente não obtém prova de integridade do payload verificável do lado dele; não há como comprovar que o corpo não foi adulterado nem que a origem é a plataforma `[09:19] Sofia`.

## Consequências

### Positivas
- Isolamento forte de confiança por cliente: um vazamento não se propaga entre endpoints.
- Verificação padrão de mercado e fácil de implementar no consumidor (HMAC-SHA256 tem biblioteca em todo cliente sério) `[09:20] Sofia`.
- Rotação com grace period de 24h permite troca de secret sem downtime.
- `https`-only + `X-Timestamp` reforçam contra interceptação e replay.

### Negativas e Trade-offs
- A plataforma precisa armazenar e gerenciar com segurança um secret por endpoint, além do estado de rotação.
- A janela de 24h com dois secrets válidos amplia levemente a exposição caso um secret vaze.
- O consumidor precisa implementar a verificação de assinatura corretamente — a ser documentado no portal do desenvolvedor `[09:26] Marcos`.

## Referências

- [ADR-005: Entrega at-least-once com X-Event-Id](ADR-005-entrega-at-least-once-com-x-event-id.md) — headers de entrega (`X-Event-Id`) complementares aos de assinatura.
- [ADR-006: Reúso dos padrões existentes do projeto](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) — reúso da redação do logger Pino e dos schemas Zod.
- `src/shared/logger/index.ts` — redação de secrets/tokens.
- `src/modules/orders/order.schemas.ts` — padrão de schema Zod.
- `src/config/env.ts` — env validado por Zod.
