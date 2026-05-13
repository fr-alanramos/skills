# gRPC basics (Go)

Scope: **generate stubs**, **run a server**, **dial a client**, **map errors to status**, **deadlines**. Not covered here: advanced interceptors, streaming design, mTLS, API gateways.

## Code generation

**Option A — buf** (recommended for teams)

- `buf.yaml`, `buf.gen.yaml` with plugins `go` and `go-grpc`.
- `buf generate` emits `*.pb.go` and `*_grpc.pb.go` into a `gen/` or `api/` package committed or generated in CI.

**Option B — protoc**

- Install `protoc`, `protoc-gen-go`, `protoc-gen-go-grpc`.
- Example:

```bash
protoc --go_out=. --go_opt=paths=source_relative \
  --go-grpc_out=. --go-grpc_opt=paths=source_relative \
  api/occurrence/v1/occurrence.proto
```

Keep `.proto` as the source of truth; do not hand-edit generated files.

## Server (minimal)

- `grpc.NewServer()`; register service implementation; `Listen` on TCP; `Serve`.
- **Graceful stop**: on shutdown signal, `grpc.GracefulStop()` or `Stop()` with a timeout policy documented for the process.

## Client (minimal)

- Use the **client dial API** from your `google.golang.org/grpc` version (`DialContext`, `NewClient`, etc.) with transport credentials.
- **Dev only**: `insecure.NewCredentials()` — never default to this in production.
- **Deadlines**: wrap calls with `context.WithTimeout` or set deadlines on the stub context.

## Errors

- Return **`status.Error(codes.NotFound, "user not found")`** (or appropriate `codes.*`) from handlers.
- On the client, use **`status.FromError(err)`** to inspect code and message.
- Map **domain errors** to codes in the adapter layer, not inside pure domain logic.

## Context

- Propagate **`metadata`** only when needed for tracing/auth; keep business logic free of transport metadata.

## Testing

- Prefer **`bufconn`** or in-memory servers for unit tests; or a short-lived `localhost` server in integration tests with build tags.
