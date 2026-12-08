---
name: odoo-testing
description: "Odoo test playbooks for Python backend (`@tagged`/`--test-tags`), JavaScript unit (Hoot `describe`/`test`/`expect`), integration (HttpCase tours), a coverage audit of what tests are missing, and a manual QA click-through plan for a non-developer. Use for '/odoo-testing', writing or running any kind of Odoo test, auditing a module's test gaps, writing a manual test plan, or the verification step of any odoo-mode playbook on an Odoo project."
disable-model-invocation: true
---

# Odoo testing

Five playbooks: one per Odoo test kind, each scoping its own run instead of re-executing everything, plus a gap audit that finds what hasn't been written yet and a manual QA plan for a non-developer to run it by hand — per Odoo's [testing reference](https://www.odoo.com/documentation/20.0/developer/reference/backend/testing.html) and [frontend unit testing reference](https://www.odoo.com/documentation/20.0/developer/reference/frontend/unit_testing/hoot.html).

**Requires** the `nalgene-mode` plugin, same as `odoo-mode` — this skill assumes `odoo-mode`'s Detection has already confirmed an Odoo project.

## Pick the playbook

| Testing... | Playbook |
|---|---|
| Python business logic, models, constraints, access rights | `playbooks/backend-testing.md` |
| A JS unit (component, service, util function) in isolation, no real server | `playbooks/js-testing.md` |
| A full click-through / end-to-end flow against a real running server (web client + backend together) | `playbooks/integration-testing.md` |
| What tests a module is missing — happy and sad path, across every kind | `playbooks/coverage-audit.md` |
| A click-through plan a non-developer can run by hand, no code | `playbooks/manual-qa-plan.md` |

Before writing anything, name which rows apply. A request that spans a business flow *and* a UI flow (for example "end-to-end sale order → invoice → payment") needs both the backend and the integration playbook: read both, don't stop at the first match.

A single feature usually needs more than one kind — backend tests for the logic, a tour for the flow that exercises it end-to-end. Don't substitute one for the other: Hoot mocks the server, so it never proves a real end-to-end path; a tour is slow and browser-bound, so it's the wrong tool for a pure JS function's logic. `coverage-audit` and `manual-qa-plan` are different in kind from the other three: neither runs or writes automated tests — `coverage-audit` reports which of the other three playbooks still needs to be run against which unit, and `manual-qa-plan` turns that same ground truth into a document a human runs by hand instead of code the system runs.

Copy the matching playbook's steps into the todo list the way any `nalgene-mode` playbook is copied in.

## Scenario wording

Phrase every scenario as Given/When/Then so the same text serves the author, the reviewer, and `coverage-audit` / `manual-qa-plan`: a tour's step `content` (see `playbooks/integration-testing.md`), a Python test's docstring, a Hoot test's name or comment. One clause per line, no second document to keep in sync.

## Why

Running the wrong scope wastes the same two ways regardless of test kind: too narrow and the test you just wrote never gets selected (an untagged Python `unittest.TestCase`, a Hoot file left out of `web.assets_unit_tests`, a tour file left out of `web.assets_tests`); too wide and every change re-executes every installed module's suite, or every test in the project, instead of just what you touched. Each playbook exists to keep that scope tight for its own kind of test. None of the three answers a different question — whether a test was ever written in the first place — which is what `coverage-audit` is for.
