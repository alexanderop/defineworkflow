# Multi-file workflows

<p class="wf-eyebrow">packages/cli/src/bundle.ts</p>

A workflow can be **one file** or a **folder**. The CLI runs both the same way —
`workflow run <path>` — so pick whichever fits the size of the script.

**Single file** — everything in one `*.workflow.ts`. Best for small workflows; this is the
`haiku.workflow.ts` shown on the [homepage](/).

**Multi-file** — a slim *entry* file that exports `defineWorkflow({...})`, plus local helper files
(schemas, prompts, …) imported with **relative paths**, so the entry reads like a table of contents:

```
multi-file-haiku/
├── haiku.workflow.ts   # the entry — `export default defineWorkflow({...})`
├── schemas.ts          # `export const HaikuSchema = z.object({ … })`
└── prompts.ts          # `export function haikuPrompt(topic) { … }`
```

```ts
// haiku.workflow.ts
import { agent, defineWorkflow, log } from "defineworkflow"
import { HaikuSchema } from "./schemas"
import { haikuPrompt } from "./prompts"

export default defineWorkflow({
  name: "multi-file-haiku",
  description: "Schema + prompt live in sibling files; the entry is a table of contents.",
  harness: "claude",
  phases: [{ title: "Write" }],

  async run() {
    const result = await agent(haikuPrompt("a deterministic workflow engine"), {
      label: "haiku",
      phase: "Write",
      schema: HaikuSchema,
    })
    return result
  },
})
```

```bash
workflow run multi-file-haiku/haiku.workflow.ts --yes
```

## How it stays deterministic

<RoughDiagram
  direction="LR"
  caption="bundling happens once, before the sandbox ever sees the script — the run itself has no filesystem to traverse"
  :nodes="[
    { id: 'entry', label: 'entry.workflow.ts' },
    { id: 'schemas', label: 'schemas.ts', sub: 'relative import' },
    { id: 'prompts', label: 'prompts.ts', sub: 'relative import' },
    { id: 'esbuild', label: 'esbuild', sub: 'bundle.ts', accent: 'amber' },
    { id: 'bundle', label: 'bundled source', sub: 'one string' },
    { id: 'registry', label: 'registry', sub: 'save / resume / --detach' },
    { id: 'sandbox', label: 'vm sandbox' },
  ]"
  :edges="[
    ['entry', 'esbuild'], ['schemas', 'esbuild'], ['prompts', 'esbuild'],
    ['esbuild', 'bundle'],
    { from: 'bundle', to: 'registry', label: 'snapshotted' },
    ['bundle', 'sandbox'],
  ]"
/>

Before the sandbox runs, the CLI **bundles** the entry's local imports into one self-contained source
string with esbuild (`defineworkflow` itself stays external — it's injected as runtime globals, the
same as in a single-file script). That bundle, not the folder, is what gets journaled and snapshotted
to the registry — so `save`, `resume`, and `--detach` all work from one self-contained string, with no
dependency on the helper files still existing on disk.

`meta` still lives in the entry's `defineWorkflow({...})` call as a pure literal — `extractMeta()` reads
it the same way whether the source came from one file or a bundle.

## Rules to keep in mind

- **Imports are restricted** to local relative files plus `"defineworkflow"`. An npm import (or an
  absolute/non-relative path) is rejected **at bundle time**, before anything reaches the sandbox —
  this is what keeps the sandbox's determinism guarantees true by construction, not just by convention.
- **Schemas can live at a helper file's top level** — `export const X = z.object({ … })` — they no
  longer have to be declared inside `run()`. Keeping schemas and prompts in siblings is what lets the
  entry file read as a table of contents.
- **Known limitation:** a nested [`workflow("name")`](/guide/) target must be single-file or an
  already-saved (already-bundled) workflow. A hand-placed multi-file workflow used as a *nested*
  target isn't bundled by the nested resolver.

A runnable example lives at `packages/examples/src/multi-file-haiku/`
(`pnpm --filter @workflow/examples multi-file-haiku`).
