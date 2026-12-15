# The Eval Gate: Blocking Merges on Model Regressions, Not on Vibes

*How Aetherix's CI stops a PR that quietly makes the forecast worse — and the evidence that let it go from advisory to blocking.*

> **Correction, 13 December 2026.** From its introduction on 5 June until today, the
> forecast step of this gate scored predictions against the wrong days. It was
> repeatable and it was wrong. Details in
> [What the canary did not prove](#what-the-canary-did-not-prove).

## The problem

CI green tells you the code runs. It says nothing about whether the model still
predicts well, whether the parser still reads a manager's WhatsApp reply
correctly, or whether a prompt tweak silently degraded the reasoning behind a
recommendation. For most of this project's life, model quality was checked the
way most solo projects check it: run a script by hand, eyeball a MAPE number,
move on. That doesn't scale past one person's memory, and it means a
regression only surfaces once a manager notices the system got worse.

The eval gate closes that gap: a CI check that runs the model-quality suite on
every PR that touches model, LLM, memory, provider, or prompt code, compares
the result against a frozen baseline, and **blocks the merge** on a real
regression.

## The contract

> Any change that touches the model, the LLM, memory, providers, or prompts
> does not merge without updating the golden dataset and a green eval run.

The same pattern already used for schema drift (a separate blocking gate that
prevents Pydantic models and the database schema from diverging) applied to
model quality. If it's good enough to gate schema correctness, it's good
enough to gate whether the forecast still forecasts.

## How it decides whether to run at all

The gate first has to answer a cheaper question: does this PR touch anything
that could move a model-quality metric? It diffs the PR against `main` and
matches changed files against an explicit trigger list — the forecasting,
parsing, recommendation and memory services, the LLM/embedding provider layer,
the prompt directory, and the golden dataset itself. Touch nothing on that
list, and the gate exits clean without spending CI minutes on Prophet.

Touch something on it, and the file decides how much runs:

| Touched path | What runs |
|---|---|
| A single service (e.g. the forecast engine) | Just that layer's eval subset |
| `providers/` (LLM or embedding swap) | Full run — a provider change can move everything |
| The golden dataset | Only the layers affected by the diff |
| A prompt | Full run on every layer that prompt feeds |

A sha256 cache over the touched trigger files skips re-running the suite on a
rebase or a cosmetic push that didn't actually change any of them.

## The dataset

One JSONL file, one scenario per line, discriminated by a `category` field
rather than split across per-category files — a single file is trivially
diffable in PR review and versions natively with git. Each line carries a
schema version, a unique id, the layer it exercises (forecast, recommendation,
receipt, parser, drift, latency), the input, the expected output or accept
band, and a `failure_trigger`: a human-readable sentence stating exactly what
would make this scenario fail. That last field matters more than it looks —
it forces whoever adds a scenario to state, in advance, what "bad" means for
that case, instead of discovering it after the fact.

Scenarios are organized into an 11-category taxonomy — normal days, event
days, weather anomalies, OTA cancellation waves, weekday/weekend splits,
service mix shifts, closures, holiday eves, out-of-distribution edge cases,
parser intents, and a forward-compatible placeholder for POS anomalies. The
forecast scenarios take their expected values from the training series, and
that series is synthetic today: it is generated from the same regressors
Prophet is given. So the forecast gate is a non-regression check on the
pipeline, not a measure of accuracy on real covers; accuracy on real data is
what the [benchmark](benchmark/) measures, and what the pilot will. In the PR
gate, the parser scenarios run against a deterministic rule-based stand-in:
that checks the plumbing and says nothing about the model. The model on the
production reply path is graded by a separate, opt-in run that is being added;
until it has run, parser accuracy is not measured.

## Coverage and exit codes

Coverage is defined categorically, not by line count: the percentage of
taxonomy categories with at least one passing scenario in the current run.
Line coverage measures whether a test touched the code; it says nothing about
whether the model handles a rainy Friday during a trade fair.

| Coverage | Result |
|---|---|
| ≥ 80% | PASS |
| 60–80% | WARN — flagged in the PR comment, does not block |
| < 60% | FAIL — blocks the merge |

The script's exit code carries the verdict end to end: `0` pass, `1` fail
(a regression over 3 percentage points on any category, or coverage under
60%), `2` error (the script crashed or the dataset is corrupt), `3` warn.
A sticky comment on the PR renders the same result as a Markdown table —
per-category MAPE delta, the parser plumbing check, drift status — updated in
place on every push rather than piling up new comments.

## The escape hatch, and where it stops applying

A PR can carry an `eval-exempt` label to skip the gate, but only for five
authorized reasons: a pure rename or move with no logic change, docs-only,
CI-config-only, infra-only, or test-only. The label is a human override, not
an automatic one — abuse gets caught in review, not by a script.

The harder line is which code is expected to carry eval coverage at all. Not
everything that touches "the model layer" should: a heartbeat monitor or a
dead-man's-switch dispatcher is runtime behavior, not model quality — there's
no golden-dataset scenario that makes sense for "did the alert fire," and its
correctness belongs to unit tests, not a MAPE comparison. The rule that
settled the recurring argument: if a change can move a metric in the golden
dataset, it must carry eval coverage. If it only changes when or whether a job
fires or an alert dispatches, it's a runtime guardrail, and `eval-exempt` with
an `infra` justification is the right call, not a gap to backfill later.

## From advisory to blocking

The gate shipped non-blocking first, on purpose: it runs Prophet inside CI,
and Prophet's fit is not guaranteed deterministic across environments. Turning
on blocking before trusting that determinism would have meant CI failing on
noise, and noise-driven blocking gates get disabled by the second false
alarm — which is worse than not having one.

The rollout to blocking needed evidence, not a calendar date. A canary PR — a
no-op change to a file the gate treats as a forecast trigger — forced three
consecutive Prophet runs inside the actual CI environment. All three produced
an identical forecast MAPE of 25.40% on the synthetic series, zero regressions, and 0.00 percentage
points of run-to-run variance against the frozen baseline. The stochasticity
that had been the concern turned out to be environment drift — CI library
versions diverging from local — not Prophet itself: fit in MAP mode with
L-BFGS, and with the environment pinned, Prophet is deterministic. Freezing
the baseline from a CI run rather than a local one removed the drift, and the
gate now blocks on the only thing that was ever the point: a real regression
(exit 1) or a broken run (exit 2), never on reproducibility noise.

## What the canary did not prove

*Added 13 December 2026.*

The canary showed that three runs give the same number. It did not show that the
number was right, and it was not. The forecast step matched predictions to
scenarios by their position in the list, while Prophet returns them sorted by
date. The scenarios were not in date order, so predictions were compared with the
expected covers of other days. The 25.40% above comes from that mismatch.

What changed once each prediction was returned to its own day, on the same
synthetic series:

| | Scenarios | Forecast MAPE |
|---|---|---|
| Frozen baseline before the fix | 21 | 25.43% |
| Same scenarios, scored on their own days | 21 | 6.01% |
| New baseline, with one low-occupancy scenario added | 22 | 6.96% |

- The added scenario falls outside its tolerance. It stays in the dataset, and
  the tolerance was not widened.
- CI computes 6.87% where the new baseline, frozen outside CI, says 6.96%. The gap
  is well inside the 3-point threshold; its cause has not been checked. The
  section above credits freezing from CI with removing this kind of drift, and
  this baseline was not frozen that way.
- The lower figure is not an accuracy result. The series is generated from the
  same regressors Prophet is given.

While the defect was in place, the gate compared one mismatched score with
another. It could not support the claim that a change had not made the forecast
worse on the checked cases. A test now feeds the scenarios out of order, with two
on the same date.

Two limits this exposed are still open. A category counts as covered as soon as
one of its scenarios passes, so the gate stayed green with 9 of 21 scenarios
outside tolerance. And a change to the scoring script alone does not trigger the
gate.

## What this doesn't cover yet

Stated plainly, because a gate is only as trustworthy as its stated limits:

- **LLM-as-judge for reasoning quality** — whether the system's explanation of
  a spike is factually correct — is not automated yet. It's a later phase,
  and it ships only after the judge itself is calibrated against human
  verdicts (Cohen's kappa ≥ 0.8 on a held-out calibration set), so the judge
  doesn't get to grade before it's shown it grades like a person would.
- **Full memory-recall precision** runs as a smoke check today, not the
  annotated-ground-truth evaluation a production recall system deserves.
- **Parser accuracy on the real model** is not measured yet. An audit in
  September 2026 found that the earlier 100% came from a rule-based stand-in
  written against the same cases, and that the reply path itself records a
  decision only for an exact "accept" or "reject" (or a corrected figure): a
  free-text refusal is stored as a modification, and a bare "ok" records
  nothing. The capture is being fixed first, then measured.
- **Outcome-level evaluation** — did the recommendation get accepted, and did
  accepting it actually help — sits outside this gate entirely. That's the
  trust signal the Learning loop is built to produce (see
  [COGNITION.md](COGNITION.md)), and it's a downstream measurement, not a
  pre-merge check. It is now at least a *named* gap rather than an open one:
  the pair it will be measured on — acceptance rate read against manager
  minutes per accepted recommendation — is stated in
  [VISION.md](VISION.md). Naming the metric before the pilot is deliberate,
  for the same reason each golden scenario carries a `failure_trigger`:
  a measurement chosen after seeing the first results is a measurement
  chosen to flatter them.

None of that makes the gate decorative. It means the gate's honest claim is
narrower than "the AI is good": it's "this PR didn't make the model worse on
the cases we've told it to check," which is a smaller, checkable, and
actually enforced promise.

## Related

- [COGNITION.md](COGNITION.md) — why the outcome loop matters more than any
  single forecast
- [benchmark/](benchmark/) — the real-data benchmark this gate protects
  against regressing on
- [README](README.md) — what's built versus what's still design or research
- [articles/eval-gate.md](articles/eval-gate.md) — the short, publication-shaped
  version: making Prophet deterministic in GitHub Actions, and the canary that
  proved it
- [Evaluating LLM agents: how would you know it had stopped working?](https://ivandemurard.com/journal/harnesses-graders-closed-loops) —
  the vocabulary this gate is built on: graders, harnesses, protocols, the three
  arms of evaluation, and why 61 out of 64 can still be a failure. Note the sense
  of *harness* there: the machinery that runs the exam — case set, graders,
  thresholds, verdict — not the agent harness of the 2026 write-ups, which is the
  runtime environment around a model. This repo uses both senses, so they are
  named once here: [`CLAUDE.md`](CLAUDE.md) is an agent harness, this gate is part
  of an evaluation harness, and a system needs both for opposite reasons.
