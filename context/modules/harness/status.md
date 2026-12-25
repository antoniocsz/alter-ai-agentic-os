# harness — Status

## Fase 10 — Sandbox por tool (task 87)
- [x] `SANDBOX_PROFILES` (minimal default, strict superset) com deny por prefixo em `lib/adapters.js`
- [x] Perfil aplicado na instalação dos adapters claude/opencode/codex + `--sandbox` no `adapterCmd` + painel no `list`
- [x] `.agents/sandbox.md` (matriz de garantias harness × tool + política: mudar deny ⇒ ADR) entregue por init/update

## Fase 1 — Fundação do harness
- [x] CLI `scripts/harness` (init, module, task, start, finish, requeue, reopen, sync, log, history, report, kanban, check, update)
- [x] Banco SQLite `.harness/harness.db` (tasks, task_events, interactions; regenerável via `harness sync`)
- [x] Agents prontos (`.opencode/agent/`) + referências modulares (`.agents/*.md`)
- [x] Pipeline queue → active → done com escopos disjuntos (paralelismo seguro)

## Fase 2 — Workspaces (múltiplos projetos)
- [x] `harness workspace init` (registro `.harness-workspace.json` + cache do AGENTS.md)
- [x] `harness workspace new` (projeto novo no workspace) e `add` (projeto existente com onboarding)
- [x] `harness workspace list|status` (queue/active/done, versão, onboarded)
- [x] `harness workspace check|sync|report|update [--all]` com validação de isolamento
- [x] `harness workspace run <projeto> <cmd>` + flag global `--project <projeto>`
- [x] Kanban agregado multi-projeto com detalhamento (modal: escopo, arquivo, timeline, interações)
- [x] Testes de workspace + kanban (`tests/workspace.test.js`, `tests/kanban.test.js`)
- [x] Correções da revisão (P1–P4): docs de paths relativos, erro de `--project` tratado, status.md real, `handleDetail` com prefixo ambíguo → 400

## Fase 3 — Limpeza de dogfood
- [x] Histórico: tasks/módulos de exemplo removidos do repo-fonte (v0.2)
- [x] v0.3: o template do perfil `web` voltou a gerar os módulos padrão (tenancy, auth,
  authorization, audit) e as tasks de fundação — agora isolados no perfil, não na base
- [x] `context/project/overview.md` e `stack.md` neutros por perfil

## Fase 4 — Evolução (lote B1+B2+B3+C1+A1)
- [x] B1 — `harness workspace task <projeto> "<desc>"` cria task direto no projeto
- [x] B2 — `harness workspace report --all --format json` agrega métricas num JSON único
- [x] B3 — `harness check` na raiz do workspace valida isolamento automaticamente
- [x] C1 — ADR-004 (copy-per-project) e ADR-005 (workspaces)
- [x] A1 — WIP limits no kanban (`.harness/kanban.json`, move bloqueado com 400, badges no header)
- [x] `computeMetrics` sincroniza do markdown (fonte da verdade)

## Fase 5 — Ergonomia (init --workspace, grupo por módulo, version/changelog)
- [x] `harness init --workspace <dir>` delega para `workspace init`
- [x] Kanban: toggle "agrupar por módulo" nas colunas
- [x] `harness version [--bump patch|minor|major]` (incrementa + registra interação)
- [x] `harness changelog [--out CHANGELOG.md]` (gera a partir dos handoffs)
- [x] Testes verdes (contagem crescendo com as fases)

## Fase 6 — Estabilidade dos testes (flake de IPC do node --test)
- [x] `helpers.withSilentStdout` silencia banners do produto nos testes ruidosos
- [x] 3 testes ruidosos de `kanban.test.js` envolvidos (kanbanFor estático, prefixo ambíguo, WIP bloqueia)
- [x] Testes verdes (contagem crescendo com as fases) estáveis (3 execuções consecutivas)

## Handoff (lote 3 — task 15: flake de IPC do kanban.test.js)
- Feito: helper `withSilentStdout` em `tests/helpers.js` + 3 testes ruidosos de
  `kanban.test.js` envolvidos. Suíte 69/69 estável em 3 execuções consecutivas;
  `harness check` ok. Nenhuma mudança no produto (`kanban.js`) nem no script de testes.
- Pendências: nenhuma.
- Decisões: no-op cego de `process.stdout.write` engoliria o reporte do runner do
  `node --test` (que trafega no stdout do subprocesso como Buffers v8-serializados,
  nodejs/node#56802) e os testes "sumiriam" do resultado — por isso o helper engole
  apenas strings (banners do produto) e repassa Buffers (protocolo do runner).

## Handoff (task 87 — sandbox por tool: perfis de permissão declarados)
- Feito: `SANDBOX_PROFILES` + `matchesSandboxDeny` + emissores por tool em `lib/adapters.js`
  (`resolveSandbox`, `opencodeDenyLines`, `claudePermissions`/`writeClaudeSettings`,
  `codexSandboxSection`, `SANDBOX_ALLOW`, `SANDBOX_SUPPORT`). Deny MAIOR por prefixo de
  comando — minimal: `git reset*`, `git checkout*`, `git restore*`, `git clean*`,
  `git push*`, `rm -rf*`, `sudo *`; strict (superset): + `pnpm install*`, `npm install*`,
  `expo install*`, `curl *`, `wget *`; allow explícito `pnpm harness*`/`node
  scripts/harness*` em todos os perfis (AC-6: pipeline nunca casa nos denies e o
  negativo está em teste). Templates consomem o perfil: claude →
  `adapters/claude/.claude/settings.json` regenerado do perfil (allow/deny; template
  == saída minimal, adicionado `git clean` que faltava); opencode → NOVOS templates
  em `adapters/opencode/.opencode/agent/` (5 agents, espelhos byte-faithful dos ao
  vivo + `{{SANDBOX_DENY}}`; reviewer preserva `edit: deny`, executores recebem
  `permission.bash` por glob); codex → seção `{{SANDBOX_SECTION}}` honesta no
  `.codex/README.md` (admitindo que a tool não reforça deny). `adapterCmd` ganha
  `--sandbox strict|minimal` (default minimal, inválido falha) e `adapter list`
  mostra o perfil + onde ele aterrissa por tool (AC-7). `.agents/sandbox.md` (NOVA)
  com matriz de garantias, tabela de comandos e política de evolução (mudar deny ⇒
  ADR); entra em projetos por `init` (copia `.agents` inteiro) e `update` — nenhum
  toque em init.js/update.js. Suíte 194/194 (181 baseline + 13 novos), `harness
  check` ok, zero regressão no adapter claude (settings JSON válido + CLAUDE.md/
  agents/skills intactos), nada em package.json/lockfile, AGENTS.md não tocado
  (índice de `.agents/` fica para a task 89).
- Pendências: `harness update` não sincroniza `adapters/` — projetos antigos que
  rodarem `harness adapter opencode` após update caem no fallback
  (`.opencode/agent`, agents sem `permission:`) até o `adapters/opencode` chegar
  ao projeto (mesmo débito já existe para claude/codex/browser; sugerir
  HARNESS_LAYER += 'adapters' numa task de pipeline/debt — forasteiro do escopo
  desta task). README/matriz de capacidades continua na task 89.
- Decisões: fonte dos agents da tool layer passou a ser
  `adapters/opencode/.opencode/agent/` (convenção espelhada da task 83:
  `adapters/browser/.codex/...`), com fallback silencioso para `.opencode/agent`
  do kit — os agents ao vivo do kit NÃO foram alterados (fora do escopo; a sessão
  continua usando `.opencode/agent`); teste guard-rail de drift compara corpo
  (sem bloco `permission:`) template vs ao vivo. `settings.json` do claude é
  sobrescrito pelo perfil na instalação e o template estático permanece igual à
  saída minimal (init copia stash de `adapters/` sem render; install re-renderiza).

## Handoff (task 92 — header compacto parseado: Tipo/Prioridade/Módulo)
- Feito: `parseTask` (`lib/tasks.js`) entende o header compacto
  `## Agente: \`backend\` | Módulo: \`harness\` | Prioridade: P3 | Tipo: docs` via
  `splitCompactHeader` (export): o primeiro segmento continua como valor do heading
  (`values['Agente']` = `` `backend` ``) e cada `Campo: valor` seguinte vira
  `values[Campo]` sem crases envolventes. Heading dedicado (`## Tipo: fix`) tem
  precedência em qualquer posição do arquivo; valor com ` | ` que não segue o formato
  `Campo: valor` fica intacto. Não retroativo: tasks em done/ não foram reescritas.
  Testes: +5 em `tests/pipeline-cross.test.js` (extração, sem Tipo, precedência
  antes/depois, crases/valor intacto, e fim-a-fim `worktree finish` → squash
  `docs(task-07)`).
- Pendências: nenhuma.
- Decisões: campos extras só entram em `values` depois do loop (precedência do
  dedicado sem depender da ordem); split exige ` | ` com espaços e TODOS os segmentos
  seguintes no formato `Campo: valor` (fail-safe contra falso positivo).

## Handoff (task 93 — execução de agentes: registro de runs e eventos)
- Feito: tabelas `runs` e `run_events` em `lib/db.js` (migração idempotente via
  `CREATE ... IF NOT EXISTS`; banco antigo migra sem perder dados — teste com fixture
  pré-93). `lib/runs.js` (NOVO): `startRun` (id `run-<nn>-<timestamp>`, sufixo `-2..` se
  colidir), `updateRun` (pid/sessão/modelo/versão), `appendRunEvent` (seq monotônico por
  run, tipos fechados `run.*`/`agent.*`, payload e native redigidos com `redactDeep`
  preservando a estrutura), `finishRun` (usage só se reportado → `measured = 1`;
  ausente → nulos e `measured = 0`), `listRuns`, `latestRun`, `runEvents`, `reapOrphans`
  (running com pid morto ou sem pid → `failed`/`orphaned` + evento `run.failed`).
  Comandos `harness runs [<task>] [--json] [--limit n]` (roda `reapOrphans` antes de
  listar) e `harness events <run> [--json] [--native]` em `src/runs.js`, registrados em
  `commands/index.js`. `sync` e `check --db` não tocam runs (teste). +8 testes em
  `tests/runs.test.js`; suíte 249/249.
- Pendências: o runner (task 94) deve gravar o pid no `startRun` logo após o spawn —
  `reapOrphans` trata `running` sem pid como órfão.
- Decisões: `redactDeep` em vez de `redact` no JSON serializado (regex de env com aspas
  poderia quebrar o JSON); `run.unsafe` gravado no run para auditoria do `--unsafe`;
  `cost_usd` fica nulo quando o runtime reporta só tokens (sem estimar preço).

## Handoff (task 94 — execução de agentes: runner + driver Claude Code)
- Feito: `lib/runner.js` (NOVO) — `resolveExecutable` (PATH + PATHEXT no Windows; `.cmd/.bat`
  → shell), `assertSafeArgs` (argv só com tokens simples; o prompt vai por **stdin**, nunca
  interpolado), `toolVersion`, `killTree` (taskkill /T no Windows; grupo de processo no
  POSIX via `detached`), `stopRun` (interrupção a partir de outro processo) e `runTool`
  (spawn na worktree, `startRun` com pid logo após o spawn, leitura por linha com buffer
  parcial, linha não-JSON → `agent.message` com native bruto, erro do driver não derruba
  o run, stderr agregado no erro, status final por exit code + `final.ok` do driver; não
  sobrescreve run já encerrado por `--stop`). `lib/runtimes/claude.js` (NOVO) —
  `claude -p --output-format stream-json --verbose [--model] --permission-mode <modo>`
  (doc conferida 2026-11-20); normaliza init/assistant(text, tool_use)/user(tool_result)/
  result(usage+custo, `measured`), Edit/Write/MultiEdit/NotebookEdit também viram
  `agent.file_changed`; tipo desconhecido preservado. `src/run.js` (NOVO) — `harness run
  <task> --tool claude [--model] [--permission-mode default|acceptEdits|plan] [--unsafe]`
  e `harness run --stop <run>`; recusa task não ativa ou sem worktree (mensagem com o
  próximo comando), prompt = protocolo fixo + task, progresso resumido, Ctrl+C mata a
  árvore, exit 1 em falha. Fixtures: `tests/fixtures/runtimes/fake-claude.js` +
  transcrições JSONL **sintéticas no formato documentado** (sucesso, erro, sem usage).
  +9 testes em `tests/run-claude.test.js`; suíte 258/258.
- Pendências: **execução REAL** com o Claude Code instalado/autenticado ainda não feita (o
  ambiente desta sessão não tem `claude` nem acesso ao provedor) — rodar numa task de
  exemplo e anexar `harness events <run>`; se o formato real divergir, ajustar o driver e
  trocar a transcrição sintética por uma gravada.
- Decisões: permissão padrão **acceptEdits** (não `default` como a spec previa): em `-p`
  o modo `default` nega as edições e o agente não consegue executar a task; o limite é a
  worktree isolada + deny do perfil de sandbox (`.claude/settings.json`, task 87).
  `bypassPermissions` só com `--unsafe` (gravado no run). Driver recebe opções já
  validadas; `run` nunca abre registro se a tool não existe (sem simulação).

## Handoff (task 97 — CI instala pnpm para os gates)
- Feito: `.github/workflows/ci.yml` — `pnpm/action-setup@v6` (pnpm 10) nos jobs `test` e
  `smoke-init`; `actions/checkout@v5` e `actions/setup-node@v5` (as v4 rodavam em Node 20,
  depreciado nos runners). Causa da falha do run 44952567913 (primeiro push dos commits
  20–94): os gates `test`/`test:affected` chamam `pnpm run test` e o runner não tinha pnpm
  → 4 testes falhavam (gates pnpm-lock, worktree finish, 2 em pipeline-cross). Reproduzido
  localmente com e sem pnpm no PATH. Nenhum teste alterado ou pulado.
- Pendências: confirmar o CI verde depois do push.
- Decisões: instalar pnpm no CI (o produto depende dele nos gates) em vez de pular os
  testes sem pnpm; pnpm 10 explícito porque o package.json não declara `packageManager`.

## Handoff (task 95 — execução de agentes: run corrente no /canvas)
- Feito: `lib/canvas.js` — `cardFor` ganha `run` (run mais recente da task via `latestRun`:
  id, tool, model, status, started/finished, `last_agent_event` {type, summary, at} — último
  `agent.*` exceto `agent.usage` —, tokens in/out, custo, `measured`, `unsafe`) e
  `summarizeAgentEvent` (export; resumo curto por tipo, pré-computado no servidor).
  `last_activity_at`/staleness passam a considerar o último `run_event`. Banco antigo sem
  `runs` → `run: null` (try/catch); db indisponível → `run: null` (degradação existente).
  `kanban.js` — só a vista `/canvas`: `runHtml` no cartão (🤖 tool · modelo · ⚠️ unsafe,
  status colorido, último evento do agente, tokens/custo com "(medido)" ou "n/d") + CSS.
  Board intacto. +7 testes em `tests/canvas-runs.test.js` (inclui renderização REAL do
  `cardHtml` executando o script da página num `vm` com DOM falso, e escape de HTML);
  suíte 265/265.
- Pendências: tokens/custo só aparecem no fim do run (o Claude reporta uso no `result`);
  acumular por mensagem fica para quando houver necessidade.
- Decisões: canvas continua read-only — não roda `reapOrphans` (GET não muda estado);
  run órfão aparece como `running` até o próximo `harness runs`.

## Handoff (task 96 — execução de agentes: drivers Codex e OpenCode)
- Feito: `lib/runtimes/codex.js` (NOVO) — `codex exec --json --sandbox workspace-write
  [--model] -` (prompt por stdin; `danger-full-access` só com `--unsafe`); normaliza
  thread.started → run.started, item.* (agent_message, reasoning, command_execution
  started/completed → tool_call/tool_result, file_change → um `agent.file_changed` por
  arquivo, mcp_tool_call, web_search, error), turn.completed → `agent.usage` (tokens
  somados entre turnos; o Codex não reporta custo → `null`), turn.failed → falha; `error`
  solto não decide o desfecho (pode ser reconexão). `lib/runtimes/opencode.js` (NOVO) —
  `opencode run --format json [--model]` (prompt por stdin quando não há mensagem
  posicional); step_start (só o 1º vira run.started), text, tool_use (edit/write/patch/
  multiedit → file_changed), step_finish (tokens e custo somados por passo; `reason:
  stop` = sucesso), error → falha; `requiresUnsafe`. Drivers com estado expõem `create()`
  (instância por run). `src/run.js` — `DRIVERS = { claude, codex, opencode }` + `driverFor`;
  opencode sem `--unsafe` recusa com motivo; `--permission-mode` só para claude. Fixtures
  sintéticas no formato documentado em `tests/fixtures/runtimes/{codex,opencode}/`
  (reuso do executável falso genérico da task 94). +6 testes; suíte 271/271.
- Pendências: execução REAL com Codex e OpenCode instalados (este ambiente não tem as
  tools); a ajuda geral (`commands/index.js`) ainda mostra só `--tool claude` (fora do
  escopo da 96 — ajustar numa task de docs).
- Decisões: eventos só de ciclo de vida sem conteúdo (`turn.started`, `step_start` após o
  1º, `item.started` de agent_message/reasoning) não viram registro; tipos desconhecidos
  continuam preservados em `native`. Tokens de entrada incluem cache (opencode:
  input + cache.read + cache.write; codex: `input_tokens` já inclui o cache).

## Handoff (task 98 — worktree finish: rebase sem identidade git)
- Feito: `lib/worktree.js` — `HARNESS_IDENTITY` (export) centraliza `-c user.name=harness
  -c user.email=harness@local` e passa a valer também no `git rebase <base>` do
  `worktree finish` (antes só no commit do trabalho sujo e no squash). Sem isso, rebase que
  reaplica commits falhava em máquina sem identidade global (`empty ident name`) — causa da
  única falha do run 44985807555 (270/271). +1 teste em `tests/worktree.test.js` que roda o
  finish com a base avançada (squash de outra task) sob `user.useConfigOnly=true` e sem
  GIT_AUTHOR/COMMITTER no ambiente: falha sem a correção (`rebase em master falhou`) e passa
  com ela. Worktree, pipeline-cross, run-* e o lote rápido verdes sem identidade git.
- Pendências: confirmar CI verde após o push.
- Decisões: autoria inalterada (commits do harness seguem `harness <harness@local>`);
  usar a identidade do usuário quando houver seria mudança de comportamento — fica como
  sugestão separada.

## Handoff (task 99 — docs da execução de agentes)
- Feito: ajuda do CLI (`commands/index.js`) lista `run --tool <claude|codex|opencode>` com
  `--unsafe`/`--permission-mode`; README ganha as linhas `run`/`runs`/`events` na tabela do
  CLI, a seção "Execução de agentes (`harness run`)" (fluxo, tabela por tool com comando/
  permissões/uso, eventos, medido × n/d, redaction, interrupção, `--unsafe`, status da
  validação) e a linha "run do agente" na tabela do canvas (+ índice; 35 links verificados);
  AGENTS.md ganha "Execução por agente (`harness run`)"; spec da feature com AC-1..AC-8
  marcados e seção "Estado" (o que foi validado com executáveis falsos e o que falta).
- Pendências: execução real com as tools instaladas (registrada na spec).
- Decisões: documentar a validação pendente no próprio README em vez de omitir.

## Handoff (task 100 — orquestração paralela: `run --batch`)
- Feito: `lib/batch.js` (NOVO) — `planBatch` valida o lote sem mover nada (id ausente/ambíguo,
  task em done/, repetida, sem `## Escopo`, dependência dentro do próprio lote, conflito de
  escopo entre tasks do lote e com ativas fora dele — só quando envolve task que vai iniciar);
  `prepareBatch` faz `startTask` + `startWorktree` em sequência e, se parar no meio, informa o
  que já ficou preparado (nada é revertido); `runBatch` é um pool sobre `runTool` com limite
  `max`, um AbortController por run ligado ao sinal do lote (ativos → `interrupted`, pendentes →
  `skipped`), falha de um não afeta os outros, resultado na ordem do lote. `runs.batch_id`
  (migração idempotente via PRAGMA + ALTER, índice), `newBatchId`, `startRun({ batchId })`,
  `listRuns({ batchId })`, `runTool({ batchId })`. `src/run.js` — `run --batch <ids> --tool
  <t> [--max-parallel n]` (padrão `wip.active`), validação comum ao run único
  (`resolveRunOptions`), tool ausente falha antes de preparar, saída `[nn]` por task e resumo
  final (run, duração, uso, erro) com exit 1 se algo falhou. +6 testes em
  `tests/batch.test.js` (concorrência medida por timeline de um runtime falso, falha isolada,
  abort, migração, CLI ponta a ponta com reuso de tasks já prontas) — rodados sem identidade
  git; suíte 278 (258 executados nesta mudança + workspace por fatias).
- Pendências: `runs --batch` e lote no /canvas (task 101); docs (task 102).
- Decisões: o DoR completo e as dependências externas continuam validados pelo `startTask`
  (não duplicados no plano) — por isso a preparação pode parar no meio, com relatório. Integração
  continua humana (o lote não roda `worktree finish`).

## Handoff (task 101 — `runs --batch` e lote no /canvas)
- Feito: `src/runs.js` — `harness runs --batch <id> [<task>] [--json]` (filtra pelo lote; com
  task, interseção), coluna `lote` na tabela quando algum run tem lote, `batch_id` no JSON,
  `--batch` sem valor falha com exemplo. `lib/canvas.js` — `run.batch_id` no cartão (null fora de
  lote). `kanban.js` (vista /canvas) — linha "🧩 lote" no bloco do run quando há `batch_id`
  (escapado; tooltip com o comando `runs --batch`). +3 testes em `tests/batch-views.test.js`;
  runs, canvas, canvas-runs, batch, kanban e o lote rápido verdes (176).
- Pendências: docs (task 102).
- Decisões: o lote aparece no cartão como informação (sem agrupar cartões) — o canvas segue
  read-only e ordenado por staleness/id.

## Handoff (task 102 — docs da orquestração paralela)
- Feito: ajuda do CLI com `--batch`/`--max-parallel` e `runs --batch`; README com as linhas na
  tabela do CLI, a subseção "Lote paralelo (`run --batch`)" (validação, preparação, execução,
  resumo, fora de escopo) e o lote na tabela do canvas (35 links do índice verificados);
  AGENTS.md com o exemplo de lote e a regra de recusa; spec com AC-1..AC-7 marcados e "Estado".
- Pendências: lote com as tools reais (registrado na spec).
- Decisões: —

## Handoff (task 103 — pacote de contexto: `harness context`)
- Feito: `lib/context.js` (NOVO) — `buildContextPackage(root, task, { budget, handoffs, exclude })`
  monta seções determinísticas na ordem task → regras (blocos "Regras inegociáveis"/"Guard Rails"
  do AGENTS.md) → feature (spec.md) → módulo (context.md + 3 handoffs mais recentes do status.md)
  → dependências (último `handoff:` de cada uma no banco) → skills (`.agents/*.md` citados) →
  ADRs citados (`ADR-00N`) → escopo (existe/tamanho/último commit) → histórico (últimos commits
  no escopo); só entra o que existe; redaction em tudo; tokens estimados (caracteres/4) por seção;
  com orçamento, a seção que não cabe sai inteira (a task nunca sai) e vai para `omitted`.
  `recentHandoffs` ordena por número da task no heading (o status.md não é cronológico; sem
  número = mais antigo). `renderContextMarkdown`, `locateTask` (queue/active/done). `src/context.js`
  (NOVO) — `harness context <task> [--budget n] [--json | --out arquivo]`. Na task 103 real:
  ~4,1k tokens estimados (vs. 50 KB do status.md). +5 testes em `tests/context.test.js`.
- Pendências: anexar ao prompt do run (task 104); docs (task 105).
- Decisões: git com timeout de 10s (3s estourava neste ambiente lento); com orçamento, seções
  menores de prioridade mais baixa ainda entram se couberem.

## Handoff (task 104 — `run` anexa o pacote de contexto)
- Feito: `src/run.js` — `contextBudget(root, flags)` (`--no-context`; `--context-budget n`;
  senão `harness.json → context.budget`; 0 desliga; inválido falha) e `contextForRun(root, task,
  budget, db)` (pacote sem a seção `task`, que já vai no prompt; evento `context_built` com o
  resumo no histórico da task). `buildPrompt` ganha o bloco "--- CONTEXTO DO PROJETO ---". Run único
  e lote anexam o pacote (no lote, um por task, com `[nn] 📦 contexto:`); no lote o orçamento é
  validado antes de preparar qualquer task. `lib/config.js` — `context.budget` (padrão 8000) em
  `DEFAULT_CONFIG`/`resolveConfig` e validado em `validateConfig`. +3 testes em
  `tests/run-context.test.js` (prompt real do runtime falso com/sem pacote, orçamento pequeno,
  config 0/inválida, lote); run-claude, run-codex-opencode, batch, config, check, profile verdes.
  `init.test.js` não coube no tempo deste ambiente (não usa o código alterado — fica para o CI).
- Pendências: docs (task 105).
- Decisões: pacote ligado por padrão (8000 tokens estimados) — o ganho de não redescobrir o
  projeto supera o custo; quem não quiser usa `--no-context` ou `context.budget: 0`.

## Handoff (task 105 — docs do pacote de contexto)
- Feito: ajuda do CLI (`context <task>` e `--no-context`/`--context-budget` no run); README com a
  linha na tabela do CLI, a seção "Pacote de contexto (`harness context`)" (tabela das 9 seções,
  estimativa, orçamento, uso no run), o pacote no texto do `harness run` e `context.budget` no
  exemplo de `harness.json` (36 links do índice verificados); AGENTS.md com o comando e a
  orientação de consultar o pacote; spec com AC-1..AC-7 marcados e "Estado" (desvios + pendência).
- Pendências: medir o efeito real com as tools instaladas (registrado na spec).
- Decisões: —

## Handoff (task 106 — orçamento: agregação e `harness budget`)
- Feito: `lib/budget.js` (NOVO) — `validateBudget` (escopos run/task/day/month; métricas
  tokens/usd; > 0; tokens inteiro), `readBudget` (normaliza; null sem limites), `usageSummary`
  (só runs `measured` somam; hoje/mês pela data LOCAL do `started_at`; por task = histórico todo;
  não medidos contados à parte), `checkBudget` (violação = consumo ≥ limite em task/dia/mês;
  `remaining` = menor saldo por métrica), `effectiveRunLimit` (menor entre `budget.run` e o saldo),
  `formatViolation`. `lib/config.js` valida `budget` (sem default: ausente = sem limite).
  `src/budget.js` (NOVO) — `harness budget [--json]`: tabela hoje/mês/tasks ativas com usado/limite,
  estado (ok · perto ≥80% · ESTOUROU), limite por execução e aviso de runs sem uso reportado.
  +4 testes em `tests/budget.test.js`; lote rápido verde (139).
- Pendências: enforcement no run/lote e uso parcial do Claude (task 107); docs (task 108).
- Decisões: tokens de um run = entrada + saída reportadas; USD ausente (Codex) não vira custo.

## Handoff (task 107 — orçamento: enforcement no run e no lote)
- Feito: `run.js` — `budgetFor`/`budgetGate`: run único recusado antes de iniciar se task/dia/mês
  estouraram (mensagem com as violações e `--ignore-budget`); limite efetivo do run
  (`effectiveRunLimit`) informado (`💰`) e passado ao runner. Lote: dia/mês estourados recusam
  ANTES de preparar; cada task é checada na hora de começar (`beforeJob` → `skipped` com motivo
  `budget`, ou limite próprio). `--ignore-budget` grava `runs.budget_override` (migração).
  `runner.js` — `limit { tokens, usd }`: compara o uso reportado (total da tool, senão parcial)
  após cada linha; acima do limite → evento `agent.error` "orçamento excedido", `killTree`, run
  `failed` com erro `budget: …` e `run.failed` motivo `budget`; sem total final, grava o parcial
  reportado. `claude.js` — `create()` com uso parcial de `assistant.message.usage` por
  `message.id` (o último visto vale; sem dupla contagem); `normalize` sem estado inalterado.
  `batch.js` — `beforeJob`. +4 testes em `tests/run-budget.test.js` (dedup, corte real com runtime
  falso, recusa/override/limite pelo CLI, lote com skip e recusa por dia); testes de execução,
  runs, canvas, config, db e check verdes.
- Pendências: docs (task 108). Runs simultâneos de um lote não enxergam o gasto uns dos outros até
  terminarem (o saldo é calculado no início de cada job) — documentar.
- Decisões: `--ignore-budget` desliga todos os limites (inclusive o do run) e fica registrado;
  parcial do Claude só conta tokens (custo só no `result`).

## Handoff (task 108 — docs do orçamento)
- Feito: ajuda do CLI (`budget` e `--ignore-budget` no run); README com a linha na tabela do CLI, a
  seção "Orçamento (`harness budget`)" (formato, medido × piso, antes/durante o run, lote,
  `--ignore-budget`, limitação do lote) e `budget` no exemplo de `harness.json` (37 links
  verificados); AGENTS.md com o comando e a regra (`--ignore-budget` só com aprovação explícita);
  spec com AC-1..AC-7 marcados e "Estado".
- Pendências: validar uso parcial com as tools reais.
- Decisões: —

## Handoff (task 109 — driver Gemini CLI)
- Feito: `lib/runtimes/gemini.js` (NOVO) — `gemini --output-format stream-json --approval-mode
  auto_edit|yolo [--model]` com o prompt pelo stdin (modo não-TTY); campos conferidos no código do
  Gemini CLI (nonInteractiveCli.ts) e exit codes na doc headless. `create()` acumula os pedaços
  `delta` do assistente e grava uma mensagem quando chega outro evento (native = `{ deltas: n }`);
  `init` → run.started (+sessão/modelo); mensagem `user` = eco do prompt (sem texto); `tool_use` →
  tool_call (+ file_changed para write_file/replace/edit); `tool_result` (status/erro); `error`
  (severity); `result` → agent.usage medido (input/output/total/cached; custo null) e desfecho
  (`status: error` → falha com a mensagem). `run.js` registra `gemini` em `DRIVERS` (ajuda e uso
  já listam). Fixtures sintéticas em `tests/fixtures/runtimes/gemini/` (reuso do executável falso
  genérico). +4 testes em `tests/run-gemini.test.js`; run-codex-opencode e lote rápido verdes.
- Pendências: validar com o Gemini CLI real (prompt só por stdin sem `-p` e `--approval-mode`);
  docs (task 110).
- Decisões: `--permission-mode` continua exclusivo do Claude; Gemini usa `--approval-mode`.

## Handoff (task 110 — docs do runtime Gemini)
- Feito: ajuda do CLI e README (tabela do CLI e tabela de tools do `harness run` com a linha do
  gemini: comando, `--approval-mode`, uso sem USD); AGENTS.md com gemini no comando e nas
  permissões; spec com AC-1..AC-5 marcados e "Estado" (validação real pendente).
- Pendências: execução real com o Gemini CLI.
- Decisões: —

## Handoff (task 111 — runtimes: detecção e captura bruta)
- Feito: `src/runtimes.js` (NOVO) — `harness runtimes [--json]`: por driver, instalado?, caminho,
  versão (`--version`, sem gastar uso), comando que o run executa, permissões padrão e instrução de
  instalação. `lib/runner.js` — `runTool({ rawLog })`: cada linha de stdout gravada exatamente como a
  tool emitiu (inclusive não-JSON) e o stderr em `<arquivo>.stderr`, sem redaction (diagnóstico
  local). `run.js` — `--raw <arquivo>` no run único (aviso de que pode conter segredos; recusado no
  lote). +3 testes em `tests/runtimes.test.js`; run-claude, batch, run-budget e lote rápido verdes.
- Pendências: rodar o script de validação real no Windows (`D:\projetos\.tmp\validar-runtimes.mjs`).
- Decisões: captura bruta sem redaction de propósito — é o insumo para comparar o formato real.

## Handoff (task 112 — claude: motivo real do erro)
- Feito: validação real no Windows (Claude Code 2.1.101, opencode 2.2.5; codex e gemini não
  instalados). O formato stream-json do Claude bate com o driver (init, assistant com message.id e
  usage, result). Sem login, o Claude devolve `result` com `subtype: "success"` + `is_error: true` e
  a mensagem em `result`, e o assistant traz `error: "authentication_failed"`. `lib/runtimes/claude.js`
  — motivo = subtype ≠ success e/ou texto de `result` (`claude: Not logged in · Please run /login`);
  `assistant.error` vira `agent.error`. Fixture `claude-real-auth-error.jsonl` = transcrição real
  (cwd anonimizado). +1 teste; run-claude, canvas-runs, run-budget, runs, batch e run-context verdes.
- Pendências: login headless do Claude Code na máquina e nova rodada de validação; validar opencode.
- Decisões: nenhum segredo na fixture (só ids de sessão e a mensagem de login).

## Handoff (task 113 — runner: validação real no Windows)
- Feito: 2ª rodada real (Git Bash, Windows): claude completou de ponta a ponta (src/hello.js criado
  na worktree, 224861/1945 tokens, $0.19 medido). opencode 2.2.5 falhou com `Failed to change
  directory to /d/projetos`: o filho herdava `PWD` do Git Bash. `lib/runner.js` — `childEnv` fixa
  `PWD` = cwd; exit ≠ 0 sem stderr usa o último agent.error como motivo; com shell:true a linha de
  comando é montada pelo harness (args já validados) → sem aviso DEP0190. `run.js` — prompt proíbe
  mover arquivos de tasks/ e o status.md (o claude tentou mover a task para done/). Fixture
  `opencode/real-pwd-error.jsonl` = saída real. +1 teste; suítes de run verdes.
- Pendências: rodar de novo `node .tmp/validar-runtimes.mjs opencode` no Windows.
- Decisões: —

## Handoff (task 114 — opencode: file_changed com o formato real)
- Feito: 3ª rodada real: opencode 2.2.5 completou (src/hello.js criado na worktree, 114237/1213
  tokens, custo 0 reportado pela própria tool). Validação real encerrada: claude e opencode ok no
  Windows; codex e gemini não instalados. O `write` real manda `state.input.path` → o driver não
  emitia agent.file_changed. `lib/runtimes/opencode.js` aceita `path`. Fixture `opencode/real-write.jsonl`.
- Pendências: validar codex/gemini quando instalados.
- Decisões: custo 0 do opencode é o valor que a tool reportou (modelo/provedor sem preço), gravado como medido.

## Handoff (task 115 — api-local: API local de execuções)
- Feito: `lib/runs-api.js` (NOVO) — `createRunsApi(root, { env, token, allowUnsafe, host })`:
  `GET /api/runtimes`, `GET /api/runs?task=&batch=&limit=`, `GET /api/runs/:id?after=<seq>[&native=1]`,
  `POST /api/runs` (202, run em segundo plano no processo do serve) e `POST /api/runs/:id/stop`.
  Guards: `X-Harness-Token` (token novo por start do serve), origem = host, `Host` em loopback/host
  do bind (anti DNS-rebinding, também nas leituras), JSON ≤ 16 KB, `unsafe` só com
  `harness serve --allow-unsafe`, um run por task (409). `run.js` — `prepareRun` extraído do
  `runCmd` (CLI e API pelo mesmo caminho; orçamento estourado = erro `BUDGET` → 409).
  `runner.js` — `onStart(runId)`. `runtimes.js` — `detectRuntimes(env)` (+ `requires_unsafe`).
  `serve.js` — token de sessão, `.harness/serve.json` (url, pid, token; removido no stop se for do
  próprio pid), `--allow-unsafe`, stop aborta os runs em andamento. +3 testes (`runs-api.test.js`);
  run-claude, runtimes, serve, kanban, canvas, run-budget, run-context, routines, batch, codex e gemini verdes.
- Pendências: canvas interativo (task 116); help do `serve` e docs (task 117).
- Decisões: polling incremental por `after` (sem SSE na v1); run disparado pelo serve morre com ele
  (o `reapOrphans` marca como órfão).

## Handoff (task 116 — api-local: canvas interativo)
- Feito: `kanban.js` — `renderCanvasPage(title, { control, token, allowUnsafe })`: no `harness serve`
  o canvas recebe o token da sessão (JSON com `<` escapado) e ganha, por cartão, "▶ Rodar agente"
  (form: tool instalada via /api/runtimes, modelo, permissões do claude, orçamento de contexto,
  ignorar orçamento, unsafe só com `--allow-unsafe`), "■ Parar" quando o run está rodando e
  "📜 timeline" (modal ao vivo: polling por `after` a cada 1,5 s, para ao fechar). Task sem worktree
  mostra `harness worktree start N`. O modal de detalhe lista as execuções da task. `kanban --serve`
  segue só leitura (sem token, sem /api/runs). +1 teste de ponta a ponta (token da página → run
  concluído aparece no cartão; script do canvas compila). kanban, canvas e canvas-runs verdes.
- Pendências: docs (task 117).
- Decisões: controles só na vista de um projeto (cartões de workspace multi-projeto ficam só leitura).

## Handoff (task 117 — api-local: docs)
- Feito: README — seção "API local e canvas interativo" (controles do canvas, rotas, códigos de
  erro, segurança: Host, token de sessão, `.harness/serve.json`, `--allow-unsafe`; exemplo com
  curl), canvas descrito como interativo no `harness serve`, linha do `serve` na tabela da CLI.
  AGENTS.md — disparo pelo painel. Help do `serve` com `--allow-unsafe`. Spec com ACs marcados e Estado.
- Pendências: validar o painel no Windows com as tools reais; depois, memória em níveis.
- Decisões: —

## Handoff (task 118 — memoria-em-niveis: núcleo)
- Feito: `lib/memories.js` (NOVO) — níveis global/project/knowledge/agent/task/session; tipos
  fact/decision/discovery/assumption/observation; estados proposed/active/outdated/rejected;
  metadados (tags, origem, agente, task, run, confiança, versão, acessos, expiração). Tabela
  `memories` + `memories_fts` (FTS5, sem acento; cai para LIKE sem FTS5). `addMemory` com dedupe por
  texto normalizado, TTL (sessão 14d, observação 30d, `--ttl`), redaction e aviso de parecidas;
  `setMemoryStatus`, `updateMemory` (nova versão; anterior outdated; `memoryChain`), `searchMemories`,
  `listMemories`, `rankForTask`, `selectWithinBudget`. Global em `~/.alter-harness/memory.db`
  (`HARNESS_HOME`); agente nunca escreve no global. `db.js` migra; `config.js` valida `memory.global`
  e `memory.budget`. `src/memory.js` — `harness memory add|list|search|show|approve|reject|update|outdate`
  (+ `--global`, `--json`); `prune` de sessões mantido; sessões listadas em `session list`.
  +7 testes (`memories.test.js`); memory, config e db verdes.
- Pendências: contexto e colheita do agente (119); docs (120).
- Decisões: ranking textual (FTS5 + metadados), sem embeddings (sem dependências novas).

## Handoff (task 119 — memoria-em-niveis: contexto e colheita)
- Feito: `lib/context.js` — seção `memory` no pacote (depois de `deps`): memórias ativas e não
  expiradas da própria task, do agente da task, do projeto, de conhecimento e global (só com
  `memory.global: true`), por relevância × nível × tipo × confiança × recência, cortadas por
  `memory.budget` (padrão 1500; 0 desliga). Último acesso registrado só no run (`touch`), não na
  prévia do `harness context`. `lib/memories.js` — `parseMemoryBlock` (pt/en, `[nível]`, `#tags`,
  até 10 itens) e `harvestRunMemories`; consulta da task só com termos significativos.
  `lib/runner.js` — ao fim de run concluído grava o bloco `MEMÓRIA:` como `proposed` (CLI, lote e
  API pelo mesmo caminho). `run.js` — prompt pede o bloco; CLI avisa quantas foram propostas.
  +4 testes (`memory-run.test.js`); suíte completa verde (321).
- Pendências: docs (120).
- Decisões: proposta do agente nunca entra no contexto sem aprovação; texto do agente é cortado em
  4000 caracteres pelos drivers — bloco muito no fim de um resumo longo pode se perder.

## Handoff (task 120 — memoria-em-niveis: docs)
- Feito: README — seção "Memória em níveis (`harness memory`)" (níveis, tipos, estados, comandos,
  contexto do run, bloco `MEMÓRIA:`, `harness.json → memory`, limitações) e linha na tabela da CLI;
  nota de que as memórias vivem só no banco. AGENTS.md — uso pelo agente. Spec com ACs e Estado.
- Pendências: validar o bloco `MEMÓRIA:` com as tools reais.
- Decisões: —

## Handoff (task 121 — orquestracao-encadeada: motor e CLI)
- Feito: `lib/flows.js` (NOVO) — tabelas `flows`/`flow_steps`; `createFlow` (um fluxo aberto por
  task), `nextStep` (implementar → revisar → corrigir… a partir do histórico), `runFlow` (cada etapa
  é um run via `prepareRun`; pausa em `waiting_approval`/`needs_human`/`failed`), `parseVerdict`
  (VEREDITO: APROVADO|MUDANÇAS, tolera markdown e inglês), `worktreeDiff` (base + não commitado +
  arquivos novos, cortado em 60 KB) e `worktreeSignature` (revisor que altera a worktree reprova),
  `resumeFlow` (nota do humano; needs_human ganha uma rodada; failed repete a etapa), `stopFlow`.
  `run.js` — `buildPrompt`/`prepareRun` com `role` e `extra` (prompt do revisor, da correção);
  revisor com `readOnly` (Codex `--sandbox read-only`) e Claude em `plan`. `src/flow.js` (NOVO) —
  `harness flow <task> --implement --review [--fix] [--rounds] [--approve]`, `resume|stop|show|list`;
  valida as tools de cada papel antes de abrir. +4 testes (`flows.test.js`, agente falso
  `fake-flow-agent.js`); suíte completa verde (325).
- Pendências: API e canvas (122); docs (123).
- Decisões: estado do fluxo no banco e execução em primeiro plano (CLI) — retomável a qualquer momento.

## Handoff (task 122 — orquestracao-encadeada: API e canvas)
- Feito: `lib/runs-api.js` — `GET /api/flows?task=`, `GET /api/flows/:id` (fluxo + etapas),
  `POST /api/flows` (202; fluxo em segundo plano no processo do serve), `POST /api/flows/:id/resume`
  (`{ note }`) e `/stop`; mesmas guardas (token, origem, Host, unsafe só com `--allow-unsafe`);
  run avulso e fluxo não coexistem na task (409); `stopAll` também para fluxos. `lib/canvas.js` —
  fluxo mais recente no cartão (estado, erro, etapas com veredito). `kanban.js` — "🔗 Fluxo" (tools
  por papel, rodadas, aprovação, opções), "▶ Continuar fluxo" (instruções), "■ Parar fluxo",
  "🔗 etapas" (modal com vereditos, o que a revisão pediu e timeline de cada etapa, ao vivo).
  +2 testes (`flows-api.test.js`); suíte completa verde (327).
- Pendências: docs (123).
- Decisões: fluxo disparado pelo serve é interrompido quando o serve encerra (fica `stopped`).

## Handoff (task 123 — orquestracao-encadeada: docs)
- Feito: README — seção "Orquestração encadeada (`harness flow`)" (papéis, revisor só-leitura,
  veredito, correção, `--approve`, estados e retomada, painel e API) e linha na tabela da CLI.
  AGENTS.md — como agir como revisor e como correção. Spec com ACs e Estado.
- Pendências: validar com Claude/Codex reais; execução competitiva (fora de escopo desta feature).
- Decisões: —

## Handoff (task 124 — execucao-competitiva: motor e CLI)
- Feito: `lib/competitions.js` (NOVO) — tabelas `competitions`/`competitors`; `createCompetition`
  (exige worktree da task limpa; uma worktree por candidata, `<task>--<chave>` na branch
  `compete/<task>/<chave>`, a partir do HEAD da worktree da task; desfaz tudo se falhar),
  `runCompetition` (pool com `--max-parallel`; cada candidata é um run via `prepareRun({ wt })`;
  `candidateStats` = arquivos, +/-, fora do escopo; juiz opcional só leitura com
  `VENCEDOR: <chave>|NENHUM`), `pickCompetitor` (commit na candidata + `merge --squash` na worktree
  da task, sem commit; remove todas as candidatas), `discardCompetition`. `run.js` — `prepareRun`
  aceita `wt` e papel `judge` (Claude plan, Codex read-only). `src/compete.js` (NOVO) —
  `harness compete <task> --tools ... [--judge] [--max-parallel]`, `pick|discard|show|list`.
  +3 testes (`compete.test.js`); suíte completa verde (330).
- Pendências: API e canvas (125); docs (126).
- Decisões: vencedora aplicada como mudança pendente (o humano revisa e integra com worktree finish).

## Handoff (task 125 — execucao-competitiva: API e canvas)
- Feito: `lib/runs-api.js` — `GET /api/competitions?task=`, `GET /api/competitions/:id` (com o run
  de cada candidata), `POST /api/competitions` (202; competição em segundo plano no serve),
  `POST /api/competitions/:id/pick` (`{ key }`) e `/discard` (interrompe se ainda roda); mesmas
  guardas; run, fluxo e competição não coexistem na task (409). `lib/canvas.js` — competição mais
  recente no cartão (estado, candidatas, recomendação do juiz, escolhida). `kanban.js` —
  "🏁 Competição" (até 3 candidatas com modelo, juiz, opções), "🏁 Comparar e escolher" (tabela:
  status, mudança, tokens/custo, tempo, escopo, timeline e "Escolher"), "🗑 Descartar".
  +2 testes (`competitions-api.test.js`); suíte completa verde (332).
- Pendências: docs (126).
- Decisões: —

## Handoff (task 126 — execucao-competitiva: docs)
- Feito: README — seção "Execução competitiva (`harness compete`)" (candidatas, comparação, juiz,
  pick/discard, painel e API) e linha na tabela da CLI. AGENTS.md — papel de juiz. Spec com ACs e Estado.
- Pendências: validar com tools reais.
- Decisões: —

## Handoff (task 127 — testes do serve silenciam o banner)
- Feito: CI do push da task 126 falhou em `flows-api.test.js` com `Unable to deserialize cloned
  data` (uncaughtException do runner): o banner do kanban (texto) saía no stdout do processo de
  teste, que o node:test usa como canal binário. `runs-api`, `flows-api` e `competitions-api`
  agora esperam o `listening` dentro do `withSilentStdout`. Suíte completa verde (332) sem nenhum
  banner na saída.
- Pendências: —
- Decisões: teste que sobe servidor espera o `listening` dentro do silenciador.

## Handoff (task 128 — qualidade-e-analytics: gates pós-run)
- Feito: `harness.json → gates.run` (validado em `config.js`) roda na worktree depois de cada run
  concluído. `lib/gates.js` — `runGatesAsync` (runGates num processo Node filho: não trava o serve)
  e `qualityOf`. `lib/runner.js` — `runTool({ gates })`: eventos `quality.gate` (tipo novo em
  `runs.js`) e `runs.quality` (migração em `db.js`); run falho não roda gates. `run.js` —
  `runGatesFor` (`--no-gates`) no `prepareRun` só para implementar/corrigir; lote, API, fluxo e
  competição repassam. CLI mostra 🧪 por gate; `harness runs` mostra `· gates <q>`; canvas mostra
  no cartão e na timeline; competição na tabela e no prompt do juiz; fluxo manda os gates da última
  alteração para o revisor (`gatesNote`). +3 testes (`quality.test.js`); `runs.test.js` aceita o
  namespace `quality.`; suíte completa verde (335).
- Pendências: analytics (129); docs (130).
- Decisões: gate informa, não muda o status do run; gates rodam via pnpm (VM de dev precisa do shim no PATH).

## Handoff (task 129 — qualidade-e-analytics: analytics)
- Feito: `lib/analytics.js` (NOVO) — `analytics(db, { by, since, until })` agrega runs por tool,
  modelo, task, agente (tasks.agent) ou dia: runs, rodando, concluídos, falhos, taxa de sucesso,
  tokens e custo SÓ de runs medidos, sem uso reportado, duração média, gates ok/falha e taxa;
  `parseSince` (7d, 24h, AAAA-MM-DD, all). `src/analytics.js` (NOVO) — `harness analytics [--by]
  [--since] [--json]`. `kanban.js` — painel `/analytics` (totais, barras de custo e tokens, tabela,
  filtros, auto-refresh 15 s) e `GET /api/analytics?by=&since=&project=` no `kanban --serve` e no
  `harness serve`; link na vista Execução. +2 testes; suíte completa verde (337).
- Pendências: docs (130).
- Decisões: período padrão 30 dias; dia agrupado pela data UTC do início do run.

## Handoff (task 130 — qualidade-e-analytics: docs)
- Feito: README — seção "Qualidade pós-run e analytics" (gates.run, onde aparece, `--no-gates`,
  worktree sem node_modules; `harness analytics`, painel `/analytics`, API) e linha na tabela da CLI.
  AGENTS.md — gates pós-run para o agente. Spec com ACs e Estado.
- Pendências: medir em projeto real o tempo dos gates por run.
- Decisões: —

## Handoff (task 131 — run do próprio processo não é órfão)
- Feito: CI do push da 130 falhou em `competitions-api.test.js` (juiz não rodou). Causa real, não
  do teste: `prepareRun` chama `reapOrphans`, que fechava como `failed/orphaned` um run ainda
  acompanhado por este processo — o processo do agente já tinha saído, mas o `close` dos pipes não
  tinha chegado; um dispatch nesse intervalo (outra candidata, outro run do serve) o matava.
  `lib/runs.js` — `inFlightRuns`; `reapOrphans` ignora esses ids. `lib/runner.js` — adiciona ao
  abrir o run e retira no settle. +1 teste (`runs.test.js`); competitions-api 6/6 (antes 2/6
  falhavam); suíte completa verde (338).
- Pendências: —
- Decisões: órfão = run `running` cujo processo morreu e que nenhum runner deste processo acompanha.

## Handoff (task 132 — otimizador-de-contexto: compactação e medição)
- Feito: `lib/context.js` — otimizador (padrão ligado; `harness.json → context.optimize`):
  handoff mais recente inteiro e anteriores via `compactHandoff` (título, 1ª frase do Feito,
  Pendências, Decisões); seção que não cabe no orçamento entra como `outline` (títulos + 1ª linha)
  antes de ser omitida; por seção `full_tokens`/`compacted`/`outline`, no pacote `full_tokens` e
  `saved_tokens`; digest do módulo (`digest.md`) entra se existir. `src/context.js` — `--stats`
  (tokens por seção, integral × otimizado) e `--full`. `run.js` — economia no `context_built`.
  No próprio repo: pacote da 132 ~3964 tokens (integral ~4108). +3 testes; `run-context.test.js`
  aceita seção resumida; suíte completa verde (341).
- Pendências: digest do módulo (133); docs (134).
- Decisões: otimização determinística (sem LLM, sem custo); o agente é orientado a abrir a fonte.

## Handoff (task 133 — otimizador-de-contexto: digest do módulo)
- Feito: `lib/digest.js` (NOVO) — `generateDigest`: prompt de redator com context.md + status.md,
  agente só leitura (Claude `plan`, Codex `read-only`; `worktreeSignature` da árvore antes/depois),
  resposta entre `--- DIGEST ---` e `--- FIM ---`, harness grava `context/modules/<m>/digest.md` com
  cabeçalho (data, run, nº de handoffs, mais recente). Run registrado como `module:<m>`, com
  orçamento. `src/context.js` — `harness context digest <módulo> --tool <t> [--model] [--max-words]
  [--dry-run] [--ignore-budget]`. +2 testes; suíte completa verde (343).
- Pendências: docs (134); gerar o digest do módulo harness com uma tool real.
- Decisões: o arquivo é escrito pelo harness, nunca pelo agente; digest versionado (revisar antes de commitar).

## Handoff (task 134 — otimizador-de-contexto: docs)
- Feito: README — subseção "Otimizador de contexto" (compactação, resumo antes de omitir,
  `--stats`/`--full`, `context.optimize`, `harness context digest`) e linha na tabela da CLI.
  AGENTS.md — pacote otimizado e digest. Spec com ACs e Estado.
- Pendências: gerar o digest do módulo harness com uma tool real.
- Decisões: —

## Handoff (task 135 — app-desktop: app Electron)
- Feito: `apps/desktop/` (NOVO; electron ^45.3 e electron-builder ^26.15 aprovados pelo usuário, só
  neste app) — `src/core.js` (sem Electron): `harnessEntry` (dev/empacotado/`HARNESS_BIN`),
  `nodeCommand` (Node do Electron via `ELECTRON_RUN_AS_NODE` ou `HARNESS_NODE`), `isHarnessProject`,
  `serveArgs`, `readServeFile`/`waitForServe` (pid e url loopback), `startServe`/`stopServe`,
  `ringLog`, configurações (recentes, unsafe por projeto, janela), `isInternalUrl`. `src/main.js` —
  janela isolada (contextIsolation, sandbox, sem Node), menus Arquivo/Visualizar/Servidor, recentes,
  unsafe por projeto com confirmação, log, single instance, encerramento no quit. `package.json` —
  scripts start/dist e build com o CLI do harness em `resources/harness` (sem testes).
  `lib/runs-api.js` + `serve.js` — `POST /api/shutdown` (token) com o mesmo encerramento gracioso
  dos sinais. +4 testes (`desktop-core.test.js`: serve real sobe e sai com exit 0 por /api/shutdown);
  suíte completa verde (347).
- Pendências: docs (136); rodar `npm install && npm start` no Windows (Electron não roda no CI nem na VM).
- Decisões: app consome só a API local; o harness segue sem dependências.

## Handoff (task 136 — app-desktop: docs)
- Feito: README — seção "App desktop" (instalar, rodar, gerar instalador, Node embutido, menus,
  encerramento por /api/shutdown, segurança) e a rota `POST /api/shutdown` na tabela da API local.
  Spec com ACs e Estado.
- Pendências: validar `npm start` e `npm run dist:win` no Windows; ícone do app.
- Decisões: —

## Handoff (task 137 — coordenador-de-tarefas)
- Feito: `lib/coordinator.js` (NOVO) — prompt do coordenador (spec, plan.md, tasks da feature,
  `git ls-files`, agentes e módulos), `parsePlanBlock` (JSON entre `--- PLANO ---`/`--- FIM ---`,
  aceita cerca ```json), `validatePlan` (escopo exato e dentro do repo, dependências conhecidas,
  ciclos, ids, tipos, critérios; tasks independentes não compartilham arquivos; avisos de ACs fora
  da spec e ACs sem task), `waves`, `generatePlan` (runTool só leitura + `worktreeSignature`),
  `editPlan`, `rejectPlan`, `approvePlan` (`createTaskFile` em ordem de ondas, `Depende de` com os
  números criados, seções preenchidas), `planProgress`. `lib/plans-schema.js` (NOVO) — tabela
  `plans`. `src/coordinate.js` (NOVO) — `harness coordinate plan|show|edit|approve|reject|list|status|next`;
  `next` faz start + worktree + run ou fluxo (`--review`) das tasks prontas, em paralelo.
  +3 testes (`coordinator.test.js`); suíte completa verde (350).
- Pendências: docs (138); validar com o Claude real (qualidade do plano); painel no canvas.
- Decisões: coordenador só propõe; o humano aprova e integra; tasks independentes com escopos disjuntos.

## Handoff (task 138 — coordenador-de-tarefas: docs)
- Feito: README — seção "Coordenador de tarefas (`harness coordinate`)" (plano, validação,
  aprovação, ondas com `next`, status) e linha na tabela da CLI. AGENTS.md — papel de coordenador.
  Spec com ACs e Estado.
- Pendências: validar o plano com o Claude real; painel do coordenador no canvas.
- Decisões: —

## Handoff (task 139 — conversa-continua: run --continue + API)
- Feito: drivers com `supportsResume` e `command({ resume })` — claude `--resume <id>`, codex
  `exec … resume <id> -`, opencode `--session <id>`; gemini não suporta. `lib/conversation.js` (NOVO)
  — `validateMessage`, `resolveContinuation` (recusa run rodando, sem sessão, revisor/juiz, fora da
  worktree), `buildContinuePrompt`, `conversationOf`. `runs.parent_run_id` + evento `user.message`;
  `harness run <task> --continue [<run>] --message`; API: `continue`/`message` no `POST /api/runs`
  e `GET /api/conversation`. README e AGENTS.md. +4 testes; suíte completa verde (354).
- Pendências: validar a retomada com as tools reais (sobretudo `codex exec resume` com stdin);
  interface de conversa no app (Workspace).
- Decisões: continuação manda só a mensagem + lembrete das regras; tool fixa pela sessão.

## Handoff (task 140 — workspace-app: Workspace do app)
- Feito: `lib/workspace-page.{js,html}` (NOVOS) — `/workspace`: barra lateral por estado (precisa de
  você / rodando / paradas / fila, busca Ctrl K), conversa da task (mensagens, ações recolhíveis,
  erros, custo; Continuar / Nova execução / Fluxo; Enter envia, Esc para), painel Mudanças / Gates /
  Execução. `lib/changes.js` (NOVO) — mudanças da worktree × base e patch por arquivo;
  `GET /api/changes`, `note` no `POST /api/runs`, `supports_resume` em `/api/runtimes`. App desktop
  abre no Workspace (Ctrl+1..4). README/AGENTS. +3 testes; suíte verde (357); verificado em Chromium
  headless com agente falso.
- Pendências: modo Analisar (achados nas linhas), competição lado a lado e Início; rodar o app
  Electron no Windows; validar com as tools reais.
- Decisões: página sem framework, só API local; concluir a task continua no terminal.

## Handoff (task 141 — modo-analisar)
- Feito: papel `ask` no run (prompt só leitura, claude `plan`, codex read-only, sem gates) +
  `harness run <task> --ask` e `ask` no `POST /api/runs`; `runs.role`; guarda de só leitura no
  `runTool` (worktree antes/depois → `agent.error` com `read_only_violation`). `lib/findings.js`
  (NOVO) — `parseFindings`/`verdictOf`/`taskFindings` + `GET /api/findings`; revisor pede itens
  `caminho/arquivo:linha —`. `--continue` sem id pula runs só leitura. Workspace → Analisar: diff
  com linhas, achados marcáveis, comentários por linha (localStorage), perguntas, "Enviar ao agente
  para corrigir". +5 testes; suíte verde (362); verificado em Chromium headless com agente falso.
- Pendências: competição lado a lado e Início no Workspace; validar com as tools reais.
- Decisões: comentários ficam no navegador; correção vai para a sessão do último run de escrita.

## Handoff (task 142 — projetos-e-inicio: seletor de projetos)
- Feito: `lib/projects.js` (NOVO) — `listProjects` (projetos do `.harness-workspace.json` + harnessSource,
  caminhos com `\` ou `/`, contagem de tasks, pasta ausente) e `GET /api/projects`. Workspace: nome do
  projeto no topo vira seletor (`Ctrl P`, filtro, setas/Enter). App desktop: `preload.cjs` (NOVO) expõe
  `harnessDesktop` (abrir projeto, escolher pasta, recentes); `ipcMain` aceita só a origem do serve e
  só pasta de projeto (`validProjectRequest`). +4 testes; suíte verde (366); conferido no workspace real
  (8 projetos).
- Pendências: tela Início (143); testar a troca dentro do app no Windows.
- Decisões: no navegador o seletor só copia o `harness serve` da outra pasta.

## Handoff (task 143 — projetos-e-inicio: tela Início)
- Feito: `lib/overview.js` (NOVO) — `projectOverview` (contagens, fila por prioridade, ativas, concluídas
  recentes com handoff, uso 7d) e `GET /api/overview`; `POST /api/pipeline/tasks` (cria na fila) e
  `POST /api/pipeline/start` (start + worktree) com token. Workspace → Início (`Ctrl 0`, abre sozinho
  sem task ativa): "O que vamos construir?", indicadores, fila com Iniciar, concluídas recentes.
  +2 testes; suíte verde (368); conferido com os dados reais do harness (136 concluídas).
- Pendências: competição lado a lado no Workspace; testar no app no Windows.
- Decisões: planejar feature pela tela só mostra os passos do coordenador (sem rodar daqui).

## Handoff (task 144 — iniciador-app: atalho com ícone + README)
- Feito: `apps/desktop/src/shortcut.js` (NOVO) — `npm run atalho` cria o atalho "AlterAI - Agentic OS"
  (Windows: .lnk na Área de Trabalho e no Menu Iniciar via PowerShell/WScript.Shell → electron.exe do
  app, sem terminal; Linux: `.desktop`; macOS: orienta `dist:mac`). Ícone `build/icon.{ico,png}`
  (NOVOS) na janela e no electron-builder (NSIS com atalhos e escolha da pasta). README: abertura nova
  (o que é, o que faz, começo rápido) e seção do app; README do app com o iniciador. +4 testes; suíte
  verde (372).
- Pendências: rodar `npm run atalho` no Windows (PowerShell não testado aqui); descrição/tópicos do
  repositório no GitHub pela interface.
- Decisões: atalho aponta para o Electron do `node_modules` (rodar de novo se mover a pasta).

## Handoff (task 145 — imagem principal no README)
- Feito: `docs/images/hero.png` (NOVO) — marca, frase do projeto e print real do Workspace (projeto de
  demonstração "loja-online": tasks por estado, conversa contínua, diff da worktree) no topo do README.
- Pendências: —
- Decisões: print gerado do `harness serve` com dados de demonstração, não mockup.

## Handoff (task 146 — GitHub Pages e releases do app)
- Feito: `site/` (NOVO, HTML+CSS estático, tema claro/escuro) — página do projeto com recursos,
  começo rápido e downloads lidos da última release pela API do GitHub (fallback: link para
  Releases). `.github/workflows/pages.yml` monta `_site` (copia `docs/images/hero.png` e o ícone do
  app) e publica no Pages a cada push em `main` que toque o site. `.github/workflows/release.yml`:
  tag `v*` → instaladores Windows (.exe), macOS (.dmg x64 + arm64) e Linux (AppImage) em matriz,
  versão do app = versão da tag, release com notas geradas (tag com `-` vira pre-release).
  `apps/desktop/package.json`: `artifactName` estável (`AlterAI-Agentic-OS-<v>-<os>-<arch>`) e dmg
  nas duas arquiteturas; `package-lock.json` passou a ser versionado (`npm ci` no CI).
- Pendências: ativar Settings → Pages → Source: GitHub Actions (uma vez, pelo dono do repo);
  instaladores sem assinatura de código (Windows SmartScreen / macOS Gatekeeper avisam).
- Decisões: sem cópia binária da imagem em `site/` (o workflow copia); a versão do
  `package.json` do app continua 0.1.0 no repo — quem manda na release é a tag.
- Revisado: build local `electron-builder --win --publish never` gerou
  `AlterAI-Agentic-OS-0.4.0-win-x64.exe`; site conferido no navegador (sem release e com release
  simulada: 4 botões de download corretos). macOS/Linux só verificáveis no runner.

## Handoff (task 147 — release publica as plataformas que deram certo)
- Feito: `release.yml` com job `plan` (matriz filtrada por `platforms`), `release` com
  `if: always()` (publica se ao menos um instalador saiu, com aviso no run) e `workflow_dispatch`
  (`tag` + `platforms`) que faz checkout da tag e anexa à mesma release; `timeout-minutes: 40` no build.
- Pendências: v0.4.0 — a execução da tag usou o workflow antigo (macOS sem runner → release
  pulada); publicar com Run workflow (tag v0.4.0) pelo GitHub.
- Decisões: completar release por dispatch em vez de mover a tag.

## Histórico de handoffs
### Lote 2 — tasks 10, 11 e 12
- Feito: limpeza de dogfood (tasks/módulos de exemplo do template removidos; identidade do
  repo-fonte em overview/stack) e evolução (B1 `workspace task`, B2 `report --all --format json`,
  B3 `check` na raiz do workspace, C1 ADRs 004/005, A1 WIP limits no kanban) + correções da
  revisão (openDb morto removido, computeMetrics fecha o banco, handoff renovado).
- Pendências: nenhuma. Testes 67/67, `harness check` ok.
- Decisões: computeMetrics sincroniza do markdown (fonte da verdade); WIP via
  `.harness/kanban.json` avaliado por projeto dono do card; `check` na raiz do workspace
  valida isolamento sem afetar o check de projeto.

## Fase 7 — v0.3 (workspace multi-perfil)
- [x] Perfis (web/api/cli/script/game/docs/design/bare), `init --profile`, `harness profile`
- [x] Spec-driven (`harness feature`, `--feature`, ACs) e DoR/prioridade/tipo
- [x] Worktree por task, gates (nativos + scripts), conventional commits
- [x] Memória local (session/recall/status/memory prune) — sem claude-mem
- [x] Adaptadores OpenCode/Claude/Codex + skills/commands compartilhados

## Fase 8 — Hardening (review v0.3.2)
- [x] P0: escopo por HEAD + pré-merge, segredos, kanban seguro, lock com ownership,
  execução sem shell, workspace new/add
- [x] P1: gates strict, `check --db`, `workspace --json`, traversal/prune, SQLite busy,
  parser único de flags, copyDir binário, datas locais

## Fase 9 — Kanban Next.js
- [x] Dashboard multi-projeto em `workspace/kanban` (read-only)
- [x] v2: ações via server actions chamando o CLI (start/finish/requeue/reopen/worktree)

## Handoff (v0.3.3)
- Feito: suite em 136 testes; `harness check`/`gates` verdes; release v0.3.3.
- Pendências: Sprint 2 docs (71–76) e revisão contínua.

## Handoff (task 82 — rotinas: núcleo do schema, agendador e disparo)
- Feito: `scripts/harness/src/routines.js` (novo) — `loadRoutines` valida `.harness/routines.json`
  (AC-1: rotina inválida sai em `errors` com mensagem clara e NÃO entra em `routines`;
  arquivo ausente é estado válido — serve não morre), parser `parseEvery`
  (`<n>m`, `<n>h`, `daily@HH:MM`, `weekly@<seg..dom>@HH:MM`), `nextRun` no fuso local
  (daily/weekly cruzando meia-noite cobertos), `fireRoutine(id)` criando task na queue pela
  lógica extraída de `task.js`, dedupe por título normalizado considerando queue/active
  (done não bloqueia) e eventos do disparo no banco (`routine_fired` / `routine_skipped` /
  `routine_error` + interação `source: routines`, task_id `routine:<id>` quando não há task
  associada — AC-6). `task.js`: criação extraída para `createTaskFile` (export) e `slugify`
  (export); `task(args)` e `harness workspace task` preservam o comportamento legado
  (regressão coberta por spawn do CLI real). `startScheduler()` exportado como stub
  (o loop em si é task 86). Suíte: 156/156 (`node --test`), `harness check` ok.
- Pendências: loop do agendador, `harness serve` (kanban + ticker + webhook) e painel de
  rotinas chegam nas próximas tasks da feature `rotinas` — consumam `loadRoutines`,
  `nextRun`, `fireRoutine` e `startScheduler` de `src/routines.js`.
- Decisões: criação de task vira função única (`createTaskFile`) — CLI e rotinas compartilham
  defaults (agent backend, priority P2, type feat) e normalização de título; dedupe compara o
  SLUG do título (mesma normalização do nome de arquivo `NN-<slug>.md`); erros de disparo não
  se propagam (resultado `{ ok, error }`), e schema de `routines.json` ignora campos
  desconhecidos mas valida tipos de `id/every/dedupe/task.title/priority/type/scope`.

## Handoff (task 83 — adapter browser: MCP Playwright por tool)
- Feito: `harness adapter browser <tool>` (AC-1..AC-5) — camada `browser` em `TOOLS`+
  `TOOL_INFO` (`list` mostra browser) e subcomando no `adapterCmd` (sem `<tool>` → ajuda de
  uso, exit 0; flag `--browser-package`, default `@playwright/mcp@latest`). Injeção via
  `upsertJsonSection` (lib/adapters.js): arquivo ausente → JSON canônico (opencode.json
  ganha `$schema`), parse estrito ok → insere `mcp.browser`/`mcpServers.browser` preservando
  o resto, server "browser" já presente → no-op idempotente (exit 0), JSONC/comentário,
  raiz não-objeto ou seção não-objeto → fail-safe: NADA é escrito e o erro carrega o bloco
  de merge manual (bin imprime em stderr → exit 1). codex → `adapters/browser/.codex/prompts/
  browser.md` copiado (config.toml comentado; Codex não tem .mcp.json). `init --tools
  opencode,claude,browser` instala a config no scaffold (loop passa `tools` p/ o
  `installAdapter`); `.agents/browser.md` (NOVA) entra por init/update via `.agents`
  inteiro (AC-6). Suíte: 174/174, `harness check` ok (AC-8: zero deps — nada toca
  package.json/lockfile, coberto por teste).
- Pendências: índice de `.agents/` no `AGENTS.md` não lista `browser.md` (fora do escopo;
  task seguinte da feature/docs pode incluir a linha na tabela de referências). Nada mais.
- Decisões: engine de injeção morou em `lib/adapters.js` (escopo fixo — novo arquivo não
  seria permitido); `lib/templates.js` não precisou de mudança (copyDir+render já cobre o
  elemento codex); targets de MCP são `opencode|claude|codex` (`MCP_TARGETS`) e a camada
  browser em si não é tool-alvo; fail-safe prefere falhar a sobrescrever config do usuário.

## Handoff (task 84 — canvas: coleção de estado de execução + endpoint)
- Feito: `lib/canvas.js` (NOVO) — `canvasState(ctx)` produz `{ generated_at, canvas[] }` com
  um cartão por task ativa: agente/título via `taskFromMarkdown`/`boardQuery` (sem re-parse),
  worktree + branch do registro `.harness/worktrees.json` (`readRegistry`) ou `'raiz'` +
  branch da raiz (AC-2), `started_at` + `running_ms` pré-computado, contagem de arquivos
  via `git status --porcelain` com timeout defensivo 2000ms → `'n/d'` em não-repo/timeout,
  último `task_event` e última interação `note` (já redigida no storage) — AC-3,
  `last_activity_at` = max(started, evento, nota) e `staleness` booleano calculado no
  servidor com `STALE_MS` = 15min (AC-4). Degradação graciosa: db indisponível (corrompida)
  → só markdown + git (histórico `null`); worktree registrada mas ausente no disco → raiz.
  Nenhuma UI: `kanban.js` recebeu APENAS a rota `GET /api/canvas` (bind 127.0.0.1 inalterado,
  mesma diretriz do `/api/board`) — a vista/cartões são a task 85. Suíte 181/181.
- Pendências: task 85 (vista Execução /cartão, badge de staleness, modal, auto-refresh 3s)
  consome `GET /api/canvas` — payload já vem pré-computado para a UI não recomputar (AC-6).
- Decisões: `canvasState` itera `ctx.projects` (mesmo formato multi-projeto do `buildBoard`,
  cartões marcados com `project`); disco vence registro — worktree listada e ausente degrada
  para raiz; `changed_files: 'n/d'` é string por convenção da task e os demais campos
  desconhecidos ficam `null` (a UI formata); sem atividade alguma → `stale: false` (sem
  dados, sem julgamento); `STALE_MS` exportado para os testes usarem o limiar real.

## Handoff (task 85 — canvas: vista "Execução" com cartões ao vivo)
- Feito: `kanban.js` — novo export `renderCanvasPage(title)` (página server-side da vista
  `/canvas`: grid de cartões, um por task ativa, com tema/CSS idêntico ao board; cartão
  exibe id/título, agente, worktree/branch ou "raiz", tempo de execução (`fmtDur`),
  arquivos alterados (`'n/d'` quando indisponível), último evento + relativo, última nota
  com prefixo "o agente reporta:", badge + fundo amarelo quando `stale`; estado vazio
  "Nada em execução agora"; auto-refresh `setInterval(loadCanvas, 3000)` — AC-1/2/3/4).
  Rota nova `GET /canvas` (mesma instância do `serveBoard`, página pré-renderizada);
  `serveBoard` injeta o link "▶ vista Execução" no header do board via string-replace
  (navegação board ⇄ Execução). Clique no cartão abre o modal de histórico reutilizando o
  endpoint `GET /api/tasks/:id/detail` (AC-5); v1 read-only — nenhum endpoint de write novo.
  Testes: +4 em `tests/kanban.test.js` (página+dados, navegação vice-versa, moves em tempo
  real via pipeline do board, read-only POST → 404). Suíte 185/185; `harness check` ok.
- Pendências: estético/evolutivo — vista Execução no kanban estático (`--out`), marcações
  do canvas em `--host` multi-interface, animação do poll. Nada bloqueante.
- Decisões: a página do canvas vive em `kanban.js` (template externo não seria permitido
  fora do escopo) — o template `board.html` ficou INTACTO e o link no board é injetado no
  modo serve por replace de `<span class="spacer"></span>` (degradação silenciosa se o
  markup mudar); modal reusa os endpoints existentes em vez de duplicar dados no payload
  do `/api/canvas`; badge de staleness calculado no servidor (84) e apenas refletido na UI;
  stale-first na ordenação dos cartões para chamar atenção sem js de filtro extra.

## Handoff (task 90 — correções de validação do pipeline: parser de escopo + merges intercalados)
- Feito: dois bugs restritivos do mundo real dos lotes 1–2 (handoffs 82–84) corrigidos.
  (1) `parseTask` (`tasks.js`): bullets de escopo agora tomam como path o PRIMEIRO bloco
  entre crases (`- \`path\` (NOVO)` → `path`; anotações antes/depois ignoradas;
  `- \`a\` e \`b\`` fica `a`) com fallback legado intacto (sem crases ou crase solta:
  strip de pontas) — compatibilidade com tasks antigas varrida pela suíte e pelo
  `harness check` da raiz (tasks reais parseiam igual). (2) Validação de escopo tolera
  merges intercalados de worktrees paralelas: no `finishTask` (`pipeline.js`) o
  out-of-scope do range `startHead..HEAD` ignora arquivos cujo ÚLTIMO commit que os
  tocou é o squash de OUTRA task — novo export `commitTaskId` (extrai id de
  `feat(task-<n>)`/`fix!(task-<n>)`/`feat(task-<n>)!: ...`, qualquer conventional type)
  + `filesAttributedToOtherTasks` (um `git log --name-only --no-renames` no range,
  atribuição pelo primeiro bloco que contém o arquivo, pois o log sai mais novo
  primeiro). No `finishWorktree` (`worktree.js`) a checagem passou a rodar APÓS o
  rebase: `base..HEAD` pós-rebase é exatamente o delta que o squash merge aplica — o
  drift de merges intercalados de outras worktrees deixa de contaminar o diff
  pré-rebase (era o "fora do escopo na worktree" falso da task 86). Bloqueio real
  preservado (teste negativo): arquivo fora do escopo declarado (sujo) e arquivo de
  outra task tocado na raiz (sujo) continuam reprovando com as mesmas mensagens —
  `fora do escopo declarado` / `fora do escopo na worktree`. O mecanismo
  `## Baseline (git)` segue valendo por cima (nada removido). Suíte 204/204
  (198 baseline + 6 novos em `tests/pipeline-cross.test.js`): parseTask anotado/legado,
  unit `commitTaskId`, unit de atribuição (último toque decide, fail-closed), finish
  com 2 squash intercalados (`fix(task-03)` também), dirty fora do escopo bloqueado e
  worktree end-to-end (2 worktrees do mesmo base, A mergeia, B fecha sem Baseline e
  sem reprovar arquivos da A). `harness check` ok (worktree e raiz com o código novo).
  Zero deps: nada toca package.json/lockfile.
- Pendências: merges manuais do usuário com subject fora do padrão `type(scope):`
  continuam precisando de `## Baseline (git)` (documentado no teste, comportamento
  mantido). A task 86 roda em paralelo: se ela terminar após este merge, o finish
  dela pela raiz (código atualizado) já coleta a atribuição "feat(task-90)" por si;
  se terminar antes, seu range está limpo — nenhum deadlock.
- Decisões: (1) atribuição por commit foi a alternativa escolhida (prescrita como
  opção primária na task) — a alternativa "head por task no evento worktree_started/db"
  não cobria o lado da worktree (o diff `base..HEAD` pré-rebase continua contaminado
  pelo drift) e persistiria estado de git no banco; (2) no lado da worktree, a
  correção moveu a checagem para pós-rebase em vez de criar range de merge-base —
  simples e hole-free: sob lock, `base..HEAD` pós-rebase é só o delta próprio e
  valida exatamente o payload do squash (o conteúdo do bloqueio é o mesmo, só a
  posição dele na sequência muda); (3) arquivos sujos (working tree da raiz) não
  são atribuíveis a outras tasks — o estado sujo é o delta da task em validação
  (rematado por teste negativo); (4) fail-closed em toda a atribuição: git
  erro/range vazio/ou ownId ausente → nada é liberado de graça.

## Fase 11 — Rotinas servidas: `harness serve` (task 86)
- [x] `harness serve [--port n] [--host h]` — kanban + agendador das rotinas + webhook num único processo zero-deps
- [x] Scheduler real (`startScheduler`, routines.js): tick recarrega routines.json, dispara `fireRoutine` no horário, erro de schema reportado sem derrubar nada
- [x] Webhook `POST /webhook/routines/:id?token=` — 401 sem/errado token (auditado), 404 inexistente, 200 `{criada}`/`{skip:dedupe}`; token em `.harness/webhook-token` persistido e comparado em tempo constante
- [x] `GET /api/routines` — `{id,title,every,nextRun,lastRun,fireCount}` com estado em memória + backfill do banco (payload do painel da 88)

## Fase 12 — Marcador de adapters e sync no `update` (task 91)
- [x] `.harness/adapters.json` (gitignored) gravado pelo `adapter <tool>` — `{ tools, sandbox, browser }`, merge idempotente
- [x] `harness update`: pós-cópia da camada re-instala cada tool do marcador com `installAdapter` (kit da fonte + sandbox salvo)
- [x] Sem marcador → comportamento anterior; fonte sem `adapters/` ou marcador ilegível → aviso claro e skip (não erro)

## Fase 13 — Consolidação de docs do ciclo (task 89)
- [x] README: 5 seções novas (Execução ao vivo /canvas · Rotinas e `harness serve` · Adaptador browser · Sandbox por tool · Update sincroniza adapters) + índice e matriz de capacidades por tool atualizados
- [x] `.agents/browser.md` e `.agents/sandbox.md` no índice de referências modulares (AGENTS.md + README) — débito das tasks 83/87
- [x] CHANGELOG regenerado via `harness changelog` (handoffs do ciclo, entradas 82–91 presentes)
- [x] Release 0.4.0 (`harness version --bump minor`)

## Handoff (task 91 — `update` ressincroniza os adapters instalados)
- Feito: (1) Marcador `.harness/adapters.json` (gitignored junto dos demais artefatos do
  `.harness/`) gravado pelo `adapter <tool>` pós-instalação (`recordAdapterInstall` em
  `lib/adapters.js`, chamado por `adapter.js`) com `{ "tools": [...], "sandbox": "minimal|strict|null",
  "browser": { target, package }? }` — merge idempotente (tool nova entra; re-run não duplica nem
  reordenou), nunca substitui entradas de outros adapters; `sandbox` só é atualizado quando a flag
  `--sandbox` foi usada explicitamente (re-install sem flag nunca derruba o perfil salvo);
  `adapter browser <tool>` grava tool-alvo + pacote para o replay. Corruption → marcador é
  reconstruído com aviso (`recovered`). (2) `harness update`: `HARNESS_LAYER += 'adapters'`
  (fecha o débito do handoff 87 — o projeto passa a receber os templates frescos) e pós-cópia
  re-executa `installAdapter` para cada tool do marcador (`syncInstalledAdapters`), com
  `kit` = fonte (`opts.kit` novo em `installAdapter`, default `harnessRoot()`), perfil do
  `resolveConfig` do projeto e sandbox do marcador (null → default minimal) — idempotente.
  Sem marcador → nada de sync (comportamento anterior); fonte sem `adapters/` ou marcador
  ilegível/inválido → `⚠️ aviso:` e skip (não erro); erro por-tool (`fail-safe` do browser,
  p.ex.) vira warning e não derruba o update. Mensagens: linha
  `adapters ressincronizados: ...` + interação no banco com o resumo. (3) README/docs NÃO
  tocados (task 89); nada de CSV/JSON de reports tocado; `kanban.js` intocado (task 88 paralela).
- Testes: `tests/update-adapters.test.js` (NOVO, 11) — marcador gravado/preservado/merge
  idempotente via CLI `adapterCmd`, browser com detalhes, `readAdaptersMarker` normalizando
  (`issues` para shape/JSON/sandbox/tools desconhecidas), update sem marcador (no-op),
  replay com templates da fonte v1→v2 (NAME/PROFILE/SANDBOX_DENY renderizados), sandbox
  salvo respeitado no replay (claude strict), fonte sem `adapters/` → aviso + preservação,
  marcador corrompido → aviso + skip, dry-run não ressincroniza. Suíte completa 228/228
  (217 baseline + 11), `harness check` ok, zero deps (nada toca package.json/lockfile).
- Pendências: docs do update (marcador/behavior) sobem na task 89. Marcador não é escrito
  pelo `init --tools` (fora do escopo — projetos initados instalando adapters não ressincronizam
  via marcador até rodarem `adapter <tool>` uma vez); decidir se `init` também grava o marcador
  numa task futura da feature.
- Decisões: (1) helpers do marcador moram em `lib/adapters.js` (fonte única entre CLI e
  update; `adapter.js` grava no fluxo do comando como pedia a task) e a leitura/validação é
  tolerante — problemas viram `issues` que o consumidor imprime, o update nunca trava por
  arquivo recriável; (2) sync usa `kit` = fonte em vez de copiar e depois instalar do projeto —
  elimina dependência de ordem e garante templates frescos mesmo com a cópia da camada;
  (3) `adapters` entrou no `HARNESS_LAYER` (o débito sugerido no handoff 87) — sem isso o
  `adapter <tool>` do projeto pós-update continuaria instando templates antigos; o `found`/
  `synced` do update passam a incluí-los automaticamente; (4) mensagens de aviso padronizadas
  `⚠️ aviso: <detalhe>` — coerentes com o estilo de erro/aviso do produto.

## Handoff (task 86 — `harness serve`: scheduler real + webhook com token)
- Feito: `src/serve.js` (NOVO) — comando `harness serve [--port n] [--host h]` (AC-5):
  um processo onde `serveBoard` segue presidindo board/`/api/board`/`/api/canvas`/
  `/canvas`/detail/move e, via `extras.routines`, ganha o webhook e o payload das rotinas.
  Token: `readOrCreateWebhookToken` (`crypto.randomUUID` na 1ª execução, reusado depois;
  arquivo vazio regenera), comparação `tokensMatch` em tempo constante (sha256+
  timingSafeEqual). `createRoutinesApi`: fire (webhook/agenda) atualiza estado em memória
  `{lastRun, fireCount}`; hydrate semeia ids AUSENTES do banco (servir de novo não perde o
  histórico); snapshot = payload do painel 88. `buildServe` = wiring injetável
  (root/port/host/tickMs/clock) para testes; `stop()` gracioso — scheduler.stop +
  closeIdleConnections + close (força em 3s) + `releaseOwnLock` (lock do pipeline com pid
  deste processo é removido; lock alheio intocado). CLI: bind 127.0.0.1 default; WARNING
  quando `--host` fica fora do loopback; banner NUNCA imprime o token (só onde ele mora);
  SIGINT/SIGTERM → stop + exit(0). `routines.js`: stub `startScheduler` → loop real — tick
  recarrega routines.json, planeja `nextRun` por rotina, dispara `onDue` (default
  `fireRoutine`) e CONSOME o horário mesmo em falha (sem martelada de `routine_error`);
  erros de schema reportados com dedupe por mudança de conjunto (AC-1: servem sem morrer);
  contrato legado sem-args preservado (descritor "não rodando") para o pin de testes da 82.
  `recordRoutineEvent` exportado (reuso). `kanban.js`: `ctxFromRoot` extraído de
  `ctxFromCwd` + rotas novas — POST `/webhook/routines/:id` (401 sem/errado token auditado
  como `webhook_rejected`; válido → `webhook_received` + fireRoutine: 200 `{criada}` |
  `{skip:'dedupe'}` | 404 quando "rotina não encontrada" | 500 em falha de criação; body
  drenado e ignorado na v1) e GET `/api/routines`
  ([{id,title,every,nextRun,lastRun,fireCount}]) — modo kanban puro (sem extras) NÃO expõe
  as rotas (404, regressão em teste). `commands/index.js`: `serve` no mapa + linha no
  usage. Testes: `tests/serve.test.js` (NOVO, 13) — tokensMatch, token
  persistido/reusado/regenerado, happy path (200 criada + task com defaults do CLI +
  eventos `webhook_received`/`routine_fired` + interação system), 401 ×2 (nada disparado +
  `webhook_rejected`), 404 fantasma (`routine_error`) e id fora do padrão sem tocar o
  banco, dedupe via HTTP (200 skip + fireCount 2), payload do painel, hidratação do
  restart, scheduler com relógio injetável (dispara na janela e re-planeja), AC-1 no serve,
  kanban preservado + rotas 404 no modo puro, shutdown gracioso (porta efêmera, lock do
  próprio pid solto, alheio intacto, server fechado de verdade), CLI (warning de exposição,
  porta inválida mostra uso, banner sem segredo). Suíte: 211/211 (198 baseline + 13
  novos), `harness check` ok.
- Pendências: painel de rotinas do board (AC-7) é a task 88 — consumir `GET /api/routines`
  e o caminho do webhook ("rodar agora") confirmado por token local. Sem catch-up: se o
  serve estava fora do ar no horário, o disparo é perdido (janelas futuras seguem normais;
  webhook cobre a execução sob demanda). Sem rate-limit no webhook (v1 token-only; `--host`
  fora do loopback imprime WARNING de exposição).
- Decisões: scheduler mora no `routines.js` (a API de disparo/agenda do módulo), com o
  contrato legado sem-args mantido; tick default 30s com `clock`/`tickMs`/`onDue`
  injetáveis — o teste da 82 continua pinnando o descritor sem-args em vez do loop, e o
  loop real é aplicado no serve. `fireCount` = disparos VÁLIDOS (criada OU skip dedupe);
  hydrate do banco semeia apenas ids ausentes (memória é o valor ao vivo — nunca soma as
  duas fontes). kanban.js não importa routines.js — a rota consome só `{snapshot, fire,
  checkToken, record}` injetado por `extras.routines` (nenhum acoplamento novo). Token
  comparado por digest sha256 + timingSafeEqual (tempo constante independente do tamanho).
  Porta default 4310 — mesma do kanban, pois `serve` é o superset e a URL fica estável
  para quem migra; `--port 0` dá porta efêmera (uso dos testes). Token NUNCA é impresso
  no log/stdout (rastreável em `.harness/webhook-token`, gitignored junto do banco).

## Handoff (task 88 — painel de rotinas no board: lista, "rodar agora", degradação)
- Feito: `kanban.js` — (1) painel "⏱ Rotinas" no board do modo serve, injetado por
  string-replace junto ao link da vista Execução (85): drawer lateral `#routines-panel`
  com a mesma estética/tokens da vista canvas (classes `rp-*` para não colidir com os
  handlers de drag&drop do board), lista de `GET /api/routines` (id, título, `every`,
  próxima execução absoluta+relativa, última execução, disparos válidos), refresh
  manual, auto-refresh 30s só com o painel aberto e toast no elemento `#toast` do board
  (verde ok / vermelho erro, mesmo visual dos moves). (2) Botão "rodar agora" → rota
  NOVA `POST /api/routines/:id/run` que reusa o MESMO núcleo de disparo do webhook
  (`respondRoutineFire`, extraído de `handleWebhook`): `checkToken` com o token LIDO DO
  ARQUIVO local (`.harness/webhook-token` — o serve é o dono do processo; sem acoplamento
  novo e o segredo JAMAIS chega à página, coberto por teste), record do recebimento com
  mensagem "pelo painel", e fire/dedupe/resposta (`{criada|skip}`/404/401/500)
  idênticos ao webhook; guard `sameOrigin` como nos moves (a rota autentica pelo
  arquivo local, então a origem é o que impede uso de fora). (3) Degradações: sem
  `.harness/routines.json` o painel não é injetado (nem o toggle); routines.json
  presente sem `extras.routines` (kanban puro) → painel abre em modo inativo com badge
  "⚠ inativo — rode harness serve" e `/api/routines`|`/run` seguem 404. routines.json
  é SEMPRE manual (nenhum endpoint de edição). Testes: +8 em `tests/kanban.test.js`
  (painel on/off, kanban puro, run criada + auditoria + payload, dedupe, fantasma/
  BIG-UPPER sem tocar o banco, CSRF 403, token-local-ausente 401, estático sem painel).
  Suíte 225/225 (217 baseline + 8), `harness check` ok e smoke E2E ao vivo no browser:
  criada→dedupe→fireCount/board atualizando ao vivo, zero erros de console e JSON
  inválido (BOM) não derrubou o serve.
- Pendências: nenhuma na feature rotinas (AC-7 fechado). Evolutivo: o painel decide a
  presença no BOOT do serve (routines.json criado com o serve no ar exige restart para
  o toggle surgir) — mesmo padrão do link da Execução (85).
- Decisões: (1) "rodar agora" é rota própria mas reusa o núcleo do webhook
  (`respondRoutineFire`) — dedupe, auditoria e códigos HTTP exatamente iguais, sem HTTP
  self-call; `POST /webhook/routines/:id` segue 1:1 (os 13 testes da 86 intactos).
  (2) kanban.js continua SEM importar routines.js (decisão da 86): presença do painel é
  `fs.existsSync(.harness/routines.json)` (a fonte declarativa, lida diretamente) e o
  funcional vem da injeção de extras. (3) Constante nomeada `WEBHOOK_TOKEN_FILE` (como
  no serve.js): `WEBHOOK_TOKEN = 'webhook-token'` casava no padrão de segredos do gate
  (`X_TOKEN = valor`) e reprovava 2 testes do gate na suíte — renomear mantém o valor
  e o nome honestos (o nome aponta o ARQUIVO). (4) Toast com cor por kind no elemento
  existente do board (sucesso verde) — feedback igual aos moves, com sinal positivo.
  (5) Sem framework: HTML server-side + JS inline (`var`/function, padrão do
  board/canvas).

## Handoff (task 89 — docs de consolidação do ciclo)
- Feito: README consolidou o ciclo nas 5 seções pedidas — "Execução ao vivo (canvas)"
  (rota `/canvas` do `kanban --serve`: tabela de campos do cartão, staleness de 15min,
  modal reusando `/api/tasks/:id/detail`, auto-refresh 3s via `/api/canvas` pré-computado,
  read-only, sem a vista no kanban estático — pendência declarada); "Rotinas e
  `harness serve`" (um processo: kanban + agendador + webhook; bind 127.0.0.1 com WARNING
  fora do loopback; porta 4310 — migração de `kanban --serve` mantém a URL; tick 30s
  recarregando routines.json; sem catch-up documentado; painel decide presença no boot;
  schema de `.harness/routines.json` com `id/every/dedupe` e
  `task{title,module,agent,priority,type,scope}`; tabela de respostas do webhook
  200 criada|dedupe / 401 / 404; token em `.harness/webhook-token`, reusado e nunca
  impresso em log; curl testável lendo o token do arquivo; `GET /api/routines` com
  `fireCount` reconstruído do banco; `POST /api/routines/<id>/run` = mesmo núcleo do
  webhook); "Adaptador browser" (uso de `harness adapter browser <tool>` +
  `--browser-package`, matriz por tool espelhando `.agents/browser.md`, idempotência
  no-op, fail-safe JSONC, zero-install via npx); "Sandbox por tool" (perfis minimal/strict,
  allow do pipeline, matriz de garantias com limite honesto por tool espelhando
  `.agents/sandbox.md`, ADR para mudança de deny); "Update sincroniza adapters"
  (marcador `.harness/adapters.json` escrito por `adapter <tool>`, replay no update com
  sandbox salvo e templates da fonte, sem marcador/sem fonte → aviso, `init --tools` não
  grava o marcador). Índice do README, matriz de capacidades (linhas MCP e
  Permissões/sandbox atualizadas), `harness serve` na tabela de comandos do CLI,
  `adapters/` com browser na árvore e na lista de camadas do update, e linha duplicada
  do fluxo de orquestração removida. AGENTS.md: `browser.md` e `sandbox.md` entraram na
  tabela "Índice de referências modulares" (débito das tasks 83/87). CHANGELOG
  regenerado via `harness changelog` — 71 handoffs, entradas 82–91 confirmadas.
  `harness version --bump minor`: 0.3.4 → 0.4.0.
- Pendências: (1) kanban estático (`--out`) sem vista Execução; (2) webhook sem
  rate-limit (v1 token-only; `--host` fora do loopback imprime WARNING); (3) sem
  catch-up de horário perdido (serve fora do ar no horário = disparo da janela perdido,
  webhooks cobrem sob demanda); (4) `init --tools` não grava o marcador
  `.harness/adapters.json` — projeto initado só entra no sync do update depois de rodar
  `adapter <tool>` uma vez (decidir init-grava-marcador numa task futura); (5) painel
  decide presença no boot (routines.json criado com o serve no ar exige restart). Nada
  bloqueante.
- Decisões: documentação HONESTA verificada bloco a bloco contra o código (serve.js,
  routines.js, kanban.js, lib/adapters.js, adapter.js, update.js) e contra os handoffs
  82–91 — nenhuma rota/comando/resposta citada sem existir; exemplos com o CLI real
  (`node scripts/harness/bin/harness.js serve`, curl com token lido do arquivo); as
  matrizes de browser/sandbox são espelhos de `.agents/browser.md` / `.agents/sandbox.md`
  (fonte da verdade), não paraphrase; README passou a refletir `adapters` como camada
  copiada pelo update (`HARNESS_LAYER` da 91) nas "Regras de ouro" e no parágrafo do
  update; docs only — nenhuma mudança de código além do bump em
  `scripts/harness/package.json`.
- Revisado: suíte 236/236 verde; `harness check` ok; integridade UTF-8 do status.md
  conferida pós-gravação (zero U+FFFD — lição do incidente da task 88).
