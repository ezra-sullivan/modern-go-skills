# Comment Style

## Core Rules

- Comment only when the code does not already communicate the intent.
- Explain contract, invariants, ownership, lifecycle, or rationale. Do not narrate obvious control flow.
- Keep comments stable under refactors. Prefer describing behavior over repeating implementation detail.
- Update or delete comments in the same change that alters the behavior they describe.

## Package Comments

- Add a package comment when the package exposes a public contract, non-obvious responsibility, or important concurrency rule.
- Start the comment with `Package <name>`.
- Summarize responsibility, major abstractions, and any notable thread-safety, cancellation, or data-ownership constraints.

```go
// Package queue provides a bounded in-memory work queue with cooperative shutdown.
package queue
```

## Exported Identifiers

- Document exported constants, variables, types, functions, and methods unless the repository intentionally omits them.
- Start the comment with the identifier name.
- Write a complete sentence or short paragraph.
- Include the behavior a caller depends on: units, zero-value semantics, nil handling, side effects, retained references, concurrency guarantees, or error conditions when relevant.
- Document what a constructor guarantees, not the steps it performs.

```go
// Client sends signed requests to the control plane. A zero Client is not ready for use.
type Client struct { ... }

// NewClient constructs a Client that reuses the provided http.Client and does not close it.
func NewClient(httpClient *http.Client) *Client { ... }
```

## Unexported Identifiers

- Skip comments for obvious locals, short helpers, and self-explanatory private fields.
- Add comments for non-trivial algorithms, protocol assumptions, memory ownership, synchronization expectations, or tricky edge cases.
- Prefer a short block comment above the code instead of multiple trailing comments.

```go
// Keep the watermark monotonic so late packets cannot move the cursor backwards.
if seq > s.watermark {
    s.watermark = seq
}
```

## Inline Comments

- Use inline comments sparingly.
- Place the comment above the block when the explanation spans more than a few words.
- Reserve end-of-line comments for exceptional clarifications such as units or intentionally duplicated code.
- Prefer `why` over `what`.

Bad:

```go
count++ // increment count
```

Good:

```go
// Start from 1 because sequence 0 is reserved for synthetic bootstrap events.
count++
```

## TODO, FIXME, and NOTE

- Follow the repository's existing marker format when one exists.
- Keep the note actionable and concrete.
- Mention the trigger or missing condition, not a vague intention.
- Remove stale TODOs while editing nearby code.

Bad:

```go
// TODO: improve this
```

Good:

```go
// TODO: remove the fallback parser after v2 clients stop sending legacy headers.
```

## Tests and Examples

- Prefer descriptive test case names over comments that label the scenario.
- Use comments in tests only when setup encodes an important invariant or historical regression.
- Keep example comments focused on the contract the reader should learn.
- Do not leave commented-out assertions or debug notes in committed tests.
