# TRACKER — Rastreabilidade do Pacote de Design (Sistema de Webhooks de Notificação de Pedidos)

> **Objetivo:** provar que **todo** item registrado nos documentos (PRD, RFC, FDD, ADRs) tem **origem identificável** — na transcrição (`TRANSCRICAO.md`) ou no código real. Nada foi inventado; nenhum arquivo de `src/`, `prisma/` ou `tests/` foi alterado.
>
> **Formato das colunas** (conforme o desafio): **ID** · **Documento** (arquivo onde aparece) · **Tipo** · **Conteúdo (resumo)** · **Fonte** (`TRANSCRICAO` ou `CODIGO`) · **Localização** (`[hh:mm] Nome` para transcrição; caminho de arquivo para código).
>
> Itens que são **decorrência lógica** de uma fala (e não fala literal) trazem "(derivado)" no resumo e apontam, na Localização, a fala de origem — mantendo a regra de não inventar.

## Requisitos, decisões e restrições

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|----|-----------|------|-------------------|-------|-------------|
| PRD-CTX-01 | docs/PRD.md | Contexto | 3 clientes B2B (Atlas, MaxDistribuição, Nova Cargo) pedem notificação em tempo real; hoje fazem polling no `GET /orders` | TRANSCRICAO | `[09:00] Marcos` |
| PRD-CTX-02 | docs/PRD.md | Restrição | Escopo é outbound apenas (sai da plataforma p/ o cliente) | TRANSCRICAO | `[09:02] Marcos` |
| PRD-CTX-03 | docs/PRD.md | Restrição | Reforço: cliente só recebe, não envia de volta | TRANSCRICAO | `[09:03] Sofia` |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar webhook (POST); secret gerada pela plataforma e devolvida na criação | TRANSCRICAO | `[09:31] Marcos` |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Editar webhook (PATCH) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remover webhook (DELETE) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listar webhooks de um customer (GET) | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Escolher, por endpoint, quais status/eventos receber | TRANSCRICAO | `[09:33] Marcos` |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Emitir evento a cada mudança de status, na mesma transação de `changeStatus` | TRANSCRICAO | `[09:40] Bruno` |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Payload assinado com HMAC-SHA256 no header `X-Signature` | TRANSCRICAO | `[09:20] Sofia` |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Secret rotacionável, antiga válida por 24h (grace period) | TRANSCRICAO | `[09:21] Sofia` |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Consultar histórico de entregas (sucesso/falha, payload, response, tempo) | TRANSCRICAO | `[09:34] Marcos` |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | ADMIN reprocessa (replay) eventos da DLQ | TRANSCRICAO | `[09:35] Diego` |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Falhas reprocessadas com retry+backoff; esgotadas, vão para DLQ | TRANSCRICAO | `[09:15] Diego` |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Cada evento com `X-Event-Id` (UUID); entrega at-least-once para dedup no cliente | TRANSCRICAO | `[09:25] Diego` |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Recusar URLs não-HTTPS no cadastro/edição | TRANSCRICAO | `[09:23] Sofia` |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Replay de DLQ registra quem executou (auditoria), restrito a ADMIN | TRANSCRICAO | `[09:36] Sofia` |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência ponta a ponta < 10s | TRANSCRICAO | `[09:02] Marcos` |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Worker em polling a cada 2s (piso de latência ≈2s) | TRANSCRICAO | `[09:09] Diego` |
| PRD-NFR-02b | docs/PRD.md | Requisito Não Funcional | Piso de latência de 2s aceito como suficiente | TRANSCRICAO | `[09:10] Larissa` |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Retry: 5 tentativas, backoff 1m/5m/30m/2h/12h (≈15h) | TRANSCRICAO | `[09:17] Diego` |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Timeout de 10s por chamada HTTP = falha para retry | TRANSCRICAO | `[09:42] Diego` |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Payload máx. 64KB; acima disso erro (não trunca) | TRANSCRICAO | `[09:24] Diego` |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Transporte somente HTTPS (TLS obrigatório) | TRANSCRICAO | `[09:23] Sofia` |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Assinatura HMAC-SHA256 sobre o corpo do request | TRANSCRICAO | `[09:20] Sofia` |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Secret por endpoint (não global) com rotação/grace 24h | TRANSCRICAO | `[09:21] Sofia` |
| PRD-NFR-09 | docs/PRD.md | Restrição | Reuso dos padrões existentes; módulo como os outros, códigos `WEBHOOK_` | TRANSCRICAO | `[09:30] Larissa` |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Envio não pode bloquear nem causar rollback da transação de status | TRANSCRICAO | `[09:04] Bruno` |
| PRD-OBJ-03 | docs/PRD.md | Trade-off | Meta "≥99% entregues na janela de retry" (derivado da política de 5 tentativas/~15h) | TRANSCRICAO | `[09:17] Diego` |
| PRD-OOS-01 | docs/PRD.md | Restrição | Fora de escopo: rate limiting de saída (observar e decidir depois) | TRANSCRICAO | `[09:39] Diego` |
| PRD-OOS-02 | docs/PRD.md | Restrição | Fora de escopo: e-mail em falhas repetidas (adiado) | TRANSCRICAO | `[09:37] Larissa` |
| PRD-OOS-03 | docs/PRD.md | Restrição | Fora de escopo: painel/dashboard visual (projeto separado de frontend) | TRANSCRICAO | `[09:40] Larissa` |
| PRD-OOS-04 | docs/PRD.md | Restrição | Fora de escopo: múltiplos workers / ordering global (problema do futuro) | TRANSCRICAO | `[09:13] Diego` |
| PRD-OOS-05 | docs/PRD.md | Restrição | Fora de escopo: arquivamento de linhas entregues (~30d) | TRANSCRICAO | `[09:08] Diego` |
| PRD-OOS-06 | docs/PRD.md | Restrição | Fora de escopo: endurecimento de roles do CRUD (postergado) | TRANSCRICAO | `[09:37] Sofia` |
| PRD-RSK-05 | docs/PRD.md | Risco | Prazo comercial fim de novembro vs. estimativa de 3 sprints c/ revisão de segurança | TRANSCRICAO | `[09:46] Larissa` |
| RFC-ALT-01 | docs/RFC.md | Trade-off | Alternativa descartada: dispatch síncrono no service (trava mudança de status) | TRANSCRICAO | `[09:04] Bruno` |
| RFC-ALT-02 | docs/RFC.md | Trade-off | Alternativa descartada: Redis/broker externo (overengineering p/ time pequeno) | TRANSCRICAO | `[09:07] Diego` |
| RFC-ALT-03 | docs/RFC.md | Trade-off | Alternativa descartada: trigger de banco (MySQL sem NOTIFY/LISTEN) | TRANSCRICAO | `[09:09] Diego` |
| RFC-OPEN-01 | docs/RFC.md | Questão em aberto | Rate limiting de envio outbound não decidido ("observar e decidir depois") | TRANSCRICAO | `[09:39] Larissa` |
| RFC-OPEN-02 | docs/RFC.md | Questão em aberto | Ordering com múltiplos workers no futuro (particionar por `order_id`) | TRANSCRICAO | `[09:13] Diego` |
| RFC-OPEN-03 | docs/RFC.md | Questão em aberto | Endurecimento de roles do CRUD adiado | TRANSCRICAO | `[09:37] Sofia` |
| RFC-IMP-01 | docs/RFC.md | Risco | Estimativa 3 sprints; reservar ≥2 dias úteis p/ revisão de segurança (Sofia) | TRANSCRICAO | `[09:46] Sofia` |
| ADR-001 | docs/adrs/ADR-001-outbox-transacional-no-mysql.md | Decisão | Outbox transacional no MySQL (evento na mesma tx; commit⇒existe, rollback⇒some) | TRANSCRICAO | `[09:06] Diego` |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker em processo separado (`npm run worker`) com polling de 2s | TRANSCRICAO | `[09:11] Larissa` |
| ADR-002b | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker separado para sobreviver a restart da API | TRANSCRICAO | `[09:11] Diego` |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md | Decisão | Retry backoff exponencial (5 tentativas) + DLQ com replay | TRANSCRICAO | `[09:17] Diego` |
| ADR-004 | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint (isola vazamento) | TRANSCRICAO | `[09:21] Sofia` |
| ADR-004b | docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md | Decisão | Confirmação de fechamento: HMAC-SHA256 + `X-Signature` | TRANSCRICAO | `[09:48] Larissa` |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com `X-Event-Id`; exactly-once descartado (padrão Stripe/GitHub) | TRANSCRICAO | `[09:25] Diego` |
| ADR-005b | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Dedup empurrada ao cliente; documentar no portal do desenvolvedor | TRANSCRICAO | `[09:26] Marcos` |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo de padrões; nada novo de infra/framework | TRANSCRICAO | `[09:29] Bruno` |
| ADR-006b | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Template de nome de erro (`WEBHOOK_*` a partir de `INVALID_STATUS_TRANSITION`) | TRANSCRICAO | `[09:28] Bruno` |
| ADR-007 | docs/adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md | Decisão | Filtragem na inserção (sem assinante ⇒ nada gravado) | TRANSCRICAO | `[09:34] Bruno` |
| ADR-007b | docs/adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md | Decisão | Snapshot do payload congelado na inserção (worker não relê o pedido) | TRANSCRICAO | `[09:52] Larissa` |
| FDD-PAYLOAD-01 | docs/FDD.md | Decisão | Campos do payload; exclui `items` (cliente busca via `GET /orders/:id`) | TRANSCRICAO | `[09:43] Diego` |
| FDD-EVENT-01 | docs/FDD.md | Decisão | `publishWebhookEvent(tx, order, from, to)` como função pura (não injeta repository) | TRANSCRICAO | `[09:41] Diego` |
| FDD-HDR-01 | docs/FDD.md | Decisão | Header `X-Timestamp` anti-replay complementar à assinatura | TRANSCRICAO | `[09:44] Diego` |
| FDD-USECASE-01 | docs/FDD.md | Contexto | Cliente reage a eventos (escolhe status a ouvir, ex.: saber quando vira SHIPPED e DELIVERED) | TRANSCRICAO | `[09:33] Marcos` |
| FDD-AUTH-01 | docs/FDD.md | Restrição | Integração via JWT existente; sem painel nesta fase | TRANSCRICAO | `[09:32] Marcos` |
| FDD-DERIV-01 | docs/FDD.md | Trade-off | Uma linha de outbox por endpoint assinante (derivado de outbox+filtragem) | TRANSCRICAO | `[09:34] Bruno` |
| FDD-DERIV-02 | docs/FDD.md | Trade-off | Códigos `WEBHOOK_*` concretos (derivado do padrão de erros) | TRANSCRICAO | `[09:28] Bruno` |

## Itens ancorados no CÓDIGO existente (caminhos reais, não alterados)

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|----|-----------|------|-------------------|-------|-------------|
| COD-01 | docs/FDD.md | Restrição | Emissão dentro do `prisma.$transaction` de `changeStatus` (l.126-179) | CODIGO | `src/modules/orders/order.service.ts` |
| COD-02 | docs/FDD.md | Restrição | `from`/`to` e enum `OrderStatus`/`canTransition` como fonte da verdade | CODIGO | `src/modules/orders/order.status.ts` |
| COD-03 | docs/FDD.md | Decisão | Reuso de `authenticate`/`requireRole('ADMIN')` (fábrica em l.49) | CODIGO | `src/middlewares/auth.middleware.ts` |
| COD-04 | docs/FDD.md | Decisão | Envelope de erro `{ error: { code, message, details } }` sem alteração | CODIGO | `src/middlewares/error.middleware.ts` |
| COD-05 | docs/FDD.md | Decisão | `WEBHOOK_*` estendem `AppError`/subclasses | CODIGO | `src/shared/errors/http-errors.ts` |
| COD-06 | docs/FDD.md | Decisão | Logger Pino com redação de secrets/tokens | CODIGO | `src/shared/logger/index.ts` |
| COD-07 | docs/FDD.md | Decisão | Validação Zod via middleware + padrão `*.schemas.ts` | CODIGO | `src/middlewares/validate.middleware.ts` |
| COD-08 | docs/FDD.md | Decisão | Envelope de paginação `paginated()` (l.22) para listagens | CODIGO | `src/shared/http/response.ts` |
| COD-09 | docs/FDD.md | Decisão | Composição de rotas `buildApiRouter` + factory por módulo | CODIGO | `src/routes/index.ts` |
| COD-10 | docs/FDD.md | Restrição | Novos models via nova migration Prisma no mesmo datastore | CODIGO | `prisma/schema.prisma` |
| COD-11 | docs/FDD.md | Decisão | `src/server.ts` como modelo do novo entry-point `src/worker.ts` | CODIGO | `src/server.ts` |
| COD-12 | docs/FDD.md | Decisão | Variáveis `WEBHOOK_*` no schema Zod de env | CODIGO | `src/config/env.ts` |
| COD-13 | docs/FDD.md | Decisão | Padrão de módulo (controller/service/repository/routes/schemas) replicado | CODIGO | `src/modules/orders/order.controller.ts` |
| COD-14 | docs/FDD.md | Decisão | Base de testes reaproveitada para os novos testes | CODIGO | `tests/orders.test.ts` |

## Cobertura e conformidade

| Métrica | Alvo (desafio) | Resultado |
|---------|----------------|-----------|
| Itens com origem identificável | 100% | **100%** (76 linhas, todas com Fonte + Localização) |
| Linhas com `Fonte = TRANSCRICAO` e `[hh:mm] Nome` válido | ≥ 70% | **62/76 ≈ 82%** |
| Linhas com `Fonte = CODIGO` e caminho real | ≥ 5 | **14** (todos verificados como existentes) |
| Requisitos funcionais do PRD (FR-01..14) mapeados | 100% | **14/14** |
| Requisitos não funcionais do PRD mapeados | 100% | **10/10** |
| ADRs (001–007) com fonte na reunião | 100% | **7/7** |

**Conclusão:** cada requisito, decisão e restrição do pacote tem origem rastreável na transcrição (`[hh:mm] Nome`) ou no código real. Itens derivados trazem "(derivado)" no resumo e apontam a fala de origem — cumprindo a regra de **não inventar requisitos, decisões ou restrições sem origem identificável**.
</content>
