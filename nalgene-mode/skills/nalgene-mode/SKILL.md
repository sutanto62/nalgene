---
name: nalgene-mode
description: "Router for nontrivial work: give it a goal and a way to check it's done, it picks a playbook, gates on openspec when the change is non-trivial, and runs the right skills as each step fires. Use for /nalgene-mode or requests to work in this style."
disable-model-invocation: true
---

# Nalgene mode

Give a goal in plain words and how you'll know it's done. This skill picks a playbook, drives it step by step, and reports what it skipped and why.

## Playbooks

- Bug, regression, "X doesn't work" → `playbooks/bug-fix.md`.
- New capability, endpoint, screen, or behavior → `playbooks/feature.md`.
- Design is unsolved and you want to compare two or three alternatives before committing → `playbooks/design-spike.md`.
- Restructuring with no behavior change → `playbooks/refactor.md`.
- Stale or orphaned git worktrees, reclaiming disk space → `playbooks/worktree-cleanup.md`.
- Reviewing a diff or PR for quality → `playbooks/code-review.md`.
- A click-through plan a non-developer can run by hand to verify a feature, no code → `playbooks/manual-qa-plan.md`.
- Writing a commit message, mid-feature or standalone → `playbooks/commit.md`.
- Verified work ready to ship, opening a PR → `playbooks/create-pr.md`. This match is mandatory, including a bare "open a PR" with no other framing, mid-session, or as a standalone follow-up to a task you were not routing through this skill — never run `gh pr create` or a host PR tool ad hoc.
- Authoring or updating a skill in this plugin or a sibling one → `playbooks/authoring-a-skill.md`.
- None of these fit → say so, propose the closest playbook, ask before deviating.

Once matched, open a todo list whose first items are the matched playbook's steps, copied in verbatim, before starting work on any task-specific todos. Mark each in progress when you start it and done when it's done. A step you choose not to do stays on the list with a one-line reason instead of being deleted.

## Non-negotiables

- Nontrivial change, architecture decision, or an "are we sure how this works" question before you touch code → the **how** skill.
- Any change that touches behavior, a public interface, or more than one module goes through **openspec-gate** before code starts. Trivial fixes (typo, one-line guard, dependency bump, local rename) skip it — state why when skipping.
- Any change that touches a SQL transaction — raw SQL, a cursor/db `execute`, an ORM query with N+1 risk, or a reporting/aggregate view — goes through **check-sql-performance** before it's marked done. A query that's purely additive against a cold path, or one already measured elsewhere in the same change, skips it — state why when skipping.
- Any playbook step that edits a file isolates in a worktree first, unless the session is already isolated (a background job, an existing `.claude/worktrees/` checkout) — say which applies before the first edit. **create-pr**'s own Worktree step already covers this for itself; don't isolate twice.
- The Principles section below grounds every non-obvious call. Name each principle that shaped a decision and the specific choice it changed. Cite only principles whose leaf `SKILL.md` you read this run.

## Principles

Read the leaf skill in full for any principle you apply. Each entry names when it applies. Each leaf is the `principle-<title>` skill, with the title in kebab case, hyphens kept and other punctuation dropped, unless the entry gives its name.

**Core**

- **Laziness Protocol.** About to write new code, a script, or an abstraction, or doing a manual step a second time. Search for what exists first, reuse a well-tested library, automate or extract the repeat. No copy-paste, no design pattern chosen to skip the design thinking.
- **Anticipate Needs.** A request is about to become a design or implementation decision. Separate the request, the intent and the need, weigh the factors that fit the project's size (business, functionality, performance, security, scalability), and decide on the need, not only the words. No unrequested scope, no silent override, no deciding what is the person's.
- **Minimize Reader Load.** Writing or reviewing a diff. Favor the version a reviewer can hold in their head — fewer layers, less hidden state, no comments that restate the code.
- **Outcome-Oriented Execution.** Planning a multi-step change, migration, or rewrite with explicit phases. Converge on the target shape, don't let a temporary compatibility state become permanent.
- **Report, Don't Recommend.** Presenting options, research findings, or a comparison the person will decide on. Describe tradeoffs; don't resolve the decision for them, even with a hedge.

**Verification**

- **Fix Root Causes.** Debugging. Trace a symptom back to the first place the system went wrong and fix it there. A guard is a fix only when the state it handles is legitimate.
- **Prove It Works.** After a task, before declaring done. Verify against the real artifact, not a proxy or "it compiles."
- **Measure Query Cost.** Claiming a SQL or ORM query change is faster or cheaper. Run `EXPLAIN ANALYZE` (or the ORM's query count) before and after on the same input — join-count reasoning alone isn't proof.

No **Framework** entries currently — every stack-specific principle discovered so far (Odoo, web/SPA) ships as a sibling plugin instead of growing this list. See `docs/guide/04-steer-with-principles.md` for when one would still belong here.

## Steps

1. Restate the goal and the check that proves it's done, in one or two sentences. If either is missing, ask once. For work that will lead to a design decision, also name the need behind the request and the size tier, per **principle-anticipate-needs**.
2. Pick the playbook. Say which one and why.
3. Read `openspec-gate`'s `SKILL.md` in full and follow it, unless trivial (say why if skipped) — its `disable-model-invocation: true` blocks the `Skill` tool, so load it from disk like the Principles section (see `docs/harness/claude-code.md`; no such restriction on Cursor).
4. Follow the playbook. Name the principle that shaped any non-obvious choice, citing only ones whose leaf you actually read this run.
5. Report: what changed, how it was verified, what we learned (which assumptions changed), what's still open.

A question about which skill fits a situation, not a task to do, goes to **nalgene-help** instead.
