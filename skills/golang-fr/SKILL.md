---
name: golang-fr
description: Applies Go best practices for clean code, concurrency, generics, basic gRPC, testing (stdlib, testify, mockery), and canonical Clean Architecture layout. Use when working with Go, Golang, goroutines, channels, generics, gRPC, clean code, table-driven tests, testify, mockery, project structure, or idiomatic Go services.
---

# Golang FR

Handbook-style guidance for idiomatic Go: clean code, concurrency, generics, gRPC basics, testing, and a simplified Clean Architecture layout.

## When to use

- Designing or refactoring packages and module boundaries
- Goroutines, channels, `context`, and sync patterns
- Generics (type parameters, constraints, when to skip them)
- gRPC stubs, server/client wiring, status errors (basic scope)
- Tests: table-driven, testify, mockery-generated mocks
- Repository layout under `internal/` (domain, usecase, adapter, infra)

## Reference guide

Load the matching file when the topic applies:

| Topic             | Reference                         | Load when |
| ----------------- | --------------------------------- | --------- |
| Clean code        | [references/clean-code.md](references/clean-code.md) | Naming, errors, SOLID, style, documentation |
| Concurrency       | [references/concurrency.md](references/concurrency.md) | Goroutines, channels, select, sync, errgroup |
| Generics          | [references/generics.md](references/generics.md) | Type parameters, constraints, generic APIs |
| gRPC (basics)     | [references/grpc.md](references/grpc.md) | protoc/buf, server/client, deadlines, status |
| Testing           | [references/testing.md](references/testing.md) | Table tests, testify, mockery, race, tags |
| Project structure | [references/project-structure.md](references/project-structure.md) | `internal/` layout, dependencies, `pkg/` vs `shared/` |

## MUST DO

- Run `gofmt` / `goimports`; prefer `golangci-lint` in CI
- Pass `context.Context` into blocking or cancellable work; respect `ctx.Done()`
- Handle every error explicitly; wrap with `fmt.Errorf("...: %w", err)` when crossing boundaries
- Use table-driven tests with `t.Run` subtests; run `go test -race`
- Document every exported symbol (godoc); package comment in `doc.go` when helpful
- Declare small interfaces at the consumer (usecase owns port types)
- Generate mocks with mockery from interfaces; keep generated code out of hand-edited paths when possible
- Put configuration in env vars or injected options, not literals in business logic

## MUST NOT DO

- Ignore errors with `_` without a short comment explaining why it is safe
- Use `panic` for expected control flow
- Start goroutines without a clear shutdown or cancellation path
- Let `context` be optional on I/O paths that can block
- Use reflection or generics when a small interface or copy is clearer
- Mix unrelated concerns in one package to “save files”
- Put HTTP/gRPC DTOs inside usecase packages (keep boundaries separate)

## Output shape (when implementing)

1. Ports (interfaces) the usecase needs
2. Usecase implementation and domain types
3. Adapters (HTTP/gRPC/repo) and wiring in `server/`
4. Tests: table-driven unit tests; mocks from mockery where needed

## Out of scope here

Advanced gRPC (interceptors, streaming design, mTLS, gateways) — see project docs or a dedicated gRPC skill; this skill only covers basics in [references/grpc.md](references/grpc.md).
