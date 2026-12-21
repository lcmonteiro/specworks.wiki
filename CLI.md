# CLI reference

Every `specworks` command, with its options, exit codes, and real output from
the [tutorial](Tutorial) project. `specworks <command> --help`
prints the same options.

## Conventions

`--change <ref>` / `-c <ref>`
: The change to act on: its name (`add-short-links`) in the current module, or
  `module:name` (`analytics:track-clicks`) for another module. Archived changes
  are accepted by `status`, `reopen`, `commit`, `telemetry push`, `trace` (without `--write`)
  and `finding` on `inspection.md`, by name or by `<date>-<name>`.

`--json`
: Machine-readable output. Almost every command has it; it is what the skills read.
  Change-related commands start their JSON with the change's `name`, `ref`,
  `module`, `path`, `phase`, `created` and `skipSpecs`.

`--base <branch>`
: The branch `review`, `gate review`, `start` and `validate` compare the change
  with. Default: origin's default branch (`origin/main`, `main`,
  `origin/master`, `master`).

`--no-run`
: Gates and validate do not run the project's commands; those checks become
  warnings (`not run (--no-run); run specworks run <key>`).

`--fresh`
: Run the project's commands for real even when a result from the same code
  exists ([The run cache](Reference-Run-Cache)).

Exit codes
: `0` success; `1` a blocking check failed, a gate did not pass, or an error
  (printed as `error: <message>` on stderr). `specworks run` passes the
  project command's own exit code through.

The working directory decides the **current module**: commands act on the
nearest config in this folder or its parents.

## Commands by area

| Area | Commands |
|---|---|
| [Project and workspace](CLI-Project) | [`version`](CLI-Project#specworks-version), [`init`](CLI-Project#specworks-init), [`skills`](CLI-Project#specworks-skills), [`update`](CLI-Project#specworks-update), [`context`](CLI-Project#specworks-context), [`config set`](CLI-Project#specworks-config-set), [`module add`, `module list`](CLI-Project#specworks-module-add--module-list) |
| [Changes and phases](CLI-Changes) | [`new`](CLI-Changes#specworks-new), [`list`](CLI-Changes#specworks-list), [`status`](CLI-Changes#specworks-status), [`phase`](CLI-Changes#specworks-phase), [`start`](CLI-Changes#specworks-start), [`skip-specs`](CLI-Changes#specworks-skip-specs), [`abandon`](CLI-Changes#specworks-abandon), [`reopen`](CLI-Changes#specworks-reopen) |
| [Specs, tasks and diagrams](CLI-Specs) | [`spec list`, `spec show`](CLI-Specs#specworks-spec-list--spec-show), [`spec find`](CLI-Specs#specworks-spec-find), [`capability add`](CLI-Specs#specworks-capability-add), [`instructions`](CLI-Specs#specworks-instructions), [`check`](CLI-Specs#specworks-check), [`trace`](CLI-Specs#specworks-trace), [`task list`, `task done`, `task undo`](CLI-Specs#specworks-task-list--done--undo), [`diagrams`](CLI-Specs#specworks-diagrams) |
| [Gates, review and close](CLI-Workflow) | [`gate`](CLI-Workflow#specworks-gate), [`run`](CLI-Workflow#specworks-run), [`review`](CLI-Workflow#specworks-review), [`finding`](CLI-Workflow#specworks-finding), [`cycle`](CLI-Workflow#specworks-cycle), [`merge`](CLI-Workflow#specworks-merge), [`validate`](CLI-Workflow#specworks-validate), [`close`](CLI-Workflow#specworks-close), [`commit`](CLI-Workflow#specworks-commit) |
| [Models, harness and telemetry](CLI-Harness) | [`model`](CLI-Harness#specworks-model), [`harness`](CLI-Harness#specworks-harness), [`login`](CLI-Harness#specworks-login), [`telemetry push`](CLI-Harness#specworks-telemetry-push) |
