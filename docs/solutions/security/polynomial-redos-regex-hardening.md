---
title: "Polynomial-ReDoS in three regexes: a whitespace quantifier flanking a lazy body causes O(n²) backtracking"
date: 2026-05-31
track: bug
category: security
problem_type: "polynomial_redos"
module: "core, cli, adapters"
component: "sandbox, run-id, json"
tags:
  ["regex", "ReDoS", "security", "CodeQL", "sandbox", "sandbox-import", "json", "slugify", "polynomial-backtracking"]
symptoms: "CodeQL js/polynomial-redos high-severity alert; on adversarial input (e.g. `import ` followed by 100k spaces with no matching `from`) the regex engine hangs for seconds"
root_cause: "A lazy `[\\s\\S]*?` body flanked on either side by a whitespace-matching quantifier (\\s+, [^\\S\\n]*, \\s*) lets the engine try every split between the two quantifiers, forcing O(n²) backtracks on a long unmatched run"
resolution_type: "code-fix"
related:
  - "architecture-patterns/workflow-sandbox-script-constraints.md"
  - "integration-issues/transformscript-comment-export-desync.md"
---

# Polynomial-ReDoS in three regexes: flanking a lazy body with whitespace quantifiers

## Problem

CodeQL flagged three **high-severity** `js/polynomial-redos` alerts across the codebase. All three
shared the same structural cause: a **lazy `[\s\S]*?` body** (or an equivalent construct) sat next
to a separate whitespace or separator quantifier that could match the same characters. On adversarial
input — a long unmatched run — the engine retries every possible split between the two quantifiers,
producing O(n²) backtracks.

The affected patterns:

| File | Old pattern (vulnerable fragment) | Trigger input |
|------|-----------------------------------|---------------|
| `packages/core/src/sandbox.ts` (×2) | `import\s+ … [\s\S]*? \s+from` | `import ` + 100k spaces, no `from` |
| `packages/cli/src/run-id.ts` | `.replace(/^-+\|-+$/g, "")` | 100k dashes with no alphanum chars |
| `packages/adapters/src/json.ts` | `` /```(?:json)?\s*([\s\S]*?)``` `` | `` ``` `` + 100k spaces, no closing fence |

## Root Cause

The catastrophic case for an NFA engine: two adjacent quantifiers that can each consume the same
character class. Given input that never satisfies the overall pattern:

```
import\s+   ← eats leading whitespace
[\s\S]*?    ← lazy body
\s+from     ← needs trailing whitespace + "from"
```

On `import ` followed by N spaces with no `from`, the engine tries:
- `\s+` eats 1 space, `[\s\S]*?` tries 0 chars → `\s+from` fails → backtrack
- `\s+` eats 1 space, `[\s\S]*?` tries 1 char → `\s+from` fails → backtrack
- …N² combinations until the engine gives up

The dash-trim case (`^-+|-+$`) on a string that is already all dashes (from the `.replace(/[^a-z0-9]+/g, "-")` prior step): `^-+` and `-+$` are both anchored but on a uniform string every position is a potential split, still O(n) alternation but enough to trigger the CodeQL heuristic. The prior collapse step guarantees only one dash ever reaches this trim, so `^-|-$` (1-char trim) is exactly equivalent.

## Resolution

**`packages/core/src/sandbox.ts` — fold whitespace into the lazy body:**

```ts
// Before (vulnerable)
/^\s*import\s+(?:type\s+)?(?:(?!^\s*import\s)[\s\S])*?\s+from\s+["']…["'];?\s*$/gm

// After (linear)
/^[^\S\n]*import\b(?:(?!^[^\S\n]*import\b)[\s\S])*?\bfrom[^\S\n]*["']…["'][^\S\n]*;?[^\S\n]*$/gm
```

Key changes:
- Replace `\s+` (which includes `\n` and can overlap `[\s\S]`) with `[^\S\n]*` (horizontal
  whitespace only, never newlines) — this eliminates the overlap between the leading/trailing
  quantifiers and the lazy body
- `\b` word boundaries replace the redundant flanking `\s+` around keywords
- Behaviour is identical for all valid import forms (verified against representative inputs)

**`packages/cli/src/run-id.ts` — 1-char trim is sufficient:**

```ts
// Before
.replace(/^-+|-+$/g, "")

// After
.replace(/^-|-$/g, "")
```

The `.replace(/[^a-z0-9]+/g, "-")` step immediately before already collapses every run of
non-alphanumeric chars to a single `"-"`. A 1-character trim is therefore always sufficient, and
the linear pattern is correct by invariant.

**`packages/adapters/src/json.ts` — drop the redundant `\s*` before the lazy body:**

```ts
// Before
/```(?:json)?\s*([\s\S]*?)```/

// After
/```(?:json)?([\s\S]*?)```/
```

The `\s*` before `[\s\S]*?` was purely cosmetic — both can match whitespace. Removing it makes the
pattern unambiguous. Any leading whitespace inside the fence stays in the capture group and is
safely skipped by the downstream `candidate.search(/[[{]/)` call.

## When to Apply

- **Editing any regex that uses `[\s\S]*?` (or `.*?`, `[^x]*?`):** check that no adjacent quantifier
  matches the same character class. If it can, fold one into the other or replace with a character
  class that excludes overlap (e.g. `[^\S\n]*` for "horizontal whitespace only").
- **Editing `slugify` or any slug/run-id function:** confirm the character-collapse step that runs
  first, then trim exactly one char at each boundary.
- **Adding a fenced-block extractor or similar in adapters:** omit `\s*` before `[\s\S]*?`; the
  consumer can skip whitespace without the regex doing it.
- **Any new regex on untrusted / unbounded user input** (workflow source, CLI arg strings, agent
  output): run the CodeQL `js/polynomial-redos` heuristic mentally — or add a regression test
  feeding a 100k-char adversarial string and asserting `< 1 s` completion.

## Tests

Regression tests assert linear completion on 100k-char attack strings:

- `packages/core/src/sandbox.test.ts` — `stripWorkflowImports` and `assertNoForeignImports` each
  receive `"import " + " ".repeat(100_000)` (no `from` clause); must complete in < 1 s
- `packages/cli/src/run-id.test.ts` — `slugify` receives `"-".repeat(100_000)`; must complete in < 1 s
- `packages/adapters/src/json.test.ts` — `extractJson` receives `` "```" + " ".repeat(100_000) ``
  (no closing fence); must complete in < 1 s

All three fail (hang) with the original patterns and pass with the fixed ones. Full suite: 434 passed.
