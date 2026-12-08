# Work Item: Linearity, `Leak`, Higher RAII & Destructuring `Drop` (`v0.3`)

> **Status:** Active — staging design & decision log, **not canonical spec**
> **Started:** 2026-12-20
> **Scope:** `Leak` auto-trait, `Retain` compiler-closed marker (strong-`Rc` cycle safety), redefining `Drop` as implicit droppability with a default destructuring implementation, `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop` lattice, structural propagation (Option B), `linear type` declarations, `move ~self` + `discard self` teardown, `core`/`std` bounds (`Rc`, `Weak`, `Channel`, `Vec`, `Cell`, `mem::leak`/`mem::forget`), and interaction with CPS (`~>`, `with { ... }`, `once fn`), `shared-semantics`, `abi`, and `v2` `async`/`gen`.
> **Rule:** Decisions here are provisional until the exit criteria in §8 are met. Do **not** edit `docs/*.md`, `examples/*`, or retire `SOUNDNESS.md` entries until then. Once settled and folded into `docs/`, delete or archive this file.

---

## 1. Why This Work Item Exists

Rust's purely affine type system (`Drop` may be skipped safely via `Rc` cycles or `mem::forget`, and every owned value has an implicit scope-exit drop) interacts poorly with `async` cancellation and inherently linear resources (transactions, scoped guards, join handles, protocol finalizers, fallible async teardown).

Beryl already carries significant innovation complexity in its CPS MVS model (`work-item-cps-ergonomics.md`) and shared value domain (`work-item-shared-semantics.md`). The goal here is a **minimal, future-proof linear layer** that prevents pre-1.0-style Leakpocalypse and enables Higher RAII without turning Beryl into a research effect/substructural language (no linear arrow calculus, no `?Leak`/`?Drop` bound noise, no runtime tracking):

1. **Leak safety (`Leak` & `Retain`):** Prevent safe code from silently skipping teardown of `!Leak` values via strong `Rc` + interior-mutability cycles, `Channel` loops/abandonment, or `mem::leak`, while still allowing acyclic `!Leak + Drop` sharing (`Rc@(DbConnInner)`, `atomic Rc@(Mutex@(DbConnInner))`, `Weak` parent backpointers).
2. **Higher RAII (`!Drop`):** Allow resources with no safe synchronous fallback destructor to require explicit consuming teardown on every control-flow path (including across `v2` `async fn` cancellation).
3. **Eliminate `unsafe { mem::forget(self) }` from fallible `close`:** Replace `mut self` + `mem::forget(self)` with `move ~self` + `discard self`, cleanly closing `SOUNDNESS.md` **`M-15`**.
4. **Stay low-friction in Beryl:** Because unmarked `x: T` parameters in Beryl are **non-escaping borrows** (not moves), defaulting generic `T` to assume neither `Leak` nor `Drop` costs far less annotation ceremony than it would in Rust.

---

## 2. Locked Decisions

### L-01 — Trait Lattice: `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop`

Extend the hierarchy in `work-item-shared-semantics.md` §2 to a single linear chain:

| Trait | Compiler-Closed / Auto | Meaning | Allows Silent Drop at `}`? | Allows `Rc`/`Weak`? | Allows Safe Leak (`Channel`, `mem::leak`)? |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **`Copy`** | Yes | Bitwise `memcpy`, no `Drop` glue | Yes (no-op) | Yes | Yes |
| **`Share`** | Yes | $O(1)$ infallible handle/shallow `dup`, `pure_drop` only | Yes | Yes | Yes |
| **`Freeze`** | Yes | `!interior` ∧ `pure_drop` (statically acyclic) | Yes | Yes | Yes |
| **`Leak`** | Auto (`#[auto]`) | Safe to never execute teardown (no Leakpocalypse hazard) | Yes | Yes | Yes |
| **`Retain`** | Yes (closed) | `Drop ∧ (Leak ∨ !has_mut_nonleak_rc)` — safe in `Rc`/`Weak` without strong-`Rc` `!Leak` cycles | Yes | Yes | Only if `Leak` |
| **`Drop`** | Auto / Default | **Implicitly droppable** (Rust's `Destruct` concept, *not* "has manual `impl Drop`") | Yes | Only if `Retain` | Only if `Leak` |
| **`!Leak + !Drop`** | — | Pure Higher-RAII / linear obligation | **No** | **No** | **No** |

* **`Drop` redefinition:** `Drop` now means *"implicitly droppable"* (has either the compiler-generated default destructuring `Drop` or a manual `impl Drop`). Primitives, `Copy` types, `extern type` handles marked `Copy`, tuples, and ordinary structs/enums whose fields are all `Drop` automatically implement `Drop` with the default body.
* **`Retain` definition:** Two internal structural booleans computed by a small fixed-point pass over type SCCs (no user-facing `||` syntax, no manual `impl Retain`):
  1. **`has_nonleak_rc(T)`:** `true` iff `T` transitively contains `PhantomRc@(U)` where `U: !Leak` or whose immediately enclosing nominal type originates `!Leak` (e.g., `linear type MyRc@(U)`), or an unbounded `dyn Trait` when `!Leak`. **`std::rc::Rc@(U)`** simply embeds `PhantomRc@(U)` (no special `Rc` name hook needed). **`Weak` does *not* trigger `has_nonleak_rc`** because `Weak` breaks strong cycles (`T` drops synchronously when `strong == 0`).
  2. **`has_mut_nonleak_rc(T)`:** `true` iff `T` transitively contains an `UnsafeCell@(U)` whose payload `U` satisfies `has_nonleak_rc(U) == true`.
  3. **`Retain := Drop ∧ (Leak ∨ !has_mut_nonleak_rc)`** — keeps `Leak ⊆ Retain ⊆ Drop` linear with zero diamond.
* **`#[derive(Copy)]` compatibility:** Narrow the existing restriction in `docs/types-and-resources.md` §3 from *"types implementing `Drop`"* to *"types with a **manual** (non-default) `impl Drop`"*. `Copy` types satisfy `T: Drop` via a no-op default impl.
* **Lookup exclusion preserved (`M-15`):** `Drop` remains compiler-known and excluded from method/path lookup so `x.drop()` and `Drop::drop(x)` are always compile errors.
* **Pure value domain untouched:** Because `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop`, all `Share` and `Freeze` types (`boxed`, `shared`, `Frozen`, `SharedString`, `SharedVec`) are automatically `Leak + Retain + Drop`; `!Leak` / `!Drop` types cannot enter the pure value domain.
* **Existing `Rc@(DbConnInner)` preserved (even if `linear`):** Ordinary `type`s (like `DbConnInner` in `examples/sample-sqlite.brl`) default structurally to `Leak + Retain + Drop`; even if `DbConnInner` is marked `linear type` with `impl Drop`, `Rc@(DbConnInner)`, `Rc@(Cell@(DbConnInner))`, and `atomic Rc@(Mutex@(DbConnInner))` all satisfy `Retain` because they hold no mutable `!Leak` `Rc`.

### L-02 — Unconstrained Generic `T` Default (Zero `?Leak` / `?Drop` Syntax)

* Bare generic `T` makes **no assumption** about `Leak` or `Drop` (semantically Rust's `?Leak + ?Drop`, **without** introducing `?` bound syntax).
* Generic bodies accept `Leak`, `!Leak + Retain`, `!Leak + Drop`, and `!Leak + !Drop` instantiations, and are forbidden from leaking, refcounting, or implicitly dropping `T` unless explicitly bounded:
  * Borrowing parameters (`fn inspect@(T)(x: T)`), moving onward (`fn id@(T)(move x: T) -> T`), returning, `mem::replace`, `mem::swap`, `Vec::push`/`pop`, and `Cell::replace` require **no** `Leak`/`Retain`/`Drop` bound.
  * Operations that can leak (`Channel`, `mem::leak`, `thread::spawn_detached`) require `T: Leak`.
  * Reference-counting handles (`Rc`, `Weak`, user `Rc` wrappers) require `T: Retain`.
  * Operations that can implicitly drop require `T: Drop`.
* **Concrete types** default structurally to `Leak` and `Drop` (with the default destructuring `Drop` body) unless declared `linear type` or containing a `!Leak` / `!Drop` field.

### L-03 — Structural Propagation (Option B) & `pub type` `!Drop` Lint

* **Regular `type`s propagate `!Leak` and `!Drop` structurally** (matching `!Send`, `!Sync`, `!Copy`, `!Share`, and `interior`):
  * `type Pair { pub a: LinearA, pub b: LinearB }`, tuples, `Option@(Linear)`, `Result@(Linear, E)`, `Box@(Linear)`, `Vec@(Linear)`, `Map@(K, Linear)`, `Slab@(Linear)`, `Cell@(Linear)`, `MutBox@(Linear)`, and `Mutex@(Linear)` automatically become `!Leak` (and `!Drop` unless they provide a manual `impl Drop`).
  * `move` closures derive `Leak` and `Drop` structurally from their owned captures (a `move` closure capturing a `!Drop` value is itself `!Drop` and `!Leak`).
  * **External destructuring on regular `type`s:** Allowed for visible fields whenever no manual `impl Drop` exists (`let Pair { a, b } = p;` works because the linearity still lives on `a` and `b`).
  * **Discharging `!Drop` in a wrapper:** A regular `type Outer { tx: LinearTx }` implementing manual `Drop` to consume `tx` becomes **`!Leak + Drop`** (and `Retain` iff `!has_mut_nonleak_rc(Outer)` — still `!Leak`, so `Channel` / `mem::leak` / `spawn_detached` still reject it because they could skip running `Drop` altogether).
* **SemVer guardrail (lint, not hard error):** Warn when a `pub` non-generic `type` (not declared `linear type`) silently becomes `!Drop` because of a field, suggesting either declaring `pub linear type` (if Higher-RAII is intended) or discharging the field in `impl Drop`.

### L-04 — `linear type` Declarations

* `linear type` is a contextual LL(2) `type_mod` modifier (alongside `boxed`, `shared`, `view`), mutually exclusive with `boxed`, `shared`, `view`, and `#[derive(Copy)]`.
* A `linear type` **originates** `!Leak` (even if all its fields are `Leak` / `Copy` and even if instantiated with `T: Leak`).
* **Two valid forms under one keyword:**
  1. **`linear type` *without* manual `impl Drop`** → **`!Leak + !Drop`** (true Higher-RAII: cannot drop at `}`, cannot enter `Rc`/`Weak`/`Channel`/`Vec::clear`/`Cell::set`, must be explicitly consumed on every path).
  2. **`linear type` *with* manual `impl Drop`** → **`!Leak + Drop`** (droppable at `}`, allowed in `Vec::clear`/`Cell::set`/`discard self`, barred from `Channel`/`mem::leak`/`spawn_detached`; allowed in `Rc`/`Weak` iff `Retain`, i.e., no `UnsafeCell` holding a strong `!Leak` `Rc`).
* **External destructuring forbidden:** Even when all fields are `pub` and no manual `impl Drop` exists (e.g., `linear type MustAck { pub id: u64 }`), destructuring outside the defining module is a compile error. Only the defining module's `move ~self` methods and `impl Drop` may unpack or `discard` it.

### L-05 — `move ~self` Receiver & `discard self` Operator

* **`Drop::drop` signature:** `impl Drop` uses `fn drop(move ~self)` **universally** across all non-`Copy` types with manual `impl Drop` (not only `linear type` — see `L-12`).
* **Semantics of `move ~self`:**
  * Takes ownership of `self` with the **automatic fallback `Drop::drop` suppressed** on `self`, granting permission to move out fields of `self` and run `discard self`.
  * **Exit-path obligation (definite consumption):** On every exit path of a `move ~self` method, `self` must be **either** explicitly `discard self`'d **or** fully moved out (e.g., returned in `Err((self, err))` for retryable `try_close`, or delegated to another `move ~self` method). Falling off the end or exiting early while `self` is still un-discarded is a compile error.
  * **`?` before `discard self`:** Intentionally rejected because `?` is an early `return` while `self` is live. Once `discard self` executes (or `self` is moved out), `?` works normally.
  * **Borrowing before `discard self`:** Calling `self`/`mut self` helpers or copying `Copy` fields before `discard self` works normally under standard borrow-end rules.
* **Semantics of `discard self`:**
  * Language construct (not a normal function, because it must accept a **partially moved** `self` place).
  * Runs the **raw structural field drop glue** on all still-initialized fields (and active `enum` variant payload) in **declaration order**, matching `docs/types-and-resources.md` §4.
  * Compile error if any potentially un-moved field on any CFG path reaching `discard self` is `!Drop`.
  * Marks `self` and all its fields as moved in CFG move-state — statically forbidding double `discard` and use-after-`discard`.
  * Reuses Beryl's existing CFG move-state / drop-flag pass (zero new runtime mechanism).

### L-06 — Encapsulation & Recursion Bans on `move ~self` and `Drop::drop`

1. **Defining module only:** `move ~self` is allowed only in inherent `impl` blocks in the defining module of the type, plus `impl Drop` for that type.
2. **Forbidden in traits:** Trait declarations may not declare `move ~self` methods (traits use `move self` and delegate to inherent `move ~self` methods if needed).
3. **Forbidden in closures:** `~self` cannot be captured into a closure (a closure cannot carry the raw skip-`Drop` obligation across a potentially uncalled drop).
4. **No `move` sinks on `self` inside `Drop::drop` (compile error):** Inside `Drop::drop(move ~self)`, `self` may **not** be passed to any ordinary `move self` method or any free function taking `move x: Self` (nor returned), preventing infinite `Drop::drop` recursion.
   * Calling a `move self` method on a **field** (`self.conn.close()`) **is** allowed.
   * Calling another `move ~self` method on `Self` (`self.close()`) **is** allowed — and to prevent indirect recursion (`Drop::drop` → `close(move ~self)` → `helper(move self)`), `move ~self` methods on a type with manual `impl Drop` obey the same ban on passing `self` into ordinary `move` sinks of type `Self`.

### L-07 — `core` / `std` Leak, Retain & Drop Bounds

* **Custom RC marker (`core::marker::PhantomRc@(T)`):**
  * 0-byte ZST, `Copy + Clone`, mirroring `PhantomData@(T)` for `Leak`, `Drop`, `Send`, `Sync`, and `interior`, except **`!Share` and `!Freeze`** (RC handles stay outside the pure value domain).
  * Sets `has_nonleak_rc = true` on its enclosing type iff `T: !Leak` or the immediately enclosing nominal type originates `!Leak` (keeping `State { cache: Rc@(String), conn: DbConnInner }` free of `has_nonleak_rc` because `Rc@(String)` itself is `Leak`).
  * `std::rc::Rc@(T)` embeds `PhantomRc@(T)`; `Weak@(T)` stays on `PhantomData@(T)`. Custom `unsafe` RC types write `T: Retain` and embed `PhantomRc@(T)` to participate in the exact same cycle checks.
* **Reference counting (require `T: Retain`):**
  * **`Rc@(T: Retain)`** (and therefore `atomic Rc@(T: Retain)` in `work-item-shared-semantics.md`):
    * Structurally `Leak` iff `T: Leak`, `Drop` always, `!interior` always.
    * Permits acyclic `!Leak + Drop` sharing—including `Rc@(DbConnInner)`, `Rc@(Cell@(DbConnInner))`, `atomic Rc@(Mutex@(DbConnInner))`, and `atomic Rc@(Mutex@(State { cache: Rc@(String), conn: DbConnInner }))` (since `Rc@(String)` is `Leak`)—while rejecting cycles such as `Rc@(Cell@(Option@(Rc@(DbConnInner))))` and `atomic Rc@(Mutex@(Option@(atomic Rc@(DbConnInner))))` because `Cell`/`Mutex` wraps a strong `!Leak` `Rc`.
    * `Rc::new_cyclic` (if ever added) conservatively requires `T: Leak` to avoid leaked control-block shells.
  * **`Weak@(T: Retain)`** (and `atomic Weak@(T: Retain)`):
    * **`Weak@(T)` itself is `Leak`** (dropping or leaking a `Weak` only risks the empty 2-word `{ strong: 0, weak > 0 }` shell; `T` still drops synchronously at `strong == 0`), and `Weak` does **not** trigger `has_nonleak_rc`—so parent-backpointer trees like `Node { parent: Weak@(Node), conn: DbConnInner }` inside `Cell`/`Mutex` stay `Retain`.
    * `Weak::upgrade` still returns `Option@(Rc@(T))`, which is `!Leak` when `T: !Leak`.
* **Leak / abandonment sinks (require `T: Leak`):**
  * `Channel@(T: Leak)` — channel graphs easily form cycles and senders/receivers can be abandoned.
  * **`pub fn core::mem::leak@(T: Leak)(move x: T)`** *(safe)* — intentionally leaks a value certified `Leak`, statically rejecting `!Leak` / `!Drop` (matches what `Rc` cycles and `Channel` loops can already do).
  * **`pub unsafe fn core::mem::forget@(T)(move x: T)`** *(unsafe, unbounded `T`)* — low-level drop suppression for bitwise ownership transfers (`memcpy` / `transmute` / C handoff), custom raw containers, or intentional process-lifetime immortalization where the caller proves no `!Leak` invariant is violated. Ordinary `close(move ~self)` methods still use `discard self` instead.
* **Containers (structurally propagate `!Leak` / `!Drop`, conditional `impl Drop`):**
  * `Option@(T)`, `Result@(T, E)`, `Box@(T)`, `Vec@(T)`, `Map@(K, V)`, `Slab@(T)`, `Cell@(T)`, `MutBox@(T)`, and `Mutex@(T)` accept any `T` (including `!Leak + !Drop`).
  * `impl@(T: Drop) Drop for ...` is conditional on element/payload `T: Drop` (and `K: Drop, V: Drop` for `Map`).
  * **Destructive ops require `T: Drop`:** `Vec::clear`, `Vec::truncate`, `Cell::set`, overwriting assignment `slot = new_val`, `_ = expr`, and implicit scope-exit drop.
  * **Non-destructive / draining ops work for all `T`:** `Vec::push`, `Vec::pop`, `Vec::consume`, `Box::into_inner`, `Cell::replace`, `Cell::into_inner`, `mem::replace`, `mem::swap`, and `Map::insert` (returns old `Option@(V)`).
  * `Vec::consume(move ~self, mut f: mut fn(move T))` drains all elements into `f`, frees the raw allocation, and executes `discard self` (succeeds for `T: !Drop` because `Vec`'s raw `ptr` is `Copy`).

### L-08 — `v1` `panic` & `v2` `async fn` / `gen fn` Contract

* **`v1` `panic`:** Process abort terminates the process without unwinding (`OPEN_QUESTIONS.md` #9), trivially preserving `!Leak` / `!Drop` in `v1`.
* **`v2` `async fn` / `gen fn`:** The compiler-generated stackless state machine (`OPEN_QUESTIONS.md` #15) derives `Leak` and `Drop` structurally from values live across `.await` / `yield`. Holding a `!Drop` resource across a suspension point makes the resulting `Future` / generator itself `!Leak + !Drop`, statically preventing silent cancellation (e.g., via `select!` or timeout drop) without an explicit consuming `cancel(move self)` / completion call.

### L-09 — CFG Definite-Consumption Check

* Extend Beryl's post-typecheck CFG move-state pass with the dual of definite-initialization: every `!Drop` live binding (and every `self` inside a `move ~self` method) must be moved out or `discard`ed on **every** exiting edge, including implicit returns, `?` desugaring, `break`, `continue`, `break!`, `continue!`, and `with` `__WithExit` lifting.

### L-10 — `thread::spawn`, Linear `JoinHandle@(R)` & `thread::spawn_detached` *(Resolved `O-L1`)*

* **`thread::spawn@(R: Send, F)(move f: F) -> JoinHandle@(R)`** (`where F: once fn() -> R + Send`, **no `Leak` bound** on `F` or `R`):
  * `JoinHandle@(R)` is a **`linear type`** without manual `impl Drop` (`!Leak + !Drop`), exposing `fn join(move ~self) -> R` and **no `.detach()`** method.
  * Callers must explicitly `.join()` (and `Vec@(JoinHandle@(R))` drains via `Vec::consume`), avoiding both silent detach leaks and C++ `std::jthread`-style silent blocking inside `Drop` (also future-proof for `v2` `async`).
  * No phantom `F` parameter is needed on `JoinHandle@(R)` because detaching is never performed through a handle whose closure type was already erased.
* **`thread::spawn_detached@(F)(move f: F)`** (`where F: once fn() -> () + Send + Leak`):
  * Fire-and-forget spawning returns no `JoinHandle`; `F: Leak` prevents abandoning outer `!Leak` captures. Creating and closing `!Leak` resources *inside* `f`'s body remains valid because `f` itself captures no `!Leak` values.
  * Process-aborting `panic` in `v1` ensures a spawned thread cannot silently unwind away a `!Leak` value.

### L-11 — `!Drop` Container APIs & `try_drop_empty` *(Resolved `O-L2`)*

* **`Vec@(T)`:**
  * All `T`: `new`, `with_capacity`, `len`, `is_empty`, `push`, `pop`, `remove`, `swap_remove`, `consume(move ~self, mut f: mut fn(move T))`, **`try_drop_empty(move ~self) -> Result@((), Self)`** (zero-panic teardown after manual `pop` loops; `v.try_drop_empty().unwrap()` works in `v1` because aborting `panic` handles `!Drop` `Err(Self)`).
  * `T: Drop` only (`impl@(T: Drop) Vec@(T)`): `Drop`, `clear`, `truncate`, `retain`, `into_iter` (`into_iter` requires `T: Drop` because `for!` can `break` early and drop the iterator). Overwriting `v[i] = val` also requires `T: Drop`.
* **`Box@(T)`:** `into_inner(move ~self) -> T` for all `T`; `Drop` for `T: Drop`. No `consume` / `try_drop_empty` needed.
* **`Option@(T)` / `Result@(T, E)`:** `match move`, `unwrap`/`expect` (`v1` abort), `unwrap_or_else`, `map` work for all `T`/`E`; default `Drop` and `unwrap_or` require `Drop` on discarded types.
* **`Map@(K, V)`:**
  * All `K, V`: `new`, `len`, `is_empty`, `Index`/`IndexMut`, **`insert_entry(mut self, move k: K, move v: V) -> Option@((K, V))`** (returns the unused/replaced `k` and old `v`), **`remove_entry(mut self, k: K) -> Option@((K, V))`**, `consume(move ~self, mut f: mut fn(move K, move V))`, `try_drop_empty(move ~self) -> Result@((), Self)`.
  * `K: Drop` (any `V`): `insert(mut self, move k: K, move v: V) -> Option@(V)`, `remove(mut self, k: K) -> Option@(V)`.
  * `K: Drop, V: Drop`: `Drop`, `clear`.
* **`Slab@(T)`:** `SlabKey` is `Copy`; `insert`, `remove -> Option@(T)`, `consume(move ~self, mut f: mut fn(SlabKey, move T))`, `try_drop_empty(move ~self) -> Result@((), Self)` for all `T`; `Drop` and `clear` for `T: Drop`.
* **`Cell@(T)`:** `replace -> T`, `into_inner -> T`, and `take -> T where T: Default` (**no `T: Drop`** required) for all `T`; `Drop` and `set` for `T: Drop`; `get`/`update` for `T: Share`.
* **`MutBox@(T)` / `Mutex@(T)`:** `new`, `into_inner -> T`, `with_mut`, `Mutex::lock` for all `T`; `Drop` for `T: Drop`.

### L-12 — Universal `move ~self` & `~` Syntax Reuse *(Resolved `O-L3`, `O-L5`)*

* **Universal `move ~self` + `discard self` (`O-L3`):** `fn drop(move ~self)` and inherent `move ~self` + `discard self` apply uniformly to **all** non-`Copy` types with manual `impl Drop` (including ordinary `type`s like `BufferedFile`, `Box`, `Vec`, `Map`, and `Slab`, not only `linear type`). This eliminates `unsafe { mem::forget(self) }` from safe-wrapper `close` methods and keeps one uniform `Drop` signature across the entire language. `Copy`, `extern type`, `boxed type`, `shared type`, and `view type` continue to forbid manual `impl Drop`.
  * Inside a `move ~self` body, `unsafe { mem::forget(self) }` (unbounded `T`, see `L-07`) still counts as moving `self` out (skipping both `Drop::drop` and field drops); `discard self` is the safe path that drops remaining fields.
* **`~` visual reuse accepted (`O-L5`):** Keep `~` for both `~>` (CPS continuation return arrow in `work-item-cps-ergonomics.md`) and `move ~self` (raw destructor receiver, echoing C++ `~Class()`). They occupy disjoint syntactic positions (return slot vs. parameter slot) with zero parser ambiguity.

### L-13 — No Separate `linear fn`; `once fn` vs. `once fn + Drop` *(Resolved `O-L4`)*

* **Keep Beryl's 3-tier callable hierarchy (`fn ⊑ mut fn ⊑ once fn`):** Do **not** add a 4th `linear fn` tier. Because generic `F` assumes neither `Leak` nor `Drop` (`L-02`) and closures derive `Leak`/`Drop` structurally from owned captures (`L-03`), `Drop` already separates linear vs. affine callables:
  * **`once fn` (no `Drop` bound) = exact-once:** Functions that unconditionally invoke `f` (`Mutex::lock`, `RefCell::borrow`, `Index`, `SliceRange`, `Deref`, `CString::with_cstr`, and plain `~>`) consume `f` via `call_once(move self, ...)` without requiring `F: Drop`, so they automatically accept closures that move-capture `!Leak + !Drop` values.
  * **`once fn + Drop` = affine (0 or 1 calls):** Fallible/skipping CPS APIs (`try_modify`, `Option::and_then`, `Result::map`, wrapped `Option@(~> ...)` / `Result@(~> ...)`) must add `+ Drop` on their callback generic because the skip path drops `f`. Closures that move-capture `!Drop` values are rejected automatically, while closures that only *borrow* `!Drop` values remain `Drop` and keep working.
* **Cross-reference:** Added a note to `work-item-cps-ergonomics.md` (`O-02` / `O-04`) to align wrapped `~>` desugaring with `+ Drop` during the focused CPS pass.

### L-14 — `discard` as `KW_CONTEXT` (`discard self` Only) *(Resolved `O-L6`)*

* Keep `"discard"` in **`KW_CONTEXT`** (not `KW_HARD`) so `discard` stays legal as an identifier (variables, fields, functions).
* Strictly limited to **`discard self`** in expression/statement position (no arbitrary `discard expr`).
* **Parser guarantee:** Strictly **LL(2)** — because `"self"` is a `KW_HARD` primary expression, `IDENT "self"` can never be a valid adjacent sequence in any Beryl expression or statement, so peeking `"self"` after IDENT `"discard"` is unambiguous.

---

## 3. Open Decisions (To Settle Before Spec Fold)

### ~~O-L1 — `thread::spawn` & `JoinHandle@(R)` policy~~ *(Resolved — see `L-10`: `linear` `JoinHandle@(R)` with no `.detach()`, plus `thread::spawn_detached` requiring `F: Leak`)*

### ~~O-L2 — Exact `!Drop` APIs for `Box`, `Vec`, `Map`, `Slab`, `Option`, `Result`, `Cell`~~ *(Resolved — see `L-11`: `try_drop_empty`, `insert`/`remove` behind `K: Drop`, `insert_entry`/`remove_entry` unbounded, `Vec::into_iter` behind `T: Drop`, `Cell::take` needs only `T: Default`)*

### ~~O-L3 — Should `move ~self` + `discard self` be universal on all manual-`Drop` types?~~ *(Resolved — see `L-12`: universal on all manual-`Drop` types, one uniform `Drop` signature)*

### ~~O-L4 — CPS Interaction: `once fn` (affine) vs. `!Drop` captures~~ *(Resolved — see `L-13`: no separate `linear fn`; `once fn` without `Drop` is exact-once, `once fn + Drop` is affine; note added to `work-item-cps-ergonomics.md`)*

### ~~O-L5 — `~` visual overlap (`~>` vs. `move ~self`)~~ *(Resolved — see `L-12`: accepted; `move ~self` echoes C++ `~Class()`, `~>` is always an arrow)*

### ~~O-L6 — `discard` keyword status~~ *(Resolved — see `L-14`: `KW_CONTEXT`, LL(2) gated on `"discard" "self"`, strictly `self` only)*

### ~~O-L7 — `v2` task panic & `Drop::drop` order on `discard self`~~ *(Deferred — `v1` uses full process abort per `OPEN_QUESTIONS.md` #9, preserving `!Leak`/`!Drop` trivially with zero soundness gap; `enum` partial-move `discard self` uses standard CFG discriminant + live-field drop elaboration in Phase 2)*

---

## 4. Grammar Patches (`docs/syntax-and-grammar.md` candidate batch)

Strictly context-free LL(1)/LL(2); no symbol-table lookups:

```ebnf
(* Coordinate with work-item-shared-semantics.md §4 and work-item-cps-ergonomics.md *)
KW_CONTEXT  += "linear" | "discard" ;
KW_RESERVED += "defer" | "errdefer" ; (* post-v1 / v2 Higher-RAII & async teardown; see OPEN_QUESTIONS.md #15 *)

type_mod   = "linear" | "view" | "shared" | "boxed" ( "(" family_lit ")" )? ;

(* `param` adds optional "~" before "self"; semantically restricted to `move ~self` *)
param      = param_mode? "~"? "self"
           | param_mode? IDENT ":" type ;

(* Inside primary_expr / stmt (LL(2): IDENT `"discard"` followed by KW_HARD `"self"`; semantically restricted to `move ~self` bodies) *)
discard_expr = "discard" "self" ;
```

Parser notes:

1. `"linear"` before `"type"` is LL(2), identical to `"view"` / `"shared"`.
2. `"move" "~" "self"` is LL(1) after `"move"`. `"~"` is already in `SINGLE_CHAR_OPS` (`docs/syntax-and-grammar.md` line 94) and never competes with `"~>"` (return position vs. parameter position).
3. `"discard"` `"self"` is strictly LL(2) (`"discard"` stays in `KW_CONTEXT`; `"self"` is `KW_HARD` and cannot legally follow an identifier in any expression/statement).
4. `"defer"` and `"errdefer"` are reserved in `KW_RESERVED` now (pre-Phase 1) so future `v2` `defer`/`errdefer` (`{ ... }` or statement form) stays strictly LL(1) without competing against struct-literal `ident { ... }`.

---

## 5. Compiler & Metadata Notes

* **CFG move-state & drop elaboration:**
  * Track `!Drop` obligations alongside existing definite-initialization states; reject any exiting edge with a live `!Drop` value or un-discarded `~self`.
  * `discard self` lowers to the existing per-field / per-variant conditional drop glue (over remaining initialized fields in declaration order) and transitions `self` + all fields to moved state.
* **`.bmeta` serialization (feed into `work-item-abi.md` `O-11`):**
  * Serialize effective `Leak`, `Retain`, `Drop`, `has_nonleak_rc`, `has_mut_nonleak_rc`, and `is_linear` (whether external destructuring is forbidden) so downstream packages enforce bounds without reading private fields.
* **Diagnostics:**
  * Clear targeted error when `?` fails inside `move ~self` before `discard self` (*"`self` has not been discarded or moved out before `?`; consume or `discard self` before returning early"*).
  * Targeted lint when a `pub` non-generic `type` (not declared `linear type`) silently becomes `!Drop` due to a field (`L-03`).
  * Targeted error for passing `self` into a `move` sink of type `Self` inside `Drop::drop` or `move ~self` on a manual-`Drop` type (`L-06`).
* **Runtime cost:** Zero runtime overhead for `Leak`, `Retain`, `Drop`, `linear type`, `move ~self`, or `discard self`.

---

## 6. Spec Impact Map (When Folded In)

| Target | Planned Change | Status Now |
| :--- | :--- | :--- |
| `docs/syntax-and-grammar.md` | Merge §4: `linear` in `type_mod`, `move ~self` in `param`, `discard self`, `KW_RESERVED += "defer" \| "errdefer"` | Not edited |
| `docs/types-and-resources.md` | §2/§3: `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop`, `Retain` fixed-point rule (`has_nonleak_rc` / `has_mut_nonleak_rc`, strong `Rc` only), `linear type`, Option B propagation, narrow `#[derive(Copy)]` manual-`Drop` rule; §4: `Drop` as implicit droppability, `move ~self` + `discard self`, remove `mem::forget` from `close` | Not edited |
| `docs/core-and-std.md` | §2: update `core::marker::{Leak, Retain, Drop}`, add `core::marker::PhantomRc@(T)`, add safe `mem::leak@(T: Leak)`, keep `unsafe mem::forget@(T)` unbounded (`L-07`); §3: `Rc@(T: Retain)` (embeds `PhantomRc@(T)`, `Leak` iff `T: Leak`), `Weak@(T: Retain)` (`Leak`), `Channel@(T: Leak)`, container APIs per `L-11` (`Vec::clear`/`Cell::set`/`into_iter` behind `T: Drop`, `Vec::consume`, `try_drop_empty`, `Map::insert`/`remove` vs. `insert_entry`/`remove_entry`, `Cell::take` `T: Default`), conditional `impl Drop`, `linear` `JoinHandle@(R)` (no `.detach()`) + `thread::spawn_detached` (`F: Leak`) (`L-10`); §4: add `PhantomRc@(T)` row plus `Leak`, `Retain`, and `Drop` columns to Auto-Trait & Layout Matrix | Not edited |
| `docs/memory-and-ownership.md` | §2: parameter-mode row/note for `move ~self` & `discard self`, CFG definite-consumption rule; §4: affine `once fn` note with `!Drop` captures | Not edited |
| `docs/unsafe-and-ffi.md` | §2: document safe `mem::leak@(T: Leak)` vs. unbounded `unsafe mem::forget@(T)` (`L-07`), and replace `close` example's `unsafe { mem::forget(self) }` with `move ~self` + `discard self` | Not edited |
| `work-item-shared-semantics.md` | Extend lattice line to `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop`; confirm `#[unsafe(pure_drop)]` compatibility with `Drop::drop(move ~self)`; note zero runtime cost in `O-S11` | Not edited |
| `work-item-cps-ergonomics.md` | Align wrapped `~>` desugaring with `+ Drop` per `L-13` (note added to `O-02`/`O-04`) and note `~>` vs. `move ~self` (`L-12`) | `O-02`/`O-04` noted |
| `work-item-abi.md` | `O-11`: include effective `Leak`/`Retain`/`Drop`, `has_nonleak_rc`, `has_mut_nonleak_rc`, and `is_linear` in `.bmeta`; `O-09`: confirm `move ~self` excluded from `dyn Trait` | Not edited |
| `SOUNDNESS.md` | Close **`M-15`** (`Drop` lookup exclusion + `mem::forget(self)` inside `Drop::drop` replaced by `move ~self` + `discard self` + recursion ban) | Not edited |
| `OPEN_QUESTIONS.md` | Cross-link `#9` (`v2` task panic + `!Leak`/`!Drop`) and `#15` (`v2` `async fn` / `gen fn` cancellation + post-`v1` `defer`/`errdefer`) | `#15` noted |
| `examples/sample-sqlite.brl` | Update `close`/`Drop` snippets if `O-L3` makes `move ~self` universal; confirm `Rc@(DbConnInner)` keeps compiling | Not edited |

---

## 7. Implementation Checklist (Phase 1–2 Target)

### Frontend / Type Checker

* [ ] Auto-trait `Leak`, compiler-closed `Retain` (`core::marker::PhantomRc@(T)` driving `has_nonleak_rc`, plus unbounded `!Leak` `dyn Trait` and `has_mut_nonleak_rc` SCC fixed-point), and `Drop` (implicit droppability with default destructuring impl); enforce `Copy ⊆ Share ⊆ Freeze ⊆ Leak ⊆ Retain ⊆ Drop`.
* [ ] Unconstrained generic `T` defaults to `?Leak + ?Drop` (no `?` syntax); structural propagation on regular `type`s and `move` closures.
* [ ] `linear type` parser (`type_mod`) + originates `!Leak` + forbids external destructuring.
* [ ] `pub` non-generic `type` silently becoming `!Drop` lint.
* [ ] `move ~self` parser + defining-module restriction + ban on trait declarations and closure captures.
* [ ] Ban passing `self` into ordinary `move` sinks of type `Self` inside `Drop::drop` and `move ~self` on manual-`Drop` types.
* [ ] `#[derive(Copy)]` rejects only *manual* `impl Drop`.
* [ ] Conditional `impl@(T: Drop) Drop` on containers, `T: Retain` on `Rc` (`Leak` iff `T: Leak`) and `Weak` (`Leak`), `T: Leak` on `Channel` and safe `mem::leak@(T: Leak)` (keeping `unsafe mem::forget@(T)` unbounded).

### MIR / Drop Elaboration

* [ ] CFG definite-consumption pass for `!Drop` locals and `~self` across all exits (`return`, `?`, `break`, `continue`, `break!`, `continue!`, `__WithExit`).
* [ ] `discard self` lowering to declaration-order conditional drop glue over live fields/enum variant + moving `self` and all fields.
* [ ] Targeted error when `?` runs before `discard self` inside `move ~self`.
* [ ] `.bmeta` serialization of `Leak`, `Retain`, `Drop`, `has_nonleak_rc`, `has_mut_nonleak_rc`, and `is_linear`.

### Stdlib & Tests

* [ ] `Vec::consume`, `Vec`/`Map`/`Slab` `try_drop_empty`, `Map::insert_entry`/`remove_entry` (unbounded) vs. `insert`/`remove` (`K: Drop`), `Box::into_inner`, `Cell::replace` / `Cell::take` (`T: Default`, no `T: Drop`), `Vec::clear` / `Vec::into_iter` / `Cell::set` (`T: Drop`).
* [ ] Unit tests:
  * `Rc@(LinearDrop)`, `Rc@(Cell@(LinearDrop))`, `atomic Rc@(Mutex@(LinearDrop))`, `atomic Rc@(Mutex@(State { cache: Rc@(String), conn: LinearDrop }))`, and `Node { parent: Weak@(Node), conn: LinearDrop }` inside `Cell`/`Mutex` all accepted; `Weak@(LinearDrop)` is `Leak` while `Weak::upgrade` yields `!Leak` `Option@(Rc@(LinearDrop))`.
  * Custom `MyRc@(T: Retain)` embedding `PhantomRc@(T)` enforces the exact same cycle check as `std::rc::Rc@(T)` (including `linear type MyRc@(T)` even when `T: Leak`); `PhantomRc@(T)` is ZST, `Copy + Clone`, `!Share`, `!Freeze`.
  * `Rc@(LinearNoDrop)`, `Weak@(LinearNoDrop)`, `Channel@(LinearDrop)`, `Rc@(Cell@(Option@(Rc@(LinearDrop))))`, `atomic Rc@(Mutex@(Option@(atomic Rc@(LinearDrop))))`, mutual cycle `A { Cell@(Option@(Rc@(B))) }` / `B { Rc@(A), LinearDrop }`, `Rc@(Mutex@(Box@(dyn Trait)))` (unbounded), and safe `mem::leak(linear_drop)` / `mem::leak(rc_linear_drop)` all rejected; `Rc@(DbConnInner)` accepted; `unsafe { mem::forget(linear) }` accepted.
  * `linear type` with `impl Drop` (`!Leak + Drop`) works in `Vec::clear`, `Cell::set`, scope exit, and rejects `Channel` / `mem::leak`.
  * `linear type` without `impl Drop` (`!Leak + !Drop`) rejects scope exit, `?`, `Vec::clear`, `Cell::set`, external destructuring (even all-`pub`), and works with `Vec::push`/`pop`/`consume` and `Cell::replace`.
  * Regular `type Pair { pub a: LinearA, pub b: LinearB }` propagates `!Leak + !Drop` and permits external destructuring; discharging `LinearA` in `impl Drop` yields `!Leak + Drop`.
  * `move ~self` retry (`Err((self, e))`) and delegation (`self.close()`) compile; missing `discard`/move on any branch, `?` before `discard self`, double `discard`, use-after-`discard`, `self` passed to `move self` / `move x: Self` in `Drop::drop`, trait `move ~self`, external `move ~self`, and capturing `~self` in closure all rejected.
  * Partial move of `!Drop` field followed by `discard self` compiles; leaving a `!Drop` field un-moved at `discard self` fails.
  * `move` closure capturing `!Drop` is `!Drop` and rejected by fallible `try_modify` / `Option@(~> ...)` (`O-L4`).

---

## 8. Exit Criteria

This work item is done only when all of the following hold:

1. ~~Every open decision **O-L1..O-L7** is decided~~ *(Done: `O-L1` → `L-10`, `O-L2` → `L-11`, `O-L3`/`O-L5` → `L-12`, `O-L4` → `L-13`, `O-L6` → `L-14`, `O-L7` deferred with `v1` full process abort).*
2. `work-item-cps-ergonomics.md` completes its focused pass aligning wrapped `~>` desugaring with `L-13` (`once fn` vs. `once fn + Drop`) and noting `L-12` (`~>` vs. `move ~self`).
3. `work-item-shared-semantics.md` aligns on the extended lattice and `#[unsafe(pure_drop)]` + `Drop::drop(move ~self)`.
4. `work-item-abi.md` `O-11` includes effective `Leak`, `Retain`, `Drop`, `has_nonleak_rc`, `has_mut_nonleak_rc`, and `is_linear` in `.bmeta`.
5. All edits in §6 are folded cleanly in the unified spec batch (alongside the other active work items), and `SOUNDNESS.md` **`M-15`** is retired.
6. This work item is deleted or archived.
