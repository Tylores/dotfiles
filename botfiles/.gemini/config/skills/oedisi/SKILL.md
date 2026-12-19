---
name: oedisi
description: >-
  Governs OEDISI (Open Energy Data Initiative - Simulation Infrastructure) containerized
  FastAPI + HELICS component structure, REST lifecycle, Pydantic data types, and scenario
  verification. Use when editing files under Components/ or scenarios/, component_definition.json,
  oedisi.types models, or running oedisi build/run. Don't use for standalone HELICS federates
  outside OEDISI (use helics instead) or unrelated FastAPI applications.
---

# OEDISI Component & Scenario Standards

For upstream OEDISI details, inspect `https://github.com/openEDI/oedisi`. For starter templates (`schemas.py`, `server.py`, `federate.py`), read `references/templates.md`.

## 1. Component Directory Layout
Each component under `Components/<name>/` should include:
* `component_definition.json`: Directory name, execution command, static inputs, and typed dynamic inputs/outputs.
* `Dockerfile`: Exposes a unique TCP port and launches the FastAPI server.
* `pyproject.toml`: Declares dependencies (`helics>=3.4.0`, `fastapi`, `uvicorn`, `oedisi~=3.0`) and console script `<package>.server:main`.
* `src/<package>/`: `__init__.py`, `server.py`, `schemas.py`, and `<federate>.py`.
* `tests/`: Component unit/integration tests.

## 2. FastAPI Lifecycle Endpoints (`server.py`)
Every component server must expose:
* `GET /`: Health check returning the OEDISI health check model (`hostname`, `host_ip`).
* `POST /configure`: Validates `static_inputs` and `input_mapping` with Pydantic models before writing `static_inputs.json` and `input_mapping.json`.
* `POST /run`: Accepts `BrokerConfig`, schedules `run_simulator` via `BackgroundTasks.add_task`, and immediately returns `ServerReply(status="running")`.

## 3. Simulation Thread & HELICS Invariants (`federate.py`)
1. Validate `static_inputs.json` and `input_mapping.json` with Pydantic on startup.
2. Initialize the ZMQ HELICS value federate, register subscriptions from `input_mapping.json` (with `HELICS_HANDLE_OPTION_CONNECTION_OPTIONAL`), and register publications before entering executing mode.
3. In the time loop, check `granted_time > end_time` (or `HELICS_TIME_MAXTIME`) before stepping; cap iterative loops (e.g., 50–100 iterations).
4. Deserialize and publish exclusively with `oedisi.types.data_types` Pydantic models (`VoltagesMagnitude`, `PowersReal`, `MeasurementArray`, etc.).
5. Wrap the top-level background thread body in a boundary `try...except` that logs full tracebacks via `logger.exception(...)` and re-raises, paired with a `finally` block calling `helicsFederateDisconnect`, `helicsFederateFree`, and `helicsCloseLibrary`.

## 4. Hard Constraints
* **Never block `POST /run`:** Always execute the HELICS loop in a background task.
* **No ad-hoc dicts for wire payloads:** Use `oedisi.types.data_types` models.
* **No port collisions:** Check existing component definitions and `scenarios/` before assigning a TCP port.
* **No stubbing or bypassing submodules:** Implement real endpoints and preserve git submodule structure.

## 5. Verification
1. Static checks: `ruff check` (or `pre-commit run --all-files`) and `mypy` inside the component directory.
2. Tests: `pytest Components/<component_name>/tests/`.
3. End-to-end scenario: `oedisi build --system scenarios/<scenario>.json` followed by `oedisi run`.
