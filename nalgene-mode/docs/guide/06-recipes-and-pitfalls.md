# 6. Recipes and pitfalls

## Recipes

Bug fix:

```text
/nalgene-mode users report the export duplicates rows on retry. repro first, root-cause it, fix, verify.
```

Feature, Odoo project (`odoo-mode` installed):

```text
/odoo-mode add a "resend invite" model with its own security rules and a resend button on the team settings form. done when a resent invite gets a new expiry and the old link 410s.
```

Feature, web/SPA project (`web-mode` installed):

```text
/web-mode add a vendor pricelist upload screen, gated to the finance role. done when a valid file creates priced rows and an invalid one shows row-level errors.
```

Refactor:

```text
/nalgene-mode collapse the three near-identical webhook handlers into one, no behavior change. done when the same test suite passes unmodified.
```

Just need the history:

```text
/why why does this handler retry exactly 3 times instead of using exponential backoff?
```

Which skill fits:

```text
/nalgene-help I want to restructure the billing module across three files, what do I run?
```

Rewrite a draft for a non-technical reader:

```text
/plain-speech rewrite this release-notes draft so a customer with no engineering background understands it in one read
```

## Pitfalls

- **Hand-picking skills instead of stating the goal.** `nalgene-mode` routes better than a guessed skill name; give it the goal and the check instead.
- **Skipping the gate silently.** A skip with no stated reason is indistinguishable from a missed gate later. Always say why.
- **Reading `why`'s "appears to" as "because".** The synthesizer separates evidence from inference on purpose — don't collapse them when you relay the answer.
- **Asking `why` a "what does this do" question.** That's `how`'s job; `why` assumes the behavior is already known and investigates motivation.
- **Declaring success without running anything.** `prove-it-works` exists because "should work now" isn't a verification step.
- **Starting the fix before the repro exists.** A fix with no repro is a guess, even if it looks right.
- **Softening a recommendation instead of dropping it.** "You'd probably benefit from X" is still a recommendation — `report-dont-recommend` exists because a hedge doesn't neutralize a nudge, it just sounds more careful while making the same push.
- **Building exactly what the ticket says when it misses the need.** `anticipate-needs` exists because the literal request is often a proxy: the change passes review and fails the person's real purpose, or skips the security or performance angle nobody mentioned. The fix is deciding on the need, not adding scope; extras still go through `confirm`.
- **Copy-pasting a block or hand-rolling a utility a library already covers.** `laziness-protocol` exists because the copy costs nothing today and every later fix has to find all of them; the same goes for a home-made retry or date parser that a tested dependency already handles. Equally, a design pattern added to skip the design thinking is extra code, not saved work.
- **Scaffolding a new Odoo model before checking CE/EE.** `odoo-mode`'s `odoo-reuse-extend` exists because Community or Enterprise often already has a model, mixin, or view worth extending — check before you duplicate it.
- **Instantiating another API client config in a feature's data-fetching code.** `web-mode`'s `spa-shared-client` exists because SPAs drift toward doing this once per feature instead of sharing one client, and a backend contract change then has to be chased down in every copy by hand.
- **Calling a SQL/ORM rewrite faster because it has fewer joins.** `check-sql-performance` and `measure-query-cost` exist because the planner doesn't always agree with that reasoning, and the same blind spot can let a rewrite quietly change an output value along with the plan — only an `EXPLAIN ANALYZE` before/after catches both.
- **Growing `nalgene-mode`'s own `Framework` section for every new stack.** A stack- or style-specific layer (Odoo, web, Android, iOS, backend, a personal workflow) ships as a sibling plugin that routes through `nalgene-mode`'s playbooks, the way `odoo-mode` and `web-mode` do — not as another entry bolted onto `nalgene-mode` itself.

Back to the [guide index](./README.md).
