# Who writes which file

| File | Written by |
|---|---|
| `.specworks/config.yml` | `specworks init` (also `tools:`), `skills`, `update`, `capability add`, `module add`, `config set`; you, `/specworks-adopt` or `/specworks-start` (`context`, `commands`, through `config set`) |
| `.change.yaml` | `new`, `phase`, `start` (phase, `specified`, and the `dirty:` files with their SHA-256 when a phase starts), `skip-specs`, `abandon`, `close`, `reopen` (the `reopened` records) |
| `refinement.md` | `/specworks-refine` |
| `proposal.md`, `specs/**/spec.md`, `tasks.md` | `/specworks-specify` (review may make small, agreed edits) |
| `design.md` | `/specworks-specify` (Decisions), `/specworks-design` (Interfaces), `/specworks-review` (agreed edits) |
| task checkboxes | `specworks task done` / `undo` |
| `diagrams/*.svg` | `specworks diagrams` |
| `traceability.md` | `specworks trace --write` |
| `review.md` | `specworks finding` (`/specworks-review` adds, decides and closes; later phases write `done in <step>:` lines) |
| `validation.md` | `specworks validate --write`; `specworks finding` (`/specworks-validate`, and `done in` lines) |
| `inspection.md` | `specworks finding --artifact inspection` (`/specworks-inspect`), only when there are notes |
| `autopilot.md` | `/specworks-autopilot` (its decision log) |
| `events.jsonl`, `events.sent` (git-ignored) | the commands that act on a change, when [telemetry](Reference-Configuration#telemetry) is on |
| `chat.jsonl` (git-ignored) | [`specworks harness`](CLI-Harness#specworks-harness) |
| tests (`@ac`) | `/specworks-test` |
| stubs; code (`@req`) | `/specworks-design`; `/specworks-code` |
| living `spec.md`, `requirements.md` | `specworks close` only, never by hand |
| living `design.md` (with its block diagram), `diagrams/` | `/specworks-close` |
| `docs/architecture.md`, `docs/diagrams/` (the project's or module's) | `/specworks-adopt`, `/specworks-start` (the first one), `/specworks-close` (kept current) |
| `changes/archive/<date>-<name>/` | `specworks close`, `specworks abandon` |
| `.claude/skills/`, `.github/skills/` (the fewest folders the chosen tools need) | `specworks init`, `skills`, `update` |
| the commits of each phase | `specworks commit` (the skills call it; it never pushes) |
| `.git/specworks-runs.json` | every command that runs a project command ([The run cache](Reference-Run-Cache)) |

The CLI never writes your code, your tests or your specs; the skills do, each
in its own phase.
