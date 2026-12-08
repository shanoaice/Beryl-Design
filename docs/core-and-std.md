# `core` vs. `std` Boundary, Inventory & Auto-Trait Matrix

> **Spec Version:** `v0.3` · **Status:** Canonical Spec (Single Source of Truth for Built-in/`core`/`std` Types & Traits)  
> **Scope:** Package split (`core` vs. `std`), complete inventory of proposed `core`/`std` modules, types, traits, and intrinsics, and the authoritative Auto-Trait & Layout Matrix.  
> **Related:** [Types & Resources](./types-and-resources.md) · [Memory & Ownership](./memory-and-ownership.md) · [Unsafe & FFI](./unsafe-and-ffi.md) · [Compiler Architecture](./compiler-architecture.md)

---

## 1. Package Boundary: `core` vs. `std`

Beryl splits its foundational libraries along a strict dependency boundary:

* **`core` (No heap allocator, no OS threads, no `libc` / FFI I/O):**
  Contains language-level traits (`Clone`, `Send`, `Sync`, `Drop`, `Fn`/`FnMut`/`FnOnce`), compiler-known primitives (`UnsafeCell`, `PhantomData`, `Never`), inline sum types (`Option`, `Result`, `LoopCtrl`), range/iteration contracts, raw pointer/memory/slice helpers, `core::intrinsics`, and aborting `panic`. `core` never allocates heap memory and never calls OS primitives.
* **`std` (Heap allocator + OS / `libc` bindings; re-exports `core::*`):**
  Contains smart pointers (`Box`, `Rc`, `Weak`, `Arc`, `ArcWeak`), unique dynamic containers and strings (`Vec`, `String`, `Map`, `Slab`), interior-mutability wrappers (`Cell`, `RefCell`, `Mutex`), concurrency (`thread`, `Channel`), and C FFI / I/O (`CStr`, `CString`, `io`). Module paths such as `std::ops`, `std::mem`, `std::ptr`, `std::result`, and `std::option` re-export their `core::*` counterparts so user code can import from either `core::` or `std::`.

---

## 2. `core` Inventory

### `core::marker`, `core::cell`, `core::convert` & `core::ops`

```beryl
mod marker {
    /// Zero-sized marker (0 bytes); always `Copy` and `Clone`.
    /// Propagates `interior`, `Send`, and `Sync` from `T`; does not
    /// participate in `Drop` or `Clone` bounds. Any phantom generic parameter
    /// not appearing in struct/enum fields should be carried by `PhantomData@(T)`.
    pub type PhantomData@(T);

    /// Uninhabited bottom type (`!` — `Copy + Clone + Send + Sync`);
    /// coerces to any `T`.
    pub type Never = !;

    /// Opt-in explicit value duplication (`x.clone()`).
    pub trait Clone {
        fn clone(self) -> Self;
    }

    /// Auto trait for types safe to transfer across threads.
    #[auto]
    pub unsafe trait Send {}

    /// Auto trait for types safe to share read-only across threads.
    #[auto]
    pub unsafe trait Sync {}

    /// Compiler-known lexical destructor (any non-`Copy` `type` except
    /// `extern type` and `boxed type`). Excluded from method/path lookup
    /// so `x.drop()` and `Drop::drop(x)` are illegal.
    pub trait Drop {
        fn drop(mut self);
    }
}

mod cell {
    /// Single compiler-known interior-mutability primitive.
    /// Layout: inline `T`, `!Copy`, `!Clone`, `interior` / `!Freeze`, `Send` iff `T: Send`, `!Sync`.
    #[opt_out(Sync)]
    pub type UnsafeCell@(T) {
        // compiler-known inline payload `T`
    }

    impl@(T) UnsafeCell@(T) {
        pub fn new(move val: T) -> Self {}     // compiler primitive
        pub fn get(self) -> *mut T {}          // compiler primitive
        pub fn into_inner(move self) -> T {}   // compiler primitive
    }
}

mod convert {
    /// Value conversion trait; also drives `?` error conversion:
    /// `Result@(T, E1)?` inside `-> Result@(U, E2)` requires `E2: From@(E1)`.
    /// `From` is **only** for infallible conversions that are lossless on every
    /// target platform.
    pub trait From@(T) {
        fn from(move val: T) -> Self;
    }

    impl@(T) From@(T) for T {
        fn from(move val: T) -> Self {
            val
        }
    }

    /// Mirror of `From` (provided by the blanket impl; never implemented by hand).
    pub trait Into@(T) {
        fn into(move self) -> T;
    }

    impl@(T, U) Into@(U) for T where U: From@(T) {
        fn into(move self) -> U {
            U::from(self)
        }
    }

    /// Fallible conversion. `?`-composable when the surrounding error type
    /// implements `From@(Self::Error)`.
    pub trait TryFrom@(T) {
        type Error;
        fn try_from(move val: T) -> Result@(Self, Self::Error);
    }

    /// Mirror of `TryFrom` (provided by the blanket impl; never implemented by hand).
    pub trait TryInto@(T) {
        type Error;
        fn try_into(move self) -> Result@(T, Self::Error);
    }

    impl@(T, U) TryInto@(U) for T where U: TryFrom@(T) {
        type Error = U::Error;
        fn try_into(move self) -> Result@(U, U::Error) {
            U::try_from(self)
        }
    }

    /// Payload-free error of the built-in integer `TryFrom` narrowing impls.
    #[derive(Copy, Clone, Eq, Debug)]
    pub type TryFromIntError;

    // Integer conversion matrix (normative):
    // * `From` exists only where the source's full range fits the destination on
    //   every target platform: unsigned widening (u8→u16/u32/u64/u128, …),
    //   signed widening (i8→i16/…), mixed widening with extra sign room
    //   (u8→i16/i32/…, u32→i64, …), u8/u16→usize, i8/i16→isize,
    //   usize→u128/i128, plus bool→u8, u8→char, char→u32.
    // * Every other numeric pair (same-width sign change i32↔u32, narrowing
    //   i64→i32, usize↔u64) is `TryFrom<_, Error = TryFromIntError>` and
    //   returns `Result@(T, TryFromIntError)`.
    // * Explicit truncation/saturation is the `as` operator (primitive-only;
    //   Syntax & Grammar §2.6 note 15).
}

mod ops {
    // --- Closure Call Traits ---

    pub trait FnOnce@(Args) {
        type Output;
        fn call_once(move self, args: Args) -> Self::Output;
    }

    pub trait FnMut@(Args) where Self: FnOnce@(Args) {
        fn call_mut(mut self, args: Args) -> Self::Output;
    }

    pub trait Fn@(Args) where Self: FnMut@(Args) {
        fn call(self, args: Args) -> Self::Output;
    }

    // --- CPS Projection Traits ---

    pub trait Deref {
        type Target;
        fn deref_read@(R, F)(self, f: F) -> R
            where F: FnOnce(Self::Target) -> R;
    }

    pub trait DerefMut where Self: Deref {
        fn deref_mut@(R, F)(mut self, f: F) -> R
            where F: FnOnce(mut Self::Target) -> R;
    }

    pub trait Index@(Idx) {
        type Output;
        fn index_read@(R, F)(self, idx: Idx, f: F) -> R
            where F: FnOnce(Self::Output) -> R;
    }

    pub trait IndexMut@(Idx) where Self: Index@(Idx) {
        fn index_mut@(R, F)(mut self, idx: Idx, f: F) -> R
            where F: FnOnce(mut Self::Output) -> R;
    }

    pub trait SliceRange@(Idx) {
        type Elem;
        fn slice_read@(R, F)(self, idx: Idx, f: F) -> R
            where F: FnOnce([Self::Elem]) -> R;
    }

    pub trait SliceRangeMut@(Idx) where Self: SliceRange@(Idx) {
        fn slice_mut@(R, F)(mut self, idx: Idx, f: F) -> R
            where F: FnOnce(mut [Self::Elem]) -> R;
    }

    // --- Ranges (all `#[derive(Copy, Clone)]`: `Copy` iff `T: Copy`, `Clone` iff `T: Clone`) ---

    #[derive(Copy, Clone)] pub type Range@(T) {}            // `a..b`
    #[derive(Copy, Clone)] pub type RangeFrom@(T) {}        // `a..`
    #[derive(Copy, Clone)] pub type RangeTo@(T) {}          // `..b`
    #[derive(Copy, Clone)] pub type RangeFull;              // `..`
    #[derive(Copy, Clone)] pub type RangeInclusive@(T) {}   // `a..=b`
    #[derive(Copy, Clone)] pub type RangeToInclusive@(T) {} // `..=b`

    /// Overflow-safe bounds validation across all 6 range types
    /// (`start <= end && end < len` for inclusive forms).
    pub trait RangeBounds {
        fn resolve(self, len: usize) -> (usize, usize);
        fn try_resolve(self, len: usize) -> Option@((usize, usize));
    }

    // --- Control Flow & `Try` ---

    #[derive(Copy, Clone)]
    pub type LoopCtrl =
        | Continue
        | Break;

    /// Unifies `?` propagation, `if let!`, and `let! ... else` across
    /// `Option@(T)`, `Result@(T, E)`, and custom user enums (`try_output` vs. residual branch).
    pub trait Try@(Output) {
        // compiler-integrated output/residual extraction
    }
}
```

### `core::iter`

```beryl
mod iter {
    use core::ops::{FnMut, LoopCtrl};
    use core::option::Option;

    // --- Push Pipeline Steps (`|>`) ---

    pub trait PushStep@(In, Out) {
        fn step@(F)(mut self, item: In, next: F) -> LoopCtrl
            where F: FnMut(Out) -> LoopCtrl;
    }

    pub trait PushStepMut@(In, Out) {
        fn step_mut@(F)(mut self, mut item: In, next: F) -> LoopCtrl
            where F: FnMut(mut Out) -> LoopCtrl;
    }

    pub trait PushStepMove@(In, Out) {
        fn step_move@(F)(mut self, move item: In, next: F) -> LoopCtrl
            where F: FnMut(move Out) -> LoopCtrl;
    }

    pub trait PushStepToMove@(In, Out) {
        fn step_to_move@(F)(mut self, item: In, next: F) -> LoopCtrl
            where F: FnMut(move Out) -> LoopCtrl;
    }

    // --- Pull Iteration (blanket-bridged into `for!` and `|>`) ---

    pub trait PullIter@(Item) {
        fn next(mut self) -> Option@(Item);
    }
}
```

### `core::option`, `core::result`, `core::cmp`, `core::fmt`, `core::default`, `core::panic`

```beryl
mod option {
    #[derive(Copy, Clone)]
    pub type Option@(T) =
        | Some(T)
        | None;
}

mod result {
    #[derive(Copy, Clone)]
    pub type Result@(T, E) =
        | Ok(T)
        | Err(E);
}

// Structural traits derivable via `#[derive(...)]` with Perfect Derive bounds:
// - `core::marker::{Copy, Clone}`
// - `core::cmp::{Eq, Ord}`
// - `core::hash::Hash` (or `core::cmp::Hash`)
// - `core::fmt::Debug`
// - `core::default::Default`

mod panic {
    /// Aborts the process without unwinding (`v1`).
    pub fn panic(msg: str) -> ! {
        // aborts process
    }
}
```

### `core::ptr`, `core::mem`, `core::slice`, `core::intrinsics`

```beryl
mod ptr {
    /// Bitwise load without touching ownership; caller takes ownership.
    pub unsafe fn read@(T)(p: *T) -> T {
        // raw bitwise load
    }

    /// Bitwise store without dropping previous slot contents.
    pub unsafe fn write@(T)(p: *mut T, move val: T) {
        // raw bitwise store
    }

    /// Runs `T`'s drop glue (`Drop::drop` + field drops) on `*p`.
    pub unsafe fn drop_in_place@(T)(p: *mut T) {
        // invoke drop glue on *p
    }

    /// Scoped read-only borrow over `*T` without lifetimes.
    pub unsafe fn with_ref@(T, R, F)(p: *T, f: F) -> R
        where F: FnOnce(T) -> R
    {
        // pass borrowed *p to f
    }

    /// Scoped exclusive mutable borrow over `*mut T` without lifetimes.
    pub unsafe fn with_mut@(T, R, F)(p: *mut T, f: F) -> R
        where F: FnOnce(mut T) -> R
    {
        // pass mut-borrowed *p to f
    }
}

mod slice {
    /// Scoped `[T]` view over raw pointer + length.
    pub unsafe fn with_raw@(T, R, F)(p: *T, len: usize, f: F) -> R
        where F: FnOnce([T]) -> R
    {
        // construct [T] view for f
    }

    /// Scoped `mut [T]` view over raw pointer + length.
    pub unsafe fn with_raw_mut@(T, R, F)(p: *mut T, len: usize, f: F) -> R
        where F: FnOnce(mut [T]) -> R
    {
        // construct mut [T] view for f
    }
}

mod mem {
    /// Suppresses destructor (`Drop`) while consuming `x`.
    pub unsafe fn forget@(T)(move x: T) {
        // compiler-recognized move without drop glue
    }

    /// Zero-initializes a `Copy` type.
    pub unsafe fn zeroed@(T: Copy)() -> T {
        // zeroed inline value
    }

    /// Swaps `val` into `slot` and returns the prior value.
    pub fn replace@(T)(mut slot: T, move val: T) -> T {
        // swap slot with val
    }

    /// Swaps two exclusive `mut` slots.
    pub fn swap@(T)(mut a: T, mut b: T) {
        // exchange *a and *b
    }
}

/// Compiler-expanded during monomorphization / lowering.
mod intrinsics {
    /// Constant-folds during monomorphization (`memcpy`/`memcmp` fast paths).
    pub fn is_copy@(T)() -> bool {
        // compiler intrinsic
    }

    // Abstract in `.bmir`; constant-folded after monomorphization:
    pub fn size_of@(T)() -> usize {}
    pub fn align_of@(T)() -> usize {}
}
```

---

## 3. `std` Inventory

### `std::boxed`, `std::rc`, `std::sync`, `std::cell` & `std::thread`

```beryl
mod boxed {
    /// Unique 1-word heap-allocated pointer (`*mut T`, zero header).
    /// `Clone` iff `T: Clone`, `Send` iff `T: Send`, `Sync` iff `T: Sync`.
    /// Implements `Deref` and `DerefMut`.
    pub type Box@(T) {
        ptr: *mut T,
    }

    impl@(T) Box@(T) {
        pub fn new(move val: T) -> Box@(T) {}
        pub unsafe fn into_raw(move b: Box@(T)) -> *mut T {}
        pub unsafe fn from_raw(ptr: *mut T) -> Box@(T) {}
    }
}

mod rc {
    /// Single-threaded non-atomic RC handle (`!Send`, `!Sync`, `Clone` unconditionally).
    /// Cell layout: `{ strong: usize, weak: usize, payload: T }`.
    /// Implements read-only `Deref` (`deref_read`).
    #[opt_out(Send, Sync)]
    pub type Rc@(T) {
        // pointer to RcInner@(T)
    }

    impl@(T) Rc@(T) {
        pub fn new(move val: T) -> Rc@(T) {}
        /// True iff `strong == 1 && weak == 0`.
        pub fn is_unique(mut r: Rc@(T)) -> bool {}
        /// Invokes `f` iff `strong == 1 && weak == 0`.
        pub fn try_with_mut@(R, F)(mut r: Rc@(T), f: F) -> Option@(R)
            where F: FnOnce(mut T) -> R {}
        pub fn downgrade(r: Rc@(T)) -> Weak@(T) {}

        // Raw payload pointers and +1 RC raw transfers across FFI:
        pub unsafe fn as_ptr(r: Rc@(T)) -> *T {}
        pub unsafe fn as_mut_ptr(r: Rc@(T)) -> *mut T {}
        pub unsafe fn into_raw(move r: Rc@(T)) -> *mut T {}
        pub unsafe fn from_raw(ptr: *mut T) -> Rc@(T) {}
    }

    /// Weak handle to `Rc@(T)` (`!Send`, `!Sync`, `Clone`); empty `Weak::new()` yields `None` on upgrade.
    #[opt_out(Send, Sync)]
    pub type Weak@(T) {
        // pointer to RcInner@(T) (or null)
    }

    impl@(T) Weak@(T) {
        pub fn new() -> Weak@(T) {}
        pub fn upgrade(w: Weak@(T)) -> Option@(Rc@(T)) {}
    }
}

mod sync {
    /// Thread-safe atomic RC handle (`Send + Sync` iff `T: Send + Sync`, `Clone` unconditionally).
    /// Cell layout: `{ strong: AtomicUsize, weak: AtomicUsize, payload: T }`.
    /// Implements read-only `Deref` (`deref_read`).
    pub type Arc@(T) {
        // pointer to ArcInner@(T)
    }

    impl@(T) Arc@(T) {
        pub fn new(move val: T) -> Arc@(T) {}
        pub fn is_unique(mut a: Arc@(T)) -> bool {}
        pub fn try_with_mut@(R, F)(mut a: Arc@(T), f: F) -> Option@(R)
            where F: FnOnce(mut T) -> R {}
        pub fn downgrade(a: Arc@(T)) -> ArcWeak@(T) {}
        pub unsafe fn into_raw(move a: Arc@(T)) -> *mut T {}
        pub unsafe fn from_raw(ptr: *mut T) -> Arc@(T) {}
    }

    /// Weak handle to `Arc@(T)` (`Send + Sync` iff `T: Send + Sync`, `Clone`).
    pub type ArcWeak@(T) {
        // pointer to ArcInner@(T) (or null)
    }

    impl@(T) ArcWeak@(T) {
        pub fn new() -> ArcWeak@(T) {}
        pub fn upgrade(w: ArcWeak@(T)) -> Option@(Arc@(T)) {}
    }

    /// Inline mutex over `UnsafeCell@(T)` (`interior`, `Send` & `Sync` iff `T: Send`).
    /// No `Deref`/`DerefMut`: uses `with_mut` for exclusive access, `lock` for shared access.
    pub type Mutex@(T) {
        // wraps UnsafeCell@(T) + lock state
    }

    pub type Channel@(T: Send) {} // exposes `Sender` / `Receiver`
}

mod cell {
    /// Inline wrappers over `UnsafeCell@(T)` (`interior`, `Send` iff `T: Send`, `!Sync`).
    /// No `Deref`/`DerefMut`: exclusive access via `with_mut`; shared access via:
    /// - `Cell`: `get` / `update` (require `T: Copy`), `set`, `replace`
    /// - `RefCell`: `borrow` / `borrow_mut` scoped callbacks
    #[opt_out(Sync)]
    pub type Cell@(T) {} // wraps UnsafeCell@(T)

    #[opt_out(Sync)]
    pub type RefCell@(T) {} // wraps UnsafeCell@(T) + borrow state
}

mod thread {
    pub type JoinHandle@(R) {}

    pub fn spawn@(R: Send, F)(move f: F) -> JoinHandle@(R)
        where F: FnOnce() -> R + Send
    {
        // spawns OS thread; zero extra heap box when monomorphized
    }
}
```

### `std::vec`, `std::string`, `std::map`, `std::slab`

```beryl
mod vec {
    /// Growable unique dynamic array (`{ ptr, len, cap }`, no RC prefix header).
    /// `Clone` iff `T: Clone` (deep clone), `Send` iff `T: Send`, `Sync` iff `T: Sync`, `Drop`.
    /// - `[T]` / `mut [T]` views via `SliceRange` (`v[..]`) or `with_slice` / `with_slice_mut`
    /// - Iteration: `indices() -> Range@(usize)`, `into_iter() -> PullIter@(T)`,
    ///   `for_each`, `for_each_mut`
    /// - Shared cross-thread ownership: `Arc@(Vec@(T))` (or `Arc@(Mutex@(Vec@(T)))`)
    pub type Vec@(T) {
        // { ptr: *mut T, len: usize, cap: usize }
    }
}

mod string {
    /// Growable unique UTF-8 string (`{ ptr, len, cap }`, no RC prefix header).
    /// `Clone` (deep clone), `Send + Sync`, `Drop`.
    /// Coerces / borrows as `str` (`{ ptr, len }`). Use `Arc@(String)` for shared
    /// cross-thread text and `Arc@(Mutex@(String))` / `Rc@(RefCell@(String))` for shared mutability.
    pub type String {
        // { ptr: *mut u8, len: usize, cap: usize }
    }

    /// Static `"..."` literal slice in `.rodata` (`{ ptr, len }`, `Copy + Clone + Send + Sync`).
    /// Coerces zero-copy to `str`.
    // built-in `StaticString`

    /// Non-escaping `remote` UTF-8 borrow view (`{ ptr, len }`, `!Copy`, `!Clone`).
    // built-in `str`
}

mod map {
    /// Unique associative map (`Index@(K)` / `IndexMut@(K)` / `try_modify` /
    /// `keys()` / `for_each` / `for_each_mut`). `Clone` iff `K: Clone, V: Clone`.
    pub type Map@(K, V) {
        // unique owned table + PhantomData@((K, V))
    }
}

mod slab {
    /// Generational-index slot arena (`Idx = SlabKey`, `Copy`). `Clone` iff `T: Clone`.
    pub type Slab@(T) {
        // unique owned slots + PhantomData@(T)
    }
}
```

*(Note: Recursive ADTs such as `boxed type List@(T) = | Nil | Cons(T, List@(T));` use `boxed type` when `T: Clone` CoW is wanted, or explicit `Box@(Node)` / `Rc@(Node)` / `Arc@(Node)` / `Vec@(Node)` fields inside a regular `type`.)*

### `std::ffi` & `std::io`

```beryl
mod ffi {
    /// Thin `Copy` C string pointer view (`{ ptr: *u8 }`).
    #[derive(Copy, Clone); opt_out(Send, Sync)]
    pub type CStr {
        ptr: *u8,
    }

    /// Owned affine NUL-terminated buffer (`!Copy`, `Clone`, `Drop`).
    /// Methods: `new`, `as_cstr`, `with_cstr`, `unsafe as_ptr`, `into_raw`, `from_raw`.
    #[opt_out(Send, Sync)]
    pub type CString {
        // heap-allocated NUL-terminated buffer
    }
}

mod io {
    pub fn println(s: str) {}  // write line to stdout
    pub fn eprintln(s: str) {} // write line to stderr
}
```

---

## 4. Authoritative Auto-Trait & Layout Matrix (Single Source of Truth)

All prose rules in `types-and-resources.md` and `memory-and-ownership.md` defer to this table for built-in, `core`, and `std` types:

| Type / Construct | Pkg | Layout Tier | `Copy` | `Clone` | `interior` | `Send` | `Sync` | Manual `Drop` |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| Primitives (`i*`, `u*`, `f*`, `bool`, `char`, `()`) | built-in | inline | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| `Never` (`!`) | `core` | uninhabited (0 B) | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| `*T` / `*mut T` | built-in | `void*` | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| `extern type` | built-in | `void*` | `#[derive(Copy)]` | iff `Copy` | ❌ | ❌ | ❌ | ❌ |
| `[T; N]` | built-in | inline (`N * stride`) | iff `T: Copy` | iff `T: Clone` | iff `T: interior` | iff `T: Send` | iff `T: Sync` | ❌ |
| `[T]` / `mut [T]` *(`remote` view)* | built-in | `{ ptr, len }` | ❌ | ❌ | iff `T: interior` | — | — | ❌ |
| `StaticString` (`"..."`) | built-in | `{ ptr, len }` | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| `str` *(`remote` view)* | built-in | `{ ptr, len }` | ❌ | ❌ | ❌ | — | — | ❌ |
| Tuples `(A, B, ...)` | built-in | inline | iff all `Copy` | iff all `Clone` | iff any `interior` | iff all `Send` | iff all `Sync` | ❌ |
| `Option@(T)` / `Result@(T, E)` | `core` | inline (tag+payload) | iff all `Copy` | iff all `Clone` | iff any `interior` | iff all `Send` | iff all `Sync` | ❌ |
| `Range*@(T)` | `core` | inline | iff `T: Copy` | iff `T: Clone` | iff `T: interior` | iff `T: Send` | iff `T: Sync` | ❌ |
| `PhantomData@(T)` | `core` | inline ZST (0 B) | ✅ | ✅ | iff `T: interior` | iff `T: Send` | iff `T: Sync` | ❌ |
| `UnsafeCell@(T)` | `core` | inline (`T`) | ❌ | ❌ | **✅** | iff `T: Send` | ❌ | ❌ |
| `fn(A) -> B` *(captureless ptr)* | built-in | `fn_ptr` | ✅ | ✅ | ❌ | ✅ | ✅ | ❌ |
| Borrowing closure *(`remote`)* | built-in | anon capture struct | ❌ | ❌ | iff caps `interior` | — | — | ❌ |
| `move` closure *(anonymous)* | built-in | anon capture struct | iff caps `Copy` | iff caps `Clone` | iff caps `interior` | iff caps `Send` | iff caps `Sync` | structural |
| User `type` (inline struct/enum) | user | inline | `#[derive(Copy)]` | `#[derive(Clone)]` / `impl` | iff any field `interior` | iff fields `Send` | iff fields `Sync` | optional (`!Copy`) |
| User `boxed type` (all fields `Clone`) | user | `[AtomicUsize \| payload]` | ❌ | **✅** *(synth)* | ❌ | iff fields `Send+Sync` | iff fields `Send+Sync` | ❌ |
| `Box@(T)` | `std` | `*mut T` (zero header) | ❌ | iff `T: Clone` | iff `T: interior` | iff `T: Send` | iff `T: Sync` | `Drop` |
| `Rc@(T)` / `Weak@(T)` | `std` | `{ strong, weak \| T }` | ❌ | **✅** | ❌ | ❌ | ❌ | `Drop` |
| `Arc@(T)` / `ArcWeak@(T)` | `std` | `{ AtomicUsize×2 \| T }` | ❌ | **✅** | ❌ | iff `T: Send+Sync` | iff `T: Send+Sync` | `Drop` |
| `Cell@(T)` / `RefCell@(T)` | `std` | inline (`UnsafeCell`) | ❌ | ❌ | **✅** | iff `T: Send` | ❌ | ❌ |
| `Mutex@(T)` | `std` | inline (`UnsafeCell`) | ❌ | ❌ | **✅** | iff `T: Send` | iff `T: Send` | ❌ |
| `Vec@(T)` / `Map@(K, V)` / `Slab@(T)` | `std` | `{ ptr, len, cap }` / owned | ❌ | iff elem `Clone` | iff elem `interior` | iff elem `Send` | iff elem `Sync` | `Drop` |
| `String` | `std` | `{ ptr, len, cap }` | ❌ | ✅ | ❌ | ✅ | ✅ | `Drop` |
| `CStr` / `CString` | `std` | `{ *u8 }` / inline ptr | ✅ / ❌ | ✅ / ✅ | ❌ | ❌ | ❌ | ❌ / `Drop` |

> **Key invariants enforced by the table:**
>
> 1. **No `Clone + Send + !Sync` data-race hole:** Every shared-handle `Clone` type that can cross threads (`Arc`, `ArcWeak`, `boxed type`) requires `Send + Sync` on its payload/fields for *both* `Send` and `Sync` (while `Rc` and `Weak` are strictly `!Send + !Sync`).
> 2. **Structural `interior` (`UnsafeCell`):** Any nominal struct, enum, tuple, or array containing an `interior` field inherits `interior`, suppressing `readonly`/`noalias` borrow attributes and `.rodata` constant promotion.
> 3. **Unconditional RC `Clone`:** `Rc@(T)`, `Weak@(T)`, `Arc@(T)`, and `ArcWeak@(T)` implement `Clone` unconditionally even when `T` is move-only (`!Clone`).
> 4. **Zero compiler-internal `Drop` on containers:** Because any non-`Copy` `type` can implement `Drop`, `Box`, `Rc`, `Arc`, `Vec`, `String`, `Map`, and `Slab` implement `Drop` directly in `std`.
