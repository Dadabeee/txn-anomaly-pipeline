# Contributing

## Setup

You need [uv](https://docs.astral.sh/uv/) version 0.12 or later, plus Docker with Compose v2.
The pinned Python version and all dependencies come from `uv.lock`, installed by uv.

```bash
uv sync --all-extras          # create .venv with all services' dependencies
uvx pre-commit install        # run lint and format checks on every commit
```

If `make` is unavailable, for example on Windows, look up each target in the
[Makefile](Makefile) and run its commands yourself.

## Workflow

1. Branch off `main`.
2. Implement the change together with tests. If behaviour changes, there must be a test that fails without the change.
3. Run `make check`, which covers ruff, mypy with `--strict`, and the unit tests under the 85% coverage gate.
4. When services, Docker or Compose are affected, exercise the stack too:
   `make up && make smoke && make test-integration`.
5. Submit a pull request. CI repeats those checks and adds an end-to-end job: it builds
   every image, brings the stack up, runs the smoke tests and the integration tests, and also records a
   benchmark.

## Conventions

- **Dependencies.** A runtime dependency belongs in the optional group of whichever
  service needs it (`stream`, `serving`, `training` or `monitoring`), never in every
  group. `tests/unit/test_dependency_boundaries.py` imports each service with only that
  service's group present and fails when a module uses something outside it. After
  changing `pyproject.toml`, run `uv lock`.
- **Features.** The field order of `FeatureVector` in `schemas.py` defines the model
  contract. To add or alter a feature, update `features.py`, the tests for it and the
  feature table in `docs/architecture.md`, then rerun bootstrap followed by training.
  A model trained against another contract is refused by the predictor.
- **Configuration.** Settings live in `config.py` as typed fields, are read from the
  environment and have safe defaults. List any new variable in `.env.example`.
- **Logging.** Log through Python's standard `logging` module, using a short event name and
  structured fields passed via `extra`: `logger.info("model_loaded", extra={"version": v})`.
  Each output line is a single JSON object.
- **Metrics.** New Prometheus metrics follow `fraud_<service>_<what>_<unit>`. If a metric
  matters for operations, give it a panel or an alert.
- **Results.** Only cite numbers that were measured, and say how and where the
  measurement was taken (see `docs/results/`).
- **Changelog.** User-visible changes go in the top section of
  [`CHANGELOG.md`](CHANGELOG.md), the unreleased one. Anything that breaks existing users
  belongs under "Breaking changes".

## Commit messages

Write in the imperative ("Add scorer retry backoff") and keep the subject to roughly
72 characters or fewer. When the reason is not obvious, use the body to explain *why*.
