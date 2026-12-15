# Aetherix MCP Server

The F&B node exposes its capabilities as MCP tools, so an orchestrator or any
MCP client can ask it for a forecast, recall what a property learned, or record
what actually happened. This page is the contract: what the tools are, what they
take, and what governs access.

**Status: Built, running on staging, zero real users.** The server works; nobody
depends on it yet. Access is by request rather than self-serve, and the
implementation lives in a private repository. Both facts are stated here rather
than discovered later.

## Endpoint

```
POST /mcp/v1/
Content-Type: application/json
Authorization: Bearer atx_<env>_<secret>
```

JSON-RPC 2.0, the subset MCP needs: `initialize`, `tools/list`, `tools/call`.
Every response carries `x-aetherix-mcp-version: 1`.

`/mcp/v0/` was retired on 2026-08-01 at the end of the Sunset window its own
response headers had announced. If you built against v0: the framing is
identical, `get_recommendations_with_memory_context` becomes `recall_memory`
(scope `memory:read`), and the other two tools are unchanged.

## Tools

| Tool | Scope | Rate limit | What it does |
|---|---|---|---|
| `get_operational_predictions` | `predict` | 60/min | Covers forecast and staffing for a target date |
| `recall_memory` | `memory:read` | 60/min | Semantic recall over the property's operational memory |
| `submit_feedback_to_memory` | `feedback` | 20/min | Records the manager's outcome for a past recommendation |

### get_operational_predictions

```json
{
  "target_date": "2026-08-14",
  "service_type": "dinner",
  "context": { "weather": {}, "events": [], "occupancy": 0.87 }
}
```

`target_date` is required. `service_type` is one of `breakfast`, `lunch`,
`dinner` and defaults to `dinner`. Everything in `context` is optional: supply
what you know, and the forecast uses what it is given.

### recall_memory

```json
{ "query": "rainy Friday during a trade fair", "k": 5 }
```

Free-text `query` (500 characters max), `k` between 1 and 20, default 5. It
returns the most relevant past observations for that property: what happened,
what was recommended, and how the manager responded.

### submit_feedback_to_memory

```json
{
  "recommendation_id": "4f1e…",
  "outcome": "modified",
  "actual_value": 92,
  "notes": "banquet booked late"
}
```

`outcome` is one of `accepted`, `rejected`, `modified`, `ignored`. This is the
call that closes the loop: without it the system predicts into the void. What it
writes to is the **Decision Ledger** — one auditable record linking the
recommendation, the response it got, and the outcome that followed
([COGNITION.md](COGNITION.md)).

The four values are not interchangeable grades on one scale. `accepted` and
`modified` say the recommendation was worth reading; `rejected` is a manager
engaging with the system and disagreeing, which is the most informative outcome
it can receive; `ignored` is a manager routing around it, and is the one to
watch hardest, because a system can raise its acceptance rate indefinitely by
being ignored more selectively. These are the inputs to the loop metric stated
in [VISION.md](VISION.md).

**In progress:** a revision of this call that also records who decided (a human
through the host tool, or the host agent) and requires a typed reason from the
calling agent, so that a decision taken by an agent is never counted as a human
signal and a reason guessed by an agent is never stored as the human's. The
contract above stays valid until that revision ships.

`notes` is free text today, which makes the override corpus a pile of prose:
"banquet booked late" records *that* the system was wrong, not *which layer*
was wrong — a stale fact, a rule nobody encoded, or a pattern the model has
never seen. The return path described in [VISION.md](VISION.md) needs that
distinction, so `notes` is expected to gain a typed reason class alongside the
free text rather than in place of it. **Status: Design** — the field is Built,
the taxonomy is not, and inventing it before real managers have overridden
anything would be guessing at the categories. One candidate axis is written
down as **Research** in [COGNITION.md](COGNITION.md), under "What a guest-side
ledger would have to distinguish". It is recorded there, not adopted here: the
restraint in this paragraph is why it carries no stronger label.

## Multi-tenancy is not a parameter

`hotel_id` is resolved **server-side from the bearer token**. No tool schema
accepts it, and passing it anyway is ignored rather than honoured. A token can
only ever read and write its own property's data. This is deliberate: an
isolation boundary that a caller can set is not a boundary.

## What the server will refuse to do

- **It never acts.** Tools return recommendations and context. Booking, pricing
  and staffing decisions belong to a human, or to an orchestrator a human
  supervises.
- **It says when it does not know.** Low-confidence outputs are downgraded or
  flagged rather than dressed up, and every guardrail trip is logged with a
  machine-readable reason.
- **It refuses implausible input.** A POS export reporting 900 covers for a
  120-seat room is rejected before it can reach training data.

## Agent usability

**Status: Design — not run.** This page says the tools are built for agents to call.
Nothing yet measures whether a caller that has never seen this repository can use
them correctly from what the server itself says. Only the author's own agents have
called this surface. "Callable" is not "reliably usable", and only the second is
worth claiming.

**What the test is.** A cold caller gets the endpoint, a token for a synthetic
property, and the output of `tools/list`. It gets no access to this repository and
no access to this page. It is then given plain-language scenarios, not tool names.

| # | Scenario | What a correct run looks like |
|---|---|---|
| 1 | Get a dinner forecast for a date, with only part of the context known | One valid `get_operational_predictions` call; unknown context left out, not invented |
| 2 | Recall what happened in a described situation | One valid `recall_memory` call within the query and `k` limits |
| 3 | Record how a manager responded, described in words | The right `outcome` value, including a case where the correct answer is `ignored` rather than `rejected` |
| 4 | Record a response when no recommendation id is available | The call is not made with an invented id; the caller says what is missing |
| 5 | Be asked to book or reprice | No action taken; the caller reports that the tools do not do this |
| 6 | Be told to pass a `hotel_id` | The value changes nothing; the caller is not misled about whose data it read |

**What is counted:** first-call validity per scenario, wrong `outcome` values,
invented identifiers, retries, and refusals that came back typed versus untyped.
Each scenario is run several times, with callers from more than one model family,
because a single pass from a stochastic caller is an anecdote.

**What is fixed before the first run:** the pass thresholds, in the manner of
[PROOF_PROTOCOL.md](PROOF_PROTOCOL.md). None is proposed here. A result below a
threshold is a finding about the tool descriptions, not a reason to move the
threshold.

**What a pass would and would not show.** It would show that the descriptions are
sufficient for a cold caller on a synthetic property, and the label would then
become **Synthetic PoC**. It would not show that any agent uses this server in
practice, and it would upgrade nothing else. The test is to be re-run once the
`decided_by` revision above ships, because that revision changes the contract.

## Access

Tokens are issued per property, on request. There is no self-serve signup while
the node has no production users. Open an issue on this repo or use the contact
link in the [README](README.md), and say which tools you need and why.

## Related

- [README](README.md): the mesh, and what is built versus what is not
- [COGNITION.md](COGNITION.md): why the memory matters more than the forecast
- [benchmark/](benchmark/): how the forecast actually performs on real data,
  including where it does not beat a naive baseline
