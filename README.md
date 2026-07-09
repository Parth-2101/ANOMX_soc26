# Anom-X — Real-Time FX Behavioural Anomaly Engine
> Flags suspicious client-portal and trading-terminal activity, produces plain-language risk narratives for each flagged user, and exposes everything through a FastAPI service layer.

---

## Contents

1. [How It Fits Together](#1-how-it-fits-together)
2. [Repo Layout](#2-repo-layout)
3. [Getting It Running](#3-getting-it-running)
4. [Pipeline Commands](#4-pipeline-commands)
5. [API Surface](#5-api-surface)
6. [Features Used by the Models](#6-features-used-by-the-models)
7. [Why These Models](#7-why-these-models)
8. [How Well It Performs](#8-how-well-it-performs)
9. [Explaining an Alert](#9-explaining-an-alert)
10. [Streaming Mode](#10-streaming-mode)
11. [Known Trade-offs & Open Items](#11-known-trade-offs--open-items)

---

## 1. How It Fits Together

```
┌──────────────────────────────────────────────────────────────────────┐
│                          RAW DATA                                    │
│  Synthetic generator writes portal_events / trade_events / labels    │
│  (labels kept in a separate file — never touch the training path)    │
└────────────────────────────┬─────────────────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────────────────┐
│                    FEATURE BUILD                                      │
│  Per-user vectors, 40+ dimensions: activity rates, z-scored drift,   │
│  PnL volatility, instrument concentration (HHI), dormancy signals    │
└──────────────┬──────────────────────────────┬────────────────────────┘
               │                              │
┌──────────────▼──────────┐      ┌────────────▼────────────────────────┐
│   ISOLATION FOREST       │      │   BOTTLENECK AUTOENCODER            │
│   (baseline, sklearn)    │      │   (advanced, trained on normal      │
│   RobustScaler, auto     │      │   users only; reconstruction error) │
│   contamination          │      │                                      │
└──────────────┬──────────┘      └────────────┬────────────────────────┘
               │                              │
┌──────────────▼──────────────────────────────▼────────────────────────┐
│                    SCORE BLENDING                                     │
│  Even weighting between the two models, OR-logic flagging             │
│  (either model flagging a user is enough), gaps filled with           │
│  per-model mean rather than zero                                      │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────────┐
│                    RULE-BASED NARRATIVES                              │
│  ~25 percentile-based rules turn triggered features into readable    │
│  text; thresholds are learned from the training split only           │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────────────┐
│                    ALERTING                                           │
│  JSON lines out to disk; LOW / MEDIUM / HIGH / CRITICAL tiers        │
│  driven by the blended risk score                                    │
└──────────────────────────┬───────────────────────────────────────────┘
                           │
       ┌───────────────────┴──────────────────────┐
       │                                          │
┌──────▼──────────────────┐         ┌─────────────▼──────────────────┐
│  REST LAYER               │         │  STREAMING SIM                  │
│  FastAPI / uvicorn         │         │  Generator-driven event feed,   │
│  health / score / predict  │         │  scores recomputed every 1000   │
│  / alerts / per-user risk  │         │  events                          │
└─────────────────────────┘         └────────────────────────────────┘
```

Every layer — batch job, streaming loop, and the API — shares a single instance of the feature builder, both detectors, the explainer, and the alert writer, so behaviour stays identical across entry points.

---

## 2. Repo Layout

```
forex_anomaly/
│
├── main.py                    # CLI entry (generate / train / evaluate / stream / run)
│
├── src/
│   ├── data_generator.py      # synthetic event generation, UUID-keyed, leakage-free
│   ├── feature_engineering.py # per-user feature vectors
│   ├── model.py               # Isolation Forest + RobustScaler
│   ├── autoencoder.py         # bottleneck autoencoder, NumPy implementation
│   ├── evaluator.py           # metrics, ensembling, ground-truth loading
│   ├── explainability.py      # rule-based narrative generator
│   ├── alert_system.py        # alert construction + JSONL persistence
│   ├── streamer.py            # event streamer + streaming pipeline
│   └── api.py                 # FastAPI app
│
├── configs/
│   └── config.yaml            # hyperparameters + paths
│
├── data/                      # produced at runtime, not committed
├── models/                    # saved artefacts, not committed
└── requirements.txt
```

---

## 3. Getting It Running

**Requirements:** Python 3.10 or newer, pip.

Set up an isolated environment:

```bash
python -m venv venv
source venv/bin/activate        # macOS / Linux
venv\Scripts\activate           # Windows
```

Install dependencies:

```bash
pip install -r requirements.txt
```

`requirements.txt` should contain roughly:

```
pandas>=2.0
numpy>=1.24
scikit-learn>=1.3
pyarrow>=12.0
pyyaml>=6.0
fastapi>=0.110
uvicorn[standard]>=0.27
pydantic>=2.0
```

Add a `configs/config.yaml`:

```yaml
data_generation:
  n_normal_users: 1000
  n_anomalous_users: 80
  events_per_normal_user: 50
  start_date: "2024-01-01"
  end_date: "2024-03-31"
  output_path: "data/events.parquet"

model:
  model_path: "models/isolation_forest.pkl"
  scaler_path: "models/scaler.pkl"
  n_estimators: 200
  contamination: "auto"
  max_samples: "auto"
  random_state: 42

alerts:
  risk_score_threshold: 0.60
  output_path: "data/alerts.jsonl"
```

---

## 4. Pipeline Commands

Everything routes through `main.py`:

```bash
python main.py generate   # build synthetic events (50k+)
python main.py train      # features + train both models
python main.py evaluate   # score held-out test set, both models + ensemble
python main.py stream     # run the simulated streaming loop
python main.py run        # do all of the above in sequence
```

> If any source data file changes, re-run `generate → train → evaluate`. Saved `.pkl` artefacts from an older run won't match the new UUID-keyed user IDs.

Start the API:

```bash
python -m uvicorn src.api:app --reload --host 0.0.0.0 --port 8000
```

Quick check:
```bash
curl http://localhost:8000/health
curl http://localhost:8000/alerts
```

---

## 5. API Surface

Every response follows the same envelope:
```json
{ "status": "ok" | "error", "data": ..., "message": "..." }
```

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/health` | liveness + model load state |
| POST | `/score` | score a known `user_id` from stored features |
| POST | `/predict` | score a raw feature vector directly |
| POST | `/score/batch` | score several `user_id`s at once |
| GET | `/alerts` | list alerts, paginated and filterable by severity |
| GET | `/alerts/{alert_id}` | fetch one alert |
| GET | `/users/{user_id}/risk` | full risk profile for a user |

Models load once at startup (via FastAPI's `lifespan`) so no request pays a cold-start cost.

---

## 6. Features Used by the Models

`FeatureEngineer.build_features()` rolls raw events up into one vector per user, 40+ columns across a few groups.

**Access & portal behaviour**
- login rate, distinct IPs / regions, region-switch rate
- share of logins between 00:00–06:00 UTC
- mean and minimum gap between events (catches bot-speed clicking)
- withdrawal-to-deposit ratio, and a withdrawal-surge measure vs. the user's own baseline
- rate of sensitive profile changes (bank details, email, phone, leverage)
- share of unverified uploaded documents
- share of high/critical support tickets

**Trading behaviour**
- peak trade count in any 5-minute window
- max leverage and max margin usage, plus margin-spike frequency
- trades per active hour
- PnL standard deviation and a scale-invariant volatility ratio
- HHI concentration across traded currency pairs

**Within-user drift (z-scores against the user's own history)**
- last trade size, last margin usage, last leverage — each relative to that user's own mean/std, not the population's

**Churn & dormancy**
- (deposits + withdrawals) / trade count, to catch fund-in/no-trade/fund-out abuse
- days since last trade
- dormancy gap multiplied by withdrawal surge

Every count-based feature is divided by the observation span in days, so users with longer histories aren't penalised for simply having more events.

---

## 7. Why These Models

### Isolation Forest as the baseline

- Built for unsupervised outlier detection and doesn't need pairwise distances, which matters at 40+ dimensions.
- Scales roughly linearly, unlike distance-based methods (e.g. LOF) that get expensive fast — important given the streaming use case.
- Random feature/data subsampling per tree means noisy, uninformative columns get diluted rather than skewing the score.
- Contamination is left as `"auto"` rather than set to the known anomaly rate — hard-coding the true rate would leak class-balance information into the model and make evaluation look better than it is.
- Uses `RobustScaler` (median/IQR) instead of standard scaling, since financial data has heavy-tailed outliers (extreme leverage, huge trades) that would distort a mean/variance-based scaler.

### Bottleneck Autoencoder as the second model

- Scores anomalies on a different basis than Isolation Forest — reconstruction error rather than isolation depth — so the two models genuinely disagree on different cases, which is what makes the ensemble useful.
- Trained only on normal users. This is what gives it its detection power: it learns the shape of "normal," so inputs that fall outside that shape reconstruct badly. Including anomalies in training would blur that gap.
- Reconstruction error is normalised against the training distribution's min/max, not the batch being scored, so scores stay comparable across batches and blend meaningfully with Isolation Forest's output.
- Architecture: 40 → 32 (ReLU) → 16-unit bottleneck (ReLU) → 32 (ReLU) → 40 (linear). He init, Adam (lr=1e-3), gradient clipping, early stopping (patience 30) on a 10% validation split.
- **Not an LSTM autoencoder** — the input is a static per-user summary, not a time-ordered sequence, so recurrent structure buys nothing here.
- **Not a VAE** — generative sampling isn't needed; a plain reconstruction-error signal is simpler and just as effective for this task.
- **Not a Transformer** — attention over a flat 40-value vector adds cost without a corresponding benefit; transformers earn their keep on long sequences, which this data isn't.

### Why blend the two at all

| | Strength | Weakness |
|---|---|---|
| Isolation Forest | precision 1.000 | recall 0.781 — misses some cases |
| Autoencoder | recall 1.000 | precision 0.516 — noisy |

OR-logic flagging (anomalous if either model says so) plays to each model's strength: the Autoencoder catches what Isolation Forest misses, while the continuous blended score still lets analysts rank and prioritise. Where only one model produces a score, the gap is filled with that model's mean rather than zero, so boundary cases aren't artificially suppressed.

---

## 8. How Well It Performs

Measured on a held-out 20% test split (stratified by label), never used in training.

| Model | Precision | Recall | F1 | ROC-AUC | PR-AUC | TP | FP | FN |
|---|---|---|---|---|---|---|---|---|
| **Isolation Forest** | **1.0000** | 0.7812 | 0.8772 | 0.9920 | 0.9520 | 25 | 0 | 7 |
| Autoencoder | 0.5161 | **1.0000** | 0.6809 | 0.9926 | 0.9426 | 32 | 30 | 0 |
| **Ensemble** | 0.5161 | **1.0000** | 0.6809 | **0.9937** | **0.9607** | 32 | 30 | 0 |

- Isolation Forest never produces a false positive here, at the cost of missing 7 anomalous users — its alerts can be trusted at face value but aren't a complete net on their own.
- The Autoencoder misses nothing, but roughly half of what it flags turns out to be normal — its output needs a human second pass.
- The ensemble keeps the Autoencoder's full recall while nudging ROC-AUC and PR-AUC slightly higher than either model alone; its continuous score is what lets analysts triage the flagged pool.
- ROC-AUC above 0.99 for every model means the underlying ranking is strong regardless of exactly where the alert threshold is drawn.

Ground truth lives only in `data/user_labels.parquet` (`user_id`, `is_anomalous`). Since user IDs are opaque UUIDs, there's no way for label information to leak in through the ID itself.

---

## 9. Explaining an Alert

`RuleBasedExplainer` turns triggered features into plain-language text without needing SHAP or any model-internals access:

- Roughly 25 rules, each pairing a feature with a population-percentile threshold and a short natural-language description.
- Thresholds are computed from the training split only, so nothing about the test set leaks into the explanations.
- Per flagged user, the three features that exceed their threshold by the widest margin are used to build the narrative.

**Sample alert:**
```json
{
  "alert_id": "f3a2...",
  "user_id": "U-9c3d7a...",
  "risk_score": 0.9341,
  "severity": "CRITICAL",
  "alert": "Anomalous behaviour detected: extreme PnL volatility across trades and deposit/withdrawal activity disproportionate to trading volume.",
  "features_triggered": ["std_pnl", "churn_financial_ratio"],
  "triggered_rules": [
    { "feature": "std_pnl", "value": 18420.3, "threshold": 4231.1, "label": "extreme PnL volatility across trades", "excess_ratio": 3.35 },
    { "feature": "churn_financial_ratio", "value": 12.4, "threshold": 3.1, "label": "deposit/withdrawal activity disproportionate to trading volume", "excess_ratio": 3.0 }
  ],
  "timestamp": "2024-06-01T23:31:16+00:00"
}
```

**Severity bands:**
| Score | Severity |
|---|---|
| ≥ 0.90 | CRITICAL |
| 0.75 – 0.89 | HIGH |
| 0.60 – 0.74 | MEDIUM |
| < 0.60 | LOW (no alert raised) |

---

## 10. Streaming Mode

The streaming path simulates near-real-time scoring with plain Python generators:

```
event stream (generator)
    → per-user buffering of portal + trade events
    → every 1000 events: rebuild features for touched users
        → score with both models
        → generate narrative
        → write alert
```

The event source is interface-compatible with a Kafka consumer — swapping in a real consumer that yields the same event dict wouldn't require touching anything downstream. A rolling one-hour buffer (`StreamingFeatureBuffer`) keeps latency-sensitive scoring bounded.

---

## 11. Known Trade-offs & Open Items

**Assumptions baked in**
- Features are aggregated over the whole observation window rather than a sliding window, so very recent shifts take up to `score_every_n` events to show up in streaming mode.
- `user_labels.parquet` is used purely for evaluation and for filtering which users the Autoencoder trains on — never as a model input.
- Injected anomaly patterns (HFT bursts, geo-hopping, deposit-churn, dormancy-then-withdrawal) are synthetic approximations; real data would carry messier correlations.
- Ground truth is a binary label; a production system would likely want fraud-type or investigation-outcome granularity instead.

**Deliberate trade-offs**

| Choice | Upside | Cost |
|---|---|---|
| Rule-based explanations instead of SHAP | no dependency on model internals, consistent across both models | rules are hand-written, won't surface unseen patterns |
| OR-logic ensembling | nothing gets missed | larger review queue (30 extra false positives) |
| Normal-only Autoencoder training | cleaner anomaly signal | needs a label file at train time |
| Generator-based streaming instead of Kafka | zero infra to stand up | not truly sub-second latency |
| `contamination="auto"` | no leakage of the true anomaly rate | Isolation Forest's boundary is less tightly tuned |

**Not yet built**
- Graph/network-level detection (shared-IP clusters, synchronised trading across accounts, collusion rings) — would need a bipartite graph representation.
- Multiple simultaneous time windows (1h / 24h / 7d) rather than one full-history aggregate.
- Experiment tracking (MLflow/W&B) around the training run.
- A real message broker in place of the generator-based stream.
- A PyTorch rewrite of the Autoencoder (currently hand-rolled NumPy) for GPU speed and easier LSTM/VAE experimentation later.
- Containerised/hosted deployment — the modular structure would support a Dockerfile without much rework.
