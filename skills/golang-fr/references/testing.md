# Testing in Go

## Table-driven tests

- One slice of **cases** with `name`, inputs, want, and optional `wantErr`.
- Use **`t.Run(tt.name, func(t *testing.T) { ... })`** for isolation and clearer failure output.
- Share setup with **helpers** that call `t.Helper()`.

## testify

- **`require`**: stops the test on failure (good for setup/preconditions).
- **`assert`**: continues (good for gathering multiple independent expectations — use sparingly on one logical outcome).
- **`suite.Suite`**: optional for shared fixtures; do not overuse when plain functions + `t.Run` suffice.

## mockery

- Maintain **`.mockery.yaml`** (or equivalent) listing packages/interfaces to mock.
- Generate mocks in a stable path (e.g. `mocks/` or `testutils/mocks/`); **regenerate in CI** or pre-commit when interfaces change.
- In tests, assert **interaction** only when necessary; prefer testing **outputs** and behavior.

## Race and coverage

- **`go test -race ./...`** on concurrent packages in CI.
- **`go test -cover ./...`**; set team thresholds where they help, not as a vanity metric.

## Benchmarks

- `func BenchmarkFoo(b *testing.B)`; use `b.ResetTimer()` after expensive setup.
- Compare with **`benchstat`** when optimizing; read results skeptically.

## Examples

- **`func ExampleFoo()`** in `_test.go` runs as tests and appears in godoc — great for public APIs.

## Cleanup

- Use **`t.Cleanup(func() { ... })`** instead of defer in helpers that return resources to callers.

## Integration tests

- Tag files with **`//go:build integration`** (and `// +build integration` if you support older Go).
- Run separately in CI: `go test -tags=integration ./...`

## Fuzzing (stdlib)

- `func FuzzParse(f *testing.F)` for parsers and decoders; keep seeds minimal and meaningful.
