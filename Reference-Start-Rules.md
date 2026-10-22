# What `start` checks

`specworks start <phase>` runs the gates the move depends on, in order, and
moves the change only if they all pass. It stops at the first gate that fails;
the change stays where it was (exit 1).

- **Moving forward**: every phase left behind must pass its gate.
- **Going back or re-entering**: only the gate of the phase just before the
  target.
- Phases without a gate (`refine`) are skipped. `done` cannot be started:
  `specworks close` finishes a change. `test` and `code` cannot be started
  either: they are the halves of `implement`, which the move to `implement`
  enters and the move to `review` checks (its gate is `gate test`, then
  `gate code`).

| From → to | Gates run | Why |
|---|---|---|
| refine → specify | none | refine has no gate |
| specify → design | specify | forward one phase |
| specify → implement | specify, design | forward: every phase left behind |
| design → implement | design | forward one phase |
| design → design | specify | re-enter: the gate before it (accepts edited specs) |
| implement → implement | design | re-enter: the other half starts it too |
| implement → review | test, code | forward: both halves of implement |
| review → review | test, code | re-enter: the gate before it |
| review → implement | design | back: the gate before the target |
| review → design | specify | back |
| implement → specify | none | back: refine has no gate |
| refine → review | specify, design, test, code | forward |
| review → validate | review | forward |
| validate → close | validate | forward |

When `gate specify` passes during a `start`, the change records each
requirement's fingerprint (`specified` in `.change.yaml`); the later gates
warn about every requirement changed, added or dropped since then.

The gates reuse a project command's result from the same code; with `--fresh`,
each command runs for real once per `start`, however many gates use it.

The logic is `gates_to_start` in [`specworks/workflow/gate.py`](https://github.com/lcmonteiro/specworks/blob/main/src/specworks/workflow/gate.py).
