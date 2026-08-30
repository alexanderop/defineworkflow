# Multi-file workflows

<p class="wf-eyebrow">packages/cli/src/bundle.ts</p>

A workflow can be **one file** or a **folder**. The CLI runs both the same way —
`workflow run <path>` — so pick whichever fits the workflow's size.

**Single file** — everything in one `*.workflow.ts`. Best for small workflows.

**Multi-file** — a slim *entry* file that exports `defineWorkflow({...})`, plus local helper
files (schemas, prompts, …) imported with **relative paths**, so the entry reads like a table
of contents:

```
multi-file-haiku/
├── haiku.workflow.ts   # the entry — `export default defineWorkflow({...})`
├── schemas.ts          # `export const HaikuSchema = z.object({ … })`
└── prompts.ts          # `export function haikuPrompt(topic) { … }`
```

```bash
workflow run multi-file-haiku/haiku.workflow.ts --yes
```

## How it's loaded

<RoughDiagram
  direction="LR"
  caption="the entry's local imports are flattened into one source string before the sandbox ever sees it"
  :nodes="[
    { id: 'entry', label: 'entry.ts', sub: 'defineWorkflow({...})' },
    { id: 'schemas', label: 'schemas.ts' },
    { id: 'prompts', label: 'prompts.ts' },
    { id: 'esbuild', label: 'esbuild', sub: 'bundle.ts', accent: 'amber' },
    { id: 'bundle', label: 'bundle', sub: 'one source string' },
    { id: 'sandbox', label: 'sandbox', accent: 'cyan' },
    { id: 'registry', label: 'registry', sub: 'save / resume / --detach' },
    { id: 'npm', label: 'npm import', accent: 'red' },
  ]"
  :edges="[
    { from: 'entry', to: 'esbuild' },
    { from: 'schemas', to: 'esbuild' },
    { from: 'prompts', to: 'esbuild' },
    { from: 'esbuild', to: 'bundle' },
    { from: 'bundle', to: 'sandbox' },
    { from: 'bundle', to: 'registry' },
    { from: 'npm', to: 'esbuild', label: 'rejected', dashed: true },
  ]"
/>

Before the sandbox runs, the CLI **bundles** the entry's local imports into one self-contained
source string with esbuild (`defineworkflow` itself stays external — the sandbox injects the real
runtime values, same as a single-file workflow). That bundle, not the folder, is what gets
snapshotted to the registry — so `save`, `resume`, and `--detach` all work from one
self-contained string, with no dependency on the original files still being on disk.

`meta` still lives in the entry's `defineWorkflow({...})` call as a **pure literal** — bundling
doesn't change how `extractMeta()` reads it for the consent gate.

## Rules

- Imports are restricted to **local relative files** plus `"defineworkflow"`. An npm import
  (anything not starting with `.` or `/`, and not the `defineworkflow` specifier) is **rejected at
  bundle time** — this is what keeps the sandbox deterministic by construction, the same guarantee
  [the sandbox](/guide/sandbox) enforces for single-file scripts.
- Schemas may live at a helper file's top level (`export const X = z.object({ … })`) — they no
  longer have to be declared inside `run()`.
- **Known limitation:** a nested `workflow("name")` target must be single-file or an
  already-saved (already-bundled) workflow. A hand-placed multi-file workflow referenced via
  nested `workflow()` is not bundled by the nested resolver.

## Try it

A runnable example lives at `packages/examples/src/multi-file-haiku/`:

```bash
pnpm --filter @workflow/examples multi-file-haiku
```
