# Squarebot

Squarebot is SQuaRE's Slack bot front end. It receives Slack events (Events
API) and interactivity payloads over HTTP and republishes them to Kafka topics
as JSON-serialized Pydantic models, so downstream Rubin microservices can react
to Slack activity without each one integrating with Slack directly.

## Repository layout

This is a **uv workspace** with a single root `uv.lock`:

- **Root — `squarebot` (the server).** FastAPI app under `src/squarebot/`,
  tests under `tests/`. Requires Python ≥3.14. Shipped as a Docker image; **not**
  published to PyPI.
- **`client/` — `rubin-squarebot` (the client library).** Pydantic models under
  `client/src/rubin/squarebot/` (import path `rubin.squarebot.models`), tests
  under `client/tests/`. Requires Python ≥3.13. **Published to PyPI.** The server
  depends on it via the workspace (`tool.uv.sources`).

Versioning is unified: one git tag (setuptools_scm) versions both the Docker
image and the client package.

## Development environment

- Python 3.14 (`.python-version`), managed with **uv**.
- `make init` — sync all dependency groups from the frozen `uv.lock` and install
  the Git hooks with prek.
- `make update-deps` / `make update` — upgrade the lock and the hooks to the
  newest releases that are at least seven days old, and set the uv image in
  the `Dockerfile` to the uv release in `uv.lock` via
  `scripts/update-uv-version.sh` (see "Dependency updates" below).
- **Docker must be running** for the test suite — tests start their own Kafka
  broker via testcontainers (there is no `kafka-compose.yaml`).

## Common commands

Nox is provided by the `nox` dependency group through `nox-uv`, so sessions are
run via `uv run --only-group=nox nox` — **there is no bare `nox` on PATH.** The
`Makefile` wraps the common ones.

- `make test` / `uv run --only-group=nox nox -s test` — server suite; starts a
  testcontainers KRaft Kafka broker (needs Docker).
- `uv run --only-group=nox nox -s client_test` — client suite (run when you
  touch `client/`).
- `make lint` / `uv run --only-group=lint prek run --all-files` — ruff and
  the other hooks in `.pre-commit-config.yaml`.
- `make typing` / `uv run --only-group=nox nox -s typing` — mypy (strict).
- `uv run --only-group=nox nox -s docs` — build the Sphinx docs incl. OpenAPI.
- `uv run --only-group=nox nox -s packaging` — build the `rubin-squarebot`
  sdist and wheel with the pinned build tools and check them (the same build
  and checks as the `test-package` CI job).
- `make run` — run the app in dev mode against a testcontainers broker.
- Single test: `uv run --only-group=nox nox -s test -- tests/handlers/external_test.py::test_x`
  (posarg paths are relative to the repo root; `testpaths = ["tests"]`).

## Architecture notes (non-obvious)

- **Import-time singletons.** `src/squarebot/config.py` builds
  `config = Configuration()` at module import, and `src/squarebot/kafkarouter.py`
  builds the FastStream `KafkaRouter` from that config at import. Anything that
  imports the app therefore needs `KAFKA_BOOTSTRAP_SERVERS` and the Slack secrets
  (`SQUAREBOT_SLACK_SIGNING` / `_TOKEN` / `_APP_ID`) set **before** import. That
  is why the `test` and `run` nox sessions start the Kafka container and pass env
  vars into the pytest/uvicorn subprocess (see `_make_env_vars()` in
  `noxfile.py`) rather than using a conftest fixture.
- **Kafka, no Schema Registry.** The app uses a FastStream `KafkaRouter` to
  produce Slack events to Kafka topics as JSON-serialized Pydantic models. There
  is **no Schema Registry, no Avro, no kafkit.** The test `app` fixture runs the
  lifespan (which connects to the broker), so a live Kafka is required for the
  test suite — hence testcontainers.
- **Docs / OpenAPI.** `squarebot.main:create_openapi` imports the app (so it
  needs the env vars above) but does **not** start the lifespan, so the `docs`
  nox session can render the OpenAPI page without a running broker — it supplies
  the env vars via `_make_env_vars()`.

## Tooling conventions

- **Lint/format:** ruff, configured by `ruff-shared.toml` (canonical SQuaRE
  config, `target-version = "py314"`) extended by `[tool.ruff]` in
  `pyproject.toml`. Per-file ignores exist for `noxfile.py`,
  `src/squarebot/handlers/**` (FastAPI handlers skip docstrings), and `tests/**`.
- **Hooks:** prek runs the hooks in `.pre-commit-config.yaml` (`ruff-check`,
  `ruff-format`, pre-commit-hooks v6, and `uv-lock`). Each hook repository is
  pinned to a commit SHA with a `# frozen: <tag>` comment. Update the pins
  with `make update-deps` (`prek autoupdate --freeze --cooldown-days 7`, with
  the `--exclude-tag` patterns in `PREK_EXCLUDE_TAGS` that skip pre-release
  tags); **never run a plain `prek autoupdate`**, which puts tags back and
  takes pre-releases.
- **Typing:** mypy in strict mode with the pydantic plugin;
  `mypy_path = ["src", "client/src"]`.
- **Docker:** uv-based multi-stage build on `python:3.14-slim-bookworm`
  (`COPY --from=ghcr.io/astral-sh/uv`, frozen `uv sync`, non-root `appuser`,
  runtime `uvicorn squarebot.main:app` on port 8080).
- **CI:** GitHub Actions use `astral-sh/setup-uv` + `uv run --only-group=nox nox`.
  Actions are pinned by commit SHA (Dependabot updates the pins). On `release`,
  the `pypi-publish` job uploads the client package built by `test-package` to
  PyPI, after approval in the `pypi` environment.
- **Packaging:** `test-package` builds `rubin-squarebot` with
  `--require-hashes` against the build tools that `uv.lock` pins through the
  `build` dependency group in `client/pyproject.toml`. **Keep that group
  identical to `[build-system] requires` in the same file** and run `uv lock`
  after changing either; a build requirement that isn't pinned fails the
  build. The root `packaging` group pins `check-wheel-contents` and `twine`,
  which check the built sdist and wheel. These pins move with
  `make update-deps` and with Dependabot's `uv` updates.
- **Dependency updates:** Dependabot opens monthly grouped pull requests for
  the GitHub Actions, the Docker base image, `uv` (the dependencies that
  `pyproject.toml` names, together with `uv.lock`) and `pre-commit` (the hook
  pins). Each of these updates waits seven days before it takes a
  release, and so does `make update-deps`, except for the packages in
  `UV_COOLDOWN_EXEMPT` in the `Makefile` (the ones Rubin publishes). A
  package that is only in `uv.lock` moves with `make update-deps` or a
  Dependabot security update. The workflows install the uv release that
  `uv.lock` pins (`version-file: uv.lock` on setup-uv); there is no
  `UV_VERSION` variable. The uv image in the `Dockerfile` moves **only** with
  `make update-deps`, which sets it to the release in `uv.lock`; nothing
  compares it, or the `uv-lock` hook, with the `uv` pin in `uv.lock`, which
  Dependabot can raise on its own. `make update-deps` moves a locked release that is
  less than seven days old back to an older one unless the package is exempt;
  `uv lock --upgrade-package <name>` takes it again. To keep such a release,
  or when `make update-deps` stops with "No solution found" because a
  `pyproject.toml` requires one, follow "When the wait blocks a release you
  need" in `docs/dev/development.rst` (a temporary exemption). Don't set
  `exclude-newer` under `[tool.uv]`: it would also apply to Dependabot's uv
  runs.
- **Changelog:** scriv fragments under `changelog.d/`.

## Validation reference

`.claude/skills/project-mechanics/SKILL.md` holds the authoritative command list
that automated (stoker) phases use for lint / typing / test / docs.
