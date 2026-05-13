# Concurrency in Go

## Goroutine lifecycle

- Every goroutine must have a **clear owner** and a path to **exit** (return, `ctx` cancel, or closed channel).
- Prefer **`context.Context`** for cancellation and deadlines; pass `ctx` into blocking calls.
- Avoid unbounded goroutine creation; use **worker pools** or **semaphores** when work is bursty.

## Leaks to avoid

- Goroutines blocked forever on receive/send with no counterpart.
- Mixing **mutex** and **channel** ownership without a documented rule — pick one style per subsystem.
- Background work that ignores `ctx.Done()`.

## Channels

- **Unbuffered**: synchronizes sender and receiver; good for handoff and rendezvous.
- **Buffered**: decouples rate; size is part of the API — document why that capacity exists.
- **Ownership**: only the owner should close a channel; receivers range or select; senders signal completion another way if shared.
- **nil channels** block forever in select — sometimes useful to disable a branch dynamically.

## select

- Always consider **`ctx.Done()`** in long-running selects.
- Avoid **busy default** in tight loops; use timers or blocking selects instead unless profiling proves otherwise.

## Patterns

- **Worker pool**: fixed `N` goroutines reading jobs from a channel; shutdown via `ctx` or close jobs after wait.
- **Fan-out / fan-in**: split work to workers, merge results on one channel; use `sync.WaitGroup` or `errgroup`.
- **Pipeline**: stages connected by channels; propagate cancellation through `ctx`.
- **Semaphore** (bounded concurrency): buffered channel of tokens or `golang.org/x/sync/semaphore`.

## sync package

- **`Mutex` / `RWMutex`**: protect shared mutable state; keep critical sections small; no I/O under lock when avoidable.
- **`WaitGroup`**: wait for a fixed batch of goroutines; pair with done channel or `ctx` for cancellation story.
- **`Once`**: one-time init (lazy singletons, startup hooks).
- **`atomic`**: counters and flags; still document ordering expectations.

## errgroup

- `golang.org/x/sync/errgroup.Group`: run parallel tasks; first error cancels sibling contexts if wired with derived `ctx`.
- Prefer errgroup over manual `WaitGroup` + error aggregation when the semantics fit.

## Race detector

- Run **`go test -race`** in CI on packages that use concurrency.
- Data races are undefined behavior — fix, do not “paper over” with sleeps.
