# Clean code in Go

Blend **Effective Go**, **Go Code Review Comments**, **Go Proverbs**, **SOLID** adapted to Go, and **Google Go Style Guide** habits.

## Naming

- **Packages**: short, lower case, no underscores; name by what it provides (`http`, `json`), not source (`models`).
- **Exported names**: readable at call site; avoid stutter (`json.JSONEncoder` is OK; `json.EncoderForJSON` is not).
- **Getters**: no `Get` prefix — use `Owner()` not `GetOwner()`.
- **Interfaces**: small; often one method ending in `-er` when it reads naturally (`Reader`, `Writer`, `Validator`).
- **Receivers**: one or two letters consistent with type (`s` for `Service`, not `this`).

## Functions and control flow

- Prefer **short functions** with a single responsibility; extract when logic branches deeply.
- **Early return** reduces nesting; handle errors first, then happy path.
- Avoid **flag parameters** that switch major behavior; split functions or use options.
- **Copy small structs** freely; measure before micro-optimizing pointers everywhere.

## Errors

- Return `error` from the edge that knows the failure; do not string-compare deep in the stack without sentinels.
- Use **sentinel errors** (`var ErrNotFound = errors.New(...)`) when callers must branch; document them.
- Wrap when crossing layers: `fmt.Errorf("load user: %w", err)` so callers can use `errors.Is` / `errors.As`.
- Do not use `panic` for recoverable conditions.

## SOLID in Go

- **S**ingle responsibility: one package, one reason to change.
- **O**pen/closed: extend via new types and interfaces, not giant switches (when growth demands it).
- **L**iskov: honor interface contracts; do not surprise callers with narrower behavior.
- **I**nterface segregation: tiny interfaces at the use site; avoid “god” interfaces.
- **D**ependency inversion: usecase depends on ports it defines; infra implements them.

## Composition

- No inheritance; embed only when it truly models “is-a” and does not leak implementation.
- Prefer **struct composition** and small **constructor functions** that return concrete types satisfying interfaces.

## Go proverbs (selected)

- *Accept interfaces, return structs.* — callers depend on narrow interfaces; constructors return concrete types.
- *A little copying is better than a little dependency.* — avoid shared util packages that drag the world in.
- *Clear is better than clever.* — obvious code beats cute one-liners.
- *Don't just check errors, handle them gracefully.* — log, wrap, or translate; never silent drop.

## Documentation

- Every **exported** identifier gets a complete sentence starting with its name.
- **Package comment** in `doc.go` or atop the main file: what the package is for, not how every function works.
- Use **examples** (`ExampleFoo` in `_test.go`) for non-trivial public APIs.

## Tooling

- `gofmt` / `goimports` — non-negotiable.
- `golangci-lint` — align linter set with team; fix or explicitly nolint with reason.
