# Memory Model, Ownership & Parameter Modes

> **Spec Version:** `v0.3` · **Status:** Canonical Spec (Phases 1–3)
> **Scope:** Affine-by-default inline layout, lexical RAII `Drop`, atomic `boxed type` CoW, `Box`/`Rc`/`Arc`, parameter modes, `match` ownership, `remote` views (`str`, `[T]`, `mut [T]`), CPS projection desugaring (`Index`/`SliceRange`/`Deref`), `UnsafeCell`, `Fn`/`FnMut`/`FnOnce` closures, `with { ... }` (`let!`/`if let!`/`match!`), and `for!`/`|>` iteration pipelines.
> **Related:** [Types & Resources](./types-and-resources.md) · [Core & Std](./core-and-std.md) · [Unsafe & FFI](./unsafe-and-ffi.md) · [Syntax & Grammar](./syntax-and-grammar.md)

---

## 1. Memory Layout Tiers: Affine Inline Default, Unique Heap, Shared RC & `boxed` CoW

Beryl `v0.3` is **affine-by-default** with **inline-first layout**, **lexical RAII `Drop`**, and **zero `'a` lifetime annotations**:

1. **Inline Value `type` (Default — Affine / Move-Only):**
   * Every `type` declaration is **inline and move-only (`!Copy`, `!Clone`) by default** (on the stack, in registers, and flat inside `Vec` or parent structs with **no `rc_word` header**).
   * Assigning, passing to `move` parameters, returning, or capturing in `move` closures moves the value and invalidates the source place at compile time unless the type opts into `Copy` or explicitly calls `.clone()`.
   * Bitwise-copyable data opts into `Copy` via `#[derive(Copy)]` (`Copy: Clone`, source stays usable after moves).
   * Explicit value duplication opts into `Clone` (`#[derive(Clone)]` or manual `impl Clone`).
   * Any non-`Copy` `type` (including `Clone` types such as `Vec`, `String`, `Rc`, `Arc`, and `Box`) may implement `Drop`.
2. **Unique & Shared Heap Handles (`Box`, `Vec`/`String`, `Rc`, `Arc`):**
   * **`Box@(T)` (`std::boxed`):** 1-word zero-header unique heap pointer (`*mut T`); `Clone` iff `T: Clone`, `Send` iff `T: Send`, `Sync` iff `T: Sync`, and `Drop` drops `T` and frees the allocation.
   * **Unique Dynamic Buffers (`Vec`, `String`, `Map`, `Slab`):** Owned inline header (`{ ptr, len, cap }` for `Vec`/`String`) pointing to a single-owner heap buffer with **no RC header and no implicit CoW checks**. Moving across threads is $O(1)$; `.clone()` deep-clones when elements are `Clone`.
   * **`Rc@(T)` & `Weak@(T)` (`std::rc`):** Single-threaded, non-atomic RC handle (`!Send`, `!Sync`) over `{ strong: usize, weak: usize, payload: T }`. `Rc` implements `Clone` unconditionally (even when `T` is `!Clone`), never CoW-clones, runs `T`'s `Drop` synchronously when `strong` hits `0` (preserving the cell shell until `weak` hits `0`), and exposes read-only CPS `Deref`, `Rc::is_unique`, `Rc::try_with_mut`, `Rc::downgrade`, and `unsafe` raw buffer ops.
   * **`Arc@(T)` & `ArcWeak@(T)` (`std::sync`):** Atomic cross-thread RC handle (`Send + Sync` iff `T: Send + Sync`) over `{ strong: AtomicUsize, weak: AtomicUsize, payload: T }`. Implements `Clone` unconditionally, exposes read-only CPS `Deref` and `Arc::downgrade`, and supports `Arc::try_with_mut` when `strong == 1 && weak == 0`. Cross-thread shared strings/buffers compose directly as `Arc@(String)` or `Arc@(Vec@(T))` (and `Arc@(Mutex@(T))` when mutable).
3. **Explicit `boxed type` (Atomic RC + CoW) & Recursive ADTs:**
   * **Recursive ADTs:** Direct un-indirected recursion in an inline `type` is a compile error; recursive structures must use an explicit heap edge (`boxed type`, `Box@(T)`, `Rc@(T)`, `Arc@(T)`, or `Vec@(T)`).
   * **`boxed type Big { ... }`:** Opts a struct or enum into a 1-word pointer to `{ strong: AtomicUsize, payload: T }` (`Send + Sync` iff all fields are `Send + Sync`; no `Weak` support, no ST/MT runtime promotion). Provides transparent `s.field` access, $O(1)$ `.clone()` (atomic increment), and CoW cloning via field `.clone()` on `mut` projections whenever `strong != 1`.
   * **Safety restrictions on `boxed type`:** All fields must be `Clone` (which excludes `!Clone` `extern type` handles and `UnsafeCell`/`interior` fields); `*T` and `*mut T` fields are forbidden (preventing shallow-copy pointer hazards on CoW); `#[derive(Copy)]` and manual `impl Drop` are forbidden on `boxed type`.
4. **Interior Mutability (`UnsafeCell`, `Cell`, `RefCell`, `Mutex`):**
   * `core::cell::UnsafeCell@(T)` is the **single compiler-known interior-mutability primitive** (`!Copy`, `!Clone`, `!Sync`, `Send` iff `T: Send`, `interior` / `!Freeze` propagated structurally to suppress `readonly`/`noalias` borrow assumptions and forbid `.rodata` promotion).
   * `Cell@(T)`, `RefCell@(T)`, and `Mutex@(T)` are ordinary `std` inline `type` wrappers over `UnsafeCell@(T)` (zero heap allocation of their own; 1 heap allocation when wrapped inside `Box`/`Rc`/`Arc`). Exclusive access uses `with_mut(mut self, f: F)` where `F: FnOnce(mut T) -> R`; shared `self` accesses use scoped callbacks (`RefCell::borrow`, `RefCell::borrow_mut`, `Mutex::lock`, plus `Cell::get`/`set`/`replace`/`update`).

---

## 2. Ownership Rules, Lexical `Drop` & Parameter Modes

> **Core invariant:** Reads and last-use moves are silent; cloning (`.clone()`) and mutating free arguments (`mut`) are explicit; `Drop` runs deterministically at lexical scope exit.

Borrowing is a **parameter-passing mode** or a **`remote` non-escaping view** (`str`, `[T]`, `mut [T]`, or `remote` local structs; see §3), never an unconstrained returnable `'a` reference type. Because references cannot escape their defining scope or return from functions, lifetime parameters (`'a`) and anchor annotations do not exist in Beryl.

* **Lexical RAII `Drop`:** Live non-`Copy` bindings drop deterministically at the closing `}` of their enclosing lexical scope in **reverse declaration order**, skipping slots already invalidated by moves (verified by a post-typecheck CFG move-state / definite-initialization pass, using drop flags only where move state is path-dependent). Because values stay live until scope exit rather than dropping early at last use, raw pointers (`as_ptr`) and C handles extracted within a block remain valid for the scope unless explicitly moved or dropped earlier.

| Mode | Syntax | Caller Mechanics | Non-`Copy` (`Clone` / move-only) | `Copy` *(opt-in tier)* |
| --- | --- | --- | --- | --- |
| **Immutable borrow** *(default)* | `x: T`, `self`, `s: [T]`, `s: str` | Unmarked; hidden pointer for non-`Copy` aggregates | Strictly non-escaping read; callee must `.clone()` (if `T: Clone`) to retain/return | Register copy |
| **Mutable borrow** | `mut x: T`, `mut self`, `mut s: [T]` | `mut` at call site for free args (`foo(mut x)`); unmarked on `mut self` | Exclusive slot pointer; mutates in place (or CoW-clones if `boxed` and `strong != 1`) | Direct exclusive in-place mutation |
| **Owned move** | `move x: T`, `move self` | **Unmarked** at call sites and owned sinks | Invalidates source place; single-owner transfer; later reuse is a compile error (requires `.clone()` if `T: Clone`) | Bitwise copy (source stays usable) |

* **Places vs. temporaries:** A *place* is a variable, field path, deref, or indexed element (`x`, `x.field`, `*p`, `v[i]`); a *temporary* is a literal, constructor, or call result (`Vec::new()`, `s.len()`, `x.clone()`).
  * **No implicit `.clone()` on places:** Passing a place to an owned sink (`let b = x`, `let mut b = x`, `foo(x)`, `Query { stmt, conn }`, `return x`) moves `x` and invalidates it. Reusing `x` afterward is a compile error; if `T: Clone`, call `x.clone()` explicitly at the fork site.
  * **Non-place temporaries in `mut`:** Passing `mut` on a non-place temporary (e.g., `foo(mut a.clone())`) is a compile error.
  * **Auto-Deref & safe prefix `*`:** Types implementing CPS `Deref` / `DerefMut` (`Box`, `Rc`, `Arc`, etc.) auto-deref on `.field` / `.method()` access and concrete borrowed parameters (`foo(rc)`, `bar(mut bx)`), never on generic `T` or `move` parameters. Prefix `*x` desugars to `x.deref_read(...)` in read/borrow contexts (`match *x`, `(*rc).clone()`, or `let v = *x` only when `T: Copy`; non-`Copy` requires `(*x).clone()`) and `x.deref_mut(...)` in write/`mut` contexts (`*bx = val`, `foo(mut *bx)`, `match mut *bx`). Prefix `*x` on `Deref` types is safe; prefix `*ptr` on raw pointers (`*T` / `*mut T`) requires `unsafe { ... }`.
* **Explicit `match` ownership:**
  * `match expr` borrows places (read-only views) and moves temporaries.
  * `match mut expr` mutably borrows places (arms may mutate through `mut` bindings, CoW-cloning if `boxed` and `strong != 1`).
  * `match move expr` consumes the scrutinee (arms own their bindings; the scrutinee is invalidated afterward and rebind-legal inside arms).
  * Per-binding `mut` pattern modifiers override within an arm (`mut` binds mutably inside `match mut` / `match move`).
  * **Pattern/guard evaluation order:** The scrutinee evaluates once and stays live across all pattern checks and `if` guards (binding pattern variables by read-only borrow during guards so a failed guard never invalidates the scrutinee). Fallible mutable lookups (`map.try_modify(k, ...)`) use `if let!` in `with { ... }` rather than returning anchored places, so the `else` branch runs after the lookup call returns and `map` is already unlocked.

---

## 3. `remote` Views (`str`, `[T]`, `mut [T]`), CPS Projection Desugaring, & Evaluation Order

Container/smart-pointer projections lower mechanically to **CPS callbacks** over `Index`, `IndexMut`, `SliceRange`, `SliceRangeMut`, `Deref`, and `DerefMut`.

### Strings (`StaticString`, `str`, `String`) and Slices (`[T]`, `mut [T]`, `[T; N]`)

* **`StaticString`:** The type of static string literals (`"..."`), represented as a `{ ptr: *u8, len: usize }` view into `.rodata` (`Copy + Clone + Send + Sync`). Storable in structs, enums, and returns with zero heap allocation and zero RC, and coerces zero-copy to `str`.
* **`str`:** Non-escaping (`remote`) UTF-8 borrow view (`{ ptr: *u8, len: usize }`, `!Copy`, `!Clone`). Accepts `StaticString`, `String`, and `Arc@(String)` (via deref) in $O(1)$ with zero allocation and zero RC traffic; standard parameter type for read-only text APIs (`DbConn::open(path: str)`, `println(s: str)`). Cannot be returned from functions or stored in escaping types (`Vec`, `Box`, `Rc`, `Arc`, `move` closures).
* **`String`:** Owned, growable unique UTF-8 buffer (`{ ptr, len, cap }`, no RC header, `Clone` deep-copies, `Drop` frees). Use `Arc@(String)` for shared cross-thread strings and `Arc@(Mutex@(String))` or `Rc@(RefCell@(String))` when shared mutability is needed.
* **`[T]` / `mut [T]` (`remote` slice views):** Non-escaping `{ ptr, len }` slice borrow views (`!Copy`, `!Clone`), supporting parameter modes (`fn(xs: [T])`, `fn(mut xs: [T])`), `SliceRange`/`SliceRangeMut` callbacks, and block-local `remote` bindings. Like `str`, `[T]` and `mut [T]` cannot escape their defining scope or be returned from functions (use `with { let! s = v[a..b]; ... }`, `remote` local cursors, or `Arc@(Vec@(T))` when escaping ownership is required).
* **`remote` local structs (`remote type`):** User types carrying borrowed fields (`str`, `[T]`, `mut [T]`, or other `remote` fields) may be stored in local `let` bindings within a block and passed **downward** into calls and `Fn*` callbacks, freezing their origin container from creation until the view's last use in that scope. Returning a `remote` value from a function or storing it in a non-`remote` / heap type is a compile error; view-producing helpers use CPS continuations instead.
* **`[T; N]`:** Fixed-size inline array (`let mut x = [1, 2, 3];` has type `[i32; 3]`).

### CPS Projection Desugaring (`[]`, `[a..b]`, `*`) & Evaluation Order

* **Implicit desugaring rules:**
  * **Mutation / compound assignment:** `container[i] = new_val` lowers to `IndexMut::index_mut(mut container, i, fn(mut __slot) => { __slot = new_val; })`. Chained projections like `db[id].rows[i].score += 10` keep struct fields (`.rows`, `.score`) at static offsets and only expand `[]` into nested `index_mut` closures.
  * **Read-only access:** `let n = map[k].len()` lowers to `Index::index_read(map, k, fn(__v) => __v.len())`. Reading a non-`Copy` element out requires explicit `.clone()` (`let x = v[i].clone()`), preventing accidental moves out of containers.
  * **Range slicing (`v[a..b]`):** Lowers to `SliceRange::slice_read` / `SliceRangeMut::slice_mut`, validated uniformly by `core::ops::RangeBounds` (`resolve(len)` / `try_resolve(len)`). Nested `v[a..b][i]` checks `i` against the narrowed slice length.
  * **Inside `with { ... }`:** `let! mut v = map[k];` and `let! s = v[a..b];` splice the remainder of the `with` block into `index_mut` / `slice_read`.
* **Evaluation order (preventing aliasing conflicts like `dp[i] = dp[i - 1] + dp[i - 2]`):**
  1. **RHS & owned/`Copy`/`.clone()` arguments first:** All assignments (`lhs = rhs`, `lhs += rhs`, `lhs %= rhs`, etc.) evaluate `rhs` into a temporary before locking `lhs` `mut`. Method/function calls evaluate owned, `Copy`, or `.clone()` arguments before opening `mut` receiver/argument projections (`v[i].push(v.len())` works without two-phase borrow complexity).
  2. **Index expressions before locking `mut recv`:** Each `idx` in `recv[idx]` evaluates to `let __idx` before `mut recv` is passed to `index_mut` (allowing `dp[dp.len() - 1] = dp[0]`).
  3. **Non-`Copy` read-borrowed projections:** Arguments passed by immutable borrow (`foo(a[i], b[j])`) wrap outside via `index_read` (never copied into `let`); in `bar(mut a[i], b[j])`, read projections wrap outside `mut` projections (statically rejecting `bar(mut v[i], v[j])` on the same container).
  4. **Control-flow transparency outside `with`:** Compiler-synthesized `Index`/`IndexMut`/`SliceRange`/`Deref` closures reuse `__WithExit` lifting, so `?`, `return`, and `break` inside nested `db[id].rows[parse()?]` work outside explicit `with { ... }` blocks (zero overhead when no non-local exits occur).
* **No crossing `v2` suspension points:** Borrowed parameters, `remote` views, and CPS projection scopes cannot remain live across future `.await`/`yield` suspension points.

---

## 4. `with { ... }` Block Sugar & `for!` / `|>` Iteration Pipelines

* **Scoped callbacks (`RefCell`, `Mutex`, `split_at_mut`, `try_modify`):** `RefCell::borrow(self, f: F)`, `RefCell::borrow_mut(self, f: F)`, `Mutex::lock(self, f: F)` (generic over `F: FnOnce(...) -> R`), `Vec::split_at_mut`, and fallible lookups (`map.try_modify(mut self, k, f) -> Option@(R)`) accept single-shot `FnOnce` callbacks returning `R`.
* **Control-flow-transparent `with { ... }` & CPS matching (`let!`, `if let!`, `match!`):** To avoid callback nesting while preserving `return` / `?` / `break` / `continue` across locks and iterators (`Mutex::lock`, `RefCell::borrow`, `db.transaction`, `map.try_modify`, `for_each_row`), HIR desugars linearly into nested callbacks:
  * `let! mut? pat (: T)? = expr (else block)?;` (top level of `with { ... }` only) splices the remainder of the `with` block as the trailing closure argument of the RHS call or `Index`/`SliceRange`/`Deref` projection (keeping trailing `?` outside the call). With an optional diverging `else { ... }` block (via `core::ops::Try@(R)`), non-success returns (e.g., `None` / `Err`) run the `else` branch after the call unlocks.
  * `if let! mut? pat (: T)? = expr { ... } else { ... }` binds only the callback parameter on the LHS (never mixing outer variants with inner patterns) and dispatches the returned `Try@(R)` wrapper (`Option@(R)`, `Result@(R, E)`, or user `Try` types), running `else` after the call returns.
  * `match! expr { Variant => fn(pat) { ... }, ... }` handles failure payloads (e.g., `Err(e)`) and arbitrary custom multi-variant `Wrapper@(R)` enums (including single-variant matches with `_ => { ... }`): the unique arm whose RHS is a closure supplies the trailing callback argument to `expr`, while all other arms match on the returned wrapper after `expr` returns and unlocks. Regular non-CPS values use standard `if let pattern = expr { ... } else { ... }`.
* **`for!` & iteration-only `|>` pipelines (inside or outside `with`):**
  * `for! pat in expr_no_struct { ... }` lowers multi-shot Push sources (`for_each`, `for_each_mut`, `for_each_row`) and `PullIter`s (`0..n`, `vec.into_iter()`, `vec.indices()`, `zip(...)`) via the non-generic 1-byte `LoopCtrl` (`| Continue | Break`) and a caller stack slot `let mut __exit: Option@(__LoopBreak) = None;` (no generic per-iterator control-flow wrapper monomorphization bloat).
  * `|>` is an iteration-only pipeline operator (not for general function piping; `.method()` handles normal chaining) usable both inside `for!` and in standalone expressions ending in a terminal consumer (`fold`, `collect`, `find`, `any`, `all`, `count`, also supporting `?`/`return` via `__exit`). Built-in and user `PushStep*` steps compose via `FnMut` callbacks returning `LoopCtrl`; `enumerate()` passes `(val, idx: usize)` as a 2-parameter callback `(T, usize)` / `(mut T, usize)` / `(move T, usize)`.
  * **Jump rules & ambiguity guard:**
    * `return` exits the enclosing function (unwinding `for!` and `let!` brackets).
    * Unlabeled `break` / `continue` targets the **nearest enclosing loop** (`for!`, `while`, or `loop`), unwinding any intervening `let!` / `with` brackets.
    * `break!` / `continue!` is a 2-layer shorthand **only valid directly inside a `for!`**, targeting the **immediately enclosing loop outside that `for!`** (whether or not a `with` sits in between). The compiler rejects `break!` / `continue!` and requires `'lbl:` when `for!` is nested inside `for!`, when nested `with` blocks have an intervening loop, when a `while`/`loop` sits inside `for!`, or outside `for!`.
    * Optional `'lbl:` labels (`while`, `loop`, `for!`, `with { ... }`, `{ ... }`) support `break 'lbl expr?` / `continue 'lbl` across arbitrary nesting via `__LoopBreak` / `__WithExit` LIFO forwarding (`continue 'lbl` rejected on non-loop blocks; labels cannot cross ordinary `fn(...)` / `move` closures).
    * When no non-local exits occur, HIR emits plain nested callbacks with zero `__WithExit` / `__exit` overhead.

---

## 5. Closure Capture & `Fn` / `FnMut` / `FnOnce` Semantics

Closures produce unnameable anonymous structs holding their captures and implement the three standard call traits mapped directly onto Beryl's receiver parameter modes:

* **`FnOnce@(Args)`** (`fn call_once(move self, args: Args) -> Output`) — single-shot; consumes the closure environment and may move captured affine bindings.
* **`FnMut@(Args): FnOnce@(Args)`** (`fn call_mut(mut self, args: Args) -> Output`) — multi-shot; mutably borrows captured bindings (`mut`).
* **`Fn@(Args): FnMut@(Args)`** (`fn call(self, args: Args) -> Output`) — multi-shot; read-only borrow of captures (`self`).

* **Borrowing closures (`fn(...) => ...`, non-escaping / `remote`):**
  * Capture outer stack places by read-only or `mut` borrow (or move if consumed inside a single-shot `FnOnce` body, inferred tightest trait `Fn ⊑ FnMut ⊑ FnOnce`).
  * Treated as `remote`: may live in block-local variables and pass downward into generic `F: Fn*` or borrowed `dyn Fn*` parameters (monomorphizing to direct zero-allocation calls), but cannot be returned or stored in escaping structs or `move` closures.
* **Owning closures (`move fn(...) => ...`, 1st-class):**
  * Move non-`Copy` captures into the closure struct (`Copy` captures copy; reusing a moved non-`Copy` variable afterward is a compile error).
  * **Explicit `capture_list`:** `[clone x]` explicitly clones `x` (`T: Clone`); `[clone ..]` clones any `Clone` capture still live after the closure (dead/`!Clone` vars still move); `[move z]` explicitly asserts moving `z`; `[name = expr]` binds a custom capture expression.
  * **Auto-traits from captures:** Structural `Copy`, `Clone`, `Drop`, `Send`, and `Sync` derive automatically from the captured fields (e.g., a `move` closure capturing an affine `OwnedStmt` is `!Clone` and drops `OwnedStmt` if never called; one capturing only `i32` is `Copy + Clone + Send + Sync`; one capturing `Rc` is `!Send + !Sync`).
* **Captureless function pointers (`fn(A) -> B`):** A closure capturing nothing coerces to a 1-word code pointer `fn(A) -> B` (`Copy + Clone + Send + Sync`, implementing `Fn + FnMut + FnOnce`).
* **Dynamic / stored closures:** Compose directly using `Box@(dyn FnOnce(...))`, `Box@(dyn FnMut(...))`, `Rc@(dyn Fn(...))`, `Arc@(dyn Fn(...))`, or non-escaping borrowed `dyn Fn(...)` / `mut dyn FnMut(...)` parameters.
