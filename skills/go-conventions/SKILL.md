---
name: go-conventions
description: Use when writing, reviewing, or refactoring Go code where idiomatic conventions, API design, comments, errors, tests, concurrency, or compatibility with the project's declared Go version matter.
---

# Modern Go Conventions

## Overview

Apply this skill for Go engineering conventions and version-aware language and standard-library choices.
Inspect repository-local conventions before standardizing aggressively, and preserve intentional project patterns unless the user asks for a cleanup.

## Workflow

1. Inspect the repository for existing package layout, naming patterns, lint configuration, and API style.
2. Resolve the effective Go version before choosing version-gated syntax, testing APIs, or standard-library helpers.
3. Apply the rules in this file for API design, naming, error handling, context usage, concurrency, and tests.
4. Read [references/comment-style.md](references/comment-style.md) whenever touching exported APIs, packages, tests, examples, or subtle logic.
5. Read [references/review-checklist.md](references/review-checklist.md) when reviewing code or before finalizing a broad refactor.
6. Prefer the standard library first. Introduce external dependencies only when they remove meaningful complexity or match established project standards.
7. Explain intentional deviations when repository conventions conflict with this skill.

## Go Version and Feature Selection

Resolve the version for each module being changed; do not assume one version covers every module in a workspace. Treat an explicit compatibility requirement as an additional constraint, not as a replacement for the module configuration.

1. Locate the `go.mod` governing the file and read its `go` directive as the module's enforced language version and standard-library compatibility baseline.
2. Collect any explicit user requirement or documented minimum supported version.
3. If that requirement conflicts with `go.mod`, report the conflict instead of silently choosing one: supporting an older version may require downgrading the directive and dependencies, while using language features from a newer version requires an explicit version upgrade.
4. Treat a `go.work` `go` directive and a `toolchain` directive as workspace and toolchain-selection information. They do not replace the containing module's `go` directive as its compatibility baseline.
5. Account for a file-level `//go:build go1.N` constraint when it deliberately raises the version for that guarded implementation.
6. If no `go.mod` or explicit target exists, inspect CI, build images, release policy, and other project configuration. State the compatibility assumption before introducing a version-gated feature.

Do not infer the project's minimum supported version from the locally installed `go version` alone. Do not raise a `go` or `toolchain` directive merely to make a preferred feature available unless the user requested a version upgrade.

When selecting an implementation:

- Use language syntax and standard-library APIs available in the effective version.
- Prefer a newer feature when it materially improves clarity, correctness, or maintainability; do not modernize solely for novelty.
- Confirm uncertain introduction versions against official Go documentation or release notes instead of relying on memory.
- For intentionally multi-version code, isolate newer implementations with Go version build constraints and keep a compatible fallback when the project requires one.
- After changes, run the repository's normal checks. For a typical module, run `gofmt -w <changed .go files>`, `go test ./...`, and `go vet ./...`; `go vet` should include the `stdversion` analyzer when supported by the selected toolchain.

## API and Package Design

- Keep package names short, specific, and lower-case.
- Avoid vague package names such as `util`, `common`, `helper`, or `base` unless the repository already centers them.
- Keep interfaces near the consumer. Accept interfaces when behavior matters; return concrete types when construction and capability matter.
- Avoid stutter in exported names: `cache.Client`, not `cache.CacheClient`.
- Name values for semantics and units: `timeout`, `retryBackoff`, `maxBytes`, `createdAt`.
- Keep the exported surface area small. Export only names that are part of the package contract.
- Keep functions focused on one responsibility and prefer early returns over deep nesting.
- Make zero values useful when practical. Document clearly when zero values are invalid or require initialization.

## Data and Control Flow

- Keep the happy path close to the left margin.
- Avoid hidden mutation. Make ownership and mutation points obvious.
- Prefer plain structs and functions before introducing abstractions.
- Use methods only when receiver state, interface satisfaction, or discoverability justifies them.
- Keep parameter lists short. Group cohesive options into a struct when the list becomes noisy.
- Avoid speculative indirection. Add abstraction only after multiple concrete call sites need it.

## Error Handling

- Return errors instead of panicking for normal failures.
- Wrap errors with operation context and preserve the original error with `%w`.
- Keep error strings lower-case and without trailing punctuation.
- Do not log and return the same error from the same layer.
- Introduce sentinel or typed errors only when callers must branch on them.
- Include enough context to debug the failing operation, but avoid repeating values already obvious from the call site.

## Context, Concurrency, and Lifecycle

- Accept `context.Context` as the first parameter when work can block, be canceled, or span request boundaries. Name it `ctx`.
- Do not store `context.Context` inside structs.
- Check `ctx.Err()` or other cancellation points inside long-running loops and worker pipelines.
- State concurrency guarantees explicitly for exported types and functions.
- Prefer one clear ownership model for mutable state: single-goroutine ownership, channel handoff, or mutex protection.
- Avoid starting goroutines without a clear stop condition, owner, and error path.
- Close resources in the same layer that acquires them unless ownership is deliberately transferred.

## Testing

- Write deterministic tests first. Avoid time-based sleeps when a channel, fake clock, hook, or context can make the test explicit.
- Prefer table-driven tests when multiple cases share the same assertion shape.
- Give subtests and fixtures names that explain behavior, not implementation detail.
- Mark helper functions with `t.Helper()`.
- Keep tests focused on observable behavior. Do not use comments to restate assertions.
- Add benchmarks only for code paths that are performance-sensitive or historically problematic.
- Prefer small test-data builders over large opaque fixtures.

## Output Expectations

- Keep review summaries concise and grounded in behavior, API clarity, concurrency risk, and missing tests.
- Mention only the conventions that materially affected the implementation.
- Remove comments, helpers, or abstractions made obsolete by the current change. Report unrelated cleanup opportunities separately.
