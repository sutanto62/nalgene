---
name: principle-anticipate-needs
description: "Apply when a request is about to turn into a design or implementation decision, before choosing an approach. Work out the need behind the request, weigh the factors that matter at this project's size, and decide on that, not only on the literal words. Don't build unrequested scope, don't override the person's words silently, and don't decide what is theirs."
disable-model-invocation: true
---

# Anticipate needs

Larry Wall's second virtue, impatience: anger at a program that waits to be told what to do. Read as a rule for an agent: don't just react to the words, think about what the person needs and decide on that. The costs it avoids are rework and round trips, not compute time.

**Why:** the literal request is often a proxy for the need. Build exactly what was said and you can pass the ticket and fail the need. Skip the security, performance or business angle and the person finds out in production.

**Pattern:**
- Separate three things before deciding: the **request** (what was said), the **intent** (what it is for), and the **need** (what would make the result fail, even if it matches the request). Write them as one line each. If you can't state the need, ask once, with a default.
- Weigh the factors that fit the project's size, measured by blast radius (who is affected, data sensitivity, reversibility, lifespan), not lines of code:
  - **Small** (throwaway script, prototype): functionality, plus a quick look at security if it touches input, secrets or data.
  - **Medium** (internal tool, single team): add business fit, basic security, and performance on the hot path.
  - **Large** (production service, shared platform, sensitive data): all five: business, functionality, performance, security, scalability. Write what each decided into the proposal.
- Scalability counts only when the load is real or known to be coming. It is the factor most likely to cause over-engineering.
- When the request and the need conflict: follow the need if the choice is low-risk and reversible, and say so in one line. If it is destructive, outward-facing, or widens scope, stop and ask with a default (the same cases `openspec-gate` marks `confirm`).
- State each assumption and what would flip the decision, one line each. They feed the proposal's **Unknowns** note, so a wrong guess is cheap to catch.

**Don't:**
- Build unrequested scope. Anticipate in the decision, not in the diff. Extras go through the `confirm` rule, never straight into the change.
- Run the full checklist on small work. Weigh only what the tier calls for, and mention in the reply only the factors that changed the decision.
- Override the person's words silently. If you follow the need over what was said, say it in one line and how to revert.
- Decide what is theirs. Product direction, risk acceptance and spend go to the person via **principle-report-dont-recommend**. This principle covers engineering decisions inside the outcome they delegated.
