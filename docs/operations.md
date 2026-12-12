# Runbook for operations

Running, watching and repairing the stack. Every command is meant to be run from the root of the repository; the
`make` targets call the same commands (see `make help`).

## The services

| Health | Endpoint on the host | Service | What it does |
|---|---|---|---|
| `/health` (alive), `/ready` (a model is loaded) | http://localhost:8000 (OpenAPI at `/docs`) | `predictor` | API that scores |
| `/metrics` | metrics on :9107 | `producer` | Traffic that is simulated |
| `/metrics` | metrics on :9108 | `feature-processor` | Turns raw events into features |
| `/metrics` | metrics on :9109 | `monitor` | Reports on drift and quality |
| `/metrics` | metrics on :9110 | `scorer` | Turns features into decisions |
| `/health` | http://localhost:5001 | `mlflow` | Model registry and tracking server |
| a check of the broker API | localhost:9092 | `kafka` | Log of events (KRaft, one broker) |
| `PING` | localhost:6379 | `redis` | Store of online features (persisted with AOF) |
| `pg_isready` | not exposed outside | `postgres` | Backend store of MLflow |
| exit code 0 | – | `bootstrap`, `trainer` | Jobs that run once on `up` |
| – | :9090, http://localhost:3000 | `prometheus`, `grafana` | `--profile observability` |
| – | http://localhost:8080 | `kafka-ui` | `--profile tools` |

Every port on the host is bound to `127.0.0.1`.

## Day-to-day work

| Command | Task |
|---|---|
| `docker compose up -d --build` | Bring everything up |
| `docker compose --profile observability up -d --build` | Bring it up with the dashboards |
| `docker compose ps -a` | See the status |
| `python3 scripts/smoke_test.py` | Check from end to end |
| `docker compose logs -f scorer` | Tail the logs (lines of JSON) |
| `docker compose down` | Stop and keep the data |
| `docker compose down -v` | Stop and remove every piece of data |
| `EMIT_RATE_TPS=50 docker compose up -d producer` | Set a different rate of traffic |

## Lifecycle of models

**Retraining.** `make train` (equivalently `docker compose run --rm trainer python -m txn_anomaly_pipeline.trainer`)
trains on the dataset produced by bootstrap, scores the current champion over that test
period too, and shifts the alias `champion` solely when the new version is no worse. When the
champion cannot be evaluated, the alias is left in place. Within `MODEL_POLL_INTERVAL_S`
(15 s in Compose) the predictor loads a new champion with no restart, and its log
reports `model_loaded` with the new version.

**Rolling back.** Move the alias to an older version; at its next poll the predictor
follows:

```bash
docker compose exec mlflow python -c "
from mlflow import MlflowClient
MlflowClient('http://localhost:5000').set_registered_model_alias('fraud-detector', 'champion', '1')"
```

**Reloading right away** (possible only when `ADMIN_TOKEN` is set and has 16 characters or more):

```bash
curl -X POST -H "Authorization: Bearer $ADMIN_TOKEN" http://localhost:8000/v1/admin/reload
```

**Rebuilding the dataset and the online store.** `make bootstrap` simulates the history again
with `--reset`, which first removes the keys of the feature store. Retrain afterwards.

## Main metrics and the alerts we suggest

| Alert if | Signal | PromQL |
|---|---|---|
| 0 over 5 minutes while the producer is running | Decisions are flowing | `sum(rate(fraud_scorer_decisions_total[5m]))` |
| > 0.5 s over 10 minutes | Latency from end to end | `histogram_quantile(0.95, sum by (le) (rate(fraud_scorer_end_to_end_seconds_bucket[5m])))` |
| > 0.05 s over 10 minutes | Latency of the predictor | `histogram_quantile(0.99, sum by (le) (rate(fraud_predictor_request_latency_seconds_bucket[5m])))` |
| 0 | A model is loaded | `fraud_predictor_model_loaded` |
| > 0 | Reloads of the model that failed | `increase(fraud_predictor_model_reloads_total{outcome="failed"}[15m])` |
| > 0 | Dead letters | `increase(fraud_features_dead_letters_total[15m]) + increase(fraud_scorer_dead_letters_total[15m])` |
| 1 in two reports in a row | Drift in the data | `fraud_monitor_drift_detected` |
| plainly lower than the value in the model card | Recall in production | `fraud_monitor_quality{metric="recall"}` |
| > 0 | Failures of the monitor | `increase(fraud_monitor_errors_total[30m])` |

## When something goes wrong

| What you see | What to do | Probable cause |
|---|---|---|
| `/ready` answers 503 with `no model registered` | Run `docker compose logs trainer` and search for `training_completed` and its `reason`. | There is no champion yet: either the trainer is still running or its model did not pass the quality gate. |
| The trainer logs `champion_evaluation_failed`, and the new version carries the tag `promotion=deferred` | Look at the health of `mlflow` and its artifact volume, then run `make train` once more, or compare the two versions and shift the alias by hand. | Loading or scoring the current champion failed, so the new version was neither compared nor promoted. |
| `/ready` reports `last_reload_error` | Read the error, then look at the health of `mlflow` or at the feature contract of the model. | Loading a newer champion failed; the predictor keeps serving the version shown in `model_version` and tries again at each poll. |
| `/ready` answers 503 with an error about loading | Look at the health of `mlflow` and at `docker compose logs predictor` (`model_load_failed`). | Either the artifact store cannot be reached, or the feature contract of the model does not match the service. |
| The scorer logs `operation_retry` for `predictor` | Repair the predictor; the scorer carries on by itself. | The predictor is down or lacks a model. Events wait; none are lost. |
| The scorer logs HTTP 4xx and quits | Deploy the two from one and the same version. | The scorer and the predictor disagree about the API contract (their versions differ). |
| Messages pile up in `transactions.dlq` | Look at them (in the Kafka UI, or with `kafka-console-consumer` inside the `kafka` container); each envelope records the stage, the error and where it came from. Fix the source, then publish the corrected payloads again to `transactions.raw`. | Producers are sending payloads that are invalid. |
| The feature processor keeps restarting | Run `docker compose logs redis`; the batch was never committed, so no data is lost. | Redis cannot be reached for longer than the retry budget allows. |
| Calls to the MLflow API answer 403 | Put the hostname in the `mlflow` command inside `compose.yaml`. | The Host header of the request is missing from `--allowed-hosts`. |
| Drift is detected just after starting | Wait for the following reports and compare before doing anything; the model card explains. | Right after a restart, the first minutes carry a backlog and users with no history. |
| The monitor produces no reports | Look at `fraud_monitor_window_rows` and the log of the monitor (`report_skipped`). | Either a window has fewer decisions than `MONITOR_MIN_ROWS`, or there is no champion. |

## Data and how long it is kept

| Retention | Data | Where it lives |
|---|---|---|
| The defaults of the broker (7 days); lost when the container is created again. | Kafka topics | the `kafka` container |
| State per user is cut back to 32 days of event time; daily counters per merchant are removed after 63 days of event time; every key also expires through a TTL. | Online features | the `redis_data` volume (AOF) |
| Kept until someone deletes them. | Runs and models in MLflow | the `postgres_data` and `mlflow_artifacts` volumes |
| The 20 most recent are kept. | Reports on drift (HTML) | the `reports` volume |
| Replaced by every bootstrap. | The training dataset | the `training_data` volume |
