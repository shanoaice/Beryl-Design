# Type System, Traits & Deterministic Resource Management

> **Spec Version:** `v0.3` · **Status:** Canonical Spec (Phases 1–3)
> **Scope:** Traits, associated types (GATs deferred), monomorphization & `dyn Trait`, core ops (`Deref`, `Index`, `SliceRange`, `RangeBounds`, `LoopCtrl`, `PushStep*`, `PullIter`), `Fn`/`FnMut`/`FnOnce`, opt-in `Copy`/`Clone`, `UnsafeCell`, auto traits (`Send`, `Sync`), lexical RAII `Drop`, and `v1` error/concurrency model.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Core & Std](./core-and-std.md) · [Unsafe & FFI](./unsafe-and-ffi.md) · [Syntax & Grammar](./syntax-and-grammar.md) · [Open Questions](../OPEN_QUESTIONS.md)

---

## 1. Traits, Associated Types, Generics & `dyn Trait`

* **Plain coherent traits + associated types (`v1`):** Traits support associated types (`type Item;`) with coherent, non-overlapping `impl Trait for Type` blocks. Generic Associated Types (`GATs`, e.g., `type Mapped@(U);`) are **deferred post-`v1`** (syntax hook retained in [Syntax & Grammar](./syntax-and-grammar.md)). Inherent `impl` blocks follow their own overlap rules: concrete impls for distinct instantiations (e.g., `impl Query@(Unbound)` vs. `impl Query@(Bound)`) never overlap; a **blanket impl** (`impl@(S) Query@(S)`) may coexist with concrete impls, with method resolution preferring the concrete impl whenever the receiver's type is a concrete instantiation. Two blanket impls defining the same method name are an **ambiguity compile error**—`where` clauses never participate in disambiguation.
* **Generics codegen (`v1` Monomorphization):** `v1` compiles generics via **monomorphization** over a **parametric Typed CFG MIR (`.bmir`)**:
  * `.bmir` avoids early layout baking (`mem::size_of@(T)()` remains abstract in MIR).
  * Traits stay first-order and Value-Witness-Table (VWT) compatible, and internal `core::intrinsics::is_copy` maps cleanly to future witness ops—allowing POD-Canon (layout-identical sharing) and VWTs to be added behind the MIR boundary post-`v1` without rewriting Phases 1–3 (see [Open Questions #1](../OPEN_QUESTIONS.md#1-post-v1-generics-codegen-value-witness-tables--pod-canon)).
* **Dynamic dispatch (`dyn Trait`, Phase 3 baseline):** Because Beryl has no unconstrained `&'a T` lifetimes, `dyn Trait` uses a fixed-size 2-word `{ data, vtable }` fat pointer with monomorphized vtables. Owning dynamic values compose cleanly with smart pointers (`Box@(dyn Trait)` for unique ownership including `mut self`, `Rc@(dyn Trait)` / `Arc@(dyn Trait)` for shared read-only dispatch), and non-escaping borrowed `d: dyn Trait` / `mut d: dyn Trait` parameters operate without heap allocation. Remaining details (borrowed vs. boxed default when writing bare `dyn Trait`, object-safety bounds, generic methods, `+ Send`) are tracked in [Open Questions #10](../OPEN_QUESTIONS.md#10-dynamic-dispatch-dyn-trait--existentials) alongside the ABI/layout spec.
* **Core CPS projection, call, range, & iteration traits (`core::ops` / `core::iter`):**
  * `Deref` / `DerefMut`, `Index@(Idx)` / `IndexMut@(Idx)`, and `SliceRange@(Idx)` / `SliceRangeMut@(Idx)` accept generic `F: FnOnce(...) -> R` callbacks (monomorphized directly without indirect-call overhead):

    ```text
    trait FnOnce@(Args) {
        type Output;
        fn call_once(move self, args: Args) -> Self::Output;
    }
    trait FnMut@(Args) where Self: FnOnce@(Args) {
        fn call_mut(mut self, args: Args) -> Self::Output;
    }
    trait Fn@(Args) where Self: FnMut@(Args) {
        fn call(self, args: Args) -> Self::Output;
    }

    trait Deref {
        type Target;
        fn deref_read@(R, F)(self, f: F) -> R
            where F: FnOnce(Self::Target) -> R;
    }
    trait DerefMut where Self: Deref {
        fn deref_mut@(R, F)(mut self, f: F) -> R
            where F: FnOnce(mut Self::Target) -> R;
    }

    trait Index@(Idx) {
        type Output;
        fn index_read@(R, F)(self, idx: Idx, f: F) -> R
            where F: FnOnce(Self::Output) -> R;
    }
    trait IndexMut@(Idx) where Self: Index@(Idx) {
        fn index_mut@(R, F)(mut self, idx: Idx, f: F) -> R
            where F: FnOnce(mut Self::Output) -> R;
    }

    trait SliceRange@(Idx) {
        type Elem;
        fn slice_read@(R, F)(self, idx: Idx, f: F) -> R
            where F: FnOnce([Self::Elem]) -> R;
    }
    trait SliceRangeMut@(Idx) where Self: SliceRange@(Idx) {
        fn slice_mut@(R, F)(mut self, idx: Idx, f: F) -> R
            where F: FnOnce(mut [Self::Elem]) -> R;
    }
    ```

    `Index` and `SliceRange` stay separate because `remote` `[T]` / `mut [T]` slice modes cannot instantiate `Index::Output`.
  * `core::ops` provides `#[derive(Copy)]` range types (`Range@(T)` `a..b`, `RangeFrom@(T)` `a..`, `RangeTo@(T)` `..b`, `RangeFull` `..`, `RangeInclusive@(T)` `a..=b`, `RangeToInclusive@(T)` `..=b`), a single overflow-safe `RangeBounds` helper (`resolve(self, len: usize) -> (usize, usize)` / `try_resolve`), non-generic `LoopCtrl` (`| Continue | Break` for `for!`), plus per-block synthesized `__WithExit` lifting for `with { ... }`.
  * `core::iter` provides `PushStep@(In, Out)` (`step`), `PushStepMut` (`step_mut`), `PushStepMove` (`step_move`), `PushStepToMove` (`step_to_move` for `map`/`filter_map`), and `PullIter@(Item)` (`fn next(mut self) -> Option@(Item)`), driving generic `FnMut(...) -> LoopCtrl` continuations.

---

## 2. Affine Default, Opt-in `Copy` / `Clone`, & `UnsafeCell`

* **Affine default (no `?Dup` bounds):** Unconstrained generic parameters default to move-only (affine) ownership, so `Option@(T)`, `Result@(T, E)`, `Box@(T)`, `Rc@(T)`, `Vec@(T)`, `UnsafeCell@(T)`, `Cell@(T)`, `RefCell@(T)`, `Mutex@(T)`, and CPS return types `R` require no opt-out bound syntax. Generic functions that duplicate values explicitly write `T: Clone`.
* **`Clone` (`#[derive(Clone)]` / `impl Clone`):**
  * `pub trait Clone { fn clone(self) -> Self; }` is opt-in. User structs and enums derive it with "Perfect Derive" bounds via `#[derive(Clone)]` (requiring all fields to be `Clone`), or implement `Clone` manually (e.g. `Vec`, `String`, `Box`, `Rc`, `Arc`).
  * `Rc@(T)` and `Arc@(T)` implement `Clone` unconditionally (incrementing the RC header even when `T` is not `Clone`).
  * `boxed type` declarations automatically synthesize `Clone` (atomic RC increment, requiring all fields to be `Clone`) and forbid manual `impl Clone` / `impl Drop`.
* **Recursive ADTs:** Direct un-indirected recursion on an inline `type` is a compile error. Recursive types must use explicit heap indirection—either `boxed type` (for `Clone` CoW ADTs, requiring `Clone` fields and forbidding `*T`/`*mut T` and `UnsafeCell`) or `Box@(T)` / `Rc@(T)` / `Arc@(T)` / `Vec@(T)` fields inside a regular `type`.
* **No `Escapable` / `?Global` bounds; `remote` views stay 2nd-class:** Every ordinary storable user type is heap-escapable. Only `remote` types (`str`, `[T]`, `mut [T]`, borrowing closures `fn(...) => ...`, and user `remote type` structs) are non-escaping and cannot instantiate generic `type` fields or be returned from functions.
* **`core::cell::UnsafeCell@(T)` (`interior` / `!Freeze`):** Inline `!Copy`, `!Clone` primitive (`!Sync`, `Send` iff `T: Send`) whose `interior` property propagates structurally across fields to suppress `readonly`/`noalias` borrow assumptions and forbid `.rodata` constant promotion. `Cell`, `RefCell`, and `Mutex` are ordinary `std` inline `type` wrappers over `UnsafeCell@(T)`.

---

## 3. Structural Derives & Auto Traits (`Copy`, `Send`, `Sync`)

* **`#[derive(Copy, Clone, Eq, Ord, Hash, Debug, Default)]`:** Compiler-native synthesis during type checking—no procedural macro engine required. Synthesis uses full resolved field types to emit "Perfect Derive" bounds rather than blindly constraining all generic parameters.
  * **`Copy` rules:** Built-in primitives (`i8`–`i64`, `u8`–`u64`, `isize`, `usize`, `f32`, `f64`, `bool`, `char`, `()`), raw pointers (`*T`, `*mut T`, regardless of `T`), `StaticString`, `CStr`, captureless function pointers `fn(...)`, and `core::ops::Range*` types (`when T: Copy`) are `Copy`. User structs/enums and non-owning `extern type` handles opt in via `#[derive(Copy)]` (which implies `Clone`). `Copy` requires unboxed inline layout (or `void*` for `extern type`), and the compiler rejects `#[derive(Copy)]` on `UnsafeCell`/`interior`, `boxed` types, `remote` types, recursive definitions, types implementing `Drop`, or types containing non-`Copy` fields.
* **Auto traits (`#[auto]`) & `unsafe` opt-in:**
  * Beryl defines `#[auto] pub unsafe trait Send {}` and `#[auto] pub unsafe trait Sync {}` as pure marker traits (no compiler-synthesized runtime header traversal). Types opt out via `#[opt_out(Send)]` / `#[opt_out(Sync)]` and manually opt back in via `unsafe impl Send for Type {}` / `unsafe impl Sync for Type {}` (or generic `unsafe impl@(T: ...)`)—specifying both `#[opt_out]` and an explicit `impl` on the same type is a compile error.
  * **Precedence:** An explicit `#[opt_out(Trait)]` or `unsafe impl` replaces structural field-based derivation for `Type`. A safe `impl Send`/`impl Sync` is a compile error, since certifying thread safety over `!Send`/`!Sync` fields (`Rc`, `*T`, `extern type`) is the `unsafe` obligation of [Unsafe & FFI §1](./unsafe-and-ffi.md#1-safety-boundary--operations-requiring-unsafe). Otherwise, a nominal type satisfies an auto trait iff all its fields do.
  * **Default opt-outs & opt-ins (see [Core & Std §4](./core-and-std.md#4-authoritative-auto-trait--layout-matrix-single-source-of-truth) for the complete authoritative table):** `extern type`, `*T` / `*mut T`, `Rc@(T)`, and `Weak@(T)` opt out of both `Send` and `Sync`. `UnsafeCell@(T)` (and thus `Cell@(T)` / `RefCell@(T)`) inherits `Send` (when `T: Send`) while opting out of `Sync`. `Mutex@(T: Send)` opts into `Send + Sync`. `Arc@(T)` and `ArcWeak@(T)` are `Send + Sync` iff `T: Send + Sync`. `boxed type` is `Send + Sync` iff all fields are `Send + Sync`. `Box@(T)`, `Vec@(T)`, `Map@(K, V)`, `Slab@(T)`, and `move` closures derive `Send` from `T: Send` / captures `Send` and `Sync` from `T: Sync` / captures `Sync` (moving `Vec`/`Box` across threads is $O(1)$).

---

## 4. Deterministic Lexical RAII `Drop`

* **`Drop` trait (`fn drop(mut self)`):**
  1. `Drop` may be implemented on **any non-`Copy` `type`** (including `Clone` types such as `Vec`, `String`, `Box`, `Rc`, and `Arc`), **except** `extern type` (opaque C handle with no Beryl lifecycle ownership) and `boxed type` (compiler-managed atomic RC teardown).
  2. `mut self` inside `Drop::drop` is strictly non-escaping (preventing object resurrection and recursive drops). `Drop` is compiler-known and excluded from method/path lookup so user code cannot call `x.drop()` or `Drop::drop(x)` directly.
  3. **Fixed lexical teardown order:** Live bindings drop at the closing `}` of their enclosing lexical scope in **reverse declaration order** (skipping moved-out places). Within each dropped value, `Drop::drop` runs first while all fields are alive, and fields are then dropped in declaration order. Parent-child teardown safety is a library convention: storing an owning (`.clone()`'d) `Rc` / `Arc` handle to the parent wrapper inside the child struct keeps the parent alive until all children drop.
  4. Fallible teardown uses an explicit consuming method (`fn close(move self) -> Result@((), IoError)`): inside `close`, after the explicit release, `unsafe { mem::forget(self) }` suppresses the fallback `Drop`; the call site `x.close()` is an unmarked move (see [Unsafe & FFI](./unsafe-and-ffi.md#2-resource-suppression--zero-init-primitives)).

---

## 5. Error Handling (`v1`) & Concurrency / `v2` Scope

Beryl avoids stack-unwinding exceptions—which require landing pads and cause undefined behavior across C FFI frames—in favor of a two-tier model:

1. **Recoverable errors:** Inline, value-based `Result@(T, E)` with `?` postfix propagation (desugared directly into `match move` + early `return`, ensuring deterministic `drop` calls on error paths with zero wrapper allocations).
2. **Unrecoverable bugs:** Aborting `panic` (prints diagnostics and terminates without unwinding; task-level isolation vs. process abort is deferred to `v2` in [Open Questions #9](../OPEN_QUESTIONS.md#9-non-unwinding-panic--resourcelock-safety-across-tasks-v2)).
3. **Concurrency (`v1` vs. `v2`):**
   * **`v1` ships with:** OS threads (`thread::spawn`, `Arc`, `Mutex`, `Channel`) and `with { ... }` block sugar (`let!`, `if let!`, `match!`, `for! ... in ...`, `|>`, `break!`, `continue!`). General continuation-capturing algebraic effects and `?async` keyword generics are permanently dropped.
   * **Deferred to `v2` (keywords/grammar slots reserved):** Tail-resumptive `with Cap` capability passing (compiled to hidden borrowed pointers on the native stack) and colored stackless state machines (`async fn`, generic `gen fn` / `yield`, sharing one zero-`Pin` MIR state-machine pass that deterministically drops live fields on cancel/early break).
