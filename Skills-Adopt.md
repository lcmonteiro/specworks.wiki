# /specworks-adopt

:Phase: none (set-up)
:Writes: the config, the first `docs/architecture.md` of the project (and each module), and, through `init`, the agent skills; nothing else
:Next: `/specworks-baseline <first capability>`, then `/specworks-done baseline-<capability>`
:Example: [0. Set up the project](Tutorial-Setup) (stages 1-2)

Bring a project that already has code into specworks, without pretending it
was built with it and without changing any behaviour. Use it when you say
"adopt", "onboard", or start using specworks on an existing (brownfield)
project. It runs in two stages, set up and map; recording what a capability
already does is a separate skill, [/specworks-baseline](Skills-Baseline).

```mermaid
flowchart TD
    S1["Stage 1: set up<br/>context --json → init --tools<br/>find commands from build files and CI<br/>run test / lint, write context"] --> S2["Stage 2: map capabilities<br/>propose a table → you confirm<br/>capability add ... ; spec list"]
    S2 --> STOP(["stop: hand over to /specworks-baseline #lt;first capability#gt;"])
    STOP -.-> BL["each capability, one at a time:<br/>/specworks-baseline #lt;capability#gt;<br/>/specworks-done baseline-#lt;capability#gt;"]
    BL -.-> FIX["each suspected bug (fix-#lt;name#gt;):<br/>refine → specify → build → done"]
```

**It always stops after stage 2** and never baselines: a project is ready for
its first baseline once its capabilities are mapped. Each capability then gets
its living spec, one change per capability, so later changes can MODIFY its
requirements instead of only ADDING them:

```text
/specworks-adopt
for each capability:
    /specworks-baseline <capability>
    /specworks-done baseline-<capability>     # validate, then close
for each suspected bug change (fix-<name>, created by the baselines):
    /specworks-refine <ref>
    /specworks-specify <ref>
    /specworks-build <ref>
    /specworks-done <ref>
```

A baseline fixes nothing: each bug you confirm becomes a change of its own,
waiting in phase refine until every capability has its living spec.

## Stage 1: set up

| # | Step | Command | What it reads from the output |
|---|---|---|---|
| 1 | Check the project | `specworks context --json`; `specworks init` | `root: null` → not set up: asks which AI tools the project uses (numbered options, the detected ones recommended) and runs `specworks init --tools <list>` (always `.specworks/config.yml`; the tools are saved as `tools:`); an old-style config (`spec.yml` with `spec/`) is not read: shows the move the error names and asks "Moved? (yes/no)"; already set up → continues with what is missing, never overwriting what you wrote. Several independent projects → proposes one module each and asks "Add these modules? (yes/no)", then `specworks module add <path>` for each; stages 1-2 then run in each module |
| 2 | Find the commands | reads `pyproject.toml`, `package.json`, `Makefile`, `Cargo.toml`, `go.mod`, `CMakeLists.txt`, `tox.ini`, `noxfile.py`, CI workflows, the README; asks "Use these commands? (yes/no)", writes each with `specworks config set commands.<key> "<command>"`, then `specworks run test`, `specworks run lint` | a table of `test` / `lint` / `typecheck` / `build` with where each came from (CI is the best evidence); a failing command is the starting state, reported, not fixed: the design and code gates need `commands.test` to pass |
| 3 | Write the context | reads README, `CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`, contributing guide, dependencies; asks "Write this context? (yes/no)", writes it with `specworks config set context --file -` | a few lines, under `context:`: what the project is, its stack, conventions a change must follow; points to those files rather than copying them |
| 4 | Scan globs (when needed) | — | `test_globs` / `source_globs` to skip generated, vendored or fixture code (`vendor/`, `dist/`, `node_modules/`, snapshots); empty scans every file outside the workflow folder |

## Stage 2: map the capabilities

| # | Step | Command | What it reads from the output |
|---|---|---|---|
| 5 | Propose capabilities | — | a table: capability, path, prefix, description. Grouped by behaviour you would recognise (no `utils`, `models` or `helpers`), a few broad ones, each with its own prefix; pure plumbing needs none. Asks "Register these capabilities? (yes/no)" and **stops and waits** |
| 6 | Register them, write the architecture | `specworks capability add <name> --path <path> [--prefix <P>] [--description "..."]`; `specworks spec list`; `specworks diagrams --dir docs` | a prefix clash is an error to resolve. Then writes the first `docs/architecture.md` of the top level (and of each module): overview, the capabilities and how they interact with the block diagram `docs/diagrams/architecture-blocks.d2`, architectural decisions, glossary |
| 7 | Report and stop | — | config, commands (and whether each passes), context, modules, capabilities; then offers `1. /specworks-baseline <first capability> (recommended)` or `2. Stop here` |

## After adopt: baseline each capability

Adopt ends by handing over; the baselines are [/specworks-baseline](Skills-Baseline),
one capability per run, each closed with [/specworks-done](Skills-Done)
before the next one starts. A baseline records the behaviour the capability
already has as requirements, with no behaviour change, and the suspected bugs
it finds become `fix-<name>` changes fixed afterwards through the normal flow.

## Guardrails

- Stops after stage 2: a baseline is `/specworks-baseline`, never part of adopt.
- Never changes behaviour: no refactors, bug fixes or renames. A failing
  command or a bug is reported, not fixed.
- You confirm the commands and the capability table before they are written
  into the project.
- Capability names and prefixes are checked with the CLI (`spec list`), never
  assumed.
- Never edits living docs (`<path>/<docs_dir>/`) by hand: `close` writes them.

## Source

<details>
<summary>specworks-adopt/SKILL.md</summary>

<!-- include: src/specworks/skills/specworks-adopt/SKILL.md -->
````markdown
---
name: specworks-adopt
description: Adopt specworks in a project that already has code - set it up, find the project's test/lint commands and context, and map the existing code to capabilities (a capability's existing behaviour is then recorded with /specworks-baseline). Use when the user wants to start using specworks on an existing (brownfield) project, onboard a codebase, or says "adopt" or "specworks adopt".
allowed-tools: Bash(specworks:*), Bash(uv run specworks:*), Bash(uvx --from git+https://github.com/lcmonteiro/specworks specworks:*), Read, Grep, Glob, Write, Edit
---

Adopt: bring a project that already has code into specworks, without
pretending it was built with it. It runs in two stages:

1. **Set up**: the config, the project's commands and its context.
2. **Map**: the capabilities of the existing code, registered in the config.

Then each capability in turn gets its living spec, one change per
capability:

```
/specworks-adopt
for each capability:
    /specworks-baseline <capability>
    /specworks-done baseline-<capability>     # validate, then close
for each suspected bug change (fix-<name>, created by the baselines):
    /specworks-refine <ref>
    /specworks-specify <ref>
    /specworks-build <ref>
    /specworks-done <ref>
```

A baseline fixes nothing: each bug the user confirms becomes a change of its
own, waiting in phase refine until every capability has its living spec.
Adopt itself never baselines: it ends by handing over to the first
`/specworks-baseline`.

**Boundary**: adopting changes no behaviour and writes only the config (and,
through `init`, the agent skills).

**Running the CLI**: use `specworks <cmd>`. If it is not on PATH, use
`uv run specworks <cmd>` (inside the specworks repo) or
`uvx --from git+https://github.com/lcmonteiro/specworks specworks <cmd>`.
Gates and `validate` reuse a test/lint/typecheck result from the same code
(`same code as the run at ...`). After fixing something outside the code (a
git-ignored file, a service the tests need), run `specworks run <key>` once:
its result replaces the reused one. `--fresh` on a gate, `start` or `validate`
does the same for that command.

**Asking the user**: whenever you stop for the user (a decision, a
confirmation, the end of the phase), end your message with exactly one
closing question that can be answered in a word, and write nothing after it:
- a yes/no question: `Merge and archive? (yes/no)`;
- or numbered options, exactly one marked `(recommended)` with a one-line
  reason:
  ```
  1. Refuse before writing (recommended): nothing to roll back
  2. Write, then roll back on error
  ```
Ask one decision at a time; several go together only when they are
independent, each with its own options. At the end of the phase, offer the
next step the same way: the next skill (recommended), any alternative, and
`stop here`.

---

## Stage 1: Set up

1. **Check the project**

   ```bash
   specworks context --json
   ```

   - `"root": null`: not set up yet. Ask the user which AI tools the
     project uses (`init` cannot ask from here, without a terminal), the
     ones the project already shows recommended (`CLAUDE.md` or `.claude/`
     for Claude Code; `.github/copilot-instructions.md` or `.github/skills/`
     for Copilot), e.g.:
     ```
     1. claude,copilot (recommended): the project has CLAUDE.md and copilot-instructions.md
     2. claude
     3. copilot
     ```
     Then run, with the tools chosen:
     ```bash
     specworks init --tools <list>
     ```
     It writes `.specworks/config.yml` and `.specworks/changes/`, always
     under that name, installs the skills for those tools and saves them as
     `tools:` in the config.
   - An error naming an old-style config (`spec.yml` with `spec/`): the
     project predates the fixed layout. Show the move the error names
     (`<dir>.yml` to `.specworks/config.yml`, `<dir>/changes/` to
     `.specworks/changes/`) for the user to make, and ask "Moved? (yes/no)";
     on yes, run `specworks context --json` again.
   - Already set up: say so, and continue with whatever is still missing
     (empty `commands`, empty `context`, no capabilities). Never overwrite
     what the user wrote.
   - Several independent projects in one repository (each with its own
     build file: `services/*/pyproject.toml`, a `packages/*/package.json`
     workspace, ...): propose one module per project, listed with their
     paths, and ask "Add these modules? (yes/no)"; once confirmed,
     `specworks module add <path>` for each. Run stages 1-2 in each module
     from its folder.

2. **Find the project's commands**

   Read, without running anything yet: `pyproject.toml`, `package.json`
   scripts, `Makefile`, `Cargo.toml`, `go.mod`, `CMakeLists.txt`, `tox.ini`,
   `noxfile.py`, the CI workflows (`.github/workflows/*.yml`, `.gitlab-ci.yml`)
   and the README's development section. CI is the best evidence: it shows
   the commands the project really runs.

   Propose `test`, and `lint` / `typecheck` / `build` when the project has
   them, in a short table with where each one came from, and ask "Use these
   commands? (yes/no)" (on no, apply the user's edits). Once confirmed,
   write each one with `specworks config set commands.<key> "<command>"`
   (in the module's folder), then run each one:
   ```bash
   specworks run test
   specworks run lint
   ```
   A failing command is the project's starting state, not something to fix
   here: report it, and tell the user that the review gate and `validate` need
   `commands.test` to pass.

3. **Write the context**

   From the README, `CLAUDE.md` / `AGENTS.md` / `.github/copilot-instructions.md`,
   the contributing guide and the dependencies: a few lines on what the
   project is, its stack, and the conventions a change must follow (style,
   error handling, layering, what not to touch). Show it and ask "Write this
   context? (yes/no)"; apply corrections, and write it with `specworks config set context --file -` (the text on standard input).
   Keep it short: it is read before every phase. Point to those files rather than copying them.

4. **Choose the files to scan for tags** (only when needed)

   Empty `test_globs` / `source_globs` scan every file outside the workflow
   folder. Set them when that would pick up generated code, vendored code or
   fixtures (`vendor/`, `dist/`, `node_modules/`, snapshot files):
   `test_globs: ["tests/**/*.py"]`, `source_globs: ["src/**"]`.

---

## Stage 2: Map the capabilities

5. **Propose capabilities**

   A capability is a durable behaviour of the system that owns a code folder
   (`user-auth` → `src/auth`); its living docs go to `<path>/<docs_dir>/`.
   Read the layout, the entry points (routes, CLI commands, public modules)
   and the tests' folder structure, and propose a table:

   ```
   Capability    Path            Prefix    Description
   user-auth     src/auth        AUTH      Login, sessions and password reset
   invoices      src/billing     INVOICES  Invoice creation, numbering and PDF export
   ```

   - Group by behaviour the user would recognise, not by technical layer: no
     `utils`, `models` or `helpers` capability.
   - Prefer a few broad capabilities to many small ones; one can be split
     later.
   - Each capability needs its own prefix; keep them short and readable.
   - Code that is pure plumbing (build scripts, generated code) needs no
     capability.

   Ask "Register these capabilities? (yes/no)" (on no, apply the user's
   edits and ask again). **Stop and wait.**

6. **Register them**

   For every confirmed row:
   ```bash
   specworks capability add <name> --path <path> [--prefix <P>] [--description "<one line>"]
   ```
   Then check the result:
   ```bash
   specworks spec list
   ```

   Then write the first architecture of the top level (and of each module),
   from the code you mapped: what you read, not what you guess. The baselines'
   closes keep it current.
**The architecture**: the top level and every module have one architecture,
`<docsPath>/architecture.md` (`docsPath` of the module in `specworks context --json`),
with one block diagram,
`<docsPath>/diagrams/architecture-blocks.d2`,
rendered with `specworks diagrams --dir "<docsPath>"`. It is the picture of the
whole module that people and the phases read first; the list of capabilities,
with their paths, stays in `specworks context`. Its sections:
```markdown
# Architecture: <project or module>

## Overview
<what the system is for and how it is put together, in a few lines>

## Capabilities and how they interact
<one line per capability: what it uses from or gives to the others; each
module is one block, linking to its own `docs/architecture.md`>
<the block diagram `diagrams/architecture-blocks.d2`, embedded>

## Architectural decisions
<each decision that spans capabilities: what, why, and the change that made it `(<change>)`>

## Glossary
<each term with one meaning, under one name>
```
Keep it to about 150 lines: merge or drop entries rather than grow it.
At every close, check it against the change.
Update it when the change adds or removes a capability, changes what flows between capabilities, adds a decision that spans capabilities, or adds a term; otherwise leave it as it is.
When it is missing, write it now, before `specworks close`.

7. **Report and stop**

   Summarize: the config file, the commands and whether each passes, the
   context written, the modules and the capabilities. Then:

   "specworks is set up. Next, each capability gets its living spec, one
   at a time: run `/specworks-baseline <first capability>`, then
   `/specworks-done baseline-<first capability>`, and so on for the
   others (in the order of the table). A baseline records the behaviour the
   capability already has, so later changes can MODIFY its requirements
   instead of only ADDING them. Each suspected bug a baseline finds becomes
   a `fix-<name>` change; once every capability is baselined, fix them one
   by one with `/specworks-refine`, `/specworks-specify`, `/specworks-build`
   and `/specworks-done`."

   Then offer:
   ```
   1. /specworks-baseline <first capability> (recommended): the first row of the table
   2. Stop here
   ```

   **End here.** The baselines are `/specworks-baseline`, one capability
   per run.

---

## Guardrails

- Stop after stage 2: a baseline is `/specworks-baseline`, never part of
  adopt.
- Never change behaviour while adopting: no refactors, no bug fixes, no
  renames. A failing command or a bug is reported, not fixed.
- The user confirms the commands and the capability table before they are
  written into the project.
- Capability names and prefixes are checked with the CLI (`spec list`),
  never assumed.
- Never edit the living docs (`<path>/<docs_dir>/`) by hand: `close` writes
  them. The first architecture (step 6) is the one exception; after it, close
  keeps it.
````

</details>
