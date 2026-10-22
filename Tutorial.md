# Tutorial: an example project, phase by phase

This tutorial follows one small example project, **`shortlink`** (a tiny URL
shortener library in Python), through two changes:

1. **`add-short-links`**: a new behaviour, through every phase, including
   failing checks, a review finding and a second build cycle.
2. **`add-link-expiry`**: a change to a capability that already has a living
   spec (`MODIFIED` requirements).

Every page has the same parts: what the skill is for, its steps with the
command each step runs, the **real output** of those commands, the artifacts
written, and boxes like this one:

> [!TIP]
> **How the output feeds the skill**
>
> What the skill reads in the output, and what it decides from it.

> [!NOTE]
> All command output is real: it was captured by running specworks on the
> project. Only the absolute workspace path is shortened to `/work/shortlink`.
> The finished project, with its living docs and archived changes, is
> [`examples/shortlink/`](https://github.com/lcmonteiro/specworks/tree/ff448b4ff478fc4763d2269e7f9a3ff88c376a52/examples/shortlink).
> The sample project was removed from `main`, so every link to it in these
> pages shows it as of commit `ff448b4`.
> In practice you type `/specworks-specify`, `/specworks-design`, … and the agent
> runs these commands; they are shown so you can see what each step checks.

The phases, in order: **refine → specify → design → implement → review →
validate → close**. Implement has two halves, **test** (the failing acceptance
tests) and **code** (the real behaviour); they do not depend on each other and
can run in parallel. The pages narrate them one after the other: test first,
then code. The same flow can be run in bigger steps: `/specworks-build` runs
design, implement and review in cycles, and `/specworks-done` runs validate and
close. Every skill stops at the end with one closing question or a numbered
list of next steps, with one marked `(recommended)`.

---

**Next →** [0. Set up the project](Tutorial-Setup)
