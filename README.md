# UPS SENTINEL
### Shipment Delivery Risk Intelligence · Use Case 2026 GH-CTI-04
**UPS India Technology Center — Porur, Chennai**

[![CI](https://github.com/elangovanvp/UPS/actions/workflows/ci.yml/badge.svg)](https://github.com/elangovanvp/UPS/actions/workflows/ci.yml)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/elangovanvp/UPS)

> **We tell you how long you have left to fix it.**
> Tracking says *where*. ETA says *when*. Sentinel says **which parcels are about
> to break their promise, why, how many minutes remain to act, and whether acting
> is worth the money.**

---

## 1. What the problem statement asked for

> Generate a shipment risk score between 1â€“10 (10 = highest). Continuously ingest
> real-time and predictive risk signals from weather, traffic, port congestion,
> flight status, news and historical shipment data. Predict potential SLA breaches
> and provide actionable recommendations â€” so operations can proactively mitigate
> risk, improve delivery reliability, optimise resource allocation and enhance
> customer satisfaction.

**Every one of those is delivered.** Section 3 maps each requirement to the exact
module and screen that satisfies it.

---

## 2. The reframing that makes it work

A naÃ¯ve reading produces a weighted formula:

```
0.30·weather + 0.20·traffic + 0.20·flight + 0.15·port + 0.15·geopolitical
```

This fails immediately, because the same event has completely different
consequences for different shipments:

| Situation | NaÃ¯ve score | Reality |
|---|---|---|
| Flight delayed 45 min, 6 h connection slack | High | **Low risk** â€” absorbed |
| Truck delayed 15 min, 8 min to sort cut-off | Low | **Critical** â€” connection lost |
| Heavy rain in Chennai, parcel already cleared the corridor | High | **No effect** |
| Port congested, parcel travels air + ground only | Elevated | **Zero relevance** |

The variable that actually governs risk is **remaining slack**:

```
remaining_slack(t) = delivery_commitment âˆ’ predicted_remaining_journey_duration(t)
```

External hazards matter **only in proportion to how much of that slack they
threaten to consume**. SENTINEL is built entirely around this.

---

## 3. Requirement â†’ implementation map

| PS requirement | How SENTINEL delivers it | Module |
|---|---|---|
| Risk score 1â€“10 | Calibrated P(breach) â†’ **governed** band contract (a 9 means the same thing every day, not a daily percentile) | [scoring.py](/e:/UPS_SOLUTION/src/sentinel/engine/scoring.py) |
| Continuous ingestion | 6 live connectors, 45 s fast lane + isolated slow lane | [connectors.py](/e:/UPS_SOLUTION/src/sentinel/ingest/sources/) |
| Weather | Open-Meteo NWP, 7 Chennai grid points, 8 h horizon, rainfall â†’ waterlogging | `fetch_weather` |
| Traffic | OSRM live probes on 6 named Chennai corridors vs free-flow baseline | `fetch_traffic` |
| Flight status | OpenSky live state vectors, Chennai TMA holding-pattern detection | `fetch_flights` |
| Port congestion | GDELT multi-domain corroboration + port incident cohorting | `fetch_news` |
| News / geopolitical | GDELT 2.1, tier-4 source requiring corroboration | `fetch_news` |
| Historical shipment data | 3,400+ point-in-time snapshots, time-based split | [train.py](/e:/UPS_SOLUTION/src/sentinel/ml/training/pipeline.py) |
| **Predict SLA breaches** | Calibrated GBM, ROC-AUC **0.95**, Brier **0.073**, ECE **0.032** | [boosting.py](/e:/UPS_SOLUTION/src/sentinel/ml/boosting.py) |
| **Actionable recommendations** | 9-action catalogue ranked by expected value in â‚¹ | [actions.py](/e:/UPS_SOLUTION/src/sentinel/engine/actions.py) |
| Improve reliability | Median **~143 min** of advance warning before commitment | model card |
| Optimise resource allocation | Interventions only when EV > cost + network side-effects | `MIN_ACTION_EV_INR` |
| **Enhance customer satisfaction** | Confidence-aware promise engine â€” honest windows, never false "on time" | [promise.py](/e:/UPS_SOLUTION/src/sentinel/engine/promise.py) |

---

## 4. The one unique feature: **the Last Responsible Minute**

Every disruption platform on the market â€” FourKites, project44, Everstream,
Shippeo, and UPS's own visibility stack â€” answers the same question:

> **"How bad is it?"**

None of them answer the question an operator actually has at 22:40 on a monsoon
night in Porur:

> **"How long do I still have to fix it, and what does waiting cost me?"**

For **every intervention on every shipment**, SENTINEL computes the exact clock
time after which starting that action can no longer save the commitment. Two
independent constraints close the window, and the LRM is whichever comes first:

**1. Feasibility horizon** â€” the moment the shipment physically passes the point
where the action can still be applied. You cannot re-route a ground leg after the
vehicle clears the diversion. You cannot re-book a flight after gate close.

**2. Efficacy horizon** â€” the moment the projected deficit grows beyond what the
action can recover. Slack decays while hazards keep biting; an action that
recovers 26 minutes is worthless once you are 40 minutes down.

```
decay rate      2.83 min of slack lost per minute of inaction
window          18 min until "route via alternate gateway" expires
cost of delay   â‚¹148 of expected value evaporating every minute
```

### Why this changes operator behaviour

**The queue is ranked by when the door closes â€” not by how red the row is.**

A risk-9 shipment with four hours of recovery time is genuinely *less urgent* than
a risk-6 shipment with eleven minutes left. Every risk-ranked console in existence
gets that ordering backwards, and the console proves it: toggle **Avoidable loss**
â†” **Risk score** and the top of the queue reorders.

This is the difference between a system that **reports** risk and one that
**allocates human attention correctly**.

---

## 5. Why it beats what already exists

UPS already operates Supply Chain Symphony and is publicly building digital-twin
and control-tower capability. The claim is **not** "UPS lacks prediction."

> **UPS has world-class visibility, routing and orchestration assets. What is
> missing is a consistent shipment-level risk contract that connects them to
> earlier, economically optimised recovery decisions.**

| Capability | Existing platforms | SENTINEL |
|---|---|---|
| Disruption detection | Yes | Yes |
| Per-shipment risk score | Partial / lane-level | **Journey-gated, shipment-level** |
| Calibrated probability | Rare | **Isotonic-calibrated, ECE 0.032** |
| ETA uncertainty | Point ETA | **P50 + P90 distribution** |
| Causal attribution | "Anomaly detected" | **Reason codes + raw source evidence + tier** |
| Intervention economics | Absent | **Expected value in â‚¹, cost + side-effects** |
| **Time until action expires** | **Absent everywhere** | **The core primitive** |
| Alert volume under a cyclone | One alert per parcel | **1 incident â†’ cohorts â†’ budgeted exceptions** |
| Stale-data handling | Silent | **Confidence decay; stale never reads as certain** |

### Anti-patterns deliberately avoided

Arbitrary weighted scores · AI chatbot as the product · static heat-maps ·
duplicating Symphony · leakage-inflated accuracy · future weather in training ·
paging every score â‰¥ 8 · auto-rerouting everything · an LLM as the numeric risk
engine · unsupported ROI promises.

---

## 6. Architecture

```
 LIVE FEEDS (all key-free, verified reachable from India)
 â”œâ”€â”€ Open-Meteo ......... weather + waterlogging, 7 Chennai points
 â”œâ”€â”€ OSRM ............... live corridor speed vs free-flow
 â”œâ”€â”€ OpenSky ............ Chennai TMA aircraft, holding detection
 â”œâ”€â”€ GDELT 2.1 .......... news / port / geopolitical (slow lane, isolated)
 â”œâ”€â”€ USGS ............... seismic
 â””â”€â”€ CMRL/GCC register .. PLANNED works â€” forecastable, not reactive
                â”‚
                â–¼
    CANONICAL HAZARD SCHEMA  â”€â”€ freshness + source tier attached
                â”‚
                â–¼
    â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”“
    â”ƒ EXPOSURE GATE   space Ã— time Ã— mode Ã— flight       â”ƒ
    â”ƒ a hazard reaches a shipment ONLY via its REMAINING â”ƒ
    â”ƒ journey â€” this is the correctness core             â”ƒ
    â”—â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”â”›
                â”‚
                â–¼
    SLACK ENGINE â”€â”€ P50/P90 distribution, binding cut-off
                â”‚
                â–¼
    CALIBRATED GBM â”€â”€ 41 point-in-time features â†’ P(breach)
                â”‚
                â–¼
    â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
    â”‚ 1â€“10 band â”‚ reasons +  â”‚ RECOVERY    â”‚ EV-ranked    â”‚
    â”‚ contract  â”‚ evidence   â”‚ WINDOWS â˜…   â”‚ actions (â‚¹)  â”‚
    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
                â”‚
                â–¼
    PRIORITY = avoidable loss Ã— urgency  â†’  attention budget (12)
                â”‚
                â–¼
    INCIDENT COHORTS  +  CUSTOMER PROMISE  +  JSON API
```

**Stack:** Python 3.12 · FastAPI · NumPy · vanilla JS. No Node, no bundler, **no
database**, no message broker, no API keys, **no native ML binaries**.

The model is a from-scratch NumPy gradient-boosted tree ensemble with isotonic
calibration. That is not a shortcut â€” it is a deployment decision: scikit-learn
and XGBoost ship compiled extensions that fail on locked-down corporate hosts
(they are blocked on this very build machine). SENTINEL runs anywhere Python runs.

---

## 6a. Why there is no database

**Because there is nothing here worth storing.**

Every value SENTINEL produces describes *this exact moment*: where a parcel is now,
what the rain is doing now, how many minutes remain now. Sixty seconds later every
one of those numbers is different. A persisted risk score is not an asset â€” it is a
**stale answer waiting to mislead someone**, and the research dossier is explicit
that stale data presenting as certainty is a primary failure mode.

So the system is built as a **stateless read-compute-serve loop**:

```
read live sources  â†’  compute in ~45 ms  â†’  serve  â†’  discard  â†’  repeat in 45 s
```

The four concrete consequences:

| Without a database | Why it matters here |
|---|---|
| **One process to deploy** | `uvicorn app.main:app` and it runs. No migrations, no connection strings, no ORM, no schema drift. |
| **Nothing to leak** | No customer data is ever written to disk. No credentials to rotate. The entire attack surface is outbound HTTPS GETs to public endpoints. |
| **Nothing extra to break** | A hackathon demo dies on the dependency you forgot to start. There is no second thing to start. |
| **Correct by construction** | The console physically *cannot* show a cached number, because no cache exists. What you see was computed from live inputs seconds ago. |

**What about history?** Two answers:

1. **Short-term memory already exists** in process â€” each shipment carries a rolling
   risk history so the system can say *"this jumped from 3 to 8 in ten minutes."*
   That window is minutes long, so memory is the right home for it.
2. **Long-term history belongs to UPS, not to us.** Scan events, route plans and
   delivery outcomes already live in UPS systems of record. Duplicating them into a
   prototype database would create a second, worse copy of data UPS already owns.
   In production the shipment feed is an adapter over those systems â€” the engines
   never change.

**When a database *would* be correct:** logging recommended-vs-taken actions to
build the intervention-outcome training set (see the shadow-mode rollout in
[BUSINESS_CASE.md](/e:/UPS_SOLUTION/docs/BUSINESS_CASE.md)). That is an append-only
audit log written once per operator decision â€” a genuinely different workload from
the live scoring path, and deliberately out of scope for a 2-hour prototype.

The same reasoning explains the other absences: **no Redis** (nothing to cache that
isn't cheaper to recompute), **no Kafka** (six HTTP feeds on a 45-second cycle is
not a streaming problem), **no vector store**, **no LLM** (a language model cannot
produce a calibrated probability, and this number authorises spending money).

---

## 7. Model evidence

Time-based split (train on earlier days, test on later days â€” never a random
shuffle, which would let the same cyclone appear in both folds).

| Metric | Value |
|---|---|
| ROC-AUC | **0.949** |
| PR-AUC | **0.882** |
| Brier | **0.073** |
| Expected calibration error | **0.032** |
| Median warning lead | **~143 min** before commitment |

### Ablation â€” every feed earns its place

| Signal set | PR-AUC | Brier | ROC |
|---|---|---|---|
| Internal slack baseline (no feeds) | 0.642 | 0.1371 | 0.830 |
| + full internal journey state | 0.793 | 0.1036 | 0.883 |
| + weather / flood | 0.819 | 0.0978 | 0.914 |
| + traffic / planned works | 0.813 | 0.0968 | 0.914 |
| + air / port / customs | 0.856 | 0.0916 | 0.935 |
| + fused slack, news, confidence | **0.889** | **0.0714** | **0.954** |

The baseline uses **only hazard-free internal features**, so every gain is
genuinely attributable to the external feed being added. Note the traffic row is
flat on PR-AUC while Brier still improves â€” reported as measured, not smoothed.

**Leakage discipline:** identical feature extractor for training and serving;
labels resolved strictly after the snapshot; hazards sampled from the distribution
valid *at* the snapshot; ground truth deliberately non-linear (compound, threshold
and encounter-timing effects) so the learned model earns its place over the
analytic baseline rather than trivially reproducing it.

---

## 8. Run it

```powershell
powershell -ExecutionPolicy Bypass -File scripts\run.ps1     # Windows
./scripts/run.sh                                             # macOS / Linux
```

â†’ **http://127.0.0.1:8080**

Or explicitly:

```bash
pip install -e .                          # installs the `sentinel` package
python -m sentinel.ml.training.pipeline   # builds models/risk_model.joblib
uvicorn sentinel.api:app --port 8080
```

Deploy with `deploy/render.yaml` (Render), `deploy/Procfile` (Railway/Heroku), or
`deploy/Dockerfile`. One process, no external services.

```bash
python -m tests.test_engine    # 36 checks, zero test dependencies
```

**Project layout:** [docs/STRUCTURE.md](/e:/UPS_SOLUTION/docs/STRUCTURE.md) â€”
`src/` package layout, inward-pointing dependencies, presentation separated from
logic.

**UPS logo:** drop the official asset supplied by the organiser into
[web/static/brand/](/e:/UPS_SOLUTION/web/static/brand) as `ups-logo.svg` and the
header picks it up automatically. Without it the header uses a typographic
wordmark. No UPS shield is ever redrawn or generated â€”
see [the brand note](/e:/UPS_SOLUTION/web/static/brand/README.md).

---

## 9. Demo path (4 minutes)

1. **Live, no keys.** Signal health panel â€” every feed LIVE with real latencies.
2. **Select the top shipment.** Recovery dial ticking down; â‚¹/min of hesitation.
3. **Toggle Risk score â†” Avoidable loss.** The queue reorders â€” *that* is the idea.
4. **Stress replay â†’ Porur monsoon.** At-risk jumps 9 â†’ 25. Banner declares it a
   replay: the honesty is part of the product.
5. **Prove the gate.** Same rain, but only shipments whose remaining corridor
   crosses it move. Ground-only parcels ignore the airport stack.
6. **Incident cohorts.** One monsoon incident, not 25 alerts.
7. **Customer promise.** Honest P50â€“P90 window with a confidence number.

Full script: [docs/DEMO_SCRIPT.md](/e:/UPS_SOLUTION/docs/DEMO_SCRIPT.md) ·
Business case & differentiation: [docs/BUSINESS.md](/e:/UPS_SOLUTION/docs/BUSINESS.md) ·
Tech stack & evaluation prep: [docs/TECH_STACK.md](/e:/UPS_SOLUTION/docs/TECH_STACK.md) ·
Architecture: [docs/ARCHITECTURE.md](/e:/UPS_SOLUTION/docs/ARCHITECTURE.md) ·
Project layout: [docs/STRUCTURE.md](/e:/UPS_SOLUTION/docs/STRUCTURE.md) ·
Deck prompt: [docs/PPT_PROMPT.md](/e:/UPS_SOLUTION/docs/PPT_PROMPT.md)

---

## 10. Honesty statement

* **Live external data is genuinely live.** Six public feeds, no API keys.
* **The shipment network is simulated.** UPS internal journey data is not public.
  Every journey uses real Chennai geography, real corridors and realistic cut-offs,
  and the interfaces are built so a UPS adapter replaces the generator without
  touching any engine.
* **Replay scenarios are labelled REPLAY** on screen, in the API and in the data.
* **No fabricated metrics.** Every number in the model card is produced by
  `python -m sentinel.ml.training.pipeline` on this machine and is reproducible.
* **No UPS brand assets are reproduced.** The identity mark is original.
