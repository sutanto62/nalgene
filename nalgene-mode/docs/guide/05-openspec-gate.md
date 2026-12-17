# 5. Gate non-trivial changes

`openspec-gate` drives openspec's propose → validate → implement → archive loop. `nalgene-mode` calls it automatically for anything that adds or changes user-facing behavior or an API, or crosses more than one module, or whose design is still unsolved. Call it directly for the same situations outside a `nalgene-mode` run:

```text
/openspec-gate propose the schema change for splitting billing_address into billing and shipping
```

## The loop

1. `openspec list` — reuse an existing proposal instead of duplicating it.
2. `openspec new change <change-name>` — kebab-case, describes the change, not a ticket number.
3. Write the proposal with `openspec instructions --change <change-name>`'s template — spec deltas and task breakdown, and an Unknowns note (what you haven't verified and how you'll find out), not a freehand structure. If the design is unsolved, try two or three cheap alternatives first and write the proposal from what you observed.
4. `openspec validate <change-name>` — fix every error before implementing against it.
5. Implement against the listed tasks. Review of the list is optional, so work doesn't wait on approval, except for tasks marked `confirm` (see below). An assumption turns out wrong mid-implementation → that's expected; stop and fix the proposal first, don't let code and spec drift.
6. `openspec archive <change-name>` on ship — an unarchived change is unfinished work, not just unfinished code.

## Reviewing tasks

The task list is written to be skimmed: one line per task, ordered, each verifiable alone. You can review and edit it, but you don't have to. The agent shows the list once the proposal validates and keeps going.

It stops and asks only before a task marked `confirm`: destructive or hard to reverse, outward-facing (deploy, publish, send), beyond the proposal's scope, or resting on an unresolved Unknown. Each question names the task, the intended action and a default, so a one-word reply is enough. Your answer is recorded in the proposal.

## When to skip it

Typos, one-line guards, dependency bumps, local renames with no behavior change. Say why you're skipping instead of silently not running it — that's the difference between a deliberate skip and a missed gate.

Read-only equivalent for "what does openspec already say about this" is **openspec-explore** — `how` runs it as step 0, or call it standalone.

Next: [Recipes and pitfalls](./06-recipes-and-pitfalls.md).
