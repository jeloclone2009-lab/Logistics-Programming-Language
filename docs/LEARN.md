# Learning Logistics

A progressive guide to **Logistics** (compiled by `truck`). If you haven't run your first program yet, start with the 5-Minute Quickstart in [`README.md`](../README.md).

---

## 1. Basics: Bindings, Functions, and Calls

Logistics uses shipping terminology for core concepts:

- `seal` — immutable binding (cannot be reassigned).
- `cargo` — mutable binding (and the single owner of any heap memory assigned via `make` or `transfer`).
- `ship` — function declaration (`need` for required parameters, `want` for optional parameters with defaults).
- `deliver` — return a value from a function.
- `dispatch` — call a function (bare calls are allowed inside `dispatch { ... }` or `dispatch ALL { ... }` blocks).
- `--` — single-line comment.

```logistics
import "../std/io.truck"

record Package {
  label: str,
  weight: int
}

ship shipping_fee(need p: Package, want rate: int = 3) -> int {
  seal base: int = 50
  deliver base + p.weight * rate
}

ship main() -> int {
  seal pkg: Package = Package { label = "Books", weight = 4 }
  cargo fee: int = dispatch shipping_fee(pkg)
  dispatch report("Fee: ")
  dispatch print_int(fee)
  dispatch report("\n")
  deliver 0
}
```

### Types & Conversions
- **Integers:** `int` (`int64`), `int8`, `int16`, `int32`, `byte` (`uint8`), `uint16`, `uint32`, `uint64`. Integer arithmetic wraps (two's complement).
- **Floats & bool:** `float` (`float64`), `float32`, `bool`, `void`.
- **Compound:** `str` (fat `{ ptr, len }`), `ptr<T>`, `slice<T>`, `array<T, N>` (value semantics; decays to `slice<T>` at calls).
- **Explicit casts:** `convert<T>(expr)` (float→int saturates; narrowing truncates; widening sign/zero-extends).
- **Word bitwise ops:** `band`, `bor`, `bxor`, `bnot`, `shl`, `shr`.

See [`examples/01_hello.truck`](../examples/01_hello.truck).

---

## 2. Control Flow: LVC (Logistics Verification Control)

Legacy `if`/`else`/`loop`/`break`/`continue` still compile, but idiomatic Logistics uses **checklists** and structured **loops**:

### Checklists (`check ALL | ANY | NONE`)
Every requirement is evaluated, and `passed` / `failed` handlers receive a read-only `result: CheckResult` containing `result.total`, `result.passed`, `result.failed`, and `result.failures`:

```logistics
check ALL {
  "Minimum age": age >= 18
  "Valid ID": has_id

  passed {
    dispatch report("Approved\n")
  }
  failed {
    dispatch report("Denied (")
    dispatch print_int(result.failed)
    dispatch report(" failed)\n")
  }
}
```

### Loops
- `route x in xs` / `route i, x in xs` — iterate over slices, arrays, or `str` bytes.
- `repeat n as i` — counted loop from `0` to `n - 1`.
- `until cond` — loop while condition is false.
- `cycle` — unbounded loop.
- Loop control: `abort` (break) and `skip` / `handoff` (continue).

See [`examples/02_checklists.truck`](../examples/02_checklists.truck).

---

## 3. Memory & Ownership: LCS (Logistics Custody System)

Heap memory allocated with `make T[n]` is zero-initialized and owned by a single `cargo` variable, which is automatically freed at scope exit.

- **Move ownership:** `cargo zs: slice<int> = transfer ys` — `ys` can no longer be used (`E028`).
- **Explicit free:** `release ys` — frees early; reusing or double-freeing is rejected (`E029`).
- **Alias:** plain assignment `cargo vs: slice<int> = ws` creates a non-owning alias (cannot `drop`, `release`, or `transfer`).
- **Borrowing:** `transit T` (read-only borrow) and `transit_mut T` (exclusive mutable by-ref borrow; conflicts trigger `E032`).
- **Regions:** `warehouse name { ... }` scopes views so they cannot outlive the region (`E034`); ownership escapes only via `transfer` (`E035`).
- **Grouped ownership:** `manifest name { cargo f: T = ... }` groups owned fields and supports `transfer m.field`.

See [`examples/03_custody.truck`](../examples/03_custody.truck) and the full custody test suite in [`tests/custody/`](../tests/custody/).

---

## 4. Modules & C Interop

- **Imports:** `import "std/io.truck"` (relative to the importing file; add search folders with `-I<dir>`).
- **Call C functions:** `extern ship name(...) -> Ret`.
- **Export plain symbols:** `export ship name(...) -> Ret` exposes a function by its plain name (useful for `dlsym`, callbacks, and `std/parallel` tasks).

---

## 5. Let the Compiler Teach You

Whenever you hit a diagnostic code, ask `truck` directly:

```sh
./truck --explain E028   # detailed explanation of one error code
./truck --explain        # list every error code
```

You can also inspect each compiler stage on any program:

```sh
./truck examples/01_hello.truck --dump-tokens
./truck examples/01_hello.truck --dump-ast
./truck examples/01_hello.truck --dump-diags
./truck examples/01_hello.truck --dump-typed
```

---

## Next Steps
- Browse the 4 annotated programs in [`examples/`](../examples/), then read [`example.truck`](../example.truck) and [`freight.truck`](../freight.truck).
- Look up standard library modules in [`docs/STDLIB.md`](STDLIB.md).
- Explore [`tests/`](../tests/) for hundreds of small pass/fail programs covering every language feature.
