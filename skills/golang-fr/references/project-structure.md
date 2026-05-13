# Project structure (canonical Clean Architecture)

Single recommended layout for a Go service using **Clean Architecture** with strict dependency direction. No alternate “standard layout” tree here — only this shape and its rules.

## Repository tree

```
<repo>/
├── cmd/<app>/main.go        # one folder per binary; thin main
├── internal/
│   ├── domain/              # enterprise rules (pure domain)
│   │   ├── entity/
│   │   └── errors/
│   ├── usecase/             # application rules + ports
│   │   ├── ports/           # input/output port interfaces
│   │   └── <feature>/       # one folder per use case / workflow
│   ├── adapter/             # interface adapters (in + out)
│   │   ├── http/            # handlers, HTTP DTOs, middleware
│   │   ├── grpc/
│   │   ├── messaging/       # queue consumers (RMQ, Kafka, …)
│   │   └── repository/      # DB/cache implementations of output ports
│   ├── infra/               # frameworks & drivers
│   │   ├── db/
│   │   ├── cache/
│   │   ├── rmq/
│   │   └── observability/   # logging, metrics, tracing setup
│   ├── shared/              # small cross-cutting helpers (e.g. sliceutil, date, ptr)
│   ├── config/              # env loading, validation
│   └── server/              # composition root: DI/wire, lifecycle, Run(ctx)
└── go.mod
```

## Dependency rule (strict)

**Direction:** `infra` → `adapter` → `usecase` → `domain` (inward only).

| Layer    | May import |
| -------- | ---------- |
| `domain` | standard library only (plus trivial third-party value types if unavoidable) |
| `usecase`| `domain`, `usecase/ports` |
| `adapter`| `domain`, `usecase` (ports), `shared`, `config` types as needed |
| `infra`  | third-party SDKs, drivers; no business rules |
| `server` | all of the above to **construct** and **wire** dependencies |

Nothing in `domain` or `usecase` may import `adapter` or `infra`.

## `pkg/` vs `internal/shared/`

- **`internal/shared/<util>/`**: default for utilities used only inside this module across `internal/*`.
- **`pkg/`** at repo root: **optional**. Use only when another module **imports** this code via `go get` (published library surface). If unsure, keep code in `internal/` — promoting to `pkg/` later is safe; demoting from `pkg/` breaks external importers.

## Conventions

- **One binary** → one directory under `cmd/<name>/`; `main` delegates to `internal/server`.
- **DTOs per boundary**: HTTP types live under `adapter/http`; do not leak them into `usecase` signatures — map to domain or usecase DTOs.
- **Ports owned by usecase**: repository and gateway interfaces are defined next to the use case that needs them; adapters implement them.
- **Domain errors** live under `domain/errors/`; adapters translate to HTTP status, gRPC codes, or log fields.
- **Configuration**: read in `config/`, inject via constructors or **functional options** — no magic globals for secrets or endpoints.
- **`shared/`** stays small and boring: no business rules, no I/O, no imports of `usecase` or `adapter`.

## Testing layout

- Unit tests next to code (`foo_test.go`).
- Mocks and heavy fakes under `internal/testutils/` or `internal/shared/mocks/` per team convention — keep generated mocks clearly separated from hand-written tests.
