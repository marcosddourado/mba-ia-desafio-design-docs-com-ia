# Da Reunião ao Documento — Processo de Produção do Pacote de Design Docs

> Este README documenta **o processo** de produção da entrega. O enunciado original do desafio está preservado no histórico do Git (commit inicial deste arquivo) e o cenário completo está em [`TRANSCRICAO.md`](TRANSCRICAO.md).

## Sobre o desafio

O desafio é transformar a transcrição literal de uma reunião técnica de ~55 minutos ([`TRANSCRICAO.md`](TRANSCRICAO.md)) — na qual tech lead, PM, engenheiros e segurança fecharam a arquitetura de uma nova feature, o **Sistema de Webhooks de Notificação de Pedidos** — mais o **código existente** de um Order Management System (OMS em Node.js + TypeScript + Express + Prisma + MySQL) em um **pacote completo de design docs** acionável o suficiente para um time (ou um agente) começar a implementar.

A regra central é **rastreabilidade total**: cada requisito, decisão ou restrição registrado nos documentos precisa ter origem identificável — uma fala da reunião (`[hh:mm] Nome`) ou um arquivo real do código. Nada pode ser inventado. E a restrição de **não alterar o código** (`src/`, `prisma/`, `tests/`) é absoluta: a entrega é puramente documental; o código serve apenas de contexto. O papel aqui é de **maestro** da IA — definir o que produzir, escrever bons prompts, revisar criticamente e refinar — e não de copiar-e-colar da transcrição.

## Ferramentas de IA utilizadas

| Ferramenta | Papel no processo |
|------------|-------------------|
| **Claude Code (Opus 4.8)** | Ferramenta principal. Leu o código e a transcrição diretamente do repositório, mapeou os pontos de integração, redigiu todos os documentos e montou o tracker. |
| **Subagentes paralelos (Claude Code / skill `dispatching-parallel-agents`)** | Fan-out de tarefas independentes: um agente mapeou o código (áreas, caminhos reais, números de linha), outro extraiu da transcrição decisões/requisitos/descartes com carimbos `[hh:mm] Nome`; depois, agentes paralelos redigiram ADRs e documentos. |
| **Tools de leitura/verificação do Claude Code** (`Read`, `Grep`, `Bash`) | Verificação anti-alucinação: cada caminho de arquivo e número de linha citado foi conferido contra o repositório real antes de entrar no documento. |

## Workflow adotado

A ordem seguiu a lógica "decisões primeiro, consolidação por último", conforme a ordem de execução sugerida no enunciado:

1. **Contextualização com IA (fan-out).** Dois agentes em paralelo: (a) mapa do código — módulos, `changeStatus`/`$transaction`, máquina de estados, classes de erro, `requireRole`, error middleware, logger Pino, com caminhos e linhas reais; (b) extração da transcrição — decisões fechadas, requisitos, restrições, e **o que foi descartado/adiado** (tão importante quanto o que entra).
2. **ADRs primeiro.** As 6 decisões principais + 1 secundária viraram **7 ADRs** (formato MADR), produzidos em paralelo. As decisões formam o esqueleto do "como implementar".
3. **RFC.** Consolidou a proposta técnica sobre os ADRs (nível de arquitetura, conciso), com alternativas descartadas e questões em aberto, linkando os ADRs.
4. **FDD.** O documento mais profundo: schema Prisma, contratos de endpoint (request/response), payload, HMAC, laço do worker, retry/DLQ, matriz de erros `WEBHOOK_*`, observabilidade e a seção obrigatória **"Integração com o sistema existente"**.
5. **PRD.** Produzido depois dos técnicos — com RFC/FDD/ADRs em mãos, virou uma consolidação em altitude de produto (problema, escopo, métricas, riscos).
6. **Tracker.** Varredura de todos os documentos prontos, ligando cada item à sua fonte (`TRANSCRICAO`/`CODIGO`/`DERIVADO`).
7. **README do processo** (este arquivo), por último.

Princípio transversal: **verificar antes de escrever**. Nenhum caminho de arquivo entrou num documento sem ser conferido no repositório.

## Prompts customizados

Dois dos prompts dirigidos usados (adaptados ao contexto do desafio):

**1) Extração filtrada da transcrição (separar o que entra do que NÃO entra):**

```text
Você é um analista de requisitos. Leia TRANSCRICAO.md inteira. Extraia, SEM inventar
nada, e sempre com o carimbo [hh:mm] Nome de origem:
  1. DECISÕES FECHADAS (arquiteturais) — o que foi efetivamente decidido.
  2. REQUISITOS FUNCIONAIS explícitos.
  3. REQUISITOS NÃO FUNCIONAIS com números (latência, timeout, tamanho, tentativas...).
  4. RESTRIÇÕES e ganchos com o código existente.
  5. DESCARTADOS / ADIADOS — ideias levantadas e explicitamente rejeitadas ou
     empurradas para o futuro. Esta lista é obrigatória e tão importante quanto as demais.
  6. QUESTÕES EM ABERTO — pontos não decididos.
Se algo não tiver carimbo de fala claro, NÃO inclua. Não parafraseie a ponto de mudar o sentido.
```

**2) Redação de ADR com rastreabilidade obrigatória (MADR):**

```text
Escreva o ADR-00X sobre a decisão "<decisão>", em português, no formato MADR com as seções:
Status, Contexto e Problema, Decisão, Alternativas Consideradas, Consequências
(### Positivas e ### Negativas e Trade-offs), Referências.
REGRAS:
- Toda afirmação de decisão/alternativa/consequência traça para a transcrição via [hh:mm] Nome
  OU para um caminho de arquivo REAL do repo (verifique que o arquivo existe antes de citar).
- Pelo menos uma alternativa real discutida na reunião, com o trade-off que a descartou.
- Nada de requisito inventado. Se não há origem, não escreva.
- Decisores = participantes da reunião; Data = 2026-07-25; Status = Aceito.
```

## Iterações e ajustes

Momentos concretos em que a saída da IA precisou de correção:

1. **Bug de verificação de caminhos (falsos negativos).** O primeiro script de validação usava `sed 's/[.:].*//'`, que cortava a extensão `.ts` e reportava todos os caminhos como inexistentes. Corrigido com `grep -rhoE` do padrão de caminho e teste direto `[ -e "$p" ]`. Resultado: todos os caminhos existentes confirmados, e apenas os arquivos a criar (`src/worker.ts` e o módulo `src/modules/webhooks/`) sinalizados como **novos/propostos** (correto — são arquivos a criar, não existentes).
2. **FDD incompleto frente à checklist.** A primeira versão do FDD tinha os fluxos e a matriz de erros, mas faltavam seções obrigatórias dos critérios de aceite: **exemplos de request/response** nos contratos, seção nomeada **"Integração com o sistema existente"** (≥4 caminhos reais) e **"Observabilidade"** (métricas, logs, tracing). Foram adicionadas numa segunda passada, com os caminhos reconferidos no repo.
3. **Meta quantitativa sem fala literal.** O alvo de produto "≥99% dos eventos entregues dentro da janela de retry" (PRD, O3) não é uma fala da reunião — é uma derivação da política de 5 tentativas em ~15h. Em vez de apresentá-lo como fato da transcrição, ele foi **marcado explicitamente como meta derivada** no PRD e isolado na seção `DERIVADO` do tracker, preservando a regra de não inventar.
4. **Fronteira RFC × FDD.** Trechos de detalhe de implementação que haviam surgido no RFC foram movidos para o FDD, mantendo o RFC conciso ("o que propomos e por quê") e evitando duplicação — conteúdo repetido entre documentos é sinal de altitude errada.

Foram ~3–4 ciclos principais de geração → revisão crítica → ajuste de prompt/conteúdo → nova geração até a consistência final.

## Como navegar a entrega

Ordem de leitura sugerida (do "porquê" ao "como", refletindo a fronteira de altitude entre os documentos):

1. **[`docs/PRD.md`](docs/PRD.md)** — produto/negócio: problema, escopo, métricas, riscos. *Por que e o quê?*
2. **[`docs/RFC.md`](docs/RFC.md)** — arquitetura (conciso): abordagem, alternativas, questões em aberto. *Como pretendemos resolver?*
3. **[`docs/adrs/`](docs/adrs/)** — as 7 decisões fechadas (MADR):
   - [ADR-001 — Outbox transacional no MySQL](docs/adrs/ADR-001-outbox-transacional-no-mysql.md)
   - [ADR-002 — Worker em processo separado com polling](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md)
   - [ADR-003 — Retry com backoff exponencial e DLQ](docs/adrs/ADR-003-retry-com-backoff-exponencial-e-dlq.md)
   - [ADR-004 — Assinatura HMAC-SHA256 com secret por endpoint](docs/adrs/ADR-004-assinatura-hmac-sha256-com-secret-por-endpoint.md)
   - [ADR-005 — Entrega at-least-once com X-Event-Id](docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
   - [ADR-006 — Reuso dos padrões existentes do projeto](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
   - [ADR-007 — Filtragem e snapshot de evento na outbox](docs/adrs/ADR-007-filtragem-e-snapshot-de-evento-na-outbox.md)
4. **[`docs/FDD.md`](docs/FDD.md)** — implementação, o documento mais profundo. *Como construir, em detalhe?*
5. **[`docs/TRACKER.md`](docs/TRACKER.md)** — rastreabilidade de cada item à sua fonte. *De onde veio cada coisa?*

Contexto de apoio: [`TRANSCRICAO.md`](TRANSCRICAO.md) (a reunião) e o código do OMS em `src/`, `prisma/`, `tests/` (referência, **não alterado**).
</content>
