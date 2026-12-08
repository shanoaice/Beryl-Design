# Beryl

> **Status:** Language design & specification (`v0.3` spec). No compiler implementation exists yet — work is focused on finalizing the pre-Phase 1 specification.

Beryl (`.brl`) is a statically typed, systems-capable programming language combining **affine-by-default inline layout and lexical RAII (`Drop`)** with **explicit `Copy`/`Clone`**, **atomic `boxed type` CoW**, **first-class C FFI**, and **`remote` views + CPS `with { ... }` block sugar** — with **zero `'a` lifetime annotations**.

---

## Design Philosophy

Beryl targets the middle ground between Rust's compile-time rigor and lightweight lifetime-free ergonomics. Every `type` is affine (move-only) and inline by default, while sharing (`Rc`/`Arc`/`boxed type`), copying (`Copy`/`Clone`), and heap indirection (`Box`) are explicit:

* **Affine-by-default inline layout & lexical `Drop`:** Structs and enums lay out inline and move-only without RC headers; any non-`Copy` type can implement lexical RAII `Drop` (dropped in reverse declaration order at scope exit). `Copy` (`#[derive(Copy)]`) and `Clone` (`#[derive(Clone)]` or manual `impl Clone`) are explicit opt-ins.
* **Explicit heap & sharing primitives:** Unique `Box@(T)` (zero-header `*mut T`), unique `Vec`/`String` (`{ ptr, len, cap }`), non-atomic `Rc@(T)`, atomic `Arc@(T)` (e.g. `Arc@(String)` or `Arc@(Mutex@(String))` across threads), and opt-in atomic `boxed type` CoW structs/enums (also usable for recursive ADTs).
* **Zero `'a` lifetimes via parameter modes, `remote` views & CPS:** Reads and last-use moves are silent; cloning (`.clone()`) and mutating free arguments (`mut`) are explicit. Non-escaping `remote` views (`str`, `[T]`, `mut [T]`), `StaticString` literals, `Fn`/`FnMut`/`FnOnce` closures, and CPS projections (`v[i].field += 1`, `v[a..b]`, `*x`, `with { let! ...; for! ...; |> }`) provide zero-overhead borrowing and scoped locks without `'a` lifetime parameters.
* **Parsing simplicity:** Every syntactic choice avoids C++-style context sensitivity (`@(...)` generics, `type` LL(1)/LL(2) dispatch, `fn` / `move fn` closures). The parser never consults a symbol table or type checker.

---

## Common Misreadings

If you bring Rust / ML / earlier Beryl intuitions, keep these `v0.3` rules in mind:

| Intuition | Beryl reality |
| :--- | :--- |
| Types are `Clone`/`Dup` or RC-boxed by default | Every `type` (including `extern type`) is **inline and affine (move-only)** by default; `Copy` and `Clone` are explicit opt-ins |
| A `fn(...)` closure can escape if captures permit | Borrowing `fn(...)` closures are **`remote` (non-escaping)**; owning 1st-class closures require `move fn(...)`, implementing `Fn`/`FnMut`/`FnOnce` |
| Reusing a value implicitly clones it | Reusing a still-live non-`Copy` place is a compile error; cloning requires an explicit `.clone()` |
| `!` marks a macro or the never type | `let!` / `for!` / `break!` / `continue!` mark `with { ... }` block-sugar escapes |
| An unmarked `x: T` parameter takes ownership | Unmarked parameters are **non-escaping reads**; the callee must `.clone()` (if `T: Clone`) to retain or return non-`Copy` values |
| `str` is an owned or RC string | `str` is a non-escaping `remote` UTF-8 borrow view (`{ ptr, len }`); `"..."` literals are `Copy` `StaticString`, and `String` is a unique `{ ptr, len, cap }` buffer (`Arc@(String)` for cross-thread sharing) |
| `unsafe` suspends checking | `unsafe` only opens raw pointers, `mem::forget`, and `core::intrinsics`; type checking, lexical `Drop`, and move-state checks always run |
| Numeric conversions are checked or implicit | No implicit conversions anywhere; `as` is primitive-only and silently truncates/saturates by design; fallible narrowing uses `TryFrom` + `?` |

---

## Syntax Taste

```text
extern "C" {
    #[derive(Copy)]
    type RawFile;
    fn c_write(f: RawFile, buf: *u8, len: usize) -> i32;
    fn c_fclose(f: RawFile) -> i32;
}

#[derive(Copy, Clone, Eq, Debug)]
type Result@(T, E) =
    | Ok(T)
    | Err(E)

type BufferedFile {
    raw: RawFile,
    buf: Vec@(u8),
}

impl Drop for BufferedFile {
    fn drop(mut self) {
        if self.buf.len() > 0 {
            let _ = unsafe { c_write(self.raw, self.buf.as_ptr(), self.buf.len()) };
        }
        unsafe { c_fclose(self.raw) };
    }
}

fn sum_scores(scores: [i32]) -> i32 {
    let mut total = 0;
    let mut i = 0;
    while i < scores.len() {
        total += scores[i];
        i += 1;
    }
    total
}
```

For a fuller end-to-end example covering C FFI, `CStr`/`CString`, `Rc@(DbConnInner)`, typestate queries, `with { for! ... }`, and `[T]` slice borrows, see [examples/sample-sqlite.brl](./examples/sample-sqlite.brl). For side-by-side Surface → HIR desugaring examples (`[]`, `with`, `if let!`, `for!`, `|>`), see [examples/desugaring-reference.md](./examples/desugaring-reference.md).

---

## Documentation Map

| Document | Scope | Status |
| :--- | :--- | :--- |
| [docs/memory-and-ownership.md](./docs/memory-and-ownership.md) | Affine-by-default inline layout, lexical RAII `Drop`, `Box`/`Rc`/`Arc`, atomic `boxed type` CoW, parameter modes, `match` ownership, `remote` views (`str`, `[T]`, `mut [T]`), CPS projections, `with { ... }`, `for!`/`\|>`, `Fn`/`FnMut`/`FnOnce` closures | Canonical Spec (`v0.3`) |
| [docs/types-and-resources.md](./docs/types-and-resources.md) | Traits & associated types, monomorphization & `dyn Trait`, `Fn*`/`Deref`/`Index`/`SliceRange`/`RangeBounds`/`PushStep*`, opt-in `Copy`/`Clone`, recursive indirection, `UnsafeCell`, `Send`/`Sync`, lexical `Drop`, `v1` errors/threads | Canonical Spec (`v0.3`) |
| [docs/unsafe-and-ffi.md](./docs/unsafe-and-ffi.md) | `unsafe` boundary, `forget`/`zeroed`, raw pointers (`*T`/`*mut T`), `Box`/`Rc`/`Arc`, `ptr::with_*` / `slice::with_raw*` & `core::intrinsics`, `CStr`/`CString`, `extern "C"`, lexical liveness | Canonical Spec (`v0.3`) |
| [docs/core-and-std.md](./docs/core-and-std.md) | `core` vs. `std` boundary, module/type/intrinsics inventory, and authoritative Auto-Trait & Layout Matrix (Single Source of Truth) | Canonical Spec (`v0.3`) |
| [docs/syntax-and-grammar.md](./docs/syntax-and-grammar.md) | Keyword/attribute boundary, delimiter choices, lexical tokens, full EBNF (`v0.3`), Pratt precedence, parser notes | Phase 1 Target (`v0.3`) |
| [docs/compiler-architecture.md](./docs/compiler-architecture.md) | Three-phase build plan with subdivided slices, parametric CFG MIR (`.bmir`), Cranelift Debug vs. LLVM Release, package separate compilation | Plan Draft (`v0.3`) |
| [OPEN_QUESTIONS.md](./OPEN_QUESTIONS.md) | Post-`v1` codegen/VWTs, `dyn Trait` details, metaprogramming/`const` generics, orphan rules & specialization, and `v2` concurrency/effects | Active Debates |

---

## Implementation Roadmap (Summary)

Beryl's guarantees layer cleanly in three phases (detailed in [docs/compiler-architecture.md](./docs/compiler-architecture.md)):

1. **Phase 1 — Foundation (judgment layer):** full LL(1)/LL(2) + Pratt parser and `with { ... }` / `for!` / `|>` HIR, parametric CFG MIR skeleton, type skeleton (affine default, `Copy`/`Clone` derives, `remote` checks), trait kernel (`Fn`/`FnMut`/`FnOnce` and CPS ops), plain `Send`/`Sync` auto-traits, and CFG move-state + `remote` provenance + lexical `Drop` skeleton. No runtime execution yet.
2. **Phase 2 — Runtime + standard library (written in Beryl):** lexical `Drop` elaboration, escaping `move` closures and `Box`, atomic `boxed type` CoW and `Rc`/`Arc`/`Weak`/`ArcWeak`, built-in CPS and unique container implementations (`Vec`/`Map`/`String`/`Slab`/`StaticString`/`str`), FFI (`extern "C"`, `CString`), and single-package monomorphization.
3. **Phase 3 — Scale-out:** `dyn Trait`, `.bmeta`/`.bmir` separate compilation, optional MIR beta-reduction, LLVM Release, and optional POD-Canon/VWT optimizations.

---

## License

This repository uses two different licenses depending on the content:

* **Design & Documentation (`docs/`, `README.md`):** Licensed under the
  [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE-CC-BY-SA) (CC BY-SA 4.0).
* **Code & Examples (`src/`, `examples/`):** Licensed under the
  [Apache License, Version 2.0](LICENSE-APACHE) (Apache-2.0).

Unless explicitly stated otherwise, **all code snippets and examples contained within
the documentation** are also licensed under Apache-2.0.
