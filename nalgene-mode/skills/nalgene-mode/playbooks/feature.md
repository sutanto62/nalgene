### Feature

1. State the request, the intent and the need, and the size tier, per **principle-anticipate-needs**. If you can't yet say what the design should be, discover before proposing: state the assumptions as hypotheses, run **design-spike** (`design-spike.md`) to try two or three cheap alternatives and report what each one actually did. Skip when the design is already clear; say so.
2. Read `openspec-gate`'s `SKILL.md` and follow it — propose before you build, with the Unknowns note filled from step 1.
3. Name the data shape and where it lives before writing logic. Then apply **principle-laziness-protocol**: search for existing code, a project dependency, or a well-tested library that already does part of this, and say what you reuse and what you build new.
4. Implement against the proposal's spec deltas and tasks, not a freehand interpretation of the conversation. Task review is optional, so don't wait for approval; stop and ask only before tasks marked `confirm` (see openspec-gate, **Tasks and review**).
5. Verify per **principle-prove-it-works**: exercise the real path a user would hit (run the app, hit the endpoint, render the screen), not just the tests. If this touches a SQL transaction (raw SQL, an ORM query with N+1 risk, or a reporting/aggregate view), also run **check-sql-performance** for the before/after query-cost numbers.
6. Archive the openspec change once merged — see **openspec-gate** step 6.
7. Report: what was built, how it maps to the proposal, how it was verified, what we learned and which assumptions changed.
