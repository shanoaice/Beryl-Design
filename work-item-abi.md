# Work Item: ABI & Layout Design (`v0.3`)

> **Status:** Active — staging decision log, **not canonical spec**
> **Started:** 2026-12-10
> **Scope:** Value layout, Beryl internal calling convention, `extern "C"` ABI, `#[repr(C)]` / `#[repr(transparent)]`, `extern type`, `dyn Trait` erasure, `.bmeta` layout serialization.
> **Rule:** Decisions here are provisional until the exit criteria in §8 are met. Do **not** edit `docs/*.md` or retire `SOUNDNESS.md` entries until then. Once settled and folded into `docs/`, delete or archive this file.

---

## 1. Why this work item exists

The workspace currently has no canonical ABI/layout document. This blocks or leaves open:

- `SOUNDNESS.md`: **M-16** (`extern fn` parameter ABI), **M-17** (layout/ABI spec), **C-20** (`dyn Trait` `data` semantics), **D-13** (`dyn` witness table).
- `OPEN_QUESTIONS.md` #10: `dyn Trait` representation (Q1), generic method dispatch (Q2), tiered bounds (Q3).
- `docs/compiler-architecture.md` §4: Phase 3 separate compilation needs serialized type layouts.
- `README.md` / `examples/sample-sqlite.brl`: current FFI examples presume ABI rules that are not written down.

ABI is not one document. It has four separable contracts:

| Contract | Content | Related ledger entries |
| --- | --- | --- |
| Value layout | size/align, field offsets, enum tag, RC/CoW cell, array stride, closure/`dyn` shape | M-17 |
| Calling convention | Beryl internal calls, `extern "C"` parameters/returns, parameter modes | M-16, M-17 |
| Binary metadata | `.bmeta` layout descriptors, ABI version, layout hash, symbols | M-17, compiler-architecture §4 |
| Type erasure / FFI types | `dyn Trait` `data` + vtable, `extern type` (opaque pointee), `#[repr(C)]` | M-17, C-20, D-13 |

---

## 2. Locked decisions

### A-01 — ABI surfaces are separate

Value layout, calling convention, `.bmeta` metadata, and erased/FFI type representation are four separate contracts. A decision in one does not silently define the others. `#[repr(C)]` is a layout promise, not an FFI/auto-trait promise; extern eligibility is gated separately (A-13).

### A-02 — `Blittable(T)` is a recursive representation property

`Blittable(T)` means every part of a **value** `T` has a C-representable layout and contains no Beryl-managed metadata (no RC/atomic count header, no vtable, no fat pointer, no remote-view state, and no hidden ownership metadata). It is **structural**: a user aggregate is `Blittable` iff it is non-ZST and all of its fields are `Blittable`.

- `Blittable` is representation-only: it does **not** imply `Copy`, `Clone`, `Drop`, or `#[repr(C)]`.
- A non-`Copy` aggregate with `Blittable` fields is still `Blittable`; extern by-value parameter transfer then requires `move` (A-06).
- Compiler-internal drop flags for path-dependent moves are not part of the value representation and do not affect `Blittable`. A `Drop` implementation alone does not disqualify a type, though owning fields (`Box`, `Rc`, `String`, `Vec`, `CString`) do.
- `Blittable` does not imply `#[repr(C)]`, and `#[repr(C)]` does not require `Blittable` fields. Extern signatures require both (A-13).
- An `extern type` pointee is not a value; `Blittable` applies to the pointer values `*Handle` / `*mut Handle`, not to `Handle` itself (A-08).

| Type | Blittable | Notes |
| --- | :---: | --- |
| `i8..i64`, `u8..u64`, `isize`, `usize`, `f32`, `f64` | ✅ | Fixed width; `isize`/`usize` map to `intptr_t`/`size_t` |
| `bool` | ✅ | 1 byte / align 1; C `_Bool`/C++ `bool` (A-03) |
| `c_char`, `c_short`, `c_int`, `c_long`, ... | ✅ | Target-defined C primitive aliases (A-14) |
| `char` | ❌ | 4-byte Unicode scalar with no portable C equivalent; use `u32` |
| `*T`, `*mut T` | ✅ | Pointer value itself (see A-19 for pointee rules) |
| `extern type` (pointee) | N/A | Not a value type; only `*Handle` / `*mut Handle` are values (and `Blittable`) (A-08) |
| `CStr` | ✅ | Thin `Copy` `{ ptr: *u8 }` extern string type; `c"..."` literals have this type (A-13, A-16) |
| `[T; N]` | ✅ iff `T: Blittable` and `N > 0` | Fixed inline array (`[T; 0]` is ZST ❌); not extern-capable by itself (C array parameters decay; use `*T`/`*mut T` + length or a `repr(C)` wrapper) |
| `repr(C)` / `repr(transparent)` aggregate | ✅ iff non-ZST and all fields `Blittable` | `#[repr(C)]` with a non-`Blittable` or ZST field is layout-valid but not `Blittable` |
| Default / `repr(Beryl)` struct or enum | ✅ iff non-ZST and all fields `Blittable` | `Blittable` in representation, but not extern-compatible without a C-compatible repr (A-13) |
| `Option<T>`, `Result<T, E>` | ✅ iff all payload types `Blittable` | Representation-`Blittable` (except niche/tag rules), never an extern signature type (no C repr) |
| `str`, `[T]` | ❌ | Two-word `{ ptr, len }` remote views (`!Copy`, `!Clone`); non-escaping (local `let`, params, `remote type` fields only) |
| `mut [T]` | — | Parameter mode over `[T]` (`fn(mut xs: [T])`), not a type |
| `StaticString` | ✅ | Two-word `{ ptr, len }` `.rodata` view (`Copy`, storable/returnable); not extern (no C repr) |
| `Vec<T>`, `String` | ❌ | Owning inline `{ ptr, len, cap }` buffer |
| `Box`, `Rc`, `Arc`, `Weak`, `ArcWeak`, `boxed` | ❌ | Owning pointer or RC/atomic cell handle |
| `dyn Trait`, `dyn fn`/`mut fn`/`once fn` | ❌ | Two-word `{ data, vtable }` (paused under O-09) |
| `fnptr(A) -> B` (captureless Beryl) | ✅ | One-word `Copy` code pointer (internal ABI; distinct from closure forms `fn`/`mut fn`/`once fn`; not an extern type) |
| `unsafe extern "C"? fn(Params) -> R` | ✅ | One-word nullable `Copy` C function pointer (`Send + Sync`, captureless only; A-24) |
| Borrowing `fn(...) => ...` | ❌ | Non-escaping anonymous capture struct (stack-slot pointers); no stable ABI |
| `move fn(...) => ...` | ✅ iff non-ZST and all captures `Blittable` | Concrete anonymous capture struct; never an extern signature type (no C repr; A-24) |
| `Cell`, `RefCell`, `Mutex`, `UnsafeCell` | ❌ | Interior mutability / hidden state |
| `CString` | ❌ | Owning NUL-terminated buffer; use `with_cstr` / `as_ptr` |
| `()`, empty struct, `[T; 0]`, `PhantomData@(T)` | ❌ | ZSTs have no portable C value; any ZST field poisons an aggregate for `Blittable`/extern |
| `Never` / empty enum | ❌ | Uninhabited; no C value |

Notes on specific categories:

- **C strings:** `c"..."` is a static NUL-terminated `CStr` literal (`Copy`, `.rodata`, zero allocation); ordinary `"..."` remains `StaticString` with no implicit conversion. Interior `\0` policy, exact byte-escape set, `CStr` literal patterns, and any `StaticString -> CStr` coercion are deferred to the string-literal design.
- **Remote views & `let!`:** `str` / `[T]` participate in type checking and trait bounds as `remote` types (so they cannot instantiate ordinary generic `type` fields). `let!` is required for CPS projections (`v[a..b]`, `map[k]`, `*deref`) because the view is yielded into a callback and cannot escape it.
- **Closures:** Captureless closures coerce to `fnptr(A) -> B`. A zero-capture `move` closure is a ZST and follows the ZST rule.

### A-03 — `bool` is FFI-safe; `char` is not

Follow Rust's `improper_ctypes` classification:

- `bool`: 1 byte, align 1; `false = 0x00`, `true = 0x01`; any other bit pattern is UB. C must pass `0`/`1`, and Beryl always sends `0`/`1`. On a target where C `_Bool` is not 1 byte, `bool` is not `Blittable` and the compiler must reject it (use `u8`).
- `char`: 4-byte Unicode scalar; C has no portable equivalent. Use `u32` and validate at the boundary.

Evidence: Rust [`improper_ctypes.rs`](https://doc.rust-lang.org/beta/nightly-rustc/src/rustc_lint/types/improper_ctypes.rs.html) marks `ty::Bool => FfiSafe`, `ty::Char => FfiUnsafe`; decision context in [rust-lang/rust#95184](https://github.com/rust-lang/rust/issues/95184).

### A-04 — No implicit slice expansion

`[T]` / `mut [T]` are never accepted in `extern` signatures and are never expanded into `(ptr, len)`. Callers must write explicit `*T` / `*mut T` (plus a `usize` length if it is expected).

### A-05 — `extern` signatures contain no Beryl borrow modes

At the **grammar level**, `extern` function parameters cannot use `mut` or `self`. The parser rejects them with targeted diagnostics. (This restricts parameter modes, not types: `*mut T` remains a legal raw pointer type.)

### A-06 — `extern` parameter modes and by-value ownership transfer

Let `T` be a **value type** that is both `Blittable` and C-compatible (A-13).

| Form | `T: Copy` | `T: !Copy` | C side |
| --- | --- | --- | --- |
| `x: T` | ✅ by value | ❌ compile error | `T` |
| `move x: T` | ✅ (redundant; lint) | ✅ by value, source invalidated | `T` |
| `x: *T` | ✅ | ✅ | `const T*` |
| `x: *mut T` | ✅ | ✅ | `T*` |
| `mut x: T` | ❌ | ❌ | — |
| `self` | ❌ | ❌ | — |

Additional rules:

- `move x: T` on `T: Copy` is allowed with a lint recommending `x: T`.
- Non-`Copy` `x: T` is a compile error (avoiding a hidden `const T*` borrow).
- Out-parameters use `*mut T` (there is no `mut out: T` form). For a non-`Copy` value `T`, use `MaybeUninit@(T)` (`as_mut_ptr` / `assume_init`) or `ptr::write` / `ptr::read` (A-22). For an opaque handle, the out-parameter is `*mut *mut Handle`.
- Returning a non-`Copy` value `T` by value transfers ownership from C to Beryl (return types follow A-13 and A-08).

An `extern type` pointee is not covered here. It is not a value type and may appear only behind a raw pointer (`*Handle` / `*mut Handle`, or `*mut *mut Handle` for out-parameters). For details, see A-08.

### A-08 — `extern type`: opaque pointee, pointer-only, and lifecycle

- `extern "C" { type Handle; }` declares an opaque C pointee corresponding to an incomplete C type (`struct Handle;`). It is not a value type: it has no known size or alignment, and no value of `Handle` can exist.
- `Handle` may appear **only** as the pointee of a raw pointer:
  - `*Handle` ↔ `const Handle*`
  - `*mut Handle` ↔ `Handle*`
  - `*mut *mut Handle` ↔ `Handle**` (out-parameter slot)
  Both pointer types are thin, one-word, pointer-sized/aligned, `Copy`, and have no drop glue.
- Bare `Handle` is rejected everywhere a value type is required: parameters, returns, locals, struct/enum/tuple fields, arrays/slices (`[Handle; N]`, `[Handle]`), generic value arguments (`Box@(Handle)`, `Rc@(Handle)`, `Arc@(Handle)`, `Vec@(Handle)`, `Option@(Handle)`, `Result@(Handle, E)`, `Cell@(Handle)`, `Mutex@(Handle)`, etc.), `size_of@(Handle)()` / `align_of@(Handle)()`, `mem::zeroed@(Handle)`, `mem::forget(x: Handle)`, `ptr::read@(Handle)` / `ptr::write@(Handle)` / `ptr::drop_in_place@(Handle)`, and pointer arithmetic on `*Handle` / `*mut Handle` (stride unknown).
- `Handle` has no `Copy`, `Clone`, or `Drop`; `impl Drop`, `#[derive(Copy)]`, and `#[derive(Clone)]` on an `extern type` are compile errors.
- Lifecycle is owned by a wrapper `type` storing a pointer (e.g., `type DbConnInner { raw: *mut RawDb }`) whose `Drop` calls the C release function.
- Every `extern type` (and raw pointers to it) is `!Send + !Sync` by default; wrappers opt in explicitly via `unsafe impl Send` / `unsafe impl Sync`.
- Compiler-known `PhantomData@(T)` is the sole generic exemption: `T` may be an opaque pointee because `PhantomData` stores no `T` and runs no `T` drop glue.
- `Option@(*mut Handle)` has no null niche (null is a valid pointer); `Option@(Handle)` is rejected.
- `void*` is `*mut ()` (or `*mut c_void` if a future `c_void` opaque pointee is added), never a value of an `extern type`.
- `#[repr(C)]` / `#[repr(transparent)]` do not apply to `Handle`. A `#[repr(C)]` struct may hold `*Handle` / `*mut Handle` fields, never `Handle` by value.
- `.bmeta` records `kind = opaque_pointee` for `Handle` with no size/align; pointer types record target pointer size/align and no payload layout.

### A-09 — `extern` grammar split

Proposed grammar patch (preserves LL(1) with minimal parser impact):

```ebnf
fn_sig_head     = "unsafe"? "fn" IDENT generic_params? ;
fn_sig_tail     = ( "->" type )?
                  (* v2 hook: ( "with" effect_row )? *)
                  where_clause? ;

fn_sig          = fn_sig_head "(" param_list? ")" fn_sig_tail ;
extern_fn_sig   = fn_sig_head "(" extern_param_list? ")" fn_sig_tail ;

param_list        = param ( "," param )* ","? ;
param             = param_mode? "self"
                  | param_mode? IDENT ":" type ;
param_mode        = "mut" | "move" ;

extern_param_list = extern_param ( "," extern_param )* ","? ;
extern_param      = "move"? IDENT ":" type ;

extern_decl = "extern" STR_LIT?
              ( "type" IDENT ";"
              | extern_fn_sig ";"
              | "{" ( attr_block* ( "type" IDENT ";" | extern_fn_sig ";" ) )* "}" ) ;
```

Parser & semantic notes:

- `extern_param = "move"? IDENT ":" type` is LL(1); `extern_decl` branches remain mutually exclusive (`type`, `unsafe`/`fn`, `{`).
- `attr_block*` before `type` is kept for metadata; `#[derive(Copy)]`/`Clone` on an `extern type` is rejected semantically (A-08).
- Targeted parser diagnostics for `mut` / `self` are straightforward because both are hard keywords.
- AST can reuse `Param`/`FnSig`, constraining extern `Param` modes to none or `move`.
- Remaining semantic checks: `Blittable(T)` + C-compatible repr (A-13), value-type check for bare `T`, redundant `move` lint on `Copy`, and the `PhantomData@(T)` opaque-pointee exemption.

### A-10 — Heap handle & view layouts

Each heap family has its own handle and allocation layout:

- **`Box@(T)` — unique, zero-header**
  - 1-word `*mut T` pointing directly at the payload (`size_of@(Box@(T)) = size_of@(*mut T)()`). No header or count.
  - When `size_of@(T)() == 0`, `Box@(T)` performs no heap allocation and stores a non-null `align_of@(T)()`-aligned dangling pointer (`Option@(Box@(T))` null niche holds uniformly).
  - `Box::into_raw` / `Box::from_raw` transfer `*mut T` (guarding `size_of@(T)() != 0` before deallocating).
  - `Drop` drops `T` and frees the allocation (when non-ZST); `Clone` iff `T: Clone` (deep clone); `Send`/`Sync` iff `T`. Requires `T` to be a value type.
- **`Vec@(T)` / `String` — unique inline header**
  - Inline `{ ptr, len, cap }`; `ptr` points at element 0 / byte 0 with **no** heap header. When `cap == 0` or `size_of@(T)() == 0`, `ptr` is a non-null aligned dangling pointer with no heap allocation.
  - `Vec@(T)` stride is `size_of@(T)()`, `cap` in elements; `String` `len`/`cap` are bytes. Requires value elements/bytes.
  - Moving is O(1); `Clone` deep-clones; `Drop` frees the buffer (when `cap > 0` and non-ZST). `Vec@(T)` is `Send`/`Sync` iff `T`; `String` is `Send + Sync`.
- **`Rc@(T)` / `Weak@(T)` — non-atomic shared cell**

  ```text
  RcInner<T> = { strong: usize, weak: usize, payload: T }

  offset_of_rc_payload(T) = align_up(2 * size_of<usize>(), align_of(T))
  size_of<RcInner<T>>     = align_up(offset_of_rc_payload(T) + size_of(T),
                                     max(align_of<usize>(), align_of(T)))
  ```

  - 1-word handles pointing at the `RcInner<T>` header (`payload` at `offset_of_rc_payload(T)`).
  - `Rc::as_ptr` / `as_mut_ptr` / `into_raw` return the payload pointer; `from_raw` subtracts the payload offset.
  - `downgrade` increments `weak` directly in the cell (no side table); `Weak::new()` is an empty handle represented as `null` (`0`, zero allocation; `upgrade`/`clone`/`drop` fast-path on `null`).
  - `Clone` increments `strong` unconditionally; `Send`/`Sync` are ❌/❌.
  - `Drop`: `strong == 0` drops `payload`; `strong == 0 && weak == 0` frees the cell. `is_unique` / `try_with_mut` require `strong == 1 && weak == 0`.
- **`Arc@(T)` / `ArcWeak@(T)` — atomic shared cell**

  ```text
  ArcInner<T> = { strong: AtomicUsize, weak: AtomicUsize, payload: T }

  offset_of_arc_payload(T) = align_up(2 * size_of<AtomicUsize>(), align_of(T))
  size_of<ArcInner<T>>     = align_up(offset_of_arc_payload(T) + size_of(T),
                                      max(align_of<AtomicUsize>(), align_of(T)))
  ```

  - Same handle/header convention as `Rc`/`Weak`, with atomic counts (`ArcWeak::new()` is `null`; `strong == 0 && weak == 0` frees the cell).
  - `Clone` increments `strong` unconditionally; `Send + Sync` iff `T: Send + Sync`; `try_with_mut` requires `strong == 1 && weak == 0`.
  - `Arc::into_raw` / `from_raw` use the payload pointer; `downgrade` increments the cell's `weak`.
- **`boxed type T` — atomic CoW cell**

  ```text
  BoxedInner<T> = { strong: AtomicUsize, payload: T }

  offset_of_boxed_payload(T) = align_up(size_of<AtomicUsize>(), align_of(T))
  size_of<BoxedInner<T>>     = align_up(offset_of_boxed_payload(T) + size_of(T),
                                        max(align_of<AtomicUsize>(), align_of(T)))
  ```

  - 1-word handle pointing at the `BoxedInner<T>` header; see A-11 for CoW projection and safety rules.
- **Views (`str`, `[T]`, `StaticString`)**
  - `{ ptr, len }` pointing directly at bytes/elements with no header before the view.
  - `str` and `[T]` (`mut [T]` as a parameter mode) are non-escaping `remote` views; `StaticString` is a `Copy` `.rodata` view. `[T]` requires a value element type.

Metadata & paused `dyn` note:

- `.bmeta` records the family (`box`, `vec`, `string`, `rc`, `arc`, `boxed`, `static_string`, `remote_view`), header size, payload offset, cell size, handle target (payload vs header), and pointer/atomic width, protected by the layout hash.
- `RcInner`/`ArcInner`/`BoxedInner` are internal `std` structures, not user-facing types.
- `dyn Trait` is paused (O-09); `Box`/`Rc`/`Arc` wrapping of `dyn` is not locked by A-10.

### A-11 — `boxed type` CoW handle semantics

`boxed type T` is the sole language-level CoW handle, backed by `BoxedInner<T>` (A-10):

- **Synthesized `Clone`:** Atomically increments `strong`; requires all fields `Clone`. Manual `impl Clone`, `impl Drop`, and `#[derive(Copy)]` are forbidden.
- **Field projection & CoW:** `s.field` projects through `handle + offset_of_boxed_payload(T) + field_offset`. A `mut` field projection checks `strong == 1`; if not, it allocates a new cell, clones the payload field-by-field via `Clone` (so nested RC handles are cloned, not `memcpy`d), replaces the handle, and mutates the new cell.
- **Teardown & weak refs:** `Drop` decrements `strong` and, at `0`, drops the payload and frees the cell. There is no `Weak` handle.
- **Safety & traits:** No `*T`/`*mut T` or `UnsafeCell`/`interior` fields are permitted. `Send`/`Sync` hold iff all fields are `Send`/`Sync`. `boxed` is not `Blittable`.
- **Explicit recursion:** Recursive ADTs must use an explicit `boxed`/`Box`/`Rc`/`Arc`/`Vec` field (A-10–A-12).

### A-12 — Heap handle summary matrix

All heap handles are 1 word (`Rc`/`Arc`/`boxed` point to a cell header; `Box` to the payload; `Vec`/`String` `ptr` to the allocation base; views to elements/bytes):

| Wrapper | Handle | Access | CoW | `Send` / `Sync` | Weak |
| --- | --- | --- | --- | --- | --- |
| `Box@(T)` | `*mut T` (payload) | unique read/mut | no | iff `T` | no |
| `Rc@(T)` | `*mut RcInner<T>` (header) | read-only `Deref` + `try_with_mut` | no | ❌ / ❌ | `Weak` |
| `Arc@(T)` | `*mut ArcInner<T>` (header) | read-only `Deref` + `try_with_mut` | no | iff `T: Send + Sync` | `ArcWeak` |
| `boxed T` | `*mut BoxedInner<T>` (header) | transparent field projection | on `mut` field | iff fields | no |
| `Vec@(T)` | inline `{ ptr, len, cap }` | unique `Index` | no | iff `T` | no |
| `String` | inline `{ ptr, len, cap }` | unique | no | ✅ / ✅ | no |
| `str` / `[T]` / `mut [T]` | `{ ptr, len }` view | read/mut view | no | `remote` | no |
| `StaticString` | `{ ptr, len }` | read-only | no | ✅ / ✅ | no |

### A-13 — `#[repr(C)]` is layout-only; extern requires `Blittable` **and** a C-compatible repr

`#[repr(C)]` does **not** require `Blittable` fields: a `#[repr(C)]` struct may contain `String`, `Rc`, ZSTs, generic fields, or `Drop` types; the attribute only guarantees the outer C layout.

Extern signature rule:

> Every non-primitive type crossing an `extern` boundary (parameter, return, or future static/function-pointer signature) must be **both** `Blittable(T)` **and** declared `#[repr(C)]` or `#[repr(transparent)]`. The requirement is recursive: every nested non-primitive field must also satisfy both checks. Failing either check is a compile error.

| Type | `repr(C)` / `transparent`? | `Blittable`? | `extern`? |
| --- | :---: | :---: | :---: |
| `repr(Beryl) struct { x: u8 }` | ❌ | ✅ | ❌ (no C repr) |
| `repr(C) struct { x: u8 }` | ✅ | ✅ | ✅ |
| `repr(C) struct { s: String }` | ✅ | ❌ | ❌ (`String` field) |
| `repr(C) struct { inner: ReprBerylU8 }` | ✅ | ✅ | ❌ (inner lacks C repr) |
| `repr(C) struct {}` / all-ZST | ✅ | ❌ | ❌ (ZST) |
| `repr(C) enum` (fieldless) | ✅ | ✅ | ✅ (C integer tag) |
| `repr(C) enum` (tagged, `Blittable` payloads) | ✅ | ✅ | ✅ (`{ tag, union }`, A-15) |
| `repr(Beryl) enum` | ❌ | ✅ iff payloads | ❌ (no C repr) |
| `Option<u8>` | ❌ | ✅ | ❌ (no C repr) |
| `char` (or field containing `char`) | ✅ if wrapped | ❌ | ❌ |
| `CStr` | ✅ (`repr(transparent)`) | ✅ | ✅ (`const char*`) |
| `StaticString` | ❌ | ✅ | ❌ (no C repr) |
| `str`, `[T]`, `Vec<T>`, `String`, `CString` | ❌ | ❌ | ❌ |
| `Box`, `Rc`, `Arc`, `Weak`, `ArcWeak`, `boxed` | ❌ | ❌ | ❌ |
| `Cell`, `RefCell`, `Mutex`, `UnsafeCell` | ❌ | ❌ | ❌ |
| `Never` / empty enum / `PhantomData@(T)` | N/A / ❌ | ❌ | ❌ |
| `[T; N]` (`N > 0`, `T: Blittable`) | N/A (array) | ✅ | ❌ (bare array decays; use `*T`+len or `repr(C)` struct) |
| `fnptr(A) -> B` (captureless Beryl) | N/A | ✅ | ❌ (internal ABI; use `unsafe extern "C" fn`) |
| `unsafe extern "C"? fn(Params) -> R` | N/A (`extern` fn ptr) | ✅ | ✅ iff params/return satisfy A-06/A-13 (nullable, captureless; A-24) |
| Borrowing `fn(...) => ...` | ❌ | ❌ | ❌ |
| `move fn(...) => ...` | ❌ | ✅ iff non-ZST, caps `Blittable` | ❌ (no C repr; A-24) |
| `dyn Trait`, `dyn fn`/`mut fn`/`once fn` | ❌ | ❌ | ❌ (O-09 paused) |
| `extern type` pointee | N/A | N/A (not a value) | ❌ by value; `*Handle` / `*mut Handle` ✅ |

Additional rules:

- **Generics:** `#[repr(C)]` generics are valid at the layout layer; extern eligibility is checked per monomorphization, and C must declare the matching concrete instantiation.
- **Non-`Copy` / `Drop`:** `#[repr(C)]` types with `Drop`/non-`Copy` may be `Blittable`; extern by-value transfer must use `move`, transferring ownership to C (no Beryl drop runs on the C side).
- **Non-`Blittable` `repr(C)` declarations:** Allowed for layout/`transmute`/introspection; only extern signature use is rejected.
- **`CStr`:** `#[repr(transparent)]` over `*u8` (`const char*`); a C-returned `CStr` may be null (no null niche, A-15). Mutable C byte buffers use `*mut u8` / `*mut c_char`; `CString` uses `with_cstr`/`as_cstr`.
- **ZST poisoning:** Any ZST field (`()`, `PhantomData@(T)`, `[T; 0]`) poisons a `#[repr(C)]` aggregate for extern purposes (C structs cannot have zero-sized fields). By contrast, `#[repr(transparent)]` ignores ZST fields and passes/gates only its single non-ZST field (A-16).

### A-14 — C platform aliases and the `repr(C)` enum tag default

`core::ffi` (re-exported by `std::ffi`) provides target-defined primitive aliases:

```text
c_char, c_schar, c_uchar
c_short, c_ushort
c_int, c_uint
c_long, c_ulong
c_longlong, c_ulonglong
c_float, c_double
c_size_t, c_ssize_t
c_ptrdiff_t, c_intptr_t, c_uintptr_t
```

- All are `Blittable` primitives with target-defined size/signedness; `.bmeta` records the concrete target.
- `c_long`/`c_ulong` vary by target (LP64 vs LLP64); `c_char` signedness is target-defined (`c_schar`/`c_uchar` are explicit).
- `CStr` keeps `ptr: *u8`, whose ABI matches `*c_char`; `c_char` is available for exact C signatures.
- `repr(C)` enum tags default to **`c_int`**, overridable via `repr(C, <int>)` for any integer primitive (`i8`–`i64`, `u8`–`u64`, `isize`, `usize`) or `core::ffi` integer alias (`c_char` through `c_uintptr_t`); `bool`, `char`, floats, and non-primitives are rejected.
- Optional later additions: `c_bool` (when C `_Bool` is 1 byte), `c_void` (as an opaque pointee `extern type c_void;`, matching A-08; `v1` uses `*()` / `*mut ()`), `c_wchar_t` (omitted in v1).

### A-15 — Enum layout

#### `repr(C)` enums

- **Fieldless:** C enum layout; tag defaults to `c_int` (overridable via `repr(C, u8)`, `repr(C, i32)`, etc.). C must declare a matching integer/enum type.
- **Tagged:** Equivalent to `#[repr(C)] struct { tag: <tag_type>, payload: union { ... } }`, with `tag` at offset 0 and `payload` at `align_up(tag_size, max_payload_align)`. C must declare the matching struct+union.
- **No optimizations:** No niche, no tagless single-variant, no empty-variant omission. Use `repr(transparent)` for a tagless C ABI.
- **Empty `repr(C)` enum:** Size 0, but not `Blittable` and cannot be extern (C has no portable empty enum).
- **Recursive checks:** Tag/field `Blittable` checks are recursive (A-13); a `repr(C)` enum with `String`/`Rc`/`char` is layout-valid but not extern-compatible.

#### `repr(Beryl)` enums (v1 implementation; no language guarantee)

Conservative `inhabited(T)` analysis:

```text
Never / empty enum                 -> false
struct/tuple                       -> all fields inhabited
array [T; N]                       -> N == 0 or inhabited(T)
enum                               -> any variant with all fields inhabited
Option<T>                          -> true
Result<T, E>                       -> inhabited(T) or inhabited(E)
other built-in / handle types      -> true (conservative; no aggressive analysis)
```

Layout algorithm:

```text
variants = inhabited variants

0 inhabited:
    size = 0, align = 1

1 inhabited:
    layout = payload layout (no tag)
    // fieldless single variant -> ZST

>=2 inhabited:
    tag at offset 0
    tag width = smallest unsigned integer holding all discriminant values
    payload union = max size/align of inhabited variants
    payload offset = align_up(tag_size, payload_align)
    size rounded to max align
```

Consequences:

- `enum E { A(u8), B(Never) }` → `u8` payload, no tag; `enum E { A }` → ZST; `enum E { A, B }` → tag; `enum E {}` → size 0, align 1.
- `Result<T, Never>` → `T`; `Result<Never, E>` → `E`; `Result<Never, Never>` → size 0.
- `Option<Never>` → only `None` inhabited → ZST; `Option<()>` and `Option<[Never; 0]>` → both variants inhabited → 1-byte tag.
- Uninhabited variants are omitted from the payload union; invalid tags are UB.

#### `Option` niche (non-null handles only)

For `repr(Beryl)` only, `Option@(T)` uses a null niche when `T` is a non-null owning handle (`Box@(T)`, `Rc@(T)`, `Arc@(T)`, `boxed`):

- `None` = null, `Some` = handle, no tag, `size/align = T`.
- **Not applied** to `*T`/`*mut T` (including `*mut Handle`), `CStr`, `unsafe extern "C"? fn(...)` (nullable, A-24), `Weak`/`ArcWeak` (empty `new()` uses `null`), `Result`, `StaticString`, `remote` views, or `fnptr` pointers in v1 (non-null invariants are absent or unguaranteed). `Option@(Handle)` is rejected (A-08).
- Nested `Option@(Option@(Rc@(T)))` gets at most one niche (the inner `Option` is one word).
- `repr(C)` never uses a niche.

#### Explicit discriminants (fieldless enums only)

```text
enum E {
    | A = 1
    | B
    | C = 10
    | D
}
```

- Allowed only on fieldless variants; a discriminant on a payload variant is a compile error.
- v1 allows non-negative unsuffixed integer literals only (negative discriminants deferred).
- First variant defaults to `0`; implicit values are `previous + 1`; duplicates and out-of-range values are compile errors.
- `repr(C)` uses `c_int` (or explicit integer tag) and never elides the tag; `repr(Beryl)` picks the smallest unsigned type fitting all values (and a single inhabited variant is tagless at runtime while keeping its value observable via `as`/const eval).

#### `.bmeta`

Enum descriptors record tag type/size/offset, all discriminants (including explicit), variant payload offsets, and any niche/tagless optimization applied. `repr(C)` layouts are target-stable; `repr(Beryl)` layouts are implementation-defined and hash-checked.

### A-16 — `#[repr(transparent)]` for `CStr` and newtypes

`#[repr(transparent)]` is accepted with Rust-style semantics:

- Requires **exactly one** non-ZST field (ZST fields allowed).
- Layout and ABI (including parameter/return register classification) match that single non-ZST field.
- Mutually exclusive with `#[repr(C)]` and `#[repr(Beryl)]`.
- `CStr` is `#[repr(transparent)] #[derive(Copy)] type CStr { ptr: *u8 }`.
- Transparent newtypes (e.g., `#[repr(transparent)] type RowId(i64);`) inherit the inner field's C ABI (`i64`).

### A-17 — Default representation: `#[repr(Beryl)]` has no layout guarantee

- `#[repr(C)]` uses declaration order and C layout rules; `#[repr(Beryl)]` (and omitting `repr`, which is equivalent) makes **no promise** on field order, padding, enum tag/encoding, or niche optimization. Even if the v1 compiler preserves declaration order, the spec must not guarantee it.
- `#[repr(Beryl)]` is accepted as an explicit attribute and acts as a **no-op** (identical to omitting `repr`). Do not introduce `#[repr(Default)]` (collides with `Default` trait). `#[repr(C)]`, `#[repr(Beryl)]`, and `#[repr(transparent)]` are mutually exclusive.
- Default layout is inline and headerless; recursive indirection is explicit (`boxed`/`Box`/`Rc`/`Arc`/`Vec`, A-10–A-12).
- Because `repr(Beryl)` is unspecified, `.bmeta` must carry concrete layouts for non-generic types and layout hashes for generic monomorphizations; separate compilation rejects mismatched hashes.
- Independent of `Blittable`: a `repr(Beryl)` struct of `u8` fields is `Blittable` but not extern-compatible (A-13).

### A-18 — Additional `core`/`std` container and primitive layouts

Complements A-10–A-12 and A-16 (`CStr`):

| Type | Layout / repr | Notes |
| --- | --- | --- |
| `CString` | `#[repr(Beryl)]` `{ ptr: *mut u8, len: usize }` | Immutable owned NUL-terminated buffer (`len` includes `\0`, no `cap`); `!Copy`, `Clone`, `Drop`, `Send + Sync` (via `unsafe impl`); `into_raw` returns `*mut u8`, `from_raw` recomputes `strlen + 1` |
| `UnsafeCell@(T)` | Layout-transparent to `T` | `size_of == size_of(T)`, `align_of == align_of(T)`, payload at offset `0` |
| `Map@(K, V)`, `Slab@(T)`, `SlabKey` | `#[repr(Beryl)]` | Ordinary `std` types serialized in `.bmeta` like any `repr(Beryl)` type (A-17); no cross-version field-offset promise |
| `Cell@(T)`, `RefCell@(T)`, `Mutex@(T)` | `#[repr(Beryl)]` over `UnsafeCell@(T)` | Ordinary `std` structs; serialized in `.bmeta`, no cross-version field-offset promise |
| `Range*@(T)`, `LoopCtrl` | `#[repr(Beryl)]` | Ordinary `core` types (`RangeFull` is a ZST, ❌ `Blittable`) |

### A-19 — Raw pointer pointee rules

`*T` / `*mut T` are always `Blittable` regardless of `T` (required for opaque handles). C may only dereference when `T` is `#[repr(C)]`, `#[repr(transparent)]`, or an `extern type`; this is an `unsafe` contract, not a layout restriction.

### A-20 — `#[repr(C)]` layout rules

`#[repr(C)]` guarantees layout only and does **not** require `Blittable` fields (A-13). Any field type (`String`, `Rc`, ZSTs, generics, `Drop` types) is valid in a `#[repr(C)]` declaration:

- **Structs:** Declaration order, C alignment/padding, no reordering; `[T; N]` fields allowed; ZST/empty structs have defined C layout (size 0 or C alignment) but are not `Blittable`.
- **Enums:** Fieldless C enum or tagged `{ tag, union }` (A-15).
- **Generics:** Allowed; layout is per monomorphization; extern eligibility checked after substitution.
- **`Drop`/non-`Copy`:** Layout unaffected; extern by-value transfer uses `move` with ownership passing to C.
- **`boxed`/`Rc`/`Arc`:** `#[repr(C)]` is not permitted on `boxed`/`Rc`/`Arc` (`Box` is already `*mut T`, `extern type` is not a value, and handle cells have fixed internal layouts).

### A-21 — Closure layout & capture ownership

No single 2-word closure representation is forced:

- **Captureless closures:** Coerce to `fnptr(A) -> B`, a 1-word `Copy` code pointer (internal ABI, distinct from monomorphized `fn`/`mut fn`/`once fn` closure forms; C callbacks use `unsafe extern "C"? fn(...)`, A-24).
- **Borrowing closures (`fn(...) => ...` without `move`):** Non-escaping (`!Free`), compiler-internal anonymous capture structs holding pointers to captured outer stack slots/places (plus any `[move x]` / `[clone x]` items). Because Beryl has no surface `&'a T` reference types, their capture struct is unexpressible in user syntax and has **no guaranteed layout or ABI** (the compiler may pack, reorder, or scalarize captures during monomorphization). Use direct/monomorphized calls or borrowed `dyn fn`/`dyn mut fn` parameters.
- **`move` closures (`move fn(...) => ...`):** Strictly owning (`Free`, safe to return, store, or `spawn` when `Send`) anonymous capture structs whose fields are the owned captures (`move`/`Copy`/`[clone x]`). Layout is implementation-defined (`repr(Beryl)`), ownership/`Drop` is structural, and the struct is `Blittable` iff non-ZST and all captures are `Blittable`, though never an extern signature type. (Mixed move+borrow uses a borrowing closure with `[move x]`, keeping `move` closures strictly owning.)
- **`dyn fn` / `dyn mut fn` / `dyn once fn`:** 2-word `{ data, vtable }` trait objects (paused under O-09).

### A-22 — Non-`Copy` out-parameters & `core::mem::MaybeUninit@(T)`

- `*mut T` is an uninitialized-capable raw pointer, never an automatically initialized Beryl slot.
- `core::mem::MaybeUninit@(T)` is a compiler-known transparent primitive (`size_of == size_of(T)`, `align_of == align_of(T)`, payload at offset `0`) with **no automatic `Drop`** on `T`.
- Traits: `Copy` iff `T: Copy`, `!Clone`, `Send` iff `T: Send`, `Sync` iff `T: Sync`, `interior` iff `T: interior`. Not `Blittable` and not an `extern` signature type itself (its value may contain uninitialized bytes).
- For non-`Copy` out-parameters, callers allocate `let mut slot = MaybeUninit@(T)::uninit()`, pass `slot.as_mut_ptr()` (`*mut T`) to C, and after C writes a valid `T`, take ownership via `unsafe { slot.assume_init() }` (or `ptr::read` / `ptr::write` on raw slots).
- `MaybeUninit@(Handle)` is rejected for opaque `extern type` pointees (A-08); opaque handle out-parameters use `*mut *mut Handle` (with `mem::zeroed@(*mut Handle)()` or `MaybeUninit@(*mut Handle)`).

### A-23 — `extern` ABI strings

`v1` supports only `"C"` (an omitted ABI string defaults to `"C"`). Other ABI strings (`"stdcall"`, `"sysv64"`, etc.) are compile errors until target-specific ABI designs exist.

### A-24 — Captureless C callbacks (`unsafe extern "C"? fn`)

- **Type & syntax:** Only captureless `unsafe extern STR_LIT? fn(Params) -> R` is supported for C callbacks in `v1` (omitted ABI string defaults to `"C"`, matching A-23; there is no safe `extern "C" fn(...)` type, and no trampolines are emitted).
- **Unsafe on both sides:**
  - The callback itself must be marked `unsafe` (an `unsafe extern "C" fn` declaration or `unsafe` captureless callback—safe Beryl `fn` values do not silently coerce across `"C"` ABI, acknowledging C-ABI caller preconditions).
  - Invoking an `unsafe extern "C" fn` value requires an `unsafe { ... }` block.
- **Representation & traits:** 1-word `Copy`, `Clone`, `Blittable`, `Send + Sync` code pointer.
- **Nullable (no `Option` niche):** C callbacks are nullable (like `*T` and `CStr`), so `Option@(unsafe extern "C" fn(...))` has **no** null niche (A-15); `mem::zeroed` / null pointers are valid values (calling `null` is UB).
- **Signature gate & closures:** Parameters and return follow A-05, A-06, A-09, and A-13 (no `mut`/`self`, `Blittable` + C-compatible repr). Environment-carrying closures (including `+ Free` `move` closures) never convert to C callbacks; pass explicit `user_data: *mut ()` alongside a captureless `unsafe extern "C" fn`.

### A-25 — Internal calling convention & parameter modes

**Lowering target.** Lower internal Beryl calls using the platform C ABI's machine-level rules (Cranelift/LLVM and cross-package `.o` interop), with the Beryl-specific parameter/return lowering below. This is an internal, ABI-versioned Beryl contract (`BRYL_ABI_1`), not a C-source ABI: Beryl internal symbols are not callable from C without following the Beryl ABI metadata. `extern "C"` signatures remain governed by A-05, A-06, A-13, and A-23.

**Parameter-mode lowering.** `Copy` is a type property, never a parameter mode; there is no `copy`/`val` parameter syntax.

| Declaration | `T: Copy` | `T: !Copy` | Callee binding |
| --- | --- | --- | --- |
| `x: T` | value copy | pointer to frozen caller slot | read-only |
| `mut x: T` | pointer to exclusive caller slot | pointer to exclusive caller slot | mutable exclusive access |
| `move x: T` | value copy | ownership transfer by value | **mutable owned binding** |

- **Read-only `x: T`:** `T: Copy` passes a value copy; `T: !Copy` passes a pointer to the caller's frozen slot. Because a `Copy` argument is an independent value, `foo(x, mut x)` is legal when `x: Copy` (the first argument sees the pre-mutation copy); the same call is rejected for `!Copy` as overlapping access. For a by-value `Copy` parameter, `&x` inside the callee addresses the callee's private copy, while `&mut x` on a `mut` parameter addresses the caller's slot.
- **Indirect `Copy` copies:** Whenever a `Copy` value is passed by value but the platform ABI passes it indirectly, the callee must receive a private copy (`byval`/caller temporary), never a bare pointer to a live caller slot. This applies to both `x: T` and `move x: T`. Register-sized `Copy` values use registers; ZSTs need no copy.
- **`mut x: T`:** Always an exclusive slot pointer (`*mut T`), including when `T: Copy`. Caller-visible mutation is the point of the mode; overwrite drops the old live value and writes the new value. For `boxed` fields, CoW detaching updates the caller's handle slot through this pointer. `mut` requires a place at the call site; non-place temporaries are rejected.
- **`move x: T`:** Owned value with a **mutable binding** inside the callee; there is no combined `mut move` / `move mut` syntax. Field assignment, calling `mut self` methods, whole assignment, and moving values in/out are allowed locally. For `T: Copy`, mutation affects only the callee's copy and leaves the caller's variable usable and unchanged; for `T: !Copy`, ownership transfer invalidates the caller's source. Local move-state governs holes inside the callee: moving out is allowed, remaining initialized values drop at exit, and there is no caller-slot reinitialization obligation.
- **`self` / receivers:** `self`, `mut self`, and `move self` follow the corresponding mode rows. `Drop::drop(mut self)` is the compiler-invoked destructive exception below.

**Hole punching in `mut` places.**
- `mut` parameters/methods use place-level move-state. Moving out a whole parameter or field marks that place uninitialized; reading it, projecting fields, borrowing it, moving it, passing it `mut`, or otherwise using it before reinitialization is a compile error.
- `x = expr` writes through to the caller slot and reinitializes the place; if `x` was live, the old value is dropped first. If `x` is maybe-uninitialized at a join, path-dependent drop flags determine whether the old value must be dropped.
- Every path reaching a normal return/fallthrough must have the `mut` parameter fully initialized (definite initialization: `Init ∧ Init = Init`; branches, loops/fixpoint back-edges, early `return`, and `?` early returns are all included). Diverging/no-return paths (`!`, aborting panic) have no restore obligation. Calling `close(move self) -> Result<...>` instead of `mut self` is the consuming API shape when failure may consume the value.
- The rule applies uniformly to all `mut` slots: free-function parameters, `mut self` methods, callable/closure parameters, CPS/`let!` continuation slots, `for! mut` loop bindings, and `mut` fields of view bundles. `Copy` values never create holes because copies leave the source initialized.
- `mut` slots are exclusive for the duration of the callee; `!Copy` immutable borrows cannot overlap a `mut`/`move` access to the same place (including across continuation callbacks). `readonly`/`noalias`-style lowering assumptions are valid only where these invariants hold; `interior`/`UnsafeCell` suppresses them per existing rules.
- `v1` panic aborts, so holes are never unwound; if `v2` adds task-isolated unwinding, hole/drop-flag cleanup on unwind must be specified then.

**Value shapes, views, returns & generics.**
- Value shapes apply when a value is passed by value (`move`, `Copy` read-only value, or return): `Box`, `Rc`, `Arc`, `boxed` are 1-word pointers (`Box` to payload; `Rc`/`Arc`/`boxed` to cell header); `Vec`/`String` are 3-word inline `{ ptr, len, cap }`; `unsafe extern "C"? fn` is a 1-word code pointer; large returns use the platform `sret` convention. Under a non-`Copy` borrow/mut mode, the mode rule (pointer to caller slot) takes precedence over the value shape.
- `str`, `[T]`, `mut [T]`, and view-type bundles are passed as their descriptor/flattened field pointers by value, not as a pointer to a view header; outer `mut` on a view gates mutable targets/mutable fields only. `dyn` fat pointers and callable descriptors pass by value under borrow/mut modes with mode-aware thunk behavior aligned to O-09 and `work-item-cps-ergonomics.md`; A-25 does not lock surface `Fn*`/`remote` spellings.
- Auto traits are static; `size_of`/`align_of` remain abstract in `.bmir`; generic layouts and the concrete parameter lowering class (`Copy` by-value vs `!Copy` slot pointer) resolve at monomorphization. O-11 must serialize parameter modes, concrete lowering class, and internal destructor liveness ABI version in signature/ABI metadata alongside the ABI version/hash.

**`Drop::drop(mut self)` exemption & field holes (Option B, runtime-first).**
- `Drop::drop(mut self)` is the **sole** user-facing signature exempt from whole-slot reinitialization: it is compiler-invoked, non-escaping, and unreachable from user code (`x.drop()`/`Drop::drop(x)` are excluded).
- Individual fields may be moved out and remain uninitialized when `Drop::drop` returns (field holes). Compiler-generated destructor glue receives compiler-internal field-liveness state synthesized by `Drop::drop` (a liveness struct/bitset communicated through a hidden scratch/out-parameter or hidden return) and drops only the remaining live fields in declaration order.
- The baseline is runtime-first liveness: emit liveness bits only for fields whose type `needs_drop` (prefer the cheap may-move subset); use static all-live glue when `Drop::drop` cannot move droppable fields. Liveness updates are explicit MIR operations. Later compile-time definite-initialization analysis may eliminate static bits, flag updates, and field-drop branches without changing language semantics; only path-dependent holes retain runtime bits. The hidden destructor liveness contract is compiler-internal and versioned with the ABI.
- Liveness state lives in compiler stack/scratch, never in `T`'s layout, `size_of`/`align_of`, `repr(C)`, `Blittable`, or public ABI.
- **Entry invariant:** all fields are initialized whenever `Drop::drop` is invoked. A value of a `Drop` type that is partially moved at an ordinary drop site (field moved out and not restored) is a compile error unless the whole value is moved/forgotten; `Drop::drop`’s field-hole allowance applies only to holes left on its exit. Non-`Drop` structs retain partial-field drops.
- Whole-value escape of `self` (moving the entire `self` into a place that can escape/drop it, including `mem::forget(self)` inside `Drop::drop`) remains forbidden by the existing non-escaping rule (preventing resurrection, recursive drops, and leaks, aligning with M-15). Individual field projections may be moved.
- `Drop::drop` is the only exemption; `mut` continuation/callback slots, ordinary `mut self` methods, and loop/`let!` slots remain subject to normal restore rules.

**Scope notes.** Call-site marker syntax is unchanged (free `mut` arguments marked; `mut self`/`move` unmarked); X-04 remains open separately and does not block A-25. Detailed `.bmeta` schema remains O-11.

---

## 3. Open decisions and recommendations

These items are **not yet locked**. Do not fold open items into `docs/` until decided.

### Status overview

| ID | Topic | State | Next action needed |
| --- | --- | --- | --- |
| **O-01** | `#[repr(transparent)]` | **Resolved** | Locked by A-16 |
| **O-02** | Default `repr(Beryl)` layout | **Resolved** | Locked by A-17 |
| **O-03** | Enum layout | **Resolved** | Locked by A-14 / A-15 |
| **O-04** | Explicit recursive indirection | **Resolved** | Locked by A-10–A-12 |
| **O-05** | Core/std container layouts | **Resolved** | Locked by A-10–A-12, A-16, A-18 |
| **O-06** | Closure layout | **Resolved** | Locked by A-21 |
| **O-07** | Raw pointer pointee rules | **Resolved** | Locked by A-19 |
| **O-08** | `#[repr(C)]` layout rules | **Resolved** | Locked by A-20 |
| **O-09** | `dyn Trait` representation | **Partial** | `{ data, vtable }` + in-place unboxed `move d` direction recorded; object safety, `+Send`/`+Sync`, `~> dyn` remain open (`C-20`/`D-13` stay paused) |
| **O-10** | C callbacks / trampolines | **Resolved** | Locked by A-24 (nullable captureless `unsafe extern "C"? fn`) |
| **O-11** | `.bmeta` layout serialization | **Open** | Confirm descriptor structure; define closure/remote-view schema |
| **O-12** | Beryl internal calling convention | **Resolved** | Locked by A-25 |
| **O-13** | `extern` ABI strings | **Resolved** | Locked by A-23 (`"C"`-only in `v1`) |
| **O-14** | Non-`Copy` out-parameters | **Resolved** | Locked by A-22 (`MaybeUninit@(T)` + `*mut T`) |

---

### O-01 — `#[repr(transparent)]` *(Resolved)*

Locked by **A-16**.

### O-02 — Default `repr(Beryl)` layout *(Resolved)*

Locked by **A-17**.

### O-03 — Enum layout *(Resolved)*

Locked by **A-14** and **A-15**.

### O-04 — Recursive indirection *(Resolved)*

Locked by **A-10**–**A-12**.

### O-05 — Core/std container value layouts *(Resolved)*

Locked by **A-10**–**A-12**, **A-16**, and **A-18**.

### O-06 — Closure layout *(Resolved)*

Locked by **A-21**.

### O-07 — Raw pointer pointee restrictions *(Resolved)*

Locked by **A-19**.

### O-08 — `#[repr(C)]` layout rules *(Resolved)*

Locked by **A-20**.

### O-09 — `dyn Trait` representation *(Partial — direction recorded; stays open)*

**Status:** Partial direction recorded (2026-12-14); not yet locked (`C-20` and `D-13` stay paused, and O-09 does not block folding the rest of this batch into `docs/`).

**Working direction:**

- **Unified 2-word fat pointer & VWT:** `dyn Trait` is `{ data: *mut (), vtable: *Vtable }` with one static VWT/vtable per `(ConcreteType, Trait)` pair:
  
  ```text
  Vtable = {
      drop_in_place: unsafe fn(*mut ()),
      size: usize,
      align: usize,
      methods: [fnptr; N], // deterministic trait declaration order
  }
  ```

- **Composition (zero hidden heap spill, zero `alloca` in `v1`):**
  - `Box@(dyn Trait)`: `data = *mut T` (non-null aligned dangling pointer for ZSTs so `Option` null niche holds); `Drop` calls `vtable.drop_in_place` and frees `(vtable.size, vtable.align)` when `size != 0`.
  - `Rc@(dyn Trait)` / `Arc@(dyn Trait)`: `data` points to the `RcInner<T>` / `ArcInner<T>` header (`A-10`). `Clone` and `downgrade` use fixed header offsets (`0` / `size_of(usize)`); method dispatch, `drop_in_place`, and cell deallocation compute `payload_offset` and `cell_size` from `vtable.size` / `vtable.align`.
  - **Borrowed views (`d: dyn Trait`, `mut d: dyn Trait`):** Non-escaping (`!Free`), zero heap allocation, pointing to caller's slot.
  - **In-place unboxed `move d: dyn Trait` (including `dyn once fn`):** Consumes the caller's stack slot in place without `Box::new` or `alloca` (callee invokes `move self` / `call_once` or runs `vtable.drop_in_place(data)` on teardown). Compatible with `data_sp` bump allocation in future `v2` split-stack coroutines.

**Still open before resolving `O-09`:**

- Bare `dyn Trait` rules for locals (`if/else` over statically known types) and `~> mut dyn Trait` / `~> move dyn Trait` CPS yields.
- Exact `move self` / `call_once` thunk mechanics on `Box@(dyn Trait)` vs `move d: dyn Trait`.
- Object safety rules (`~>` and generic `@(...)` methods excluded in `v1`) and `+ Send` / `+ Sync` auto-trait propagation.

### O-10 — C callbacks / trampolines *(Resolved)*

Locked by **A-24**.

### O-11 — `.bmeta` layout serialization *(Open — closure/remote-view schema incomplete)*

**Recommendation:** `.bmeta` carries:

- `abi_version` (e.g., `BRYL_ABI_1`).
- Target identity: triple, pointer width, endianness.
- Non-generic types: `{ size, align, kind, repr, fields/offsets, variants/tag, Copy, Clone, Drop, interior, boxed, remote, Send, Sync, Blittable }`.
- Heap descriptors: handle kind, cell family (`RcInner`/`ArcInner`/`BoxedInner`), header size, payload offset, pointer target; `Box` zero-header; `Vec`/`String` inline headers; remote views `{ ptr, len }`.
- Generic types: definition + layout rule/hash; downstream monomorphizes under the same ABI version.
- Canonical **layout hash** over the descriptor; consumers reject mismatched hashes.
- Default layout is deterministic within one ABI version, not stable across compiler versions (`#[repr(C)]` is the cross-version C ABI promise).
- Symbols: compiler-internal mangling recorded in `.bmeta`; `#[link_name]` overrides extern symbols.
- Signatures: parameter modes and post-monomorphization concrete lowering class (`Copy` by-value/private copy vs. slot pointer), plus internal destructor liveness ABI version (A-25).

**Remaining open:** Detailed `.bmeta` schema and hash inputs for closures and `remote` view types.

### O-12 — Beryl internal calling convention *(Resolved)*

Locked by **A-25**.

### O-13 — `extern` ABI strings *(Resolved)*

Locked by **A-23**.

### O-14 — Non-`Copy` out-parameters *(Resolved)*

Locked by **A-22**.

---

## 4. Grammar patches (extern + enum discriminants)

Apply these to `docs/syntax-and-grammar.md` when this batch is folded in (do not apply yet):

### A-09 `extern` patch

- Update `extern_decl` single-item and block forms to use `extern_fn_sig` (see A-09).
- Normal `fn_sig` keeps `mut` / `self`.
- Future `pub extern "C" fn` definitions must reuse `extern_fn_sig`.
- G-10 (attribute position in single-item `extern`) is independent; do not conflate.

### A-15 enum discriminant patch

Add an optional trailing discriminant to `enum_variant`:

```ebnf
enum_variant    = "|" attr_block* IDENT
                  ( "(" type_list? ")"          (* tuple variant *)
                  | "{" variant_fields? "}"     (* struct variant *)
                  )?                            (* unit variant *)
                  discriminant? ;
discriminant    = "=" INT_LIT ;
```

- `v1` accepts only non-negative unsuffixed integer literals (suffixes are a compile error).
- Grammar accepts `discriminant` on any variant, and the typechecker rejects it on payload variants (A-15: fieldless only).
- Implicit values follow `previous + 1` starting from `0`; duplicates and out-of-range values are errors.
- Preserves LL(1): after an optional variant payload, `=` is a distinct lookahead.

---

## 5. Sample / README impact

Update these only when folding this work item into `docs/`.

### `examples/sample-sqlite.brl`

`RawDb` / `RawStmt` become opaque pointees rather than value handles:

```text
extern "C" {
    type RawDb;
    type RawStmt;

    fn c_open(path: CStr, out_db: *mut *mut RawDb) -> i32;
    fn c_close(db: *mut RawDb) -> i32;
    fn c_prepare(db: *mut RawDb, sql: CStr, out_stmt: *mut *mut RawStmt) -> i32;
    fn c_bind_i64(stmt: *mut RawStmt, idx: i32, val: i64) -> i32;
    fn c_step(stmt: *mut RawStmt) -> i32;
    fn c_col_i64(stmt: *mut RawStmt, col: i32) -> i64;
    fn c_col_i32(stmt: *mut RawStmt, col: i32) -> i32;
    fn c_finalize(stmt: *mut RawStmt) -> i32;
}

type DbConnInner { raw: *mut RawDb }
impl Drop for DbConnInner {
    fn drop(mut self) {
        let _ = unsafe { c_close(self.raw) };
    }
}

type OwnedStmt { raw: *mut RawStmt }
impl Drop for OwnedStmt {
    fn drop(mut self) {
        let _ = unsafe { c_finalize(self.raw) };
    }
}
```

Call sites:

```text
let mut raw: *mut RawDb = unsafe { mem::zeroed@(*mut RawDb)() };
let rc = c_path.with_cstr(fn(cstr) => unsafe { c_open(cstr, &mut raw) });
```

`mem::zeroed@(*mut RawDb)()` is valid because the pointer is `Copy` (`mem::zeroed@(RawDb)` is rejected), `&mut raw` has type `*mut *mut RawDb`, and `fn(cstr) => ...` is a non-escaping borrowing closure.

### `README.md`

`c_write` already uses `buf: *u8, len: usize`. At fold time, update `RawFile` and its handles to pointers (and remove any `#[derive(Copy)]` on `RawFile`):

```text
type RawFile;
fn c_write(f: *mut RawFile, buf: *u8, len: usize) -> i32;
fn c_fclose(f: *mut RawFile) -> i32;
```

### `CStr` ABI

`CStr` uses `#[repr(transparent)]` (A-16) so `CStr` parameters pass as `const char*` rather than a C struct.

---

## 6. Spec impact map

| Target | Change when folded in | Status |
| --- | --- | --- |
| `docs/layout-and-abi.md` | New canonical doc: `Blittable`, default layout, enum/`Rc`/`Arc`/`boxed`/container/closure/`dyn` shapes, `extern type` opaque-pointee rules, `.bmeta`, internal ABI | Not created |
| `docs/unsafe-and-ffi.md` §4 | Add/cross-reference exact `RcInner`/`ArcInner`/`BoxedInner` payload offsets, `Vec`/`String` inline layout notes, and `extern` rules | Not edited |
| `docs/unsafe-and-ffi.md` §5 | Replace `void*` handle-value text with opaque-pointee model (`*Handle`/`*mut Handle`, no `#[derive(Copy)]`, `PhantomData` exemption, wrapper lifecycle); add no-slice-expansion, `extern` param/return rules, nullable `unsafe extern "C"? fn` callbacks (A-24), and `#[repr(transparent)]` | Not edited |
| `docs/types-and-resources.md` §3–§4 | Remove `extern type` from `#[derive(Copy)]` opt-in rule; mark pointers `Copy` and allow `PhantomData@(OpaquePointee)`; note `impl Drop` forbidden on `extern type` (wrappers own lifecycle) | Not edited |
| `docs/core-and-std.md` §1, §4 | Update `extern type` matrix row to opaque pointee (not a value, no `#[derive(Copy)]`, `PhantomData` exemption); document `core::mem::MaybeUninit@(T)` (A-22); update `CString` to `{ ptr, len }` (`repr(Beryl)`) and `Send + Sync` (keeping `CStr` `!Send + !Sync`); document `core::ffi` `c_*` aliases (A-14) and cross-reference `layout-and-abi.md` | Not edited |
| `docs/syntax-and-grammar.md` | Apply A-09 `extern_fn_sig` split, `fnptr(...)` captureless ptr + `unsafe extern "C"? fn(...)` callback type (A-21/A-24; coordinate with `work-item-cps-ergonomics.md`), and A-15 fieldless enum `= INT_LIT` discriminant | Not edited |
| `docs/compiler-architecture.md` §2.6, §4 | Update §2.6 to opaque-pointee model; reference `.bmeta` layout descriptor/hash and remove "requires M-17 layout rules settled" | Not edited |
| `docs/memory-and-ownership.md` §1 | Replace stale `!Clone extern type handles` wording in `boxed type` restrictions with opaque-pointee / value-type wording | Not edited |
| `OPEN_QUESTIONS.md` #10 | **Do not mark resolved** while O-09 remains partial/open | Not edited |
| `SOUNDNESS.md` | Retire M-16 and M-17 after folding in; keep C-20 and D-13 paused | Not edited |
| `README.md` | Update `RawFile` handles to `*mut RawFile`; add `docs/layout-and-abi.md` to docs map | Not edited |
| `examples/sample-sqlite.brl` | Apply `*mut RawDb` / `*mut RawStmt` mapping (§5) | Intentionally unchanged until fold |

---

## 7. SOUNDNESS closure plan

| Entry | Close condition | Evidence to cite |
| --- | --- | --- |
| **M-16** | A-02, A-04–A-06, A-08, A-09, A-13 folded into `unsafe-and-ffi.md` and `syntax-and-grammar.md` | `extern` gate (`Blittable` + C-compatible repr); pointer-only opaque pointees; param/return rules; no `[T]` expansion; no `mut`/`self` |
| **M-17** | O-01..O-14 decided or explicitly deferred **and** `docs/layout-and-abi.md` written (including A-08 opaque pointees and A-10–A-12 cell layouts) | Layout rules, `.bmeta` schema, ABI version/hash |
| **C-20** | **Paused** with O-09; do not close in this batch | — |
| **D-13** | **Paused** with O-09; do not close in this batch | — |

Do not close any entry partially or before its full close condition is satisfied.

---

## 8. Exit criteria

This work item is done only when all of the following hold:

1. Every open `O-*` is accepted, rejected with rationale, or explicitly deferred with a spec placeholder (`O-09` is partial/paused and does not block this batch).
2. `docs/layout-and-abi.md` exists and covers:
   - primitive sizes/alignments and `c_*` aliases (A-14);
   - default inline/headerless struct, enum, tuple, and array layout;
   - enum layout: `repr(C)` fieldless/tagged, `repr(Beryl)` tagless/niche/inhabited optimizations, explicit discriminants (A-15);
   - `extern type` opaque-pointee rules and the `PhantomData@(T)` exemption (A-08);
   - `Box`/`Vec`/`String`/`Rc`/`Arc`/`boxed` handle & cell layouts and payload offsets (A-10–A-12);
   - explicit `boxed`/`Box`/`Rc`/`Arc`/`Vec` indirection;
   - container, closure, and `dyn` value shapes;
   - `Blittable` recursive predicate (independent of repr);
   - `#[repr(C)]` / `#[repr(transparent)]` layout semantics;
   - `extern` gate (`Blittable` + recursive C-compatible repr, pointer-only opaque pointees, A-13) and `extern "C"` param/return lowering;
   - `.bmeta` layout descriptor + ABI version/hash;
   - internal calling convention.
3. `docs/unsafe-and-ffi.md`, `docs/types-and-resources.md`, `docs/core-and-std.md`, `docs/compiler-architecture.md`, `docs/memory-and-ownership.md`, `docs/syntax-and-grammar.md`, `README.md`, and `OPEN_QUESTIONS.md` are updated consistently.
4. `examples/sample-sqlite.brl` and `README.md` compile *by inspection* against the new rules.
5. `SOUNDNESS.md` M-16 and M-17 are retired with citations; C-20 and D-13 remain paused.
6. This work item is deleted or archived.

---

## 9. Verification checklist for the eventual spec batch

No compiler exists yet; verification is static/document consistency.

**`extern` boundary & FFI gate:**

- [ ] Every non-primitive `extern` signature type is recursively both `Blittable` and `repr(C)` / `repr(transparent)` (A-13).
- [ ] `#[repr(C)]` declarations may contain non-`Blittable` fields; only `extern` use is rejected.
- [ ] `Blittable` does not imply `repr(C)` (`repr(Beryl)` all-`u8` structs are `Blittable` but not extern-compatible).
- [ ] No `[T]` / `mut [T]` and no `mut` / `self` appear in any `extern` signature.
- [ ] By-value `extern` params require a value type (`Copy` or `move`); out-params use `*mut T` (and `MaybeUninit@(T)` / `ptr::read` / `ptr::write` for non-`Copy` `T`) or `*mut *mut Handle`.
- [ ] `char` is absent from `extern` signatures; `bool` has the 1-byte contract; `c_*` aliases are target-defined (A-14).
- [ ] `[T; N]` is `Blittable` iff `T: Blittable` and `N > 0`, and bare arrays are rejected by value in `extern` signatures (use `*T`/`*mut T` + length or a `repr(C)` wrapper).
- [ ] ZSTs (`()`, empty structs, `[T; 0]`, `PhantomData@(T)`) and `Never`/empty enums are not `Blittable`; any ZST field poisons a `repr(C)` aggregate for `extern`, while `#[repr(transparent)]` ignores ZST fields and gates only its single non-ZST field.
- [ ] `CString`, `Box`, `Rc`/`Arc`/`Weak`/`ArcWeak`/`boxed`, and `Cell`/`RefCell`/`Mutex`/`UnsafeCell` are rejected in `extern` signatures.

**`extern type` & C strings:**

- [ ] `extern type Handle;` is an opaque pointee (not a value); only `*Handle` / `*mut Handle` (`const Handle*` / `Handle*`) and `*mut *mut Handle` (`Handle**`) are values.
- [ ] Bare `Handle` is rejected in params, returns, locals, fields, arrays/slices, generic value types (`Box`/`Rc`/`Arc`/`Vec`/`Option`/`Result`/`Cell`/`Mutex`), `size_of`/`align_of`, `mem::zeroed`, `mem::forget`, `ptr::read`/`write`/`drop_in_place`, and pointer arithmetic.
- [ ] `*Handle` / `*mut Handle` are 1-word, `Copy`, and dropless; `impl Drop`, `#[derive(Copy)]`, and `#[derive(Clone)]` on `extern type` are rejected.
- [ ] `PhantomData@(T)` is the sole generic exemption for an opaque pointee; `Option@(*mut Handle)` has no null niche; `Option@(Handle)` is rejected.
- [ ] Lifecycle wrappers store `*mut Handle`, implement `Drop`, and use `unsafe impl Send`/`Sync` for thread safety.
- [ ] `extern type` has `.bmeta` `kind = opaque_pointee` with no size/align.
- [ ] `CStr` is a thin `Copy` `{ ptr: *u8 }` (`const char*`), transparent or pointer-ABI, with no null niche; `c"..."` has type `CStr` while `"..."` remains `StaticString`, with no implicit coercion.
- [ ] Deferred string-literal items noted: interior `\0`, byte-escape set, `CStr` literal patterns, optional `StaticString -> CStr`.
- [ ] `examples/sample-sqlite.brl` and `README.md` use `*mut RawDb` / `*mut *mut RawDb` / `*mut RawFile` and no `#[derive(Copy)]` on opaque pointees.

**Enums & `repr`:**

- [ ] `repr(C)` enum tags default to `c_int`; fieldless C enums and tagged `{ tag, union }` layouts apply no niche or tagless optimizations (A-14/A-15).
- [ ] `repr(Beryl)` enums use conservative `inhabited` analysis, tagless single inhabited variant, 0-size empty/uninhabited layout, and `Option@(non-null handle)` null niche (A-15).
- [ ] Explicit discriminants are fieldless-only, non-negative, unique, and fitted to the tag; grammar patch is LL(1).

**Heap handles, views & closures:**

- [ ] `Box@(T)` is zero-header `*mut T` (non-null aligned dangling pointer when `size_of@(T)() == 0`); `Vec@(T)`/`String` are inline `{ ptr, len, cap }`; `Rc`/`Arc`/`boxed` handles point to their cell headers (`RcInner`/`ArcInner` `{ strong, weak, payload }`; `BoxedInner` `{ strong: AtomicUsize, payload }`) with per-family payload offsets in `.bmeta`.
- [ ] `Rc`/`Weak` are `!Send + !Sync`; `Arc`/`ArcWeak` iff `T`; `boxed` iff fields; `boxed` has no `Weak`; `Weak::new()`/`ArcWeak::new()` use `null`, and `Rc`/`Arc` free cells when `strong == 0 && weak == 0`.
- [ ] `boxed type` synthesizes `Clone`, forbids manual `Clone`/`Drop`, raw pointer fields, and `UnsafeCell`, and CoW-clones on `mut` field projection when `strong != 1`.
- [ ] `str`/`[T]` are non-escaping `{ ptr, len }` `remote` views (`mut [T]` is a parameter mode; `let!` handles CPS projections); `StaticString` is `{ ptr, len }` `Copy`.
- [ ] Captureless Beryl `fnptr(A) -> B` is a 1-word `Copy` `Blittable` code pointer (distinct from `fn`/`mut fn`/`once fn` closures; not an extern signature type); `unsafe extern "C"? fn(Params) -> R` is the 1-word nullable `Copy` `Blittable` `Send + Sync` C callback type (unsafe callback + `unsafe` call, A-13-gated, no `Option` null niche, A-24).
- [ ] `move` closures are anonymous capture structs (`Blittable` iff non-ZST and captures `Blittable`, never extern, no trampolines); borrowing closures and `dyn`/`dyn fn*` are neither `Blittable` nor extern.

**Paused items, `.bmeta` & SOUNDNESS:**

- [ ] `dyn` witness table is **not** folded in while O-09 is paused.
- [ ] `.bmeta` layout hash/ABI version section is referenced from `docs/compiler-architecture.md` §4.
- [ ] `SOUNDNESS.md` M-16 / M-17 cite the new `docs/` sections, not this work item.
