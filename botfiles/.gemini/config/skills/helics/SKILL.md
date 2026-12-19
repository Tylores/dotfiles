---
name: helics
description: >-
  Guides HELICS co-simulation architecture, pyhelics lifecycle invariants, timing loops, and
  interface patterns (publications, subscriptions, endpoints, filters, iterative convergence).
  Use when editing Python files importing helics/pyhelics, modifying static_inputs.json or
  input_mapping.json, or designing HELICS federates and brokers. Don't use for general Python
  code without HELICS imports, or for OEDISI FastAPI component wrappers (use oedisi instead).
---

# HELICS Co-Simulation Architecture & Invariants

Standardize on the C-style `import helics as h` API (`helics>=3.4`) unless an existing codebase explicitly uses the OO wrapper. For undocumented API details, check `https://docs.helics.org` or `https://github.com/GMLC-TDC/HELICS`.

For complete code templates (value exchange, message endpoints, and iterative convergence), read `references/templates.md`.

## 1. Architecture & Interface Selection
* **Isolation:** Keep domain solvers isolated; never use direct sockets, files, or shared threads between simulators—route all coupling through HELICS interfaces.
* **Cores & Brokers:** Use `ipc` or in-process cores for single-machine coupling, and `zmq` (with a hierarchical broker tree at scale) for multi-host/HPC runs.
* **Interfaces:**
  * **Value Interfaces (Publications/Inputs):** Continuous physical signals that persist across steps (voltages, currents, temperatures).
  * **Message Interfaces (Endpoints):** Discrete, directed packets or commands (breaker trips, SCADA setpoints).
  * **Filters:** Attach exclusively to Message Interfaces to model network latency or packet loss.
  * **Translators:** Bridge physical measurements to cyber packets (`Publication -> Translator -> Endpoint`).
* **Timing flags:** Set `uninterruptible = True` for fixed-step solvers; use `uninterruptible = False` only for event-driven controllers.

## 2. Strict Lifecycle Sequence
Execute steps in exact order to avoid deadlocks and zombie processes:
1. **Federate Info:** Configure core type, broker address/port, and timing properties (`helics_property_time_delta`) on `h.helicsCreateFederateInfo()`.
2. **Federate Creation:** Create value or combination federate (`h.helicsCreateValueFederate` / `h.helicsCreateCombinationFederate`).
3. **Register Interfaces (Defining State):** Register all publications, subscriptions, and endpoints *before* executing mode. Immediately set subscription defaults (`h.helicsInputSetDefaultDouble`, etc.) and optional-connection flags (`h.helicsInputSetOption(sub, h.HELICS_HANDLE_OPTION_CONNECTION_OPTIONAL, 1)`).
4. **Enter Executing Mode:** Call `h.helicsFederateEnterExecutingMode(vfed)`.
5. **Timing Loop:**
   * Request time with `h.helicsFederateRequestTime(...)` (or `h.helicsFederateRequestTimeIterative(...)` for algebraic loops, always with a hard `max_iterations` cap).
   * Check `granted_time > end_time` (or `HELICS_TIME_MAXTIME`) and break *before* running the solver for that step.
   * Read updated inputs (`h.helicsInputIsUpdated`) -> run solver -> publish outputs.
6. **Finalization (`finally` block):** Always call `h.helicsFederateDisconnect(vfed)`, `h.helicsFederateFree(vfed)`, and `h.helicsCloseLibrary()`.

## 3. Hard Constraints
* **No runtime registration:** Never register publications, subscriptions, endpoints, or filters after `helicsFederateEnterExecutingMode`.
* **No `time.sleep` or blocking sync:** Advance time exclusively via `helicsFederateRequestTime`.
* **No unvalidated JSON payloads:** Validate structured string/JSON subscription payloads with Pydantic models to fail fast.
* **No missing cleanup:** Every federate creation must be paired with `try...finally` disconnect/free/close cleanup.

## 4. Verification
* Dry-run against a local `helics_broker` or `helics-cli` runner to confirm startup, time grants, and clean shutdown.
* Verify logs clearly record initialization, time progression, and finalization.
