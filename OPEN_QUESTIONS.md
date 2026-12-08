# Open Design Questions

> Active architectural debates, deferred decisions, and `v2` design considerations for Beryl (`v0.3` baseline). Resolved items are folded into [docs/](./docs/) and archived below.

---

## 1. Post-`v1` Generics Codegen: Value Witness Tables & POD-Canon

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types-generics--dyn-trait) · [Compiler Architecture](./docs/compiler-architecture.md#1-build-plan-three-phases-subdivided-slices)
* **Context:** `v1` locks **Monomorphization** over a parametric Typed CFG MIR (`.bmir`), keeping traits first-order/VWT-compatible, `core::intrinsics::is_copy` VWT-mappable, and `mem::size_of@(T)()` abstract in MIR.
* **Open Question (Post-`v1`):** In Phase 3.5 / post-`v1`, should Beryl add **POD-Canon** (sharing monomorphized code across layout-identical types) and/or **Swift-style Value Witness Tables (VWTs)** for polymorphic/separate-compilation code size reduction?
* **Status:** `v1` monomorphization locked; VWT / POD-Canon optimization deferred post-`v1`.

---

## ~~2. Concurrency & Effects (`v2`): Algebraic Effects vs. `async`/`await`~~ *(Resolved — general continuation-capturing algebraic effects and `?async` dropped; `v1` ships with OS threads + `with { ... }` sugar, while `v2` reserves `with Cap` tail-resumptive capabilities and stackless `async fn` / `gen fn`)*

---

## ~~3. `?Global` Adoption Boundary in `core`/`std`~~ *(Superseded — user `local` types and `?Global` removed; the interim `Escapable`/`?Escapable` bounds were later removed entirely with second-class places)*

---

## 4. Compile-Time Computation, `const` Generics & Metaprogramming (Post-`v1`)

* **Area:** [Syntax & Grammar](./docs/syntax-and-grammar.md) · [Types & Resources](./docs/types-and-resources.md) · [Compiler Architecture](./docs/compiler-architecture.md)
* **Context:** `v1` restricts compile-time computation to simple `const NAME: type = expr;` constants (literals, basic arithmetic/logic/bitwise ops, earlier `const` paths) and compiler-native `#[derive(Copy, Eq, Ord, Hash, Debug, Default)]`. Real-world programs also benefit from user-extensible serialization/codegen, `const fn`, and `@(const N: usize)` const generics for fixed arrays `[T; N]`.
* **Candidate Paths:**
  * **Typed Source Generators (Roslyn-style):** Run post-typecheck over a read-only semantic model and emit `.brl` / trait `impl`s attached to `#[...]` attributes, preserving LL(1) parsing.
  * **`comptime` Evaluation + Static Reflection (Zig / C++26 style):** Evaluate a deterministic, sandboxed subset of Beryl MIR over nominal types, fields, variants, and `#[...]` attributes alongside typed `const fn` / `@(const N: usize)` parameters.
* **Beryl-Specific Constraints to Preserve:**
  1. **Context-free parsing:** No token-rewriting syntax macros inside expressions/types that break `v1`'s LL(1)/LL(2) + Pratt grammar.
  2. **Semantic type visibility & ownership tiers:** Codegen must respect `Copy`/`Clone` bounds, affine move-state, and inline vs. `boxed`/`remote` layout.
* **Status:** Deferred post-`v1` (Phases 1–3 use simple `const` + compiler-native `#[derive]`).

---

## ~~5. Zero-Copy Slices & Views (`str`, `[T]`, `StaticString`) Without Lifetimes~~ *(Resolved — `StaticString` `.rodata` literals, `remote` parameter/local borrow views `str` and `[T]`/`mut [T]`, and `Arc@(String)` / `Arc@(Vec@(T))` when escaping shared ownership is needed; `ref@(anchors)` place-returns were removed with second-class places)*

---

## ~~6. Container Element Mutation (`v[i].field += 1`) & `IndexMut` Under MVS~~ *(Resolved — CPS projection traits + `with { ... }` block sugar; the interim anchored place-returns and `place::cast*` were removed with second-class places)*

---

## ~~7. Reference Cycles & `Weak` Handles Under `Rc` / Interior Mutability~~ *(Resolved)*

---

## ~~8. Perceus Refcount Atomicity & Cross-Thread `Send` Semantics~~ *(Resolved)*

---

## 9. Non-Unwinding `panic` & Resource/Lock Safety Across Tasks (`v2`)

* **Area:** [Types & Resources](./docs/types-and-resources.md#5-error-handling-v1--concurrency--v2-scope)
* **Context:** `v1` defines an aborting `panic` that terminates without unwinding. Aborting an OS process reclaims all handles cleanly, whereas aborting a lightweight **task** or fiber without running `Drop::drop` would leak OS handles (`OwnedStmt`, `BufferedFile`, `CString`) and leave shared `Mutex`es permanently locked or un-poisoned.
* **Question:** Should `panic` always abort the entire process (never task-isolated), or will `v2` task isolation require panic-time `Drop` cleanup/unwinding or strict supervisor/resource-scope boundaries?
* **Status:** Deferred to `v2` alongside concurrency design.

---

## 10. Dynamic Dispatch (`dyn Trait`) & Existentials

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types-generics--dyn-trait) · [Syntax & Grammar](./docs/syntax-and-grammar.md#21-lexical-tokens--keywords) · [Generics Codegen (#1)](#1-post-v1-generics-codegen-value-witness-tables--pod-canon)
* **Context:** `v0.3` locks a Phase 3 `dyn Trait` baseline using a 2-word `{ data, vtable }` fat pointer with monomorphized vtables/thunks (`Box@(dyn Trait)`, `Rc@(dyn Trait)`, `Arc@(dyn Trait)`, and optional borrowed `d: dyn Trait` parameter views); the grammar landed on 2026-12-10 (`dyn_type = "dyn" trait_bounds`, reusing the existing `trait_bounds` production, with `"dyn"` promoted from `KW_RESERVED` to a hard keyword — see Syntax & Grammar §2). Several key details remain open before Phase 3 implementation:
* **Questions:**
  1. **Bare `dyn Trait` default vs. smart-pointer wrapped:** Should bare `dyn Trait` require an explicit pointer/view wrapper (`Box@(dyn Trait)` / `Arc@(dyn Trait)` / borrowed `d: dyn Trait`), or should bare `dyn Trait` default to an owning `Box`/`Rc` handle alongside non-escaping borrowed parameter views?
  2. **Generic method dispatch on `dyn Trait`:** Static monomorphized vtables cannot hold unbounded generic methods (`fn map@(U)(self, ...)`). Should `dyn Trait` forbid generic methods in `v1` (requiring VWTs later) or restrict them to explicit witness-passed subsets?
  3. **Object safety & `+ Send` bounds:** Finalize object-safety rules (`mut self` / `move self` on `Box@(dyn Trait)` vs. shared `Arc@(dyn Trait)`) and `dyn Trait + Send` / `+ Sync` ergonomics.
* **Status:** Open before Phase 3 traits implementation. **Grammar resolved (2026-12-10):** `dyn_type = "dyn" trait_bounds` makes `dyn Trait` and `dyn Trait + Send` parseable in `v1`. Remaining: `data` semantics (Q1, to be settled together with the extern ABI / layout rules), generic method dispatch (Q2), and object-safety/`Send` rules (Q3).

---

## 11. Trait Coherence: Orphan Rules & `Copy` Fast-Path Specialization

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types-generics--dyn-trait) · [Unsafe & FFI](./docs/unsafe-and-ffi.md#4-perceus-rc-rct-dup-ptrwith_--coreintrinsics)
* **Context:** `impl Trait for Type` anchors coherence on the implemented type and trait pair. Internal `core::intrinsics::is_copy` handles `memcpy`/`memcmp` fast paths inside `core`/`std` containers (`Vec`, `Slice`) in `v1`, but two broader coherence questions remain:
  1. **Orphan boundary:** Strict Rust-style orphan rules preserve global cross-package coherence at the cost of newtype boilerplate, whereas ML/F#/Swift-style extensions relax coherence or allow scoped conformances.
  2. **User-facing `Copy` specialization:** Should Beryl expose bounded/compiler-blessed specialization beyond `core::intrinsics::is_copy` while keeping user traits non-overlapping?
* **Status:** Open before Phase 3 trait resolution.

---

## ~~12. Package/Crate Model, Visibility Granularity (`pub(pkg)`), & Separate Compilation~~ *(Resolved)*

---

## ~~13. Closure `mut`-Capture Semantics & Early Iteration/Inference Ergonomics~~ *(Resolved)*

---

## ~~14. Nullable Place-Returns (`-> ?ref T` / `-> ?mut T` vs. `Option@(ref T)`)~~ *(Superseded — `ref`/`mut` type constructors were removed with second-class places; fallible lookups now use CPS `try_modify` / `try_with_mut`)*

* **Status:** Superseded; the premise (`Option@(ref T)` as the `v1` standard) no longer applies—borrowed parameter views cannot be stored in `Option`, and nullable-pointer sugar is inapplicable without place-returns. Fallible lookups use CPS `try_modify` / `try_with_mut`.

---

## 15. `v2` Language Extensions (`with Cap`, `async`/`gen`, GATs, Closure Kind Inference)

* **Area:** Language `v2` · [Syntax & Grammar](./docs/syntax-and-grammar.md) · [Types & Resources](./docs/types-and-resources.md#5-error-handling-v1--concurrency--v2-scope)
* **Context:** `v1` reserves grammar slots and keywords (`with` capability slot on `fn_sig`/`fn_type`, `async`/`await`, `gen`/`yield`, GAT `generic_params?` on associated types) while deferring implementation post-`v1`:
  1. **Tail-resumptive `with Cap` capabilities:** Hidden borrowed stack capability pointers (`with Cap1, Cap2`, `with handler { ... }`) scoped outside suspension points.
  2. **Stackless `async fn` & generic `gen fn`:** Shared zero-`Pin` MIR state-machine pass with deterministic `Drop` of live fields on future cancellation or early break.
  3. **GATs & automatic closure-kind inference:** Adding Generic Associated Types (`type Mapped@(U);`) and inferring `move` / `affine` on closures from expected types when unambiguous.
  4. **Post-`v1` `defer` / `errdefer` (Higher-RAII & `async` teardown):** `KW_RESERVED` reserves `"defer"` and `"errdefer"` (see `work-item-linearity.md` §4). Lower purely as HIR/CFG exit-edge rewrites for ad-hoc / multi-step fallible init and `v2` `async` cleanup where `with { ... }` cannot cross `.await` (`defer` keeps the binding borrowable and forbids moves out; `errdefer` runs only on `Err`/`?` exits and allows happy-path moves like `tx.commit()`).
* **Status:** Deferred to `v2`.

---

## 16. Narrow Implied Bounds on `impl` / `fn` Signatures (Post-`v1`)

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types-generics--dyn-trait) · [Generics Codegen (#1)](#1-post-v1-generics-codegen-value-witness-tables--pod-canon) · [Trait Coherence (#11)](#11-trait-coherence-orphan-rules--copy-fast-path-specialization)
* **Context:** `v1` requires explicit trait bounds on `impl` and `fn` headers (e.g., `T: Share`, `T: Freeze`, `K: Eq + Hash`) even when a `Type@(Args)` appearing in the signature already declares those bounds on its `type` definition. Repeating the same bounds across `type`, `impl`, and helper `fn` declarations adds boilerplate—especially on constrained generic containers and shared families—but requires no syntax changes to relax later.
* **Candidate Design (Backwards-Compatible Relaxation):**
  1. **Narrow scope:** Only inherit explicit `where` predicates written on the declaration header of `Type@(Args)` appearing in the `impl` / `fn` signature (no inference of bounds onto `type` declarations themselves from private fields).
  2. **Preconditions for smooth adoption:** Keep full declared predicates in frontend IR / `.bmeta`, and ensure future VWT witness sets (#1) and trait coherence / overlap checks (#11) operate on the effective predicate set (explicit + implied) rather than only syntactic `where` clauses.
  3. **Open sub-question:** Whether implied bounds should also cover mode-instantiation constraints (such as `Send + Sync` implied by `atomic` shared families) or remain limited to explicit declaration-header predicates.
* **Status:** Deferred post-`v1` (`v1` stays explicit; safe to relax backwards-compatibly without breaking existing code).
