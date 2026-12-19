---
trigger: glob
globs: "*.go, go.mod"
description: "Go personal defaults for struct initialization, error wrapping, concurrency, and race testing."
---

# Go Rules

* **Errors:** Check immediately, wrap with `fmt.Errorf("context: %w", err)`, and inspect with `errors.Is`/`errors.As`. Never use `panic` for normal control flow or library errors.
* **API & initialization:** Always use keyed struct literals (`Config{Port: 8080}`). Avoid `init()` side effects—prefer explicit constructors (`NewClient()`). Keep package exports minimal and avoid `any`/`interface{}` unless genuinely generic.
* **Concurrency:** Propagate `context.Context` to I/O and long-running calls. Every spawned goroutine must have a deterministic shutdown path (`errgroup` or `sync.WaitGroup`); only the sender closes channels.
* **Verification:** Write table-driven tests with `t.Run()` and `t.Helper()` on assertion helpers. Always verify with `go test -race ./...`.
