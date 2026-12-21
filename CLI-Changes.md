# Changes and phases

## `specworks new`

Create a change folder (phase `refine`) in the current module, or in
`--module`, and, unless `branch_per_change` is `false`, a git branch for it.

```text
specworks new NAME [--module MODULE] [--branch | --no-branch] [--json]
```

The name is kebab-case. `archive` is reserved, and the name of a closed or
abandoned change stays taken. The project must be in a git repository.

The branch is named after the change: `<name>`, `<module>/<name>` for a change
of a module, `<parent>/<child>/<name>` for a nested one. It starts from the
branch you are on and is checked out, with your uncommitted files carried
over. When that is not the base branch (`origin/main`, as `review` finds it),
`new` says so, because `review` and `validate` compare the branch with its
base. `new` refuses, and creates nothing, when HEAD is detached or a branch of
that name exists.

Whether it creates the branch follows the top-level config's
`branch_per_change` (`true` by default; [Configuration](Reference-Configuration)).
`--branch` and `--no-branch` override it for one change. With no branch, the
change stays on the branch you are on.

Without `--json` it prints `created .specworks/changes/active/<name>`, then
`branch <name>` and, off the base branch, `started from <branch>, not the base
branch`; with no branch it prints `stayed on <branch>`. With `--json` the change
gains `branch`, `startedFrom` (the branch it started from, when that is not the
base; otherwise `null`) and `stayedOn` (the branch it stayed on, with no
branch); `branch` and `startedFrom` are `null` with no branch.

```console
$ specworks new add-short-links --json
{
  "name": "add-short-links",
  "ref": "add-short-links",
  "module": "(top)",
  "path": ".specworks/changes/active/add-short-links",
  "phase": "refine",
  "created": "2026-10-17T19:55:11",
  "skipSpecs": false
}
$ specworks new add-short-links --no-branch
created .specworks/changes/active/add-short-links
stayed on master
$ specworks new add-short-links
error: change 'add-short-links' was archived at .specworks/changes/archive/2026-10-17-add-short-links; requirements.md History refers to it by name, so pick another one
```

**Used by**: [/specworks-refine](Skills-Refine), [/specworks-specify](Skills-Specify) (when no change
fits), [/specworks-adopt](Skills-Adopt) (baseline). The skill uses `ref` in every later
command.

## `specworks list`

Active changes of the current module, or all modules with `--all`; closed and
abandoned ones with `--archived`. A leftover copy of an active change that is
also archived is flagged (`alsoArchived` in the JSON).

```text
specworks list [--all] [--archived] [--json]
```

```console
$ specworks list
add-custom-codes                 refine
tidy-store-internals             refine
$ specworks list --archived
add-custom-codes                 2026-10-17  abandoned in refine: product dropped vanity codes
add-link-expiry                  2026-10-17  closed
add-short-links                  2026-10-17  closed
```

A closed change with open inspection notes says how many wait for whom:

```console
$ specworks list --archived
tidy                             2026-12-21  closed  inspection: 2 for the author
```

## `specworks status`

Phase and artifact states (`done`, `ready`, `blocked`, `skipped`, and `open` for
an `inspection.md` with open notes) of a change,
active or archived. In `implement` it also shows how many tasks of each half
(`test`, `code`) are done.

```text
specworks status --change REF [--json]
```

**Text**

```console
$ specworks status --change add-short-links
add-short-links (phase: refine)
  [ done  ] refinement.md
  [ ready ] proposal.md
  [blocked] specs/**/spec.md
  [blocked] design.md
  [blocked] tasks.md
  [blocked] traceability.md
  [blocked] review.md
  [blocked] validation.md
  [blocked] inspection.md
```

**JSON (abridged)**

```json
{
  "name": "tidy-store-internals",
  "ref": "tidy-store-internals",
  "module": "(top)",
  "path": ".specworks/changes/active/tidy-store-internals",
  "phase": "refine",
  "created": "2026-10-17T19:58:47",
  "skipSpecs": true,
  "phases": ["refine", "specify", "design", "implement", "review", "validate", "close", "done"],
  "artifacts": [
    { "id": "refinement", "phase": "refine", "generates": "refinement.md", "status": "ready", "requires": [], "optional": true },
    { "id": "proposal", "phase": "specify", "generates": "proposal.md", "status": "ready", "requires": ["refinement"], "optional": false },
    { "id": "specs", "phase": "specify", "generates": "specs/**/spec.md", "status": "skipped", "requires": ["proposal"], "optional": false },
    { "id": "design", "phase": "specify", "generates": "design.md", "status": "blocked", "requires": ["proposal"], "optional": true },
    { "id": "tasks", "phase": "specify", "generates": "tasks.md", "status": "ready", "requires": ["specs", "design"], "optional": false },
    { "id": "traceability", "phase": "specify", "generates": "traceability.md", "status": "blocked", "requires": ["tasks"], "optional": false },
    { "id": "review", "phase": "review", "generates": "review.md", "status": "blocked", "requires": ["tasks"], "optional": false },
    { "id": "validation", "phase": "validate", "generates": "validation.md", "status": "blocked", "requires": ["review"], "optional": true },
    { "id": "inspection", "phase": "inspect", "generates": "inspection.md", "status": "blocked", "requires": ["tasks"], "optional": true }
  ],
  "telemetry": { "traceId": "8f74cd7f619ebb6acb4f289fe28de995", "sessionId": "tidy-store-internals" }
}
```

**In implement**

```console
$ specworks status --change add-short-links
add-short-links (phase: implement): test 3/3, code 1/3
  [ done  ] refinement.md
  ...
```

Its JSON has `"halves": {"test": {"done": 3, "total": 3}, "code": {"done": 1, "total": 3}}`;
in any other phase there is no `halves`.

**Archived**

```console
$ specworks status --change add-short-links
add-short-links (phase: done), archived at .specworks/changes/archive/2026-10-17-add-short-links
  [ done  ] refinement.md
  [ done  ] proposal.md
  [ done  ] specs/**/spec.md
  [ done  ] design.md
  [ done  ] tasks.md
  [ done  ] traceability.md
  [ done  ] review.md
```

Its JSON has `"archived": true` and the archive `path`. A closed change with
open [inspection](Skills-Inspect) notes ends with whose turn it is, and its JSON
has `inspection` (`author` and `reviewer`, each a list of `{id, step}`):

```text
inspection notes for the author: I1, I2 → /specworks-reopen tidy
```

**Reopened**: the text shows the latest reason, and the JSON every one, in
`reopened` (`at`, `reason`, `phase`):

```text
tidy (phase: review), reopened 1x, latest: inspection notes I1, I2
```

**Used by**: [/specworks-refine](Skills-Refine) and [/specworks-specify](Skills-Specify) (report),
[/specworks-specify](Skills-Specify) and [/specworks-build](Skills-Build) (which artifacts to re-read).

## `specworks phase`

Move a change to another phase, **unchecked**. The phases are `refine`,
`specify`, `design`, `implement`, `review`, `validate` and `close`; `test` and
`code` are the two halves of `implement`, not phases, and `done` is refused:
only `specworks close` sets it. `--change` is required (the old order,
`phase REF PHASE`, is refused with the corrected command).

```text
specworks phase TO --change REF [--json]
```

```console
$ specworks phase specify --change add-short-links
add-short-links: phase → specify
$ specworks phase done --change tidy-store-internals
error: a change becomes done only through `specworks close`, which merges its specs and archives it
$ specworks phase test --change add-short-links
error: 'test' is not a phase: `test` and `code` are the halves of `implement`
$ specworks phase add-short-links specify
error: give the change with --change, like `specworks start` and `specworks gate`: specworks phase specify --change add-short-links
```

**Used by**: [/specworks-specify](Skills-Specify) (enter specify), [/specworks-review](Skills-Review)
(send a change back), [/specworks-validate](Skills-Validate) (suggest going back).

## `specworks start`

Move a change to a phase **once the gates it depends on pass**; exit 1 and the
phase unchanged if one fails. Moving forward, every phase left behind must
pass its gate; going back or re-entering needs the gate of the phase just
before ([What `start` checks](Reference-Start-Rules)). Passing `gate specify` records the
requirements' fingerprints in `.change.yaml`.

```text
specworks start PHASE --change REF [--no-run] [--base BRANCH] [--fresh] [--json]
```

`PHASE` is one of `refine`, `specify`, `design`, `implement`, `review`,
`validate`, `close`. Starting `implement` needs `gate design` to pass (and
`gate specify` before it, when coming from `specify`); starting `review` runs
`gate test` and `gate code`, the two halves of `implement`.

**Blocked**

```console
$ specworks start implement --change add-short-links
gate specify:
[ok  ] specs and tasks are valid (specworks check)
[ok  ] specworks check has no warnings
[ok  ] tasks.md is written
gate design:
[ok  ] specs and tasks are valid (specworks check)
[ok  ] specworks check has no warnings
[ok  ] the specs are the ones agreed when specify passed
[FAIL] design.md has an Interfaces section (write "None" when the API does not change)
         write the agreed API under ## Interfaces in design.md (specworks instructions design)
[ok  ] every file named under Interfaces exists
add-short-links: stays in specify; gate design NOT passed
```

**Passed**

```console
$ specworks start design --change add-short-links
gate specify:
[ok  ] specs and tasks are valid (specworks check)
[ok  ] specworks check has no warnings
[ok  ] tasks.md is written
add-short-links: phase specify → design
```

**JSON**

```json
{
  "name": "add-qr-codes",
  "ref": "add-qr-codes",
  "module": "(top)",
  "path": ".specworks/changes/active/add-qr-codes",
  "phase": "design",
  "created": "2026-10-17T21:00:45",
  "skipSpecs": false,
  "from": "specify",
  "started": true,
  "gates": [
    {
      "gate": "specify",
      "passed": true,
      "checks": [
        { "name": "specs and tasks are valid (specworks check)", "ok": true, "blocking": true, "details": [] },
        { "name": "specworks check has no warnings", "ok": true, "blocking": false, "details": [] },
        { "name": "tasks.md is written", "ok": true, "blocking": true, "details": [] }
      ]
    }
  ]
}
```

```console
$ specworks start done --change tidy-store-internals
error: cannot start 'done'; phases are refine, specify, design, implement, review, validate, close (`specworks close` finishes a change)
$ specworks start test --change tidy-store-internals
error: cannot start 'test' is not a phase: `test` and `code` are the halves of `implement`; start `implement`
```

**Used by**: every phase skill from design on, as its first step.

## `specworks skip-specs`

Mark a change with no behaviour change (refactor, tooling, docs): it needs no
delta specs. `--off` requires them again.

```text
specworks skip-specs --change REF [--off] [--json]
```

```console
$ specworks skip-specs --change tidy-store-internals
tidy-store-internals: skips delta specs
```

`status` then shows `specs` as `skipped`. **Used by**:
[/specworks-specify](Skills-Specify), instead of inventing a requirement.

## `specworks abandon`

Archive a change without merging anything. It keeps its phase and records why;
its name stays taken.

```text
specworks abandon --change REF --reason TEXT [--json]
```

```console
$ specworks abandon --change add-custom-codes --reason "product dropped vanity codes"
add-custom-codes: abandoned in phase refine, archived at .specworks/changes/archive/2026-10-17-add-custom-codes
```

```yaml
# .specworks/changes/archive/2026-10-17-add-custom-codes/.change.yaml
name: add-custom-codes
created: '2026-10-17T19:58:47'
phase: refine
abandoned: product dropped vanity codes
```

## `specworks reopen`

Move a closed change back to the active ones, in `--phase` (`review` by
default, any phase but `done`), and record why. It changes no branch, makes no
commit and leaves the living specs as they are: they change again when the
change closes.

```text
specworks reopen --change REF --reason TEXT [--phase PHASE] [--json]
```

```console
$ specworks reopen --change tidy --reason "inspection notes I1, I2"
tidy: reopened in phase review, now at .specworks/changes/active/tidy
$ specworks reopen --change tidy --reason again
error: change 'tidy' is active, not closed: there is nothing to reopen
```

```yaml
# .specworks/changes/active/tidy/.change.yaml
reopened:
- at: '2026-12-21T22:54:31'
  reason: inspection notes I1, I2
  phase: review
```

An abandoned change cannot be reopened. When the change closes again, the IDs it
merged before are its own: `check` accepts them and `close` replaces their blocks
in place. **Used by**: [/specworks-reopen](Skills-Reopen).
