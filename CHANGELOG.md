# Changelog

Changes to txn-anomaly-pipeline that are worth noting. Entries use the
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) layout, and releases are numbered by
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - Unreleased

In this release the pipeline was rewritten as a single installable package. Kafka topic names, Redis
keys, the model contract and the HTTP API all changed. Upgrading means removing the previous
stack along with its data (`docker compose down -v`, run in the old checkout) and then
running `docker compose up -d --build`.

### Breaking changes

- Instead of quietly coercing bad input, training and evaluation now reject transaction
  identities that repeat, times that are not finite, labels that are not binary and
  probabilities that are invalid. Groups sharing a timestamp stay together at the temporal
  boundaries, so with coarse timestamps the resulting split sizes can differ.
- The predictor API now lives under `/v1`:
  - `POST /predict` became `POST /v1/predict`.
  - `POST /reload-model` became `POST /v1/admin/reload`, and it stays off unless
    `ADMIN_TOKEN` is set.
- A prediction request now carries 17 features rather than 15 (the new ones are
  `seconds_since_last_tx` and `is_new_country`), and a request containing unknown fields is rejected.
- Default decision thresholds moved from 0.4 / 0.75 to 0.1 / 0.9, since scores are now
  calibrated probabilities.
- To locate its model the predictor uses the `champion` alias in the registry, not the
  deprecated `Production` stage.
- Dead letters now go to `transactions.dlq`, previously `transactions.raw.dlq`.
- The `consumer` service was renamed to `feature-processor`.
- `compose.yaml` takes the place of `docker-compose.yml`, and ports on the host bind to `127.0.0.1`.
- Python 3.12 or later is needed.

### Added

- A bounded offline audit of synthetic training and native reloads, recording fingerprints
  of the data, predictions, source and model, plus environment metadata and native CI artifacts.
- Training metrics now include how many user-cluster bootstrap replicates were requested
  and how many were valid, as well as the number of users.
- A transaction simulator based on a population, producing account-takeover fraud, card-testing fraud
  and opportunistic fraud patterns.
- A `bootstrap` job that replays the simulated history through the same feature code used in
  production, building the training set and warming Redis.
- A streaming `scorer` service, and the topic `transactions.decisions`.
- Two endpoints, `POST /v1/predict/batch` and `GET /v1/model`. A request ID is included in
  every response.
- An ensemble of XGBoost and LightGBM with Platt calibration; evaluation out of time with a
  bootstrap confidence interval; and promotion of champions against challengers.
- Prometheus plus a provisioned Grafana dashboard, turned on with the `observability`
  profile.
- Tests at the unit, dependency-boundary and integration levels.
- CI that lints, type-checks strictly, audits for vulnerabilities and runs an end-to-end
  Docker Compose job.
- Documentation for the architecture, a model card and an operations runbook.
- Licensing under MIT.

### Fixed

- Fixed score clipping was taken out of ranking and operating-point evaluation and out of
  serving calibration, so very small probabilities and the exact identity endpoints survive.
- Reliability reports for constant scores keep their rows, and evaluation or
  cluster-bootstrap inputs that are invalid or undefined now fail explicitly.
- The MLflow server would not start because the PostgreSQL driver was missing from its image.
- Trained models ended up inside the training container rather than in the MLflow artifact
  store, which meant the predictor was never able to load them.
- The consumer quit when its input topic had not been created yet.
- With Evidently 0.7 the monitor crashed during start-up.
- The predictor gave back class labels (0 or 1) rather than probabilities.
- For active users, rolling windows never expired.
- Training data could be separated perfectly, so the reported PR-AUC of 1.0 meant nothing.
  It came from separate code, not from the features used at serving time.

### Removed

- `requirements-dev.txt`, `pytest.ini`, the per-service `requirements.txt` files and
  `scripts/gen_training_data.py`, now replaced by `pyproject.toml`, `uv.lock` and the simulator.
- Generated files that had been committed: one drift report and some runtime JSON.
