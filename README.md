# Agent Decision Comments

> Preserve the why in agent-written, human-reviewed code.

- Specification version: **0.7.0**
- Canonical repository: <https://github.com/dbrattli/adc>

Agent Decision Comments (ADCs) preserve durable engineering decisions and
constraints beside their implementation. They are local decision records, not
transcripts of private reasoning. Use ordinary comments, documentation comments,
or docstrings; no runtime dependency is required.
Keep ADCs versioned with the code they govern.

## Quick start

Install the compact [adc skill](skills/adc/SKILL.md):

```bash
npx skills add dbrattli/adc \
  --skill adc --global \
  --agent claude-code --agent pi --agent codex
```

Omit `--global` for project installation or agent flags for interactive selection.
For agents without skills, copy `skills/adc/SKILL.md` from a published release to
`ADC.md`; its YAML frontmatter can remain. Reference the exact local path from
`AGENTS.md`, `CLAUDE.md`, or equivalent:

```text
This repository uses Agent Decision Comments. See ADC.md.
Before modifying code, read its active ADCs and justify changes explicitly.
Add ADCs for non-obvious rationale introduced by your change.
Upstream releases: https://github.com/dbrattli/adc/releases
```

Keep the local convention compact: agents read it on every task. Pin copied
instructions to a release and review updates; do not rely solely on a moving
branch such as `main`. This README is the full specification and edge-case
reference; `SKILL.md` is the operational summary.

## The vocabulary

All seven labels are optional. Start with `decision:` and `invariant:`; add other
labels only when they convey useful intent. An `invariant:` names what checks it
with `checked-by:`.

```text
decision:    A deliberate choice and the reason for it.
invariant:   A falsifiable property that the code must preserve.
assumption:  An external belief that this code does not guarantee.
tradeoff:    A cost accepted in exchange for a benefit.
lean:        A formal specification or supporting declaration written in Lean.

checked-by:    The check that fails when the invariant above it is violated.
specified-by:  The model that states the invariant above it formally.
```

### `decision:`

Record the selected approach and why it fits; this does not imply exhaustive
comparison of alternatives.

```text
decision: prepends during the fold to avoid repeatedly copying the accumulated list
```

### `invariant:`

State a property that must survive future changes, specific enough to challenge
and to check. Name the check with `checked-by:`; see
[Enforcement](#enforcement).

```text
invariant: blocks accumulate in reverse order and are reversed exactly once
```

### `assumption:`

State an external belief the code does not guarantee, with its consequence when
useful. Caller obligations are preconditions: express them through types,
contracts, validation, or normal API documentation, not `assumption:`.

```text
assumption: upstream preserves source-line order — otherwise block positions are invalid
```

### `tradeoff:`

State both the accepted cost and the benefit. The cost is one that remains
when the design is implemented correctly. Track known defects and deferred
work as issues.

```text
tradeoff: performs an O(n) copy per update to enable time-travel debugging
```

### `lean:`

Use Lean types, predicates, or supporting declarations to make intent precise.
Adopting ADC does not require Lean or a verification toolchain.
A `lean:` contract specifies; it does not enforce. Lean never runs the host
program, so a contract cannot fail when the implementation changes.
Enforcement comes from the check that `checked-by:` names.

Write a contract where it says something the implementation does not:

- an algebraic law, such as idempotence, a round trip, or conservation of a total;
- a safety property of a state machine, stated over its transitions;
- a contract that several implementations share, such as the two sides of a port.

A contract that restates one implementation's definition adds no information;
leave that property to prose and a test.
A model represents program values and states; a contract defines their allowed
relationships.
`invariant:` states a human-readable property; `lean:` can formalize that
property, a precondition, or an input/output contract. Do not require duplicate
prose directives; retain domain meaning, parameter correspondence, and rationale.
A predicate defines a requirement, not evidence that the implementation meets it.
Generate compact `lean:` lines by default, not fenced code blocks. Prefer
predicates describing allowed inputs, outputs, or state transitions; do not add
proofs or duplicate implementation algorithms unless requested. Keep parameter
correspondence and modeling limits brief.

```fsharp
/// Keep the items that satisfy the predicate, in their original order.
/// filter models this function; p models keep and xs models items.
///
/// invariant: filtering a second time with the same predicate changes nothing
/// checked-by: tests/BatchTests.fs "filtering twice equals filtering once"
/// lean: `def FilterIdempotent (filter : (α → Bool) → List α → List α) : Prop := ∀ p xs, filter p (filter p xs) = filter p xs`
let filter keep items = List.filter keep items
```

- Reuse domain type names where practical. Contract names may differ, such as
  `FilterIdempotent` for `filter`; explain correspondence nearby. Names and
  adjacency aid review but do not verify the connection.
- Adjacent definitions need no extra reference: a `lean:` line that follows an
  `invariant:` and its pointers is its specification. For a model in another
  file, name it with `specified-by:`. `model:` and `ref:` are not ADC directives.
- Write one Lean command per `lean:` line, raw or inside one pair of Markdown
  backticks. Remove the backticks before checking.
- Use fenced `lean` blocks only for explicitly requested multiline
  specifications, in a host comment form supported by the adopted extractor.
  This is a continuation format, not another directive. Remove host prefixes
  and indentation while preserving relative Lean indentation.
- Extract commands into one compilation unit in source order. Imports,
  namespaces, and `end` establish context, not host implementation guarantees.

Use formal contracts as behavioral targets during refactoring and porting.
Review model correspondence explicitly; omitted behavior is not permission to
change it. Preserve API and compatibility obligations, and surface conflicts
between contracts, documentation, tests, and implementation before editing.

#### Checking formal intent

[leanify.py](tools/leanify.py) retains host code and ADCs as Lean comments;
`--check` runs Lean and maps diagnostics to the source. Follow its
[documented language/comment support](tools/README.md); extractors must state
these limits even though ADC itself is language-independent.
See the [Rust and F# examples](examples/literate-lean/README.md).

Distinguish the evidence:

- **Well-formedness:** names resolve and types/propositions check; this does not
  establish satisfiability or correct requirements.
- **Model proofs:** theorems establish consequences under their assumptions.
  Existence proofs can show a contract admits results; definitions alone cannot.
- **Implementation conformance:** requires a verified connection to the host
  program and separate evidence. Comment extraction does not establish it.

Review requirements, parameter correspondence, proof assumptions/dependencies,
and tests. State limits such as callback effects, exceptions, mutation, and
integer semantics. Compilation does not justify axioms or guarantee complete
proofs. The bundled checker treats warnings, including ordinary `sorry` warnings,
as errors; it is not a proof-trust auditor.

## Format

```text
<label>: <statement> [— <reason or consequence>]
```

- Use one directive and one statement per line; repeat labels as needed.
  `lean:` contains code rather than prose.
- Continue a long prose directive on the next line of the same comment block
  with extra indentation and no label. `lean:`, `checked-by:`, and
  `specified-by:` lines do not continue.
- Keep prose present-tense, specific, falsifiable, and concise; follow local line
  length where practical. Do not restate code, types, or tests.
- Normal prose states **what** the construct does for its callers. Directives
  constrain **how** it may be implemented and changed. Neither describes how
  the code works; the code does that.
- Attach directives to the nearest governed construct. In documentation comments
  and docstrings, put normal prose first, then a blank line and the directives.
  Use ordinary comments when API documentation is unnecessary.
- Update or remove directives when their governed code or rationale changes.
  The em dash is optional formatting, not a parser delimiter.

```python
def process_events(queue, handle):
    """
    Deliver events to a synchronous handler in enqueue order.
    The caller owns the deque exclusively until processing finishes.

    decision: processes events on one consumer to preserve arrival order
    decision: routes events through a queue to decouple producers from handler timing
    invariant: a handler finishes before the next event is dispatched
    checked-by: tests/test_events.py "dispatches one event at a time"
    tradeoff: limits throughput to preserve deterministic processing
    """
    while queue:
        handle(queue.popleft())
```

Avoid statements such as `decision: loops over the events` (restates mechanics)
or `decision: uses immutable state because it is better` (unreviewable rationale).

### Public APIs and generated documentation

Use ADCs selectively for API decisions such as portability, lifecycle,
compatibility, or escape hatches. State caller guarantees in normal API prose
first, including guarantees also expressed by `invariant:`, and test them where
practical. ADCs supplement rather than replace consumer documentation.
Documentation comments may appear in generated docs: put consumer-relevant
rationale there and implementation-only rationale in ordinary comments.

### Long-form explanations

When longer prose is needed, including in notebooks and literate programs,
place it before the directives. Use ADCs to capture its durable decisions and
constraints rather than repeat the explanation.

## When to write a comment

Add or update ADCs for:

- Meaningful algorithm, architecture, or data-structure choices.
- Ordering, consistency, concurrency, lifecycle, or boundary constraints.
- External beliefs that could fail and limitations accepted for a benefit.
- Behavior a competent reviewer would question.
- Local consequences of accepted RFCs/ADRs.

Skip obvious mechanics, type-enforced facts, trivial formatting/renaming or
mechanical refactoring, generic advice that does not constrain this code,
speculation that did not affect implementation, and per-function coverage.

## Enforcement

An unchecked invariant is a claim. Give each `invariant:` a `checked-by:` line
directly below it, in the same comment block:

```text
invariant: every hotspot weight is positive and the weights of a callable add up
  to its score
checked-by: tests/CognitiveRuleTests.fs "has positive hotspot weights adding up to"
```

```text
checked-by: <path> "<literal>"
checked-by: unchecked "<reason>"
specified-by: <path> "<literal>"
```

`checked-by:` names something that runs against the implementation: a test, a
test case, or a lint rule. `specified-by:` names a model, such as a Lean
declaration or a TLA+ invariant. Repeat either line for several targets.

- The path is relative to the repository root and names an existing file.
- The literal occurs exactly once in that file, not counting `checked-by:` and
  `specified-by:` lines, so a pointer may name a check in its own file.
- For `checked-by:`, the literal is the check's reported name or a fixed
  fragment of it, so a failing run can be matched to the pointer. A test
  generated from a case table reports a name built from a template; quote the
  template's fixed part.
- Violating the invariant makes the named check fail. Other checks may fail
  too; a pointer whose check passes on a violating change is wrong.
- Name one check per invariant. When one test asserts several invariants, split
  it so a failure names the property that broke.
- An invariant that can be violated in two directions, such as counting too
  many or too few, needs a check that fails in both.

A model does not run the implementation, so `specified-by:` never replaces
`checked-by:`. Connect a model to the code with a conformance test and name that
test. A specified invariant with no conformance test is unchecked.

```text
invariant: at most one dispatch is in flight for a job
specified-by: specs/Dispatch.tla "NoDoubleDispatch"
checked-by: tests/test_dispatch.py "recorded transitions satisfy Step"
```

Use `checked-by: unchecked "<reason>"` when no check exists yet. It is a
backlog entry, not an exemption: count these lines and do not let the count
grow.

A fact that a type enforces needs no `invariant:`; the compiler is its check.
Keep only the rationale, as a `decision:`.

A pointer that resolves can still name a weak check. To test one, change the
code so that it violates the invariant and confirm that the named check fails.
The author of the change should not have read the check first. Treat the result
as review evidence; do not commit the changed code.

## Directives are not excuses

Unenforced comments drift, and a labelled rationale can make a shortcut look
deliberate.

- When a directive would justify a workaround, a known defect, deferred work,
  or bypassing a rule that a check enforces, fix the cause or change the rule
  in review.
- Prefer enforcement. When a type, test, or lint rule can enforce a property,
  add it and keep only the rationale that remains.
- Keep `assumption:` for beliefs the code cannot validate at reasonable cost;
  validate the rest.

```text
decision: defers the update with a timer to avoid a layout race
```

This directive records an excuse: the race remains, and agents copy the pattern.

## Scope

Collect active ADCs from file → module/namespace → type → function → local block.
Each governs its attached construct and nested constructs:

- File-level directives precede the first declaration.
- A comment immediately before a declaration or block governs that construct.
- A Python docstring governs its containing module, class, or function.

Enclosing directives accumulate. Local directives may clarify or specialize a
broader decision, but never silently cancel an invariant. Surface conflicts
before editing.

### Explicit local departure

Acknowledge departures from broader decisions and contain their effects.
For example, a local accumulator can depart from a module's immutable-state
policy while preserving the caller's input:

```typescript
/**
 * Return trimmed, nonempty lines without modifying the input.
 *
 * decision: mutates a local accumulator despite the module's immutable-state policy to avoid intermediate arrays
 * invariant: the caller's input remains unchanged so it can be reused
 * checked-by: tests/normalize.test.ts "leaves the input unchanged"
 * tradeoff: uses an explicit loop to avoid allocating mapped and filtered arrays
 */
function normalize(lines: readonly string[]): string[] {
  const result: string[] = [];
  for (const line of lines) {
    const trimmed = line.trim();
    if (trimmed !== "") result.push(trimmed);
  }
  return result;
}
```

## Existing comments are active constraints

Before changing code, read its active ADCs:

- Preserve `invariant:` properties or explicitly justify changes.
- Keep `checked-by:` and `specified-by:` pointers resolving; when a check or
  model is renamed or split, update the pointer in the same change.
- Preserve `lean:` contracts and parameter correspondence; explicitly review
  semantic changes and rerun adopted Lean checks.
- Do not silently reverse `decision:` choices.
- Validate `assumption:` beliefs when the change depends on them.
- Reconsider `tradeoff:` costs and benefits when either changes.

Update or remove stale annotations in the same change and report changed
decisions in the review summary. ADCs describe current intent; obsolete ones
mislead future readers.

## Relationship to RFCs and ADRs

Use an RFC/ADR for decisions spanning systems/repositories, requiring discussion
or approval beyond code review, needing alternatives/history/status/ownership,
or significant beyond one implementation site. ADCs complement these records:
project accepted consequences into the code where they constrain changes.

```typescript
// decision: stores money as integer minor units — preserves ADR-004 rounding semantics
// invariant: persisted amounts never use binary floating-point representation
// checked-by: tests/money.test.ts "persists amounts as integer minor units"
```

## Review workflow

Read ADCs before implementation details: challenge decisions, check invariants,
probe assumptions, reassess tradeoffs, and review formal contracts, parameter
correspondence, and model proofs. Then compare implementation and tests with that
intent. Comments do not replace implementation review.

For a strict review contract, add this policy to agent instructions:

```text
A change introducing a non-obvious decision or constraint is incomplete until
its ADCs are present and consistent with the implementation.
Review comments before implementation details.
```

## Versioning

Use Semantic Versioning: patches clarify without changing meaning; minor releases
add compatible directives/guidance; major releases change existing semantics or
adoption requirements. Repository-only maintenance needs no specification bump.
Publish each specification version as a GitHub release and `vX.Y.Z` tag containing
both the full specification and compact skill so adopters can review updates.

## Relationship to other conventions

Types constrain data/interfaces; tests check behavior; ADCs preserve decisions
and constraints. They complement Conventional Commits (change history) and
Conventional Comments (review feedback) with code-local intent.

## Editor highlighting

In VS Code, add [TODO Highlight][todo-highlight] settings at user or workspace
scope. For languages outside its default file patterns, such as Python and F#,
also configure `todohighlight.include` for the source files.

[todo-highlight]: https://marketplace.visualstudio.com/items?itemName=wayou.vscode-todo-highlight

```json
{
  "todohighlight.keywords": [
    { "text": "decision:", "color": "#c792ea", "backgroundColor": "transparent" },
    { "text": "assumption:", "color": "#82aaff", "backgroundColor": "transparent" },
    { "text": "invariant:", "color": "#ffcb6b", "backgroundColor": "transparent" },
    { "text": "tradeoff:", "color": "#7fdbca", "backgroundColor": "transparent" },
    { "text": "lean:", "color": "#f78c6c", "backgroundColor": "transparent" },
    { "text": "checked-by:", "color": "#c3e88d", "backgroundColor": "transparent" },
    { "text": "specified-by:", "color": "#89ddff", "backgroundColor": "transparent" }
  ]
}
```
