# Getting started

## Install

```console
$ uv tool install git+https://github.com/lcmonteiro/specworks
$ specworks version
1.0.0
```

The install includes [D2](https://d2lang.com) for diagrams, through the
[`pyd2`](https://github.com/lcmonteiro/pyd2) dependency pinned to one commit:
installing builds it for your platform (Linux, macOS and Windows on x86-64 and
ARM64), downloads the official D2 release it pins and checks its SHA-256. The
archive is cached, so reinstalling does not download it again, and every
machine renders identical SVGs. Set `SPECWORKS_D2` to use another `d2`.

To upgrade, run `uv tool upgrade specworks`, then `specworks update` in each
project to refresh its installed skills (`specworks context` says `skills out
of date: run specworks update` when they are behind).

## Set up a project

Setting up takes two steps: `specworks init` installs the config and the
agent skills, then a skill sets the project up with you:

| Your repository | Run in your agent | What it does |
|---|---|---|
| empty, no code yet (greenfield) | **`/specworks-start`** | asks what the project is, recommends its tooling, proposes its structure (one project or several modules, each with `.specworks/`, `docs/`, `src/` and `tests/`) as a tree and, once you approve it, creates it, with the commands, the context and the first `docs/architecture.md` |
| already has code (brownfield) | **`/specworks-adopt`** | finds the test and lint commands from the build files and CI, writes a short `context`, maps the code to **capabilities** with you and writes the first `docs/architecture.md`; then `/specworks-baseline` records what each capability already does |

Neither skill writes source code: start creates the configs, the docs and
empty `src/` and `tests/` folders (your first change proposes the capabilities), and adopt changes no behaviour. Both run after
`specworks init`, the step that installs them.

### 1. Install the config and the skills

In the project's root folder, which must be a git repository (`git init`
if it is not: specworks keeps each change on its own branch):

```console
$ specworks init --tools claude
created .specworks/config.yml
ready   .specworks/changes/active/
saved   tools: [claude] in .specworks/config.yml
tools   Claude Code
skill   .claude/skills/specworks-adopt/SKILL.md
skill   .claude/skills/specworks-build/SKILL.md
...
```

- The config is always `.specworks/config.yml` and the workflow folder
  `.specworks/`.
- `--tools` chooses the AI tools: `claude`, `copilot`, `all`, or `auto` (the
  tools the project already uses, all of them when none is found). The choice
  is saved as `tools:` in the config and reused by `skills` and `update`.
  Without `--tools`, `init` asks in a terminal and uses `auto` otherwise. The
  skills go to the fewest folders the tools read: `.claude/skills/` for
  Claude Code or both, `.github/skills/` for Copilot alone.

### 2. Set the project up with a skill

**New repository, no code yet:** run **`/specworks-start`**
([/specworks-start](Skills-Start)). It stops at a tree of the proposed
structure and creates nothing before you approve it. Then your first change
starts with `/specworks-refine`, usually the one that sets up the stack.

**Existing code:** run **`/specworks-adopt`** ([/specworks-adopt](Skills-Adopt)).
It changes no behaviour. Then, one capability at a time,
`/specworks-baseline <capability>` records what it already does as its living
spec ([/specworks-baseline](Skills-Baseline)), and `/specworks-done` closes it.

Not sure which one applies, or what to do next? Run **`/specworks-pilot`**:
it reads the project through the CLI, says where it stands and which skill
comes next, runs that skill once you pick it, then recommends the next one,
and answers questions; it writes nothing itself
([/specworks-pilot](Skills-Pilot)).

**Or do it by hand:** set `commands` and `context` with `specworks config set`
([Configuration: `.specworks/config.yml`](Reference-Configuration)), then register each capability:

```console
$ specworks config set commands.test "python -m pytest -q"
set commands.test in .specworks/config.yml
$ specworks capability add links --path src/shortlink --prefix LINK --description "Create short codes for URLs and resolve them"
registered links -> src/shortlink (REQ-LINK-)
$ specworks run test
.                                                                        [100%]
1 passed in 0.00s
```

## Your first change

In the agent, one skill per phase. Each one ends by suggesting the next:

| You type | The agent | Ends with |
|---|---|---|
| `/specworks-refine let users shorten URLs` | explores the problem with you, compares options | `refinement.md` |
| `/specworks-specify` | writes the proposal, requirements (`REQ-…`) and acceptance criteria (`AC-…`), design notes, tasks; asks you to confirm the requirements | `gate specify` passed |
| `/specworks-build` | design (API as stubs, agreed with you) → implement, its two halves in parallel: test (failing `@ac` tests) and code (`@req` code, tests green) → review (drift between code, spec and design), in cycles | a clean review |
| `/specworks-validate` | the final PASS/FAIL check, recorded in `validation.md` | PASS |
| `/specworks-close` | merges the requirements into the living spec next to the code, archives the change | phase `done` |

Or `/specworks-done`, which runs `/specworks-validate` and, only on PASS, `/specworks-close`.

Once a change is refined, [`/specworks-autopilot`](Skills-Autopilot) can run
specify, build and validate unattended; it stops before close with the hard
decisions for you to check. Two skills sit beside the flow:
[`/specworks-inspect`](Skills-Inspect) walks you through a change, open or
closed, and [`/specworks-reopen`](Skills-Reopen) brings a closed one back.

You can also run the build phases one by one: `/specworks-design`,
`/specworks-test` and `/specworks-code` (the two halves of implement),
`/specworks-review`.

> [!TIP]
> Every skill drives the same CLI you can run yourself. `specworks status
> --change <name>` shows where a change is; `specworks gate <phase> --change
> <name>` tells you what is missing to finish a phase.

## Where to go next

- [Walkthrough: one change, start to finish](Walkthrough): a five-minute tour of one change.
- [Concepts](Concepts): how the pieces fit together.
- [Tutorial: an example project, phase by phase](Tutorial): every phase in depth, on an example project, with the
  real output of every command.
