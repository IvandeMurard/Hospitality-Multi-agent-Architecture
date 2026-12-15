<h1 align="center">Hospitality Multi-agent Architecture</h1>
<p align="center"><em>aka "the Mesh"</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Phase_3_·_Pilot-8b5cf6?style=flat" alt="Phase 3 Pilot" />
  <img src="https://img.shields.io/badge/Staging-Live-22C55E?style=flat" alt="Staging live" />
  <img src="https://img.shields.io/badge/MCP-Native-6366f1?style=flat" alt="MCP Native" />
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/FastAPI-0.115-009688?style=flat&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/License-MIT-22C55E?style=flat" alt="License MIT" />
</p>

<p align="center">
  <strong>
    A 5-node architecture for hotel operations, built node by node around one mechanism: every recommendation is measured against what actually happened.
  </strong>
</p>

<p align="center">
  <em>
    The Mesh closes the loop between prediction and outcome: every recommendation is measured against reality, so the system learns what actually works in each hotel.
  </em>
</p>

<p align="center">
  Each decision is grounded in the property’s own history, guest signals, operational habits, and changing local conditions. Its outcome becomes knowledge for the next one.
</p>

<p align="center">
  <a href="VISION.md">Vision</a> ·
  <a href="https://ivandemurard.com/aetherix">Case study</a> ·
  Aetherix (private repo — access upon request) ·
  <a href="https://github.com/IvandeMurard/tacet-app">Tacet (public repo)</a> ·
  <a href="https://www.linkedin.com/in/ivandemurard/">Contact</a>
</p>

---

## The 5 agents

- **Aetherix** – *Food & Beverage agent*  
  Turns covers, staffing, demand patterns, and outcomes into more reliable F&B decisions from preparation to food-waste reduction.

- **Anima** – *Guest memory agent*  
  A scope-gated guest memory, not a digital twin: it holds what a guest said and what happened around their stay, so teams can anticipate needs without reducing hospitality to a generic profile.
  _It borrows the human-centered twin's design rule — support human judgement, don't replace it — without claiming the fidelity a twin implies. Canonical definition in [llms.txt](llms.txt)._

- **Peritia** – *House knowledge agent*  
  Captures the house’s savoir-faire so it belongs to the property, not to whoever is on shift — the memory that leaves fastest, when a head concierge leaves and a decade of context about this neighbourhood, these suppliers, this Tuesday walks out with them. Adapted from [Lore](https://github.com/IvandeMurard/Lore), which does this in aviation maintenance under a stricter regime.

- **Tacet** – *Environmental intelligence agent*  
  An environmental twin that turns street signals, weather, and local events into structured risk assessments and yield rules.

- **Orchestrator** – *Supervisory agent*  
  Connects the agents, sequences their work, applies business rules, and keeps final operational decisions accountable.

*Peritia is **Design**, not code; the Orchestrator is a **Synthetic PoC** running in shadow, not yet the way to the manager. The [status table](#whats-built-vs-whats-vision) below is the authority; these five lines are the roster, not the inventory.*

> **Mesh:** a network of microservices that only exchange structured messages.  
> Agents remain strictly isolated for security, reliability, and clear bounded contexts.  
> The boundaries are drawn where the **legal regimes** differ, not where the capabilities do:
> guest inference is DPIA‑gated personal data, staff know‑how runs into employment law, F&B and
> environmental signals into neither. Splitting a system into agents that share a data regime
> buys coordination cost and nothing else; splitting it where retention, consent and audit rules
> diverge is what a bounded context is for.

---

## The Vision: A Learning Loop, Not a Smarter Model

Rather than generating a static F&B forecast or a daily report, the Mesh closes the loop between what it said and what happened:

- **Measures, like a machine:** Every recommendation is stored next to its real outcome, so the system explicitly knows what it said versus what actually happened — and says so to the manager the next morning, in plain language, including when it was wrong.
- **Understands, like a human:** Contextual reasoning grounded in each property's history, powered by a unified signal ontology that translates chaotic real-world events into structured, cross-domain context.
- **Learns, like a network:** Per-property memory today; federated priors are **Research**, with no substrate yet — the aim is to give independent hotels the power of a hive without sharing raw data.

What compounds is the **Decision Ledger** — it records, in one auditable object, each recommendation, who or what decided on it (a manager, or an agent acting through a tool), the reason when one was given, and what actually happened afterwards. It lets a hotel check which recommendations, and which kinds of decisions, turned out well. **Built**: it links each recommendation to the response it got and the outcome that followed, in one auditable object rather than across several tables. It records and links; it does not by itself prove value or learning. The response is captured reliably today only when the manager replies with an exact accept or reject, or a corrected figure; capturing free-text replies, with a confirmation step before anything is recorded, is in progress. The project says *outcome-tracked operational history*, never *self-improving memory* — the first is checkable today, the second would have to be demonstrated. See [COGNITION](COGNITION.md).

And an override is not one kind of error, which is why it gets **routed rather than averaged**: a stale fact belongs in memory, an unwritten house rule belongs in a recorded decision, a preference seen three times belongs in a policy, an unseen pattern belongs in the training corpus, and a recommendation that should never have been surfaced belongs in the filter upstream. Only one of those five is a retrain. The other four are how a system stops making the same class of mistake instead of getting better at apologizing for it — [the routing table, and its Design status, are in VISION](VISION.md).

> **Operational Memory, precisely:** persistent agent memory is now commodity infrastructure. The differentiator is the loop: what a human does with each recommendation, what outcome follows, and whether the gap between the two is captured against the recommendation that preceded it. Whether the system then *learns* from that record is a separate claim, and a later one — it takes deployment, not architecture. **This system has zero real users -yet (interested?), so the asset is a mechanism in place, not an accumulated advantage.**

## What this is

This is the public meta‑repo of a multi‑agent system I’ve been building solo since late 2025. It documents the architecture and engineering practices; execution nodes (Aetherix, Tacet, etc.) live in separate repositories.

- **Perception nodes:** domain‑specific agents that expose capabilities as [MCP](https://modelcontextprotocol.io/) tools and never decide.
- **Bespoke Orchestrator:** a central decision engine that holds 100% of the reasoning loop, keeping a human manager as final authority.

## The Mesh Architecture

```mermaid
flowchart TB
    %% Context sources
    subgraph CONTEXT["Property context"]
        PMS["PMS / POS<br/>stays, covers, transactions"]
        GUEST["Guest signals<br/>preferences, feedback, interactions"]
        OPS["Operational history<br/>decisions, overrides, outcomes"]
        ENV["Local environment<br/>weather, events, street signals"]
    end

    %% Specialized, isolated agents
    subgraph MESH["Hospitality Mesh — isolated domain agents"]
        A["Aetherix<br/><i>F&B</i>"]
        N["Anima<br/><i>Guest memory</i><br/><small>Synthetic PoC</small>"]
        P["Peritia<br/><i>House knowledge</i><br/><small>Design</small>"]
        T["Tacet<br/><i>Environmental intelligence</i>"]
    end

    %% Coordination and human decision
    O["Orchestrator<br/><i>coordination, business rules<br/>and audit trail</i><br/><small>Synthetic PoC, in shadow</small>"]
    H["Hotel manager / team<br/><i>final decision</i>"]
    ACTION["Operational action<br/><i>service, staffing, preparation,<br/>guest interaction, yield</i>"]
    OUTCOME["Measured outcome<br/><i>what happened in practice</i>"]

    %% Continuous learning: prospective
    subgraph LEARNING["Learning layer"]
        ML["Meta-Learner<br/><small>Research</small>"]
        HP["Hive priors<br/><small>Research · federated</small>"]
    end

    %% Context to agents
    PMS --> A
    PMS -.-> N
    GUEST -.-> N
    OPS --> A
    OPS -.-> N
    OPS -.-> P
    ENV --> T

    %% Agent output to orchestration
    A -->|"structured recommendation"| O
    N -.->|"structured context"| O
    P -.->|"structured know-how"| O
    T -->|"structured risk / rule"| O

    %% Human-centred loop
    O -->|"prioritized recommendation"| H
    H -->|"approve, adapt or override"| ACTION
    ACTION --> OUTCOME
    OUTCOME -->|"recorded with decision context"| OPS

    %% Prospectively learned layer
    OPS -.->|"outcomes & feedback"| ML
    ML -.->|"tuned thresholds"| O
    OPS -.->|"anonymised patterns"| HP
    HP -.->|"federated priors"| A
    HP -.->|"federated priors"| N
    HP -.->|"federated priors"| P
    HP -.->|"federated priors"| T

    %% Styling
    classDef source fill:#F8FAFC,stroke:#64748B,color:#0F172A;
    classDef agent fill:#EEF2FF,stroke:#6366F1,color:#1E1B4B;
    classDef orchestration fill:#FFF7ED,stroke:#EA580C,color:#431407;
    classDef human fill:#F0FDF4,stroke:#16A34A,color:#14532D;
    classDef outcome fill:#FEFCE8,stroke:#CA8A04,color:#422006;
    classDef research fill:#FAF5FF,stroke:#A855F7,color:#581C87,stroke-dasharray: 5 5;
    classDef notlive fill:#EEF2FF,stroke:#6366F1,color:#1E1B4B,stroke-dasharray: 5 5;

    class PMS,GUEST,OPS,ENV source;
    class A,T agent;
    class N,P notlive;
    class O orchestration;
    class H,ACTION human;
    class OUTCOME outcome;
    class ML,HP research;
```

*Solid lines carry traffic today. Dashed lines do not: Anima is a Synthetic PoC and Peritia has no code,
so every edge touching them is prospective, as is the whole learning layer. The Orchestrator they point at is
a Synthetic PoC running in shadow, which makes the honest reading of this diagram one Built node (Aetherix)
feeding a coordination layer that watches and decides nothing yet.*

**The Orchestrator was Design by decision. That sequencing changed, and the claim it made was wrong as stated.**
This README said the Orchestrator would be built when a second node has users, and that if it ever showed an
Orchestrator with one live node behind it, the claim was wrong. It now shows exactly that. The warning still
holds: a routing layer for one node is over-engineering, because with one node answering there is nothing to
route. What changed is the reason to build it. It is not built as a router but as **the only way out to the
manager**: nodes take the initiative, the Orchestrator takes none, and everything that reaches a human goes
through it, so that three nodes never mean three unreconciled messages a morning. That role has to exist before
a second node speaks, not after. It is built in shadow first: it runs beside each daily recommendation of the
F&B node and is linked to it, and it never changes or sends the message. It has run four times on staging, on
synthetic input; its model answered twice. The first text invented facts; the second, after a fix to its
instructions, did not, but one clean run is not proof the fault is gone: see the [run note](demo/staging-run-2026-11-19.md), failures
included.
### Core Design Principles

1. **Execution nodes never orchestrate.** Perception nodes (Anima, Aetherix, Tacet) interpret signals; the bespoke Orchestrator holds all decision logic. **Design — target rule:** nodes do not call each other; every exchange goes through the Orchestrator, over MCP.
2. **Glue, not replacement.** The Mesh uses a PMS‑agnostic canonical schema behind adapters. Intelligence is delivered inside existing tools (e.g., WhatsApp Daily Receipts answered with a one-word reply; tap-to-answer buttons are in progress), with zero new dashboards.
3. **Preventing HITL fatigue.** The Orchestrator filters noise and sends only high‑significance, composite recommendations. Human approval is a prerequisite, not a differentiator; the hard part is deciding what is worth interrupting a human for. The filter sorts on **how expensive the mistake is to undo, not on the model's confidence** — confidence is the only input in that decision the model itself can influence. A prep quantity is reversible and cheap; a staffing call costs money; anything touching guest personal data cannot be un‑inferred.
4. **Continuous Improvement (Meta‑Learner, Research).** A dual loop would optimize decision thresholds via manager feedback and autonomous comparison of predictions vs ground truth. Today, outcome capture exists only inside the F&B node. **What it must never be allowed to tune:** guardrail bounds, the red lines below, and DPIA scope. An optimizer pointed at acceptance will eventually find that the cheapest way to raise it is to widen the constraint that rejected the work — so the constraints it could weaken are the ones held outside its reach by construction, not by policy.
5. **Hive Memory (Federated Priors, Research).** A federated layer would share anonymized priors across properties to solve cold‑start, without leaking tenant data. No substrate exists yet.
6. **Accountability wired in.** Every guardrail trip carries a machine‑readable reason; eval gates block merges on exit codes; DPIA gates the guest node; EU AI Act red lines are explicit; metric‑honesty and hygiene agents enforce truthfulness in the repo itself. A red line is a **lane that does not open, not a threshold set very high** — the distinction is operational rather than semantic, because thresholds get adjusted under pressure and closed lanes do not.

## Where this sits in the digital twin landscape

Digital twins are mature in banking, data centres, aerospace. In hospitality, they model buildings and energy — not operational decisions. **The sector models its assets, not its arbitrations.**

| Layer | Models | Here |
|---|---|---|
| Asset | Building, HVAC, energy | Out of scope |
| Process | Prep, staffing, service flows | Aetherix, **Built** |
| Human‑centered | Staff perception, effort, trust | Not a node. See [Lore](https://github.com/IvandeMurard/Lore) |
| Decision | Policies, trade‑offs, scenarios | **Not built** |
| Guest experience | Reaction, friction, loyalty | Signal across the mesh. Anima owns its memory, **Synthetic PoC** |

The decision layer is the interesting one and does not exist here, so none of this is a “decision twin”. Guest experience is not a node; it is a signal that travels across the mesh. Anima is the node that holds guest memory, which is a different thing from the experience itself. [Manzano‑Farray et al. (2026)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13078991/) model the employee to support human judgement, not replace it — the same guard applied here.
## What's built vs. what's vision

This is a solo project — **built by one person, which is a real key‑person (bus‑factor) risk** for anyone relying on it. It is mitigated by tracked decisions (12 ADRs), synchronized recovery harnesses, and deterministic, reproducible pipelines — not by redundancy, and there is no SLA yet. The mesh narrative is a north star; the nodes below are built to de‑risk the architecture, but every status uses one honest label, and **Built means the code runs, not that anyone uses it yet**:

- **Built** — merged and covered by tests. Whether it runs live is stated separately: the Aetherix capability table below has a **Live?** column, and "Yes" there means the deployed version was checked.
- **Shadow‑mode** — runs on real data, but no decision is delivered to a human on that basis.
- **Synthetic PoC** — validated on fabricated data only; never met the real world.
- **Design** — specified (ADR, schema, contract), not implemented.
- **Research** — open exploration, no delivery commitment.

| Component | Status | Evidence |
|---|---|---|
| **Aetherix** (F&B Node) | **Built** (private, **0 real users**): ~16.5k LOC, staging on Fly.io, 12 ADRs | Case study; walkthrough on request |
| **Aetherix — forecast** | **Shadow‑mode**: benchmarked on real public data; no manager decision delivered on it yet | Recruit benchmark (see Current focus) |
| **Anima** (Guest memory node) | **Synthetic PoC**: 4‑layer temporal memory, synthetic cohort eval, working MCP server — never in production (DPIA‑gated) | Local evals & synthetic data |
| **Peritia** (House knowledge agent) | **Design**: adaptation of [Lore](https://github.com/IvandeMurard/Lore) (voice AI mentor for tacit expertise in aviation maintenance) to hospitality; domain & contracts specified, not implemented | ADRs & Lore codebase |
| **Tacet** (Environment Node) | **Built** (public): live data ingestion pipeline; maintenance mode since July 2026. Processes no personal data: signals are keyed by place and time, never by person. Signals on the routes into the property: **Design** | [Public Repo](https://github.com/IvandeMurard/tacet-app) |
| **Bespoke Orchestrator** | **Synthetic PoC**: runs in the shadow of the F&B node's daily recommendation, linked to it, never changing or sending it; run four times on staging on synthetic input; the model answered twice: the first text invented facts, the second, after a fix, did not. Combining several nodes' outputs and becoming the only way to the manager are **Design**; see the note under the diagram | [Staging run note](demo/staging-run-2026-11-19.md), architectural ADRs |
| **Meta‑Learner & Hive priors** | **Research**: no substrate yet (the cohort‑feature table does not exist). Outcome capture exists only inside the F&B node | — |

### Aetherix, capability by capability

Generated from a curated status file in the private Aetherix repository and updated automatically by pull request. Do not edit between the markers.

<!-- aetherix-status:start -->
<!-- Generated from the Aetherix node's public-status.yml. Do not edit by hand: the next sync overwrites it. -->

| Capability | Status | What it does | Live? |
|---|---|---|---|
| F&B execution node | **Built** | Backend that turns covers, staffing and demand signals into recommendations for an F&B manager; staging runs on a fictional hotel, zero real users so far. | Yes |
| Covers forecast | **Shadow-mode** | Benchmarked on real public restaurant data (ahead of a naive baseline on mean error, level with it on the median); no manager decision has been delivered on it. | Yes |
| Forecast on request over WhatsApp | **Built** | A manager asks for a forecast in chat and receives the covers forecast with its context; runs on staging with a fictional hotel, zero real users so far. | Yes |
| Daily receipt | **Built** | Daily WhatsApp and e-mail digest of what was recommended, what was decided and what happened. | No |
| MCP server | **Built** | Atomic, tenant-scoped MCP tools so a host agent can read recommendations and record decisions; no external consumer yet. | No |
| Operational memory | **Built** | Per-property vector memory of past services and outcomes; it has only ever held synthetic data. | No |
| Runtime guardrails | **Built** | Heartbeat, error-rate alerting, forecast circuit-breaker and output bounds, each trip logged with a machine-readable reason; exercised in CI, not in a real incident. | No |
| Blocking eval gate | **Built** | Offline evals on a golden dataset run in CI and block a merge on regression. The forecast check runs on synthetic data: it catches a change in behaviour, it does not measure accuracy. | — |
| Decision ledger | **Built** | Links each recommendation to the response it got and the outcome that followed, in one auditable record. | No |
| Decision capture with confirmation | **Built** | A manager's reply is read as a stance on the proposal, deterministically first; an uncertain reading is confirmed before anything is recorded. Model reading quality not yet measured. | No |
| Tap-to-answer buttons | **In progress** | Accept / reject buttons on the recommendation message; code is behind a flag, waiting for messaging template approval. | No |
| Decision recap | **Built** | Deterministic recap of recent recommendations, decisions and outcomes, on demand in chat or through an MCP tool; no model, no estimated money. | No |
| Decision provenance and agent reasons | **Built** | Every decision records who made it, and an agent caller must give a structured reason; an agent's inference is never stored as a human decision. | No |
| Host-agent autonomy | **Design** | A host agent would decide on its own only under an explicit, reviewed policy; today every decision requires human validation. | No |
| Reply-reading eval on a pinned model | **Built** | Grades the production reply path on one pinned model: 98.1% on 52 hand-written cases, no reply written without a required confirmation; one provider, no frozen baseline yet. | — |
| Point of no return per decision type | **Built** | Each recommendation carries the last moment it can still be changed; the timings are defaults until a hotel sets its own. | No |
| Calibrated forecast intervals | **Synthetic PoC** | Forecast uncertainty intervals recalibrated on synthetic data only; not measured on real covers. | No |
| Per-hotel costs and limits | **Built** | Bounded, audited per-hotel costs and limits; while none is set, no amount of money is ever shown. No hotel has set any. | No |
| Staffing on the hotel's own rules | **Built** | Staffing follows the hotel's own ratios and usual team, per service and context. With no rules provided, only the covers forecast is sent. Tested on constructed data. | No |
| Risk-bearing recommendations | **Built** | Each recommendation states what follows if accepted and if refused; probabilities and amounts only when calibrated and configured, otherwise qualitative. | No |
| Learning loop with named approval | **Built** | Weekly pass proposing recalibrations and a staffing ratio learned from counter-proposals, applied only after a named approval. Constructed data only. Known defect: the learned ratio does not yet reproduce the choice. | No |
| Model portability | **Design** | A second model provider would be admitted only after passing the same eval gate; none has yet. Services already request a capability tier, never a model. | No |
| Hotel-owned data | **Built** | A hotel can export or delete all its data, learned parts included, after seeing the plan. Cross-hotel learning is opt-in, averages over five or more hotels; none exists yet. Anonymity is not claimed. | No |
| Hotel data through the hotel's own agent | **Built** | The hotel's own agent reads its data export and deletion plan over MCP. A deletion or an opt-in to sharing waits for the owner to confirm on WhatsApp; deletion runs a day later and can be cancelled. | No |
| Hotel context through the hotel's own agent | **Built** | The hotel's own agent proposes what Aetherix is missing about the hotel. A named person approves, from WhatsApp with a one-time code if needed; no reply approves nothing. | No |
| Daily recommendation, automatic path | **Built** | A demand anomaly becomes a stored recommendation and a WhatsApp message, no human step. Checked once on staging (19 Nov 2026), anomaly injected by hand on a fictional hotel; no live signals yet. | Yes |
| Orchestrator, in the shadow of the daily recommendation | **Synthetic PoC** | Runs beside each daily recommendation, never changing or sending it. Four staging runs, synthetic input; two model answers: the first invented facts, the second, after a fix, did not. Not yet the only way to the manager. | No |
| One reminder before the point of no return | **Built** | An unanswered recommendation gets one reminder, at a time the hotel sets, on its own channel and within WhatsApp's rules. Silence stays "no reply", never a decision. | No |

Reading this table: **Built** means merged on the node's main branch and covered by tests; it does not by itself mean deployed or used, and the node has zero real users. **Live?** is Yes only when the deployed version was checked, Not verified otherwise, and — for CI gates and eval harnesses. Oldest entry verified on 2026-09-25.
<!-- aetherix-status:end -->

## Engineering practices I’d bring to a team

I’m building this Mesh solo to master the full lifecycle of agentic AI systems. Beyond wiring API calls, this project demonstrates:

- **Full Ownership & Bespoke Control:** I build critical paths (like the Orchestrator) from scratch to keep logic transparent and deterministic.
- **Evals as merge gates, not dashboards:** golden datasets plus offline CI gates (exit codes block merges), separated from runtime guardrails.
- **A hygiene agent that audits the repo:** automated detectors check harness drift, dead links, undocumented env vars, guardrail coverage, metric honesty, and scheduled job liveness — including on its own claims.
- **Typed failure reasons:** every guardrail trip carries a machine‑readable reason; “it degraded gracefully” is verifiable, not folklore.
- **Continuous discovery as a routine:** weekly PM reviews with explicit watchlists, triggers and pre‑framed mitigations; dead monitors are removed and replaced with observable triggers.
- **Incident response, practiced:** handled a real leaked‑secrets incident end‑to‑end (history rewrite, full credential rotation, GitHub Support purge, post‑mortem).
- **Machine‑readable by default:** this repo ships an [`llms.txt`](llms.txt); the [portfolio](https://ivandemurard.com) exposes the same case studies through a live MCP server and an [`llms-full.txt`](https://ivandemurard.com/llms-full.txt) corpus, and [`paris-compass-mcp`](https://www.npmjs.com/package/paris-compass-mcp) is published on npm (`npx -y paris-compass-mcp`, six tools, anonymous read‑only). An agent can consume this work without scraping it.
- **Tests outweigh code:** 1.13:1 test‑to‑app LOC ratio on the main node.
- **A written harness for the build loop itself:** [`CLAUDE.md`](CLAUDE.md) holds the task contract, the scope rule for corrections, and the requirement that a repeated failure become a permanent artifact — a detector, a documented convention, or a stated check — rather than a firmer prompt.

## Current focus (90‑day plan, started July 2026)

1. **Proof:** real‑data forecast benchmark on 30 restaurants from the Kaggle Recruit dataset. Prophet beats a naive same‑weekday baseline on mean MAPE, but ties it on the median; a gradient‑boosted baseline wins the median. Both readings are published. Focus now: closed‑loop demo on the Apaleo sandbox, observability (Logfire traces, LLM cost per recommendation), and F&B manager interviews. The pilot's success criterion is not a MAPE target: it is **acceptance rate read against manager minutes per accepted recommendation** ([VISION.md](VISION.md)), because a thesis that says the loop outranks the accuracy has to be judged on a number that measures the loop.
2. **Visibility:** this repo, a technical write‑up on [the blocking eval gate](EVAL_GATE.md), and a demo video.

## Stack

FastAPI • Python (async, Pydantic v2) • Supabase Postgres + pgvector (HNSW) • Prophet • Claude (multi-LLM provider abstraction) • Mistral embeddings • Redis (Upstash) • Twilio WhatsApp • Apaleo PMS (OAuth2) • Fly.io • GitHub Actions (CI + eval gate + schema-drift gate)

## License

MIT, see [LICENSE](LICENSE). The private node repos carry their own terms.
