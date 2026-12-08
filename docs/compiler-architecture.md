# Compiler Architecture & Implementation Roadmap

> **Spec Version:** `v0.3` · **Status:** Plan Draft (Pre-Phase 1)
> **Scope:** Three-phase build plan with subdivided slices, up-front parametric CFG MIR discipline, Cranelift Debug vs. LLVM Release backend split, and package separate compilation.
> **Related:** [Syntax & Grammar](./syntax-and-grammar.md) · [Memory & Ownership](./memory-and-ownership.md) · [Types & Resources](./types-and-resources.md) · [Open Questions](../OPEN_QUESTIONS.md)

---

## 1. Build Plan: Three Phases, Subdivided Slices

The compiler is built in three phases. **Phase 1 freezes every ownership judgment** (move-only default, `Copy`/`Clone` derives, auto-traits, CFG move-state + lexical `Drop` elaboration, `remote` provenance, trait kernel, CFG MIR shape); **Phase 2 executes** (`Drop` runtime, `Box`/`Rc`/`Arc`/atomic `boxed`, standard library written in Beryl, FFI); **Phase 3 scales out** (dynamic dispatch, separate compilation, optimizations). Each phase is subdivided into small slices with monotonic dependencies—no slice consumes a feature declared in a later slice.

### Phase 1 — Foundation (judgment layer; no runtime execution)

1. **1.1 Parser & HIR:** the entire context-free LL(1)/LL(2) + Pratt parser ([Syntax & Grammar](./syntax-and-grammar.md)) with no typechecker feedback; `with { ... }` sugar (`let!`, `if let!`, `match!`, `for! ... in ...`, `|>`, `break!`, `continue!`, `'lbl:` labels) lowered to `__WithExit` / `LoopCtrl` + stack slots in HIR.
2. **1.2 Parametric CFG MIR skeleton:** small parametric CFG MIR (`.bmir`) with explicit places vs. temporaries, three `match` ownership modes, and `v2` metadata fields reserved from day one (§2). No concrete layouts baked in.
3. **1.3 Type skeleton & derives:** inline non-recursive `type`s, generic declarations (affine by default, no `?Dup`), `remote` type checks, recursive indirection check (`boxed`/`Box`/`Rc`/`Arc`/`Vec`), and opt-in `#[derive(Copy, Clone)]` synthesis.
4. **1.4 Trait kernel:** trait declarations, ordinary associated types (GATs deferred post-`v1`), `Fn` / `FnMut` / `FnOnce` call traits + anonymous closure struct generation, bounds checking, inherent/trait method resolution, non-overlapping `impl` checking. The six CPS trait signatures in `core::ops` (`Deref`/`DerefMut`/`Index`/`IndexMut`/`SliceRange`/`SliceRangeMut`) type-check against this kernel.
5. **1.5 Auto-trait derivation:** plain marker `Send` / `Sync` derivation and `UnsafeCell` `interior` propagation (zero `mark_mt` synthesis).
6. **1.6 CFG move-state, `remote` provenance & lexical `Drop` skeleton:** definite-initialization / move-invalidation dataflow, parameter-mode checking (`x: T` / `mut x: T` / unmarked move sinks), intra-procedural `remote` provenance freezing (for `str`, `[T]`, `remote type`, and borrowing closures), and reverse-declaration lexical `Drop` placement (with drop flags only on path-dependent moves).

*Exit criterion:* `core::ops` CPS signatures, closure traits, and a user-written `Index` impl type-check; inline/`Copy` programs run end-to-end.

### Phase 2 — Runtime + Standard Library (written in Beryl)

Standard-library types are implemented **in Beryl** on top of the Phase 1 kernel—the compiler punches holes only for the minimal primitive set (`UnsafeCell`, `PhantomData`, `Never`, `StaticString`/`str` views, `boxed type` atomic CoW, and `core::intrinsics::{is_copy, size_of, align_of}`). Container semantics (`Box`, `Rc`, `Arc`, `Vec`, `String`, `Map`, `Slab`, `Cell`, `RefCell`, `Mutex`) live cleanly in `std` with ordinary `impl Drop` and `impl Clone`.

7. **2.1 `Drop` & move elaboration:** execute lexical scope-exit `Drop` in reverse declaration order (including deterministic drops on `?` early returns), skipping moved-out slots.
8. **2.2 Escaping `move` closures & `Box`:** 1st-class anonymous closure structs and 1-word zero-header `Box@(T)`.
9. **2.3 Atomic `boxed type` CoW & `Rc`/`Arc`:** compiler-synthesized atomic `{ strong: AtomicUsize, payload: T }` CoW cells for `boxed type`, plus `std::rc::{Rc, Weak}` and `std::sync::{Arc, ArcWeak}`.
10. **2.4 Built-in CPS & container implementations:** `Deref`/`DerefMut` for `Box`/`Rc`/`Arc`, `Index`/`IndexMut`/`SliceRange`/`SliceRangeMut` for `Vec`/`Map`/`String`, `RangeBounds`, and generic `Fn*`-based `PushStep*`/`PullIter` iteration traits with `for_each`/`iter`—all written in Beryl.
11. **2.5 Containers, `remote` views, & interior mutability:** unique `{ ptr, len, cap }` `Vec`/`String`, `StaticString` literals, `str` / `[T]` / `mut [T]` `remote` views, `Map`/`Slab`, `Cell`/`RefCell`/`Mutex` over `UnsafeCell`, and `ptr::with_*` / `slice::with_raw*` primitives.
12. **2.6 FFI:** raw pointers (`*T`/`*mut T`, `&`/`&mut`/`*`), `CStr`/`CString` (`as_cstr`, `with_cstr`), `extern "C"`, and move-only default `extern type` ([Unsafe & FFI](./unsafe-and-ffi.md)).
13. **2.7 Basic monomorphization (single-package):** instantiate generics (including generic `F: Fn*` callbacks) directly into `.o`, without `.bmeta` serialization.

*Exit criterion:* the SQLite sample runs end-to-end (`db[id].rows[i]`, `with { let! ... }`, `for!` over Beryl containers, FFI calls).

### Phase 3 — Scale-Out (dynamic dispatch, separate compilation, optimization)

14. **3.1 `dyn Trait`:** 2-word `{ data, vtable }` baseline (`Box@(dyn Trait)`, `Rc@(dyn Trait)`, `Arc@(dyn Trait)`, borrowed `d: dyn Trait`)—settled with [Open Questions #10](../OPEN_QUESTIONS.md#10-dynamic-dispatch-dyn-trait--existentials).
15. **3.2 Separate compilation:** `.bmeta`/`.bmir` serialization (§4), cross-package monomorphization of `pub` generics, serialized type layouts (requires M-17 layout rules settled).
16. **3.3 MIR Inline Beta-Reduction Pass:** optional post-ownership inlining of `#[inline]` wrappers (`Index`, `Mutex::lock`, `for_each`) in Debug builds where unmonomorphized `dyn` or wrapper layers remain (§2.4).
17. **3.4 LLVM Release pipeline & optional POD-Canon/VWT optimizations** behind the parametric `.bmir` boundary.

---

## 2. Up-Front IR Discipline (Avoiding Rewrites Between Phases)

1. **Lower early to a small parametric CFG MIR (`.bmir`):** Represent functions as basic blocks with locals and explicit places rather than compiling straight from the AST—CFG move-state, lexical `Drop` elaboration, drop flags, `?` early returns, and `remote` provenance all operate cleanly on CFG MIR.
2. **Keep `.bmir` parametric (VWT-ready):** Do not bake concrete struct byte layouts or `mem::size_of@(T)()` into `.bmir`, keep traits first-order/VWT-compatible, and keep `core::intrinsics::is_copy` abstract in MIR so POD-Canon and Swift-style VWTs can be introduced later behind the MIR boundary without rewriting Phases 1–3.
3. **Preserve ownership forms from day one:** Keep places vs. temporaries, `match` / `match mut` / `match move`, and `with { ... }` HIR desugaring explicit starting in slice 1.2.
4. **Monomorphized `Fn*` + Optional MIR Beta-Reduction:** Because `Index`, `SliceRange`, `Deref`, `PushStep*`, and `Mutex::lock` take generic `F: FnOnce` / `F: FnMut` parameters, `v1` monomorphization compiles them directly to unboxed static calls with zero heap allocation and zero indirect `env_ptr` calls. A lightweight post-ownership **MIR Inline Beta-Reduction Pass** remains available in Phase 3 for `#[inline]` thin wrappers in Cranelift Debug builds without entangling ownership soundness.
5. **Reserve metadata fields early:** Include placeholder fields (`effects` / `with` capability slots, `async`/`gen` flags on `FnType`) in compiler IR structs from slice 1.2 so `v2` extensions plug in cleanly without sweeping refactors.

---

## 3. Implementation Language & Codegen Backend Split

* **Recommended — Rust + Cranelift (Debug, Phases 1–2) + LLVM (Release, Phase 3):**
  * **Compiler ergonomics & collaboration:** Algebraic `enum`s, exhaustive `match`, `Result`/`?`, and index-arena IRs (`Vec<BasicBlock>`, `LocalId`) fit Pratt parsing, trait resolution, CFG move-state, and lexical `Drop` passes cleanly, while Cargo and snapshot tests simplify team onboarding.
  * **Cranelift Debug builds (Phases 1–2):** Pure-Rust dependency (`cranelift`, `cranelift-object`, `cranelift-jit`) with zero C++ LLVM toolchain setup and fast compile times; CFG MIR lowers cleanly onto Cranelift SSA (`FunctionBuilder`) and emits native `.o` files linkable via `cc` against `libc` / `libsqlite3` for `extern "C"`.
  * **LLVM Release / `RelWithDebInfo` builds (Phase 3):** `inkwell` / `llvm-sys` inlines `#[inline]` wrappers (`Mutex::lock`, `RefCell::borrow_mut`, `Vec::for_each`), devirtualizes constant callbacks, and SROAs away `__WithExit` tags automatically. Builds remain strictly per-profile so Debug and Release only share the platform C ABI.
* **Backend-portability discipline:**
  1. **Lower self-tail calls into MIR loops** where appropriate before codegen so tail loops do not rely on backend TCO guarantees.
  2. **Keep codegen behind one thin MIR boundary** (lowered CFG MIR + runtime `alloc`/`free`/`panic` hooks) so swapping or splitting Cranelift and LLVM leaves parsing, typechecking, and move-state/`Drop` verification untouched.

---

## 4. Package Model, Visibility & Separate Compilation

* **Package as compilation & coherence unit:** Each package is one root file (`lib.brl` / `main.brl`) plus its `mod` tree, compiled together as a single unit (no C-style header files). Visibility has three tiers: module-private (default), `pub(pkg)` (package-internal, keeping `"pkg"` contextual inside `pub(...)`), and `pub` (exported API).
* **Two-artifact separate compilation (Phase 3):**
  1. **Native object / archive (`.o` / `.a`):** Compiled once upstream for all non-generic functions, non-generic `Drop::drop` / trait `impl`s, and static constants (`StaticString`).
  2. **Package metadata + exported Parametric Typed MIR (`.bmeta` / `.bmir`):** Carries `pub` symbols, type layouts and auto-trait/tier summaries (`Copy`, `Clone`, `boxed`, `remote`, `Send`, `Sync`, `Drop`), `pub` trait `impl` tables, and already-typechecked/move-checked parametric Typed CFG MIR for `pub` generics and `#[inline]` functions (enabling `v1` monomorphization without re-parsing upstream source).
* **Rollout:** Phases 1–2 compile single-package/workspace units directly into CFG MIR → `.o` (preserving `vis = Private | PubPkg | Pub` in AST/HIR); Phase 3 introduces `.bmeta`/`.bmir` serialization for `core`/`std` and external packages.
