# Work Item: CPS Ergonomics, Callable Forms & Continuation-Returning Functions (`v0.3`)

> **Status:** Active — staging design & decision log, **not canonical spec**
> **Started:** 2026-12-12
> **Scope:** Replacing `Fn`/`FnMut`/`FnOnce@(Args)` with native `fn`/`mut fn`/`once fn` callable forms, `~>` continuation-returning ("projection-extending") function & trait signatures, replacing `remote` types with non-storable `view type`s + absorbed `let!` bundles, `extern fn(...)` separation, and compact inline closure syntax.
> **Rule:** Decisions here are provisional until the exit criteria in §5 are met. Do **not** edit `docs/*.md`, `examples/*`, or retire `SOUNDNESS.md` entries until then. Once settled and folded into `docs/`, delete or archive this file.

---

## 1. Why This Work Item Exists

Beryl `v0.3` relies heavily on Continuation-Passing Style (CPS) for zero-`'a`-lifetime projections (`Deref`, `Index`, `SliceRange`), scoped locks (`Mutex::lock`, `RefCell::borrow_mut`), FFI views (`CString::with_cstr`), and iteration (`PushStep*`, `for_each_row`). Caller-side nesting is already handled by `with { let! ...; if let! ...; match! ... }` and `for! ... in ...`, but four gaps remain on the **callee, trait, view, and inline-lambda** sides:

1. **Type-system hole in `FnOnce@(Args)` / `FnMut@(Args)` / `Fn@(Args)`:**
   [docs/types-and-resources.md](./docs/types-and-resources.md) and [docs/core-and-std.md](./docs/core-and-std.md) currently model call traits with a single generic type parameter `Args` (`fn call_once(move self, args: Args) -> Self::Output`), yet `DerefMut`, `IndexMut`, `SliceRange`, `SliceRangeMut`, `PushStepMut`, and `PushStepMove` write bounds like `FnOnce(mut Self::Target) -> R`, `FnOnce([Self::Elem]) -> R`, and `FnMut(move Out) -> LoopCtrl`. Because `mut T`, `move T`, `[T]`, and `mut [T]` are parameter modes / non-storable `remote` views rather than first-class types, they **cannot** instantiate `Args` or pack into tuples.
2. **Manual `@(R, F)` + `where` ceremony on every CPS function and trait `impl`:**
   Every function returning a `remote` slice/view (`[T]`, `str`, `remote type`) and every CPS trait/impl must declare `@(R, F)(..., f: F) -> R where F: FnOnce(...) -> R`, and multi-shot callbacks (`PushStep*`, `for_each_row`) must declare `@(F)(..., mut f: F) -> ... where F: FnMut(...) -> ...`.
3. **Inline closure verbosity (`fn(x) => ...`) vs. "one obvious way":**
   Inside `|>` stream adapters/queries and one-line callbacks (`with_cstr`), `fn(x) => ...` adds noise, while trailing-block operators (`@@`, `call() { ... }`) are intentionally avoided so they do not overlap with `with { let! ... }` (scoped CPS) or `for!` (multi-line loops).
4. **Re-seating & liveness hazards in `remote` types:**
   Allowing `remote type` structs and block-local `let`/`let mut` bindings of `str`, `[T]`, and `mut [T]` creates re-seating bugs (e.g., `let mut v` or `fn f(mut v: RemoteView)` reassigned to a shorter-lived inner local), conflates pointee mutation with view-header re-seating, clashes with lexical RAII reverse-declaration `Drop`, and re-introduces implicit `'a` region inference (`SOUNDNESS.md` `X-14`). Moving structured named views strictly into CPS/parameter positions via `view type` + absorbed `let!` eliminates `remote` types altogether.

---

## 2. Provisional Design Direction

### C-01 — Native Callable Forms: `fn` / `mut fn` / `once fn` (Replacing `Fn` / `FnMut` / `FnOnce@(Args)`)

Replace `Args`-generic `Fn` / `FnMut` / `FnOnce` traits with compiler-known callable signature forms that natively carry Beryl parameter modes (`mut`, `move`), parameter-only views (`str`, `[T]`), and `view type` bundles:

| Form | Semantics | Subtyping |
| :--- | :--- | :--- |
| `fn(Params) -> R` | Multi-shot, immutable captures (replaces `Fn`) | `fn ⊑ mut fn ⊑ once fn` |
| `mut fn(Params) -> R` | Multi-shot, mutable captures (replaces `FnMut`) | `mut fn ⊑ once fn` |
| `once fn(Params) -> R` | Single-shot, may move captures (replaces `FnOnce`) | Top closure form |
| `extern fn(Params) -> R` | Non-capturing 1-word code pointer *(deferred/ABI-coordinated)* | Coerces from captureless closures |

* **In parameter position:** Desugars to an anonymous monomorphized generic parameter on the enclosing `fn`, eliminating `@(F)` and `where F: ...`:

  ```beryl
  pub trait PushStep@(In, Out) {
      fn step(mut self, item: In, mut next: mut fn(Out) -> LoopCtrl) -> LoopCtrl;
  }

  pub fn for_each_row(mut self, mut on_row: mut fn(RowView) -> LoopCtrl) -> DbResult@(())
  ```

* **In `where` bounds (for stored closures in structs):**

  ```beryl
  type Filter@(P) { pred: P }

  impl@(In, P) PushStep@(In, In) for Filter@(P)
      where P: fn(In) -> bool
  { ... }
  ```

* **Freestanding marker (`+ Free`, keeping 3 tiers):**
  * To store/box/return callables inside generic builders without requiring `+ Send` (and without doubling into 6 closure tiers), `Free` is a compiler-known marker trait satisfied automatically by every storable type (`move` closures, captureless closures, `extern fn`, and all ordinary `type`/`boxed type`s — so ordinary `T` never needs `?Free`), and **not** satisfied by borrowing closures:
    ```beryl
    fn make_task@(F)(move job: F) -> Task@(F) where F: once fn() + Free { Task { job } }
    fn register(mut bus: EventBus, move cb: mut fn(Event) + Free) { bus.handlers.push(Box::new(cb)); }
    ```
  * `Send` / `Sync` imply `Free` (`thread::spawn` keeps `F: once fn() -> R + Send`). `Box@(dyn once fn())`, `Rc@(dyn ...)`, and `Arc@(dyn ...)` imply `Free` via their storable `T`.
  * Built-in `|>` adapters (`filter`, `map`, `take`, etc.) lower inline in HIR (matching `examples/desugaring-reference.md`) so `|>` accepts borrowing closures without making `Filter@(P)` an escaping exception.
* **In `dyn` (Phase 3):** Composes directly as `Box@(dyn once fn(mut T) -> R)`, `Box@(dyn mut fn(RowView) -> LoopCtrl)`, `Arc@(dyn fn(i32) -> bool)`.
* **Grammar note:** `mut on_row: mut fn(...)` is LL(1) because `:` separates `param_mode` (`mut on_row`) from the type/constraint (`mut fn(...)`). Inside `fn(...)` params, `mut` followed by `fn` vs `mut` followed by `[`/`IDENT`/`mut`/`move` is LL(2). Inline `cb: mut fn(Event) + Free` reuses `trait_bounds` (`+`).

---

### C-02 — Continuation-Returning ("Projection-Extending") Signatures: `~>`

Add `~>` as HIR sugar over single-shot `once fn(...) -> __R`, removing `@(R)` and the trailing callback parameter from slice-returning functions and CPS projection traits/`impl`s:

```beryl
// Desugars to: fn slice_read@(__R)(self, idx: Idx, __cont: once fn([Self::Elem]) -> __R) -> __R
trait SliceRange@(Idx) {
    type Elem;
    fn slice_read(self, idx: Idx) ~> [Self::Elem];
}

trait SliceRangeMut@(Idx) where Self: SliceRange@(Idx) {
    fn slice_mut(mut self, idx: Idx) ~> mut [Self::Elem];
}

// Multi-argument or named yields (replaces `remote type` + tuple packing):
fn split_at_mut@(T)(mut self, mid: usize) ~> SplitMut@(T);
fn parse_header(pkt: [u8]) -> Result@(~> ParsedHeader, ParseError);

// Wrapped CPS returns (`~>` fills the `R` type argument slot):
fn try_modify(mut self, key: K) -> Option@(~> mut V);
```

* **Caller-side fit:** Composes directly with `with { let! ...; if let! ...; match! ... }` (e.g., `let! h = parse_header(pkt)?;` and `if let! mut v = map.try_modify(k)`).
* **Zero MIR/monomorphization churn:** Desugars completely in HIR to `once fn(...) -> __R` (flattening any `view type` fields into positional parameters) before CFG MIR and move-state checks.

---

### C-03 — `with { ... }` and `for!` as the One Canonical Form

Maintain strict separation of concerns ("one obvious way"):

| Use case | Canonical Construct |
| :--- | :--- |
| Nested / multi-step scoped CPS (`lock`, `slice`, `tx`) | `with { let! ...; if let! ...; match! ... }` |
| Multi-line iteration, control flow, `mut` state | `for! pat in src \|> adapters { ... }` |
| Stream adapters (`enumerate`, `take`, `filter`, `map`) & 1-line queries (`any`, `count`, `fold`) | `\|>` with inline closure inside `(...)` |
| Short 1-line callbacks (`with_cstr`, `match!`) | Inline closure inside `(...)` / `match!` arm |

---

### C-04 — Compact Inline Closure Syntax (Replacing `fn(x) => ...`)

With trailing blocks excluded, inline closures only need to be clean inside `(...)` and `match!` arms. Leading LL(1) candidates:

* **Candidate A (Rust-style `|params| expr` / `|params| { block }`):**
  `|> filter(|x| x > 0) |> fold(0, |a, x| a + x)`, `Found => |mut v| { ... }`
  * Strictly LL(1) in `primary_expr` (`|`/`||` are infix-only in expressions; `move` is already removed from `expr` in `v0.3`).
* **Candidate B (`@(params) => expr` / `@(params) { block }`):**
  `|> filter(@(x) => x > 0) |> fold(0, @(a, x) => a + x)`, `Found => @(mut v) { ... }`
  * Strictly LL(1) (`@` at `primary_expr` start never collides with `IDENT@(...)` generics or `x @ Pattern`), and keeps `(...) =>` parameter symmetry.

---

### C-05 — Replace `remote` Types with Non-Storable `view type`s & Absorbed `let!` Bundles

Eliminate `remote type` and `let`-storable `str`/`[T]`/`mut [T]` locals. Replace them with **`view type`** (contextual LL(2) modifier `view` before `type`, matching `boxed type`, so `view` remains a valid identifier) plus **absorbed non-destructured `let!` bindings**:

```beryl
view type Bundle@(T1, T2) {
    borrow: T1,         // immutable borrow of T1
    mut_borrow: mut T2, // mutable borrow of T2
}

view type SplitMut@(T) {
    left: mut [T],      // parameter-mode `mut` on slice `[T]`
    right: mut [T],
}

view type ParsedHeader {
    version: u16,
    topic: str,
    payload: [u8],
}
```

* **Strictly parameter/CPS-yield scoped (never a first-class storable type `T`):**
  * **Allowed positions:** `~>` yield slots (`~> ParsedHeader`, `Result@(~> ParsedHeader, E)`), callable parameters (`mut fn(RowView) -> LoopCtrl`), downward `fn` parameters and inherent `impl V` methods (`fn step(mut ctx: ExecCtx)`), and inline call-site/`yield` constructors (`yield ParsedHeader { ... }`, `step(ExecCtx { cfg, stats: mut stats })`).
  * **Forbidden positions:** `let` / `let mut` bindings (only `let!`, `if let!`, `match!`, `for!` bind views), `->` return types, storable generic type parameters `T` / associated `type Item;` (`Option@(ParsedHeader)` and `Vec@(ParsedHeader)` are rejected; `Result@(~> ParsedHeader, E)` is valid because `~>` fills `T` with `__R`), fields of `type` / `boxed type`, `Copy` / `Clone` / `Drop` / trait `impl`s, and recursive `view type`s.
  * **Field restrictions:** Fields may carry `T` (immutable borrow / `Copy`), `mut T` (mutable borrow), `str`, `[T]` / `mut [T]`, or another `view type` (flattened recursively). `move` fields are excluded so `view type`s never own resources or require partial-move drop flags (use `~> (move OwnedToken, MyView)` when mixing owned outputs with views). `str` and `[T]` likewise revert to parameter/CPS-yield-only modes (`mut` in `mut [T]` is just `param_mode`, never a separate storable type, and `s = other` slice re-seating is illegal).
  * **Grammar note:** `struct_field` inside `view type` allows `IDENT ":" "mut"? type`, which is LL(1) because `"mut"` never starts a `type`. `view type` uses `{ ... }` without `=` to match `type` / `boxed type`.

* **Absorbed `let!` / `for!` / `if let!` / `match!` `.field` sites & destructuring:**
  * Non-destructured `let! hdr = parse_header(pkt)?;` flattens `ParsedHeader` in HIR into individual continuation parameters `(__hdr_0: u16, __hdr_1: str, __hdr_2: [u8])`.
  * `hdr` exists only in the lexical name-resolution scope of that continuation body: `hdr.topic` absorbs directly into `__hdr_1`, and downward calls like `validate(hdr)` splice `(__hdr_0, __hdr_1, __hdr_2)` into `validate`'s flattened parameters.
  * Re-seating (`hdr = ...`, `hdr.payload = ...`) and escaping (`let x = hdr`, `return hdr`) are structurally impossible. Disjoint field borrows (`parts.left.for_each(fn(x) => parts.right[0] += x)`) and same-call aliasing checks (`foo(mut parts, parts.left)` → `foo(mut __p0, mut __p1, __p0)`) work automatically with zero whole-bundle borrow logic.
  * Named destructuring (`let! { topic, mut val, .. } = ...` / `for! { id, name, .. } in ...`) uses the same flattened continuation parameters (`field_pat` extended with optional leading `"mut"?`).

* **Uniform outer `mut` & keeping `let!` (with compiler guards):**
  * **Rule:** `let! mut b` / `fn f(mut b: Bundle)` (call site `f(mut b)`) enables `mut`-declared fields inside `b` (`b.mut_borrow`, `parts.left[0] = 1`), never promoting immutable fields (`b.borrow`); omitting `mut` (`let! b` / `fn f(b: Bundle)`) narrows all fields to read-only. Inline call-site constructors (`step(ExecCtx { cfg, stats: mut stats })`) show `mut` directly on each `mut` field.
  * **Keep `let!`:** Renaming `let!` (e.g. `bind!`, `use`, `<-`) breaks the symmetric `!` family (`let!`/`if let!`/`match!`/`for!`/`break!`/`continue!`) without solving the outer-`mut` mental model (which also applies to `fn f(mut b: Bundle)`). Instead, enforce three diagnostics:
    1. **Reject** `let! mut b` / `fn f(mut b: V)` when `view type V` has zero `mut` fields.
    2. **Warn** if non-overloaded CPS `let! b` silently discards a `view`'s `mut` fields (e.g., `let! parts = vec.split_at_mut(mid);`).
    3. **Targeted error** when mutating an immutable field under `let! mut b` (*"`borrow` is declared immutable in `view type Bundle`; outer `mut` only enables `mut`-declared fields"*).

---

### C-06 — Borrowing Closures: Reuse via Reborrowing & NLL-Lite Freeze (Not `with`)

Allow `let`-bound borrowing closures (`let f = |...| ...`) to be reused safely across multiple continuations while keeping `with { let! ... }` strictly lexical:

* **Non-escaping & non-re-seatable:** Every closure expression has a unique unnameable type, so `let mut f` cannot be re-seated across different closures (bare `dyn fn(...)` stays parameter-only). Borrowing closures cannot be returned from any block or function, stored in `type`/`boxed type`/container fields, or captured by `move` closures.
* **In-place reborrowing across continuations:** Passing a `let`-bound borrowing closure into callable parameters reborrows rather than consuming it when captures are not moved:
  * Immutable `fn` closure (`f`) reborrows/copies its read-only capture frame into `fn`, `mut fn`, or `once fn` parameters (`opt1.map(f); opt2.map(f);` both work).
  * Mutable `mut fn` closure (`mut f`) reborrows exclusively into `mut fn` or `once fn` parameters (`opt1.map(mut f); opt2.map(mut f);`).
  * Genuine `once fn` closures (moving outer affine values) still move once and reject a second use via CFG move-state.
* **NLL-lite borrow-freeze only (not `Drop`, not `with`):**
  * Standard backward CFG liveness on `.bmir` ends a `let`-bound borrowing closure's **borrow freeze** after its last callable use (ignoring scope-exit `Drop` of any moved captures). Owned values still drop strictly at `}` in reverse declaration order (`unsafe` / FFI `as_ptr` liveness preserved).
  * **`with { let! ... }` is NOT NLL-shortened:** `let!` continues to scope to its `with { ... }` block's closing `}` so post-`let!` `Drop` variables never drop early and lock/guard CPS (`Mutex::lock`, `RefCell::borrow_mut`, `with_cstr`) never skews release timing.

---

## 3. Open Design Questions (To Discuss Before Locking)

### ~~O-01 — Body semantics of `~>` functions (invoking, early exit, cleanup, & forwarding)~~ *(Resolved)*

1. **Invocation form:** **Explicit everywhere** (no tail-expression auto-yield). Every `~>` body evaluates to `__R` (or wrapper `W@(__R)`), and invoking the synthesized continuation is an explicit `resume!` expression of type `__R` — uniform across plain `~>`, wrapped `Result@(~> V, E)` (`Ok(resume! h)`), branching (`if cond { resume! a } else { resume! b }`), and post-call cleanup.
2. **Keyword / token (`resume!`, not `KW_HARD resume` or `yield`):** Add `RESUME_BANG = "resume!"` as an attached keyword-bang token (same family and `!=`-wins maximal-munch rule as `let!`/`match!`/`for!`/`break!`/`continue!`).
   * Leaves `resume` free as an ordinary identifier (`audio.resume()`, `let resume = ...`, `!resume`).
   * Leaves `yield` strictly reserved for `v2` `gen fn` (avoiding the borrow-liveness and return-value inversion between synchronous CPS and stackless generators).
   * Grammar: `primary_expr |= "resume!" ( "(" call_arg_list? ")" | call_arg )` (LL(1); single args write `resume! s` / `resume! mut v`, unit yields write `resume! ()`, multi-arg yields write `resume!(a, b)` / `resume!(mut left, mut right)`, and a single tuple arg writes `resume!((a, b))` — symmetric with `O-03`).
   * **Call-site mode (`call_arg`):** Reuses `call_arg` directly rather than duplicating a special mode rule — currently `"mut"? expr` (free `mut` args marked, `move` unmarked; `resume! mut self.value`, `resume! s`, `resume! tok`). If `SOUNDNESS.md` `X-04` later adds call-site `move` marking to `call_arg`, `resume!` inherits it automatically.
3. **Post-continuation cleanup:** Both RAII `Drop` guards (`let _g = ...; resume! mut v`) and explicit post-call cleanup (`let r = resume! mut v; self.release(); r`) are valid and sound. Under `work-item-linearity.md` `L-02`, unconstrained generic `__R` assumes neither `Leak` nor `Drop`, so the body cannot drop or ignore `r` and must return it verbatim.
4. **Forwarding to another `~>` / `once fn` helper:** `with { let! s = unsafe { slice::with_raw(...) }; resume! s }` is sufficient (no special forwarding syntax). Rare higher-order forwarding of the raw continuation uses an explicit `once fn` signature instead of `~>`.
5. **Diagnostics & LSP presentation (never expose `__R` / `__cont`):** Tag synthesized generic parameters with an origin marker (`User` vs. `CpsResult { sig_span }` / `CpsCont { sig_span }`).
   * **LSP:** Hover / signature help keeps the surface `~>` signature (never printing synthetic `(__R, __cont)`), and `resume!` / `let r = resume! ...;` displays `<continuation result>` (avoiding bare `R` collisions with user generics).
   * **Errors:** Render `__R` as `<continuation result>` with a secondary span pointing at `~>` in the signature, using targeted messages for: missing return / trailing `;` after `resume!`, missing wrapper constructor (e.g., `Result@(<continuation result>, E)` vs. `<continuation result>`), dropping/discarding `r` (unknown `Drop` under `L-02`), and inspecting/calling methods on opaque `r`.

### ~~O-02 — Wrapped `Option@(~> ...)` / `Result@(~> ...)` bodies & composition~~ *(Resolved)*

1. **Body form & early exit:** In `fn parse_header(pkt: [u8]) -> Result@(~> [u8], ParseError)`, if `check()?` fails early before resuming, `?` returns `Err(e)` cleanly without invoking `__cont`. When it succeeds, `Ok(resume! h)` passes `h` to `__cont` -> `__R` and returns `Result@(__R, ParseError)`. (Explicit `resume!` per `O-01`; no `yield` and no tail-expression auto-wrapping.)
2. **Single `~>` slot in any directly returned wrapper:** Permit `~>` in **one** type-argument slot of any generic return wrapper `W@(__R, ...)` (e.g., `Option@(~> mut V)`, `Result@(~> ParsedHeader, ParseError)`, `MyEnum@(~> mut V, Extra)`). `Ok(resume! h)` / `Variant(resume! h)` works uniformly without special-casing `Option` or `Result`.
3. **Disallow multi-slot & non-directly-returned `~>`:** At most **one** `~>` is permitted in a single `fn_sig`. Multi-slot forms (e.g., `Either@(~> A, ~> B)`, `Pair@(~> A, ~> B)`) and `~>` inside non-covariant / non-directly-returned positions (e.g., nested inside a function parameter or interior-mutable container) are rejected — keeping `resume!` unambiguous and avoiding multi-continuation borrowing/`+ Drop` conflicts. Rare multi-branch view APIs use explicit `once fn` signatures per `C-01`.
4. **Linearity (`work-item-linearity.md` `L-13`):** Plain `~>` desugars to `once fn(...) -> __R` with **no** `+ Drop` bound on the continuation (exact-once; accepts `!Drop` move captures). Wrapped `W@(~> ...)` signatures (`Option@(~> ...)`, `Result@(~> ...)`, `try_modify`, custom enums) may skip calling `__cont` on alternate variants, so their HIR desugaring attaches `+ Drop` on the synthesized continuation generic `F` (rejecting `!Drop` move captures while borrowing closures remain `Drop` and keep working). Also note `L-12`: `~` is intentionally reused for `move ~self` in parameter position (no parser ambiguity with return-position `~>`).

### ~~O-03 — Multi-value `~>` yields vs. tuples & inline structural yields~~ *(Resolved)*

1. **Positional multi-value yields (`~> (A, B)`):** Allowed alongside named `view type`s (`~> SplitMut@(T)`). `~> (A, B)` is purely syntactic sugar for multi-argument continuation parameters `once fn(A, B) -> __R` (supporting `~> (move OwnedToken, MyView)` and `~> (mut [T], mut [T])` without top-level boilerplate or renaming friction; callers bind `let! (mut left, mut right) = ...;`, matching `for! (mut item, idx)`).
2. **Tuple disambiguation rule:** Purely syntactic (independent of whether element types are `view` or storable): `~> (A, B)` = 2 positional args (`once fn(A, B) -> __R`), while `~> ((A, B))` = 1 tuple arg (`once fn((A, B)) -> __R`). `resume!` mirrors this symmetrically: `resume!(a, b)` vs. `resume!((a, b))` (and `resume! ()` for unit).
3. **No inline structural yields (`~> { ... }`):** Omit anonymous `~> { left: mut [T], right: mut [T] }` to avoid adding a third schema form; use named `view type` for reusable/complex named bundles and positional `~> (A, B)` for one-offs.

### ~~O-04 — Scope of `~>`: single-shot only vs. multi-shot~~ *(Resolved)*

* **`~>` is strictly single-shot (`once fn(...) -> __R`).** Multi-shot iteration (`for_each_row`, `PushStep*`) continues to use explicit `mut fn(...) -> LoopCtrl` (with its own return type like `DbResult@(())`, not `DbResult@(__R)`).
* Keeping `~>` single-shot preserves uniform `resume!` semantics (returning opaque `__R`), exact-once vs. repeatable ownership/linearity (`L-13`), `__WithExit` lifting vs. `for!`'s stack-slot `mut __exit` + `LoopCtrl` early-exit rules, and clean separation from `v2` `gen fn` / `yield`.

### O-05 — Keyword & syntax choices for `once fn`, `extern fn`, and inline closures

1. **`once` keyword status:** Contextual before `fn` in type/bound position (LL(2), like `boxed`/`view` before `type`), or hard keyword?
2. **Explicit `impl` vs. bare `once fn(...)` in parameter position:** Bare `mut on_row: mut fn(RowView) -> LoopCtrl` is cleaner than `impl mut fn(...)`, since `dyn` already marks erased dispatch (`dyn mut fn(...)`) and `extern fn(...)` marks raw code pointers. Confirm whether any ambiguity arises in generic type arguments or `fn_type` nesting.
3. **`extern fn(...)` coordination:** Align raw non-capturing C function pointer syntax (`extern "C"? fn(...) -> R`) with `work-item-abi.md` (M-16 / A-09).
4. **Inline closure winner:** Choose between **Candidate A (`|x| expr`)** and **Candidate B (`@(x) => expr`)** (and check interaction with `match!` arm syntax `Found => |mut v| { ... }` vs `Found => @(mut v) { ... }`).

### O-06 — `impl` signature elision & `dyn Trait` interaction

1. With `~>` and inline `fn`/`mut fn`/`once fn`, `impl@(T) SliceRange@(Range@(usize)) for Vec@(T)` already shrinks to `fn slice_read(self, idx: Range@(usize)) ~> [T]`. Should trait `impl`s also allow omitting repeated parameter/return types (`fn slice_read(self, idx) { ... }`), or keep signatures locally readable?
2. Confirm `dyn Trait` status (`OPEN_QUESTIONS.md` #10 Q2): because `~>` desugars to a generic `@(__R)` method, `~>` trait methods remain monomorphized (not `dyn`-dispatchable in `v1` without VWT support), matching current `SliceRange` / `Index` rules.
   * *Potential todo (`let!` over object-safe `dyn` CPS methods):* Evaluate whether fixed-return `dyn` CPS methods (e.g., `move on_tx: dyn once fn(mut Tx) -> LoopCtrl` / control sentinel instead of generic `@(__R)`) should also desugar inside `with { let! ... }` using the same caller-stack `mut __exit: Option@(__WithExit)` capture pattern that `for!` already uses for `for_each_row` (noting `&mut __exit` requires unboxed `move dyn once fn` rather than `Box@(dyn once fn)`).

### O-07 — `~>` branch lifting & aliasing diagnostics

* With `remote type`, `let`-bound `str`/`[T]` (`C-05`), and borrowing-closure reuse/NLL-lite (`C-06`) settled, the `remote` tier is retired. Remaining checks:
  1. **Conditional CPS RHS in `let!`:** Confirm HIR lowering for `let! s = if cond { a[..] } else { b[..] };` (distributing the single-shot `once fn` continuation across mutually exclusive CFG branches: `if cond { a.slice_read(.., __cont) } else { b.slice_read(.., __cont) }`).
  2. **Multi-input `~>` aliasing diagnostics:** Because `~>` keeps inputs (`pkt: [u8]`, `mut self`) frozen across the continuation call, multi-input helpers (`fn pick(a: [u8], b: [u8], cond: bool) ~> [u8]`) are sound without `'a`; verify diagnostics for `mut` + immutable parameter conflicts inside `with { let! ... }`.

---

## 4. Spec Impact Map (When Folded In)

| Target | Planned Change | Status Now |
| :--- | :--- | :--- |
| `docs/syntax-and-grammar.md` | Replace `fn_type` with `fn` / `mut fn` / `once fn` / `extern fn`; add `~>` to `fn_sig` / return slot; replace `remote` with `view` in `type_mod` + `"mut"?` on `view` fields + `"mut"?` in `field_pat`; update `closure_expr` (`\|...\|` or `@(...)`); add `yield`/`resume` in `~>` bodies if chosen | Not edited |
| `docs/types-and-resources.md` §1–2 | Replace `FnOnce@(Args)`/`FnMut@(Args)`/`Fn@(Args)` with `once fn`/`mut fn`/`fn` + `Free`; rewrite `Deref*`/`Index*`/`SliceRange*` with `~>` and `PushStep*` with `mut fn(...)`; replace `remote` types with `view type` & parameter-only `str`/`[T]` | Not edited |
| `docs/core-and-std.md` §2, §4 | Update `core::ops` (`Deref*`, `Index*`, `SliceRange*`, remove `Args`-generic `Fn*`, add `Free` marker) and `core::iter` (`PushStep*`); update `ptr::with_*` / `slice::with_raw*`; update §4 matrix (`remote` → parameter/CPS-only / `view type`) | Not edited |
| `docs/memory-and-ownership.md` §2–5 | Remove `remote type` & `let`-storable `str`/`[T]`/`mut [T]`; document `view type`, absorbed `let!` `.field` lowering, uniform outer `mut`, closure reborrowing + NLL-lite freeze, and CPS desugaring targets | Not edited |
| `docs/unsafe-and-ffi.md` | Update `ptr::with_*` / `slice::with_raw*` / `CString::with_cstr` signatures | Not edited |
| `docs/compiler-architecture.md` | Note HIR lowering of `~>`, `view type` flattening + `let!` `.field` absorption, inline `fn`/`mut fn`/`once fn` + `Free` bounds, and replacing `remote` provenance with NLL-lite closure liveness in slices 1.1, 1.3, 1.4, 1.6 | Not edited |
| `examples/sample-sqlite.brl` & `examples/desugaring-reference.md` | Update `for_each_row` (`view type RowView` or named yield), `with_cstr`, `\|>`, `match!`, and desugared HIR examples | Not edited |
| `SOUNDNESS.md` & `work-item-abi.md` | Align `remote` references (`view` / parameter-only) and `X-14` (`D-11`) if retired/updated | Not edited |

---

## 5. Exit Criteria

This work item is done only when all of the following hold:

1. Every open question **O-01..O-07** is decided (accepted, rejected with rationale, or explicitly deferred).
2. All `~>` and `C-05` desugaring rules (plain, wrapped `Option@(~> ...)` / `Result@(~> ...)`, `view type` flattening + absorbed `let!` `.field` rewriting, uniform outer `mut`, early return, cleanup) are written down with concrete Surface → HIR examples.
3. The updated grammar remains strictly context-free LL(1)/LL(2) + Pratt with zero conflicts against `view type`, `with { ... }`, `for!`, `|>`, `match!`, `@(...)` generics, and `v2` hooks (`with Cap`, `gen`/`yield`).
4. `docs/*.md` and `examples/*` are updated consistently and verified by inspection against all `v0.3` ownership/`view type` rules.
5. `work-item-abi.md` (if still active) is aligned on `extern fn(...)` and `dyn` callable shapes.
6. This work item is deleted or archived.
