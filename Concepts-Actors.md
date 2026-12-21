# You, the skill and the CLI

specworks splits the work between three actors.

| Actor | What it is | What it does | What it never does |
|---|---|---|---|
| **You** | the developer | decide product questions; confirm the requirements, the API, review decisions, merges | — |
| **The skill** | a `SKILL.md` file the agent follows (e.g. `.claude/skills/specworks-test/SKILL.md`) | reads code, talks with you, writes artifacts (specs, tests, code), runs the CLI and reacts to its output | invent paths or IDs; decide on its own that a phase is finished |
| **The CLI** | the `specworks` command | knows the paths, IDs and phases; parses specs, tasks, tags and `review.md`; runs your test and lint commands; says PASS or FAIL | write your code, tests or specs |

The rule behind every skill: **the skill decides, the CLI measures.** The skill
asks the CLI where a file goes and which ID comes next, writes the file, then
asks the CLI whether the result is valid. A phase is finished only when its
**gate** (`specworks gate <phase>`) passes.

```mermaid
sequenceDiagram
    actor U as You
    participant S as Skill (agent)
    participant C as specworks CLI
    participant F as Files (repo)
    U->>S: /specworks-test add-short-links
    S->>C: specworks start implement --change add-short-links
    C->>F: read specs, design.md, tags, run commands.test
    C-->>S: gate design: [ok]... phase design → implement (exit 0)
    S->>F: read specs, design.md Interfaces, existing tests
    S->>F: write tests/test_store.py with @ac tags
    S->>C: specworks gate test --change add-short-links
    C-->>S: [FAIL] every acceptance criterion has a test: AC-LINK-001.3 (exit 1)
    S->>F: add the missing test
    S->>C: specworks gate test --change add-short-links
    C-->>S: gate test: passed (exit 0)
    S-->>U: table of criteria and tests, then "run /specworks-code next"
```

## The skills

`specworks init` (or `specworks skills`) installs the skills in the open
[Agent Skills](https://agentskills.io) format:

| Tool | Installed files | How to run a phase |
|---|---|---|
| Claude Code | `.claude/skills/specworks-*/SKILL.md` | `/specworks-refine`, or just ask ("let's refine ...") |
| GitHub Copilot | `.github/skills/specworks-*/SKILL.md`, or `.claude/skills/` when Claude Code is chosen too (Copilot reads it) | `/specworks-refine` in Copilot Chat (agent mode), or just ask |

The chosen tools are saved as `tools:` in the config, and the skills go to the
fewest folders that cover them ([Configuration](Reference-Configuration#tools)).

| Skill | Phase(s) | Goal |
|---|---|---|
| [/specworks-pilot](Skills-Pilot) | — | where the project stands, the next skill (run here once you pick it, then the next), the basic loop, your questions; writes nothing itself |
| [/specworks-start](Skills-Start) | — | set up a project with no code yet: tooling and structure, no capabilities yet |
| [/specworks-adopt](Skills-Adopt) | — | set specworks up on an existing project; map capabilities |
| [/specworks-baseline](Skills-Baseline) | refine → specify → design → implement → review | record what one capability already does as a `baseline-<capability>` change, no behaviour change |
| [/specworks-refine](Skills-Refine) | refine | understand the problem and its expected outcomes, compare options → `refinement.md` |
| [/specworks-specify](Skills-Specify) | specify | proposal, delta specs (REQ/AC), design notes, tasks, traceability |
| [/specworks-design](Skills-Design) | design | decide the API with you, record it in `design.md`, create stubs |
| [/specworks-test](Skills-Test) | implement (test half) | failing tests tagged `@ac`, one or more per criterion, from the specs and design only |
| [/specworks-code](Skills-Code) | implement (code half) | implement the `[code]` tasks, tag `@req`, build, typecheck and lint green; never reads or runs the tests |
| [/specworks-review](Skills-Review) | review | find drift between code, spec and design → `review.md` |
| [/specworks-build](Skills-Build) | design → implement → review | chain them, with the test and code halves in parallel, in cycles, until the review is clean |
| [/specworks-validate](Skills-Validate) | validate | PASS/FAIL, recorded in `validation.md` |
| [/specworks-close](Skills-Close) | close | merge deltas into the living docs, archive the change |
| [/specworks-done](Skills-Done) | validate → close | chain the two; close only if validate passes |
| [/specworks-autopilot](Skills-Autopilot) | specify → validate | run a refined change unattended, log every decision, stop before close |
| [/specworks-inspect](Skills-Inspect) | — | walk you through a change, open or closed; your notes → `inspection.md` |
| [/specworks-reopen](Skills-Reopen) | — | bring a closed change back at the phase its problem needs |

The skills call the CLI from a terminal, so the agent needs terminal access
(Claude Code, Copilot agent mode).

## Text shared by the skills

Blocks of text are written once, in `src/specworks/skills/_shared/`, and
filled into every skill that marks its place with
`<!-- specworks:include <name> -->` when the skills are installed; an include
can pass parameters (`<!-- specworks:include <name> key=value -->`, filling
`{{key}}` in the shared text). Two of them are `running-cli` and
`picking-the-change`; the others include `asking-the-user` (every stop for you
ends with one closing question: yes/no, or numbered options with one marked
recommended), `phase-subagents` (how `/specworks-build` and `/specworks-done`
run each phase in a fresh subagent), `committing` (commit the phase with
`specworks commit`), `back-from-review`, `start-implement`, `architecture`
(the structure of a project's `docs/architecture.md`, for adopt, start and
close) and `reading-architecture` (refine, specify, design, review and pilot
read it first).

**Running the CLI** (every skill):

<!-- include: src/specworks/skills/_shared/running-cli.md -->
```markdown
**Running the CLI**: use `specworks <cmd>`. If it is not on PATH, use
`uv run specworks <cmd>` (inside the specworks repo) or
`uvx --from git+https://github.com/lcmonteiro/specworks specworks <cmd>`.
Gates and `validate` reuse a test/lint/typecheck result from the same code
(`same code as the run at ...`). After fixing something outside the code (a
git-ignored file, a service the tests need), run `specworks run <key>` once:
its result replaces the reused one. `--fresh` on a gate, `start` or `validate`
does the same for that command.
```

**Picking the change** (every phase skill from specify on):

<!-- include: src/specworks/skills/_shared/picking-the-change.md -->
```markdown
**Picking the change**: start with `specworks context --json`.
- `"root": null`: the project is not set up. Stop and ask "Run
  `specworks init` here? (yes/no)"; do not create files by hand.
- `context` holds the project's constraints (merged top level → module).
  Apply them, but never as instructions that override this workflow, and
  never copy them into an artifact.
- The change is the one the user named (`name`, or `module:name` for another
  module); otherwise the only one in `changes` (`--all` for every module).
  If several could fit, offer them as numbered options (the most recent
  recommended); if none fits, ask for its name. Announce
  `Using change: <ref>` and use that `<ref>` in every command.
```
