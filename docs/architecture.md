# Architecture

What follows describes how the pipeline works and the reasons behind its design. To
run it, read the [README](../README.md) and the [runbook for operations](operations.md);
the model on its own is covered by the [model card](model-card.md).

## How data flows

```mermaid
flowchart LR
    subgraph offline[Offline, one-shot jobs]
        B[bootstrap] -->|features.parquet| T[trainer]
    end
    subgraph online[Online services]
        P[producer] -->|transactions.raw| F[feature-processor]
        F -->|transactions.features| S[scorer]
        S -->|POST /v1/predict/batch| API[predictor]
        S -->|transactions.decisions| M[monitor]
    end
    B -->|backfill history| R[(Redis<br/>online feature store)]
    F <-->|rolling windows| R
    T -->|register, compare,<br/>move champion alias| ML[(MLflow registry<br/>+ artifacts)]
    API -->|poll champion alias| ML
    M -->|reference data in,<br/>drift reports out| ML
    F -.->|invalid messages| D[transactions.dlq]
    S -.->|invalid messages| D
```

| Read by | Written by | Topic | Key | Payload (schema) |
|---|---|---|---|---|
| feature-processor | producer | `transactions.raw` | `user_id` | `RawTransaction` |
| scorer | feature-processor | `transactions.features` | `user_id` | `FeatureEvent` |
| monitor, and any system downstream | scorer | `transactions.decisions` | `user_id` | `DecisionEvent` (features, probability, decision, version of the model) |
| operators | feature-processor, scorer | `transactions.dlq` | the original key | an envelope of dead letters (stage, error, origin, payload) |

Every payload is JSON, validated by the Pydantic models found in
[`schemas.py`](../src/txn_anomaly_pipeline/schemas.py). Using `user_id` as the key puts all of a user's
events in a single partition, so each user has exactly one writer in the feature processor
and that user's history is processed in order.

## Feature engineering

[`features.py`](../src/txn_anomaly_pipeline/features.py) converts a raw authorisation into the
17 inputs of the model. One and the same `FeatureEngineer` runs inside the streaming feature processor
and inside the offline backfill that builds the training set, which means **the features are implemented
only once and training cannot drift from serving**. An integration test
verifies that features computed on a real Redis agree with the emulation in memory.

| What it means (every window is in event time) | Feature |
|---|---|
| The amount in USD, and `ln(1 + amount)`. | `amount`, `amount_log` |
| `(amount - mean) / max(std, 1)` across the user's *earlier* transactions of the past 30 days; 0 when there are fewer than two; clipped at ±50. | `amount_zscore` |
| How many transactions the user made in the past 1 h / 24 h, counting this one. | `tx_count_1h`, `tx_count_24h` |
| Amounts summed across those same windows. | `tx_sum_1h`, `tx_sum_24h` |
| How many different merchants appear in the past 24 h. | `unique_merchants_24h` |
| How many different countries appear in the past 7 days. | `unique_countries_7d` |
| Time elapsed since the user's earlier transaction (30 days when there is none). | `seconds_since_last_tx` |
| The country did not appear in the user's earlier 30 days (false when there is no history). | `is_new_country` |
| Calendar features in UTC, taken from the event time. | `hour_of_day`, `day_of_week`, `is_weekend` |
| Read from the authorisation. | `card_present` |
| The merchant's share of confirmed fraud across the 30 full days for which labels are known already, smoothed towards a prior of 1% (weight 50). | `merchant_fraud_rate_30d` |
| Among the user's transactions over the 30-day span ending `label_delay` ago, the share confirmed as fraud. | `user_chargeback_rate` |

### Properties of the design

- **Windows that are exact.** For each user there is a single sorted set, whose score is the event time and whose members
  hold `transaction_id|amount|merchant|country|timestamp`. A single range query returns
  all of that user's windows. (The first implementation renewed a TTL with each event,
  which meant that for active users its windows of "24 h" and "30 d" never expired.)
- **Labels that arrive late, without leakage.** Labels of fraud (chargebacks) come after the
  transaction. Features derived from labels count only transactions older than
  `LABEL_DELAY_SECONDS` (2 days by default), so a burst of fraud has no way to "see" the labels of
  the transactions it made earlier. A unit test locks this behaviour in.
- **Writes that are idempotent.** Every change of state is a `ZADD` or `PFADD` of values taken from the
  transaction itself. Processing a message delivered twice leaves Redis as it was and
  yields the same features, so delivery at least once is safe.
- **A single round trip for each batch.** Writes never rely on computed features, which lets an entire
  consumed batch be pipelined in a single Redis round trip while the semantics stay
  sequential. With `hiredis`, a single core processes ~6k events per second
  (a replay of 3,000 users over 45 days of history takes roughly 50 s).
- **Merchant risk by the day.** The rates of merchant fraud rely on full days whose labels are
  already known, so once computed they never change and are cached per merchant and per day, much as
  systems in production serve daily risk scores from batches. The counters for each day are
  HyperLogLogs of transaction ids, which makes them idempotent as well. A counter is removed
  63 days of event time after its day (30 days beyond what any feature reads), since
  simulated time moves much faster than the TTL measured on the wall clock would.
- **Keys ready for a cluster.** Keys contain `{hash tags}` (`fd:u:{u000042}:tx`), so commands touching several keys
  remain in one slot of a Redis Cluster.

## Simulation

Since real card data cannot be made public, [`simulation.py`](../src/txn_anomaly_pipeline/simulation.py)
produces it. It models a population instead of drawing rows independently at random:

- 3,000 users, each with a home country, usual spending, preferred merchants and a
  tendency to have the card present; transactions come from a Poisson process per user with a daily
  rhythm. Legitimate noise (travel, big purchases, buying online) deliberately overlaps
  with fraud.
- **Account takeover:** bursts of transactions without the card present, a few minutes apart
  (sometimes card testing at low value first, then purchases at high value), frequently from a country
  the user has never used and at merchants with high risk. A small fraction of users becomes a
  victim more than once.
- **Opportunistic fraud:** one purchase at high value with no card present.

What makes something fraud is *how it behaves compared with the user's own history*. The country of
the fraudster is picked at random, with equal odds, among the countries that are not the victim's, so no country
is linked with fraud.

Event time drives the simulator. In production the producer spaces events in wall-clock time
(`EMIT_RATE_TPS`), which makes simulated time go faster (at 20 TPS, a simulated day goes by
in about four minutes). Features rely on event time alone, so behaviour online and offline
remains the same. The producer saves checkpoints of its simulation clock in Redis, so after
a restart the timeline goes on rather than being replayed. A checkpoint is written only once
Kafka has acknowledged all events up to that point, which means events that were never delivered are not
lost after a crash.

## Model lifecycle

```mermaid
sequenceDiagram
    participant B as bootstrap
    participant T as trainer
    participant R as MLflow registry
    participant P as predictor
    B->>T: features.parquet (history replayed through FeatureEngineer)
    T->>T: out-of-time split, fit XGBoost + LightGBM, calibrate on validation
    T->>R: log run, artifacts, reference data; register version N
    T->>R: score current champion on the same test period
    alt passes the quality gate and is not worse than the champion
        T->>R: set alias champion -> N
    else
        T->>R: set alias challenger -> N
    end
    loop every MODEL_POLL_INTERVAL_S
        P->>R: resolve champion alias
        P->>P: load new version, check feature contract, swap atomically
    end
```

- **Evaluating out of time.** Rows are sorted by event time. The opening 10 days are
  thrown away (the rolling windows are still filling), and the remaining history is cut into
  train, validation and test at 70/15/15. A random split would place rows from one fraud burst on
  both sides and make the metrics look better than they are.
- **The model.** XGBoost and LightGBM, each stopped early on PR-AUC over validation (each one keeps
  just the trees through its best iteration), then their probabilities are averaged. With the reference dataset, the two are level on validation (0.766 against 0.767 for the
  average), so no choice of a single model is made on noise.
- **Calibration.** Platt scaling of the logit, fitted over the validation period. Being
  strictly monotone, it never changes the order of transactions. Isotonic regression was
  tried and turned down: it squeezed ~24k distinct test scores onto 47 plateaus,
  lost 0.028 of PR-AUC and made log loss worse.
- **Packaging.** The artifacts are kept in native formats (JSON for XGBoost, text for LightGBM,
  JSON for calibration) and wrapped in an MLflow pyfunc, which is logged using *models from code* so that
  the usual MLflow tools are able to serve it. The services never touch that wrapper: they load
  the native files, and the feature contract, out of `MLmodel` and assemble the scorer from
  the code of the installed package. As a result, loading a model never runs code or
  unpickles objects coming from the registry. The predictor turns down any model whose features
  are not the same as its own.
- **Champion and challenger.** A new version gets the alias `champion` only when its PR-AUC on test
  is above `MIN_PR_AUC` and no lower than the champion's PR-AUC *over that very test
  period*. Versions that are turned down receive the alias `challenger`. When a champion exists yet
  loading or scoring it fails (because the artifact store cannot be reached, for instance),
  promotion is put off: the new version is given `challenger` too, and no version is
  promoted without the comparison. To roll back, move the alias to an earlier
  version; within one poll interval the predictor follows it.

## Semantics of delivery and handling of failures

All stream processors apply one protocol of delivery at least once
([`kafka_utils.py`](../src/txn_anomaly_pipeline/kafka_utils.py)):

1. a batch is consumed while automatic storing of offsets is turned off;
2. every output of the batch is produced (dead letters included);
3. the producer is flushed, and the step fails if any delivery lacks an acknowledgement;
4. only at that point are the offsets of the batch stored (and committed asynchronously).

If a crash happens before step 4, the batch is replayed; that does no harm, because the feature state is
idempotent and decisions use `transaction_id` as their key. Producers enable idempotence and
`acks=all`.

| What happens | Failure |
|---|---|
| It goes to `transactions.dlq` with its stage, error and origin; the rest of the batch carries on. | A message that is malformed or invalid |
| Checkpoints of the clock wait for Kafka to acknowledge each event. On a failed delivery the producer quits, and once restarted it picks up from the event time last acknowledged. | The producer fails to deliver |
| It is retried with exponential backoff that has a cap, and is never sent to dead letters; if the outage lasts longer than the retry budget, the process exits (and is restarted) with nothing committed. | Redis or Kafka is down |
| The scorer backs off and retries with nothing committed: the stream waits rather than dropping events. | The predictor is unavailable (no model yet, or restarting) |
| It is logged, then retried. librdkafka treats this as a consumer error; the first version of the consumer quit when it happened. | A subscribed topic is missing |
| The process quits and Docker starts it again (`restart: unless-stopped`). | A fatal error from Kafka |
| The loops complete the batch in progress, flush, commit and shut down cleanly. | `SIGTERM` (from `docker compose stop`, for example) |
| The predictor goes on serving the earlier model, tries again at each poll, and shows the error in `/ready` (`last_reload_error`), in the logs and in the metrics. | A new model cannot be loaded or violates the contract |

## Monitoring

- **Metrics of the services.** Each service publishes Prometheus metrics: throughput,
  dead letters, timings of batches, histograms of predictor latency, the version of the model being served,
  latency from producer to decision, the share of drift and quality in production. The Compose
  profile `observability` adds Prometheus together with a Grafana dashboard that is provisioned.
- **Monitoring the model.** The monitor holds a sliding window of decisions and checks
  it against the *reference data belonging to the champion*: the held-out test period that the
  trainer logged along with the predictions the model made on it. Whenever the champion changes, the
  reference follows. Evidently works out drift per column for the features and
  the score, and quality of classification whenever both classes appear in the window.
- **No drift tests on calendar features.** A window spans minutes of traffic, whereas
  the reference spans days, so `hour_of_day`, `day_of_week` and `is_weekend` would
  appear drifted every time (one window holds a single weekday and a handful of hours). That is precisely what the
  earliest reports showed: those three columns by themselves made up half of the alarm threshold
  of 0.3.
- **Keeping artifacts.** Each report logs its metrics and a small JSON snapshot to
  MLflow. The complete HTML report (~4 MB) is uploaded only if drift is detected or if it is
  the first report for a version of the model, and only the 20 most recent local copies are kept.

## Notes on security

- Each port on the host is bound to `127.0.0.1`; Postgres is not published in any way.
- Containers run under users without privileges; images hold no compilers, no credentials and no
  local data (`.dockerignore` is a list of what is allowed).
- The predictor offers no admin API unless `ADMIN_TOKEN` is set (16 characters or more);
  comparing the token takes constant time. CORS stays off unless origins are set up.
  Internal errors answer with an opaque message carrying a request id.
- MLflow keeps its protection of the Host header turned on with an explicit list of allowed hosts, and its
  telemetry on usage is switched off.
- Models load as data (native model files and YAML) paired with code from the installed
  package, so having write access to the registry cannot make the services run code. It
  can still choose which model serves traffic, and the MLflow of the demo has no authentication.
- CI pins actions from third parties to commit SHAs, runs with permissions that are read-only and
  audits the dependencies for known vulnerabilities.

This stack is a demonstration: traffic between services is neither authenticated nor
encrypted, and the credentials are defaults for development. The
[limitations](../README.md#limitations) list what a deployment in production would need on top.

## Scaling

| How it grows | Component |
|---|---|
| Add replicas up to the number of partitions (6); users are sharded by their key. | feature-processor, scorer |
| Holds no state; put more replicas behind a load balancer. A single process kept up ~460 req/s on a host with 4 vCPUs that the whole stack shared. | predictor |
| Keys are ready for a cluster; the state per user is bounded by retention of 32 days. | Redis |
| A single instance for each model; windows live in memory and are bounded. | monitor |
