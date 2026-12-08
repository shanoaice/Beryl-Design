# Syntax Design & Formal Grammar

> **Grammar Version:** `v0.3` · **Status:** Phase 1 Target (Strictly Context-Free LL(1)/LL(2) + Pratt)
> **Scope:** Keyword vs. attribute boundary, delimiter choices, lexical tokens, full EBNF grammar, Pratt precedence table, and parser implementation notes.
> **Related:** [Memory & Ownership](./memory-and-ownership.md) · [Types & Resources](./types-and-resources.md) · [Compiler Architecture](./compiler-architecture.md) · [Sample SQLite Pipeline](../examples/sample-sqlite.brl)

---

## 1. Syntax Design & Parsing Strategy

Every syntactic choice avoids C++-style context sensitivity. The parser never consults a symbol table or type checker.

### Keyword vs. Attribute Boundary

Beryl stays keyword-light by separating **type-system contracts** from **metadata and hints**:

* **Keywords (hard & contextual):** Constructs that alter type compatibility, ownership, or function/type contracts (`type`, `trait`, `impl`, `fn`, `extern`, `unsafe`, `const`, `mut`, `move`, `with`, plus contextual `boxed`/`remote` in type declaration heads, `clone` inside closure capture lists, and `in` inside `for! ... in ...`). `local`, `affine`, `fip`, and `fbip` are removed; `gen` and `yield` are reserved for `v2` alongside `async`, `await`, `effect`, and `handle`; `constexpr`, `consteval`, and `constinit` are reserved for future const-eval/reflection syntax.
* **Attributes (`#[attr; attr2(arg)]`):** Rust-style `#[...]` attributes with semicolon composition for optimization hints (`#[inline]`), compiler derives (`#[derive(Copy, Eq, Debug)]`), auto-trait metadata (`#[auto]`, `#[opt_out(Send)]`), and FFI layout/linkage (`#[repr(C)]`, `#[link_name("...")]`). Attribute names are lowercase directives; type/trait names in arguments keep PascalCase (`derive(Copy)`, `metadata(ExtraMetadataAttr)`).

### Key Delimiter Choices

* **Attributes (`#[...]`):** `#[` is a dedicated token (no whitespace between `#` and `[`), and `]` closes the block; this avoids angle-bracket delimiters entirely.
* **Generics (`@(...)`):** Sigil + parentheses (`Map@(String, i32)`, `mem::zeroed@(RawDb)()`) eliminate angle-bracket collisions with comparison operators and bit shifts in LL(1).
* **LL(1) `type` declarations:** A single `type` keyword dispatches strictly on 1 token of lookahead across unit structs (`;`), tuple structs (`(`), named structs (`{`), F#-style leading-pipe enums (`= | ...`), and type aliases (`= Type;`).
* **Closures (`fn(...)` / `move fn(...)`):** Borrowing `remote` closures use `fn(x) => x + 1`; owning 1st-class closures use `move fn[clone x](...) => ...` with explicit capture lists (`[move x]`, `[clone x]`, `[clone ..]`, `[name = expr]`), implementing `Fn`/`FnMut`/`FnOnce`. Captureless `fn(A) -> B` is a 1-word `Copy` code pointer.
* **`with { ... }` block sugar (`let!`, `for! ... in ...`, `break!`, `continue!`, `'lbl:`):** Linear HIR desugaring for scoped brackets (`Mutex::lock`, `RefCell::borrow_mut`, `for_each_row`) using attached keyword-bang tokens and `'lbl:` labels.

---

## 2. Formal EBNF Grammar (`v0.3`)

### 2.1 Lexical Tokens & Keywords

```ebnf
(* Hard Keywords *)
KW_HARD     = "type" | "trait" | "impl" | "fn" | "extern" | "unsafe" | "const"
            | "let" | "mut" | "move" | "pub" | "use" | "mod" | "where"
            | "with" | "if" | "else" | "match" | "while" | "loop"
            | "break" | "continue" | "return"
            | "true" | "false" | "self" | "Self" | "dyn" | "as" ;

(* Contextual Keywords:
   - `boxed` / `remote`: type declaration heads (`boxed type`, `remote type`)
   - `clone`: inside `capture_list` when followed by `IDENT` or `".."` (LL(2))
   - `in`: inside `for! pattern "in" ...` *)
KW_CONTEXT  = "boxed" | "remote" | "clone" | "in" ;

(* Reserved for v2 / future syntax — lexer rejects as identifiers (`"for"` is used in `impl_decl`, reserved for future `for` syntax; `"dyn"` was promoted to `KW` when `dyn_type` landed) *)
KW_RESERVED = "effect" | "handle" | "async" | "await" | "gen" | "yield" | "for"
            | "constexpr" | "consteval" | "constinit" ;
(* `constexpr` / `consteval` / `constinit`: post-v1 const-eval/reflection placeholders; promote to KW_HARD when a production lands. *)
(* Attached Keyword-Bang Tokens (no whitespace before `!`, matching `!=`) *)
LET_BANG      = "let!" ;
MATCH_BANG    = "match!" ;
FOR_BANG      = "for!" ;
BREAK_BANG    = "break!" ;
CONTINUE_BANG = "continue!" ;

(* Dedicated Multi-Character Delimiters & Operators — longest match wins:
   "<<=" > "<<" > "<=" > "<" · ">>=" > ">>" > ">=" > ">" ·
   "&&" > "&=" > "&" · "||" > "|=" > "|>" > "|" ·
   "==" > "=" · "!=" (beats attached "!" tokens) · "->" > "-" ·
   "+=" > "+" · "-=" > "-" · "*=" > "*" · "/=" > "/" · "%=" > "%" ·
   "..=" > ".." > TUPLE_INDEX > "." · "#[" *)
ATTR_OPEN   = "#[" ;   (* must be adjacent: a bare "#" is a lexical error; no inner "#![...]" in v0.2 *)
ARROW       = "->" ;
FAT_ARROW   = "=>" ;
PATH_SEP    = "::" ;
PIPE_GT     = "|>" ;
RANGE_INCL  = "..=" ;
RANGE       = ".." ;
SHL_ASSIGN  = "<<=" ;
SHR_ASSIGN  = ">>=" ;
SHL         = "<<" ;
SHR         = ">>" ;
EQ          = "==" ;
NE          = "!=" ;
LE          = "<=" ;
GE          = ">=" ;
AND_AND     = "&&" ;
OR_OR       = "||" ;
ADD_ASSIGN  = "+=" ;
SUB_ASSIGN  = "-=" ;
MUL_ASSIGN  = "*=" ;
DIV_ASSIGN  = "/=" ;
MOD_ASSIGN  = "%=" ;
AND_ASSIGN  = "&=" ;
XOR_ASSIGN  = "^=" ;
OR_ASSIGN   = "|=" ;

(* Single-Character Operators & Punctuation (no maximal-munch conflicts
   among themselves except as noted above) *)
SINGLE_CHAR_OPS = "<" | ">" | "=" | "+" | "-" | "*" | "/" | "%"
                | "!" | "~" | "^" | "|" | "&" | "?" | "." | ","
                | ";" | ":" | "(" | ")" | "[" | "]" | "{" | "}" ;

(* Tuple indexing — single lexer token (no whitespace between "." and the
   digits); longest-match at "." start over RANGE_INCL/RANGE/"." whenever
   the next character is a digit. Digit-start positions never compete:
   "1.0" lexes as FLOAT_LIT at "1", never as INT_LIT + TUPLE_INDEX. *)
TUPLE_INDEX = /\.[0-9]+/ ;

(* Literals, Labels & Identifiers *)
IDENT       = /[a-zA-Z_][a-zA-Z0-9_]*/ ;
INT_LIT     = /[0-9][0-9_]* ( [iu] (8|16|32|64|size) )? /
            | /0x[0-9a-fA-F_]+ ( [iu] (8|16|32|64|size) )? /
            | /0b[01_]+ ( [iu] (8|16|32|64|size) )? / ;
FLOAT_LIT   = /[0-9][0-9_]*\.[0-9][0-9_]* ([eE][+-]?[0-9][0-9_]*)? (f32|f64)? /
            | /[0-9][0-9_]* ([eE][+-]?[0-9][0-9_]*) (f32|f64)? / ;
            (* Underscores between digits in literals are ignored (Rust-style separators).
               An optional type suffix fixes the primitive type (i8..i64, u8..u64, isize, usize, f32, f64);
               unsuffixed literals default to i32 (integer) or f64 (floating-point). *)
CSTR_LIT    = /c"([^"\\]|\\.)*"/ ;             (* maximal-munch before IDENT *)
STR_LIT     = /"([^"\\]|\\.)*"/ ;
CHAR_LIT    = /'([^'\\]|\\.)'/ ;               (* matched before LABEL *)
LABEL       = /'[a-zA-Z_][a-zA-Z0-9_]*/ ;
```

### 2.2 Program, Attributes & Top-Level Items

```ebnf
program         = item* EOF ;

attr_block      = "#[" attr ( ";" attr )* ";"? "]" ;
attr            = path ( "(" attr_arg_list? ")" )? ;
attr_arg_list   = attr_arg ( "," attr_arg )* ","? ;
attr_arg        = ( IDENT "=" )? expr ;

vis             = "pub" ( "(" "pkg" ")" )? ;

item            = attr_block* vis?
                  ( type_decl
                  | const_decl
                  | trait_decl
                  | impl_decl
                  | fn_decl
                  | extern_decl
                  | use_decl
                  | mod_decl ) ;

use_decl        = "use" path ( "::" ( "*" | "{" ident_list "}" ) )? ";" ;
mod_decl        = "mod" IDENT ( ";" | "{" item* "}" ) ;

(* Simple v1 constants: restricted semantically to literals, basic arithmetic/logic/bitwise ops, and earlier `const` paths *)
const_decl      = "const" IDENT ":" type "=" expr ";" ;

(* Types: `type` dispatches LL(1) on ';', '(', '{', and LL(2) on '=' (enum vs alias).
   `boxed` (atomic RC+CoW) and `remote` (non-escaping view) are mutually exclusive. *)
type_mod        = "boxed" | "remote" ;
type_decl       = type_mod? "type" IDENT generic_params? where_clause? type_rhs ;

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

(* Traits & Associated Types (GAT `generic_params?` syntax retained as Phase 3+ / post-v1 hook) *)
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
fn_decl         = fn_sig block ;
fn_sig          = "unsafe"? "fn" IDENT generic_params?
                  "(" param_list? ")"
                  ( "->" type )?
                  (* v2 hook: ( "with" effect_row )? *)
                  where_clause? ;

param_list      = param ( "," param )* ","? ;
param           = param_mode? "self"
                | param_mode? IDENT ":" type ;
param_mode      = "mut" | "move" ;              (* omitted = immutable borrow *)

extern_decl     = "extern" STR_LIT?
                  ( "type" IDENT ";"
                  | fn_sig ";"
                  | "{" ( attr_block* ( "type" IDENT ";" | fn_sig ";" ) )* "}" ) ;
```

`attr_arg` reuses the expression grammar. In argument position the parser commits an `IDENT "="` prefix (LL(2)) as a named argument before Pratt parsing; assignment is Level 1 and is not const-evaluable, so the named-argument interpretation never competes with a valid attribute value. Arguments are interpreted per attribute: `repr` and `derive` read layout atoms and trait paths symbolically, while metadata and generator attributes require const-evaluable expressions checked after name and type resolution. Literals are the degenerate const-expression (`#[deprecated(since = "0.3")]`, `#[metadata(JsonOption::new(...))]`).

### 2.3 Generics, Bounds & Types

```ebnf
generic_params  = "@(" generic_param ( "," generic_param )* ","? ")" ;
generic_param   = IDENT ( ":" trait_bounds )? ;

generic_args    = "@(" type_list? ")" ;

where_clause    = "where" where_pred ( "," where_pred )* ","? ;
where_pred      = type ":" trait_bounds ;
trait_bounds    = trait_bound ( "+" trait_bound )* ;
trait_bound     = type ;

type_list       = type ( "," type )* ","? ;
type            = ptr_type
                | slice_or_array_type
                | dyn_type
                | fn_type
                | tuple_type
                | path_type
                | "!"
                | "Self"
                | "_" ;

ptr_type        = "*" "mut"? type ;

(* Slices `[T]` (parameter-only borrow view) and fixed arrays `[T; N]` — left-factored LL(1) *)
slice_or_array_type = "[" type ( ";" array_len )? "]" ;
array_len       = INT_LIT | path ;

(* Dynamic dispatch: `dyn` is a hard keyword, so `type` first-token dispatch stays LL(1);
   bounds reuse the generic `trait_bounds` production above. *)
dyn_type        = "dyn" trait_bounds ;

(* Captureless function pointer type `fn(A) -> B`; closure bounds use `Fn`/`FnMut`/`FnOnce`. *)
fn_type         = "unsafe"? "fn" "(" fn_type_params? ")"
                  ( "->" type )?
                  (* v2 hook: ( "with" effect_row )? *) ;
fn_type_params  = fn_type_param ( "," fn_type_param )* ","? ;
fn_type_param   = param_mode? ( IDENT ":" )? type ;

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
                | with_expr
                | for_bang_expr
                | match_bang_expr
                | "unsafe" block
                | LABEL ":" ( block | while_expr | loop_expr | with_expr | for_bang_expr ) ;

if_expr         = "if" ( "let" pattern "=" expr_no_struct | expr_no_struct ) block ( "else" ( if_expr | block ) )?
                | if_let_bang_stmt ;
match_expr      = "match" ( "move" | "mut" )? expr_no_struct "{" match_arms? "}" ;
match_bang_expr = "match!" expr_no_struct "{" match_arms? "}" ;
match_arms      = ( match_arm_block | match_arm_expr "," )*
                  ( match_arm_block | match_arm_expr ","? ) ;
match_arm_block = pattern ( "if" expr )? "=>" expr_with_block ","? ;
match_arm_expr  = pattern ( "if" expr )? "=>" expr_without_block ;

while_expr      = "while" expr_no_struct block ;
loop_expr       = "loop" block ;

(* `with { ... }` block sugar: `let!` allowed at top level of `with { ... }`;
   `for!` uses `expr_no_struct` so `expr { ... }` never parses as a struct literal.
   v2 hook: `with cap_expr { ... }` disambiguates from `with { ... }` in LL(1) by peeking `"{"`. *)
with_expr       = "with" "{" with_stmt* expr? "}" ;
with_stmt       = attr_block*
                  ( let_bang_stmt
                  | ( LABEL ":" )? for_bang_expr ";"?
                  | stmt ) ;
let_bang_stmt   = "let!" "mut"? pattern ( ":" type )? "=" expr ( "else" block )? ";" ;
if_let_bang_stmt = "if" "let!" "mut"? pattern ( ":" type )? "=" expr_no_struct block
                   ( "else" ( if_expr | block ) )? ;
for_bang_expr   = "for!" pattern "in" expr_no_struct block ;

(* Closures: `fn(x) => x + 1`, `move fn[clone x, ..]() => ...`.
   Bare `move` closures move non-Copy captures with no implicit `.clone()`;
   `[clone x]` / `[clone ..]` explicitly clones `Clone` captures; `[move z]` forces move;
   `[name = expr]` binds custom capture expressions. *)
closure_expr    = "unsafe"? "move"? "fn" capture_list? "(" closure_params? ")"
                  ( "->" type )? ( "=>" expr | block ) ;

capture_list    = "[" capture_item ( "," capture_item )* ","? "]" ;
capture_item    = "move" IDENT
                | "clone" ( IDENT | ".." )
                | IDENT "=" expr ;

closure_params  = closure_param ( "," closure_param )* ","? ;
closure_param   = param_mode? IDENT ( ":" type )? ;

expr_no_struct     = assign_expr_no_struct ;  (* single Pratt function `parse_expr(allow_struct_lit: bool)`, headers pass `false` *)
expr_without_block = assign_expr ;

primary_expr    = literal
                | "self"
                | expr_path ( "{" field_init_list? "}" )?           (* path / variant / struct literal *)
                | "(" expr_list? ")"                                (* grouping / tuple *)
                | "[" ( expr ";" array_len | expr_list? ) "]"       (* repeat array / array literal *)
                | closure_expr
                | "return" expr?
                | "break" LABEL? expr?
                | "break!" expr?
                | "continue" LABEL?
                | "continue!" ;

postfix_op      = "." IDENT generic_args?       (* field access / method lookup *)
                | TUPLE_INDEX                   (* tuple indexing: t.0 ; nested t.0.1 legal — see §2.1 *)
                | "(" call_arg_list? ")"        (* function / method call *)
                | "[" expr "]"                  (* indexing or range slicing *)
                | "?" ;                         (* Result error propagation *)

call_arg_list   = call_arg ( "," call_arg )* ","? ;
call_arg        = "mut"? expr ;                 (* owned moves are unmarked at call sites *)

field_init_list = field_init ( "," field_init )* ","? ;
field_init      = IDENT ( ":" expr )? ;

path            = IDENT ( "::" IDENT )* ;
expr_path       = expr_path_seg ( "::" expr_path_seg )* ;
expr_path_seg   = IDENT generic_args? ;
ident_list      = IDENT ( "," IDENT )* ","? ;
expr_list       = expr ( "," expr )* ","? ;
literal         = INT_LIT | FLOAT_LIT | CSTR_LIT | STR_LIT | CHAR_LIT | "true" | "false" ;
```

### 2.5 Expression Precedence Table (Pratt Parser)

| Level | Operators | Fixity / Associativity |
| --- | --- | --- |
| 14 | `.field`, `.0`, `(...)`, `[...]`, `?` | Postfix (left-to-right) |
| 13 | `-`, `!`, `~`, `*`, `&`, `&mut` | Prefix unary (`*x` safe on `Deref`/`DerefMut`, `unsafe` on `*T`/`*mut T`) |
| 12 | `as` | Infix left; right operand is a **type** (primitive cast). Binds tighter than `*`/`/`/`%` and looser than prefix unary, so `-x as u8` = `(-x) as u8` and `x as u8 * y` = `(x as u8) * y`; chains left-assoc (`x as u32 as u64`) |
| 11 | `*`, `/`, `%` | Infix left |
| 10 | `+`, `-` | Infix left |
| 9 | `<<`, `>>` | Infix left |
| 8 | `&` | Infix left (bitwise AND) |
| 7 | `^` | Infix left (bitwise XOR) |
| 6 | `\|` | Infix left (bitwise OR) |
| 5 | `==`, `!=`, `<`, `<=`, `>`, `>=` | Non-associative |
| 4 | `&&` | Infix left (binds tighter than `\|\|`) |
| 3 | `\|\|` | Infix left |
| 3 | `..`, `..=` | Non-associative range (prefix `..b`/`..=b`/`..` and infix/postfix `a..b`/`a..=b`/`a..`) |
| 2 | `\|>` | Infix left (iteration-only pipeline for `for!` / `PullIter` / terminal consumers) |
| 1 | `=`, `+=`, `-=`, `*=`, `/=` | Infix right (assignment) |

### 2.6 Key Parser Implementation Notes

1. **Attributes on enum variants:** Placed *after* `|` (`| #[deprecated] Ping(u32)`) so any token other than `|` unambiguously terminates `enum_variants`.
2. **Nested `fn` vs. closure in blocks:** Factor `"unsafe"? "move"? "fn"` first: `"unsafe"? "fn"` followed by `IDENT` is a local `fn_decl`, while `"["` or `"("` starts a `closure_expr`. In expression position, `"move"` followed by `"fn"` starts an owning `closure_expr` (since prefix `move` is removed from `expr`); `"boxed"` or `"remote"` followed by `"type"` starts a type modifier, leaving ordinary identifiers (`boxed + 1`, `remote(1)`, `clone + 1`) parsed as expressions.
3. **Struct literals in headers (`if`, `while`, `match`, `for!`):** Pass `allow_struct_lit = false` into the Pratt parser so `if x == Point { ... }` or `for! r in q.rows() { ... }` does not greedily consume the block body.
4. **`impl` vs `impl-for`:** Parsed distinctly — presence of `for` selects trait impl before name resolution, fixing overload priority (inherent-first) and the coherence anchor (the type after `for`) at parse time.
5. **`with { ... }` vs. future `with Cap { ... }`, `if let`, & keyword-bang tokens:** `"with"` peeks `"{"` in LL(1) for `with_expr` (leaving `with cap_expr { ... }` cleanly disambiguated for `v2`). `let!`, `match!`, `for!`, `break!`, and `continue!` lex as single attached keyword-bang tokens so `break! flag` never collides with `break (!flag)` and `if let!` is LL(1)-distinct from regular `if let`. Inside `for!`, parser consumes contextual `"in"` and calls `parse_expr(allow_struct_lit = false)` before `block`.
6. **`LABEL` vs. `CHAR_LIT` & `break` payloads:** The lexer matches `CHAR_LIT` (`'a'`) before `LABEL` (`'lbl`). In `primary_expr`, `"break"` consumes an optional `LABEL` and then parses an optional `expr` iff the next token can start an expression (so `break 'lbl;` omits `expr`, while `break 'lbl 42;` parses `42`).
7. **Left-factored `block` and `with_expr` parsing:** After `#[`, `let`, `let!`, or item starters, parse an expression `e` once; `;` commits `Stmt::Expr(e)`, `}` commits `e` as the tail expression, another token after `expr_with_block` (or `for_bang_expr`) commits `Stmt::Expr(e)` and continues, and anything else after `expr_without_block` is a syntax error.
8. **`match_arm` trailing commas:** Block-bodied arms (`expr_with_block`) make `,` optional; non-block arms (`expr_without_block`) require `,` unless immediately preceding `}`, preventing `0 => f \n (a, b) => g` from parsing `f(a, b)` as a call.
9. **Per-segment generics in `expr_path`:** `@` is not an expression operator, so `IDENT "@("` is LL(1) in expressions (`Map@(String, i32)::new()`, `mem::zeroed@(RawDb)()`). `pattern` keeps plain `path` so `@` stays unambiguous for `x @ Pattern` bindings.
10. **`fn_type_param` (`fn(...)`):** In `fn_type_param = param_mode? ( IDENT ":" )? type`, peeking `":"` after `IDENT` is LL(2); `"move"` followed by `IDENT ":"` parses `param_mode = move`, while `"fn"` begins a nested `fn_type`.
11. **`[T]` vs. `[T; N]` and `[x; N]` vs. `[a, b]`:** Both array/slice types and array literals left-factor cleanly in LL(1) by parsing the first `type` or `expr` and then peeking `";"` vs. `"]"`/`","`.
12. **Range operators (`..`, `..=`) in Pratt:** Both `nud` (for `..b`, `..=b`, `..`) and `led` (for `a..b`, `a..=b`, `a..`) check whether the following token can start an expression (if not—e.g., `]`, `,`, `)`, `;`, `}`—the upper bound is omitted). Unambiguous before `{` in `if`/`while`/`for!` headers because `{` starts `expr_with_block`, not `expr_without_block`.
13. **Capture-list `"clone"` (LL(2)):** Inside `capture_list`, `"clone"` followed by `IDENT` or `".."` parses as an explicit clone capture (`[clone x]`, `[clone ..]`), while `"clone" "=" expr` falls through to `IDENT "=" expr`.
14. **Raw pointers, `&mut`, and `*`:** In `type` position, `"*"` starts `ptr_type` unambiguously in LL(1). In Pratt `nud` (Level 13), prefix `"*"` (safe `Deref`/`DerefMut` or `unsafe` raw-pointer deref) and `"&" "mut"?` (address-of) are LL(1) and disjoint from infix `*` (Level 11) and `&` (Level 8), binding looser than Level 14 `.field`/`[...]`/`(...)` so `&x.field` parses as `&(x.field)` and `*p.field` parses as `*(p.field)`.
15. **`as` casts (primitive-only, non-overloadable):** `expr "as" type` is the only cast form (Level 12 `led`; the right operand is a **type**, not an expression, so `as` never conflicts with struct-literal suppression in headers). Semantics (Rust-compatible):
    * **`int → int`:** truncate/reinterpret modulo $2^N$ (`300u32 as u8 == 44`, `-1i32 as u32 == u32::MAX`).
    * **`float → int`:** saturate (out-of-range → `MIN`/`MAX`, `NaN` → `0`); **`int → float`:** round to nearest; `f64 → f32`: IEEE round; `f32 → f64`: exact.
    * **`bool → int`:** `0`/`1`; **`char → u32`:** scalar value. `int → char` is **not** a cast (use `char::try_from`).
    * **Pointers/addresses:** `*T`/`*mut T` ↔ `usize`, `&place`/`&mut place` → raw pointer, pointer → pointer, `fn(...)` → `usize`.
    * **Payload-free `enum` → integer.**
    * `as` never calls code, is usable in `const`, and does **not** chain with `?`; fallible numeric narrowing is `TryFrom` (see [Core & Std §2](./core-and-std.md#2-core-inventory)).
