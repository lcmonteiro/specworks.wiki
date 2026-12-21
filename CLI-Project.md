# Project and workspace

## `specworks version`

Print the specworks version.

```text
specworks version
```

```console
$ specworks version
1.0.0
```

`version`, `init`, `skills` and `update` print text only: they have no `--json`.

## `specworks init`

Create `.specworks/config.yml` and `.specworks/changes/active/` and `archive/`, link to a parent project, and install
the agent skills. The folder must be inside a git repository (`git init` first):
`init` stops before writing anything when it is not (``error: <path> is not
inside a git repository: run `git init` first``), or when git cannot be run.

```text
specworks init [PATH] [--name NAME] [--diagram-theme THEME]
               [--no-link] [--tools auto|all|claude,copilot] [--no-skills]
```

| Option | Default | Meaning |
|---|---|---|
| `PATH` | `.` | project (or module) root |
| `--name` | folder name | module name when linking to a parent project |
| `--diagram-theme` | `neutral-default` | diagram theme for the workspace, by name or number (`specworks diagrams --themes`) |
| `--no-link` | | do not register as a module of a parent specworks project |
| `--tools` | the saved choice, else `auto` | AI tools to install skills for: `auto` (detected; all if none), `all`, or a list of `claude`, `copilot`; saved in the config as `tools:` |
| `--no-skills` | | do not install agent skills |

Run under an existing project, `init` creates a module and links it to its
parent (unless `--no-link`); the module is named after its folder, or
`parent/child` when nested. Inside a project it refuses a folder that already
holds a module. The skills are installed once, at
the workspace root, and shared by the modules.

**Where the skills go.** Each tool declares the folders it reads, and the skills
go to the fewest folders that cover the chosen tools: Claude Code reads
`.claude/skills/`, and GitHub Copilot reads `.github/skills/` (preferred),
`.claude/skills/` and `.agents/skills/`. So `claude`, or `claude,copilot`
(`all`), installs into `.claude/skills/` only, and `copilot` alone into
`.github/skills/`. specworks no longer writes Copilot prompt files
(`.github/prompts/*.prompt.md`): the skills are the slash commands. Stale
`specworks-` prompt files and skills in a folder no chosen tool needs are
removed, and your own files are never touched.

**The saved choice.** The tools installed are saved as `tools:` in the
top-level config (a module that sets it is refused), and `init`, `skills` and
`update` use the saved choice when `--tools` is not given. `init` in a terminal
with no saved choice asks which tools the project uses, offering the detected
ones as the default; without a terminal it uses `auto`. A `--diagram-theme` that cannot
be applied (for a module, the theme is the workspace's) prints a note.

```console
$ specworks init --tools claude
created .specworks/config.yml
ready   .specworks/changes/active/
saved   tools: [claude] in .specworks/config.yml
tools   Claude Code
skill   .claude/skills/specworks-adopt/SKILL.md
skill   .claude/skills/specworks-autopilot/SKILL.md
skill   .claude/skills/specworks-baseline/SKILL.md
skill   .claude/skills/specworks-build/SKILL.md
skill   .claude/skills/specworks-close/SKILL.md
skill   .claude/skills/specworks-code/SKILL.md
skill   .claude/skills/specworks-design/SKILL.md
skill   .claude/skills/specworks-done/SKILL.md
skill   .claude/skills/specworks-inspect/SKILL.md
skill   .claude/skills/specworks-pilot/SKILL.md
skill   .claude/skills/specworks-refine/SKILL.md
skill   .claude/skills/specworks-reopen/SKILL.md
skill   .claude/skills/specworks-review/SKILL.md
skill   .claude/skills/specworks-specify/SKILL.md
skill   .claude/skills/specworks-start/SKILL.md
skill   .claude/skills/specworks-test/SKILL.md
skill   .claude/skills/specworks-validate/SKILL.md
```

**Used by**: [/specworks-adopt](Skills-Adopt) (stage 1), with your go-ahead. Other skills
never run it on their own: on `"root": null` they stop and ask.

## `specworks skills`

Install or refresh the agent skills, e.g. after upgrading specworks, and
change the tools with `--tools` (saved in the config; the skills of a tool you
drop are removed). Shared text (`<!-- specworks:include ... -->`, with its
parameters) is filled in at install time.

```text
specworks skills [--tools auto|all|claude,copilot]
```

```console
$ specworks skills --tools claude,copilot
saved   tools: [claude, copilot] in .specworks/config.yml
tools   Claude Code, GitHub Copilot
skill   .claude/skills/specworks-adopt/SKILL.md
...
skill   .claude/skills/specworks-validate/SKILL.md
```

## `specworks update`

Bring the installed skills up to date after upgrading specworks
(`uv tool upgrade specworks`). It keeps the tools saved in the config (else
those with skills installed, else `auto`), rewrites only the skill files that differ, and removes
skills specworks no longer ships. Run from a module, it updates the workspace
root's skills. [`context`](#specworks-context) warns when they are out of date.

```text
specworks update [--tools auto|all|claude,copilot]
```

```console
$ specworks update
tools   Claude Code
updated .claude/skills/specworks-design/SKILL.md
removed .claude/skills/specworks-propose
$ specworks update
tools   Claude Code
skills up to date
```

## `specworks context`

The inherited context, every capability of the workspace, the modules and the
changes in flight. The first command of every skill.

```text
specworks context [--json] [--all]
```

| Option | Meaning |
|---|---|
| `--all` | changes of every module, not only the current one |

**Text**

```console
$ specworks context --all
root:    /work/shortlink
module:  (top)
modules:
  (top)                    .  *
capabilities:
  links                    src/shortlink
  qr                       src/shortlink/qr
changes:
  add-qr-codes             design
skills:  current
telemetry: off (https://cloud.langfuse.com)
```

When an installed skill differs from the one this version ships, the last
lines are `skills:  outdated (1 files)` and
`skills out of date: run specworks update`.

**JSON**

```json
{
  "root": "/work/shortlink",
  "module": "(top)",
  "dir": ".specworks",
  "changesDir": ".specworks/changes/active",
  "context": "Python 3.12 library, standard library only. Public API lives in src/shortlink/.\nErrors are raised as subclasses of shortlink.errors.ShortlinkError.",
  "contextChain": [
    { "module": "(top)", "context": "Python 3.12 library, standard library only. ..." }
  ],
  "commands": {
    "test": "python -m pytest -q -p no:cacheprovider -o pythonpath=src tests",
    "lint": "ruff check src tests"
  },
  "modules": [
    { "name": "(top)", "path": ".", "dir": ".specworks", "changesDir": ".specworks/changes/active", "docsPath": "docs", "hasArchitecture": true, "current": true }
  ],
  "missingModules": [],
  "capabilities": [
    {
      "name": "links",
      "module": "(top)",
      "path": "src/shortlink",
      "description": "Create short codes for URLs and resolve them",
      "docsPath": "src/shortlink/docs",
      "testsPath": "tests/links",
      "hasSpec": false,
      "prefix": "LINK",
      "deltaPath": "specs/links/spec.md"
    }
  ],
  "changes": [],
  "inspected": [],
  "skills": { "state": "current", "files": [] },
  "telemetry": { "state": "off", "host": "https://cloud.langfuse.com" }
}
```

| Field | Meaning |
|---|---|
| `root` | the workspace root; `null` when no config is found (not set up) |
| `module`, `dir`, `changesDir` | the current module, its workflow folder (`.specworks`) and where its in-flight changes live |
| `context`, `contextChain` | constraints merged top level → current module, and each one's own |
| `commands` | the project commands (`test`, `lint`, ...), a module's overriding the top level's |
| `modules`, `missingModules` | every module, with its docs folder (`docsPath`) and whether it holds `architecture.md` (`hasArchitecture`); modules listed by a parent but not checked out |
| `capabilities` | every capability of the workspace: code `path`, `docsPath`, `testsPath` (its test folder, whether or not it exists), `hasSpec`, `prefix`, `deltaPath` |
| `changes` | active changes (all modules with `--all`) |
| `inspected` | closed changes with open [inspection](Skills-Inspect) notes (all modules with `--all`), each with `inspection.author` / `inspection.reviewer`; the text output names the skill each one waits for |
| `telemetry` | `state` (`on`, `keys missing` or `off`) and `host`; never a key |
| `skills` | the installed skills: `state` is `current`, `outdated` or `none`; `files` lists each one that differs, with the `reason` (`changed`, ...) |

**Used by**: every skill, first step ([0. Set up the project](Tutorial-Setup)).

## `specworks config set`

Set a command, the context, the branch setting, telemetry or a phase's model in
a config, keeping its comments.

```text
specworks config set KEY [VALUE] [--file PATH|-] [--module NAME] [--json]
```

| Argument / option | Meaning |
|---|---|
| `KEY` | `commands.test`, `commands.test_scoped`, `commands.lint`, `commands.typecheck`, `commands.build`, `commands.format`, `context`, `branch_per_change`, `telemetry.langfuse`, `telemetry.host`, or `models.<default\|phase>` |
| `VALUE` | the new value; an empty value (`""`) clears the key. `branch_per_change` and `telemetry.langfuse` take `true` or `false` |
| `--file PATH` | read the value from a file instead (`-` for standard input), e.g. for a multi-line `context` |
| `--module NAME` | set it in that module's config instead of the current one |

`branch_per_change`, `telemetry.*` and `models.*` always go to the top-level
config, even from inside a module. `harness.model` is refused: set
`models.default` instead. The file is
rewritten in place with its comments kept, reloaded to check it, and restored
as it was when the result is not valid. An unknown key, a value that is neither
`true` nor `false` for `branch_per_change`, or no value at all is an error
(exit 1) and changes nothing.

```console
$ specworks config set commands.test "uv run pytest"
set commands.test in .specworks/config.yml
$ printf 'Python 3.12 service.\nUse uv.\n' | specworks config set context --file -
set context in .specworks/config.yml
$ specworks config set branch_per_change false
set branch_per_change in .specworks/config.yml
$ specworks config set commands.lint "uv run ruff check ." --json
{
  "key": "commands.lint",
  "value": "uv run ruff check .",
  "config": ".specworks/config.yml",
  "module": "(top)"
}
$ specworks config set models.review sonnet
set models.review in .specworks/config.yml
$ specworks config set harness.model x
error: harness.model can no longer be set: set models.default instead (specworks config set models.default <model>)
$ specworks config set commands.test_scoped "uv run pytest"
error: 'commands.test_scoped' must hold {paths}, where the test folders go (e.g. uv run pytest {paths})
$ specworks config set commands.test_scoped "uv run pytest {paths}"
set commands.test_scoped in .specworks/config.yml
```

**Used by**: [/specworks-adopt](Skills-Adopt) and [/specworks-start](Skills-Start),
to write the commands and the context.

## `specworks module add` / `module list`

Link a folder as a module of the current project (creating its config if
needed), and list the modules.

```text
specworks module add PATH [--name NAME] [--json]
specworks module list [--json]
```

```console
$ specworks module add services/analytics
linked  services/analytics as module 'analytics'
$ specworks module list
(top)                    .  *
analytics                services/analytics
```

The parent's config gets:

```yaml
modules:
  analytics: services/analytics
```

`module add` refuses a folder outside the project, a folder whose config has
another name than the project's, and a folder around a module that exists.

```console
$ specworks module add /tmp/outside
error: /tmp/outside must be a folder inside /work/shortlink
```

From inside the module, `context` shows it as current and inherits the
parent's context and commands; its changes are named `analytics:<name>`:

```console
$ specworks new track-clicks --module analytics --json
{
  "name": "track-clicks",
  "ref": "analytics:track-clicks",
  "module": "analytics",
  "path": "services/analytics/.specworks/changes/active/track-clicks",
  "phase": "refine",
  "created": "2026-10-17T21:01:04",
  "skipSpecs": false
}
$ specworks list --all
add-qr-codes                     design
analytics:track-clicks           refine
```
