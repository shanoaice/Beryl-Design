# Beryl

> **Status:** Early design & specification (`v0.1.4` spec). No compiler implementation exists yet — work is currently focused on language design and pre-Slice 1 specification.

Beryl (`.brl`) is a statically typed, functional-first, systems-capable programming language combining **ML/F# ergonomics** with **Rust-inspired type invariants**, **Perceus Reference Counting**, and **Mutable Value Semantics (MVS)** — with opt-in `affine`, `local`, and `fip`/`fbip` guarantees instead of mandatory lifetimes.

---

## Design Philosophy

Beryl targets the middle ground between Rust's compile-time rigor and the ergonomics of ML/F#/Swift. Instead of forcing every developer to prove aliasing invariants with lifetime parameters (`'a`) up front, Beryl defaults to safe, value-oriented reference counting and makes strict resource and performance constraints **opt-in**:

* **Expressive, decidable types:** Retains Rust's Algebraic Data Types (ADTs), coherent typeclasses (`trait`), associated types, and Generic Associated Types (GATs) while omitting lifetimes and full Higher-Kinded Types (HKTs).
* **Zero-cost resource discipline where it matters:** Opt-in `affine` types enable compile-time typestate, single-use tokens, and safe C FFI handles without a full borrow checker.
* **Explicit performance walls:** Opt-in `local` types and `fip`/`fbip` function modifiers statically catch accidental heap boxing, hidden copies (`dup`), and allocations on hot paths.
* **Parsing simplicity:** Every syntactic choice avoids C++-style context sensitivity (`@(...)` generics, `type` LL(1) dispatch, `fn(...)` closures). The parser never consults a symbol table or type checker.

---

## Syntax Taste

```text
extern "C" {
    type RawFile;
    fn c_write(f: RawFile, buf: Bytes) -> i32;
    fn c_fclose(f: RawFile) -> i32;
}

[<StackFirst; Derive(Copy, Eq, Debug)>]
type Result@(T: ?Dup, E: ?Dup) =
    | Ok(T)
    | Err(E)

affine type BufferedFile {
    raw: RawFile,
    buf: Bytes,
}

impl Drop for BufferedFile {
    fn drop(mut self) {
        if self.buf.len() > 0 {
            let _ = unsafe { c_write(self.raw, self.buf) };
        }
        unsafe { c_fclose(self.raw) };
    }
}

fip fn reverse_acc@(T)(move xs: List@(T), move acc: List@(T)) -> List@(T) {
    match move xs {
        Nil => acc,
        Cons(h, t) => reverse_acc(move t, Cons(h, acc)),
    }
}
```

For a fuller end-to-end example covering C FFI, typestate queries, `affine` resources, `local` views, and `fip` pipelines, see [examples/sample-sqlite.brl](./examples/sample-sqlite.brl).

---

## Documentation Map

| Document | Scope | Status |
| --- | --- | --- |
| [docs/memory-and-ownership.md](./docs/memory-and-ownership.md) | Perceus RC + MVS, places vs. temporaries, parameter modes, `match` ownership, `affine`, `[<StackFirst>]`, `local`, `fip`/`fbip` | Core Draft |
| [docs/types-and-resources.md](./docs/types-and-resources.md) | Traits, GATs, `Dup` & `Global` bounds, `[<Derive>]`, auto traits, deterministic `Drop`, v1 error handling | Core Draft |
| [docs/unsafe-and-ffi.md](./docs/unsafe-and-ffi.md) | `unsafe` boundary, `forget`/`zeroed`, raw pointers (`*T`/`*mut T`), `RcRaw`, `extern "C"`, opaque-call rule | Core Draft |
| [docs/syntax-and-grammar.md](./docs/syntax-and-grammar.md) | Keyword/attribute split, delimiter choices, lexical tokens, full EBNF (`v1-alpha.2`), Pratt precedence, parser notes | Slice 1 Target |
| [docs/compiler-architecture.md](./docs/compiler-architecture.md) | Progressive build slices (1–5), CFG MIR discipline, Cranelift/LLVM backend options | Plan Draft |
| [OPEN_QUESTIONS.md](./OPEN_QUESTIONS.md) | Unresolved codegen, MVS views/mutation, RC atomicity/cycles, traits/packages, metaprogramming, and v2 effects/panic debates | Active Debates |

---

## Implementation Roadmap (Summary)

Beryl's advanced guarantees layer orthogonally over a small functional-RC core in five slices (detailed in [docs/compiler-architecture.md](./docs/compiler-architecture.md)):

1. **Slice 1:** Full LL(1)/LL(2) + Pratt parser and core functional runtime (ADTs, `match`, closures, basic Perceus `dup`/`drop`).
2. **Slice 2:** MVS (`mut`/`move` + CoW), `Drop::drop` teardown ordering, raw pointers, and `extern "C"` FFI.
3. **Slice 3:** CFG ownership / definite-initialization pass and `affine` single-ownership verification.
4. **Slice 4:** Traits, GATs, `[<Derive>]`, structural auto traits (`Send`, `Dup`, `Global`), and `RcRaw@(T: ?Dup)`.
5. **Slice 5:** `[<StackFirst>]`, `local` escape checks, Perceus cell reuse, and `fip`/`fbip` verification.

## License

This repository uses two different licenses depending on the content:

* **Design & Documentation (`docs/`, `README.md`):** Licensed under the
  [Creative Commons Attribution-ShareAlike 4.0 International License](LICENSE-CC-BY-SA) (CC BY-SA 4.0).
* **Code & Examples (`src/`, `examples/`):** Licensed under the
  [Apache License, Version 2.0](LICENSE-APACHE) (Apache-2.0).

Unless explicitly stated otherwise, **all code snippets and examples contained within
the documentation** are also licensed under Apache-2.0.
