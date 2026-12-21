# Skills

A skill is a `SKILL.md` file that the agent follows: a script in prose with
steps, the `specworks` commands to run at each step, what to do with their
output, the points where it must stop and ask you, and guardrails. Each page
here describes one skill: when it runs, its steps and commands, what it reads
from each output, and its full source.

| Skill | Phase(s) | Writes | Next |
|---|---|---|---|
| [/specworks-pilot](Skills-Pilot) | — (drives the flow) | nothing itself | the skill it recommends, run here once you pick it |
| [/specworks-autopilot](Skills-Autopilot) | specify → design → implement → review → validate, unattended | what those phases write; `autopilot.md`, its decision log | `/specworks-done` |
| [/specworks-start](Skills-Start) | — | the configs, empty `src/` and `tests/`, the first architecture | `/specworks-refine` |
| [/specworks-adopt](Skills-Adopt) | — | the config | `/specworks-baseline` |
| [/specworks-baseline](Skills-Baseline) | refine → specify → design → implement → review, for one capability | a `baseline-<capability>` change with `@ac` / `@req` tags on existing tests and code; a `fix-<name>` change per confirmed bug | `/specworks-done baseline-<capability>` |
| [/specworks-refine](Skills-Refine) | refine | `refinement.md` | `/specworks-specify` |
| [/specworks-specify](Skills-Specify) | specify | `proposal.md`, delta specs, `design.md`, `tasks.md`, `traceability.md` | `/specworks-design` |
| [/specworks-design](Skills-Design) | design | Interfaces in `design.md`, stubs | `/specworks-test` or `/specworks-code` |
| [/specworks-test](Skills-Test) | implement (test half) | tests tagged `@ac` | `/specworks-code`, or `/specworks-review` when the code half is done |
| [/specworks-code](Skills-Code) | implement (code half) | code tagged `@req` | `/specworks-test`, or `/specworks-review` when the test half is done |
| [/specworks-review](Skills-Review) | review | `review.md`; small agreed fixes | `/specworks-validate` |
| [/specworks-build](Skills-Build) | design → implement (test \| code) → review | everything those phases write; the halves run in parallel | `/specworks-done` |
| [/specworks-validate](Skills-Validate) | validate | `validation.md` | `/specworks-close` (PASS) or the phase to go back to (FAIL) |
| [/specworks-close](Skills-Close) | close | living docs; config for new capabilities | push (asked) |
| [/specworks-done](Skills-Done) | validate → close | what `/specworks-close` writes; only `validation.md` on FAIL | push (asked) |
| [/specworks-inspect](Skills-Inspect) | — (beside the flow, open or closed change) | `inspection.md`, only when you leave notes | `/specworks-review` (open) or the author's `/specworks-reopen` (closed) |
| [/specworks-reopen](Skills-Reopen) | — (after close) | moves the change back to `active/`; a finding when it starts at review | the skill of the phase it reopens at |

Every skill:

- starts with `specworks context --json` and picks the change
  ([You, the skill and the CLI](Concepts-Actors));
- re-reads every artifact from disk before building on it (you may have
  edited it);
- takes paths and IDs from the CLI, never invents them;
- enters its phase with `specworks start <phase>` (from design on; the test
  and code halves both use `start implement`), which checks the gates before
  it;
- ends with its gate, a short report, and the next skill to run;
- commits its own work once its gate passes with
  [`specworks commit`](CLI-Workflow#specworks-commit): the change folder and the
  files changed since the phase started, nothing else, with the project's
  commit convention when there is one (a commit skill, `CLAUDE.md`,
  `.github/copilot-instructions.md`, the `context`: `--message`, `--trailer`).
  The subject always starts with `<ref>: <phase>`. It never pushes: only close, done and inspect (on a closed
  change) offer that, and ask first;
- writes review findings only with
  [`specworks finding`](CLI-Workflow#specworks-finding).

`/specworks-pilot` and `/specworks-start` sit outside the flow: pilot tells you
where the project stands and what to run next, runs it once you pick it, and
recommends again ([`/specworks-autopilot`](Skills-Autopilot) is its unattended pair); start
sets up a project that has no code yet (`/specworks-adopt` is the one for
existing code).
