# Generics in Go

## Type parameters

- Declare on functions and types: `func Map[T, U any](s []T, f func(T) U) []U`.
- Type sets use **interfaces** as constraints: `type Ordered interface { ~int | ~int64 | ~float64 }`.

## Built-in constraints

- **`any`**: unconstrained type parameter (same as `interface{}`).
- **`comparable`**: types allowed as map keys and `==` operands.
- **Union constraints**: e.g. `int | int64` or `~string` — describe allowed underlying types or operations.

## Custom constraints

- Define an interface listing **methods** and/or **type terms** (`~string`, `MyInt`).
- Keep constraints **minimal** — only what the generic function uses.

## Patterns that fit generics

- **Containers**: `Set[T comparable]`, `Result[T]` without `interface{}` casts.
- **Algorithms**: `Min`, `Max`, `Contains` over ordered or comparable types.
- **Adapter factories**: map `From`/`To` with compile-time type safety when duplication was high.

## When not to use generics

- A **small interface** + concrete types is clearer for behavior-heavy APIs.
- **One-off** helpers used in one package — duplication may beat abstraction.
- APIs that would become **harder to read** at the call site — generics are not “free” cognitively.
- Hot paths where **monomorphization** or allocation surprises need profiling first.

## Style

- Prefer **type parameters on functions** before exporting generic types — fewer names in the public API.
- Document constraints on exported generic symbols — callers need to know valid `T`.
