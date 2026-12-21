# Gate checks

`specworks gate <phase> --change <ref>` runs a list of checks. A gate passes
when none of its **blocking** checks fails; warnings never block. A check that
does not apply is not shown (for example "the specs are the ones agreed..."
before `start` ever passed specify). The checks are defined once, in
`src/specworks/workflow/checks.py` and `gate.py`, and shared by the gates and
validate.

✔ blocking · warn: shown as `[warn]`, never blocks

| Check | specify | design | test | code | review |
|---|:-:|:-:|:-:|:-:|:-:|
| specs and tasks are valid (`specworks check`) | ✔ | ✔ | ✔ | ✔ | ✔ |
| `specworks check` has no warnings | warn | warn | warn | warn | warn |
| `tasks.md` is written | ✔ | | | | |
| the specs are the ones agreed when specify passed | | warn | warn | warn | warn |
| design.md has an Interfaces section | | ✔ | | | |
| every file named under Interfaces exists | | ✔ | | | |
| Interfaces names the file of each interface | | warn | | | |
| the stubs build (`commands.build`, `commands.typecheck`, when configured) | | ✔ | | | |
| every `[test]` task is done | | | ✔ | | |
| every `[code]` task is done | | | | ✔ | |
| every acceptance criterion has a test (`@ac`) | | | ✔ | | ✔ |
| every requirement has code (`@req`) | | | | ✔ | ✔ |
| no tag refers to an unknown requirement or criterion | | | ✔ | ✔ | ✔ |
| `@ac` tags are in test files | | | warn | | |
| removed requirements and criteria are gone from tests and code | | | warn | ✔ | ✔ |
| the code builds, typecheck passes, lint passes (`commands.build`, `commands.typecheck`, `commands.lint`, each when configured) | | | | ✔ ¹ | |
| the touched capabilities' test folders exist | | | | | warn ⁴ |
| the tests pass (`commands.test_scoped` for the touched capabilities, else `commands.test`) | | | | | ✔ ² ⁴ |
| `review.md` is written | | | | | ✔ |
| every finding in `review.md` is readable | | | | | ✔ |
| no open finding in `review.md` | | | | | ✔ ² |
| changed files without tags are accounted for in `review.md` | | | | | ✔ |
| the change's commits are compared with its base | | | | | warn ³ |
| the tests of each MODIFIED requirement changed with it | | | | | warn |

`test` and `code` are the two halves of the implement phase, so each gate
checks only its half: the test gate does not need the code, and the code gate
does not need the tests. `specworks gate implement` runs the test gate, then
the code gate if it passed, with each check named `test: ...` or `code: ...`.

No gate before review runs the tests: the design gate only builds and typechecks
the stubs. Open findings of `validation.md` and `inspection.md` do not count in
the review gate; those of `validation.md` block validate, and those of
`inspection.md` block nothing.

¹ The code gate never runs the tests: they meet the code in review. With none
of `build`, `typecheck` and `lint` configured, it shows the warning
`build, typecheck and lint: no build, typecheck or lint command configured:
the tests run in review` and passes. So `gate implement`, and `start review`,
run no test suite.

² A warning with `--allow-open` (inside `/specworks-build`): open findings, and
a failing suite while a finding is open (the findings carry it to the next
cycle).

³ Only when HEAD is on the base branch and no commit marks where the change
started.

⁴ The review gate runs only the tests of the capabilities the change touched
(a delta spec, or a changed file under the capability's code path or test
folder), with `commands.test_scoped` and its `{paths}` filled with their test
folders, one run per module. It runs the full suite (`commands.test`) instead
when `test_scoped` is not configured, when the change touches no capability,
or when a touched capability's test folder does not exist; the last case is a
warning naming the folder. Validate always runs the full suite.

```text
[ok  ] the touched capabilities' tests pass (commands.test_scoped)
         $ uv run pytest 'tests/workflow'  (in ., exit 0)
```

The `validate` gate runs the checks of [Validate checks](Reference-Validate).

## Project commands in gates

`--no-run` turns every project-command check into a warning:

```text
[warn] the touched capabilities' tests pass (commands.test_scoped)
         not run (--no-run); run `specworks run test`
```

A missing `commands.test` is a failure (the gate cannot prove anything
without it). A failing run shows the command, folder, exit code and the tail
of its output. A result reused from the same code says so:

```text
[ok  ] the test suite passes (commands.test)
         $ python -m pytest -q -p no:cacheprovider -o pythonpath=src tests  (in ., exit 0, same code as the run at 2026-10-17 19:56:40)
```

## Where each check is in the tutorial

| Check failing | Shown in |
|---|---|
| design.md has an Interfaces section | [3. design](Tutorial-Design) |
| every `[test]` task is done; every acceptance criterion has a test; unknown tag | [4. test](Tutorial-Test) |
| every `[code]` task is done | [5. code](Tutorial-Code) |
| review.md is written; files accounted for; open finding | [6. review](Tutorial-Review) |
| every finding is readable (unknown type) | [6. review](Tutorial-Review) |
| the specs are the ones agreed when specify passed | [Change 2: modifying a capability with a living spec](Tutorial-Modify) |
