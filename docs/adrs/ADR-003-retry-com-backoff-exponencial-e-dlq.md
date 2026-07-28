# ADR-003: Política de Retry com Backoff Exponencial e DLQ

- **Status:** Aceito
- **Data:** 2026-07-25
- **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM)

## Contexto e Problema

A entrega de webhooks para endpoints externos é intrinsecamente não confiável: o destino pode estar fora do ar, lento ou em janela de manutenção. Precisamos de uma política de reentrega que sobreviva a indisponibilidades realistas sem, por outro lado, manter eventos pendentes para sempre caso o cliente desapareça `[09:15] Diego`. Também precisamos definir o que fazer com eventos que esgotam as tentativas, mantendo a leitura da outbox (ADR-001) limpa e auditável.

## Decisão

Em caso de falha na entrega, reprocessamos com **backoff exponencial**, no máximo **5 tentativas**, na progressão **1m / 5m / 30m / 2h / 12h** (≈15h da primeira falha à última tentativa) `[09:15] Diego`, `[09:17] Diego`; confirmado por `[09:17] Larissa`.

O **timeout de entrega HTTP é de 10s**; ausência de resposta dentro desse limite é tratada como falha e o evento é marcado para retry `[09:42] Diego`.

Esgotadas as tentativas, o evento é movido para uma **DLQ** — uma tabela separada `webhook_dead_letter` que armazena o payload, o motivo da falha e o timestamp `[09:18] Diego`.

O **replay manual** é feito por um endpoint administrativo que reinsere o evento na outbox como `PENDING`. Na reunião, Diego o esboçou como `POST /admin/webhooks/dead-letter/:id/replay` ("tipo um…") `[09:18] Diego` / `[09:35] Diego`; concretizado sob o prefixo real do roteador do projeto (`buildApiRouter`, `/api/v1`), o contrato canônico é **`POST /api/v1/webhooks/dead-letters/:id/replay`** (ver `docs/FDD.md` §8.1). Requer papel **ADMIN** e registra em log quem executou o replay (auditoria) `[09:36] Sofia` / `[09:36] Larissa`.

**Integração com o código:**

- `prisma/schema.prisma` — novo model `WebhookDeadLetter` (MySQL); o model `WebhookOutbox` ganha campos de contagem de tentativas e próxima tentativa (attempt-count / next-attempt).
- `src/middlewares/auth.middleware.ts` — a fábrica `requireRole('ADMIN')` existente (linha ~49) protege o endpoint de replay.
- `src/shared/logger/index.ts` — o logger Pino existente registra a auditoria de replay e as falhas de entrega.

## Alternativas Consideradas

### Retry indefinido com backoff — descartada

Manteria um evento `pending` para sempre caso o cliente tenha desaparecido, acumulando lixo na outbox `[09:15] Diego`. **Trade-off:** simplicidade de não decidir um limite versus estado que nunca converge.

### Apenas 3 tentativas — descartada

Agressivo demais: mataria um evento em ~30 min, não sobrevivendo a uma janela de manutenção planejada de 2h `[09:16] Diego`. **Trade-off:** menor bookkeeping por evento versus resiliência insuficiente a indisponibilidades reais.

### Marcar "failed" na própria outbox (sem tabela DLQ separada) — descartada

Uma tabela dedicada mantém a leitura da outbox limpa e fornece uma trilha de evidências para debug e replay `[09:18] Diego`. **Trade-off:** um schema a menos versus poluição do caminho quente da outbox e perda de rastreabilidade dos mortos.

## Consequências

### Positivas

- Orçamento de retry limitado e previsível (5 tentativas).
- Janela de entrega ampla (≈15h) que sobrevive a indisponibilidades realistas de ~12–24h.
- A DLQ isola os eventos mortos e habilita replay manual auditado.
- Falhas não poluem o caminho quente da outbox.

### Negativas e Trade-offs

- Um evento pode levar até ~15h para chegar à última tentativa.
- Operadores precisam monitorar a DLQ e executar replay manualmente.
- O bookkeeping de tentativas por evento adiciona complexidade de schema e de estado.
- O rate limiting de rajadas de saída permanece uma questão em aberto `[09:39] Diego`.

## Referências

- [ADR-001: Outbox Transacional no MySQL](./ADR-001-outbox-transacional-no-mysql.md) — origem dos eventos reprocessados e reinseridos no replay.
- [ADR-002: Worker em Processo Separado com Polling](./ADR-002-worker-em-processo-separado-com-polling.md) — componente que executa as tentativas de entrega.
- [ADR-005: Entrega At-Least-Once com X-Event-Id](./ADR-005-entrega-at-least-once-com-x-event-id.md) — retries e replay implicam entregas duplicadas, mitigadas por idempotência.
- [ADR-006: Reúso dos Padrões Existentes do Projeto](./ADR-006-reuso-dos-padroes-existentes-do-projeto.md) — reúso de `requireRole` e do logger Pino existentes.
