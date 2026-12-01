# Beryl Language Design Specification (`v0.1.3`)

* **Codename:** Beryl
* **File Extension:** `.brl`
* **Paradigm:** Statically typed, functional-first, systems-capable (ML/F# ergonomics with Rust-inspired type invariants)
* **Memory Model:** Perceus Reference Counting + Mutable Value Semantics (MVS) with opt-in `affine`, `local`, and `fip`/`fbip` guarantees
* **Grammar Profile:** Strictly context-free; LL(1)/LL(2) recursive descent + Pratt expression parser

---

## 1. Design Philosophy

Beryl targets the middle ground between Rust’s compile-time rigor and the ergonomics of ML/F#/Swift. Instead of forcing every developer to prove aliasing invariants with lifetime parameters (`'a`) up front, Beryl defaults to safe, value-oriented reference counting and makes strict resource and performance constraints **opt-in**:

* **Expressive, decidable types:** Retains Rust’s Algebraic Data Types (ADTs), coherent typeclasses (`trait`), associated types, and Generic Associated Types (GATs) while omitting lifetimes and full Higher-Kinded Types (HKTs).
* **Zero-cost resource discipline where it matters:** Opt-in `affine` types enable compile-time typestate, single-use tokens, and safe C FFI handles without a full borrow checker.
* **Explicit performance walls:** Opt-in `local` types and `fip`/`fbip` function modifiers statically catch accidental heap boxing, hidden copies (`dup`), and allocations on hot paths.
* **Parsing simplicity:** Every syntactic choice avoids C++-style context sensitivity. The parser never consults a symbol table or type checker.

---

## 2. Memory Model, Ownership & Parameter Modes

### Perceus RC and Mutable Value Semantics (MVS)

Regular heap-allocated values are managed by **Perceus**, a precise, non-moving reference counting scheme with in-place memory reuse:

* **No observable pointer aliasing:** Values behave semantically like immutable values that can be mutated locally.
* **In-place mutation when unique:** Mutating a value with a reference count of 1 modifies it in place; mutating a shared value (reference count greater than 1) triggers Copy-on-Write (CoW).
* **In-place reuse:** Deconstructing a uniquely owned heap constructor in a `match` expression recycles its memory block directly for the next constructor of the same size.
* **No `Clone`-style explicit duplication for the common case:** Regular types are freely duplicable (`dup` in $O(1)$ for heap values). Explicit duplication of `affine` resources is forbidden (`dup` unavailable); bitwise-copyable data opts into the `Copy` tier via `[<Derive(Copy)>]` instead.
* **Places vs. temporaries:** A *place* is an existing variable or field path (`x`, `x.field`); a *temporary* is a literal, constructor, or call result (`Vec::new()`, `s.len()`, `x.dup()`). Only places can be silently shared, so only places need explicit handling:
  * **Explicit ownership boundaries (`foo(move <place>)`, `q.close!()`, `match move <place>`, `let mut b = move <place>`):** Non-`Copy` call/match moves require explicit `move` (or `!` on `move self`) because unmarked arguments/matches borrow. Creating a mutable binding from a place (`let mut b = <place>`) requires `move <place>` (zero `dup`, invalidates source) or `<place>.dup()` (explicit $O(1)$ share, making potential CoW visible in review); `Copy` types perform an implicit bitwise copy without invalidating the source (`move <copy-place>` is also accepted as a bitwise copy).
  * **Owned value sinks (constructors, struct literals, tuples/arrays, assignments, `return`, block/arm tails, and immutable `let b = <place>`):** Because these positions *always* take ownership of their inputs, a non-`Copy` place at its **last use** is moved implicitly with zero `dup` (legal for Regular RC, `affine`, and inside `fip`). If the place is used again later, Regular RC implicitly `dup`s in $O(1)$ (`let b = <place>` cannot CoW through an immutable handle), while `affine` and `fip` emit a compile error. Writing explicit `move <place>` in any sink is optional and forces source invalidation (guarding against accidental RC `dup`).
  * `foo(mut <place>)`: bare `mut` suffices — `mut` args borrow via slot pointer (zero RC ops, no new handle), so no fork occurs. CoW inside the callee iff already shared is defined semantics; the sharing always traces to an earlier explicit `.dup()`.
  * `let mut b = <temporary>` / `foo(move <temporary>)`: no marker needed. Consuming methods use postfix `!` (`query.close!()?`, invalidating the receiver; `query.dup().close!()` for a shared close).
  * `.dup()` is a builtin method on Regular RC types returning an owned temporary; `affine` types lack it (`dup` forbidden), `Copy` types don't need it.

### Parameter Passing Modes

Borrowing is a **parameter-passing mode**, never a first-class reference type. Because references cannot be stored in structs or returned from functions, lifetime annotations do not exist in Beryl.

| Mode | Syntax | Caller RC Ops | Regular (RC) Type | `affine` Type | `Copy` Type *(opt-in tier)* |
| --- | --- | --- | --- | --- | --- |
| **Immutable borrow** *(default)* | `x: T` | None | Zero-cost read; escapes via `dup` inside callee | Zero-cost read; cannot escape | Bitwise copy |
| **Mutable borrow** | `mut x: T` | Passes slot pointer | In-place if unique; CoW clone + `drop` if shared | Direct exclusive in-place mutation | Direct exclusive in-place mutation |
| **Owned move** | `move x: T` | Transfers slot ownership | Invalidates source place; zero-`dup` move | Invalidates source place; single-owner transfer | Bitwise copy (source stays usable) |

* At call sites, `mut` and `move` are written explicitly for non-receiver arguments (`write_all(mut file, buf)`), except `Copy` places may omit `move`. Method receivers use postfix `!` (`MOVE_SELF_BANG`) iff the callee takes `move self` (`query.close!()?` vs `file.write_all(buf)` for `self`/`mut self`, which stay unmarked). UFCS/path calls spell the receiver as an ordinary argument (`Query::close(move query)`). Omitting `!` on `move self`, or adding it on `self`/`mut self`, is a typecheck error.
* **Explicit `match` ownership:** `match` borrows the scrutinee (arms get read-only views), `match mut` mutably borrows (arms may mutate through `mut` bindings, CoW if shared), `match move` consumes it (arms own their bindings; the scrutinee is invalidated after, rebind-legal inside arms). The mode is always spelled at the header — never inferred from the scrutinee's binding — and per-binding `move`/`mut` pattern modifiers override within an arm. `match move` unlocks Perceus cell reuse; the other modes don't. `let`-destructuring follows the owned-value-sink rule (last-use move, or explicit `let ... = move <place>` to invalidate).
### Opt-In Ownership & Allocation Tiers

* **`affine type`:** Statically guarantees at most one owner (no reference count header; `dup` is forbidden). Verified by a post-typecheck CFG move-state / definite-initialization pass (shared with Perceus liveness and `drop` insertion) rather than a full borrow checker. Generic types/functions can accept `affine` arguments by opting out of the default `Dup` bound via `?Dup`.
* **`[<StackFirst>]` (Attribute):** Soft optimization hint instructing the compiler to allocate a non-recursive type or binding unboxed on the stack, automatically boxing to a Perceus heap cell only if it escapes.
* **`local type` (Keyword):** Strict stack-only type (analogous to C# `ref struct` or OxCaml `local`). Escaping into a heap structure, return value, or escaping closure is a compile error. Borrow-only generic functions can accept `local` arguments via `?Global` (see §3).
* **`fip` and `fbip` (Keywords):** Koka-style in-place verification modifiers on functions and higher-order function types (`fip fn(move T) -> T`). Inside a `fip` / `fbip` function, the compiler locally promotes `move` parameters to `affine` (forbidding silent `dup`), promotes `[<StackFirst>]` to `local` (forbidding silent boxing), verifies zero net fresh heap allocations (every constructor allocation must be paid for by a deconstructed constructor cell of matching size via `match move`), and enforces tail recursion for `fip` (while `fbip` permits non-tail stack recursion). Because `Result@(T, E)` is `[<StackFirst>]` (unboxed on the stack/in registers), `?` propagation incurs zero heap allocations as long as the error payload `E` and any non-trivial `Drop` run on the path are themselves non-allocating and `dup`-free; otherwise the function fails checking.

---

## 3. Type System, Traits & Deterministic Resource Management

### Traits, Associated Types & GATs

* Because lifetimes are absent, GATs behave as clean, first-order type families (`type Mapped@(U);`) without higher-ranked trait bounds (`for<'a>`).
* **Compilation strategy *(open codegen decision)*:** The surface language targets dictionary-compatible semantics (avoiding Rust’s `dyn`-compatibility and `Sized` restrictions, with coherent traits and post-typecheck erasure of associated types and GATs). Pure uniform-word dictionary passing has known friction with Beryl’s memory tiers that remains open to decide before codegen:
  1. **Unboxed / headerless / stack values:** `[<StackFirst>]` (especially under `fip`), `Copy` structs, headerless `affine` values, and `?Global` `local` values do not share a uniform boxed Perceus RC cell layout.
  2. **Implicit value witnesses:** Even unconstrained generics (e.g., `fn swap@(T)(mut a: T, mut b: T)` or `[<StackFirst>] Result@(T: ?Dup, E: ?Dup)`) require size, alignment, `move`, `drop`, and `dup` (when `T: Dup`) operations—not just user-declared trait vtables.
  3. **Candidate paths (deferred):** Either (a) pass Swift-style Value Witness Tables alongside trait dictionaries (manipulating unboxed values by runtime stride/offset and passing `?Global` borrows by stack-slot pointer + witness), or (b) compile `v1` generics via monomorphization for zero-overhead unboxed/`fip` execution while keeping the surface type rules dictionary-compatible for future JIT/witness-table compilation.

### Built-in Ownership Bounds (`Dup` & `Global`)

* **Default bounds (`T: Dup + Global`):** Unconstrained generic parameters default to regular, duplicable, heap-escapable types (`Dup + Global`), keeping standard collections (`List@(T)`, `Map@(K, V)`) free of bound clutter.
* **Structural propagation ("Perfect Derive" style):** `Dup` (violated by `affine type`) and `Global` (violated by `local type`) act as built-in structural auto-traits. Regular generic ADTs (`Result`, `Option`, tuples) satisfy `Dup`/`Global` iff all instantiated payload types do—so `Result@(Query@(Unbound), DbError)` automatically becomes `affine` (`!Dup`).
* **Opt-out bounds (`?Dup`, `?Global`):**
  * `T: ?Dup` (used on `Result@(T: ?Dup, E: ?Dup)`, `Option@(T: ?Dup)`, `mem::forget@(T: ?Dup)`) allows `affine` arguments; the body is checked under `affine` rules (no `dup`, must `move`).
  * `T: ?Global` (used on borrow-only utilities like `io::println@(T: ?Global + Debug)`, `assert_eq`) allows `local` arguments; the body is checked under `local` rules (borrowing and trait calls allowed; storing on the heap, capturing in non-`local` closures, or returning `T` rejected). Note: `?Global` can exert `?Sized`-like pressure on library signatures, so stdlib adoption should be limited to genuine borrow-only utilities.

### Structural Derives & Auto Traits

* **`[<Derive(Copy, Eq, Ord, Hash, Debug, Default)>]`:** Compiler-native synthesis during type checking—no procedural macro engine required. Because synthesis has full type information, it automatically generates "Perfect Derive" bounds based on actual field types rather than blindly constraining all generic parameters.
  * **`Copy` rules:** Built-in primitives (`i8`–`i64`, `u8`–`u64`, `isize`, `usize`, `f32`, `f64`, `bool`, `char`, `()`) are `Copy`; user structs/enums opt in via `[<Derive(Copy)>]` (including conditional Perfect Derive on generic wrappers like `Option@(T)` / `Result@(T, E)`). `Copy` implies unboxed value layout (no Perceus RC header, subsuming `[<StackFirst>]`) and `Dup + Global`; the compiler rejects `[<Derive(Copy)>]` on `affine`/`local` types, recursive definitions, types implementing `Drop`, or types containing Regular RC/`affine`/`local` fields.
* **Auto traits & `unsafe` opt-in:** Auto traits are declared via `[<Auto>] pub unsafe trait Send {}` (or safe `[<Auto>] trait ...`), opted out via `[<OptOut(Send)>]` (avoiding negative-impl grammar), and manually opted back in via `unsafe impl Send for Type {}` (or `unsafe impl@(T: Send) ...`; see §4 for `unsafe` obligations).
  * **Precedence:** An explicit `[<OptOut(T)>]` or explicit `(unsafe)? impl ... T for Type` replaces structural field-based derivation for `Type` (specifying both on the same type is a compile error). Otherwise, a nominal type satisfies an auto trait iff all its fields do.

### Deterministic `Drop`

Perceus’s precise, non-moving reference counting eliminates C#/.NET-style finalizer threads, `IDisposable` boilerplate, and `fixed` memory pinning.

* **`Drop` trait (`fn drop(mut self)`):**

1. `mut self` inside `Drop::drop` is strictly non-escaping (prevents object resurrection and recursive drops). User code cannot call `x.drop()` directly.
2. **Fixed teardown order:** `Drop::drop` runs first while all fields are alive; fields are then dropped in declaration order. Parent-child teardown safety is enforced by storing an owning (`dup`'d) RC handle to the parent wrapper inside the child struct — never a borrow — so the parent stays alive until all children drop; field declaration order then fixes the teardown sequence.
3. Types implementing `Drop` (or containing `Drop` fields) are excluded from Perceus’s in-place reuse pass.
4. Works uniformly for both `affine` types (drops at single owner’s last use) and shared RC types (drops synchronously when refcount hits 0).
5. Fallible teardown uses an explicit consuming method (`fn close(move self) -> Result@((), IoError)`) paired with `unsafe fn forget@(T: ?Dup)(move x: T)` to suppress the fallback destructor (see §4).

### Error Handling (v1)

Beryl avoids traditional stack-unwinding exceptions—which require landing pads, break `fip` zero-allocation guarantees, and cause undefined behavior across C FFI frames—in favor of a two-tier model:

1. **Recoverable errors:** Value-based, `[<StackFirst>]` `Result@(T, E)` with `?` postfix propagation (desugared directly into `match move` + early `return`, ensuring Perceus emits deterministic `drop` calls on error paths). Because `Result@(T, E)` is unboxed under `[<StackFirst>]`, `?` works directly inside `fip` / `fbip` functions with zero wrapper allocations whenever `E` and error-path `Drop` runs are themselves non-allocating.
2. **Unrecoverable bugs:** Aborting `panic` (prints diagnostics and terminates the process/task without unwinding).

---

## 4. Unsafe Beryl & C FFI

### Safety Boundary & Operations Requiring `unsafe`

* **Operations requiring an `unsafe { ... }` block (or `unsafe impl` item):**
  1. Calling an `unsafe fn` or an `unsafe fn(...)` function value (including `mem::forget` and `mem::zeroed`).
  2. Calling any `extern fn` (all foreign declarations are unsafe to invoke directly).
  3. Implementing an `unsafe trait` via `unsafe impl` (such as certifying `Send` for a wrapper over `!Send` FFI handles).
* **Explicit `unsafe` blocks inside `unsafe fn`:** An `unsafe fn` declaration marks a **caller precondition**, not an unchecked body—invoking `unsafe` or `extern` operations inside an `unsafe fn` still requires explicit `unsafe { ... }` blocks so the audited unsafe surface stays minimal.
* **What `unsafe` does *not* bypass:** `unsafe` never disables typechecking, Perceus `dup`/`drop` insertion, `affine` single-ownership checks (e.g., `unsafe { mem::forget(move self) }` still consumes `self`), `local` escape checks, or `fip` zero-allocation verification (`fip` code calling an `unsafe` helper requires an explicit `unsafe fip fn` contract).
* **Function-value coercions:** Safe `fn` coerces one-way to `unsafe fn` (`fn` ⊑ `unsafe fn`, symmetric with `fip` ⊑ `fbip` ⊑ `fn` in §6.3), while `unsafe fn` never coerces to safe `fn`.

### Resource-Suppression & Zero-Init Primitives

* **`unsafe fn forget@(T: ?Dup)(move x: T)`:** Suppresses `Drop` after explicit fallible teardown (`close`/`finalize`). Marked `unsafe` in Beryl (unlike Rust) because bypassing `Drop` on `affine` or FFI wrappers can leak OS resources or violate typestate and parent-teardown invariants.
* **`unsafe fn mem::zeroed@(T: Copy)()`:** Restricted to `T: Copy` (never zero-initializing a Perceus RC pointer) yet remains `unsafe` because all-zero bytes may still violate a `Copy` handle or enum invariant (e.g., a null C handle prior to initialization).

### C FFI (`extern type`, `extern fn`) & the Opaque-Call Rule

* **`extern type` representation & tier:** An `extern "C" { type Handle; }` declaration represents an opaque pointer-sized (`void*`-ABI) C handle with **no Perceus RC header** and **no `Drop`**. Bare `type Handle;` defaults to **`Copy`** (safe for `unsafe { mem::zeroed }`, `mut out: Handle` out-parameters as `void**`, pass-by-value `void*`, and reading inside `Drop::drop`); `affine type Handle;` and `local type Handle;` opt out of `Copy` for single-owner or callback-scoped raw handles.
* **`!Send` by default:** Every `extern type` implicitly opts out of `Send` (like raw pointers in Rust), so wrapper structs containing an `extern type` automatically become `!Send` unless a wrapper explicitly certifies thread safety with `unsafe impl Send for Wrapper {}`.
* **Opaque-call liveness rule:** A borrow passed across any boundary the compiler cannot fully analyze (`extern fn`, `unsafe fn`, dynamically dispatched `fn` value) stays live through return — the call itself counts as a use, so Perceus never sinks its `drop` into the call frame. Everywhere else last-use dropping and reuse are unaffected. Passing wrapper types to `extern fn` via default immutable borrow is therefore sound without `GC.KeepAlive` ceremony. Ownership transfer uses `forget`/paired release with `affine` wrappers; C-retained callbacks use an explicit anchor table (`anchor`/`unanchor!`: leak-on-miss, never UB) — no pinning required since Perceus is non-moving.

---

## 5. Syntax Design & Parsing Strategy

### Keyword vs. Attribute Boundary

Beryl stays keyword-light by separating **type-system contracts** from **metadata and hints**:

* **Keywords (hard & contextual):** Constructs that alter type compatibility, soundness, or function types (`type`, `trait`, `impl`, `fn`, `extern`, `unsafe`, `mut`, `move`, plus contextual `affine`, `local`, `fip`, `fbip` restricted strictly to declaration heads and function types).
* **Attributes (`[<Attr; Attr2(arg)>]`):** F#-style bracket attributes with semicolon composition for optimization hints (`[<StackFirst>]`, `[<Inline>]`), compiler derives (`[<Derive(Eq, Debug)>]`), auto-trait metadata (`[<Auto>]`, `[<OptOut(Send)>]`), and FFI linkage (`[<LinkName("...")>]`).

### Key Delimiter Choices

* **Generics (`@(...)`):** Sigil + parentheses (`Map@(String, i32)`) completely eliminates angle-bracket collisions with comparison operators and bit shifts, requiring no turbofish in expressions.
* **LL(1) `type` declarations:** A single `type` keyword dispatches strictly on 1 token of lookahead across unit structs (`;`), tuple structs (`(`), named structs (`{`), F#-style leading-pipe enums (`= | ...`), and type aliases (`= Type;`).
* **Closures (`fn(...)`):** Keyword-led `fn` closures (`fn(x) => x + 1`, `fip fn(move x: T) -> T { ... }`) are strictly LL(1), reuse parameter-list parsing, and match function type syntax 1-to-1. Moving an `affine` value into a closure promotes that closure instance to `affine` (callable at most once), and closures support safe one-way kind coercions (`fip` ⊑ `fbip` ⊑ `fn` ⊑ `local fn` ⊑ `local affine fn`, `fn` ⊑ `affine fn` ⊑ `local affine fn`, and `fn` ⊑ `unsafe fn`). Automatic closure-kind/mode inference is deferred post-`v1` as a backwards-compatible ergonomics addition.

### Syntax Taste (`example.brl`)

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

---

## 6. Formal EBNF Grammar (`v1-alpha.2`)

### 6.1 Lexical Tokens & Keywords

```ebnf
(* Hard Keywords *)
KW_HARD     = "type" | "trait" | "impl" | "fn" | "extern" | "unsafe"
            | "let" | "mut" | "move" | "pub" | "use" | "mod" | "where"
            | "if" | "else" | "match" | "while" | "loop" | "break" | "continue" | "return"
            | "true" | "false" | "self" | "Self" ;

(* Contextual Keywords — only recognized in declaration heads and fn types/closures *)
KW_CONTEXT  = "affine" | "local" | "fip" | "fbip" ;

(* Reserved for v2 — lexer rejects as identifiers to guarantee future compatibility *)
KW_RESERVED = "effect" | "handle" | "with" | "async" | "await" ;

(* Dedicated Multi-Character Delimiters *)
ATTR_OPEN   = "[<" ;
ATTR_CLOSE  = ">]" ;
ARROW       = "->" ;
FAT_ARROW   = "=>" ;
PATH_SEP    = "::" ;
(* Consuming-call marker: separate token, whitespace-insensitive; lexer munches `!=` first *)
MOVE_SELF_BANG = "!" ;

(* Literals & Identifiers *)
IDENT       = /[a-zA-Z_][a-zA-Z0-9_]*/ ;
INT_LIT     = /[0-9][0-9_]*/ | /0x[0-9a-fA-F_]+/ | /0b[01_]+/ ;
FLOAT_LIT   = /[0-9][0-9_]*\.[0-9][0-9_]*/ ;
STR_LIT     = /"([^"\\]|\\.)*"/ ;
CHAR_LIT    = /'([^'\\]|\\.)'/ ;

```

### 6.2 Program, Attributes & Top-Level Items

```ebnf
program         = item* EOF ;

attr_block      = "[<" attr ( ";" attr )* ";"? ">]" ;
attr            = path ( "(" attr_arg_list? ")" )? ;
attr_arg_list   = attr_arg ( "," attr_arg )* ","? ;
attr_arg        = ( IDENT "=" )? ( literal | path ) ;

vis             = "pub" ;

item            = attr_block* vis?
                  ( type_decl
                  | trait_decl
                  | impl_decl
                  | fn_decl
                  | extern_decl
                  | use_decl
                  | mod_decl ) ;

use_decl        = "use" path ( "::" ( "*" | "{" ident_list "}" ) )? ";" ;
mod_decl        = "mod" IDENT ( ";" | "{" item* "}" ) ;

(* Types: Strictly LL(1) across unit/tuple/named structs, enums, and aliases *)
type_mod        = "affine" | "local" ;
type_decl       = type_mod* "type" IDENT generic_params? where_clause? type_rhs ;

type_rhs        = ";"                           (* unit struct / ZST *)
                | "(" type_list? ")" ";"        (* tuple struct / newtype *)
                | "{" struct_fields? "}"        (* named struct *)
                | "=" ( enum_variants ";"?      (* enum / ADT: starts with '|' *)
                      | type ";" ) ;            (* type alias: starts with any type *)

struct_fields   = struct_field ( "," struct_field )* ","? ;
struct_field    = attr_block* vis? IDENT ":" type ;

enum_variants   = enum_variant+ ;
enum_variant    = "|" attr_block* IDENT
                  ( "(" type_list? ")"          (* tuple variant:  | Ok(T) *)
                  | "{" variant_fields? "}"     (* struct variant: | Move { x: i32 } *)
                  )? ;                          (* unit variant:   | Quit *)

variant_fields  = variant_field ( "," variant_field )* ","? ;
variant_field   = attr_block* IDENT ":" type ;

(* Traits & Associated Types / GATs *)
trait_decl      = "unsafe"? "trait" IDENT generic_params? where_clause? "{" trait_item* "}" ;
trait_item      = attr_block*
                  ( assoc_type_decl
                  | fn_sig ( ";" | block ) ) ;

assoc_type_decl = "type" IDENT generic_params? ( ":" trait_bounds )? ( "=" type )? ";" ;

(* Impls: `impl@(A) List@(A)` (inherent) vs `impl@(A) Display for List@(A)` (trait).
   After the first `type`, peek `"for"` vs `"{"`/`"where"` — LL(1), `for` is contextual.
   Assoc-type definitions allowed only in trait (`for`) impls. *)
impl_decl       = "unsafe"? "impl" generic_params? type ( "for" type )? where_clause? "{" impl_item* "}" ;
impl_item       = attr_block* vis?
                  ( assoc_type_def
                  | fn_decl ) ;

assoc_type_def  = "type" IDENT generic_params? "=" type ";" ;

(* Functions & FFI *)
fn_kind         = "affine" | "local" ;           (* closure value kind; repeatable, order-free *)
fn_mod          = "unsafe"
                | "fip"
                | "fbip"
                | fn_kind ;

fn_decl         = fn_sig block ;
fn_sig          = fn_mod* "fn" IDENT generic_params?
                  "(" param_list? ")"
                  ( "->" type )?
                  (* v2 hook: ( "with" effect_row )? *)
                  where_clause? ;

param_list      = param ( "," param )* ","? ;
param           = param_mode? "self"
                | param_mode? IDENT ":" type ;
param_mode      = "mut" | "move" ;              (* omitted = immutable borrow *)

extern_decl     = "extern" STR_LIT?
                  ( type_mod* "type" IDENT ";"
                  | fn_sig ";"
                  | "{" ( attr_block* ( type_mod* "type" IDENT ";" | fn_sig ";" ) )* "}" ) ;

```

### 6.3 Generics, Bounds & Types

```ebnf
generic_params  = "@(" generic_param ( "," generic_param )* ","? ")" ;
generic_param   = IDENT ( ":" trait_bounds )? ;

generic_args    = "@(" type_list? ")" ;

where_clause    = "where" where_pred ( "," where_pred )* ","? ;
where_pred      = type ":" trait_bounds ;
trait_bounds    = trait_bound ( "+" trait_bound )* ;
trait_bound     = "?"? type ;

type_list       = type ( "," type )* ","? ;
type            = fn_type
                | tuple_type
                | path_type
                | "Self"
                | "_" ;

(* Closure kind (`affine` = at most once, `local` = stack-only/non-escaping) is part of the
   type and spelled explicitly at BOTH the `fn_type` and the closure literal, with safe
   one-way coercions (`fip` ⊑ `fbip` ⊑ `fn` ⊑ `local fn` ⊑ `local affine fn`,
   `fn` ⊑ `affine fn` ⊑ `local affine fn`, and `fn` ⊑ `unsafe fn`; `local`→heap,
   `affine`→shared, and `unsafe`→safe remain errors).
   `fip`/`fbip` are orthogonal in-place verification modifiers, e.g. `fip fn(move T) -> T`.
   Future (post-v1): automatic closure-kind/mode inference from context may relax literal
   annotations without changing existing code behavior. *)
fn_type         = fn_mod* "fn" "(" fn_type_params? ")" ( "->" type )? ;
fn_type_params  = fn_type_param ( "," fn_type_param )* ","? ;
fn_type_param   = param_mode? type ;

tuple_type      = "(" ")"
                | "(" type "," ( type ( "," type )* ","? )? ")"
                | "(" type ")" ;

path_type       = path_segment ( "::" path_segment )* ;
path_segment    = IDENT generic_args? ;

```

### 6.4 Statements, Patterns & Expressions

```ebnf
block           = "{" stmt* expr? "}" ;

stmt            = attr_block*
                  ( let_stmt
                  | item
                  | expr_stmt ) ;

let_stmt        = "let" "mut"? pattern ( ":" type )? "=" expr ";" ;
expr_stmt       = expr_with_block ";"?
                | expr_without_block ";" ;

pattern         = "_"
                | literal
                | "mut"? IDENT ( "@" pattern )?
                | path ( "(" pattern_list? ")" | "{" field_pat_list? "}" )?
                | "(" pattern_list? ")" ;

pattern_list    = pattern ( "," pattern )* ","? ;
field_pat_list  = field_pat ( "," field_pat )* ","? ;
field_pat       = IDENT ( ":" pattern )? | ".." ;

expr            = expr_with_block
                | expr_without_block ;

expr_with_block = block
                | if_expr
                | match_expr
                | while_expr
                | loop_expr
                | "unsafe" block ;

if_expr         = "if" expr_no_struct block ( "else" ( if_expr | block ) )? ;
match_expr      = "match" ( "move" | "mut" )? expr_no_struct "{" match_arms? "}" ;
match_arms      = ( match_arm_block | match_arm_expr "," )*
                  ( match_arm_block | match_arm_expr ","? ) ;
match_arm_block = pattern ( "if" expr )? "=>" expr_with_block ","? ;
match_arm_expr  = pattern ( "if" expr )? "=>" expr_without_block ;

while_expr      = "while" expr_no_struct block ;
loop_expr       = "loop" block ;

(* Closures: `fn(x) => x + 1`, `local fn(x) => ...`, `affine fn[move t]() => ...`.
   Kind (`affine`/`local`/`fip`/`fbip`) is spelled on the literal and supports one-way
   upward coercion to a compatible expected `fn_type` (`fip` ⊑ `fbip` ⊑ `fn` ⊑ `local fn`
   ⊑ `local affine fn`, `fn` ⊑ `affine fn` ⊑ `local affine fn`, and `fn` ⊑ `unsafe fn`). Capture list is
   `move`-only: `move x` dups RC values / moves affine values (`move` of affine promotes
   the literal to `affine`/`local affine`). Auto-capture: `fn` dups RC, rejects affine/local
   capture; `local fn` borrows (incl. `mut`), rejects heap-escaping capture. Automatic kind
   inference (omitting `local`/`affine` when context determines it) is deferred post-v1. *)
closure_expr    = fn_mod* "fn" capture_list? "(" closure_params? ")"
                  ( "->" type block
                  | "=>" expr
                  | block ) ;

capture_list    = "[" capture_item ( "," capture_item )* ","? "]" ;
capture_item    = "move" IDENT ( "=" expr )? ;

closure_params  = closure_param ( "," closure_param )* ","? ;
closure_param   = param_mode? IDENT ( ":" type )? ;

expr_no_struct   = assign_expr_no_struct ;  (* `expr_without_block` minus struct literals; single Pratt function `parse_expr(allow_struct_lit: bool)`, headers pass `false` *)
expr_without_block = assign_expr ;

primary_expr    = literal
                | "self"
                | expr_path ( "{" field_init_list? "}" )?           (* path / variant / struct literal *)
                | "(" expr_list? ")"                                (* grouping / tuple *)
                | "[" expr_list? "]"                                (* array literal *)
                | closure_expr
                | "return" expr?
                | "break" expr?
                | "continue" ;

postfix_op      = "." IDENT MOVE_SELF_BANG? generic_args?  (* field access / method lookup; `!` iff `move self`, valid only when followed by a call *)
                | "." INT_LIT                   (* tuple indexing: t.0 *)
                | "(" call_arg_list? ")"        (* function / method call *)
                | "[" expr "]"                  (* indexing *)
                | "?" ;                         (* Result error propagation *)

call_arg_list   = call_arg ( "," call_arg )* ","? ;
call_arg        = param_mode? expr ;

field_init_list = field_init ( "," field_init )* ","? ;
field_init      = "move"? IDENT ( ":" expr )? ;

path            = IDENT ( "::" IDENT )* ;
expr_path       = expr_path_seg ( "::" expr_path_seg )* ;
expr_path_seg   = IDENT generic_args? ;
ident_list      = IDENT ( "," IDENT )* ","? ;
expr_list       = expr ( "," expr )* ","? ;
literal         = INT_LIT | FLOAT_LIT | STR_LIT | CHAR_LIT | "true" | "false" ;

```

### 6.5 Expression Precedence Table (Pratt Parser)

| Level | Operators | Fixity / Associativity |
| --- | --- | --- |
| 12 | `.field`, `.m!()`, `.0`, `(...)`, `[...]`, `?` | Postfix (left-to-right) |
| 11 | `-`, `!`, `~`, `move` | Prefix unary |
| 10 | `*`, `/`, `%` | Infix left |
| 9 | `+`, `-` | Infix left |
| 8 | `<<`, `>>` | Infix left |
| 7 | `&` | Infix left (bitwise AND) |
| 6 | `^` | Infix left (bitwise XOR) |
| 5 | `\|` | Infix left (bitwise OR) |
| 4 | `==`, `!=`, `<`, `<=`, `>`, `>=` | Non-associative |
| 3 | `&&` | Infix left (binds tighter than `\|\|`) |
| 2 | `\|\|` | Infix left |
| 1 | `=`, `+=`, `-=`, `*=`, `/=` | Infix right (assignment) |

### 6.6 Key Parser Implementation Notes

1. **Attributes on enum variants:** Placed *after* `|` (`| [<Deprecated>] Ping(u32)`) so any token other than `|` unambiguously terminates `enum_variants`.
2. **Nested `fn` vs. closure in blocks:** Factor `fn_mod* "fn"` first, then branch LL(1) on `IDENT` (local `fn_decl`) vs. `"["` or `"("` (`closure_expr`). In block/expression position, a leading `KW_CONTEXT` token (`affine`, `local`, `fip`, `fbip`) starts a modifier prefix only when followed across zero or more modifiers/`unsafe` by `fn` (or `type` for `affine`/`local`), leaving ordinary identifiers (`local + 1`, `fip(1)`) parsed as expressions.
3. **Struct literals in headers:** Pass `allow_struct_lit = false` into the Pratt parser for `if`, `while`, and `match` conditions so `if x == Point { ... }` does not greedily consume the block body.
4. **`impl` vs `impl-for`:** Parsed distinctly — presence of `for` selects trait impl before name resolution, fixing overload priority (inherent-first) and the coherence anchor (the type after `for`) at parse time. A typo'd trait name in `for` position fails as "no such trait"; an inherent block containing `type X = ...` is an error.
5. **`!` vs `!=` and `!` placement:** Lexer maximal-munches `!=` before `MOVE_SELF_BANG`; after `"." IDENT` the parser peeks `"!"` vs `"("`/generic-args (LL(1)). `!` is valid only on a method call whose declaration takes `move self` and only when a `"(" call_arg_list? ")"` postfix follows; otherwise a typecheck error ("add `!`" / "remove `!`").
6. **Left-factored `block` parsing:** Because `stmt` (`expr_stmt`) and the trailing `expr?` share `FIRST(expr)`, `parse_block` loops while `!at("}")`: after `[<`, `let`, or item starters, parse an expression `e` once; `;` commits `Stmt::Expr(e)`, `}` commits `e` as the block's tail expression, another token after `expr_with_block` commits `Stmt::Expr(e)` and continues, and anything else after `expr_without_block` is a syntax error.
7. **`match_arm` trailing commas:** Block-bodied arms (`expr_with_block`) make `,` optional; non-block arms (`expr_without_block`) require `,` unless immediately preceding `}`, preventing `0 => f \n (a, b) => g` from parsing `f(a, b)` as a call.
8. **Per-segment generics in `expr_path`:** `@` is not an expression operator, so `IDENT "@("` is LL(1) in expressions (`Map@(String, i32)::new()`, `List@(Record)::Nil`, `mem::zeroed@(RawDb)()`). `pattern` keeps plain `path` so `@` stays unambiguous for `x @ Pattern` bindings.
9. **`unsafe` dispatch in items and blocks:** `"unsafe"` peeks 1 token ahead (`"{"` -> `unsafe` block expression, `"trait"` -> `unsafe trait`, `"impl"` -> `unsafe impl`, `"fn"` or `fn_mod` -> `unsafe fn` / `unsafe` closure), remaining unambiguous inside block statements.
10. **`move` in expressions vs. headers/args:** `match_expr` and `call_arg` greedily consume their header/argument `"move"` in LL(1) before parsing subexpressions; elsewhere (`let`, assignments, `return`, `=>`, tuples, `field_init`), prefix `"move"` at Level 11 binds looser than `.field` (`move x.field` = `move (x.field)`), and semantic checking restricts `move` expressions to owned value sinks over places.

---

## 7. Future Considerations: Algebraic Effects & `async` (v2)

While v1 deliberately ships with value-based `Result@(T, E)` and no concurrency syntax to keep the prototype scope manageable, Beryl’s design is explicitly prepared for a v2 decision between **Koka-style algebraic effects** and **dedicated `async`/`await**`.

### Architectural Interactions to Resolve in v2

* **`affine` types and `Drop` require one-shot continuations:** Multi-shot continuations (calling `resume` more than once) duplicate live stack frames and would break `affine` uniqueness and cause double-`Drop` bugs. Any effect system added to Beryl must type `resume` as an **`affine` function** (one-shot only, like OCaml 5). Dropping an unused `resume` (e.g., on an aborting exception effect) will deterministically run `Drop::drop` on all suspended locals.
* **`local` types:** Allowed across tail-resumptive effects (which run directly on the current stack), but forbidden from remaining live across suspending effects that heap-capture the continuation.
* **`fip` / `fbip` functions:** Suspending effects allocate continuation frames and must be rejected inside `fip`. Pure code and non-allocating tail-resumptive effects remain legal.
* **`extern` C FFI:** Continuations cannot suspend or abort across foreign C stack frames; callbacks handed to C must be pure or tail-resumptive.

### Backend Trade-Off: Effects vs. `async`/`await`

* **Full Algebraic Effects (Koka-style):** Unifies `async`, generators, dependency injection, and effect-polymorphic HOFs (eliminating `map` vs. `try_map`) via row polymorphism and evidence passing. However, general suspending effects require either a whole-program CPS transform or segmented/fiber stacks in the runtime.
* **Dedicated `async`/`await` (Rust-style):** Compiles locally into state machines with zero runtime stack switching and straightforward C FFI interoperability, at the cost of function coloring and keeping `try_*` combinators for `Result`.

### v1 Future-Proofing Hooks Already Built In

1. **Reserved keywords:** `effect`, `handle`, `with`, `async`, and `await` are already rejected as identifiers by the v1 lexer.
2. **Clean grammar extension slots:** `fn_sig` and `fn_type` terminate cleanly after `-> type`, leaving an LL(1) slot for `( "with" effect_row )?`, while `effect` and `handle` mirror existing `trait` and `match` rules.
3. **IR readiness:** Reserve an `effects` field (defaulting to empty/pure) on the internal `FnType` struct in the v1 type checker so adding effect rows later does not force sweeping refactors across type-checking passes.

---

## 8. Implementation Roadmap & Compiler Architecture (Tiered Slices)

Because Beryl’s advanced guarantees are designed as **orthogonal verification or optimization layers** over a small functional-RC core rather than entangled up front, the compiler can be built and divided among collaborators in five progressive slices:

### Progressive Build Slices

1. **Slice 1 — Full Parser + Core Functional Runtime (Basic Perceus RC):**
   * Implement the entire context-free LL(1)/LL(2) + Pratt parser (§6) up front without needing typechecker feedback.
   * Build ADTs, `match`, functions, closures, and basic Perceus `dup`/`drop` insertion (deferring in-place reuse). This immediately yields a working, memory-safe ML/F#-style language.
2. **Slice 2 — MVS (`mut`/`move` + CoW), `Drop`, and C FFI:**
   * Add `mut` slot borrowing (in-place when `rc == 1`, CoW clone when `rc > 1`), `Drop::drop` teardown ordering, and `extern "C"` with the opaque-call liveness rule (§4).
3. **Slice 3 — CFG Ownership Pass + `affine`:**
   * On the same CFG/MIR used for Perceus `dup`/`drop` insertion, enable move-state / definite-initialization tracking to enforce `affine` single-ownership and typestate transitions.
4. **Slice 4 — Traits, GATs, `[<Derive>]`, and `?Dup`/`?Global`:**
   * Add trait resolution, associated types/GATs, `[<Derive>]` synthesis, and structural auto-traits (`Send`, `Dup`, `Global`). *(Compiling `v1` generics via monomorphization defers Value Witness Table codegen while preserving dictionary-compatible surface rules.)*
5. **Slice 5 — `[<StackFirst>]`, `local`, Perceus Reuse, and `fip`/`fbip`:**
   * Add `[<StackFirst>]` stack-unboxing hints, `local` escape checks, Perceus cell reuse, and `fip`/`fbip` verification. Because these refine **performance and static guarantees rather than observable program behavior**, valid `fip` programs already execute correctly on Slices 1–4 before the verifier or reuse pass exists.

### Up-Front IR Discipline (Avoiding Rewrites Between Slices)

1. **Lower early to a small CFG MIR:** Represent functions as basic blocks with locals and explicit places rather than compiling straight from the AST — Perceus `dup`/`drop`, `affine` move-state checking, `?` early returns, and cell reuse all operate cleanly on CFG MIR.
2. **Preserve ownership forms from day one:** Keep places vs. temporaries (§2) and `match` / `match mut` / `match move` explicit in both AST and MIR starting in Slice 1.
3. **Reserve metadata fields early:** Include placeholder fields (`effects` on `FnType`, ownership/escape flags on `Type` and `FnType`) in compiler IR structs from Slice 1 so later slices plug in cleanly without sweeping refactors.

### Implementation Language & Codegen Backend Options

* **Recommended — Rust + Cranelift (with optional LLVM later):**
  * **Compiler ergonomics & collaboration:** Algebraic `enum`s, exhaustive `match`, `Result`/`?`, and index-arena IRs (`Vec<BasicBlock>`, `LocalId`) fit Pratt parsing, trait resolution, Perceus `dup`/`drop` insertion, and CFG move-state passes cleanly, while Cargo and snapshot tests simplify team onboarding across OSes.
  * **Why Cranelift first (Slices 1–4):** Pure-Rust dependency (`cranelift`, `cranelift-object`, `cranelift-jit`) with zero C++ LLVM toolchain setup; CFG MIR lowers cleanly onto Cranelift SSA (`FunctionBuilder`), emits native `.o` files linkable via `cc` against `libc` / `libsqlite3` for `extern "C"`, and supports JIT specialization experiments (§3).
  * **LLVM later (Slice 5+):** `inkwell` / `llvm-sys` remains an option when `-O2`/`-O3` optimizations, aggressive generic inlining, or full DWARF debug info become priorities.
* **Alternative — OCaml:**
  * **Strengths:** Ideal ergonomics for pure-PL passes (type inference, pattern-match compilation, and Perceus AST/IR rewrites).
  * **Trade-offs:** No native Cranelift support, higher LLVM C++ binding/toolchain friction on collaborator machines, and smaller typical team familiarity compared to Rust.
* **Backend-portability discipline:**
  1. **Lower self-tail-recursive `fip` calls into MIR loops** before codegen so zero-stack-growth tail recursion works identically on Cranelift without depending on backend tail-call guarantees.
  2. **Keep codegen behind one thin MIR boundary** (lowered CFG MIR + runtime `alloc`/`free`/`panic` hooks) so swapping Cranelift for LLVM later leaves parsing, typechecking, Perceus, and `affine`/`fip` verification untouched.
