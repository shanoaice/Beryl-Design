# Unsafe Beryl & C FFI

> **Spec Version:** `v0.3` · **Status:** Canonical Spec (Phases 1–3)
> **Scope:** The `unsafe` boundary, `forget`/`zeroed`, raw pointers (`*T`, `*mut T`), `Box`/`Rc`/`Arc` raw ops, `ptr::with_*` / `slice::with_raw*` & `core::intrinsics`, `CStr`/`CString`, `extern "C"` declarations, and lexical liveness.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Types & Resources](./types-and-resources.md) · [Core & Std](./core-and-std.md) · [Syntax & Grammar](./syntax-and-grammar.md)

---

## 1. Safety Boundary & Operations Requiring `unsafe`

* **Operations requiring an `unsafe { ... }` block (or `unsafe impl` item):**
  1. Calling an `unsafe fn` or an `unsafe fn(...)` function value (including `mem::forget`, `mem::zeroed`, `ptr::with_*`, `slice::with_raw*`, raw-memory/`ptr` helpers, and `Box`/`Rc`/`Arc` unsafe accessors).
  2. Calling any `extern fn` (all foreign declarations are unsafe to invoke directly).
  3. Implementing an `unsafe trait` via `unsafe impl` (such as certifying `Send` or `Sync` for a wrapper over `!Send`/`!Sync` FFI handles, `*T`/`*mut T`, or `Rc`).
  4. Taking the address of a place (`&place`, `&mut place`) or dereferencing a **raw pointer** (`*ptr`, `(*ptr).field`, `*ptr = val` on `*T` / `*mut T`). Prefix `*x` on safe `Deref` / `DerefMut` types does **not** require `unsafe`. Naming `*T`/`*mut T` in types or private struct fields, passing/copying pointers as inert `Copy` values, and comparing pointers (e.g., `is_null`) remain safe so `std` wrappers stay ergonomic.
* **Explicit `unsafe` blocks inside `unsafe fn`:** An `unsafe fn` declaration marks a **caller precondition**, not an unchecked body—invoking `unsafe` or `extern` operations inside an `unsafe fn` still requires explicit `unsafe { ... }` blocks so the audited unsafe surface stays minimal.
* **What `unsafe` does *not* bypass:** `unsafe` never disables typechecking, lexical `Drop` elaboration, single-ownership move-state checks (e.g., `unsafe { mem::forget(self) }` still consumes `self`), or borrow/parameter-mode soundness checks.
* **Function-value coercions:** Safe function pointers coerce one-way to `unsafe` (`fn ⊑ unsafe fn`), while `unsafe` function pointers never coerce to safe ones.

---

## 2. Resource-Suppression & Zero-Init Primitives

* **`unsafe fn mem::forget@(T)(move x: T)`:** Suppresses `Drop` after explicit fallible teardown. The forget call runs **inside** the consuming teardown method after the explicit release, e.g. `fn close(move self) -> Result@((), IoError) { let r = c_close(self.raw); unsafe { mem::forget(self) }; r }` — the call site `x.close()` is an unmarked move that the compiler elaborates normally. Marked `unsafe` in Beryl (unlike Rust) because bypassing `Drop` on FFI/lock wrappers can leak OS resources or violate typestate invariants.
* **`unsafe fn mem::zeroed@(T: Copy)()`:** Restricted to `T: Copy` (never zero-initializing a heap handle or non-`Copy` resource) yet remains `unsafe` because all-zero bytes may still violate a `Copy` handle or enum invariant (e.g., a null C handle prior to initialization).

---

## 3. Raw Pointers (`*T`, `*mut T`) & Placement Rules

Beryl has no safe unconstrained `&'a T` / `&'a mut T` references; `&place` and `&mut place` are `unsafe` address-of expressions yielding built-in raw pointers (`*T` and `*mut T`):

* **Representation, bounds & traits:** `*T` and `*mut T` accept any `T`. Both are pointer-sized (`void*`-ABI), **`Copy + Clone`**, carry **no RC header**, and implicitly opt out of both `Send` and `Sync` (`!Send`, `!Sync`, matching `extern type`).
* **Forbidden in `boxed type` (CoW safety):** To prevent `boxed` auto-CoW from shallow-copying unmanaged pointers on `mut` field projections, `*T` and `*mut T` fields are **forbidden in `boxed type` declarations**. They are permitted in regular inline `type`s (`Vec`, `Box`, `String`, `#[repr(C)]` FFI structs) that enforce their own aliasing and `Drop`/`Clone` invariants.
* **Address-of (`&place`, `&mut place`), liveness & eager CoW:**
  * **No RC count on `*T`/`*mut T`:** Raw pointers are untagged addresses; copying, storing, or writing through them never bumps RC or triggers CoW.
  * **Lexical liveness & eager CoW on `&mut place`:** Because local bindings follow lexical scope-exit `Drop`, `&place` / `&mut place` points directly at `place` while `place` remains live in its scope (cross-scope retention still requires an owning `Box`/`Rc`/`Arc::into_raw`). Forming `&mut place` eagerly runs the `mut` uniqueness check along any `boxed` prefix of `place` (CoW-cloning and detaching if `strong != 1`) before yielding `*mut T`, whereas `&place` borrows in place.
  * **Inline slot target:** `&x` points directly to `x`'s inline value/slot (including inside `Vec` buffers and `#[repr(C)]` structs), or to the payload slot of a `boxed` cell after uniqueness checks.
* **Dereferencing (`*p`):** Direct `*p` value reads and `*p = val` assignments on raw pointers are restricted to `T: Copy` (bitwise load/store), while field projection/borrowing (`(*p).field`) works on initialized targets. Moving, initializing, or destroying non-`Copy` targets requires explicit `unsafe` primitives (`ptr::read`, `ptr::write`, `ptr::drop_in_place`) so uninitialized or owned slots never leak or double-drop.

---

## 4. Library Smart Pointers (`Box`, `Rc`, `Arc`), `ptr::with_*`, & `core::intrinsics`

Because any non-`Copy` `type` may implement `Drop` and `Clone`, `Box@(T)`, `Rc@(T)`, `Arc@(T)`, `Vec@(T)`, `String`, `Map`, `Slab`, `Cell`, `RefCell`, and `Mutex` are written directly in `std` on top of raw pointers and a tiny core intrinsic set (`UnsafeCell`, `PhantomData`, `Never`, `core::intrinsics::{is_copy, size_of, align_of}`):

### A. `Box@(T)`, `Rc@(T)`, & `Arc@(T)`

* **`Box@(T)`:** Unique 1-word heap allocation (`*mut T`, zero header). `Clone` iff `T: Clone`, `Send` iff `T: Send`, `Sync` iff `T: Sync`. `Box::into_raw` / `Box::from_raw` transfer raw `*mut T` ownership across FFI.
* **`Rc@(T)` & `Weak@(T)` (`!Send`, `!Sync`):** Non-atomic single-threaded RC handle over `{ strong: usize, weak: usize, payload: T }`. `Clone` increments `strong` unconditionally (even when `T` is `!Clone`), never CoW-clones, runs `T`'s `Drop` when `strong` hits `0`, and frees the cell shell when `weak` hits `0`.
  * `Rc::is_unique(mut r)` / `Rc::try_with_mut(mut r, f)` check `strong == 1 && weak == 0`.
  * `Rc::downgrade(r) -> Weak@(T)` increments `weak` directly in the cell header (zero thread-local side tables).
  * `Rc::as_ptr(r)` / `Rc::as_mut_ptr(r)` return raw payload pointers (valid while `r` remains live); `Rc::into_raw` / `Rc::from_raw` transfer a `+1` strong share via the payload pointer.
* **`Arc@(T)` & `ArcWeak@(T)` (`Send + Sync` iff `T: Send + Sync`):** Atomic cross-thread RC handle over `{ strong: AtomicUsize, weak: AtomicUsize, payload: T }`. Implements `Clone` unconditionally, runs `T`'s `Drop` after `fetch_sub(1, Release)` to `0` + `Acquire` fence, and exposes `Arc::downgrade`, `Arc::is_unique`, `Arc::try_with_mut`, `Arc::into_raw`, and `Arc::from_raw` (with no globally sharded weak side table or runtime ST→MT promotion).

### B. Scoped `unsafe` Borrow Primitives & `core::intrinsics`

* **Scoped borrow primitives (zero lifetime annotations):**
  ```text
  pub unsafe fn ptr::with_ref@(T, R, F)(p: *T, f: F) -> R where F: FnOnce(T) -> R
  pub unsafe fn ptr::with_mut@(T, R, F)(p: *mut T, f: F) -> R where F: FnOnce(mut T) -> R
  pub unsafe fn slice::with_raw@(T, R, F)(p: *T, len: usize, f: F) -> R where F: FnOnce([T]) -> R
  pub unsafe fn slice::with_raw_mut@(T, R, F)(p: *mut T, len: usize, f: F) -> R where F: FnOnce(mut [T]) -> R
  ```
  * `Vec`, `Map`, and `Slab` implement `Index`, `IndexMut`, `SliceRange`, and `SliceRangeMut` in `std` via these primitives (after `RangeBounds::resolve` bounds validation).
  * `Cell`, `RefCell`, and `Mutex` wrap `UnsafeCell@(T)` and implement `with_mut` / `borrow` / `borrow_mut` / `lock` via `ptr::with_*` (never `Deref` / `DerefMut`).
* **`core::intrinsics`:**
  * `intrinsics::is_copy@(T)() -> bool`, `intrinsics::size_of@(T)() -> usize`, and `intrinsics::align_of@(T)() -> usize` constant-fold during monomorphization (enabling `memcpy`/`memcmp` fast paths inside `Vec` without trait specialization).

---

## 5. C FFI (`extern type`, `extern fn`, `CStr`/`CString`) & Lexical Liveness

* **`extern type` representation & tier:** An `extern "C" { type Handle; }` declaration represents an opaque pointer-sized (`void*`), pointer-aligned C handle with **no RC header** and **no `Drop`** (`impl Drop for <extern type>` is a compile error; C lifecycle is owned by a wrapper `type` around the handle). Bare `type Handle;` defaults to **move-only (`!Copy`, `!Clone`)**, preventing accidental duplication of raw C resources; non-owning C handles opt into `#[derive(Copy)]`.
* **`!Send` and `!Sync` by default:** Every `extern type` implicitly opts out of `Send` and `Sync`, so wrapper structs containing an `extern type` automatically become `!Send` and `!Sync` unless a wrapper explicitly certifies thread safety with `unsafe impl Send` / `unsafe impl Sync`.
* **FFI string types (`CStr` & `CString`):**
  * `CStr` is a thin **`Copy`** FFI view (`{ ptr: *u8 }`) for C-returned `const char*`, optional `c"..."` static NUL-terminated C literals, and type-safe `extern "C"` signatures.
  * `CString` is an owned affine NUL-terminated buffer (`!Copy`, `Clone`, `Drop`): `CString::new(s: str) -> Result@(CString, NulError)` validates no interior `\0` and appends `\0`; `as_cstr(self) -> CStr` / `unsafe as_ptr(self) -> *u8` remain valid across statements while the `CString` is live in its lexical scope (`with_cstr@(R, F)(self, f: F) -> R where F: FnOnce(CStr) -> R` is also provided for expression-scoped usage); and `into_raw` / `from_raw` transfer C ownership with zero RC overhead.
* **Lexical liveness across `extern fn`:** Because local owners remain live until the enclosing block's closing `}` (rather than dropping early at last use), passing borrowed wrapper fields or `as_cstr` pointers into `extern fn` calls requires no `GC.KeepAlive` ceremony. Typed C buffers and `#[repr(C)]` structs pass as `*T` / `*mut T` (`&place` / `&mut place`); ownership transfer uses `move` / `mem::forget` + paired release wrappers, and C-retained callbacks use `Box::into_raw` / `Rc::into_raw` / `Arc::into_raw`.
