# Type System, Traits & Deterministic Resource Management

> **Spec Version:** `v0.1.3` · **Status:** Core Draft (Slices 2, 4)
> **Scope:** Traits, associated types, lifetime-free GATs, built-in ownership bounds (`Dup`, `Global`), structural derives (`Copy`, etc.), auto traits, deterministic `Drop`, and v1 error handling.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Unsafe & FFI](./unsafe-and-ffi.md) · [Open Questions](../OPEN_QUESTIONS.md)

---

## 1. Traits, Associated Types & GATs

* Because lifetimes are absent, GATs behave as clean, first-order type families (`type Mapped@(U);`) without higher-ranked trait bounds (`for<'a>`).
* **Compilation strategy *(open decision)*:** The surface language targets dictionary-compatible semantics (avoiding Rust's `dyn`-compatibility and `Sized` restrictions, with coherent traits and post-typecheck erasure of associated types and GATs). Pure uniform-word dictionary passing has known friction with Beryl's unboxed/headerless/stack memory tiers (`[<StackFirst>]`, `Copy`, `affine`, `local`) and implicit value witnesses (`move`, `drop`, `dup`, size/align). Whether `v1` uses monomorphization or Value Witness Tables is tracked in [Open Questions — Generics Codegen](../OPEN_QUESTIONS.md#1-generics-codegen-value-witness-tables-vs-monomorphization).
* **Dynamic dispatch (`dyn Trait`, Slice 4 provisional baseline):** Because Beryl has no `&T`/`Box` or `Sized`, `dyn Trait` is a fixed-size 2-word fat-pointer value `{ data: *mut (), vtable: *VTable }` (`dyn` is reserved in `KW_RESERVED`). Regular RC values store their existing `[ rc_word | payload ]` pointer in `data` directly (zero extra boxing); `Copy`/`affine`/`[<StackFirst>]` values box into `[ rc_word | payload: T ]` (with `local dyn Trait` able to borrow stack slots without heap allocation). `VTable` carries witness functions (`drop`, `dup` when `Dup`, `cow_clone` for `mut self` MVS CoW, `mark_mt` when `Send`) alongside trait methods. Generic methods on `dyn Trait` and `dyn` tier bounds remain open in [Open Questions — Dynamic Dispatch](../OPEN_QUESTIONS.md#10-dynamic-dispatch-dyn-trait--existentials).

---

## 2. Built-in Ownership Bounds (`Dup` & `Global`)

* **Default bounds (`T: Dup + Global`):** Unconstrained generic parameters default to regular, duplicable, heap-escapable types (`Dup + Global`), keeping standard collections (`List@(T)`, `Map@(K, V)`) free of bound clutter.
* **Structural propagation ("Perfect Derive" style):** `Dup` (violated by `affine type`) and `Global` (violated by `local type`) act as built-in structural auto-traits. Regular generic ADTs (`Result`, `Option`, tuples) satisfy `Dup`/`Global` iff all instantiated payload types do—so `Result@(Query@(Unbound), DbError)` automatically becomes `affine` (`!Dup`).
* **Opt-out bounds (`?Dup`, `?Global`):**
  * `T: ?Dup` (used on `Result@(T: ?Dup, E: ?Dup)`, `Option@(T: ?Dup)`, `mem::forget@(T: ?Dup)`) allows `affine` arguments; the body is checked under `affine` rules (no `dup`, must `move`).
  * `T: ?Global` (used on borrow-only utilities like `io::println@(T: ?Global + Debug)`, `assert_eq`) allows `local` arguments; the body is checked under `local` rules (borrowing and trait calls allowed; storing on the heap, capturing in non-`local` closures, or returning `T` rejected). See [Open Questions](../OPEN_QUESTIONS.md#3-global-adoption-boundary-in-corestd) on limiting stdlib sprawl.

---

## 3. Structural Derives & Auto Traits

* **`[<Derive(Copy, Eq, Ord, Hash, Debug, Default)>]`:** Compiler-native synthesis during type checking—no procedural macro engine required. Because synthesis has full type information, it automatically generates "Perfect Derive" bounds based on actual field types rather than blindly constraining all generic parameters.
  * **`Copy` rules:** Built-in primitives (`i8`–`i64`, `u8`–`u64`, `isize`, `usize`, `f32`, `f64`, `bool`, `char`, `()`) and raw pointers (`*T`, `*mut T`, regardless of `T`'s tier) are `Copy`; user structs/enums opt in via `[<Derive(Copy)>]` (including conditional Perfect Derive on generic wrappers like `Option@(T)` / `Result@(T, E)`). `Copy` implies unboxed value layout (no Perceus RC header, subsuming `[<StackFirst>]`) and `Dup + Global`; the compiler rejects `[<Derive(Copy)>]` on `affine`/`local` types, recursive definitions, types implementing `Drop`, or types containing Regular RC/`affine`/`local` fields.
* **Auto traits & `unsafe` opt-in:** Auto traits are declared via `[<Auto>] pub unsafe trait Send` (or safe `[<Auto>] trait ...`), opted out via `[<OptOut(Send)>]` (avoiding negative-impl grammar), and manually opted back in via `unsafe impl Send for Type {}` (or `unsafe impl@(T: Send) ...`; see [Unsafe & FFI](./unsafe-and-ffi.md) for `unsafe` obligations).
  * **Precedence:** An explicit `[<OptOut(T)>]` or explicit `(unsafe)? impl ... T for Type` replaces structural field-based derivation for `Type` (specifying both on the same type is a compile error). Otherwise, a nominal type satisfies an auto trait iff all its fields do.
  * **`Send` & `mark_mt` promotion:** Because Perceus cells start in single-threaded (ST) mode, `Send` (`Self: ?Dup`, `Global`) carries `unsafe fn mark_mt(self)` to promote reachable RC headers to multi-threaded (MT) mode before cross-thread transfer (`Self: ?Dup` lets `affine` resources with RC fields implement `Send` without requiring `Dup`):
    1. When an `unsafe impl Send for Type {}` omits `mark_mt` (typical for wrappers over `extern type` or `*T`), the compiler still synthesizes the default structural traversal over `Type`'s `Send` fields (skipping `Copy`/`!Send` fields and short-circuiting in $O(1)$ on already-MT/persistent headers).
    2. Containers storing elements behind raw pointers (`Vec@(T)`, `Map@(K, V)`) override `Send::mark_mt` to mark their buffer header (via `RcRaw::mark_mt`) and walk `0..len` elements (a compile-time no-op when `T: Copy`). Even when overridden, the compiler still automatically marks `Self`'s own outer Regular RC header if `Self` is a Regular RC heap type.
    3. Cross-thread boundaries (`thread::spawn`, `Mutex::new`/store/guard release, `OnceLock::set`, `Channel::send`) invoke `Send::mark_mt` on transferred/stored payloads (skipping `T: Copy`) before another thread can observe them.

---

## 4. Deterministic `Drop`

Perceus's precise, non-moving reference counting eliminates C#/.NET-style finalizer threads, `IDisposable` boilerplate, and `fixed` memory pinning.

* **`Drop` trait (`fn drop(mut self)`):**
  1. `mut self` inside `Drop::drop` is strictly non-escaping (prevents object resurrection and recursive drops). User code cannot call `x.drop()` directly.
  2. **Fixed teardown order:** `Drop::drop` runs first while all fields are alive; fields are then dropped in declaration order. Parent-child teardown safety is enforced by storing an owning (`dup`'d) RC handle to the parent wrapper inside the child struct — never a borrow — so the parent stays alive until all children drop; field declaration order then fixes the teardown sequence.
  3. Types implementing `Drop` (or containing `Drop` fields) are excluded from Perceus's in-place reuse pass.
  4. Works uniformly for both `affine` types (drops at single owner's last use) and shared RC types (drops synchronously when refcount hits 0).
  5. Fallible teardown uses an explicit consuming method (`fn close(move self) -> Result@((), IoError)`) paired with `unsafe fn forget@(T: ?Dup)(move x: T)` to suppress the fallback destructor (see [Unsafe & FFI](./unsafe-and-ffi.md)).

---

## 5. Error Handling (v1)

Beryl avoids traditional stack-unwinding exceptions—which require landing pads, break `fip` zero-allocation guarantees, and cause undefined behavior across C FFI frames—in favor of a two-tier model:

1. **Recoverable errors:** Value-based, `[<StackFirst>]` `Result@(T, E)` with `?` postfix propagation (desugared directly into `match move` + early `return`, ensuring Perceus emits deterministic `drop` calls on error paths). Because `Result@(T, E)` is unboxed under `[<StackFirst>]`, `?` works directly inside `fip` / `fbip` functions with zero wrapper allocations whenever `E` and error-path `Drop` runs are themselves non-allocating.
2. **Unrecoverable bugs:** Aborting `panic` (prints diagnostics and terminates the process/task without unwinding).
