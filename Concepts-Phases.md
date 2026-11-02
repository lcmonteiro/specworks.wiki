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
