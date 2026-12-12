# txn-anomaly-pipeline

[![CI](https://github.com/Dadabeee/txn-anomaly-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/Dadabeee/txn-anomaly-pipeline/actions/workflows/ci.yml)

txn-anomaly-pipeline scores card transactions in a stream, at the moment they happen. It follows the whole path:
traffic is simulated, features are computed, transactions are scored, models are trained and rolled out, and drift is
monitored. A single Docker Compose command runs all of it locally.

- **Features computed while streaming**, in Kafka, with exact windows in event time stored in Redis. Because the
  training set is built by the same code, training and serving cannot end up disagreeing.
- **An XGBoost and LightGBM model that is calibrated**, evaluated on a time period later than the one used for
  training, and promoted through a champion/challenger gate in MLflow.
- **A scoring service built on FastAPI**, which loads newly promoted models without restarting.
- **A scorer on the stream**, which publishes one decision (`APPROVE`, `REVIEW` or `BLOCK`) for each transaction.
- **Monitoring** through drift and live-quality reports from Evidently, metrics in Prometheus and a dashboard in Grafana.

## Architecture

```mermaid
flowchart LR
    P[producer] -->|transactions.raw| F[feature-processor]
    F <-->|rolling windows| R[(Redis)]
    F -->|transactions.features| S[scorer]
    S -->|batch scoring| API[predictor]
    S -->|transactions.decisions| M[monitor]
    API -->|champion alias| ML[(MLflow)]
    M -->|drift reports| ML
    T[trainer] -->|register + promote| ML
    B[bootstrap] -->|history| R
    B -->|training set| T
```

When it starts, `bootstrap` runs 45 days of simulated history through the feature code used in production, which warms
Redis and writes out the training set. After that, `trainer` registers the first champion model, and then live traffic
begins. The design, and the reasoning behind it, are described in the
[architecture document](docs/architecture.md).

## Quickstart

You need Docker with Compose v2, 4 CPU cores, plus roughly 6 GB of memory for Docker
(about 4 GB is used by the running stack, and training needs more for a short while).

```bash
docker compose up -d --build              # builds images, bootstraps, trains, starts
python3 scripts/smoke_test.py             # verifies the pipeline end to end
```

Once the images have been built, the first start takes roughly a minute. Then open:

| What | Address |
|---|---|
| Scoring API, with its OpenAPI docs | http://localhost:8000/docs |
| MLflow, for runs, the model registry and drift reports | http://localhost:5001 |
| The Grafana dashboard (start with `--profile observability`) | http://localhost:3000 |
| The Kafka UI (start with `--profile tools`) | http://localhost:8080 |

To score a transaction directly:

```bash
curl -s localhost:8000/v1/predict -H 'Content-Type: application/json' -d '{
  "transaction_id": "demo-1", "amount": 1899.0, "amount_log": 7.55, "amount_zscore": 12.4,
  "tx_count_1h": 4, "tx_count_24h": 5, "tx_sum_1h": 2410.0, "tx_sum_24h": 2455.0,
  "unique_merchants_24h": 4, "unique_countries_7d": 2, "seconds_since_last_tx": 95,
  "is_new_country": true, "hour_of_day": 3, "day_of_week": 6, "is_weekend": true,
  "card_present": false, "merchant_fraud_rate_30d": 0.09, "user_chargeback_rate": 0.0}'
```

`fraud_probability`, `decision`, `model_version` and `latency_ms` are returned in the response.
Up to 1,000 transactions can be scored in one request with `POST /v1/predict/batch`.

## Results

The bounded evidence that is current can be found in a
[recorded report of offline validation](docs/results/offline-validation-windows.json):
16,297 rows of synthetic data, 2,001 rows for evaluation and 10 positives, with a PR-AUC of 0.657
and a user-bootstrap interval that is wide, 0.026 to 0.964. Two runs carried out independently produced
identical data, identical predictions and native model files. The small fixture confirms that the pipeline and its artifacts
work; it says nothing about how the txn anomaly pipeline performs in the real world.
For current native artifacts and details of the environment, run the
[offline validation command](docs/evaluation-contract.md#bounded-offline-evidence).

**Baseline results documented earlier** appear in source commit
`96626bcb397cefe9d7d1ac4201cf2a312489db59`, before the repairs to evaluation and calibration
that the [evaluation contract](docs/evaluation-contract.md) describes.
The predictions of the original model are not checked in, and for the current code these figures have not been
measured again independently. The baseline described a clean `docker compose up` using `HISTORY_END=1767225600`, which pins the simulated history.
Evaluation of the model used the last 6 days of that history: 24,059 transactions in all, and 0.97% of those are
fraud, a period the model never saw while training. The [model card](docs/model-card.md) has the full details.

| Quality of the model over the test period | Value |
|---|---|
| PR-AUC | **0.79**, with a 95% CI of 0.71–0.85 |
| ROC-AUC | 0.987 (test period) |
| Recall when the false-positive rate is 1% | 0.85 |
| Flagged as `REVIEW` or `BLOCK` (p ≥ 0.1) | precision 0.49 and recall 0.80, and 1.6% of traffic is flagged |
| `BLOCK` (p ≥ 0.9) | precision 0.96 and recall 0.47 |

| Latency and throughput | p99 | p95 | Median (p50) |
| --- | --- | --- | --- |
| `/v1/predict`, handled one request at a time, measured as server time | 2.4 ms | 1.5 ms | 0.9 ms |
| `/v1/predict` with 8 concurrent clients, measured as client time, 459 req/s | 35.3 ms | 23.7 ms | 16.2 ms |
| From the producer until the decision is published, 20 transactions/s | 230 ms | 148 ms | 71 ms |

With batch scoring (`/v1/predict/batch`, 50 per request), about 15,000 transactions/s were sustained.
Every figure comes from a virtual machine with 4 vCPUs that was also running the whole stack
and the load generator, so read them as an order of magnitude rather than a capacity plan.
Raw results live in [`docs/results/`](docs/results/), and `make benchmark` reproduces them.

As context, a PR-AUC of 1.0 was reported by the previous version of this project. That
number came from synthetic data where fraudulent and legitimate transactions could be separated
perfectly (each fraud row had two or more countries, while each legitimate row had exactly one), not from a model that
actually works. In the current simulator the classes overlap, and evaluation is done on a time period later than training.

## Screenshots from a run

| Grafana, showing pipeline health | MLflow, showing its model registry |
|---|---|
| ![Grafana dashboard](docs/images/grafana-dashboard.png) | ![MLflow model registry](docs/images/mlflow-registry.png) |

![Evidently drift report](docs/images/evidently-report.png)

## Configuration

Each setting is an environment variable that has a safe default; to override them, copy
[`.env.example`](.env.example) to `.env`. These are the most useful ones:

| Variable | Default | What it does |
|---|---|---|
| `EMIT_RATE_TPS` | `20` | Rate of simulated transactions, per second. |
| `THRESHOLD_REVIEW`, `THRESHOLD_BLOCK` | `0.1`, `0.9` | Policy for decisions, based on the calibrated probability. |
| `HISTORY_DAYS`, `HISTORY_END` | `45`, and now | Simulated history used both for training and for backfilling Redis. |
| `MODEL_POLL_INTERVAL_S` | `15` | How fast the predictor adopts a new champion. |
| `ADMIN_TOKEN` | unset | Turns on `POST /v1/admin/reload` (at least 16 characters). |
| `MONITOR_REPORT_INTERVAL_S` | `300` | Drift report frequency. |

The [operations runbook](docs/operations.md) covers operational tasks such as retraining, rollback, alerts and
troubleshooting.

## Development

One installable package makes up the project (`src/txn_anomaly_pipeline`), with one optional
group of dependencies for each service, locked using [uv](https://docs.astral.sh/uv/).

```bash
uv sync --all-extras      # Python 3.12+, all dependencies
make check                # ruff, mypy --strict, unit tests (85% coverage gate)
make validate-offline     # fixed-seed synthetic train/evaluate/native-reload audit
make up smoke             # full stack and end-to-end check
make test-integration     # tests against the running stack
```

| Test layer | Coverage |
|---|---|
| Unit | Features, the simulator, the model, the trainer and the predictor API, plus every stream processor, using Kafka test doubles. |
| Dependency boundaries | Every service is imported when only its own dependency group is installed. |
| Offline validation | A real synthetic replay and two training runs, perturbation of held-out labels, reloading of native models, fingerprints and metadata about the environment. |
| Integration | The real Redis is checked against the offline feature store, and a transaction flows from `transactions.raw` all the way to a decision; malformed messages end up in the DLQ; the champion is loaded from the registry. |
| End-to-end run (CI) | Builds every image and runs the full stack, the smoke tests, the integration tests and a benchmark. |

Formatting, strict typing, an audit of dependencies for vulnerabilities and compatibility with Python 3.12 and 3.13
are also enforced by CI. See [CONTRIBUTING.md](CONTRIBUTING.md).

To check without any services, run `uv run python scripts/offline_validation.py`. Under
`reports/offline-validation/` it writes synthetic features, predictions from evaluation, native models and `report.json`,
and CI uploads that same evidence. The smaller fixture checks reproducibility and whether fitting and serving agree.
Its quality metrics only concern the simulator, and the assumptions behind the split, the bootstrap and model selection
are explained in the [evaluation contract](docs/evaluation-contract.md).

```text
src/txn_anomaly_pipeline/
  simulation.py         synthetic users, merchants and fraud patterns
  features.py           event-time feature engineering over Redis
  bootstrap.py          history replay: training set and Redis backfill
  trainer.py            training, evaluation, registration, promotion
  modeling.py           calibrated ensemble packaged as an MLflow model
  predictor.py          FastAPI scoring service with hot model reload
  producer.py | feature_processor.py | scorer.py | monitor.py   stream services
infra/                  MLflow image, Prometheus and Grafana provisioning
scripts/                smoke test and benchmark
tests/                  unit and integration tests
docs/                   architecture, model card, operations, results
```

## Limitations

The system is a demonstration. In a production deployment the following would change:

- **Data.** Because transactions are simulated, the quality of the model tells you nothing about real
  fraud. Labels come along with the events, whereas a real system gets chargebacks later through
  a feed of its own.
- **Simulated time moves quickly.** So that a small population produces enough traffic, one simulated day goes by in
  minutes at the default rate. Features rely on event time, so results remain consistent, but timestamps of events run
  ahead of the wall clock.
- **Infrastructure.** There is a single Kafka broker and one Redis node, JSON is used without a schema
  registry, services have no TLS or authentication between them, and credentials are for development.
- **Governance of the model.** Promotion happens automatically once the quality gate is passed; a real
  deployment would add scoring in shadow mode, sign-off by a person and fairness checks on real data.

## License

This project is released under the [MIT License](LICENSE).
