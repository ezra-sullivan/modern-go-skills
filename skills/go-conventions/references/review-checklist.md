# Review Checklist

## Before Finalizing

- Confirm the changed file's governing `go.mod` and any explicit compatibility requirement were both inspected.
- Confirm conflicts between the declared `go` version and the required support range were reported rather than silently resolved.
- Confirm `toolchain`, `go.work`, and the locally installed `go version` were not mistaken for the module's minimum compatibility baseline.
- Confirm version-gated syntax and standard-library APIs are available in the effective version, accounting for any intentional `//go:build go1.N` constraint.
- Confirm the change did not silently raise a `go` or `toolchain` directive just to enable a preferred feature.
- Confirm the package and exported API names are short, precise, and free of stutter.
- Confirm new abstractions solve a real repeated need instead of speculative design.
- Confirm exported types and functions document the contract a caller needs.
- Confirm comments explain rationale, invariants, ownership, or side effects instead of restating code.
- Confirm stale comments and dead TODOs are removed.
- Confirm errors are wrapped with `%w` when callers need the chain.
- Confirm error strings are lower-case and free of trailing punctuation.
- Confirm the same error is not both logged and returned from the same layer.
- Confirm `context.Context` is the first parameter where cancellation matters and is not stored on structs.
- Confirm long-running work has a clear cancellation path and goroutines have an owner and stop condition.
- Confirm mutable state has an obvious synchronization strategy.
- Confirm tests are deterministic, behavior-focused, and use `t.Helper()` for helpers.
- Confirm failure, boundary, and cancellation paths are covered when the code meaningfully depends on them.
- Confirm a new dependency is justified over the standard library or existing project utilities.
- Run the repository's normal checks; for a typical module, run `gofmt -w <changed .go files>`, `go test ./...`, and `go vet ./...` so supported toolchains can report too-new standard-library symbols through `stdversion`.
- Confirm cleanup is limited to code made obsolete by the current change; report unrelated cleanup separately.
