# Validate checks

`specworks validate` (and `gate validate`, `start close`, `close`) run these
checks, in this order. Each has a group and a `fix`: the phase skill that owns
a failure. `verdict` is PASS when no blocking check fails; `goBackTo` lists
the `fix` of every critical failure.

| Group | Check | Blocking | `fix` |
|---|---|:-:|---|
| Completeness | planning artifacts exist (proposal, specs, tasks) | ✔ | `/specworks-specify` |
| Completeness | every `[test]` task is done | ✔ | `/specworks-test` |
| Completeness | every `[code]` task is done | ✔ | `/specworks-code` |
| Completeness | every task with no `[test]` or `[code]` marker is done (design's stub tasks) | ✔ | `/specworks-design` |
| Completeness | every requirement has code (`@req`) | ✔ | `/specworks-code` |
| Completeness | every acceptance criterion has a test (`@ac`) | ✔ | `/specworks-test` |
| Completeness | `review.md` is written | ✔ | `/specworks-review` |
| Completeness | every finding in `review.md` is readable | ✔ | `/specworks-review` |
| Completeness | no open finding in `review.md` | ✔ | `/specworks-review` |
| Completeness | every finding in `validation.md` is readable | ✔ | `/specworks-validate` |
| Completeness | no open finding in `validation.md` | ✔ | `/specworks-validate` |
| Correctness | specs and tasks are valid | ✔ | `/specworks-specify` |
| Correctness | `specworks check` has no warnings | warn | `/specworks-specify` |
| Correctness | the specs are the ones agreed when specify passed | warn | `/specworks-specify` |
| Correctness | the test suite passes (the full suite, `commands.test`) | ✔ | `/specworks-code` |
| Correctness | lint passes (passes as "not configured" when absent) | ✔ | `/specworks-code` |
| Correctness | typecheck passes (same) | ✔ | `/specworks-code` |
| Correctness | no tag refers to an unknown ID | ✔ | `/specworks-review` |
| Correctness | removed requirements and criteria are gone | ✔ | `/specworks-code` |
| Coherence | changed files without tags are accounted for | ✔ | `/specworks-review` |
| Coherence | the change's commits are compared with its base | warn | `/specworks-review` |
| Coherence | the tests of each MODIFIED requirement changed with it | warn | `/specworks-test` |
| Coherence | diagram SVGs are up to date | ✔ | `/specworks-specify` |
| Coherence | the architecture's diagram SVGs are up to date (only shown when one in the module's `docs/diagrams/` is missing or outdated) | warn | `/specworks-close` |
| Coherence | the change went through review | warn | `/specworks-review` |

Planning artifacts: a change marked with `skip-specs` needs no `specs/`.

The architecture check names each outdated SVG of the module's
`docs/diagrams/` and how to render it
(`specworks diagrams --dir docs`); it never blocks.

Open tasks are reported by kind, each check listing only its own tasks. A
change written before the `[test]` / `[code]` markers existed has its open
tasks sent to `/specworks-design`; mark them to route them.

## `validation.md`

`specworks validate --write` (what [/specworks-validate](Skills-Validate) runs)
records the result: one `V<n>` finding per failed blocking check, except the open
findings themselves. Its type follows the `fix`: `spec-gap`, `design-gap`,
`test-gap` or `code-gap`, or `quality` with `back to review:`. Warnings go in the
Summary, never as findings. Without `--write`, `validate` writes nothing, and
`gate validate`, `start close` and `close` never do.

## Example

A FAIL with one critical failure and two warnings, and its `goBackTo`:

```console
$ specworks validate --change add-short-links --base main --no-run
Completeness (10/11)
  [ok  ] planning artifacts exist (proposal, specs, tasks)
  [FAIL] every [code] task is done (specworks task list --pending)  -> /specworks-code
           2.3 Implement `resolve` (REQ-LINK-002) tagged `@req`; verify the 2.2 tests pass
  ...
Correctness (6/8)
  ...
  [warn] the test suite passes (commands.test)  -> /specworks-code
           not run (--no-run); run `specworks run test`
  [warn] lint passes (commands.lint)  -> /specworks-code
           not run (--no-run); run `specworks run lint`
  ...
add-short-links: FAIL (1 critical, 2 warnings)
go back to: /specworks-code
```

More in [8. validate](Tutorial-Validate).
