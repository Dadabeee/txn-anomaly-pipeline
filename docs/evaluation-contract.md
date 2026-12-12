# Contract for evaluation and reproducibility

Event times that are not finite, split fractions that are invalid, labels that are not binary and
probability vectors that are invalid are all refused by the evaluation functions. When the identifier
column exists, a `transaction_id` that repeats is refused too, because a replayed row may not sit
on both sides of a boundary of the evaluation. Training keeps expecting the current contract of
17 features; neither identifiers nor labels are inputs to the model.

The fractions aim at counts of rows after the warm-up. Every boundary is moved back to where its
group of timestamps starts, so the whole group belongs to the later period. As a result
`max(train time) < min(validation time)` and
`max(validation time) < min(test time)` hold, and periods never share a tied timestamp. Each period
has to hold both classes. With coarse timestamps the fractions reached may differ, or the split
asked for may be impossible, and then training fails with an explicit error.

Decisions, the Brier error, ROC-AUC and average precision are all computed on the valid
probabilities as they were. Clipping at a fixed floor would introduce ties that are artificial and might alter
the ranking as well as the decisions. Log loss clips at the endpoints by itself; fitting a finite
logit only relies on machine precision. At serving time, calibration regards 0 and 1 as
the bounds of the increasing logit transform, and calibration by identity returns the
input scores unchanged. Calibrated outputs at the extremes may still round to 0 or 1 in float64.
The primary definitions are those of
[average precision](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.average_precision_score.html),
[log loss](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.log_loss.html)
and [calibration by sigmoid](https://scikit-learn.org/stable/modules/calibration.html).

For uncertainty, a percentile bootstrap resamples whole users and keeps the full history of their
transactions, even for a user drawn more than once. The trainer reports how many replicates
were asked for, how many were valid with two classes, and how many users there are. Replicates holding a
single class are left out, so the interval assumes that both classes are
present; with fewer than two valid replicates, an error is raised. The interval says nothing about
how realistic the simulator is, about shifts in the time regime, or about bias from selecting models repeatedly.

Early stopping and calibration both draw on the validation period. Reported metrics **and the
comparison used for promotion** come from the later evaluation period. That period is
kept out of fitting, yet deciding promotions again and again on it turns it into
a selection set. A claim of final generalisation needs a future period that is independent, used once
model choices are frozen. The system as it stands is still a synthetic demo.

## Offline evidence with bounds

```bash
uv sync --locked --all-extras
uv run python scripts/offline_validation.py --out reports/offline-validation
```

No services are started by this command, and it needs no external dataset or tracking server.
It simulates 28 days for 400 users and 120 merchants, using seed 42 and an end of history that is
fixed. Five days of warm-up keep the check small, though they are not enough to fill
the longest window of features. The metrics it produces describe this small fixture only, neither the
archived experiment over 45 days nor fraud in the real world.

Training uses a single worker thread; then the model is retrained with only the evaluation labels flipped,
and the predictions and fitted calibration parameters must come out identical. The native
XGBoost and LightGBM files are also loaded again, and the largest absolute difference in prediction
may be no more than `1e-12`. The artifacts hold the generated features,
the predictions on evaluation, the native files, details of split, fit and metrics, the bootstrap counts,
the versions of the environment and SHA256 fingerprints. The hash of the dataset is computed over CSV in UTF-8 with LF
and 17 significant digits; hashes of sources turn CRLF into LF first.

CI uploads the evidence and still enforces strict typing, 85% coverage, the two
Python versions, the audit of dependencies and the full end-to-end gates in Compose. Exact
repeatability is verified inside one pinned environment; predictions do not have to
match bit for bit across operating systems or later versions of libraries.

A [Windows report on record](results/offline-validation-windows.json) keeps the
result measured on the small fixture together with the fingerprints of sources and environment. It was
produced in the local workspace, with uncommitted changes, before these source changes were committed;
its annotation names the baseline and the hash of the raw report, not some later commit
or a result from GitHub CI. Two independent
runs gave six files that were identical byte for byte (the report, the dataset, the predictions and
the three native model files). Only ten positives fall in the evaluation period, so the
wide interval on PR-AUC has to be given alongside the point estimate. Running the command again yields
the complete raw artifacts; they are produced locally, and CI uploads them.
