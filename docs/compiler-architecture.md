# Compiler Architecture & Implementation Roadmap

> **Spec Version:** `v0.1.3` · **Status:** Plan Draft (Pre-Slice 1)
> **Scope:** Progressive build slices (1–5), up-front CFG MIR discipline, implementation language & codegen backend options, and backend-portability rules.
> **Related:** [Syntax & Grammar](./syntax-and-grammar.md) · [Memory & Ownership](./memory-and-ownership.md) · [Open Questions](../OPEN_QUESTIONS.md)

---

## 1. Progressive Build Slices

Because Beryl's advanced guarantees are designed as **orthogonal verification or optimization layers** over a small functional-RC core rather than entangled up front, the compiler can be built and divided among collaborators in five progressive slices:

1. **Slice 1 — Full Parser + Core Functional Runtime (Basic Perceus RC):**
   * Implement the entire context-free LL(1)/LL(2) + Pratt parser ([Syntax & Grammar](./syntax-and-grammar.md)) up front without needing typechecker feedback.
   * Build ADTs, `match`, functions, closures, and basic Perceus `dup`/`drop` insertion (deferring in-place reuse). This immediately yields a working, memory-safe ML/F#-style language.
2. **Slice 2 — MVS (`mut`/`move` + CoW), `Drop`, and C FFI:**
   * Add `mut` slot borrowing (in-place when `rc == 1`, CoW clone when `rc > 1`), `Drop::drop` teardown ordering, raw pointers (`*T`/`*mut T`, `&`/`&mut`/`*`), and `extern "C"` with the opaque-call liveness rule ([Unsafe & FFI](./unsafe-and-ffi.md)).
3. **Slice 3 — CFG Ownership Pass + `affine`:**
   * On the same CFG/MIR used for Perceus `dup`/`drop` insertion, enable move-state / definite-initialization tracking to enforce `affine` single-ownership and typestate transitions.
4. **Slice 4 — Traits, GATs, `[<Derive>]`, `?Dup`/`?Global`, and `RcRaw`:**
   * Add trait resolution, associated types/GATs, `[<Derive>]` synthesis, structural auto-traits (`Send`, `Dup`, `Global`), and `RcRaw@(T: ?Dup)` Perceus intrinsics for `std` containers/cells. *(See [Open Questions](../OPEN_QUESTIONS.md#1-generics-codegen-value-witness-tables-vs-monomorphization) on monomorphization vs. Value Witness Tables.)*
5. **Slice 5 — `[<StackFirst>]`, `local`, Perceus Reuse, and `fip`/`fbip`:**
   * Add `[<StackFirst>]` stack-unboxing hints, `local` escape checks, Perceus cell reuse, and `fip`/`fbip` verification. Because these refine **performance and static guarantees rather than observable program behavior**, valid `fip` programs already execute correctly on Slices 1–4 before the verifier or reuse pass exists.

---

## 2. Up-Front IR Discipline (Avoiding Rewrites Between Slices)

1. **Lower early to a small CFG MIR:** Represent functions as basic blocks with locals and explicit places rather than compiling straight from the AST — Perceus `dup`/`drop`, `affine` move-state checking, `?` early returns, and cell reuse all operate cleanly on CFG MIR.
2. **Preserve ownership forms from day one:** Keep places vs. temporaries ([Memory & Ownership](./memory-and-ownership.md#1-perceus-rc-and-mutable-value-semantics-mvs)) and `match` / `match mut` / `match move` explicit in both AST and MIR starting in Slice 1.
3. **Reserve metadata fields early:** Include placeholder fields (`effects` on `FnType`, ownership/escape flags on `Type` and `FnType`) in compiler IR structs from Slice 1 so later slices and v2 extensions plug in cleanly without sweeping refactors.

---

## 3. Implementation Language & Codegen Backend Options

* **Recommended — Rust + Cranelift (with optional LLVM later):**
  * **Compiler ergonomics & collaboration:** Algebraic `enum`s, exhaustive `match`, `Result`/`?`, and index-arena IRs (`Vec<BasicBlock>`, `LocalId`) fit Pratt parsing, trait resolution, Perceus `dup`/`drop` insertion, and CFG move-state passes cleanly, while Cargo and snapshot tests simplify team onboarding across OSes.
  * **Why Cranelift first (Slices 1–4):** Pure-Rust dependency (`cranelift`, `cranelift-object`, `cranelift-jit`) with zero C++ LLVM toolchain setup; CFG MIR lowers cleanly onto Cranelift SSA (`FunctionBuilder`), emits native `.o` files linkable via `cc` against `libc` / `libsqlite3` for `extern "C"`, and supports JIT specialization experiments.
  * **LLVM later (Slice 5+):** `inkwell` / `llvm-sys` remains an option when `-O2`/`-O3` optimizations, aggressive generic inlining, or full DWARF debug info become priorities.
* **Alternative — OCaml:**
  * **Strengths:** Ideal ergonomics for pure-PL passes (type inference, pattern-match compilation, and Perceus AST/IR rewrites).
  * **Trade-offs:** No native Cranelift support, higher LLVM C++ binding/toolchain friction on collaborator machines, and smaller typical team familiarity compared to Rust.
* **Backend-portability discipline:**
  1. **Lower self-tail-recursive `fip` calls into MIR loops** before codegen so zero-stack-growth tail recursion works identically on Cranelift without depending on backend tail-call guarantees.
  2. **Keep codegen behind one thin MIR boundary** (lowered CFG MIR + runtime `alloc`/`free`/`panic` hooks) so swapping Cranelift for LLVM later leaves parsing, typechecking, Perceus, and `affine`/`fip` verification untouched.

---

## 4. Package Model, Visibility & Separate Compilation

* **Package as compilation & coherence unit:** Each package is one root file (`lib.brl` / `main.brl`) plus its `mod` tree, compiled together as a single unit (no C-style header files). Visibility has three tiers: module-private (default), `pub(pkg)` (package-internal, keeping `"pkg"` contextual inside `pub(...)`), and `pub` (exported API).
* **Two-artifact separate compilation (Slice 4+):**
  1. **Native object / archive (`.o` / `.a`):** Compiled once upstream for all non-generic functions, non-generic `Drop::drop` / `Send::mark_mt` / trait `impl`s, and static persistent constants (`rc_word == 0`).
  2. **Package metadata + exported Typed MIR (`.bmeta` / `.bmir`):** Carries `pub` symbols, type layouts and auto-trait/tier summaries (`Copy`, `affine`, `local`, `[<StackFirst>]`, `Dup`, `Global`, `Send`, `Drop`), `pub` trait `impl` tables, and already-typechecked/Perceus-checked Typed CFG MIR for `pub` generics and `[<Inline>]` functions (enabling `v1` monomorphization without re-parsing upstream source). Non-generic cross-package `fip` calls verify against exported signatures alone.
* **Rollout:** Slices 1–3 compile single-package/workspace units directly into CFG MIR → `.o` (preserving `vis = Private | PubPkg | Pub` in AST/HIR); Slice 4 introduces `.bmeta`/`.bmir` serialization for `core`/`std` and external packages.
