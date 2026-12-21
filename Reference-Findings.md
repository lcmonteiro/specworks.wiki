# Review findings and build cycles

## A finding

Three **check artifacts** hold findings, in one format:

| File | IDs | Written by | Open findings block |
|---|---|---|---|
| `review.md` | `R<n>` | [/specworks-review](Skills-Review) | the review and validate gates |
| `validation.md` | `V<n>` | [/specworks-validate](Skills-Validate) | the validate gate |
| `inspection.md` | `I<n>` | [/specworks-inspect](Skills-Inspect) | nothing |

The step that found a finding is the one that ticks it. A finding is a checkbox with an ID and a type in bold; the
indented lines under it belong to it:

```markdown
- [ ] R2 **design-gap** `reset()` returns None; callers need the token (REQ-AUTH-003)
  - **Decision**: back to design: return `ResetToken` from `ResetService.request_reset`
```

- `- [ ]` open, `- [x]` resolved. `*`, `+`, `1.` and `1)` bullets, and a bold
  `**R1**`, are read too.
- Any other checkbox, at the top level or indented with no finding above it,
  is reported, never skipped (`line 7: '...' is not a finding; write it as
  '- [ ] R<n> **<type>** ...'`): a finding the parser could not see would let
  the review gate pass with it open. An indented checkbox under a finding is a
  sub-step of that finding.
- HTML comments and code fences are ignored (a finding in a fence is an
  example).

The skills write findings with [`specworks finding`](CLI-Workflow#specworks-finding),
never by editing the file: `finding add` (an open finding with the next free
ID and its **Proposal**), `finding decide` (its **Decision**), `finding done`
(a `done in <step>:` line) and `finding close` (ticks it, `confirmed in
<review|validate|inspect>: ...`). Each prints the finding as `cycle` reads it.

## Types

| Type | Means | Step that resolves it |
|---|---|---|
| `spec-gap` | behaviour no requirement describes, or a requirement that is wrong | specify (stops a build) |
| `design-gap` | the code differs from Interfaces/Decisions, or implementing proved them wrong | design |
| `test-gap` | a test does not really check its criterion | test (half of implement) |
| `code-gap` | the code misses part of a requirement | code (half of implement) |
| `tag` | a tag missing, misplaced or to a wrong ID | code |
| `quality` | security, data loss, error handling, an obvious bug | code |
| `question` | a doubt a reviewer left, to answer | review |

The type is the first bold word of the finding that is one of these (any
case). An open finding with another type and no `back to` is an error:

```text
R1: type 'style' is not one of spec-gap, design-gap, test-gap, code-gap, tag, quality, question; name one, or add a Decision 'back to <specify|design|implement|test|code>: ...'
```

## Decisions

`back to <specify|design|implement|test|code|review>: <proposal>`
: sends the finding to that step, overriding its type. It stays open.
  `implement` means both halves.

`back to design only: <proposal>`
: sends the finding to design, for a fix that touches only `design.md` and
  needs no test or code change. Once design writes `done in design:`, the
  finding goes to review, not to implement, so the cycle skips both halves.
  `only` is accepted for design alone: any other `back to <step> only:` is
  refused.

`done in <specify|design|implement|test|code|review>: <what changed>`
: written by `specworks finding done --in <step>`: that step carried out its part; the finding now needs the step **after** it
  (`done in specify` → design, `done in design` → implement, `done in
  implement`, `test` or `code` → review, `done in review` → the step that found
  it: validate for `V<n>`, inspect for `I<n>`). It stays open until that step
  confirms it.

`accepted: <reason>`
: closes the finding without a change; only with your explicit agreement. A
  convention: what closes a finding is the ticked box, the CLI does not read
  the word.

code fixed / spec updated / design updated
: the fix was made in review; the box is ticked.

`confirmed in <review|validate|inspect>: <what>`
: written by `specworks finding close`, when the step that found it checks a `done in` and
  ticks the box.

`**Suggestion**:`
: a proposed text or diff in an indented code fence (`finding add --suggestion
  <file> --lang diff`). It routes nothing.

**Where a form counts.** A `back to <step>:`, `back to design only:` or
`done in <step>:` routes the finding only where it starts a line's text: after
the line's indentation, an optional bullet and an optional bold label such as
`**Decision**:` or `**Proposal**:`. The same words later on a line, or on the
finding's own line (`- [ ] R<n> ...`), are only text, so a finding that quotes
a form is routed by its type or by the form its Proposal starts with:

```markdown
- [ ] R2 **test-gap** the walkthrough still says "back to design:" (REQ-FLOW-010)
  - **Proposal**: back to test: update the walkthrough text
```

R2 goes to test: the quoted `back to design:` sits mid-line.

## Where the next cycle starts

`specworks cycle` takes the earliest step any open finding needs, and runs
every later step up to review. `test` and `code` are the two halves of
implement and run in parallel:

| Steps the open findings need | Next cycle |
|---|---|
| code only | code → review |
| test only | test → review |
| test and code, or `implement` | test \| code → review |
| design | design → test \| code → review |
| design only (every design finding is `back to design only:`) | design → review |
| design only, plus code (or test) findings | design → code (or test) → review |
| review (a step already did its part with `done in`) | review |
| specify | none: `handOver: /specworks-specify`; the build stops |
| validate or inspect only (`done in review:`) | none: they wait for that step to confirm them |
| none (no open finding) | the build is done: next is `/specworks-validate` |

With no `review.md` yet, `cycle` says so (`not reviewed yet: no review.md`).
Its JSON holds `reviewed`, `open` (each with `id`, `type`, `text`, `phase`,
`doneIn`), `startAt`, `phases`, `handOver` and `next` (the phase the change goes
to).

Examples of every case, with real output: [6. review](Tutorial-Review).

## Changed files without tags

Under `## Changed files without tags`, every file `specworks review` lists in
`untracedSource` or `untracedTests` must appear as a whole path, with why it
needs no tag (config, refactor, helper of REQ-...) or the finding that covers
it:

```markdown
## Changed files without tags

- `src/shortlink/errors.py`: error types only, used by the tagged `shorten` (REQ-LINK-001) and `resolve` (REQ-LINK-002); no behaviour of their own.
```
