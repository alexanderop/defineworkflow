# @workflow/examples

Runnable example workflows for the workflow engine.

A **workflow** is a `.ts` file that imports from `defineworkflow`, exports
`defineWorkflow({ ... })`, and puts executable logic in `run()`. The imports are for
TypeScript/editor support; the runner strips them and injects the live runtime values in a
sandbox.

Use `defineWorkflow` for editor autocomplete and compile-time checks:

```ts
import { agent, defineWorkflow } from "defineworkflow";

export default defineWorkflow({
  name: "haiku",
  description: "Ask an agent to write a haiku",
  harness: "claude",

  async run() {
    const poem = await agent("Write a haiku");
    return { poem };
  },
});
```

That makes `harness` type-safe: only `"claude"`, `"codex"`, `"copilot"`, or `"raw-api"`
are valid.

`z` is the engine's zod instance: build a schema with it and pass it as
`agent(prompt, { schema })` to force a structured, validated return value (the typed object,
not raw text).

## Examples

| Script                                                                 | What it does                                                                                                                                                                                                                                     |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`src/haiku.workflow.ts`](src/haiku.workflow.ts)                       | One `agent()` call — asks an agent for a haiku. Spawns a real agent (uses tokens).                                                                                                                                                               |
| [`src/smoke.workflow.ts`](src/smoke.workflow.ts)                       | Fast end-to-end smoke test of the engine: `parallel` + `phase`, no schema.                                                                                                                                                                       |
| [`src/multi-file-haiku/`](src/multi-file-haiku)                        | Multi-file counterpart to `haiku`: schema and prompt live in sibling files, the entry reads like a table of contents.                                                                                                                            |
| [`src/vue-newsletter.workflow.ts`](src/vue-newsletter.workflow.ts)     | Parallel fan-out: one schema-typed `agent()` per source researches the Vue/Nuxt ecosystem, then curate + write agents synthesize a newsletter. Demonstrates `parallel`, `phase`, `args`, and zod `schema`. Spawns ~11 real agents (uses tokens). |
| [`src/deep-research/`](src/deep-research)                              | Multi-file deep-research harness: fans out web searches, fetches sources, adversarially verifies claims, and synthesizes a cited report. Pass the question via `args`.                                                                           |
| [`src/feature-pipeline.workflow.ts`](src/feature-pipeline.workflow.ts) | Drives a feature from PRD through real on-disk per-subtask TDD, review, and refactor, then cleans up `/tmp`.                                                                                                                                     |
| [`src/question.workflow.ts`](src/question.workflow.ts)                 | `askUserQuestion()` demo — asks the human a question, then has an agent act on the answer.                                                                                                                                                       |
| [`src/tri-harness.workflow.ts`](src/tri-harness.workflow.ts)           | Runs the same tiny coding task on `claude`, `codex`, and `copilot` (via the per-call `adapter` option) and has a judge agent pick a winner.                                                                                                      |
| [`src/worktree.workflow.ts`](src/worktree.workflow.ts)                 | Demonstrates `isolation: "worktree"` — two parallel agents each report their isolated cwd.                                                                                                                                                       |
| [`src/zod-mock.workflow.ts`](src/zod-mock.workflow.ts)                 | Tiny zod-schema workflow for verifying the authoring path end-to-end.                                                                                                                                                                            |

## Running

The workflow declares its harness in `meta.harness`; there is no CLI/config override or
auto-detect for a run. Make sure `defineworkflow` is built first (`pnpm build`).

```bash
# convenience script in this package
pnpm --filter @workflow/examples haiku

# or run any script by path with the CLI directly
workflow run packages/examples/src/haiku.workflow.ts --yes

# pass args
workflow run packages/examples/src/haiku.workflow.ts --args '{"topic":"retries"}' --yes
```

`--yes` skips the consent prompt. Drop it to review `meta` before the run.

Watch / inspect runs:

```bash
workflow list            # past + running runs
workflow watch <run-id>  # attach the UI to a run
```
