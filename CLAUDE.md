# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

This is **workflow-monorepo** — a deterministic multi-agent workflow engine. A workflow is a TS file
that imports from the `defineworkflow` package and exports a `defineWorkflow({ …, async run() { … } })`
default, orchestrating coding-agent invocations (`agent()`, `parallel()`, `pipeline()`) with durable,
crash-safe execution: every agent result is journaled by sequence number, so a run can be replayed
from a checkpoint without re-invoking the model. Scripts run in a VM sandbox, agents are dispatched
through pluggable harness adapters (Claude/Codex/Copilot CLIs or the raw Anthropic API), and progress
is streamed to a React+Ink terminal UI.

pnpm workspaces (pnpm ≥11), ESM-only, Node ≥24. Packages build with **tsup**, test with **vitest**,
lint with **oxlint**, format with **oxfmt**, and git hooks run via **lefthook**.

## Build / Test / Lint

- **Build all packages** (topological): `pnpm build`
- **Type-check**: `pnpm typecheck` — builds first (declarations feed dependent packages), then `tsc --noEmit` per package
- **Lint**: `pnpm lint` (oxlint)
- **Format**: `pnpm format` (oxfmt, writes) / `pnpm format:check` (oxfmt, CI-safe check). Config in
  `.oxfmtrc.json`, which excludes the vendored read-only `repos/`, the VitePress `apps/docs` site
  (Vue SFCs trip oxfmt's parser), and release-please-owned CHANGELOGs.
- **Unused code/deps**: `pnpm knip` — flags unused files, dependencies, and exports (config in
  `knip.json`; runs in CI after typecheck so each package's `dist/` exists). Read the knip
  false-positives note under `docs/solutions/developer-experience/` before acting on a finding.
- **Test (unit)**: `pnpm test` — vitest run, the `unit` project
- **Watch tests**: `pnpm test:watch`
- **Run a single test file**: `pnpm vitest run packages/core/src/runtime.test.ts`
- **Filter by test name**: `pnpm vitest run packages/core/src/runtime.test.ts -t "nested"`
- **e2e tests**: `pnpm test:e2e` — sets `WORKFLOW_E2E=1` and runs the `e2e` project (these spawn real agents and use tokens)
- **Run the example workflow end-to-end**: `pnpm example` (builds, then runs `packages/examples/src/haiku.workflow.ts` via the CLI — spawns a real Claude agent)
- **Docs site**: `pnpm docs:dev` / `pnpm docs:build` / `pnpm docs:preview` — the VitePress site at
  `apps/docs` (package `@workflow/docs`, private, never published). Excluded from `pnpm build` /
  `pnpm typecheck` (both filter out `./apps/*`) since it's a docs artifact, not a published package.

`lefthook` runs `format` (auto-fixes staged files with oxfmt and re-stages them), `lint`, and
`typecheck` in parallel on **pre-commit**, plus a scoped `react-doctor` health check when staged
files touch `packages/ui/src` (config in `packages/ui/react-doctor.config.json`); `test` runs on
**pre-push**.

### Test layout & conventions

Tests are **colocated** with source as `*.test.ts(x)` inside each package's `src/`. The vitest config
(`vitest.config.ts` — the `projects` array; Vitest 4 dropped the external `vitest.workspace.ts`) splits
them into two projects:

- **unit** — `packages/*/src/**/*.test.ts(x)`, excluding `*.e2e.test.ts`
- **e2e** — `packages/*/src/**/*.e2e.test.ts` only (gated behind `WORKFLOW_E2E=1`)

Add a test next to the code it covers. Reach for the shared, **deterministic** test helpers in
**`@workflow/test-support`** (private, never published) instead of hand-rolling fixtures:

- **Reusable fakes** (re-exported through this one import path): `createScriptedRunner()` /
  `createMockRunner()` (`@workflow/core`) for a deterministic `AgentRunner`, and
  `createFakeProcessRunner()` (`@workflow/adapters`) for adapter tests — don't spawn real CLIs in
  unit tests.
- **Leaf data factories**: `event(type, overrides)` (a type-safe per-variant `WorkflowEvent`
  builder), `agentResult()`, `usage()`, `agentRequest()`, `runCtx()`, `workflowSource()`. Each is
  `fixed defaults + a shallow Partial override` — spell out only the fields a test asserts on.
- **CLI-specific fakes** stay in `packages/cli/src/test-support.ts`: `fakeDeps(overrides)` builds a
  capability-grouped `AppDeps` (`clock`/`env`/`io`/`adapters`/`ui`/`consent`/`proc` — override a
  group shallowly, e.g. `fakeDeps({ ui: { start } })`), `memFs()`, and `runMeta()`.

**Determinism is the rule, not a style choice.** Factories never randomize — defaults are fixed
constants (`at: 0`, `outputTokens: 0`) and there is no shared mutable counter (it would leak state
across tests and break replay). **Do not add `faker.js`** or any random-data lib; for generative
coverage use **`fast-check`** (already a devDep — seeded and shrinking, so failures reproduce).

`@workflow/test-support` depends on `@workflow/core`/`@workflow/adapters` (it re-exports their
fakes), so it must **not** introduce a workspace dependency cycle: a cycle puts `core`/`adapters`/
`test-support` in one strongly-connected component, and pnpm then builds them **unordered**, so a
`--dts` build can start before its dependency emits declarations and the clean build fails (it only
passed locally with a warm `dist/`). Concretely: **`@workflow/core` must never depend on
`@workflow/test-support`** — `core` is the foundation the helpers are built on. The one `core` test
that needs leaf factories (`scripted-runner.test.ts`) defines its own local `agentRequest`/`runCtx`
mirroring the shared ones. Packages _above_ `core` (`adapters` tests aside — `ui`, `cli`, …) consume
`test-support` freely.

## TypeScript conventions

`tsconfig.base.json` is **strict** and then some — code must satisfy:
`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, and
`verbatimModuleSyntax` (so use `import type { … }` for type-only imports). Module resolution is
`Bundler`; everything is ESM.

**Errors are values, not exceptions.** The codebase uses **neverthrow** `Result<T, E>` throughout.
`@workflow/core` defines a `WorkflowError` tagged union (`AdapterSpawn`, `SchemaValidation`,
`SandboxViolation`, `JournalCorrupt`, `BudgetExhausted`, `AgentCapExceeded`, `HarnessNotDeclared`);
`AgentRunner.run()` and the schema/adapter helpers all return `Result`. Inside a workflow body the
runtime bridges a failed `Result` into a thrown `WorkflowThrow` so author code can use normal
`try/catch`/`await`. Match the surrounding `Result` style — don't introduce raw `throw`/`try` in
library code that already threads `Result`.

Schemas are **zod**; `@workflow/schema` is the only place that touches `z.toJSONSchema()` / `safeParse`.

**Immutability is structural, via `type-fest`.** oxlint can't enforce data-mutation immutability, so
enforcement lives in the type system. `@workflow/core/src/type-ext.ts` is the single blessed
type-utility vocabulary (re-exported from `@workflow/core`); **`type-fest` is a dependency of
`@workflow/core` only** — every other package imports `Immutable`, `JsonValue`, `Tagged`, `Simplify`,
etc. from `@workflow/core`, never `type-fest` directly. Conventions:

- **New state/data types** → write a mutable `…Shape` base interface and export
  `Immutable<Shape>` (deep `readonly`). Don't hand-sprinkle `readonly` per field — the wrapper makes a
  forgotten modifier on a new field structurally impossible (see `events.ts`'s `RunState`/`AgentState`).
  Construct/update via fresh object literals; mutable literals are assignable into `Immutable<…>` slots.
- **New nominal (branded) types** → `Tagged<Base, "Name">` (e.g. `RunId`, `AgentKey`, `ScriptHash`).
  Mint with a single `as` cast at a trusted boundary, behind the existing `oxlint-disable` note.
- **Parsed / ingress data** (JSON from disk, CLI `--args`) → type as `JsonValue` / `JsonObject` and
  expose as `Immutable<…>` so externally-sourced data is deeply frozen (e.g. `loadConfig`, `readMeta`,
  the authoring `args` global is `Immutable<JsonValue>`).
- The existing `consistent-type-assertions: "never"` rule blocks an `as Mutable<T>` escape hatch, so
  the `Immutable<…>` wrapper can't be trivially cast away.

## Architecture

Dependency direction: `schema` → `core` → `adapters` → `cli`, with `ui`, `examples`, `workflow`, and
the test-only `test-support` at the edges.
Packages are wired by **dependency injection** — `createRuntime()`, the CLI commands (`AppDeps`), and
the adapters all take their collaborators as arguments, which is what makes them testable with the
fakes above. `AppDeps` is **capability-grouped**: services stay top-level (`registry`, `config`) and
host capabilities are nested roles (`clock`, `env`, `io`, `adapters`, `ui`, `consent`, `proc`), so
each command declares only the slice it needs via `Pick<AppDeps, …>` and tsc catches accidental new
dependencies.

### `packages/core` — the execution engine

`createRuntime(deps)` returns the `Runtime` exposed to workflow scripts:
`agent()`, `parallel()`, `pipeline()`, `phase()`, `log()`, `workflow()`, `askUserQuestion()`, and
`budget`. Each `agent()`
call walks a fixed sequence: increment seq → emit `agent-queued` → check abort → **journal lookup by
seq** (return cached result on hit — this is how resume works) → budget gate → agent-cap gate →
acquire **semaphore** slot → convert zod schema to JSON Schema → invoke `runner.run()` → validate
output → record to journal → emit events → release slot.

`askUserQuestion(opts)` is deterministic human-in-the-loop: it **shares the agent seq counter** and
walks a subset of that sequence — emit `question-asked` → abort check → **journal lookup by seq**
(cached answer short-circuits, so resume never re-asks) → skip the budget/cap gates (a question costs
no tokens, isn't an agent) → acquire a dedicated **question lock** (only one prompt owns the keyboard;
in-flight agents keep running, concurrent questions queue) → resolve via the injected `deps.askUser`
handler → record the answer to the journal (`outputTokens: 0`) → emit `question-answered`. The answer
enters through the event/handler boundary, so replay is byte-identical. In the CLI, foreground runs
resolve it via the Ink `QuestionPrompt` (a `{type:'answer'}` UI action); headless runs resolve from the
`--answers` map, then the question's `default`, else fail fast with a `WorkflowError`.

Key invariants when editing the runtime:

- **Determinism / sandbox** (`sandbox.ts`): scripts run in a Node `vm` context. `transformScript()`
  rewrites `export default defineWorkflow(...)` (so `run()` is invoked with the live runtime) and the
  legacy `export const meta = …` form, strips `import ... from "defineworkflow"` lines (and the legacy
  `workflow` specifier), and wraps the body in
  an async IIFE; `extractMeta()` runs the script with sentinel-throwing stubs to read the metadata
  cheaply (used for the consent gate before a real run — for a `defineWorkflow` file it reads the
  metadata object passed in). `Date.now()`, `Math.random()`, and argless `new Date()` are **forbidden**
  inside the sandbox — they would break journal replay. Don't add nondeterministic globals.
- **Budget** is a _soft_ gate, not a reservation — under concurrency a run can overshoot because
  several agents read `remaining()` before any records. `remaining()` is `Infinity` when no cap is set.
- **Nested workflows** are one level deep only: `workflow()` creates a child runtime that **shares the
  parent's budget** but whose own `workflow()` throws.
- **Events are the observable** (`events.ts`): the runtime emits a typed `WorkflowEvent` stream;
  `reduce(state, event)` rebuilds `RunState`, which is what the UI and registry consume. New runtime
  behavior should surface through events, not side channels.

`HarnessId` = `"claude" | "codex" | "copilot" | "raw-api"`.

### `packages/adapters` — harness backends

Each adapter implements `AgentRunner { id, capabilities, run(req, ctx) }` and maps the uniform
`AgentRequest` → a specific backend: `claude.ts` (CLI `--json-schema`), `codex.ts` (schema via temp
file, output read back from a file), `copilot.ts` (prompt + validation/retry loop), `raw-api.ts`
(Anthropic SDK directly — needs `ANTHROPIC_API_KEY`). `generic.ts` builds a config-driven adapter for
any CLI. Process spawning goes through the `ProcessRunner` abstraction (real or fake). Schema handling
differs per backend, so `coercion.ts` (`runWithSchemaRetry`) + `json.ts` (`extractJson`, AJV
validator) normalize/repair model output with retries. `detect.ts` probes `PATH` for available CLIs
and declares each adapter's `capabilities` (native schema, token reporting, tool events).

### `packages/cli` — `workflow` binary

Bin entry `workflow` → `dist/cli.js`. `dispatch(argv, deps)` is a pure router over `AppDeps`:

```
workflow run <script> [--args '{...}'] [--detach] [--yes] [--mock] [--answers '{...}']
workflow watch <id> | list | resume <id> | stop <id> | save <id> | adapters
workflow <name> [--args ...]      # run a saved workflow by name
```

`--mock` runs the whole workflow against a fabricating runner (`createMockRunner` in core) instead
of a real harness: every `agent()` returns schema-valid dummy data, so authors can iterate on control
flow, phases, and the UI with **no agents spawned and no tokens spent**. It always runs foreground,
skips the consent gate, and the declared harness need not be installed (still validated for typos).

`--answers '{"<key>":"<value>"}'` pre-supplies answers for `askUserQuestion()` calls, keyed by each
question's `key`. It's the headless story: a non-TTY/`--detach`/CI run resolves each question from this
map, then the question's `default`, else fails fast (`WorkflowError`) rather than hanging on input. The
map is threaded onto the run meta so a detached child reads it back; `watch` shows questions read-only.

A workflow's harness is **declared in `meta.harness`** and is the single source of truth — there is no
auto-detect and no CLI/config override of it. `adapter-select.ts` resolves that to an adapter
instance. Runs are persisted by `registry.ts` under `~/.workflow/runs/{runId}/` (events + journal as
JSONL) which is what powers `watch`, `resume`, and `save`. `consent.ts` gates execution: non-TTY/CI,
`--yes`, or a saved consent auto-allows; an interactive TTY prompts. Foreground runs render the Ink UI
with pause/stop/save controls; `--detach` spawns a headless child you tail via `watch`. Config is
layered from `~/.workflow/config.json` then `./.workflow/config.json` (`config.ts`).

### `packages/ui` — Ink TUI

React + **Ink** terminal dashboard. `startUi({ subscribe, … })` subscribes to the event stream; on a
TTY it renders a throttled (100ms) three-pane layout (phases / agents / detail) driven by `RunState`

- pure `selectors.ts`, with `navReducer` handling arrow/vim navigation. Non-TTY falls back to
  plain-text log lines (`line-log.ts`). UI interactions are emitted back through an `onAction` callback.
  When `RunState.pendingQuestion` is set (an `askUserQuestion()` is waiting), `App.tsx` swaps to
  `QuestionPrompt.tsx` — markdown question + arrow-selectable choices + an optional "Other" free-text
  input — and routes keypresses there; submitting dispatches a `{type:'answer'}` action. The non-TTY
  log renders questions as `?`/`↳` lines.

### `packages/workflow` — the authoring entrypoint

The public package (npm name `defineworkflow`) that workflow files import from. It exports `defineWorkflow`,
the runtime primitive stubs (`agent`/`parallel`/`pipeline`/`phase`/`log`/`workflow`/`askUserQuestion`),
`z` (the engine's zod instance), `args`, `budget`, and types (`AgentOptions`, `AskUserQuestionOptions`,
`HarnessId`, `WorkflowMeta`, …).
These imports exist purely for TypeScript/editor support — autocomplete and compile-time checks; the
runner strips them and injects the live runtime values into the sandbox at execution time (see
`transformScript()` above). It replaces the old ambient `workflow-globals.d.ts` as the source of editor
types, and also provides the `defineworkflow` CLI bin. **Schema authoring is zod-only**: `agent({ schema })`
takes a **zod schema** (`z.object({ … })`) and returns the schema's inferred output type (e.g.
`await agent(p, { schema: z.object({ n: z.number() }) })` resolves to `{ n: number }`); without a schema
the result is the raw text as `unknown`. The runtime converts zod → JSON Schema via `@workflow/schema`'s
`toJsonSchema` at the boundary before any adapter/harness sees it (JSON Schema remains the internal/harness
format; a non-zod schema reaching `agent()` fails fast with `SchemaValidation`). `pipeline()` is typed —
fixed-arity overloads (1–5 stages) infer each stage's `prev` from the prior stage's return, so workflow
bodies need no casts; 6+ stages fall back to an untyped variadic. The sandbox also injects `URL` /
`URLSearchParams` (deterministic host globals), so `new URL(u)` works in a workflow.
`defineWorkflow` makes the metadata type-safe: e.g.
`harness` only accepts `"claude" | "codex" | "copilot" | "raw-api"`, so tsc rejects typos. The
metadata fields are `name`, `description`, `harness`, `phases`, the optional `whenToUse?: string`
(a hint shown in the saved/bundled workflow list), and the optional `output?: string`. When `output`
is set, a finished run's return value is persisted there — `result.json` holds the value verbatim and
each top-level string field is also extracted to its own file (`<key>.<ext>`, extension sniffed from
content); when omitted, the return value is only printed to the terminal. Either way the CLI always
prints the returned object on completion (`artifacts.ts` + `emitArtifacts` in `execute.ts`).

**Multi-file workflows.** A workflow may be a single file _or_ a folder: a slim **entry** file that
exports `defineWorkflow({...})` plus local helper files (schemas, prompts) imported with relative
paths, so the entry reads like a table of contents:

```
multi-file-haiku/
├── haiku.workflow.ts   # the entry — `export default defineWorkflow({...})`
├── schemas.ts          # `export const HaikuSchema = z.object({ … })`
└── prompts.ts          # `export function haikuPrompt(topic) { … }`
```

Imports are restricted to **local relative files + `"defineworkflow"`** — npm imports are rejected
at bundle time, which keeps the sandbox deterministic by construction. Before the sandbox runs, the
CLI **bundles** the entry's local imports into one self-contained source string (esbuild, in
`packages/cli/src/bundle.ts`, with `defineworkflow` external); that bundle is what gets snapshotted
to the registry, so `save`/`resume`/`--detach` are all self-contained. `meta` still lives in the
entry's `defineWorkflow({...})` call as a pure literal. Schemas may now live at a helper file's top
level (`export const X = z.object({ … })`) — they no longer must be declared inside `run()`. **Known
limitation:** a nested `workflow("name")` target must be single-file or a saved (already-bundled)
workflow; a hand-placed multi-file nested workflow is not bundled by the nested resolver.

### `packages/examples`

Runnable example workflows (private), each with a `pnpm --filter @workflow/examples <script>`
entry (several also have a root-level shortcut). `src/haiku.workflow.ts` is the minimal
single-`agent()` example (a `defineWorkflow` default export); run via `pnpm example` or
`workflow run packages/examples/src/haiku.workflow.ts --yes`. `src/multi-file-haiku/` is the
multi-file counterpart (entry + sibling `schemas.ts`/`prompts.ts`), run via `pnpm
example:multi-file`. Other examples cover specific engine features: `tri-harness.workflow.ts` (same
task run on claude/codex/copilot, then judged — `pnpm tri-harness`), `question.workflow.ts`
(`askUserQuestion()` — `pnpm question`), `zod-mock.workflow.ts` (minimal schema-authoring smoke test
— `pnpm zod`), `worktree.workflow.ts` (`isolation:"worktree"` running two parallel agents in
isolated cwds), `feature-pipeline.workflow.ts` (a full on-disk TDD pipeline: implement → review →
refactor), and the multi-file `deep-research/` and `vue-newsletter.workflow.ts` (parallel research
fan-out, adversarial verification, synthesis). The root `pnpm newsletter` shortcut for the latter is
stale — its first step, `pnpm --filter @workflow/newsletter build`, targets a package name that no
longer exists in the workspace (pnpm silently no-ops on an unmatched filter rather than failing), so
prefer `pnpm --filter @workflow/examples vue-newsletter` directly.

### `packages/test-support`

Private, test-only package — the shared home for deterministic test helpers (see _Test layout &
conventions_ above). `src/factories.ts` holds the leaf data factories (`event`, `agentResult`,
`usage`, `agentRequest`, `runCtx`, `workflowSource`); `src/index.ts` also re-exports the engine's
reusable fakes so tests have one import path. Never imported by production code.

### `apps/docs`

The public documentation site (private package `@workflow/docs`, never published) — **VitePress**,
with Vue components (`@dagrejs/dagre` + `roughjs`) powering hand-drawn-style architecture diagrams
under `.vitepress/theme/`. Content covers the authoring guide (`guide/index.md`), the sandbox
(`guide/sandbox.md`), agent lifecycle, concurrency, journal/resume, events, and terminal UI, plus
adapter (`adapters.md`) and CLI (`cli.md`) reference. Run locally with `pnpm docs:dev`; build with
`pnpm docs:build`. It's excluded from the root `pnpm build`/`pnpm typecheck` (`--filter=!./apps/*`)
and from `oxfmt` (`.oxfmtrc.json` — Vue SFCs trip its parser), since it's a docs artifact rather than
a published workspace package.

## Reference

- `docs/solutions/` — searchable knowledge store of past problems and learnings, one file per
  problem with YAML frontmatter (category/tags/problem_type). Read the relevant file **before**
  implementing or debugging in a documented area; add entries with the `compound` skill after solving
  something. `index.md` is auto-maintained — don't edit it by hand.
- `docs/superpowers/specs/` and `docs/superpowers/plans/` — design specs and implementation plans
  (orchestrator design, per-package plans, the VitePress docs-site design).

## Reference repositories

Source-of-truth code for libraries we depend on. Treat as **read-only reference material** — do not edit files under `repos/`. When asked about a library listed below, explore its source here first instead of guessing or relying on training data.

- `repos/ink/` — https://github.com/vadimdemedes/ink.git @ master (squashed)
