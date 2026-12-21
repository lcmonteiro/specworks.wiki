# Configuration: `.specworks/config.yml`

The config is always `.specworks/config.yml`, and `.specworks/` is the workflow
folder (`changes/active/` and `changes/archive/`); every module has the same
layout. Unknown keys are an error, so a typo never passes silently. The old
`dir:` key is an error too: the folder is not configurable.

The example below is a snapshot of the tutorial project's config from before
this layout; its header comment still describes the old file name.

[`The tutorial project's config`](https://github.com/lcmonteiro/specworks/blob/ff448b4ff478fc4763d2269e7f9a3ff88c376a52/examples/shortlink/spec.yml):

<!-- include: examples/shortlink/spec.yml -->
```yaml
specworks: 1
# specworks configuration. The file name sets the workflow folder:
# spec.yml -> spec/changes/active/ (in-flight changes) and spec/changes/archive/.
# Modules (sub-projects) use the same file and folder name as the top level.
#
# context: free text the agent reads before every phase (stack, conventions,
# constraints). Keep it short; it is guidance, not documentation.
context: |
  Python 3.12 library, standard library only. Public API lives in src/shortlink/.
  Errors are raised as subclasses of shortlink.errors.ShortlinkError.

# Name of the folder, inside each capability's code path, that holds its
# living docs (spec.md, requirements.md, design.md, architecture.md).
docs_dir: docs

# Capabilities: durable behaviours of the system and the code folder that owns
# each one. `close` writes the capability's living docs into <path>/<docs_dir>/.
# Requirement IDs are REQ-<prefix>-NNN; the prefix defaults to the capability
# name in upper case (with the module name in front inside a module).
# capabilities:
#   user-auth:
#     path: src/auth
#     description: Login, sessions and password reset
#     prefix: AUTH          # optional: REQ-AUTH-001 instead of REQ-USER-AUTH-001
capabilities:
  links:
    path: src/shortlink
    description: "Create short codes for URLs and resolve them"
    prefix: LINK

# Modules: sub-projects with their own config (same file name as this one),
# like git submodules. Each one is a complete project (own context,
# capabilities and changes) linked to this one. Add them with `specworks module add <path>`.
# modules:
#   billing: services/billing
modules: {}

# Globs used by `specworks trace` to find tests and source files, relative to
# this file's folder; they apply to this project's files, not to its modules'.
# Empty means "scan everything that is not in the workflow folder", except
# documentation (.md, .rst, .txt, ...): a tag quoted in a doc is not code or a test.
# In a glob * and ? stay within one folder and ** spans any number of folders,
# e.g. test_globs: ["tests/**/*.py"] or source_globs: ["src/**"].
test_globs: []
source_globs: []

# Commands the skills run, in this project's own tooling (any language).
# A module's commands override the top level's, key by key.
#   test: uv run pytest            # or: npm test, go test ./..., cargo test, ctest
#   lint: uv run ruff check .
commands:
  test: python -m pytest -q -p no:cacheprovider -o pythonpath=src tests
  lint: ruff check src tests

# Design diagrams are written in D2 (https://d2lang.com) and rendered to SVG
# by `specworks diagrams`. Only the top-level settings are used, so every
# diagram in the workspace shares one look (modules ignore theirs).
# Themes by name or number - `specworks diagrams --themes` lists them, e.g.
# neutral-default, neutral-grey, cool-classics, colorblind-clear, c4, origami;
# dark mode: dark-mauve, dark-flagship-terrastruct, or none (same as theme).
diagrams:
  theme: neutral-default
  dark_theme: dark-mauve
  layout: elk           # elk or dagre
  sketch: false         # true for a hand-drawn look
```

## Keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `specworks` | `1` | (required) | marks the file as a specworks config, version 1 |
| `context` | text | empty | what the agent reads before every phase: stack, conventions, constraints. Short guidance, not documentation. A module's context is added after its parents' |
| `docs_dir` | path | `docs` | folder, inside each capability's code path, holding its living docs; also the project's (or module's) own docs folder, `<root>/<docs_dir>/`, with `architecture.md` |
| `tests_dir` | path | `tests` | folder, inside the project's (or module's) folder, holding one test folder per capability: `<tests_dir>/<capability>/` |
| `capabilities` | mapping | `{}` | `name: {path, prefix?, description?, tests?}` |
| `modules` | mapping | `{}` | `name: folder` of linked sub-projects (`specworks module add`) |
| `test_globs` | list | `[]` | files scanned for `@ac` tags and treated as tests, relative to the config's folder |
| `source_globs` | list | `[]` | files scanned for `@req` tags |
| `commands` | mapping | `{}` | the project's commands: `test`, `test_scoped`, `lint`, `typecheck`, `build`, `format` |
| `diagrams` | mapping | see below | D2 rendering settings (only the top level's are used) |
| `branch_per_change` | `true` / `false` | `true` | whether `specworks new` creates a branch for each change; top level only |
| `tools` | list | (absent) | the AI tools the skills are installed for, `claude` and/or `copilot`; top level only, written by `init` and `skills` |
| `models` | mapping | see below | the model each phase runs on; top level only |
| `telemetry` | mapping | (absent: off) | sending the commands' events to Langfuse; top level only |
| `harness` | mapping | (absent) | deprecated: its only key, `model`, is replaced by `models.default` |

Most keys can be set with [`specworks config set`](CLI-Project#specworks-config-set)
(`commands.<key>`, `context`, `branch_per_change`, `telemetry.<key>`,
`models.<key>`), which keeps the file's
comments; the others are edited by hand or by the command that owns them
(`capability add`, `module add`, `skills --tools`).

### `capabilities`

```yaml
capabilities:
  links:
    path: src/shortlink          # code folder that owns it (required)
    prefix: LINK                 # REQ-LINK-NNN; default: the name in upper case
    description: Create short codes for URLs and resolve them
    tests: tests/links           # its test folder; default: <tests_dir>/links
```

`tests` (and `tests_dir`) must be relative folders inside the project. The
review gate runs only the test folders of the capabilities a change touches
(with `commands.test_scoped`); `specworks context` shows each capability's
`testsPath`, whether or not it exists. Tag scanning still uses `test_globs`.

Inside a module, the default prefix has the module name in front. Two
capabilities with the same prefix are a config error. Add them with
[specworks capability add](CLI-Specs#specworks-capability-add).

### `commands`

```yaml
commands:
  test: uv run pytest          # npm test, go test ./..., cargo test, ctest ...
  lint: uv run ruff check .
  typecheck: uv run mypy
  build: uv build
  test_scoped: uv run pytest {paths}
```

Run in the module's folder, by `specworks run <key>` and by the gates:

| Command | Run by |
|---|---|
| `test` | the review gate when `test_scoped` cannot be used, validate (always the full suite) |
| `test_scoped` | the review gate only, with `{paths}` replaced by the quoted test folders of the capabilities the change touched |
| `build`, `typecheck` | the design gate and the code gate, when set; validate (`typecheck`) |
| `lint` | the code gate when set; validate |

`test_scoped` must hold `{paths}`: without it the config is refused
(`'commands.test_scoped' must hold {paths}, where the test folders go (e.g. uv
run pytest {paths})`). `specworks run test_scoped` is refused: only the review
gate knows the folders. A module's entries override the top level's, key by
key.

### `branch_per_change`

```yaml
branch_per_change: false
```

`true` (the default) makes [`specworks new`](CLI-Changes#specworks-new) create
and switch to a branch named after the change. Set it to `false` to stay on the
current branch, e.g. when the branch is chosen for you; `new --branch` and
`new --no-branch` override it for one change. It is a top-level key: a module
that sets it is refused. The default config carries it commented out.

### `tools`

```yaml
tools: [claude, copilot]
```

The AI tools whose skills specworks installs. Each tool declares the folders it
reads, and the skills go to the fewest folders that cover the chosen tools:
`claude` reads `.claude/skills/`; `copilot` prefers `.github/skills/` and also
reads `.claude/skills/` and `.agents/skills/`, so `[claude, copilot]` installs
into `.claude/skills/` only. `specworks init`, `skills` and `update` write it
(`--tools auto|all|claude,copilot`) and use it when `--tools` is not given. It
is a top-level key: a module that sets it is refused. See
[`specworks init`](CLI-Project#specworks-init).

### `models`

```yaml
models:
  default: opus
  test: sonnet
  code: sonnet
```

The model each phase runs on; `specworks init` writes the block above. A key is
`default` or a skill's name without `specworks-` (`refine`, `test`, `code`,
`review`, ...); any other key, or an empty model, is refused. A phase's model is
the first of:

1. `models.<phase>`
2. `models.default`
3. `SPECWORKS_MODEL_MODEL`
4. `harness.model` (deprecated, only when there is no `models:` block)
5. none: the runtime's own (Claude Code's session model, Copilot's default in
   the harness)

It is used where a phase runs in its own agent: the subagents of
[build](Skills-Build), [done](Skills-Done) and [autopilot](Skills-Autopilot), and
the peers of the [harness](CLI-Harness#specworks-harness). `sonnet`, `opus` and
`haiku` are Claude Code aliases; any other value is a model id used as written,
and Claude Code subagents then run on the session's model.
[`specworks model`](CLI-Harness#specworks-model) shows what a phase gets.

### `telemetry`

```yaml
telemetry:
  langfuse: true
  host: https://cloud.langfuse.com   # optional
```

Off by default. With `langfuse: true`, each command that acts on a change appends
one event to the change's git-ignored `events.jsonl`: names, IDs, counts,
durations and results, never code, spec text, reasons or command output.
[`specworks commit`](CLI-Workflow#specworks-commit) sends them to
[Langfuse](https://langfuse.com), and
[`specworks telemetry push`](CLI-Harness#specworks-telemetry-push) what is still
queued. The keys come only from the environment variables below; the plain
`LANGFUSE_*` variables are ignored.

### `test_globs` / `source_globs`

```yaml
test_globs: ["tests/**/*.py"]
source_globs: ["src/**"]
```

Empty means "scan every file outside the workflow folder, except docs", with
test files recognised by folder and name ([IDs, tags and traceability](Concepts-IDs-and-Tags)). In
a glob `*` and `?` stay within one folder and `**` spans any number of folders;
`[..]` and `{..}` are rejected. A single string instead of a list is an error.

### `diagrams`

```yaml
diagrams:
  theme: neutral-default   # by name or number: c4, colorblind-clear, cool-classics, origami, ...
  dark_theme: dark-mauve   # used in dark mode; dark-flagship-terrastruct, or none
  layout: elk              # or dagre
  sketch: false            # true for a hand-drawn look
  pad: 24                  # padding around the diagram, in pixels
```

`specworks diagrams --themes` lists the themes. Changing a setting marks every
SVG outdated until `specworks diagrams` renders it again.

## Environment variables

| Variable | Effect |
|---|---|
| `SPECWORKS_D2` | use this `d2` instead of the one from `pyd2` |
| `SPECWORKS_RUN_CACHE=0` | never reuse a project command's result ([The run cache](Reference-Run-Cache)) |
| `SPECWORKS_MODEL_MODEL` | the model of a phase that `models:` does not name |
| `SPECWORKS_MODEL_API_KEY` | the harness's key; without it, a stored Copilot login is used |
| `SPECWORKS_MODEL_BASE_URL` | the harness's OpenAI-compatible API |
| `SPECWORKS_LANGFUSE_PUBLIC_KEY`, `SPECWORKS_LANGFUSE_SECRET_KEY` | the Langfuse keys; both are needed to send |
| `SPECWORKS_LANGFUSE_HOST` | overrides `telemetry.host` |
