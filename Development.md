# Development

## Set up and check

```console
$ uv sync
$ uv run pytest
$ uv run ruff check src tests     # lint
$ uv run mypy                     # typecheck
$ uv run coverage run -m pytest && uv run coverage report   # branch coverage; CI fails under 95%
$ uv run specworks --help
```

## Edit this documentation

The documentation is this wiki: edit a page in the wiki's web editor, or clone
`https://github.com/lcmonteiro/specworks.wiki.git` and push. The file name is the
page name, and links between pages use it: `[Phases and gates](Concepts-Phases)`.
`_Sidebar.md` is the navigation, `images/` holds the images.

Some pages show a file of the main repository in full: each skill page its
`SKILL.md`, the reference `schema.yaml` and the templates. A skill copy is the
text `read_skill` returns, that is `SKILL.md` with the shared parts of
`skills/_shared/` filled in. Each copy follows a marker naming its source:

    <!-- include: src/specworks/schema.yaml -->
    ```yaml
    ...
    ```

Nothing updates these copies automatically: when you change a skill, the
schema or a template, update the page that shows it. Never edit anything
between a marker and the end of its code fence by hand, and keep the markers.

The tutorial pages embed a frozen snapshot of the shortlink example project.
The repository no longer has an `examples/` folder (specworks is its own
example), so markers that name `examples/shortlink/...` stay as provenance
only and are not refreshed.

Command output in the tutorial and the CLI reference was captured by running
specworks in a temporary project. When a command's output changes, run it
again there and update the page:

```console
$ d=$(mktemp -d) && cd $d && git init -q
$ uv run --project /path/to/specworks specworks init
```

## Code layout

| Package | What it holds |
|---|---|
| `cli/` | the `specworks` command: `app.py` (Typer app and command groups), `output.py` (options, JSON/text output, resolving changes), and one module per area: `project.py`, `changes.py`, `specs.py`, `workflow.py`, `harness.py`, `login.py`, `telemetry.py` |
| `core/` | `config.py`, `config_file.py`, `workspace.py`, `changes.py`, `runner.py`, `models.py` (a phase's model), `events.py` (a change's event log), `git.py`, `files.py`, `validators.py`, `errors.py` (`SpecworksError`, the base of every error the CLI reports) |
| `specs/` | `specfile.py`, `capabilities.py`, `check.py`, `tasks.py`, `trace.py`, `merge.py` |
| `workflow/` | `artifacts.py`, `checks.py` (gates and validate are lists of these checks), `gate.py`, `review.py`, `findings.py` (reading and writing check artifacts), `inspection.py`, `cycle.py`, `merge.py` (`specworks merge`), `validate.py` |
| `tools/` | `diagrams.py` (D2), `skills.py` (reading, rendering and installing the agent skills), `langfuse.py` (sending events) |
| `harness/` | the `specworks harness` chat, needs the `harness` extra: `session.py`, `backend.py`, `workspaces.py`, `confine.py`, `router.py`, `model.py`, `copilot.py`, `logins.py`, and `peers/`, one module per skill |

Each package has a `docs/` folder with its capability's living docs
(`spec.md`, `requirements.md`, `design.md`), written by `specworks close`, not
by hand. `tests/<capability>/` holds each capability's tests, and `tests/` the untagged ones; `helpers.py` and `samples.py` build
the sample projects. `conftest.py` sets `TERM=dumb` for every test, so the CLI
writes plain text and a test that matches its output also passes on CI, where
colour codes would split text such as `--dir`. A change that has no behaviour change (skill text, docs,
tooling) is marked `specworks skip-specs`.

`schema.yaml`, `templates/` and `skills/` are package data next to them. Text
several skills share lives once in `skills/_shared/<name>.md`; a skill marks
its place with `<!-- specworks:include <name> -->`, filled in when the skill is
read. An include can pass parameters, `<!-- specworks:include <name> key=value
key2="two words" -->`, that fill `{{key}}` in the shared text; a `{{key}}` left
unfilled, or a parameter the text does not use, fails filling in. Edit skills only in `src/specworks/skills/`, then run `uv run specworks
skills` to refresh the installed copies (`.claude/skills/`, which Copilot
reads too) and commit them together.

## Updating pyd2 (and D2)

`pyproject.toml` pins `pyd2` to one commit, so `uv sync`, CI and
`uv tool install git+https://github.com/lcmonteiro/specworks` (which does not
read `uv.lock`) all build the same D2. To take a newer one, put its commit in
`pyproject.toml`, then:

```console
$ uv lock
$ uv run pytest      # then commit pyproject.toml and uv.lock
```
