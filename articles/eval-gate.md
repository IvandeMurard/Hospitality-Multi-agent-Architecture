# Blocking CI on ML: Making Prophet Deterministic in GitHub Actions

<p align="center">
  <img src="https://img.shields.io/badge/Gate-Blocking_since_2026--07--04-EF4444?style=flat" alt="Blocking since 2026-07-04" />
  <img src="https://img.shields.io/badge/Canary-3_runs_·_0.00pp_variance-22C55E?style=flat" alt="0.00pp variance across 3 runs" />
  <img src="https://img.shields.io/badge/Stack-Prophet_+_GitHub_Actions-6366f1?style=flat" alt="Prophet + GitHub Actions" />
</p>

> CI green tells you the code runs. It says nothing about whether the model still predicts well.

> **Correction, 13 December 2026.** The canary below proved that the gate was repeatable, not
> that it was right. Its forecast step scored predictions against the wrong days from 5 June
> until today: see [What the canary did not prove](#what-the-canary-did-not-prove).

That gap is how a forecasting model quietly gets worse, one merged PR at a time, until a manager
notices the recommendations stopped making sense. Nobody wrote a failing test — nothing failed.

This is the story of the gate we built to close that gap, and the three CI runs it took to prove
a statistical model could be trusted enough to block a merge on.

## The problem with "tests pass"

A blocking CI check on **code correctness** is table stakes. A blocking CI check on **model
quality** is rare, and for a good reason: most model outputs are numbers, not booleans. There's
no natural "assert" for "the forecast got worse."

So teams either skip it, or run evals as a dashboard nobody reads until something breaks. Neither
stops a bad PR from merging.

## What the gate actually does

Every PR that touches forecasting, parsing, recommendation, or memory code gets diffed against a
golden dataset of scenarios — normal days, event spikes, weather anomalies, out-of-distribution
edge cases. The result gets compared to a frozen baseline. A real regression blocks the merge.

```mermaid
flowchart LR
    PR["PR opened"] --> DIFF{"Touches a\nmodel-quality\npath?"}
    DIFF -- no --> SKIP["Skip — exit 0"]
    DIFF -- yes --> RUN["Run affected\nlayers vs.\nfrozen baseline"]
    RUN --> CODE{"Exit code"}
    CODE -- "0 · 3" --> COMMENT["Sticky PR comment"]
    CODE -- "1 · 2" --> BLOCK["Merge blocked"]
    COMMENT --> MERGE["Merge allowed"]
```

`[screenshot: the sticky PR comment rendering the eval report — per-category MAPE delta, parser
plumbing check, drift status]`

## Four outcomes, not two

| Exit code | Meaning | Blocks merge? |
|:---:|---|:---:|
| **0** | Pass, or nothing touched, or a cache hit | No |
| **1** | Real regression — over 3pp on any category, or coverage under 60% | **Yes** |
| **2** | Script crashed, or the dataset is corrupt | **Yes** |
| **3** | Warn — coverage between 60-80%, surfaced but not blocking | No |

A PR can also opt out with an `eval-exempt` label — but only for five audited reasons (pure
refactor, docs-only, infra-only, CI-only, tests-only). Everything else needs a scenario or a
regression check. No silent exceptions.

## The problem: Prophet is stochastic

Here's the catch. The forecast model — Prophet — doesn't always converge to the exact same fit.
Ship this gate as blocking before proving that noise out, and it fails PRs for no reason. A
noisy gate gets disabled by the second false alarm, and then you have no gate at all.

So it shipped **non-blocking first.** Advisory only, for weeks, while we looked for proof.

## The canary that proved it

We needed three consecutive CI runs of the same forecast, on the same code, to see whether the
"stochastic" model was actually just drifting library versions between local and CI.

> **3 runs. Identical MAPE: 25.40%. Zero regressions. 0.00 percentage points of variance.**

The series behind that MAPE is synthetic, generated from the same regressors Prophet is given, so
the number proves the gate is stable, not that the forecast is accurate on real covers. That is
what the [real-data benchmark](../benchmark/) is for.

The instability wasn't Prophet. It was environment drift — CI's library versions weren't pinned
to local. Fit in MAP mode with `L-BFGS`, on a frozen environment, Prophet is deterministic.
Freeze the baseline from a CI run instead of a laptop, and the noise disappears.

`[screenshot: the GitHub Actions run log showing the 3 canary runs back to back, identical MAPE]`

That was the evidence bar. Once cleared, one line changed: `EVAL_GATE_BLOCKING="true"`. The gate
now only ever blocks on a real regression — never on reproducibility noise.

## What the canary did not prove

*Added 13 December 2026.*

Predictions were matched to scenarios by position, while Prophet returns them sorted by date.
The 25.40% was stable because the same mistake was repeated on every run. Scored on their own
days, the same 21 scenarios give 6.01% instead of 25.43%. The new frozen baseline, with one
low-occupancy scenario added, is 6.96% on 22; that scenario fails its tolerance and stays in.
The series is still synthetic, so none of these figures says how accurate the forecast is.

The lesson: a canary that compares a gate with itself can only test stability. It takes a case
whose right answer is known by other means, here scenarios fed out of order, to test what the
gate measures. The full account is in [`EVAL_GATE.md`](../EVAL_GATE.md#what-the-canary-did-not-prove).

## What it still doesn't cover

Worth saying plainly, because a gate is only as trustworthy as its stated limits:

- **Reasoning quality** — whether an explanation is *factually correct* — isn't automated yet.
  It ships only once the judge itself is calibrated against human verdicts, so it doesn't get to
  grade before it's shown it grades like a person would.
- **Memory recall** runs as a smoke check today, not full annotated-ground-truth precision.
- **Outcome-level evaluation** — did accepting the recommendation actually help — lives outside
  this gate entirely. That's a downstream measurement, not a pre-merge check.

The honest claim this gate makes is narrower than "the AI is good." It's: *this PR didn't make
the model worse on the cases we've told it to check.* Smaller, checkable, and actually enforced.

## Go deeper

This is the short version. The full mechanics — trigger-path detection, the golden-dataset
taxonomy, coverage math, the offline-vs-runtime split that decides what even needs a scenario —
are in [`EVAL_GATE.md`](../EVAL_GATE.md). The rest of the system this gate protects is in the
[meta-repo README](../README.md).

For the vocabulary underneath all of it — what a grader is, what a harness is, what a protocol
decides, and the three arms of evaluation worked through on two real systems — see
[Evaluating LLM agents: how would you know it had stopped working?](https://ivandemurard.com/journal/harnesses-graders-closed-loops)
