# Models, harness and telemetry

## `specworks model`

Print the model a phase runs on, from the top-level config's
[`models:`](Reference-Configuration#models) block or `SPECWORKS_MODEL_MODEL`.

```text
specworks model PHASE [--json]
```

`PHASE` is `default` or a skill's name without `specworks-`.

```console
$ specworks model review
opus
$ specworks model test --json
{
  "phase": "test",
  "model": "sonnet",
  "source": "models.test",
  "claude": "sonnet"
}
$ specworks model nope
error: unknown phase 'nope'; use one of: default, adopt, autopilot, baseline, build, close, code, design, done, inspect, pilot, refine, reopen, review, specify, start, test, validate
```

| Field | Meaning |
|---|---|
| `model` | the model, or `null` when no setting names one |
| `source` | the setting it came from: `models.<phase>`, `models.default`, `SPECWORKS_MODEL_MODEL` or the deprecated `harness.model` |
| `claude` | the alias to start a Claude Code subagent with (`sonnet`, `opus` or `haiku`), or `null` for any other model |

**Used by**: [/specworks-build](Skills-Build), [/specworks-done](Skills-Done) and
[/specworks-autopilot](Skills-Autopilot), before each phase's subagent.

## `specworks harness`

Open the specworks flow as a chat in the terminal: one agent per skill, each
handing its work to the next. It takes no arguments.

```text
specworks harness
```

It needs the `harness` extra:

```console
$ uv tool install "specworks[harness] @ git+https://github.com/lcmonteiro/specworks"
```

### Set up the model

Use a GitHub Copilot plan, or your own key:

- **Copilot**: run [`specworks login copilot`](#specworks-login) once. The aliases
  that `specworks init` writes under `models:` (`opus`, `sonnet`) are resolved to
  the newest matching model of your plan. With no model named anywhere, Copilot's
  default is used.
- **Your own key**: set `SPECWORKS_MODEL_API_KEY`, and `SPECWORKS_MODEL_BASE_URL`
  for another OpenAI-compatible API. Aliases cannot be resolved here, so replace
  **every** alias under `models:` with a full model id. The key wins over a stored
  login.

Each peer runs on its own phase's model; the router uses `models.default`. A
missing key, a missing model or an alias that cannot be resolved is an error
before the chat opens.

### In the chat

The chat opens empty. Nothing runs until you send a message.

| You type | What happens |
|---|---|
| `@refine let users shorten URLs` | the peer `refine` answers; each peer hands over to the next one |
| a message with no `@<peer>` | a model picks the best-fitting peer; when it cannot, `pilot` answers |
| `/ws` | lists the workspaces and shows their diffs |
| `/merge test` | merges the `test` peer's worktree into the checkout, like [`specworks merge`](CLI-Workflow#specworks-merge), then removes it. Only you can run it |

- A peer moves on by itself when a stop only offers the next step, and asks you
  any other question.
- Every peer works in the main checkout, except `test`, which has its own git
  worktree on the branch `peer/test`.
- A peer's file tools stay inside its workspace. Its shell refuses `git push`,
  does not see the model and Langfuse keys, and stops a command after 600
  seconds.
- The conversation is kept in `chat.jsonl`, git-ignored, in the change's folder.
  A new run starts empty and does not load it.

## `specworks login`

Log in to GitHub Copilot, so the harness needs no key. It also needs the
`harness` extra.

```text
specworks login copilot [--local | --global] [--force] [--ghe-host HOST] [--json]
```

| Option | Meaning |
|---|---|
| `--global` | store the login for every project (the default) |
| `--local` | store it for this project only; the harness prefers it to the global one |
| `--force` | log in again even when the stored login works |
| `--ghe-host` | a GitHub Enterprise host; github.com when omitted |

It prints an address and a one-time code on stderr and waits until you authorise
it in the browser. A stored login that still works is reused. The login is a file
only you can read, in your config folder (`~/.config/specworks/copilot/`, or
`%APPDATA%` on Windows), never inside the project, even with `--local`. No token
is ever printed.

```json
{ "provider": "copilot", "scope": "global", "reused": false }
```

## `specworks telemetry push`

Send a change's queued events to Langfuse, when
[telemetry](Reference-Configuration#telemetry) is on.
[`specworks commit`](CLI-Workflow#specworks-commit) already does this after each
commit; use `push` for what it could not send.

```text
specworks telemetry push --change REF [--json]
```

It takes an active or a closed change, prints how many events were sent and how
many are still queued (`sent`, `queued` and `reason` in the JSON), and exits 1
while some are queued.

```console
$ specworks telemetry push --change tidy
error: telemetry is off: set telemetry.langfuse to true in the top level's config
$ specworks config set telemetry.langfuse true
set telemetry.langfuse in .specworks/config.yml
$ specworks telemetry push --change tidy
error: telemetry keys missing: set SPECWORKS_LANGFUSE_PUBLIC_KEY and SPECWORKS_LANGFUSE_SECRET_KEY
```

`specworks context` shows the state (`on`, `keys missing` or `off`), and
`specworks status --json` the change's trace and session IDs.
