---
name: principle-laziness-protocol
description: "Apply when about to write a new function, script, abstraction, or manual workflow, or when doing a step by hand a second time. Look for what already exists, reuse a well-tested library over rewriting a standard utility, and automate or extract the repeat. Don't copy-paste, and don't reach for a design pattern to avoid thinking the design through."
disable-model-invocation: true
---

# Laziness protocol

Larry Wall's first virtue: the quality that makes you go to great effort to cut total effort. Write labor-saving programs that people find useful and can understand. Refuse to do repetitive, manual, or slow-by-design work by hand. Maximize long-term leverage.

**Why:** effort spent once on leverage is repaid on every later use. Effort spent repeating is paid every time, and a copy-pasted bug has to be found and fixed in every copy. Hand-rolling a standard utility adds code to maintain and bugs a tested library already worked out.

**Pattern:**
- Before writing, search for what already exists: this repo, the standard library, a well-tested dependency the project already has. Use it as-is before extending it, and extend it before writing new.
- Use a well-tested library or util instead of rewriting a standard utility (dates, parsing, retries, validation, pagination).
- Do a manual or repetitive step by hand once. The second time, automate it or refactor it into something reusable.
- Duplicate knowledge is the target, not duplicate lines. If a change to one copy must be mirrored in the others, extract one definition and call it. Lines that look alike by coincidence stay as they are (see **principle-minimize-reader-load**).
- Prefer the efficient built-in over a hand-rolled slow path (a nested loop where a set or index does it in one pass).
- The labor-saving thing must be easy to understand: name it for what it does, keep its interface small.
- Name the decision: what you reused, extracted, or automated, or why you built new after searching. A citation with no decision behind it doesn't count.

**Don't:**
- Copy-paste code. Call the original, or extract it first and then call it.
- Pick a design pattern to avoid thinking the design through. Add a factory, strategy, or layer only when you can name the concrete variation it absorbs today. A pattern with no such variation is more code to carry, not less work.
