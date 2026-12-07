# Memory Model, Ownership & Parameter Modes

> **Spec Version:** `v0.1.3` · **Status:** Core Draft (Slices 1–3, 5)
> **Scope:** Perceus reference counting, Mutable Value Semantics (MVS), parameter passing modes, `match` ownership, and opt-in ownership/allocation tiers (`affine`, `[<StackFirst>]`, `local`, `fip`/`fbip`).
> **Related:** [Types & Resources](./types-and-resources.md) · [Unsafe & FFI](./unsafe-and-ffi.md) · [Syntax & Grammar](./syntax-and-grammar.md)

---

## 1. Perceus RC and Mutable Value Semantics (MVS)

Regular heap-allocated values are managed by **Perceus**, a precise, non-moving reference counting scheme with in-place memory reuse:

* **No observable pointer aliasing:** Values behave semantically like immutable values that can be mutated locally.
* **In-place mutation when unique:** Mutating a value with a reference count of 1 modifies it in place; mutating a shared value (reference count greater than 1) triggers Copy-on-Write (CoW).
* **In-place reuse:** Deconstructing a uniquely owned heap constructor in a `match` expression recycles its memory block directly for the next constructor of the same size.
* **No `Clone`-style explicit duplication for the common case:** Regular types are freely duplicable (`dup` in $O(1)$ for heap values). Explicit duplication of `affine` resources is forbidden (`dup` unavailable); bitwise-copyable data opts into the `Copy` tier via `[<Derive(Copy)>]` instead.
* **Places vs. temporaries:** A *place* is an existing variable or field path (`x`, `x.field`); a *temporary* is a literal, constructor, or call result (`Vec::new()`, `s.len()`, `x.dup()`). Only places can be silently shared, so only places need explicit handling:
  * **Explicit ownership boundaries (`foo(move <place>)`, `q.close!()`, `match move <place>`, `let mut b = move <place>`):** Non-`Copy` call/match moves require explicit `move` (or `!` on `move self`) because unmarked arguments/matches borrow. Creating a mutable binding from a place (`let mut b = <place>`) requires `move <place>` (zero `dup`, invalidates source) or `<place>.dup()` (explicit $O(1)$ share, making potential CoW visible in review); `Copy` types perform an implicit bitwise copy without invalidating the source (`move <copy-place>` is also accepted as a bitwise copy).
  * **Owned value sinks (constructors, struct literals, tuples/arrays, assignments, `return`, block/arm tails, and immutable `let b = <place>`):** Because these positions *always* take ownership of their inputs, a non-`Copy` place at its **last use** is moved implicitly with zero `dup` (legal for Regular RC, `affine`, and inside `fip`). If the place is used again later, Regular RC implicitly `dup`s in $O(1)$ (`let b = <place>` cannot CoW through an immutable handle), while `affine` and `fip` emit a compile error. Writing explicit `move <place>` in any sink is optional and forces source invalidation (guarding against accidental RC `dup`).
  * `foo(mut <place>)`: bare `mut` suffices — `mut` args borrow via slot pointer (zero RC ops, no new handle), so no fork occurs. CoW inside the callee iff already shared is defined semantics; the sharing always traces to an earlier explicit `.dup()`.
  * `let mut b = <temporary>` / `foo(move <temporary>)`: no marker needed. Consuming methods use postfix `!` (`query.close!()?`, invalidating the receiver; `query.dup().close!()` for a shared close).
  * `.dup()` is a builtin method on Regular RC types returning an owned temporary; `affine` types lack it (`dup` forbidden), `Copy` types don't need it.

### Perceus RC Header, Biased ST/MT Promotion & Overflow Saturation

Perceus-managed heap cells (Regular RC and `RcRaw`) use a single-word **`rc_word: isize`** header (Lean 4-style single-threaded → multi-threaded promotion):

* **`rc_word > 0` — Single-threaded (ST) fast path:** Unshared across threads (`1 .. 2^62 - 1` on 64-bit). `dup` (`rc += 1`), `drop` (`if --rc == 0 { free }`), and `is_unique` (`rc == 1`) execute with zero atomic instructions or fences. Codegen inlines only this `rc_word > 0` fast path and branches to cold out-of-line runtime helpers for MT ops and deallocation.
* **`rc_word == 0` — Persistent / immortal:** Reserved for static/compile-time constants (e.g., literals, empty `String`/`List`/`Vec`) and overflow-saturated cells; `dup` and `drop` are no-ops across all threads.
* **`rc_word < 0` (`MT_BIT` sign bit set) — Multi-threaded (MT) cold path:** Carries `HAS_WEAK_BIT` (bit 62 on 64-bit) and an atomic strong count updated via `atomic_fetch_add(1)` / `atomic_fetch_sub(1)`. MT `drop` decrements with `Release` ordering; `is_unique` / `fip` cell reuse observing MT count `1` issues an `Acquire` fence to reclaim exclusive ownership in place (safe for CoW or `fip` reuse).
* **Overflow saturation:** If a strong count crosses a high-water threshold (e.g., `2^60` on 64-bit), it saturates rather than wrapping—promoting to persistent (`rc_word = 0`, or clamping the count when `HAS_WEAK_BIT` is set) to prevent ST/MT mode corruption or use-after-free on handle leaks.

---

## 2. Parameter Passing Modes

Borrowing is a **parameter-passing mode**, never a first-class reference type. Because references cannot be stored in structs or returned from functions, lifetime annotations do not exist in Beryl.

| Mode | Syntax | Caller RC Ops | Regular (RC) Type | `affine` Type | `Copy` Type *(opt-in tier)* |
| --- | --- | --- | --- | --- | --- |
| **Immutable borrow** *(default)* | `x: T` | None | Zero-cost read; escapes via `dup` inside callee | Zero-cost read; cannot escape | Bitwise copy |
| **Mutable borrow** | `mut x: T` | Passes slot pointer | In-place if unique; CoW clone + `drop` if shared | Direct exclusive in-place mutation | Direct exclusive in-place mutation |
| **Owned move** | `move x: T` | Transfers slot ownership | Invalidates source place; zero-`dup` move | Invalidates source place; single-owner transfer | Bitwise copy (source stays usable) |

* **Call-site syntax:** At call sites, `mut` and `move` are written explicitly for non-receiver arguments (`write_all(mut file, buf)`), except `Copy` places may omit `move`. Method receivers use postfix `!` (`MOVE_SELF_BANG`) iff the callee takes `move self` (`query.close!()?` vs `file.write_all(buf)` for `self`/`mut self`, which stay unmarked). UFCS/path calls spell the receiver as an ordinary argument (`Query::close(move query)`). Omitting `!` on `move self`, or adding it on `self`/`mut self`, is a typecheck error.
* **Explicit `match` ownership:** `match` borrows the scrutinee (arms get read-only views), `match mut` mutably borrows (arms may mutate through `mut` bindings, CoW if shared), `match move` consumes it (arms own their bindings; the scrutinee is invalidated after, rebind-legal inside arms). The mode is always spelled at the header — never inferred from the scrutinee's binding — and per-binding `move`/`mut` pattern modifiers override within an arm. `match move` unlocks Perceus cell reuse; the other modes don't. `let`-destructuring follows the owned-value-sink rule (last-use move, or explicit `let ... = move <place>` to invalidate).

---

## 3. Opt-In Ownership & Allocation Tiers

* **`affine type`:** Statically guarantees at most one owner (no reference count header; `dup` is forbidden). Verified by a post-typecheck CFG move-state / definite-initialization pass (shared with Perceus liveness and `drop` insertion) rather than a full borrow checker. Generic types/functions can accept `affine` arguments by opting out of the default `Dup` bound via `?Dup` (see [Types & Resources](./types-and-resources.md)).
* **`[<StackFirst>]` (Attribute):** Soft optimization hint instructing the compiler to allocate a non-recursive type or binding unboxed on the stack, automatically boxing to a Perceus heap cell only if it escapes.
* **`local type` (Keyword):** Strict stack-only type (analogous to C# `ref struct` or OxCaml `local`). Escaping into a heap structure, return value, or escaping closure is a compile error. Borrow-only generic functions can accept `local` arguments via `?Global` (see [Types & Resources](./types-and-resources.md)).
* **`fip` and `fbip` (Keywords):** Koka-style in-place verification modifiers on functions and higher-order function types (`fip fn(move T) -> T`). Inside a `fip` / `fbip` function, the compiler locally promotes `move` parameters to `affine` (forbidding silent `dup`), promotes `[<StackFirst>]` to `local` (forbidding silent boxing), verifies zero net fresh heap allocations (every constructor allocation must be paid for by a deconstructed constructor cell of matching size via `match move`), and enforces tail recursion for `fip` (while `fbip` permits non-tail stack recursion). Because `Result@(T, E)` is `[<StackFirst>]` (unboxed on the stack/in registers), `?` propagation incurs zero heap allocations as long as the error payload `E` and any non-trivial `Drop` run on the path are themselves non-allocating and `dup`-free; otherwise the function fails checking.

---

## 4. Closure Capture & Borrowing Semantics

* **Escaping closures (`fn`, `affine fn`):** Auto-capture outer bindings **read-only** (`Copy` bitwise copy or `dup` for Regular RC; capturing `affine` or `local` by auto-capture is rejected). Mutating or passing `mut` on any captured outer `let mut` binding inside a non-`local` closure is a **compile error** (preventing silent mutation of a detached copy/CoW clone; use `local fn` for stack borrowing or `Cell`/`RefCell`/`Mutex` for escaping shared state). Explicit `[move x]` moves `x` into the closure environment (read-only across repeatable `fn` calls; usable by `move` inside single-shot `affine fn`).
* **Non-escaping closures (`local fn`):** Borrow outer stack slots directly (including outer `let mut` bindings) and cannot escape their defining frame.
* **Explicit kinds & `v1` iteration:** Non-mutating `fn(...)` literals coerce upward via `fn` ⊑ `local fn` in callback position; `local` / `affine` / `fip` must be spelled explicitly on the literal when required (automatic kind inference and `for` loops are deferred post-`v1`, with `while`/`loop` and internal `for_each` callbacks covering `v1` iteration).
