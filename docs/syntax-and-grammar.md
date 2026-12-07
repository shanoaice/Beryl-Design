# Syntax Design & Formal Grammar

> **Grammar Version:** `v1-alpha.2` · **Status:** Slice 1 Target (Strictly Context-Free LL(1)/LL(2) + Pratt)
> **Scope:** Keyword vs. attribute boundary, delimiter choices, lexical tokens, full EBNF grammar, Pratt precedence table, and parser implementation notes.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Compiler Architecture](./compiler-architecture.md) · [Sample SQLite Pipeline](../examples/sample-sqlite.brl)

---

## 1. Syntax Design & Parsing Strategy

Every syntactic choice avoids C++-style context sensitivity. The parser never consults a symbol table or type checker.

### Keyword vs. Attribute Boundary

Beryl stays keyword-light by separating **type-system contracts** from **metadata and hints**:

* **Keywords (hard & contextual):** Constructs that alter type compatibility, soundness, or function types (`type`, `trait`, `impl`, `fn`, `extern`, `unsafe`, `mut`, `move`, plus contextual `affine`, `local`, `fip`, `fbip` restricted strictly to declaration heads and function types).
* **Attributes (`[<Attr; Attr2(arg)>]`):** F#-style bracket attributes with semicolon composition for optimization hints (`[<StackFirst>]`, `[<Inline>]`), compiler derives (`[<Derive(Eq, Debug)>]`), auto-trait metadata (`[<Auto>]`, `[<OptOut(Send)>]`), and FFI layout/linkage (`[<ReprC>]`, `[<LinkName("...")>]`).

### Key Delimiter Choices

* **Generics (`@(...)`):** Sigil + parentheses (`Map@(String, i32)`) completely eliminates angle-bracket collisions with comparison operators and bit shifts, requiring no turbofish in expressions.
* **LL(1) `type` declarations:** A single `type` keyword dispatches strictly on 1 token of lookahead across unit structs (`;`), tuple structs (`(`), named structs (`{`), F#-style leading-pipe enums (`= | ...`), and type aliases (`= Type;`).
* **Closures (`fn(...)`):** Keyword-led `fn` closures (`fn(x) => x + 1`, `fip fn(move x: T) -> T { ... }`) are strictly LL(1), reuse parameter-list parsing, and match function type syntax 1-to-1. Moving an `affine` value into a closure promotes that closure instance to `affine` (callable at most once), and closures support safe one-way kind coercions (`fip` ⊑ `fbip` ⊑ `fn` ⊑ `local fn` ⊑ `local affine fn`, `fn` ⊑ `affine fn` ⊑ `local affine fn`, and `fn` ⊑ `unsafe fn`). Automatic closure-kind/mode inference is deferred post-`v1` as a backwards-compatible ergonomics addition.

---

## 2. Formal EBNF Grammar (`v1-alpha.2`)

### 2.1 Lexical Tokens & Keywords

```ebnf
(* Hard Keywords *)
KW_HARD     = "type" | "trait" | "impl" | "fn" | "extern" | "unsafe"
            | "let" | "mut" | "move" | "pub" | "use" | "mod" | "where"
            | "if" | "else" | "match" | "while" | "loop" | "break" | "continue" | "return"
            | "true" | "false" | "self" | "Self" ;

(* Contextual Keywords — only recognized in declaration heads and fn types/closures *)
KW_CONTEXT  = "affine" | "local" | "fip" | "fbip" ;

(* Reserved for v2 / future syntax — lexer rejects as identifiers (`"for"` is used in `impl_decl`, reserved against identifier use for future `for` loops) *)
KW_RESERVED = "effect" | "handle" | "with" | "async" | "await" | "for" | "dyn" ;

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

### 2.2 Program, Attributes & Top-Level Items

```ebnf
program         = item* EOF ;

attr_block      = "[<" attr ( ";" attr )* ";"? ">]" ;
attr            = path ( "(" attr_arg_list? ")" )? ;
attr_arg_list   = attr_arg ( "," attr_arg )* ","? ;
attr_arg        = ( IDENT "=" )? ( literal | path ) ;

vis             = "pub" ( "(" "pkg" ")" )? ;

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
   After the first `type`, peek `"for"` vs `"{"`/`"where"` — LL(1).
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

### 2.3 Generics, Bounds & Types

```ebnf
generic_params  = "@(" generic_param ( "," generic_param )* ","? ")" ;
generic_param   = IDENT ( ":" trait_bounds )? ;

generic_args    = "@(" type_list? ")" ;

where_clause    = "where" where_pred ( "," where_pred )* ","? ;
where_pred      = type ":" trait_bounds ;
trait_bounds    = trait_bound ( "+" trait_bound )* ;
trait_bound     = "?"? type ;

type_list       = type ( "," type )* ","? ;
type            = ptr_type
                | fn_type
                | tuple_type
                | path_type
                | "Self"
                | "_" ;

ptr_type        = "*" "mut"? type ;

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

### 2.4 Statements, Patterns & Expressions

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
   the literal to `affine`/`local affine`). Auto-capture: `fn` / `affine fn` capture outer
   bindings read-only (dups RC / copies `Copy`, rejects affine/local, and forbids mutating
   captured outer `let mut` bindings — use `local fn` or `Cell`/`RefCell`/`Mutex` instead;
   `[move x]` is read-only across `fn` calls and movable once inside `affine fn`); `local fn`
   borrows outer slots (incl. `mut`), rejecting heap-escaping capture. Automatic kind
   inference (omitting `local`/`affine` when context determines it) and `for` loops are deferred post-v1. *)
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

### 2.5 Expression Precedence Table (Pratt Parser)

| Level | Operators | Fixity / Associativity |
| --- | --- | --- |
| 12 | `.field`, `.m!()`, `.0`, `(...)`, `[...]`, `?` | Postfix (left-to-right) |
| 11 | `-`, `!`, `~`, `move`, `*`, `&`, `&mut` | Prefix unary |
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

### 2.6 Key Parser Implementation Notes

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
11. **Raw pointers & address-of (`*T`, `*mut T`, `*`, `&`, `&mut`):** In `type` position, `"*"` starts `ptr_type` unambiguously in LL(1) (`"mut"` cannot start `type`). In Pratt `nud` (Level 11), prefix `"*"` (dereference) and `"&" "mut"?` (address-of; `"mut"` cannot start an expression) are LL(1) and completely disjoint from infix `*` (Level 10) and `&` (Level 7) in `led`, binding looser than Level 12 `.field`/`[...]`/`(...)` so `&x.field` parses as `&(x.field)` and `*p.field` parses as `*(p.field)`. Semantic checking requires `unsafe` for `&`/`&mut` (places only) and `*`.
