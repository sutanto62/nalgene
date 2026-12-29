### Design spike

Tries two or three alternatives for an unsolved design and reports what each one did. The output is evidence for a proposal, not code to merge. **openspec-gate** doesn't apply — there's no behavior to spec yet; the spike feeds the proposal's Unknowns note.

1. Frame it. Start from the need behind the question, not only its wording (**principle-anticipate-needs**), and choose the observations that would show whether each alternative serves it. Write the question, the alternatives (two or three; ask once if you have fewer than two; when something existing could plausibly cover it, make "reuse or extend it" one of them, per **principle-laziness-protocol**), the assumption each one rests on, and the observation that would confirm or break it. Add a time limit per alternative.
2. Isolate. One worktree per alternative, on a `spike/<name>` branch. Run one agent per alternative, at most 3 at once. Each works only in its own worktree.
3. Build the smallest thing that exercises the real path. No polish, no tests beyond what the observation needs. Stop at the time limit and report what you have.
4. Observe per **principle-prove-it-works**: run it and keep the real output. "Should work" doesn't count; an alternative you couldn't run is reported as not run.
5. Report each alternative the same way: what was built, what was observed (commands and output), what surprised you, what is still unknown.
6. Compare side by side on the same observations, per **principle-report-dont-recommend**: lay out the tradeoffs, name the assumptions still open, don't pick a winner. The person decides.
7. Hand off. Carry the findings into the proposal's Unknowns note via **openspec-gate**. Spike code is discarded, not merged. Remove the spike worktrees and branches once the decision is made (see **worktree-cleanup**).

**Reply:** the side-by-side comparison, which assumptions each run confirmed or broke, which alternatives didn't finish and why, and what the decision still depends on.
