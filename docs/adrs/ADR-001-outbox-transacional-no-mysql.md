# ADR-001: Outbox Transacional no MySQL

- **Status:** Aceito · **Data:** 2026-07-25 · **Decisores:** Larissa (Tech Lead), Diego (Eng. Sênior — Plataforma), Bruno (Eng. Pleno — Pedidos), Sofia (Eng. Segurança), Marcos (PM).

## Contexto e Problema

O "Sistema de Webhooks de Notificação de Pedidos" precisa emitir um evento sempre que o status de um pedido muda. A mudança de status já é uma operação transacional e "pesada": em `src/modules/orders/order.service.ts`, o método `changeStatus` (linhas ~126-179) executa dentro de `prisma.$transaction(async (tx) => {...})`, atualizando o pedido (`tx.order.update`), criando o histórico (`tx.orderStatusHistory.create`) e ajustando estoque (`debitStock`/`replenishStock`).

O problema central é a consistência: não pode haver estado em que o pedido mudou de status mas o evento correspondente não foi produzido (ou vice-versa). Uma emissão fora da transação abriria janela para inconsistência entre o estado do pedido e o evento emitido `[09:06] Diego`.

## Decisão

Quando o status de um pedido muda, fazemos `INSERT` de uma linha na tabela `webhook_outbox` **dentro da mesma transação SQL** que atualiza `orders` e `order_status_history`. A atomicidade é garantida pelo banco: se a transação principal comita, o evento fica persistido; se sofre rollback, o evento desaparece junto `[09:06] Diego`, confirmado em `[09:08] Larissa` ("Tá decidido então: outbox em MySQL").

O acoplamento é bidirecional e proposital: se o `INSERT` na outbox falhar, a transação inteira sofre rollback — o status nunca muda sem gerar um evento `[09:40] Bruno` / `[09:41] Diego`.

A integração com o serviço de pedidos usa uma função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o cliente `tx` da transação corrente e é chamada dentro do bloco de `changeStatus` — **sem injetar um repositório completo** no `OrderService` `[09:41] Bruno` / `[09:41] Diego`.

A tabela `webhook_outbox` é adicionada como model `WebhookOutbox` em `prisma/schema.prisma` (datasource MySQL, `provider = "mysql"`). Na reunião, Diego descreveu o campo de status com os valores `pendente` / `processando` / `falhou` / `entregue` e índices em `status` e `created_at` `[09:08] Diego`; o enum canônico definido no FDD (`WebhookOutboxStatus`, ver `docs/FDD.md` §3) formaliza esses estados como **`PENDING` / `DELIVERED` / `FAILED` / `DEAD`** — onde `DEAD` marca o esgotamento das tentativas (evento espelhado na DLQ, ver ADR-003) `[09:06]/[09:08] Diego`.

## Alternativas Consideradas

### Despacho síncrono dentro do serviço de pedidos — descartada
Bloquearia a transação de mudança de status (já pesada); um cliente lento congelaria a troca de status de outros pedidos e forçaria um rollback impossível caso o destino estivesse offline `[09:04] Bruno` / `[09:06] Diego`.

### Redis Streams / Redis Cluster (broker externo) — descartada
Exigiria subir nova infraestrutura; overengineering para um time pequeno, sendo que a outbox em MySQL já resolve o problema `[09:07] Larissa` / `[09:07] Diego`.

## Consequências

### Positivas
- Garantia forte de atomicidade e consistência entre estado do pedido e evento emitido `[09:06] Diego`.
- Sem nova infraestrutura: reutiliza o MySQL existente `[09:07] Diego`.
- Aproveita o caminho transacional já existente em `changeStatus`.
- A outbox funciona também como log de eventos auditável.

### Negativas e Trade-offs
- Adiciona carga de escrita à transação de pedidos (um `INSERT` extra).
- Acopla a produção de eventos ao banco de dados de pedidos.
- Exige um worker separado para drenar a outbox (ver ADR-002).
- O polling introduz latência mínima na entrega (ver ADR-002).
- O crescimento da tabela exigirá arquivamento futuro (fora de escopo, ~30 dias) `[09:08] Diego`.

## Referências

- Transcrição da reunião: `[09:04]`, `[09:06]`, `[09:07]`, `[09:08]`, `[09:40]`, `[09:41]`.
- Código: `src/modules/orders/order.service.ts` (`changeStatus`, linhas ~126-179); `prisma/schema.prisma` (datasource MySQL — model `WebhookOutbox` a ser adicionado por esta decisão, ainda inexistente no schema).
- [ADR-002: Worker em processo separado com polling](ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-007: Filtragem e snapshot de evento na outbox](ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md)
- [ADR-006: Reúso dos padrões existentes do projeto](ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
