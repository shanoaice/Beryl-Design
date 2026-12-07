# Unsafe Beryl & C FFI

> **Spec Version:** `v0.1.3` · **Status:** Core Draft (Slices 2, 4)
> **Scope:** The `unsafe` boundary, `forget`/`zeroed`, raw pointers (`*T`, `*mut T`), `RcRaw@(T: ?Dup)`, `extern "C"` declarations, and the opaque-call liveness rule.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Types & Resources](./types-and-resources.md) · [Syntax & Grammar](./syntax-and-grammar.md)

---

## 1. Safety Boundary & Operations Requiring `unsafe`

* **Operations requiring an `unsafe { ... }` block (or `unsafe impl` item):**
  1. Calling an `unsafe fn` or an `unsafe fn(...)` function value (including `mem::forget`, `mem::zeroed`, raw-memory/`ptr` helpers, and `RcRaw` unsafe accessors).
  2. Calling any `extern fn` (all foreign declarations are unsafe to invoke directly).
  3. Implementing an `unsafe trait` via `unsafe impl` (such as certifying `Send` for a wrapper over `!Send` FFI handles, `*T`/`*mut T`, or `RcRaw`).
  4. Taking the address of a place (`&place`, `&mut place`) or dereferencing a raw pointer (`*ptr`, `(*ptr).field`, `*ptr = val`). Naming `*T`/`*mut T` in types or private struct fields, passing/copying pointers as inert `Copy` values, and comparing pointers (e.g., `is_null`) remain safe so `std` wrappers stay ergonomic.
* **Explicit `unsafe` blocks inside `unsafe fn`:** An `unsafe fn` declaration marks a **caller precondition**, not an unchecked body—invoking `unsafe` or `extern` operations inside an `unsafe fn` still requires explicit `unsafe { ... }` blocks so the audited unsafe surface stays minimal.
* **What `unsafe` does *not* bypass:** `unsafe` never disables typechecking, Perceus `dup`/`drop` insertion, `affine` single-ownership checks (e.g., `unsafe { mem::forget(move self) }` still consumes `self`), `local` escape checks, or `fip` zero-allocation verification (`fip` code calling an `unsafe` helper requires an explicit `unsafe fip fn` contract).
* **Function-value coercions:** Safe `fn` coerces one-way to `unsafe fn` (`fn` ⊑ `unsafe fn`, symmetric with `fip` ⊑ `fbip` ⊑ `fn` in [Syntax & Grammar](./syntax-and-grammar.md)), while `unsafe fn` never coerces to safe `fn`.

---

## 2. Resource-Suppression & Zero-Init Primitives

* **`unsafe fn forget@(T: ?Dup)(move x: T)`:** Suppresses `Drop` after explicit fallible teardown (`close`/`finalize`). Marked `unsafe` in Beryl (unlike Rust) because bypassing `Drop` on `affine` or FFI wrappers can leak OS resources or violate typestate and parent-teardown invariants.
* **`unsafe fn mem::zeroed@(T: Copy)()`:** Restricted to `T: Copy` (never zero-initializing a Perceus RC pointer) yet remains `unsafe` because all-zero bytes may still violate a `Copy` handle or enum invariant (e.g., a null C handle prior to initialization).

---

## 3. Raw Pointers (`*T`, `*mut T`) & Placement Rules

Beryl has no safe first-class reference types (`&T`/`&mut T`) or lifetimes; `&place` and `&mut place` are `unsafe` address-of expressions yielding built-in raw pointers (`*T` and `*mut T`):

* **Representation, bounds & traits:** `*T` and `*mut T` accept `T: ?Dup + ?Global`. Both are pointer-sized (`void*`-ABI), **`Copy`** (regardless of whether `T` is Regular RC, `affine`, or `local`), carry **no Perceus RC header**, and implicitly opt out of `Send` (`!Send` by default, matching `extern type`).
* **Forbidden in Regular RC `type`s (CoW safety):** To prevent Perceus's field-wise auto-CoW from shallow-copying unmanaged pointers—without coupling `Drop` to mutability rules—`*T` and `*mut T` fields are **forbidden in Regular RC `type`s**. They are allowed only in `affine type`, `local type`, and `[<Derive(Copy)>]` structs/enums (e.g., `[<ReprC>]` FFI structs or `affine` buffer owners).
* **Address-of (`&place`, `&mut place`), liveness & eager CoW:**
  * **No RC count on `*T`/`*mut T`:** Raw pointers are untagged addresses; copying, storing, or writing through them never bumps RC or triggers CoW.
  * **Statement-scoped liveness:** `&place` / `&mut place` does not bump RC; instead, Perceus extends `place`'s liveness through the end of the enclosing statement (matching the opaque-call liveness rule, uniformly across RC, `affine`, `local`, and `Copy` places). Cross-statement retention of RC objects requires an explicit owner or `RcRaw::into_raw` / `anchor`.
  * **Eager CoW on `&mut place`:** Forming `&mut place` eagerly runs Beryl's `mut` uniqueness check along any Regular RC prefix of `place` (CoW-cloning and detaching if `rc > 1`) before yielding `*mut T`, whereas `&place` borrows in place.
  * **Slot vs. inline target:** For `Copy`, `affine`, `local`, and `[<ReprC>]` types, `&x` points directly to the inline value; for Regular RC types, `&x` points to the storage slot holding the RC handle (matching `mut x: T` and buffer element slots in `Vec@(T)`).
* **Dereferencing (`*p`):** Direct `*p` value reads and `*p = val` assignments are restricted to `T: Copy` (bitwise load/store), while field projection/borrowing (`(*p).field`) works on initialized targets. Moving, initializing, or destroying non-`Copy` (`RC` or `affine`) targets requires explicit `unsafe` primitives (`ptr::read`, `ptr::write`, `ptr::drop_in_place`) so uninitialized or shared RC slots never leak or double-drop.

---

## 4. Perceus RC Intrinsics (`RcRaw@(T: ?Dup)`)

To keep Regular RC `type`s pure MVS while enabling shared-identity primitives (`Mutex@(T)`, `RefCell@(T)`, `Cell@(T)`, `OnceLock@(T)`) and Swift-style CoW containers (`Vec@(T)`, `String`) in `core`/`std` without coupling `Drop` to CoW rules, `core` exposes a small compiler-intrinsic non-CoW RC cell handle `RcRaw@(T: ?Dup)`:

* **Bounds, layout & traits:** `RcRaw@(T: ?Dup)` retains the default `Global` bound (preventing `local` types from escaping to the heap), allocates `[ rc_word: isize | payload: T ]` (always allocating at least the 1-word `rc_word` header, even when `T` is zero-sized; see [Memory & Ownership](./memory-and-ownership.md#perceus-rc-header-biased-stmt-promotion--overflow-saturation)), is **`Dup`** even when `T` is `affine` (duplicating the handle shares the single `T`), is **never** auto-CoW'd, `[<StackFirst>]`, or `fip`-reused, and is **`[<OptOut(Send)>]`** by default. Safe library wrappers opt back in via `unsafe impl@(T: Send) Send` when sound (`Mutex@(T)`, or `Vec@(T)` which mutates buffers only when unique), while `RefCell@(T)` and `Cell@(T)` stay `!Send`. *(Because `Vec@(T: ?Dup)` CoW-clones elements on `mut` resize/push, `Vec` stays conditionally `Dup` iff `T: Dup`, whereas `Mutex@(T: ?Dup)` / `RefCell@(T: ?Dup)` are unconditionally `Dup`.)*
* **Intrinsic surface:**
  * `RcRaw::new(move val: T) -> RcRaw@(T)` — Allocates a Perceus RC cell (`rc_word = 1`, ST mode) owning `val`.
  * `RcRaw::is_unique(mut self) -> bool` — Checks uniqueness under exclusive `mut self` slot access (`rc_word == 1` in ST mode; MT count `1` with `Acquire` fence in MT mode), enabling CoW buffer reuse in `Vec@(T)` without a duplicate manual refcount.
  * `RcRaw::mark_mt(self) -> bool` — Promotes the cell's `rc_word` from ST to MT mode, returning `true` iff this call performed the ST → MT transition and `false` if already MT or persistent (`O(1)` short-circuit for DAGs and cyclic graphs). Used by manual `Send::mark_mt` implementations (`Vec`, `Mutex`) and before handing pointers across threads via `into_raw`.
  * **Lazy `Weak` handles (`HAS_WEAK_BIT` + sharded `WeakBlock`):** `RcRaw` supports optional weak handles without adding a `weak` field to every Perceus header. Calling `downgrade` promotes an ST cell to MT (keeping ST fast paths free of weak checks), sets `HAS_WEAK_BIT` in `rc_word`, and attaches a `WeakBlock { lock, obj_ptr, weak_rc, alive }` in a sharded runtime table. MT `dup`/`drop` still use `atomic_fetch_add`/`fetch_sub`; when strong count drops to `0` with `HAS_WEAK_BIT` set, `drop` acquires `WeakBlock.lock`, sets `alive = false`, removes the table entry, drops `WeakBlock`'s own ref, and immediately frees `obj` (zero zombie payload retention). `Weak::upgrade` acquires `WeakBlock.lock` and, if `alive`, atomically increments `rc_word` via `try_inc_non_zero` CAS.
  * `unsafe fn RcRaw::as_ptr(self) -> *T` / `unsafe fn RcRaw::as_mut_ptr(self) -> *mut T` — Returns a raw pointer to `payload` inside the RC cell (statement-scoped liveness while `self` is borrowed; no CoW), enabling in-place interior mutability over `affine` or `Copy` payloads.
  * `unsafe fn RcRaw::into_raw(move self) -> *mut T` / `unsafe fn RcRaw::from_raw(ptr: *mut T) -> RcRaw@(T)` — Transfers one live RC share across FFI boundaries (`into_raw` callers targeting background C threads must ensure `mark_mt` was called first). `into_raw` consumes one handle without decrementing `rc_word` and returns `*mut T` to `payload`; `from_raw` recovers the cell by subtracting the payload offset for `T` (`ptr - offset_of_payload(T)`) and adopts that held `+1` share back into Perceus RC (never pass `(count, ptr)`, as concurrent `.dup()`/`drop` makes any snapshot count stale). Callers must guarantee `ptr` came from `RcRaw::into_raw@(T)` for the same `T` and is passed to `from_raw` at most once (never passing `as_mut_ptr` pointers or calling `from_raw` twice; leaking without `from_raw` leaks that single share).

---

## 5. C FFI (`extern type`, `extern fn`) & the Opaque-Call Rule

* **`extern type` representation & tier:** An `extern "C" { type Handle; }` declaration represents an opaque pointer-sized (`void*`-ABI) C handle with **no Perceus RC header** and **no `Drop`**. Bare `type Handle;` defaults to **`Copy`** (safe for `unsafe { mem::zeroed }`, `mut out: Handle` out-parameters as `void**`, pass-by-value `void*`, and reading inside `Drop::drop`); `affine type Handle;` and `local type Handle;` opt out of `Copy` for single-owner or callback-scoped raw handles.
* **`!Send` by default:** Every `extern type` implicitly opts out of `Send` (like `*T` / `*mut T` and raw pointers in Rust), so wrapper structs containing an `extern type` automatically become `!Send` unless a wrapper explicitly certifies thread safety with `unsafe impl Send for Wrapper {}`.
* **Opaque-call liveness rule:** A borrow passed across any boundary the compiler cannot fully analyze (`extern fn`, `unsafe fn`, dynamically dispatched `fn` value) stays live through return — the call itself counts as a use, so Perceus never sinks its `drop` into the call frame. Everywhere else last-use dropping and reuse are unaffected. Passing wrapper types to `extern fn` via default immutable borrow is therefore sound without `GC.KeepAlive` ceremony. Typed C buffers and `[<ReprC>]` structs pass as `*T` / `*mut T` (`&place` / `&mut place`); ownership transfer uses `forget`/paired release with `affine` wrappers, and C-retained callbacks use either `RcRaw::into_raw`/`from_raw` or an explicit anchor table (`anchor`/`unanchor!`: leak-on-miss, never UB) — no pinning required since Perceus is non-moving.
