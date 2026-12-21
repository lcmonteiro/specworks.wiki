# Gates, review and close

## `specworks gate`

Check whether a change has finished a phase: `specify`, `design`, `test`,
`code`, `implement`, `review` or `validate`. `test` and `code` are the two
halves of implement; `implement` runs the test gate, then the code gate if it
passed. Neither half runs the tests: the code gate runs `build`, `typecheck`
and `lint` when configured, and the tests first run in the review gate, only
for the capabilities the change touched when `commands.test_scoped` is set.
Exit 1 if a blocking check fails (warnings never block), or on an
error such as an unknown gate. Every check of every gate:
[Gate checks](Reference-Gates).

```text
specworks gate PHASE --change REF [--no-run] [--base BRANCH] [--allow-open] [--fresh] [--json]
```

| Option | Meaning |
|---|---|
| `--change`, `-c` | the change (required) |
| `--no-run` | design, code, implement, review: do not run the project's commands (reported as a warning) |
| `--base` | review: branch to diff against (default: origin's default branch) |
| `--allow-open` | review: open findings do not fail the gate (inside `/specworks-build` they start the next cycle) |
| `--fresh` | run the project's commands even when a result from the same code exists |

**NOT passed**

```console
$ specworks gate test --change add-short-links
[ok  ] specs and tasks are valid (specworks check)
[ok  ] specworks check has no warnings
[ok  ] the specs are the ones agreed when specify passed
[FAIL] every [test] task is done (specworks task list --pending)
         2.1 Write the acceptance tests
[FAIL] every acceptance criterion has a test (@ac tag)
         AC-LINK-001.3
         AC-LINK-002.2
[FAIL] no tag refers to an unknown requirement or criterion
         AC-LNK-002.2 at tests/test_store.py:28 (no capability uses the prefix LNK; did you mean LINK?)
[ok  ] @ac tags are in test files (configure test_globs if your tests live elsewhere)
[ok  ] removed requirements and criteria are gone from tests and code
gate test: NOT passed
```

**Passed**

```console
$ specworks gate design --change add-short-links
[ok  ] specs and tasks are valid (specworks check)
[ok  ] specworks check has no warnings
[ok  ] the specs are the ones agreed when specify passed
[ok  ] design.md has an Interfaces section (write "None" when the API does not change)
[ok  ] every file named under Interfaces exists
gate design: passed
```

**implement** (checks are named after their half; it stops at the first half that fails)

```console
$ specworks gate implement --change add-short-links
[ok  ] test: specs and tasks are valid (specworks check)
[FAIL] test: every [test] task is done (specworks task list --pending)
         2.1 Write the acceptance tests
[FAIL] test: every acceptance criterion has a test (@ac tag)
         AC-LINK-001.3
gate implement: NOT passed
```

**JSON**

```json
{
  "name": "add-qr-codes",
  "ref": "add-qr-codes",
  "module": "(top)",
  "path": ".specworks/changes/active/add-qr-codes",
  "phase": "specify",
  "created": "2026-10-17T21:00:45",
  "skipSpecs": false,
  "gate": "specify",
  "passed": true,
  "checks": [
    { "name": "specs and tasks are valid (specworks check)", "ok": true, "blocking": true, "details": [] },
    { "name": "specworks check has no warnings", "ok": true, "blocking": false, "details": [] },
    { "name": "tasks.md is written", "ok": true, "blocking": true, "details": [] }
  ]
}
```

**Used by**: every phase skill, as its last step before suggesting the next
phase.

## `specworks run`

Run one of the project's configured commands (`test`, `lint`, `typecheck`,
`build` or `format`) in the module folder that owns the change. The exit code
passes through. It always runs, and records its result for the gates to reuse
([The run cache](Reference-Run-Cache)).

```text
specworks run KEY [--change REF] [--json]
```

Without `--change` it runs in the current module. In text mode the command's
output is shown as it runs; with `--json` it is captured and its last lines
returned as `tail`.

**Text**

```console
$ specworks run test --change add-short-links
=========================== short test summary info ============================
FAILED tests/test_store.py::test_ac_link_001_3_non_http_url_is_rejected[https://]
FAILED tests/test_store.py::test_ac_link_001_3_non_http_url_is_rejected[http:///path]
2 failed, 7 passed in 0.02s
```

**JSON**

```json
{
  "key": "test",
  "command": "python -m pytest -q -p no:cacheprovider -o pythonpath=src tests",
  "cwd": ".",
  "exitCode": 0,
  "ok": true,
  "tail": [
    "............                                                             [100%]",
    "12 passed in 0.02s"
  ]
}
```

**Not configured**

```console
$ specworks run typecheck
error: no 'typecheck' command configured; add it under commands: in .specworks/config.yml (e.g. typecheck: <command>)
```

An unknown key is refused the same way (exit 1): `unknown command 'x'; use one of test, test_scoped, lint, typecheck, build, format`.
`test_scoped` is refused too, because only the review gate knows which test
folders to fill in:

```console
$ specworks run test_scoped
error: 'test_scoped' is run by the review gate, which fills {paths} with the touched capabilities' test folders; run `specworks run test` for the whole suite
```

**Used by**: [/specworks-adopt](Skills-Adopt) (starting state), [/specworks-design](Skills-Design)
(stubs build, suite green), [/specworks-test](Skills-Test) (red for the right reason),
[/specworks-code](Skills-Code) (green), [/specworks-review](Skills-Review) (after a fix).

## `specworks review`

Drift candidates between a change's specs and its code, in both directions:
requirements without code, criteria without tests, removed IDs still tagged,
unknown tags, and files changed on the branch (git: committed, uncommitted and
untracked, since the base) with no `@req`/`@ac` tag. On the base branch
itself, files changed since the commit before the change started (a warning
when no commit marks that).

```text
specworks review --change REF [--base BRANCH] [--json]
```

Always exits 0: the findings are candidates, not a verdict. A deleted code or
test file is reported too, since deleting code is reviewed like changing it.

**Text**

```console
$ specworks review --change add-short-links --base main
base: main
requirements without code (`@req`): 0
acceptance criteria without a test (`@ac`): 0
removed requirements or criteria still tagged in tests or code: 0
tags to unknown IDs: 0
changed code files without `@req` tags: 1
  src/shortlink/errors.py
changed test files without `@ac` tags: 0
deleted code and test files: 0
1 drift candidates
```

**JSON**

```json
{
  "name": "add-short-links",
  "ref": "add-short-links",
  "module": "(top)",
  "path": ".specworks/changes/active/add-short-links",
  "phase": "review",
  "created": "2026-10-17T19:55:11",
  "skipSpecs": false,
  "base": "main",
  "since": "main",
  "note": "",
  "specErrors": [],
  "findings": {
    "reqWithoutCode": [],
    "acWithoutTests": [],
    "removedStillTagged": [],
    "unknownTags": [],
    "untracedSource": ["src/shortlink/errors.py"],
    "untracedTests": [],
    "deletedFiles": []
  },
  "findingCount": 1,
  "changedFiles": [
    { "path": "src/shortlink/errors.py", "kind": "source", "tags": [] },
    { "path": "src/shortlink/store.py", "kind": "source", "tags": ["REQ-LINK-001", "REQ-LINK-002"] },
    { "path": "tests/test_store.py", "kind": "test", "tags": ["AC-LINK-001.1", "AC-LINK-001.2", "AC-LINK-001.3", "AC-LINK-002.1", "AC-LINK-002.2"] }
  ]
}
```

**Used by**: [/specworks-review](Skills-Review) step 2. Candidates, not verdicts: the
skill reads the code and decides with you.

## `specworks finding`

Write the findings of a change's **check artifacts**, the files `cycle` reads,
through four commands instead of editing them: `review.md` (`R<n>`),
`validation.md` (`V<n>`) and `inspection.md` (`I<n>`). Each takes `--change REF`
and `--json`, and changes only that file; a refusal is an error (exit 1, `{"error": ...}` under `--json`) that changes no file.

```text
specworks finding add TYPE TEXT --proposal TEXT [--artifact review|validation|inspection]
                      [--suggestion FILE|- [--lang LANG]] --change REF [--json]
specworks finding decide ID DECISION --change REF [--json]
specworks finding done ID TEXT --in STEP --change REF [--json]
specworks finding close ID TEXT --change REF [--json]
```

| Command | What it writes |
|---|---|
| `add` | an open finding with the next free ID and its **Proposal**; `TYPE` is `spec-gap`, `design-gap`, `test-gap`, `code-gap`, `tag`, `quality` or `question` (a doubt for review to answer). `--artifact` picks the file (`review` by default), created from its template when it is missing. `--suggestion` puts a file's text (`-` for standard input) under the finding as a **Suggestion**, in a code fence marked `--lang`; it routes nothing |
| `decide` | the finding's **Decision**, replacing the one it has: `back to <step>: ...` (`specify`, `design`, `implement`, `test` or `code`), `back to design only: ...` (design, then review, with no implement half) or `accepted: ...`, which ticks the finding |
| `done` | `done in <step>: ...` under the finding, when a step carried out its proposal (`--in` is `specify`, `design`, `implement`, `test`, `code` or `review`); the finding stays open. After `done in review:`, a `V` or `I` finding waits for validate or inspect to confirm it |
| `close` | ticks the finding and records `confirmed in <review\|validate\|inspect>: ...`; used by the step that found it |

`decide`, `done` and `close` find the file from the ID's letter. On a closed
change, only `inspection.md` takes findings.

Each prints the finding as [`cycle`](#specworks-cycle) reads it afterwards (its
ID, its type, the step it is routed to and `open` or `done`) and the path of
the file; with `--json`, the change's fields plus a `finding` object (`id`,
`type`, `text`, `phase`, `done`). A `back to ...:` or `done in ...:` routes the
finding only where it starts a line's text (after an optional bullet and bold
label such as `**Decision**:`); quoted mid-line, it is plain text
([Where a form counts](Reference-Findings)).

```console
$ specworks finding add spec-gap "Expiry is not described" --proposal "Add REQ-INV-004 for expiry" -c add-invoices
R1 spec-gap -> specify (open)
.specworks/changes/active/add-invoices/review.md
$ specworks finding decide R1 "back to specify: add the requirement" -c add-invoices
R1 spec-gap -> specify (open)
.specworks/changes/active/add-invoices/review.md
$ specworks finding done R1 "REQ-INV-004 added" --in specify -c add-invoices
R1 spec-gap -> design (open)
.specworks/changes/active/add-invoices/review.md
$ specworks finding close R1 "requirement present" -c add-invoices
R1 spec-gap -> design (done)
.specworks/changes/active/add-invoices/review.md
$ specworks finding close R9 "x" -c add-invoices
error: no finding R9 in .specworks/changes/active/add-invoices/review.md
$ specworks finding add nonsense "x" --proposal p -c add-invoices
error: unknown finding type 'nonsense'; one of spec-gap, design-gap, test-gap, code-gap, tag, quality, question
```

After these, `review.md` holds:

```markdown
- [x] R1 **spec-gap** Expiry is not described
  - **Proposal**: Add REQ-INV-004 for expiry
  - **Decision**: back to specify: add the requirement
  - done in specify: REQ-INV-004 added
  - confirmed in review: requirement present
```

**Used by**: [/specworks-review](Skills-Review) (`add`, `decide`, `close`), and
the phase skills ([/specworks-specify](Skills-Specify),
[/specworks-design](Skills-Design), [/specworks-test](Skills-Test),
[/specworks-code](Skills-Code)) and [/specworks-build](Skills-Build) (`done`),
when they work through a finding. See
[Review findings and build cycles](Reference-Findings).

## `specworks cycle`

After a review or a validate: the open findings of every check artifact, the
phase each one needs, the change's `next` state, and where the next cycle (design, the test and code halves, review) starts, or that a spec
finding hands over to specify ([Review findings and build cycles](Reference-Findings)).

```text
specworks cycle --change REF [--json]
```

A finding decided `back to design only:` needs design and then review: when
every design finding is design-only, the cycle is `design -> review`, with no
implement half.

Always exits 0. `test` and `code` are the halves of implement, so a cycle that
needs both runs them in parallel (`test | code`).

**Next cycle**

```console
$ specworks cycle --change add-short-links
R1 test-gap -> test
next cycle: test -> review
next: implement
```

**Hand over**

```console
$ specworks cycle --change add-short-links
R1 code-gap -> code
R2 design-gap -> design
R3 spec-gap -> specify
a spec finding: stop the build and run /specworks-specify add-short-links
next: specify
```

**Done**

```console
$ specworks cycle --change add-short-links
no open findings: the build is done; next is /specworks-validate
```

**Not reviewed**

```console
$ specworks cycle --change add-short-links
not reviewed yet: no review.md (run /specworks-review)
```

**JSON**

```json
{
  "name": "add-short-links",
  "ref": "add-short-links",
  "module": "(top)",
  "path": ".specworks/changes/active/add-short-links",
  "phase": "review",
  "created": "2026-10-17T19:55:11",
  "skipSpecs": false,
  "reviewed": true,
  "open": [
    { "id": "R1", "type": "test-gap", "text": "**test-gap** AC-LINK-001.3 tests only ...", "phase": "test" }
  ],
  "startAt": "implement",
  "phases": ["test", "review"],
  "handOver": null,
  "next": "implement"
}
```

`startAt` is the phase to start (`implement` for either half or both, `design`,
`review`, or `specify` for a hand over); `phases` are the steps the cycle runs;
`handOver` is `/specworks-specify` for a spec finding, else `null`; `next` is the
phase the change goes to: `startAt`, or, with no cycle to run, the phase after
the current one (`validate` while a finding waits for it). A finding waiting for
validate or inspect starts no cycle. An open
finding also has `doneIn` once a step carried out its proposal.

**Used by**: [/specworks-build](Skills-Build) (where the next cycle starts),
[/specworks-specify](Skills-Specify) (findings sent back to specify).

## `specworks merge`

Merge a branch for a change into the current checkout. In
[/specworks-build](Skills-Build) it merges the test half's worktree branch,
where both halves have ticked tasks and rewritten the trace. Git merges the
branch; then:

- No conflict: the merge is committed with the subject
  `<ref>: <phase> (merge <branch>)`.
- The only conflicts are the change's `tasks.md` and `traceability.md`:
  `tasks.md` keeps every tick (a task is done when either side ticked it),
  `traceability.md` is regenerated, and the merge is committed.
- Any other conflict, or a `tasks.md` line that differs in more than its box:
  the merge is aborted (`git merge --abort`), the checkout is left as it was,
  and the command exits 1 naming the conflicting files.

It refuses before merging when the checkout has uncommitted changes, the
branch does not exist, or the folder is not in a git repository. Nothing is
removed afterwards: the worktree and its branch stay.

```text
specworks merge BRANCH --change REF [--json]
```

| Option | Meaning |
|---|---|
| `BRANCH` | the branch to merge into the current checkout |
| `--change`, `-c` | the change (required) |

```console
$ specworks merge worktree-agent-a3006b40 --change add-short-links
resolved .specworks/changes/active/add-short-links/tasks.md
resolved .specworks/changes/active/add-short-links/traceability.md
merged worktree-agent-a3006b40 into the current checkout
```

`--json` adds `merged` (false only when the branch had nothing to merge),
`branch` and `resolved` (paths relative to the workspace root) to the change's
fields:

```json
{
  "name": "add-short-links",
  "ref": "add-short-links",
  "module": "(top)",
  "path": ".specworks/changes/active/add-short-links",
  "phase": "implement",
  "created": "2026-10-17T19:55:11",
  "skipSpecs": false,
  "merged": true,
  "branch": "worktree-agent-a3006b40",
  "resolved": [
    ".specworks/changes/active/add-short-links/tasks.md",
    ".specworks/changes/active/add-short-links/traceability.md"
  ]
}
```

An aborted merge is an error value with exit 1. Under `--json` it is
`{"error": ..., "files": [...]}` with the conflicting files:

```text
error: merge aborted: conflicts in src/shortlink/store.py
```

**Used by**: [/specworks-build](Skills-Build) (step 2, after the two halves of
implement).

## `specworks validate`

The final check before close, in three groups (completeness, correctness,
coherence). It is read-only unless `--write` is given. Runs the project's test, lint and typecheck commands.
Exit 1 on FAIL (a critical check failed; warnings alone still PASS). Every
check: [Validate checks](Reference-Validate).

```text
specworks validate --change REF [--write] [--base BRANCH] [--no-run] [--fresh] [--json]
```

`--write` keeps the change's `validation.md` in step with the checks and prints
its path (`path` in the JSON): one open `V<n>` finding per failed blocking check,
routed to the phase that fixes it; the ones it wrote before are ticked once their
check passes; the verdict and the warnings go in its Summary. It still exits 1 on
FAIL. An open `V<n>` finding fails validate. Findings you add yourself with
`finding add --artifact validation` are left alone.

```markdown
- [x] V1 **code-gap** every [code] task is done (specworks task list --pending); 1.1 [code] Rename x; verify lint
  - **Check**: code_tasks_done
  - **Proposal**: back to code: make the check pass
  - confirmed in validate: the check passes
```

**PASS**

```console
$ specworks validate --change add-short-links --base main
Completeness (11/11)
  [ok  ] planning artifacts exist (proposal, specs, tasks)
  [ok  ] every [test] task is done (specworks task list --pending)
  [ok  ] every [code] task is done (specworks task list --pending)
  [ok  ] every task with no [test] or [code] marker is done (specworks task list --pending)
  [ok  ] every requirement has code (@req tag)
  [ok  ] every acceptance criterion has a test (@ac tag)
  [ok  ] review.md is written
  [ok  ] every finding in review.md is readable (- [ ] R<n> ...)
  [ok  ] no open finding in review.md
  [ok  ] every finding in validation.md is readable (- [ ] V<n> ...)
  [ok  ] no open finding in validation.md
Correctness (8/8)
  [ok  ] specs and tasks are valid (specworks check)
  [ok  ] specworks check has no warnings
  [ok  ] the specs are the ones agreed when specify passed
  [ok  ] the test suite passes (commands.test)
           $ python -m pytest -q -p no:cacheprovider -o pythonpath=src tests  (in ., exit 0, same code as the run at 2026-10-17 19:57:25)
  [ok  ] lint passes (commands.lint)
           $ ruff check src tests  (in ., exit 0)
  [ok  ] typecheck passes (commands.typecheck)
  [ok  ] no tag refers to an unknown requirement or criterion
  [ok  ] removed requirements and criteria are gone from tests and code
Coherence (3/3)
  [ok  ] changed files without tags are accounted for in review.md (base main)
  [ok  ] diagram SVGs are up to date (specworks diagrams)
  [ok  ] the change went through review
add-short-links: PASS (0 critical, 0 warnings)
```

**FAIL**

```console
$ specworks validate --change add-short-links --base main --no-run
Completeness (10/11)
  [ok  ] planning artifacts exist (proposal, specs, tasks)
  [FAIL] every [code] task is done (specworks task list --pending)  -> /specworks-code
           2.3 Implement `resolve` (REQ-LINK-002) tagged `@req`; verify the 2.2 tests pass
  ...
add-short-links: FAIL (1 critical, 3 warnings)
go back to: /specworks-code
```

**JSON**

```json
{
  "name": "add-short-links",
  "verdict": "FAIL",
  "critical": 1,
  "warnings": 3,
  "groups": {
    "completeness": { "passed": 10, "total": 11 },
    "correctness": { "passed": 5, "total": 8 },
    "coherence": { "passed": 3, "total": 3 }
  },
  "goBackTo": ["/specworks-code"],
  "checks": [
    {
      "name": "every [code] task is done (specworks task list --pending)",
      "ok": false,
      "blocking": true,
      "details": ["2.3 Implement `resolve` (REQ-LINK-002) tagged `@req`; verify the 2.2 tests pass"],
      "group": "completeness",
      "fix": "/specworks-code"
    }
  ]
}
```

**Used by**: [/specworks-validate](Skills-Validate); `gate validate` (and so `start
close`) runs the same checks.

## `specworks close`

After a passing validate, and only into living specs `check` finds no problem
in: merge the deltas into each living `spec.md` (ADDED appended, MODIFIED
replaced by ID, REMOVED deleted), regenerate `requirements.md` with a History
line, mark the change `done` and move it to `changes/archive/<date>-<name>/`.
Without `--dry-run` it always runs the project's commands for real.

It refuses a change whose module has no `docs/architecture.md` (the module's
architecture, written by `/specworks-close`, `/specworks-adopt` or
`/specworks-start`), before validate and without writing anything:

```console
$ specworks close --change x
error: x has no docs/architecture.md: write the module's architecture before close (/specworks-close)
```

```text
specworks close --change REF [--dry-run] [--no-run] [--base BRANCH] [--json]
```

| Option | Meaning |
|---|---|
| `--dry-run` | show what would be merged and archived; write nothing |
| `--no-run` | with `--dry-run`: validate without running test, lint, typecheck |
| `--base` | branch to diff against for validate (default: origin's default branch) |

**New living spec**

```console
$ specworks close --change add-short-links --base main --dry-run --no-run
would merge links -> src/shortlink/docs/spec.md (new): ADDED REQ-LINK-001, REQ-LINK-002
$ specworks close --change add-short-links --base main
merged links -> src/shortlink/docs/spec.md (new): ADDED REQ-LINK-001, REQ-LINK-002
archived -> .specworks/changes/archive/2026-10-17-add-short-links
```

**Existing living spec**

```console
$ specworks close --change add-link-expiry --base main --dry-run --no-run
would merge links -> src/shortlink/docs/spec.md: ADDED REQ-LINK-003; MODIFIED REQ-LINK-002
$ specworks close --change add-link-expiry --base main
merged links -> src/shortlink/docs/spec.md: ADDED REQ-LINK-003; MODIFIED REQ-LINK-002
archived -> .specworks/changes/archive/2026-10-17-add-link-expiry
```

**Refused** (exit 1, nothing written)

```console
$ specworks close --change add-short-links --no-run
error: --no-run only goes with --dry-run: the real close runs test, lint and typecheck before writing anything
$ specworks close --change add-short-links --base main
error: add-short-links does not pass validate (1 critical); run `specworks validate --change add-short-links`
```

With `--json` the second error also carries `goBackTo`, the skills that fix it:
`{"error": "...", "goBackTo": ["/specworks-code"]}`. A change whose archive name
(`<date>-<name>`) is already taken is refused too: `2026-10-17-add-short-links
already exists in the archive`.

**JSON** (`--dry-run` gives `"dryRun": true`, `"archivedTo": null` and keeps the old `phase`)

```json
{
  "name": "add-link-expiry",
  "ref": "add-link-expiry",
  "module": "(top)",
  "path": ".specworks/changes/active/add-link-expiry",
  "phase": "done",
  "created": "2026-10-17T20:30:12",
  "skipSpecs": false,
  "dryRun": false,
  "merges": [
    {
      "capability": "links",
      "spec": "src/shortlink/docs/spec.md",
      "requirements": "src/shortlink/docs/requirements.md",
      "created": false,
      "added": ["REQ-LINK-003"],
      "modified": ["REQ-LINK-002"],
      "removed": []
    }
  ],
  "archivedTo": ".specworks/changes/archive/2026-10-17-add-link-expiry"
}
```

The result: [9. close](Tutorial-Close) and [Change 2: modifying a capability with a living spec](Tutorial-Modify).
**Used by**: [/specworks-close](Skills-Close) (dry run → your go-ahead → real close).

## `specworks commit`

Commit a change's phase: its folder and the files changed since the phase
started. It never pushes.

```text
specworks commit --change REF [--half test|code] [--message TEXT] [--trailer "Key: value"]... [--json]
```

When a change starts a phase, specworks records in its `.change.yaml` the files
that were already dirty and a SHA-256 of each (`dirty:`). `commit` stages only
the change's folder and the dirty or untracked files the record does not name
or whose content differs from it, so work that was already in the tree when the
phase began is left out (and reported). It refuses a detached HEAD before
staging anything.

| Option | Meaning |
|---|---|
| `--half` | the half of implement being committed, `test` or `code`: required in implement, refused in any other phase |
| `--message` | one line of text after the subject's prefix: `<ref>: <phase> - <text>` |
| `--trailer` | a trailer line such as `Co-Authored-By: A <a@x.io>`; repeat for more, kept in order, after a blank line |

Every subject starts with `<ref>: <phase>`, and in implement with
`<ref>: implement (test)` or `<ref>: implement (code)`, so `git log` shows which
phase made each commit.

With no active change of that name it commits the newest archived one, after
[`close`](#specworks-close) has archived it: its archive folder and the removal
of its active folder, with the subject `<ref>: close`.

```console
$ specworks commit --change add-invoices
09e85dd add-invoices: refine
  .specworks/changes/active/add-invoices/.change.yaml
  src/invoices/a.txt
$ specworks commit --change add-invoices
nothing to commit for add-invoices: no file changed since the phase started
$ specworks commit -c add-invoices --message "notes" --trailer "Co-Authored-By: A <a@x.io>" --json
{
  "ref": "add-invoices",
  "commit": "e707c48",
  "subject": "add-invoices: refine - notes",
  "committed": [
    "src/invoices/a.txt"
  ],
  "leftOut": [],
  "alreadyDirty": [],
  "telemetry": null
}
$ specworks commit --change tidy
error: tidy is in implement: say which half: --half test or --half code
$ specworks commit --change tidy --half code --message "first pass"
42aee39 tidy: implement (code) - first pass
  .specworks/changes/active/tidy/tasks.md
```

`commit` is `null` (and `committed` empty) when there was nothing to commit.
`leftOut` lists the dirty files that were not committed because they are
unchanged since the phase started; `alreadyDirty` the committed files that were
already dirty then, excluding the change's own folder. Paths are relative to the
workspace root. With [telemetry](CLI-Harness#specworks-telemetry-push) on, commit
also sends the change's queued events and reports `telemetry` (`sent`, `queued`,
`reason`); a failure to send never fails the commit.

**Used by**: every skill that commits its phase, through
`_shared/committing.md`; see [the skills](Skills).
