# PRD — Sistema de Webhooks de Notificação de Pedidos

> **Documento:** Product Requirement Document (PRD)
> **Feature:** Sistema de Webhooks de Notificação de Pedidos (outbound) para o Order Management System (OMS)
> **Altitude:** Produto / negócio ("o quê" e "por quê"). Detalhes de implementação, schemas de payload e integração em nível de arquivo estão fora do escopo deste documento (ver FDD e ADRs).
> **Fontes de rastreabilidade:** transcrição da reunião técnica (`TRANSCRICAO.md`, citada como `[hh:mm] Nome`) e código-fonte existente (caminhos reais de arquivo).

---

## 1. Resumo e contexto da feature

O OMS hoje não possui nenhum mecanismo de notificação externa: os clientes B2B integradores — **Atlas Comercial, MaxDistribuição e Nova Cargo** — precisam ficar consultando repetidamente o endpoint `GET /orders` ("batendo no GET /orders de tempos em tempos") para descobrir se o status de um pedido mudou, o que torna a integração deles lenta e cara `[09:00] Marcos`.

Esses três clientes fizeram um pedido formal para receber notificações em tempo real (modelo *push*) sempre que o status de um de seus pedidos mudar na plataforma `[09:00] Marcos`. O escopo é estritamente **outbound**: as notificações saem do nosso sistema para o cliente; o cliente apenas recebe, não envia dados de volta `[09:02] Marcos` / `[09:03] Sofia`.

**Contexto comercial e prazo:** a Atlas Comercial sinalizou que, se a entrega não ocorrer até o **fim do trimestre**, pode migrar para um concorrente — ou seja, há **risco de churn** `[09:00] Marcos`. O prazo confirmado com o cliente é **fim de novembro** `[09:45] Marcos`, estimado pela Tech Lead em **três sprints incluindo a revisão de segurança** `[09:46] Larissa`.

---

## 2. Problema e motivação

- **Integração baseada em polling é ineficiente para o cliente.** Os clientes B2B só conseguem saber de mudanças de status consultando a API em loop, o que deixa a integração "lenta e cara" para eles `[09:00] Marcos`.
- **Latência e trabalho manual.** Sem push, a informação "fica pendurada" e o cliente precisa ficar atualizando manualmente `[09:02] Marcos`.
- **Risco comercial concreto.** A ausência da feature coloca em risco a retenção de um cliente relevante (Atlas), com prazo atrelado ao fim do trimestre `[09:00] Marcos` / `[09:45] Marcos`.

A motivação é oferecer notificações *push* quase em tempo real de mudança de status de pedido, permitindo que os sistemas dos clientes reajam a eventos sem polling.

---

## 3. Público-alvo e cenários de uso

**Público-alvo:** clientes B2B integradores da plataforma (Atlas Comercial, MaxDistribuição, Nova Cargo), que consomem a API via sistemas próprios `[09:00] Marcos`. A integração é feita diretamente pela nossa API, autenticada com JWT do nosso sistema (há usuários que representam o cliente) — não há painel visual nesta fase `[09:32] Marcos` / `[09:40] Larissa`.

**Cenário principal de uso:** um pedido evolui na máquina de estados do OMS — por exemplo `PAID → PROCESSING → SHIPPED → DELIVERED` (transições reais definidas em `src/modules/orders/order.status.ts`) — e a cada mudança de status o sistema do cliente é notificado por webhook, permitindo que ele dispare seus próprios fluxos internos (ex.: iniciar separação ao receber `PROCESSING`, avisar o comprador final ao receber `SHIPPED`) `[09:14] Marcos`. O cliente pode escolher, por endpoint, quais status quer ouvir — ex.: "só quero saber quando vira SHIPPED e DELIVERED" `[09:33] Marcos`.

**Cenário secundário (operação interna):** um administrador reprocessa manualmente um evento que falhou de forma permanente e caiu na *dead-letter queue* `[09:18] Diego` / `[09:35] Diego`.

---

## 4. Objetivos e métricas de sucesso

| # | Objetivo | Métrica / Alvo (quantitativo) | Rastreabilidade |
|---|----------|-------------------------------|-----------------|
| O1 | Entregar notificações percebidas como "tempo real" pelo cliente | **Latência ponta a ponta < 10s** para o cliente ("qualquer coisa abaixo de 10 segundos já é tempo real") | `[09:02] Marcos` |
| O2 | Garantir latência de detecção previsível | **Pior caso de latência ≈ 2s**, dado o polling do worker a cada 2 segundos | `[09:09] Diego` / `[09:10] Larissa` |
| O3 | Entregar eventos de forma confiável mesmo com indisponibilidade temporária do cliente | Entrega com **5 tentativas** em janela de retry de **≈15 horas** (backoff 1m/5m/30m/2h/12h); alvo: **≥99% dos eventos entregues dentro da janela de retry** antes de irem para DLQ | `[09:17] Diego` |
| O4 | Não comprometer a operação de pedidos | **Zero** transações de mudança de status bloqueadas ou revertidas por falha/lentidão de cliente (envio nunca é síncrono na transação) | `[09:04] Bruno` |

> Observação de rastreabilidade: o alvo "≥99% dentro da janela" em O3 é uma meta de produto plausível derivada da política de 5 tentativas em ~15h acordada em `[09:17] Diego`; os demais números (10s, 2s, 5 tentativas, backoff) vêm diretamente da transcrição.

---

## 5. Escopo

### 5.1 Incluído

- Cadastrar, editar, remover e listar configurações de webhook por cliente `[09:31] Marcos` / `[09:33] Bruno`.
- Assinatura, por endpoint, de quais status/eventos o cliente quer receber `[09:33] Marcos`.
- Entrega assinada (HMAC-SHA256, secret por endpoint) `[09:20] Sofia` / `[09:21] Sofia`.
- Histórico de entregas consultável pelo cliente `[09:34] Marcos`.
- Dead-letter queue (DLQ) com reprocessamento (replay) manual por administrador `[09:18] Diego` / `[09:35] Diego`.
- Rotação de secret com período de graça (grace period) de 24h `[09:21] Sofia`.

### 5.2 Fora de escopo (adiado ou descartado na reunião)

- **Rate limiting de envio (saída) para o cliente** — adiado; decisão de "observar e implementar se virar problema", registrado como ponto em aberto `[09:38] Diego` / `[09:39] Diego` / `[09:39] Larissa`.
- **Notificação por e-mail em caso de falhas repetidas do webhook do cliente** — adiado para uma fase futura, após medir o impacto `[09:37] Larissa` / `[09:38] Marcos`.
- **Dashboard / painel visual para o cliente** — descartado desta feature; "painel é projeto separado do time de frontend"; nesta fase há apenas endpoints `[09:40] Larissa`.
- **Múltiplos workers em paralelo / garantia de ordering global** — adiado; por ora single-worker com ordering implícita por `order_id`, tratado como "problema do futuro" `[09:12] Diego` / `[09:13] Diego`.
- **Arquivamento de linhas já entregues (~30 dias)** — explicitamente fora do escopo desta feature `[09:08] Diego`.
- **Endurecimento de roles do CRUD de configuração** — por enquanto qualquer role autenticada; endurecer fica para mais adiante `[09:37] Sofia`.

---

## 6. Requisitos funcionais

> Numeração `PRD-FR-NN`. Detalhes de contrato de API e payload são responsabilidade do FDD.

| ID | Requisito | Rastreabilidade |
|----|-----------|-----------------|
| **PRD-FR-01** | Cliente autenticado pode **cadastrar** um webhook (POST); a secret é **gerada pela plataforma** e devolvida na criação | `[09:31] Marcos` |
| **PRD-FR-02** | Cliente pode **editar** um webhook (PATCH) | `[09:33] Bruno` |
| **PRD-FR-03** | Cliente pode **remover** um webhook (DELETE) | `[09:33] Bruno` |
| **PRD-FR-04** | Cliente pode **listar** os webhooks de um customer (GET) | `[09:33] Bruno` |
| **PRD-FR-05** | Por endpoint, cliente pode **escolher quais status/eventos** deseja receber (filtro por lista de status) | `[09:33] Marcos` |
| **PRD-FR-06** | O sistema **emite um evento a cada mudança de status** do pedido, gravado na outbox **dentro da mesma transação** de `changeStatus` (`src/modules/orders/order.service.ts`) | `[09:40] Bruno` / `[09:06] Diego` |
| **PRD-FR-07** | O payload de cada entrega é **assinado com HMAC-SHA256** e a assinatura enviada no header `X-Signature` | `[09:20] Sofia` |
| **PRD-FR-08** | A secret de um endpoint pode ser **rotacionada**, com a antiga válida em paralelo por **24h** (grace period) | `[09:21] Sofia` |
| **PRD-FR-09** | Cliente pode **consultar o histórico de entregas** (aprox. últimas 100: sucesso/falha, payload, response, tempo de resposta) | `[09:34] Marcos` |
| **PRD-FR-10** | Administrador (role ADMIN) pode **reprocessar manualmente** eventos da DLQ (replay) | `[09:18] Diego` / `[09:35] Diego` / `[09:36] Sofia` |
| **PRD-FR-11** | Entregas que falham são reprocessadas com **retry + backoff** e, esgotadas as tentativas, movidas para a **DLQ** | `[09:15] Diego` |
| **PRD-FR-12** | Cada evento carrega um **`X-Event-Id`** (UUID único por evento), com garantia **at-least-once** para dedup do lado do cliente | `[09:25] Diego` |
| **PRD-FR-13** | O sistema **recusa URLs não-HTTPS** no cadastro/edição (erro de validação) | `[09:23] Sofia` |
| **PRD-FR-14** | O replay de DLQ **registra quem executou** (auditoria), restrito a ADMIN | `[09:36] Sofia` |

---

## 7. Requisitos não funcionais

| ID | Requisito | Rastreabilidade |
|----|-----------|-----------------|
| **PRD-NFR-01** | Latência ponta a ponta de notificação **< 10s** | `[09:02] Marcos` |
| **PRD-NFR-02** | Worker de entrega opera em **polling a cada 2s** (piso de latência ≈ 2s) | `[09:09] Diego` / `[09:10] Larissa` |
| **PRD-NFR-03** | Política de retry: **5 tentativas** com backoff **1m / 5m / 30m / 2h / 12h** (≈15h total) | `[09:17] Diego` |
| **PRD-NFR-04** | **Timeout de 10s** por chamada HTTP ao cliente; sem resposta em 10s = falha para retry | `[09:42] Diego` |
| **PRD-NFR-05** | **Tamanho máximo de payload: 64KB**; acima disso, erro (não envia, não trunca) | `[09:23] Sofia` / `[09:24] Diego` |
| **PRD-NFR-06** | Transporte **somente HTTPS** (TLS obrigatório) | `[09:23] Sofia` |
| **PRD-NFR-07** | Assinatura **HMAC-SHA256** sobre o corpo do request | `[09:20] Sofia` |
| **PRD-NFR-08** | Secret **por endpoint** (não global) com **rotação e grace period de 24h** | `[09:21] Sofia` |
| **PRD-NFR-09** | **Reuso dos padrões existentes**: logger Pino (`src/shared/logger/index.ts`), `AppError` e middleware de erro centralizado, módulos em `src/modules/*`, schemas Zod, prefixo `WEBHOOK_` nos códigos de erro | `[09:29] Bruno` / `[09:30] Larissa` |
| **PRD-NFR-10** | O envio **não pode bloquear nem causar rollback** da transação de mudança de status por falha/lentidão de cliente | `[09:04] Bruno` |

---

## 8. Decisões e trade-offs principais

As decisões arquiteturais estão registradas nos ADRs (nível de arquitetura); em altitude de produto:

1. **Outbox transacional no MySQL** — evento gravado na mesma transação da mudança de status garante consistência (commitou ⇒ evento existe; rollback ⇒ evento some), sem subir nova infra `[09:06] Diego` / `[09:07] Diego`. Ver [adrs/ADR-001-outbox-transacional-no-mysql.md](adrs/ADR-001-outbox-transacional-no-mysql.md).
2. **Worker em processo separado com polling** — desacopla entrega da API; polling de 2s atende o requisito de <10s `[09:09] Diego` / `[09:11] Diego`. Ver [adrs/ADR-002-worker-em-processo-separado-com-polling.md](adrs/ADR-002-worker-em-processo-separado-com-polling.md).
3. **Retry com backoff exponencial + DLQ** — 5 tentativas em ~15h, depois DLQ para debug/replay `[09:15] Diego` / `[09:17] Diego`. Ver [adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md](adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md).
4. **HMAC-SHA256 com secret por endpoint** — cliente valida origem/integridade; vazamento fica contido a um endpoint `[09:20] Sofia` / `[09:21] Sofia`. Ver [adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md](adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md).
5. **Entrega at-least-once com `X-Event-Id`** — garantir exactly-once exigiria coordenação bilateral e complexidade; opta-se pelo padrão de mercado (Stripe, GitHub) `[09:25] Diego`. **Trade-off:** empurra a responsabilidade de deduplicação para o cliente `[09:25] Sofia` / `[09:26] Marcos`. Ver [adrs/ADR-005-entrega-at-least-once-com-x-event-id.md](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
6. **Reuso dos padrões existentes do projeto** — AppError, Pino, error middleware, padrão de módulos e códigos de erro com prefixo `WEBHOOK_` `[09:30] Larissa`. Ver [adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md).

**Trade-off adicional (produto):** o polling de 2s estabelece um **piso de latência de 2 segundos**, aceito explicitamente como suficiente `[09:10] Larissa`. Filtragem e snapshot do evento na inserção da outbox estão descritos em [adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md](adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md).

---

## 9. Dependências

- **Máquina de estados de pedidos e `changeStatus` existentes** — a emissão do evento se integra ao fluxo atual de mudança de status (`src/modules/orders/order.service.ts`, transições em `src/modules/orders/order.status.ts`) `[09:40] Bruno`.
- **MySQL + Prisma existentes, sem nova infraestrutura** — outbox e DLQ usam o banco atual; nada de Redis/fila externa `[09:07] Diego`.
- **Responsabilidade do cliente (lado consumidor):** verificar a assinatura HMAC e **deduplicar por `event_id`**; isso será documentado no **portal do desenvolvedor** `[09:25] Diego` / `[09:26] Marcos`.
- **Autorização existente:** o replay de DLQ reaproveita o `requireRole` / role ADMIN já presente (`src/middlewares/auth.middleware.ts`) `[09:36] Larissa`.

---

## 10. Riscos e mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|---------|-----------|
| Outbox adiciona carga à transação de pedidos; pico de muitas mudanças de status gera rajada de envios (rate limiting de saída em aberto) | Média | Médio | Filtrar eventos na inserção (só grava se algum webhook do customer ouve aquele status) `[09:34] Bruno`; manter rate limiting como ponto observado e decidir depois `[09:39] Diego` |
| Teto de throughput do single-worker; ordering global não garantida | Média | Médio | Documentar como limitação conhecida (ordering só por `order_id` enquanto single-worker); caminho futuro de particionar por `order_id` ou lock pessimista `[09:12] Diego` / `[09:13] Diego` |
| Cliente offline por longo período ⇒ eventos acumulam e vão para DLQ | Média | Médio | 5 tentativas com backoff em janela de ~15h absorvem indisponibilidades planejadas; DLQ + replay manual como rede de segurança `[09:16] Diego` / `[09:17] Diego` / `[09:18] Diego` |
| Vazamento de secret do cliente (ex.: log de aplicação) | Baixa | Alto | Secret **por endpoint** (isola o blast radius) + rotação com grace period de 24h `[09:21] Sofia` / `[09:22] Sofia` |
| Prazo comercial (fim de novembro) vs. estimativa de 3 sprints incluindo revisão de segurança | Média | Alto | Escopo enxuto e priorizado; revisão de segurança reservada no fim do cronograma `[09:46] Larissa` / `[09:46] Sofia` |

---

## 11. Critérios de aceitação (nível de produto)

- Um cliente B2B consegue **cadastrar, editar, listar e remover** um webhook via API autenticada, recebendo a secret na criação `[09:31] Marcos` / `[09:33] Bruno`.
- Ao mudar o status de um pedido, o cliente é notificado em **menos de 10s** no caminho normal `[09:02] Marcos`.
- O cliente recebe apenas os **status que assinou** por endpoint `[09:33] Marcos`.
- Cada entrega chega **assinada (HMAC-SHA256, `X-Signature`)** e com **`X-Event-Id`** único; entrega repetida do mesmo evento é possível e o cliente deve deduplicar `[09:20] Sofia` / `[09:25] Diego`.
- URLs **não-HTTPS são recusadas** no cadastro `[09:23] Sofia`.
- Falhas são **reentregues com backoff (5 tentativas)** e, esgotadas, vão para a **DLQ** `[09:15] Diego` / `[09:17] Diego`.
- Um **ADMIN** consegue **reprocessar** um item da DLQ, com **registro de auditoria** de quem executou `[09:35] Diego` / `[09:36] Sofia`.
- O cliente consegue **consultar o histórico** de entregas recentes `[09:34] Marcos`.
- A **secret é rotacionável** com a antiga válida por **24h** em paralelo `[09:21] Sofia`.
- **Nenhuma** mudança de status é bloqueada ou revertida por falha/lentidão de cliente `[09:04] Bruno`.

---

## 12. Estratégia de testes e validação

- **Testes unitários:** assinatura HMAC (geração/verificação), agenda de backoff (1m/5m/30m/2h/12h), e mapeamento de transição de status → evento `[09:17] Diego` / `[09:20] Sofia` / `[09:32] Marcos`.
- **Testes de integração:** garantir que o evento é gravado na **mesma transação** da mudança de status (commit ⇒ evento existe; rollback ⇒ evento some); entrega pelo worker; caminho retry → DLQ `[09:40] Bruno` / `[09:06] Diego` / `[09:15] Diego`. Base de testes existente em `tests/` (ex.: `tests/orders.test.ts`).
- **Revisão de segurança obrigatória (Sofia):** reservar **pelo menos 2 dias úteis** antes do deploy para revisão do código de segurança, com foco em HMAC e geração de secret `[09:46] Sofia`.

---

### Anexos / rastreabilidade

- Transcrição da reunião: `TRANSCRICAO.md`
- Código relevante: `src/modules/orders/order.service.ts` (`changeStatus`), `src/modules/orders/order.status.ts` (máquina de estados), `src/middlewares/auth.middleware.ts` (`requireRole`/ADMIN), `src/shared/logger/index.ts` (Pino), `src/shared/errors/` (AppError)
- ADRs: `docs/adrs/ADR-001` … `docs/adrs/ADR-007`
