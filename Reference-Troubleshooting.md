# Troubleshooting

Messages you will meet in `check`, gates and validate, what they mean, and what
to do.

## Git

| Message | Meaning | What to do |
|---|---|---|
| ``<path> is not inside a git repository: run `git init` first`` | `init` or `new` outside a repository | `git init`, then run it again |
| `cannot run git: ...` | git is not installed or not on PATH | install git |
| `branch '<name>' already exists` | `new` found a branch named like the change | delete or rename that branch, or pick another change name |
| `HEAD is detached: switch to a branch first` | `new` cannot start a branch from a detached HEAD | `git switch <branch>`, then run `new` |
| `started from <branch>, not the base branch` | the new branch starts from the one you were on | fine for stacked work; otherwise `git switch` to the base first (`--no-branch` skips the branch) |

## Specs and tasks

| Message | Meaning | What to do |
|---|---|---|
| `REQ-...: state the requirement with SHALL or MUST` | a requirement without a normative verb | rewrite it with SHALL/MUST (specify) |
| `AC-X-001.2 is under REQ-X-002; number it AC-X-002.<n>` | criterion numbered under the wrong requirement | renumber it (specify) |
| `AC-... is not covered by any task; mention AC-... or REQ-... in a task` | no task names the criterion or its requirement | add or edit a task (specify) |
| `this MODIFIED block drops AC-...` | MODIFIED is a partial copy | copy the whole block from `spec show --json`, or drop the criterion on purpose with its tests |
| `tasks.md is not written yet` (warning) | expected while writing specs | write `tasks.md` (specify, step 7) |
| `the specs are the ones agreed when specify passed` [warn] | specs edited after specify passed | if intended, `specworks start design` accepts them; tests and code follow |

## Design and test

| Message | Meaning | What to do |
|---|---|---|
| `design.md has an Interfaces section` [FAIL] | the API is not recorded | write `## Interfaces`, or "None" (design) |
| `every file named under Interfaces exists` [FAIL] | a stub file is missing or misspelled | create the stub or fix the path (design) |
| `every acceptance criterion has a test` [FAIL] + IDs | criteria without an `@ac` tag | write the tests; check tag spelling (test) |
| `AC-LNK-... (no capability uses the prefix LNK; did you mean LINK?)` | a tag with a typo | fix the tag |
| `@ac tags are in test files` [warn] | an `@ac` tag in a file not seen as a test | move it, or set `test_globs` |

## Code and review

| Message | Meaning | What to do |
|---|---|---|
| `every [test] task is done` / `every [code] task is done` / `every task with no [test] or [code] marker is done` [FAIL] + tasks | unticked tasks of that kind | verify, then `specworks task done N.M` (test, code, or design for unmarked ones) |
| `every requirement has code (@req tag)` [FAIL] | a requirement without a tag | implement and tag it (code) |
| `the test suite passes` [FAIL] + output tail | red suite | fix the code (code) |
| `removed requirements and criteria are gone` [FAIL] | a removed ID is still tagged | delete its code, tests and tags (code) |
| `review.md is written` [FAIL] | no review yet | `specworks instructions review` (review) |
| `changed files without tags are accounted for` [FAIL] + paths | an untagged changed file is not explained | list it under "Changed files without tags" (review) |
| `no open finding in review.md` [FAIL] | findings still open | resolve them, or in a build run the next cycle (`specworks cycle`) |
| `no open finding in validation.md` [FAIL] | a failed check validate recorded is still open | fix it, then `specworks validate --write` ticks it; confirm one you added yourself with `finding close V<n>` |
| `type 'x' is not one of spec-gap, ...` | a finding with an unknown type | use a known type, or add `back to <phase>:` |
| `the change's commits are compared with its base` [warn] | working on the base branch with no start commit | work on a branch, or pass `--base` |

## Models and the harness

| Message | Meaning | What to do |
|---|---|---|
| `specworks harness needs the harness extra: install specworks[harness]` | the extra is not installed (`login` says the same) | [install it](CLI-Harness#specworks-harness) |
| an error naming `SPECWORKS_MODEL_API_KEY` | the harness has no key and no stored login | set the key, or `specworks login copilot` |
| an error naming a `models.` setting and an alias | with your own API key there is no model list to resolve `sonnet`, `opus` or `haiku` | set full model ids under `models:` |
| `harness.model can no longer be set` / a `harness.model` deprecation warning | replaced by the `models:` block | `specworks config set models.default <model>` |
| `<ref> is in implement: say which half` | `commit` in implement without `--half` | add `--half test` or `--half code` |
| `telemetry is off` / `telemetry keys missing: ...` | `telemetry push` with telemetry not set up | see [`telemetry`](Reference-Configuration#telemetry) |

## Commands, diagrams, names

| Message | Meaning | What to do |
|---|---|---|
| `not run (--no-run); run specworks run <key>` [warn] | commands skipped | run without `--no-run` before relying on the result |
| `no 'typecheck' command configured; add it under commands: ...` | `run` with an unknown key | add it to `commands:` |
| a stale pass after changing `.env` or dependencies | ignored files are not in the fingerprint | `specworks run test`, or `--fresh` |
| `diagram SVGs are up to date` [FAIL] / `stale` / `missing` | a `.d2` or the theme changed | `specworks diagrams --change <ref>` |
| `d2 failed on <file>: ... maps must be terminated with }` | D2 syntax error | fix the `.d2` (often an unquoted label with `{` or `:`) |
| `change '<name>' was archived at ...` | the name is taken | pick another name |
| a change in `.specworks/changes/<name>` is not listed | in-flight changes now live in `.specworks/changes/active/` | `git mv .specworks/changes/<name> .specworks/changes/active/<name>` for each one (`archive/` stays) |
| `the ID prefix X is already used by Y` | two capabilities share a prefix | `--prefix` with another one |
| `change '<name>' is archived at ...: its review.md takes no finding` | the change is closed | [reopen it](Skills-Reopen), or leave an inspection note (`--artifact inspection`) |
| `a change becomes done only through specworks close` | `phase done` refused | run `/specworks-close` |
| `no specworks config (.specworks/config.yml) found in this directory or its parents` | not in a specworks project | `cd` into it, or `specworks init` |
| `specworks keeps its config in .specworks/config.yml; move spec.yml to ...` | the project has the old layout (`<dir>.yml` and `<dir>/` at the root) | move `<dir>.yml` to `.specworks/config.yml` and `<dir>/` to `.specworks/` by hand; nothing is moved for you |
| `'dir' is no longer a setting; the workflow folder is always .specworks/` | an old `dir:` key in the config | remove the key |
