# Phases and gates

A change is always in exactly one phase, stored in its `.change.yaml`:

```text
refine → specify → design → implement → review → validate → close → done
```

`implement` has two halves that run independently: **test** writes the failing
tests, **code** writes the code. They are not phases: `start`, `phase` and the
`.change.yaml` only know `implement`, and `test` and `code` name the halves'
gates, tasks (`[test]`, `[code]`) and review steps.

| Phase | Skill | Output |
|---|---|---|
| refine | `/specworks-refine` | `refinement.md`: problem, outcomes, context, constraints, options, recommendation |
| specify | `/specworks-specify` | `proposal.md`, delta specs (requirements + acceptance criteria), `design.md`, `tasks.md`, `traceability.md` |
| design | `/specworks-design` | the API decided with you, recorded under Interfaces in `design.md`, created as stubs that build |
| implement | `/specworks-test` (test half), `/specworks-code` (code half) | failing tests tagged `@ac` for every acceptance criterion; real code replacing the stubs with `@req` tags. Each half works only from the specs and design, so `/specworks-build` runs them in parallel |
| review | `/specworks-review` | drift between code, spec and design found and decided; `review.md` |
| validate | `/specworks-validate` | read-only PASS/FAIL report |
| close | `/specworks-close` | deltas merged into the living `spec.md`, living docs updated, change archived (`done`) |

## Moving a change

| Command | Checks first? | Used by |
|---|---|---|
| `specworks start <phase>` | **yes**: runs the gates the move depends on; moves only if they all pass (exit 1, phase unchanged, otherwise) | every phase skill from design on, as its first step |
| `specworks phase <phase>` | no | `/specworks-specify` (enter specify), `/specworks-review` (send a change back), you when you know what you are doing |
| `specworks close` | yes: the full validate | `/specworks-close`; the only way to reach `done` |
| `specworks abandon --reason` | no | you: archives a change without merging its specs |

`phase` refuses `done` and the halves (`test`, `code`): a change is in
`implement`. `specworks skip-specs` marks a change with no behaviour change
(refactor, tooling, docs): it needs no delta specs.

Which gates `start` runs:

- **Moving forward**, every phase left behind must pass its gate:
  `start implement` from specify runs `gate specify` *and* `gate design`;
  `start review` from implement runs `gate test` and `gate code`.
- **Going back or re-entering**, only the gate of the phase just before the
  target runs: `start implement` from review runs only `gate design`.

The full table is in [What `start` checks](Reference-Start-Rules).

```mermaid
stateDiagram-v2
    [*] --> refine: specworks new
    refine --> specify: phase specify
    specify --> design: start design (gate specify)
    design --> implement: start implement (gate design)
    implement --> review: start review (gates test and code)
    review --> validate: start validate (gate review)
    validate --> close: start close (gate validate)
    close --> done: specworks close (merge + archive)
    done --> [*]

    implement --> design: a half needs an API that was not agreed
    design --> specify: the spec is wrong
    review --> implement: back to implement, test or code
    review --> design: back to design
    review --> specify: back to specify
    validate --> implement: FAIL → the phase each check names
```

## Every state and transition

The diagram shows each state of a change with its main actions, and each
transition with the command that makes it. The tables after it give, for every
transition, the condition that must hold, the decision behind it and the
question the skill asks you.

```mermaid
stateDiagram-v2
    direction TB

    [*] --> refine: specworks new
    refine: refine
    refine: explore the problem and its outcomes
    refine: compare 2-3 options, recommend one
    refine: write refinement.md

    specify: specify
    specify: proposal, related requirements
    specify: delta specs (REQ + AC), design.md, tasks.md
    specify: check, trace --write, gate specify

    design: design
    design: agree the API with you
    design: record Interfaces in design.md
    design: create stubs that build

    state implement {
        direction LR
        test: test half
        test: failing tests tagged @ac
        test: tick the [test] tasks
        --
        code: code half
        code: real code tagged @req
        code: tick the [code] tasks
    }

    review: review
    review: run the suite, specworks review
    review: read the diff both ways
    review: specworks finding add / decide / close

    validate: validate
    validate: read-only PASS / FAIL report
    validate: completeness, correctness, coherence

    close: close
    close: register new capabilities
    close: write the living design.md
    close: merge deltas, archive

    done: done (archived)
    abandoned: abandoned (archived, specs not merged)

    refine --> specify: phase specify
    specify --> design: start design
    design --> implement: start implement
    implement --> review: start review
    review --> validate: start validate
    validate --> close: start close
    close --> done: specworks close
    done --> [*]

    review --> review: fix here (small, local)
    review --> implement: back to implement / test / code
    review --> design: back to design
    review --> specify: back to specify
    validate --> specify: FAIL
    validate --> design: FAIL
    validate --> implement: FAIL
    validate --> review: FAIL
    implement --> design: an API was not agreed
    design --> specify: the spec is wrong
    implement --> specify: the spec is wrong

    refine --> abandoned: abandon
    specify --> abandoned: abandon
    implement --> abandoned: abandon
    abandoned --> [*]
```

`abandon` works from any phase before `done`; the diagram shows three of them.
A change marked with `specworks skip-specs` goes through the same states, with
no delta specs.

### States

| State | Skill | Main actions | Leaves when |
|---|---|---|---|
| refine | `/specworks-refine` | reads the code and the living docs; agrees the problem and its **outcomes** with you; compares 2-3 options against them; records the recommendation and the open questions in `refinement.md` | `refinement.md` is written (optional for a small change) |
| specify | `/specworks-specify` | `spec find` for related requirements; writes the proposal, the delta specs (`REQ-…` with `AC-…` scenarios), `design.md` decisions and block diagram, `tasks.md` with `[test]` / `[code]` tasks; `check`, `trace --write` | `gate specify` passes |
| design | `/specworks-design` | proposes the API (classes, functions, signatures, data shapes, errors), records it under `## Interfaces`, creates stubs that build and typecheck; existing tests stay green | `gate design` passes |
| implement: test half | `/specworks-test` | one or more failing tests per acceptance criterion, tagged `@ac`, against the stubs; ticks `[test]` tasks | `gate test` passes |
| implement: code half | `/specworks-code` | replaces the stubs with real code from the specs and design, tagged `@req`, without reading this change's tests; ticks `[code]` tasks | `gate code` passes |
| review | `/specworks-review` | runs the suite; `specworks review` for drift candidates; reads the diff in both directions; records every finding and decision with `specworks finding` | `gate review` passes (no open finding) |
| validate | `/specworks-validate` | runs `specworks validate` and reads the change; reports PASS or FAIL, each failure naming the phase that fixes it; changes nothing | PASS |
| close | `/specworks-close` | registers new capabilities; updates the living `design.md` and its diagrams; `specworks close` merges the deltas into `spec.md`, regenerates `requirements.md` and archives the change; commits; offers to push | `specworks close` succeeds |
| done | — | archived in `.specworks/changes/archive/<date>-<name>/`; its name stays taken | — |
| abandoned | — | archived with its reason; its specs are not merged; its name stays taken | — |

Every skill commits its phase with `specworks commit` once its gate passes
(validate excepted), and never pushes; only close and done offer to push.
`/specworks-build` runs design → implement (both halves in parallel) → review
in cycles, and `/specworks-done` runs validate → close.

### Transitions forward

| Transition | Command | Condition | Decision | Question to you |
|---|---|---|---|---|
| (none) → refine | `specworks new <name>` | inside a git repository; the name is kebab-case and was never used; HEAD not detached | which module owns the change (the one whose behaviour changes); a branch per change unless `branch_per_change: false` | "Create `<name>` in `<module>`? (yes/no)"; when a change in flight already covers it: `1. continue <ref> (recommended)` / `2. start a new change` |
| refine → specify | `specworks phase specify` (no gate) | `refinement.md` recorded, or skipped for a small change | the option to build; what is out of scope | "Ready to record the refinement? (yes/no)"; then `1. /specworks-specify <ref> (recommended)` / `2. Stop here` |
| specify → design | `specworks start design` runs `gate specify` | `check` has no errors, `tasks.md` written, every criterion covered by a task, every outcome covered or out of scope | each related requirement **modified** or **left** with a reason; whether a design and a block diagram are needed | "Are these the right requirements and acceptance criteria? (yes/no)" (the change stops until you confirm); then `1. /specworks-build <ref> (recommended)` / `2. /specworks-design <ref>` / `3. Stop here` |
| design → implement | `specworks start implement` runs `gate design` | `## Interfaces` exists, every file it names exists, build and typecheck pass, existing tests pass | the API shape, its errors and breaking changes; `None` when no API changes | "Create this API as stubs? (yes/no)"; then `1. /specworks-test <ref> (recommended)` / `2. /specworks-code <ref>` |
| implement → review | `specworks start review` runs `gate test` then `gate code` | every `[test]` and `[code]` task ticked; every criterion has an `@ac` test and every requirement `@req` code; no unknown tag; removed requirements gone; the suite green | none: the halves meet here for the first time | `1. /specworks-review <ref> (recommended)` |
| review → validate | `specworks start validate` runs `gate review` | `review.md` written, no open finding, every untagged changed file accounted for, tags complete, suite green | for each finding: fix the code, the test, the spec or the design, or accept it | per finding, numbered options (code, spec, design/API, accept) with one recommended; small ones grouped: "Apply these fixes? (yes/no)"; then `1. /specworks-done <ref> (recommended)` / `2. /specworks-validate <ref>` |
| validate → close | `specworks start close` runs `gate validate` | the validate report has no critical failure | none: the verdict decides | PASS: `1. /specworks-close <ref> (recommended)` / `2. Stop here` |
| close → done | `specworks close` | validate passes again with fresh commands; no living spec is broken; every new capability is registered | where a new capability lives (module, code path, prefix) | "Register `<name>` in `<module>` at `<code path>`? (yes/no)"; "Merge and archive? (yes/no)"; "Push `<branch>`? (yes/no)" |
| any → abandoned | `specworks abandon --reason` | the change is not `done` | drop the change without merging anything | (you run it yourself) |

### Transitions back

| Transition | Command | Condition | Decision | Question to you |
|---|---|---|---|---|
| review → review | (fixed in review) | a small, local fix agreed with you | change the code, a test, the delta spec or one interface in place; `specworks finding` records it, ticked | "Apply these fixes? (yes/no)" |
| review → implement | `specworks finding decide R<n> "back to implement / test / code: ..."`, `specworks phase implement` | a requirement far from done, or several tests to rewrite | which half: `test` (`test-gap`), `code` (`code-gap`, `tag`, `quality`) or both | per finding: numbered options with one recommended; in a build: "Start cycle 2: implement (test \| code) → review? (yes/no)" |
| review → design | `back to design: ...`, `specworks phase design` | the code proved the API wrong, or the API changes for other callers | the new API; both halves follow again | in a build: "Start cycle 2: design → implement (test \| code) → review? (yes/no)" |
| review → specify | `back to specify: ...`, `specworks phase specify` | behaviour no requirement describes, a wrong requirement, a new capability or a scope change | what the spec must say; the build stops | `1. /specworks-specify <ref> (recommended)` / `2. Stop here`; specify writes `done in specify`, and the build resumes at design |
| validate → an earlier phase | `specworks phase <phase>`, then that phase's skill | a critical failure; each one names the phase that fixes it | go back to the earliest phase named | FAIL: the earliest phase as the recommended option (e.g. `specworks phase implement`, then `/specworks-code <ref>`) / `Stop here` |
| implement → design | `specworks phase design` | a test or the code needs an API that was not agreed | add or change the interface before going on | `1. /specworks-design <ref> (recommended)` |
| design or implement → specify | `specworks phase specify` | the spec turns out wrong or incomplete | fix the requirement before going on | `1. /specworks-specify <ref> (recommended)` |

Going back with `phase` checks nothing; moving forward again with `start`
runs only the gate of the phase just before the target
([What `start` checks](Reference-Start-Rules)). Each finding that a step
carries out gets a `done in <step>:` line (`specworks finding done`), and
`specworks cycle` uses those lines to decide where the next build cycle starts
([Review findings and build cycles](Reference-Findings)).

## What each gate requires

| Gate | Passes when |
|---|---|
| `specify` | specs and tasks are valid (`specworks check`), `tasks.md` is written, every criterion is covered by a task |
| `design` | `design.md` has `## Interfaces`, every file named there exists, build and typecheck (when configured) and the existing tests pass |
| `test` (half of implement) | every `[test]` task is ticked, every criterion has an `@ac` test, no tag points to an unknown ID |
| `code` (half of implement) | every `[code]` task is ticked, every requirement has `@req` code, no tag points to an unknown ID, removed requirements are gone, the suite is green (a warning while the change has tests of its own, `@ac` tests or changed test files: they meet the code in review) |
| `implement` | the `test` gate, then the `code` gate |
| `review` | `review.md` is written with no open finding (or `--allow-open` in a build), every untagged changed file is accounted for, tags are complete, the suite is green |
| `validate` | the full validate report has no critical failure |

Every check of every gate: [Gate checks](Reference-Gates).

## Phases are not strictly linear

The dashed arrows in the workflow diagram are the ways back:

- `implement` goes back to `design` when a test or the code needs an API that
  was not agreed.
- `design` and `implement` go back to `specify` when the spec turns out wrong.
- `review` proposes, for each drift, a change to the code, the spec or the
  design: small, local ones are applied there with you, larger ones go back to
  `implement` (one half or both), `specify` or `design`.
- A failing `validate` names the phase that fixes each problem.

The workflow diagram on the [home page](Home) shows every transition
the skills and gates use: solid arrows move forward when a phase's gate passes,
the upper dashed lane goes back to `specify`, and the lower one to the phase
that fixes a problem. It is a hand-written SVG (`images/workflow.svg` in this
wiki), with light and dark colours; edit it directly.
