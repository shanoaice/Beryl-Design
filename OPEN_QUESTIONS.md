# Open Design Questions

> Active architectural debates, deferred decisions, and v2 design considerations for Beryl. Resolved items should be folded into the relevant spec under [docs/](./docs/) and archived or removed here.

---

## 1. Generics Codegen: Value Witness Tables vs. Monomorphization

* **Area:** [Types & Resources](./docs/types-and-resources.md) · [Compiler Architecture (Slice 4)](./docs/compiler-architecture.md#1-progressive-build-slices)
* **Context:** Beryl's surface language targets dictionary-compatible trait semantics (coherent traits, post-typecheck erasure of associated types and GATs, no Rust `dyn`-compatibility or `Sized` restrictions). However, pure uniform-word dictionary passing has known friction with Beryl's memory tiers:
  1. **Unboxed / headerless / stack values:** `[<StackFirst>]` (especially under `fip`), `Copy` structs, headerless `affine` values, and `?Global` `local` values do not share a uniform boxed Perceus RC cell layout.
  2. **Implicit value witnesses:** Even unconstrained generics (e.g., `fn swap@(T)(mut a: T, mut b: T)` or `[<StackFirst>] Result@(T: ?Dup, E: ?Dup)`) require size, alignment, `move`, `drop`, and `dup` (when `T: Dup`) operations—not just user-declared trait vtables.
* **Candidate Paths:**
  * **Option A — Swift-style Value Witness Tables (VWTs):** Pass VWTs alongside trait dictionaries, manipulating unboxed values by runtime stride/offset and passing `?Global` borrows by stack-slot pointer + witness.
  * **Option B — Monomorphization for `v1`:** Compile `v1` generics via monomorphization for zero-overhead unboxed/`fip` execution while keeping surface type rules dictionary-compatible for future JIT/witness-table compilation.
* **Status:** Open before Slice 4 codegen (Option B is the provisional path for `v1`).

---

## 2. Concurrency & Effects (v2): Algebraic Effects vs. `async`/`await`

* **Area:** Language v2 · [Syntax & Grammar](./docs/syntax-and-grammar.md) · [Compiler Architecture](./docs/compiler-architecture.md#2-up-front-ir-discipline-avoiding-rewrites-between-slices)
* **Context:** `v1` deliberately ships with value-based `Result@(T, E)` and no concurrency syntax to keep prototype scope manageable, while preparing for a `v2` decision between **Koka-style algebraic effects** and **dedicated `async`/`await`**.
* **Architectural Interactions to Resolve in `v2`:**
  * **`affine` types and `Drop` require one-shot continuations:** Multi-shot continuations (calling `resume` more than once) duplicate live stack frames, breaking `affine` uniqueness and causing double-`Drop` bugs. Any effect system added to Beryl must type `resume` as an **`affine` function** (one-shot only, like OCaml 5); dropping an unused `resume` (e.g., on an aborting exception effect) must deterministically run `Drop::drop` on all suspended locals.
  * **`local` types:** Allowed across tail-resumptive effects (which run directly on the current stack), but forbidden from remaining live across suspending effects that heap-capture the continuation.
  * **`fip` / `fbip` functions:** Suspending effects allocate continuation frames and must be rejected inside `fip`. Pure code and non-allocating tail-resumptive effects remain legal.
  * **`extern` C FFI:** Continuations cannot suspend or abort across foreign C stack frames; callbacks handed to C must be pure or tail-resumptive.
* **Backend Trade-Off:**
  * **Full Algebraic Effects (Koka-style):** Unifies `async`, generators, dependency injection, and effect-polymorphic HOFs (eliminating `map` vs. `try_map`) via row polymorphism and evidence passing. However, general suspending effects require either a whole-program CPS transform or segmented/fiber stacks in the runtime.
  * **Dedicated `async`/`await` (Rust-style):** Compiles locally into state machines with zero runtime stack switching and straightforward C FFI interoperability, at the cost of function coloring and keeping `try_*` combinators for `Result`.
* **v1 Future-Proofing Hooks Already Built In:**
  1. **Reserved keywords:** `effect`, `handle`, `with`, `async`, and `await` are already rejected as identifiers by the `v1` lexer.
  2. **Clean grammar extension slots:** `fn_sig` and `fn_type` terminate cleanly after `-> type`, leaving an LL(1) slot for `( "with" effect_row )?`, while `effect` and `handle` mirror existing `trait` and `match` rules.
  3. **IR readiness:** Reserve an `effects` field (defaulting to empty/pure) on the internal `FnType` struct in the `v1` type checker so adding effect rows later does not force sweeping refactors across type-checking passes.
* **Status:** Deferred to `v2`.

---

## 3. `?Global` Adoption Boundary in `core`/`std`

* **Area:** [Types & Resources](./docs/types-and-resources.md)
* **Context:** `?Global` allows borrow-only generic functions (`io::println@(T: ?Global + Debug)`, `assert_eq`) to accept `local` arguments. However, like Rust's `?Sized`, `?Global` can exert viral signature pressure across generic wrappers and traits if overused.
* **Question:** Which `core`/`std` APIs and traits genuinely need `?Global` in `v1` vs. keeping the default `Global` bound to preserve clean signatures?
* **Status:** Open; evaluate as `core`/`std` APIs are drafted in Slices 4–5.

---

## 4. Compile-Time Computation & Code Generation (Metaprogramming)

* **Area:** [Syntax & Grammar](./docs/syntax-and-grammar.md) · [Types & Resources](./docs/types-and-resources.md) · [Compiler Architecture](./docs/compiler-architecture.md)
* **Context:** `v1` currently keeps compile-time synthesis minimal via compiler-native `[<Derive(Copy, Eq, Ord, Hash, Debug, Default)>]` during type checking, avoiding a general macro engine. However, real-world programs have legitimate needs for user-extensible compile-time computation and boilerplate generation—most prominently **hassle-free data serialization / deserialization** (e.g., JSON, binary codecs, SQL row mapping), alongside compile-time validation (format strings, regex/SQL checks), static lookup tables, and FFI bindings.
* **Candidate Paths:**
  * **Option A — Procedural Macros vs. Typed Source Generators (Rust `proc_macro` vs. C# Roslyn Source Generators):**
    * *Syntactic `proc_macro`s (Rust-style):* Operate on raw token streams before type checking. Because they lack resolved field types, `Dup`/`Global` bounds, and custom attributes' semantic context, they struggle to produce Beryl's "Perfect Derive" bounds, encourage unhygienic/opaque syntax extensions that threaten Beryl's strictly context-free LL(1)/LL(2) parser, and require compiling/running host macro binaries.
    * *Typed Source Generators (Roslyn-style):* Run after name/type resolution over a read-only semantic model and emit clean `.brl` code (or trait `impl`s) attached to `[<...>]` attributes. Preserves LL(1) parsing and gains full type/attribute visibility, though it still introduces an external generator execution model, build-graph ordering, and IDE incremental-caching complexity.
  * **Option B — Type-Level Metaprogramming (Haskell `Generic`/`TypeFamilies`, Scala 2 `Shapeless`/implicits):**
    * Encodes structural recursion and compile-time logic inside typeclass/implicit resolution.
    * **Likely to be avoided:** Directly conflicts with Beryl's goal of keeping traits coherent, first-order (no HKTs), and fast/decidable to type-check with clear diagnostics.
  * **Option C — `comptime` Evaluation + Static Reflection (Zig `comptime` / C++26 static reflection):**
    * Evaluates a deterministic subset of Beryl at compile time alongside typed reflection over nominal types, fields, enum variants, and `[<...>]` attributes (e.g., `[<Rename("...")>]` or codec tags), generating trait implementations, constants, or specialized code without a separate macro language or host-plugin ABI.
    * *Trade-offs:* Requires embedding a deterministic MIR/bytecode interpreter (handling Perceus/MVS semantics or a pure value subset) and strict sandboxing (no arbitrary I/O or `extern "C"` calls at compile time). Also interacts with [Question #1](#1-generics-codegen-value-witness-tables-vs-monomorphization): Zig-style duck-typed `comptime` generics lean heavily toward full monomorphization, whereas C++26-style typed static reflection / explicit code synthesis can coexist better with dictionary/witness-table compilation and separate compilation.
* **Beryl-Specific Constraints to Preserve:**
  1. **Context-free parsing:** Whatever mechanism is chosen must not introduce token-rewriting syntax macros inside expressions/types that violate `v1`'s LL(1)/LL(2) + Pratt grammar. (Note that `v1` already supports `[<...>]` `attr_block`s on types, struct fields, and enum variants.)
  2. **Semantic type visibility & ownership tiers:** Serialization and codegen must inspect resolved types and generate code compatible with `Dup`/`Global` bounds, `affine` moves, `local` zero-copy views, and `fip`/`[<StackFirst>]` hot paths.
  3. **Deterministic builds & IDE ergonomics:** Avoid arbitrary compile-time filesystem/network side effects and heavy macro-crate build bottlenecks.
* **Status:** Open (deferred post-`v1`; Slices 1–4 rely exclusively on compiler-native `[<Derive>]` synthesis).

---

## 5. Zero-Copy Slices & Views (`str`, `Slice@(T)`) Without Lifetimes

* **Area:** [Memory & Ownership](./docs/memory-and-ownership.md) · [Syntax & Grammar](./docs/syntax-and-grammar.md) · [Sample SQLite Pipeline](./examples/sample-sqlite.brl)
* **Context:** Beryl eliminates first-class `&T`/`&mut T` references and lifetime annotations, while `local` types cannot escape into heap structures or function return values. This leaves an open ergonomic gap for zero-copy string/buffer slicing (`str`, `Slice@(T)`), parser combinators (`fn split_token(s: str) -> (str, str)`), and pull-based iterators (`Iterator::next`)—whereas [sample-sqlite.brl](./examples/sample-sqlite.brl) currently leans on `path.as_cstr()` (`CStr`) and callback-based `for_each_row(..., local fn(RowView))`.
* **Candidate Paths:**
  * **Option A — RC-backed fat slices (Swift/Koka style):** Represent slices as `{ owner_rc, ptr, len }`, performing an $O(1)$ RC bump on creation so views can be freely returned and stored without lifetimes. Trade-off: adds RC header/bump overhead and does not cover `affine` or `local` backing buffers (nor zero-alloc `fip` returns).
  * **Option B — CPS / callback-first APIs:** Standardize on internal iteration (`for_each`, `with_slice(local fn(LocalSlice))`) using stack-only `local` views. Zero RC cost and works uniformly over `affine`/`local` buffers, at the expense of pull-based iterator ergonomics unless `v2` adds one-shot generators/effects.
  * **Option C — Scoped/anchored `local` returns (OxCaml / Hylo style):** Permit functions to return a `local` view implicitly tied to an input borrow parameter without exposing general `'a` lifetime parameters.
* **Status:** Open before `core`/`std` string and collection design (Slices 2–5).

---

## 6. Container Element Mutation (`v[i].field += 1`) & `IndexMut` Under MVS

* **Area:** [Memory & Ownership](./docs/memory-and-ownership.md) · [Unsafe & FFI](./docs/unsafe-and-ffi.md#4-perceus-rc-intrinsics-rcrawt-dup) · [Syntax & Grammar](./docs/syntax-and-grammar.md)
* **Context:** [Syntax & Grammar](./docs/syntax-and-grammar.md) includes `[expr]` indexing and compound assignment (`=`, `+=`, `-=`), and `Vec@(T: ?Dup)` relies on `RcRaw` with CoW on `mut` resize/push. Because Beryl forbids returning `&mut T` references, Rust's `IndexMut::index_mut(&mut self, i) -> &mut T` cannot be written directly—and for `Vec@(affine)`, extracting, mutating, and reinserting an element is awkward without leaving temporary holes.
* **Candidate Paths:**
  * **Option A — Built-in compiler place projections:** Support `v[i].field += 1` natively for built-in arrays, slices, and `Vec`, keeping `v1` simple while leaving user-defined containers (`Map`, custom slabs) without `IndexMut` parity.
  * **Option B — Hylo/Swift-style `mutate` / subscript accessors:** Allow special projector methods to yield an exclusive `mut` slot to the caller for the duration of one expression/statement without exposing first-class `&mut T` values.
  * **Option C — Closure-based update APIs:** Use explicit mutating callbacks (`vec.update_at(i, local fn(mut x) => ...)`, `map.entry(k, ...)`), staying minimal and consistent with Beryl's `for_each_row` idiom.
* **Status:** Open before `std` collection traits and Slice 2/4 `Vec`/`Map` design.

---

## ~~7. Reference Cycles & `Weak` Handles Under `RcRaw` / Interior Mutability~~ *(Resolved)*

---

## ~~8. Perceus Refcount Atomicity & Cross-Thread `Send` Semantics~~ *(Resolved)*

---

## 9. Non-Unwinding `panic` & Resource/Lock Safety Across Tasks (`v2`)

* **Area:** [Types & Resources](./docs/types-and-resources.md#5-error-handling-v1) · [Concurrency & Effects (#2)](#2-concurrency--effects-v2-algebraic-effects-vs-asyncawait)
* **Context:** `v1` defines an aborting `panic` that terminates *"the process/task without unwinding"*. Aborting an OS process reclaims all handles cleanly, whereas aborting a lightweight **task** or fiber without running `Drop::drop` would leak `affine` OS handles (`OwnedStmt`, `BufferedFile`) and leave shared `Mutex`es permanently locked or un-poisoned.
* **Question:** Should `panic` always abort the entire process (never task-isolated), or will `v2` task isolation require panic-time `Drop` cleanup/unwinding or strict supervisor/resource-scope boundaries?
* **Status:** Deferred to `v2` alongside concurrency design.

---

## 10. Dynamic Dispatch (`dyn Trait`) & Existentials

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types--gats) · [Syntax & Grammar](./docs/syntax-and-grammar.md#23-generics-bounds--types) · [Generics Codegen (#1)](#1-generics-codegen-value-witness-tables-vs-monomorphization)
* **Context:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types--gats) records the provisional Slice 4 baseline for `dyn Trait` (`{ data, vtable }` 2-word fat-pointer value with `drop`/`dup`/`cow_clone`/`mark_mt` witnesses, and `"dyn"` is now reserved in `KW_RESERVED`). However, two key ergonomic and codegen questions remain open:
* **Questions:**
  1. **Generic method dispatch on `dyn Trait`:** Static vtables cannot hold unbounded monomorphizations of generic trait methods (`fn map@(U)(self, ...)`). Should `dyn Trait` support generic methods via Value Witness Tables (unifying with [Question #1](#1-generics-codegen-value-witness-tables-vs-monomorphization)), disallow them on `dyn Trait`, or restrict them to explicit witness-passed subsets?
  2. **Tiered `dyn` bounds:** Finalize syntax and rules for `dyn Trait + ?Dup` (`affine` payloads), `dyn Trait + Send`, and non-escaping `local dyn Trait` stack borrows.
* **Status:** Open before Slice 4 traits implementation (`"dyn"` reserved in `v1` lexer).

---

## 11. Trait Coherence: Orphan Rules & `Copy` Fast-Path Specialization

* **Area:** [Types & Resources](./docs/types-and-resources.md#1-traits-associated-types--gats) · [Syntax & Grammar](./docs/syntax-and-grammar.md#26-key-parser-implementation-notes)
* **Context:** `impl Trait for Type` anchors coherence on the implemented type and trait pair. Two practical tensions remain unresolved:
  1. **Orphan boundary:** Strict Rust-style orphan rules preserve global cross-package coherence but force newtype boilerplate when connecting third-party types and traits, whereas ML/F#/Swift-style extensions relax coherence or allow scoped conformances.
  2. **Specialization for `Copy` / `fip` fast paths:** Even without general C++/Rust specialization, `std` containers (`Vec::dup`, slice copying, `Eq`) face significant performance cliffs if they cannot select `memcpy`/`memcmp` fast paths when `T: Copy` over generic `T: Dup` element loops.
* **Question:** How strict should Beryl's package orphan rule be, and should Beryl permit bounded/compiler-blessed specialization (e.g., `Copy` fast paths) while keeping user traits strictly non-overlapping?
* **Status:** Open before Slice 4 trait resolution and `core`/`std` container implementation.

---

## ~~12. Package/Crate Model, Visibility Granularity (`pub(pkg)`), & Separate Compilation~~ *(Resolved)*

---

## ~~13. Closure `mut`-Capture Semantics & Early Iteration/Inference Ergonomics~~ *(Resolved)*
