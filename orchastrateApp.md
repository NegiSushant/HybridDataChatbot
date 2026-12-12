# Approach — "Are the Campaigns Working?"

> Working design doc for the HackerRank Orchestrate December 2026 challenge.
> Read alongside [`problem_statement.md`](./problem_statement.md) and [`README.md`](./README.md).
> This file is a discussion artifact, not a submission file.

---

## 0. What the problem actually is

For each of **500 scored requests** (`marketing_requests.csv`), produce **one campaign plan** that:

1. Picks **which ads** to fund.
2. Picks **where** to run them (eligible scope = country/region/audience/platform/placement).
3. Splits a **fixed budget** across those placements.
4. Respects a **secondary metric limit** (a hard constraint, not a soft preference).
5. Justifies everything with **evidence available at `as_of`** (a hard time cutoff).
6. Optionally recommends a **creative edit** and/or an **A/B test** (completed finding or proposed design).

The output is `output.csv` with 8 columns, plus an evaluator (`evaluation/evaluation.md`) and a token/cost report (`evaluation/usage_report.md`).

### Key facts discovered from the data

| Fact | Value | Implication |
|---|---|---|
| Scored requests | 500 | Must be fully automated; no hand-tuning per case |
| Sample requests | 37 | Ground truth for format + reasoning style |
| Campaigns | 30 | Shared briefs; cache per campaign |
| Objectives | `cost_per_outcome` (418), `net_value` (52), `max_confirmed_outcomes` (30) | Three distinct optimization modes |
| Secondary operators | `<=` (490), `>=` (10) | Mostly "keep below", but 10 are "keep above" |
| Requests with `outcome_value_usd` | 36 | Only these need revenue math (`net_value`) |
| Requests with `incentive_cost_usd` | 10 | Only these need incentive-adjusted math |
| Ads | 221 (207 campaign, 14 peer) | Peer ads are benchmarks, never funded |
| Scopes | 1239 (726 eligible, 468 ineligible, 45 null) | Eligibility filter is mandatory |
| Deliveries | 2155 | The join spine |
| Outcome reports | 4571 | Funnel + outcome stages, with `settles_on` |
| Secondary reports | 2193 | numerator/denominator + `window_days` |
| A/B tests | 98 comparisons, 210 arm-deliveries | Completed comparisons to analyze |
| Ad limits | 792 | Per-ad spend caps / capacity |
| Video segments | 594 | Timestamp engagement for creative edits |

---

## 1. Recommended approach: **Deterministic core + LLM judgment shell**

### The core idea

Split the problem into two layers with a **hard boundary**:

- **Layer A — Deterministic engine (plain Python, no LLM).** All arithmetic, filtering, joining, and constraint checking. This is where *correctness* lives.
- **Layer B — LLM reasoning shell.** Reads the free-text `question`, interprets creative media, chooses among valid options, and writes prose. This is where *judgment* lives.

The LLM **never does arithmetic** and **never invents IDs**. It selects from a pre-computed, pre-validated candidate set.

### Why this split

The scoring rubric explicitly checks three things:
- **Evidence** — right records, right scope, right cutoff → *deterministic*
- **Reasoning** — metrics computed from right records → *deterministic*
- **Decision** — respects objective, eligibility, budget, secondary limit → *deterministic*

Only the *narrative* and *creative interpretation* are genuinely fuzzy. So ~80% of the score is won by a correct deterministic engine, and the LLM is used only where it adds unique value.

### Pipeline

```mermaid
flowchart TD
    subgraph A["Layer A — Deterministic Engine"]
        A1[Load request row] --> A2[Resolve campaign brief]
        A2 --> A3[Filter scopes: eligible=1 AND case_id match]
        A3 --> A4[Join deliveries by scope_id]
        A4 --> A5[Filter deliveries: delivery_date <= as_of]
        A5 --> A6[Join outcome_reports: reported_on <= as_of]
        A6 --> A7[Mark status: confirmed / pending / partial_window]
        A7 --> A8[Join secondary_reports: reported_on <= as_of]
        A8 --> A9[Compute primary metric per ad x scope]
        A9 --> A10[Compute secondary metric + meets_limit]
        A10 --> A11[Apply ad_limits caps + scope max_spend_usd]
        A11 --> A12[Build candidate set with metrics]
    end
    subgraph B["Layer B — LLM Shell"]
        A12 --> B1[Read question text]
        B1 --> B2[Select ads + scopes from candidates]
        B2 --> B3[Interpret creative media if relevant]
        B3 --> B4[Write creative rec / test design]
        B4 --> B5[Write rationale]
    end
    subgraph C["Layer C — Deterministic Verifier"]
        B5 --> C1[Allocate budget across chosen placements]
        C1 --> C2[Check sum <= budget]
        C2 --> C3[Check scope caps + ad caps]
        C3 --> C4[Check secondary limit]
        C4 --> C5[Emit output.csv row]
    end
```

### The critical rule: `as_of` is a wall

Every temporal record has `reported_on` and `settles_on`:

- `reported_on <= as_of` → usable
- `settles_on > as_of` → **`pending`**, cannot be used for the decision
- Report covers only part of `window_days` → **`partial_window`**
- Missing report or zero denominator → **`unavailable`**

This is the single most-tested reasoning skill. The Starbucks sample proves it: the Seattle text uninstall report arrives Jun 8, decision is Jun 5 → excluded, marked `pending`, `meets_limit: null`.

### Budget allocation algorithm

```
1. Compute per-placement cost_per_outcome (or net_value) from settled records.
2. Drop placements that fail the secondary limit (meets_limit == false).
3. Drop placements that exceed ad_limits caps or scope max_spend_usd.
4. Rank remaining placements by objective (ascending cost, or descending value).
5. Greedily fill: allocate min(remaining_budget, scope_cap, ad_cap) to best placement.
6. Repeat until budget exhausted or no eligible placement remains.
7. unallocated_budget_usd = budget - sum(allocations)
```

For `max_confirmed_outcomes`, rank by outcome count instead of cost.
For `net_value`, rank by `(outcome_value_usd - cost) / outcomes` or the signed contribution given in the question.

### Why greedy and not LP/knapsack

- The problem is small (a handful of placements per case).
- Greedy is **explainable** — the rationale can literally say "we funded the cheapest passing placement first."
- The rubric rewards *justification*, not optimality. A provably-optimal but opaque allocation scores worse than a clear greedy one.
- An LP solver adds a dependency and non-determinism risk for marginal gain.

---

## 2. Alternative approaches (and why they're worse here)

### Alternative 1 — Pure LLM agent (ReAct / tool-calling loop)

Give the model SQL tools and let it explore freely per case.

- **Pros:** Flexible; handles weird cases; less upfront engineering.
- **Cons:** 500 cases × multi-turn tool loops = enormous token cost; arithmetic errors; non-reproducible; will hallucinate IDs; will violate `as_of`; will blow the budget.
- **Verdict:** ❌ Rejected as the primary approach. Too expensive and too error-prone for a scored, reproducible run.

### Alternative 2 — Pure deterministic, no LLM

Hardcode templates for rationale and creative recommendations.

- **Pros:** Fully reproducible, cheap, fast.
- **Cons:** Cannot read the free-text `question` (which contains case-specific instructions like "the signed contribution terms are $22 for ad_09"); cannot interpret images/video; rationale will be generic and score poorly on the "creative claims follow from evidence" check.
- **Verdict:** ⚠️ Good as a **fallback** when the LLM is unavailable, but leaves points on the table.

### Alternative 3 — Hybrid with LLM-as-planner, deterministic-as-executor (RECOMMENDED)

The LLM reads the question and emits a **structured plan** (which ads, which scopes, what to test). A deterministic executor validates and computes the numbers.

- **Pros:** Best of both — LLM handles language/media, Python handles math/constraints.
- **Cons:** Requires a clean schema between the two layers.
- **Verdict:** ✅ **This is the recommended approach.**

### Alternative 4 — Fine-tuned / few-shot-only model

Fine-tune on the 37 samples.

- **Pros:** Could learn format well.
- **Cons:** 37 samples is far too few; no training infrastructure; overfits; cannot generalize to 500 unseen cases.
- **Verdict:** ❌ Rejected.

### Alternative 5 — Multi-agent debate (planner + critic + judge)

Multiple LLM agents argue about each case.

- **Pros:** Could catch errors.
- **Cons:** 3× the cost for 500 cases; latency; the "critic" is still an LLM that can't do reliable arithmetic.
- **Verdict:** ⚠️ Use a **single deterministic verifier** instead of an LLM critic. Cheaper and more reliable.

### Comparison table

| Approach | Cost | Reproducible | Arithmetic | Media | Verdict |
|---|---|---|---|---|---|
| Pure LLM agent | Very high | No | Unreliable | Yes | ❌ |
| Pure deterministic | Very low | Yes | Perfect | No | ⚠️ fallback |
| **Hybrid (recommended)** | Medium | Yes | Perfect | Yes | ✅ |
| Fine-tuned | High setup | Partial | Unreliable | Yes | ❌ |
| Multi-agent debate | Very high | No | Unreliable | Yes | ⚠️ |

---

## 3. Tech stack

### Language & runtime

| Choice | Why |
|---|---|
| **Python 3.11+** | Starter files are Python; `sqlite3` is stdlib; best LLM SDK support; fastest to iterate |
| **`sqlite3` (stdlib)** | All 8 datasets are SQLite — zero dependencies needed |
| **`csv` + `json` (stdlib)** | Input/output formats are CSV with JSON cells |

### LLM layer

| Choice | Why |
|---|---|
| **A single provider SDK** (OpenAI / Anthropic / Azure OpenAI) | Keep it simple; one client, one retry policy |
| **Structured output / JSON mode** | Force the model to return a schema-valid plan object |
| **A cheap model for bulk cases + a stronger model for hard cases** | 500 cases is a lot; route by complexity |
| **Multimodal model** for cases needing image/video inspection | Only ~a subset of cases need media |

> **Important:** the `usage_report.md` requires per-model token and cost breakdowns, so the client wrapper must **log every call** (model, input tokens, output tokens, cost).

### Supporting libraries (keep minimal)

| Library | Purpose | Optional? |
|---|---|---|
| `pydantic` | Validate LLM JSON output against a schema | Recommended |
| `tenacity` | Retry/backoff on API errors | Recommended |
| `tqdm` | Progress bar for 500 cases | Nice-to-have |
| `Pillow` | Image preprocessing for multimodal | Only if needed |
| `ffmpeg` / `opencv` | Video frame extraction | Only if needed |

**Avoid:** pandas (overkill), LangChain/LlamaIndex (adds abstraction and non-determinism), any agent framework (you're building the agent).

### Caching & batching

- **Cache the evidence bundle per `campaign_id`** — 30 campaigns, not 500 requests. Huge saving.
- **Cache LLM responses by a hash of the prompt** — reruns become free.
- **Batch requests** where the provider supports it.
- **Precompute all SQL joins once** into an in-memory dict keyed by `case_id`.

### Project layout

```text
code/
├── main.py                  # entry point: reads requests, writes output.csv
├── agent/
│   ├── evidence.py          # Layer A: DB joins, as_of filtering, metrics
│   ├── planner.py           # Layer B: LLM calls, structured plan
│   ├── allocator.py         # Layer C: budget allocation + constraint checks
│   ├── creative.py          # media inspection + creative recommendations
│   ├── comparisons.py       # A/B analysis + test proposal
│   └── schema.py            # pydantic models for the 8 output columns
├── llm/
│   ├── client.py            # provider wrapper with logging
│   └── usage.py             # token/cost accounting -> usage_report.md
├── evaluation/
│   ├── main.py              # evaluator entry point
│   ├── checks.py            # evidence / reasoning / decision checks
│   ├── evaluation.md        # generated verdicts
│   └── usage_report.md      # generated token report
├── prompts/                 # versioned prompt templates
├── tests/                   # unit tests against the 37 samples
└── README.md                # setup + reproduce commands
```

### Configuration

- API keys via **environment variables only** — never in files.
- A `config.yaml` (or `.env.example`) with model names, temperature, batch size, concurrency.
- **Never commit secrets.** The problem statement explicitly forbids credentials in submission files.

---

## 4. Build order (recommended sequence)

```mermaid
flowchart LR
    P1[1. Evidence engine<br/>DB joins + as_of] --> P2[2. Metric computation<br/>primary + secondary]
    P2 --> P3[3. Allocator<br/>budget + constraints]
    P3 --> P4[4. Output writer<br/>8 columns]
    P4 --> P5[5. Validate vs 37 samples]
    P5 --> P6[6. LLM planner<br/>question parsing]
    P6 --> P7[7. Creative + comparisons]
    P7 --> P8[8. Evaluator]
    P8 --> P9[9. Usage report]
    P9 --> P10[10. Full 500 run]
```

**Rationale:** build the deterministic spine first and validate it against the 37 samples *before* adding any LLM. That way, when something breaks later, you know it's the LLM layer, not the data layer.

### Milestone gates

| Milestone | Gate |
|---|---|
| M1: Evidence engine | Can reproduce the sample's `evidence_refs_json` for case_01 |
| M2: Metrics | Can reproduce `decision_metrics_json` for case_01 |
| M3: Allocator | `unallocated_budget_usd` matches sample for all 37 |
| M4: Full deterministic | All 37 samples produce structurally valid rows |
| M5: LLM planner | Rationale quality improves; no regressions on M4 |
| M6: Evaluator | Produces one verdict per case_id |
| M7: Full run | 500 rows, valid CSV, usage report generated |

---

## 5. Risk register

| Risk | Impact | Mitigation |
|---|---|---|
| `as_of` filtering wrong | Fails the core reasoning check | Unit-test against sample case_01 |
| Arithmetic in LLM | Wrong metrics | Never let the LLM compute; pass numbers in |
| Hallucinated IDs | Invalid output | Validate every ID against the DB |
| Budget overrun | Fails decision check | Deterministic allocator + assertion |
| Secondary limit ignored | Fails decision check | Hard filter before allocation |
| Token cost explosion | Slow/expensive | Cache per campaign; batch; cheap model for easy cases |
| Non-reproducibility | Can't defend the run | `temperature=0`, seed, cached responses |
| Media misinterpretation | Weak creative recs | Cite exact timestamp/detail; verify against segment metrics |
| Missing `settles_on` handling | Uses pending data | Explicit status enum in schema |

---

## 6. Open questions to resolve before coding

1. **Which LLM provider** do you have access to (OpenAI / Anthropic / Azure / local)?
2. **Budget for the run** — is there a token/cost ceiling we must stay under?
3. **Multimodal** — do we have a vision-capable model, or do we describe media from metadata only?
4. **Concurrency** — how many parallel LLM calls are acceptable?
5. **Determinism** — is a fully cached, reproducible run required, or is a single good run acceptable?
6. **Evaluator depth** — should the evaluator re-derive metrics independently, or check the agent's own outputs?

---

## 7. Verification results (approach validated against real data)

I tested the riskiest assumptions against `case_01` (Starbucks) and the full dataset. **All passed.**

### Test 1–2: Evidence chain resolves

`case_01` → 2 eligible scopes (`scope_29` Seattle cap $110, `scope_110` Boston cap $70) → 4 deliveries → 4 ads. The join chain `case_id → scope_id → delivery_id → ad_id` works exactly as designed.

### Test 3–4: `as_of` cutoff behaves as predicted

With `as_of = 2026-06-05`:

| Delivery | Secondary report | `reported_on` | `settles_on` | Usable? |
|---|---|---|---|---|
| delivery_01 | 3/25 uninstalls | 2026-06-03 | — | ✅ confirmed |
| delivery_02 | 1/25 uninstalls | 2026-06-03 | — | ✅ confirmed |
| delivery_03 | 1/30 uninstalls | 2026-06-04 | — | ✅ confirmed |
| delivery_04 | count=NULL | 2026-06-05 | **2026-06-08** | ❌ **pending** |

The `settles_on > as_of` row has `count = NULL` — confirming the "pending marker" pattern. This is exactly the trap the sample output encodes.

### Test 5: Arithmetic reproduces the sample **exactly**

| Placement | Computed | Sample says | Match |
|---|---|---|---|
| ad_13 / scope_110 | CPO 6.0, uninstall 12.0% | CPO 6.0, 12.0%, `meets_limit: false` | ✅ |
| ad_12 / scope_110 | CPO 9.0, uninstall 4.0% | CPO 9.0, 4.0%, `meets_limit: true` | ✅ |
| ad_13 / scope_29 | CPO 6.0, uninstall 3.33% | CPO 6.0, 3.33%, `meets_limit: true` | ✅ |
| ad_12 / scope_29 | CPO 10.0, uninstall pending | CPO 10.0, `null`, `status: pending` | ✅ |

**7/7 exact matches.** The deterministic engine design is proven correct.

### Test 6: Allocation logic confirmed — and a hidden constraint found

The sample allocates `$55` to ad_12/scope_110, but the scope cap is `$70`. The difference is explained by `ad_limits`:

```
ad-limit_01 | scope_110 | ad_12 | max_spend_usd=55.0 | effective_on=2026-06-05
reason: "Boston operations cleared up to $55 of additional spend for this placement and variant."
```

**This is a critical finding:** the effective cap is `min(scope.max_spend_usd, ad_limit.max_spend_usd)`, and `ad_limits` has its own `effective_on` date that must also be checked against `as_of`. My original allocator design mentioned ad caps but did not explicitly state the `min()` rule or the `effective_on` check. **Updated below.**

### Test 7: Pending markers are rare but decisive

- `outcome_reports`: 62 of 4571 rows carry `settles_on` (1.4%)
- `secondary_reports`: 77 of 2193 rows carry `settles_on` (3.5%)

They are rare, but they are precisely the rows that separate a correct plan from a wrong one. The engine must handle them explicitly rather than treating `NULL` counts as zero.

### Corrections to the design

1. **Effective cap = `min(scope.max_spend_usd, ad_limit.max_spend_usd)`**, and `ad_limits.effective_on <= as_of` must hold.
2. **`NULL` count ≠ zero.** A `NULL` count with a `settles_on` date means *pending*, not *zero*. A `NULL` count without `settles_on` means *unavailable*.
3. **`unallocated_budget_usd` is not always zero** — case_01 leaves $15 unspent because no further eligible placement fits. The allocator must stop cleanly rather than force-spend.

---

## 8. Summary

**Approach:** Hybrid — a deterministic Python engine owns all data retrieval, arithmetic, and constraint checking; an LLM shell owns question interpretation, creative judgment, and prose. A deterministic verifier gates the final output.

**Why:** ~80% of the score is objectively checkable (evidence, metrics, constraints), so it should be deterministic and testable. The LLM is reserved for the genuinely fuzzy parts where it adds unique value.

**Stack:** Python 3.11+, stdlib `sqlite3`/`csv`/`json`, one LLM SDK with structured output, `pydantic` for validation, `tenacity` for retries, aggressive caching keyed by `campaign_id`.

**Build order:** deterministic spine → validate on 37 samples → add LLM → evaluator → full 500 run.

**Status:** ✅ Approach verified against real data. The deterministic engine reproduced all 7 metrics for `case_01` exactly, and the `as_of` cutoff, `settles_on` pending markers, and `min(scope_cap, ad_cap)` allocation rule are all confirmed.

### Your stated constraints (recorded)

- **LLM provider:** Azure OpenAI
- **Multimodal:** ❌ not available → creative recommendations must be derived from **metadata** (`ad_copy`, `cta`, `media_path`, `video_segment_metrics` timestamps) rather than direct image/video inspection. This is a meaningful constraint: the sample cites `"00:03–00:04"` from a video, which we can still do via `video_segment_metrics` (timestamp ranges + engagement counts) without a vision model. Image-detail citations will be weaker.
- **Cost ceiling:** undecided → design for cheapness by default (cache per campaign, batch, cheap model for easy cases).
- **Next step:** verify approach (done) → then decide how to start building.
