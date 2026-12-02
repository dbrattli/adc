---
name: adc
description: Apply Agent Decision Comments when changing or reviewing code in repositories that use ADCs.
---

# Agent Decision Comments

- Specification version: **0.7.0** — <https://github.com/dbrattli/adc>
- Purpose: preserve durable engineering intent beside the code it governs.
- Use ordinary comments, documentation comments, or docstrings; no runtime
  dependency. All directives, including Lean, are optional.

## Labels

```text
decision:    A deliberate choice and the reason for it.
invariant:   A falsifiable property that the code must preserve.
assumption:  An external belief that this code does not guarantee.
tradeoff:    A cost accepted in exchange for a benefit.
lean:        A formal specification or supporting declaration written in Lean.

checked-by:    The check that fails when the invariant above it is violated.
specified-by:  The model that states the invariant above it formally.
```

Start with `decision:` and `invariant:`. A caller obligation is a precondition,
not an assumption.

## When and how to write

Add ADCs for non-obvious algorithm, architecture, or data choices; ordering,
consistency, concurrency, or lifecycle constraints; boundaries; external
assumptions; accepted limitations; surprising behavior; and local consequences
of RFCs/ADRs. Skip obvious mechanics, type-enforced facts, trivial refactoring,
generic advice, speculation, and comments added only for coverage.

```text
<label>: <statement> [— <reason or consequence>]
```

- Write one directive per line; repeated labels are allowed. Continue a long
  prose directive on the next line with extra indentation and no label.
- Keep prose concise, present-tense, specific, and falsifiable; do not restate
  code, types, or tests. The em dash is optional formatting, not a delimiter.
- Attach directives to the nearest governed construct. In documentation comments
  or docstrings, put normal prose first, then a blank line and the directives.
  Use ordinary comments when API documentation is unnecessary.
- Normal prose states **what** the construct does for its callers. Directives
  constrain **how** it may be implemented and changed. Neither describes how
  the code works.
- When a directive would justify a workaround, a known defect, deferred work,
  or bypassing a rule that a check enforces, fix the cause instead.
- When a type, test, or lint rule can enforce a property, add it and keep only
  the rationale that remains. A type-enforced fact needs no `invariant:`.
- A `tradeoff:` cost remains when the design is implemented correctly; track
  defects and deferred work as issues. Keep `assumption:` for beliefs the code
  cannot validate at reasonable cost.

```python
# decision: processes events on one consumer to preserve arrival order
# invariant: handlers observe events in enqueue order
# checked-by: tests/test_events.py "delivers events in enqueue order"
# tradeoff: limits throughput to gain deterministic processing
while queue:
    handle(queue.popleft())
```

## Enforcement

Give each `invariant:` a `checked-by:` line directly below it.

```text
checked-by: <path> "<literal>"       a test, test case, or lint rule
checked-by: unchecked "<reason>"     no check yet; a backlog entry
specified-by: <path> "<literal>"     a Lean or TLA+ model in another file
```

- The path is relative to the repository root. The literal occurs exactly once
  in that file, pointer lines aside. For `checked-by:` it is the check's
  reported name, or the fixed part of a generated name, so a failing run can be
  matched to it.
- Violating the invariant must make the named check fail. If no check does,
  write one before pointing at it; never point at a check that would pass.
- Name one check per invariant; split a test that asserts several. Cover both
  directions of a two-sided invariant.
- A model specifies and never enforces. Pair `specified-by:`, or an adjacent
  `lean:` line, with a `checked-by:` conformance test, or mark it `unchecked`.
- Do not add `unchecked` lines to avoid writing a check; their count must not
  grow.

## Optional formal intent

Use `lean:` where a contract says something the implementation does not: an
algebraic law, a state-machine safety property, or a contract shared by several
implementations. Do not restate one implementation's definition. A `lean:` line
can formalize an invariant or another contract without a duplicate prose
directive. Explain parameter
correspondence and modeling limits nearby; use consistent domain type names.
An adjacent definition needs no extra reference; name a model in another file
with `specified-by:`. `model:` and `ref:` are not ADC directives.
A model represents program values and states; a contract defines their allowed
relationships.

Generate compact `lean:` lines by default, not fenced code blocks.
Prefer predicates describing allowed inputs, outputs, or state transitions;
do not add proofs or duplicate implementation algorithms unless requested.
Keep parameter correspondence and modeling limits brief.

```rust
// invariant: filtering a second time with the same predicate changes nothing
// checked-by: tests/batch.rs "filtering twice equals filtering once"
// lean: `def FilterIdempotent (filter : (α → Bool) → List α → List α) : Prop := ∀ p xs, filter p (filter p xs) = filter p xs`
```

Write one Lean command per line, raw or inside one pair of Markdown backticks.
Use fenced blocks only for explicitly requested multiline specifications, with
syntax supported by the adopted extractor; preserve relative indentation.
Imports, namespaces, and declarations share one compilation unit in source order.

Lean checks well-formedness, not satisfiability, correct requirements, or host
implementation conformance. Optional proofs establish model properties under
assumptions. Review those assumptions and the implementation correspondence;
never describe comment extraction as program proof.

Use formal contracts as behavioral targets during refactoring and porting.
Review model correspondence explicitly; omitted behavior is not permission to
change it. Preserve API and compatibility obligations, and surface conflicts
between contracts, documentation, tests, and implementation before editing.

## Before changing code

Read active ADCs from file scope down to the modified site. Each governs its
attached construct and nested constructs; enclosing directives accumulate.
Local decisions may specialize broader ones but never silently cancel an
invariant. Surface conflicts before editing.

- Preserve `invariant:` properties or explicitly justify changes. Keep their
  `checked-by:` and `specified-by:` pointers resolving.
- Preserve `lean:` contracts and parameter correspondence; explicitly review
  semantic changes and rerun adopted Lean checks.
- Do not silently reverse `decision:` choices.
- Validate `assumption:` beliefs when the change depends on them.
- Reconsider `tradeoff:` costs and benefits when either changes.

Update or remove stale directives in the same change and report changed
decisions in the review summary. Obsolete directives mislead future readers.
