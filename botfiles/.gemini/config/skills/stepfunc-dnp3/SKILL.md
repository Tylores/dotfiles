---
name: stepfunc-dnp3
description: >-
  Governs Step Function I/O DNP3 (IEEE 1815) asynchronous Master/Outstation architecture,
  Tokio event-loop safety, DatabaseHandle transactions, and ControlHandler delegation in Rust
  and its FFI bindings. Use when editing code that imports the dnp3 crate (dnp3::) or
  io.stepfunc.dnp3, configuring DatabaseConfig/OutstationConfig/MasterConfig, or implementing
  ControlSupport/ControlHandler. Don't use for general Rust/Tokio code without DNP3 or legacy
  Automatak/OpenDNP3 C++ codebases.
---

# Step Function I/O DNP3 Architecture & Lifecycle Invariants

`stepfunc/dnp3` runs its link-layer, TCP/TLS, and keep-alive engines on Tokio background tasks. Stalling callbacks or transactions starves the stack, dropping keep-alives and tearing down SCADA sessions.

For code templates (`DatabaseConfig`, async `ControlSupport<Group12Var1>`, and Master closed-loop verification), read `references/templates.md`.

## 1. Strict Lifecycle Sequence
1. **Pre-Session Configuration:** Define all static database points (`DatabaseConfig` — `PointClass`, deadbands, static/event variations) and `OutstationConfig`/`MasterConfig` *before* spawning channels. Points cannot be added dynamically after startup.
2. **Channel Spawning:** Spawn channels asynchronously inside an active Tokio runtime (`spawn_master_tcp_client`, `spawn_outstation_tcp_server`), configuring `LinkErrorMode` and native `ConnectStrategy`/`RetryStrategy`.
3. **Database Updates:** Mutate outstation points exclusively through `database_handle.transaction(|db| { ... })`. Keep transaction closures minimal and strictly non-blocking.
4. **Control Delegation:** `select`, `operate`, and `direct_operate` run synchronously on the protocol event loop. Validate fast in `select`; in `operate`, clone the struct-owned `DatabaseHandle`, offload hardware/slow I/O via `tokio::spawn`, and return `CommandStatus::Success` immediately. On the Master side, verify physical completion via event-driven telemetry (preferred over active polling) with a timeout window.
5. **Session Teardown:** Explicitly drop/close communication handles to release sockets or serial ports cleanly.

## 2. Hard Constraints
* **No blocking in callbacks or transactions:** Never call `std::thread::sleep`, blocking I/O, or slow locks inside `ControlHandler`/`ControlSupport` methods or `DatabaseHandle::transaction` closures.
* **No borrow capture into `tokio::spawn`:** Never capture the borrowed `&mut DatabaseHandle` callback parameter into a spawned task—clone a `DatabaseHandle` owned by the handler struct.
* **No nested transactions:** Never call `.transaction(...)` inside an existing transaction on the same `DatabaseHandle` (self-deadlock).
* **No manual reconnect loops:** Rely on native `ConnectStrategy`/`RetryStrategy` instead of wrapping channel spawn calls in custom infinite retry loops.
* **Validate point indices:** Check point indices against configured database bounds before updates to prevent panics or FFI boundary faults.

## 3. Verification
* Compile with required transport feature flags (`tls`, `serial`) via `cargo check` and `cargo clippy`.
* Run a `127.0.0.1` loopback test firing rapid CROB commands concurrently with Class 0 polls; verify zero `LinkError` warnings, TCP timeouts, or keep-alive drops.
