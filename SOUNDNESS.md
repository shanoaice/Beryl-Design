# Beryl 规范自洽性与健全性清单（SOUNDNESS）

> **审计对象**：`v0.2` 工作区（未提交），对照 `v0.1.4`（commit `84cbfbf`）与 `v0.1.3`（`ca9be4d`）
> **审计日期**：2026-12-09
> **方法**：7 份 `docs/` + `README.md` + `OPEN_QUESTIONS.md` + `examples/sample-sqlite.brl` 全文交叉核对；
> 关键规则另与 `git show HEAD:<file>` 的 v0.1.4 文本比对。
> **状态**：**持续更新中**。2026-12-09 已完成「消除 `glvalue` + 三档闭包（`read fn`/`fn`/`affine fn`）+ `UnsafeCell` + `LoopCtrl`/`|>`」架构重构，对应条目已关闭退役；其余独立缺陷仍待后续逐项处理。

---

## 0. 如何使用本文件（跨 agent 约定）

本文件设计为可被多个 agent / 人类协作者分头消费、增量维护的**缺陷台账**。

**ID 体系**（稳定，不复用；新增时取该前缀的下一个空闲号）：

| 前缀 | 含义 |
| --- | --- |
| `S##` | **Soundness** — 按规范字面实现会产生内存不安全或数据竞争 |
| `C##` | **Contradiction** — 两处规范性陈述无法同时成立 |
| `G##` | **Grammar** — 词法/文法缺陷：规范自己用的写法解析不了，或宣称的可判定性不成立 |
| `M##` | **Missing rule** — 规则被引用但从未定义，编译器无法判定 |
| `P##` | **Plan** — 编译切片分期存在循环依赖 |
| `E##` | **Example** — `examples/sample-sqlite.brl` 自身与规范不符 |
| `D##` | **Documentation** — 文档漂移、旧语法残留、过度宣称 |
| `X##` | **Direction** — 方向性批评：目标、权衡、流程层面（非单点缺陷） |

**严重度**：

| 级别 | 判据 |
| --- | --- |
| **S0** | 安全代码可触达的 UB / 内存不安全 / 数据竞争 |
| **S1** | 两条规范冲突，或规则缺失导致编译器无法判定；招牌样例无法通过类型检查 |
| **S2** | 规范自己使用的写法无法解析；ABI/layout 未定义；会误导实现者的文档漂移 |
| **S3** | 冗余、措辞、过期注释 |

**每条记录的字段**：

```
### [ID] 标题
- **严重度**：S0 / S1 / S2 / S3
- **位置**：`file:line`（可多处）
- **主张 A**：原文引用（英文原句）
- **主张 B**：原文引用
- **问题**：为什么这两条不能同时成立 / 为什么是洞
- **建议**：最小修复方向（不必唯一）
- **状态**：`open` / `fixed` / `wontfix` / `needs-decision`
- **复核**：`<agent 或人> @ <日期>`（复核后填写）
```

**给复核 agent 的硬性要求**：

1. **不要信任本文件的引用**。每条都要回到 `file:line` 核对原文；行号会随规范编辑漂移。
2. 引用一律用**英文原句**，不要转译；转译会丢掉限定词（`strictly` / `never` / `only` / `must`），而这些词往往正是矛盾点。
3. 复核结论写进 **状态** 与 **复核** 字段，不要新增平行文档。
4. 若发现本文件某条**判断错误**，把状态改成 `invalid` 并写明理由——错误结论留在台账里比没有结论更有害。
5. 新增条目必须给出**两处原文位置**（`M##` 类可只给引用处 + 说明缺失）。单处引用的"我觉得不好"归入 `X##`，不进缺陷台账。

**退役约定**（2026-12-10 瘦身起生效）：已关闭/失效条目的完整记录从正文移除，压缩为各节开头的「已退役」一行索引（ID + 一句话理由）；编号**永久退役、永不回收**，新增条目跳过退役号取该前缀下一个未用号。退役理由是**关闭当时的记录**，可能早于后续架构重构（如 `glvalue` 消除），引用时注意核对现状。未决条目中引用的退役编号（如 `S-02`、`C-01`）一律指向「已退役」索引里的对应项。

**当前统计**（截至 2026-12-11 `v0.3` affine-by-default 重构收口；仅计入仍 `open` 条目，「未决 / 原合计」的合计为历史累计总数）：

| 类别 | S0 | S1 | S2 | S3 | 未决 / 原合计 |
| --- | --- | --- | --- | --- | --- |
| `S` 健全性 | 0 | 0 | 0 | 0 | 0 / 7 |
| `C` 硬矛盾 | 0 | 0 | 3 | 0 | 3 / 24 |
| `G` 文法 | 0 | 0 | 1 | 1 | 2 / 10 |
| `M` 规则缺失 | 0 | 3 | 2 | 0 | 5 / 29 |
| `P` 切片 | 0 | 0 | 0 | 0 | 0 / 2 |
| `E` 样例 | 0 | 0 | 0 | 1 | 1 / 7 |
| `D` 文档 | 0 | 0 | 1 | 4 | 5 / 15 |
| **小计（缺陷）** | **0** | **3** | **7** | **6** | **16 / 94** |
| `X` 方向 | — | — | — | — | 8 / 16 |
| **总计** | | | | | **24 / 110** |

**剩余 S0 清单（安全代码可触达的 UB / 数据竞争）**：无（S-03 / S-04 / S-05 已于第一批关闭）

**剩余 S1 清单（规则冲突或缺失，编译器无法判定 / 招牌样例不过）**：
`M-16` `M-17` `M-19`

---

## 1. `S##` — 健全性漏洞（内存不安全 / 数据竞争）

> **已退役**：S-01 `CString::as_cstr` 悬垂（改作用域 `with_cstr`）· S-02 `Slice` 只读/CoW/`DerefMut` 互斥（定为严格只读）· S-03 `mark_mt` 漏遍历（全可达头字段覆盖）· S-04 饱和整字非原子写（改 CAS + mode 位）· S-05 `clamp` 提前释放（删除，饱和哨兵）· S-06 `print_rc` 无快照（原生接口快照）· S-07 MT `Weak::upgrade` 无锁路径（`ArcWeak` 分片锁 + `Acquire` fence）—— **无未决条目**。

---

## 2. `C##` — 硬矛盾（两处规范无法同时成立）

> **已退役**：C-01 `for!` 闭包与外部 `mut` 冲突（三档闭包 `read fn ⊑ fn ⊑ affine fn`，默认 `fn` = `FnMut`）· C-02 `RefCell::borrow_mut` 锚点冲突（随 `glvalue` 消除 + `UnsafeCell`）· C-03 `Cell`/`RefCell`/`Mutex` 的 `DerefMut`（均不实现，CPS `with_mut`）· C-04 回调返回界（统一 `R: ?Dup` + `LoopCtrl`）· C-06 `Rc` 付 MT `Weak` 成本（`Weak` 线程本地侧表 + 独立 `ArcWeak`）· C-07 `boxed` 含 `!Dup` 字段（要求全字段 `Dup`）· C-08 `extern type` 与 `affine` 语义/Drop 冲突（`v0.3` 移除 `affine` 修饰符，`extern type` 默认 move-only、`Copy` opt-in、`impl Drop` 显式禁止于 `types` §4/`unsafe` §5）· C-10 safe `impl Send`（只接受 `unsafe impl`）· C-11 容器 `Send`/`Sync` opt-in（已补齐）· C-12 fallible teardown（`close` 内部显式释放）· C-13 `let v = *x` 与 `deref() -> ref T`（CPS `deref_read`/`deref_mut`，`*x` 仅 `T: Copy`）· C-14 关联类型界（`Index::Output: ?Dup` 等）· C-15 `Rc` 的 `Dup` 例外（真源表列明）· C-16 双套条件 CoW（统一 `is_dup`/`is_copy`）· C-17 "zero special-casing"（收窄 + 列原语清单）· C-21 `Option@(mut V)` 锚点写法（随 `glvalue` 消除）· C-22 `match` per-arm 释放（`if let!`/`match!` + CPS）· C-23 `Escapable` 代理 place 禁令（`[T]` 降为形参模式）· C-09 `dyn` 语法缺产生式（2026-12-10 落 `dyn_type = "dyn" trait_bounds`，复用既有 `trait_bounds`，`"dyn"` 转硬关键字——方案 1 定案，omp 复核）· C-05 `str` 的 `Dup`/`Escapable` 两轴混写与 CoW 归类（现 `memory:73` 单轴化、`:20` 已将 Slice/str 移出 CoW 列表；2026-12-10 复核关闭）· C-24 `ControlFlow@(B, C)` 死类型残留（C-04/E-03 已定非泛型 `LoopCtrl` + 逐块合成 `__WithExit`；已删除该类型与全部引用，omp 复核 @ 2026-12-10）。

### [C-18] `types:69` 把库约定表述为编译器强制

- **严重度**：S2
- **位置**：`docs/types-and-resources.md:69`、`examples/sample-sqlite.brl:166-167`
- **主张 A**（`types:69`）：
  > **Fixed teardown order:** `Drop::drop` runs first while all fields are alive; fields are then dropped in declaration order. Parent-child teardown safety is **enforced by** storing an owning (`.dup()`'d) `Rc` handle to the parent wrapper inside the child struct (never a borrow), so the parent stays alive until all children drop; field declaration order then fixes the teardown sequence.
- **主张 B**（`sample:166-167`）：
  > // Affine typestate wrapper. Field declaration order **guarantees** `stmt`
  > // finalizes BEFORE `conn` decrements DbConnInner's refcount.
- **问题**："enforced by storing an owning `Rc` handle" 描述的是**库约定**（child struct 选择存 owning handle），编译器不强制任何东西——用户可以用 `&place` + `unsafe` 让 child 持有父的裸指针。`sample` 的注释把约定写成 guarantee。而且在这个具体例子里，`OwnedStmt` 的 teardown（`c_finalize`）根本不依赖 `DbConnInner`，字段顺序与安全性无关。
- **建议**：`types:69` 改为"父-子 teardown 顺序由**库约定**保证：child 存父的 owning `Rc` 句柄（不是借用，也不是裸指针）；编译器只保证字段按声明顺序 drop"。`sample:166-167` 的注释改为说明"字段声明顺序决定 drop 顺序（`stmt` 先于 `conn`），此例中 `OwnedStmt` 的释放不依赖 `DbConnInner`"。
- **状态**：`open`
- **复核**：—

### [C-19] `README:16` / `syntax:23` 宣称 `type` 分派严格 1 token，实际 `=` 分支需要 2

- **严重度**：S2
- **位置**：`README.md:16`、`docs/syntax-and-grammar.md:23`、`docs/syntax-and-grammar.md:111-112`、`docs/syntax-and-grammar.md:3`
- **主张 A**（`syntax:23`）：
  > **LL(1) `type` declarations:** A single `type` keyword dispatches **strictly on 1 token of lookahead** across unit structs (`;`), tuple structs (`(`), named structs (`{`), F#-style leading-pipe enums (`= | ...`), and type aliases (`= Type;`).
- **主张 B**（`syntax:111-112`）：
  > `type_rhs = ";" | "(" type_list? ")" ";" | "{" struct_fields? "}" | "=" ( enum_variants ";"? | type ";" ) ;`
- **问题**：`=` 之后的 enum / alias 分派需要再看一个 token（`|` vs type 起始符），所以 `type_rhs` 的 `=` 分支是 **LL(2)**。这在 `syntax:3` 声明的 "LL(1)/LL(2)" 预算内，但 `syntax:23` 和 `README:16` 的"strictly 1 token"是错的。
- **建议**：把 `syntax:23` / `README:16` 改为"`;` / `(` / `{` 分支 LL(1)，`=` 分支 LL(2)"。这是纯文档修正，语法本身没问题。
- **状态**：`open`
- **复核**：—

### [C-20] `types:15` 锁定 `dyn Trait` 的 2-word 形状，但 `data` 的语义仍 open

- **严重度**：S2
- **位置**：`docs/types-and-resources.md:15`、`OPEN_QUESTIONS.md:66-71`
- **主张 A**（`types:15`）：
  > … `dyn Trait` uses a **fixed-size 2-word `{ data, vtable }` fat pointer** with monomorphized vtables/thunks (**no full generic `size`/`align`/`stride` VWT machinery needed in `v1`** …)
- **主张 B**（`OPEN_QUESTIONS:68`）：
  > **Owning heap-boxed vs. borrowed `!Escapable` fat pointer:** Should `dyn Trait` default to an owning heap-boxed RC handle (or `v1` boxed handle upgrading to a Swift-style inline existential buffer + VWT post-`v1`), and should Beryl also support non-escaping borrowed `ref dyn Trait` / `mut dyn Trait` views?
- **问题**：形状（2-word）被锁定，内容（`data` 是 `Rc` 句柄 / 裸指针 / 内联缓冲）未定。若 `data` 是 owning RC 句柄，则 `dyn Trait` 的 `dup`/`drop` 需要 vtable 里的 witness thunk——而 `types:15` 说"不需要 VWT machinery"。`dup`/`drop` thunk 就是 VWT 条目。
- **建议**：ABI 批次定案 OQ #10 的 Q1（表示）× Q3（分层界）后，把 witness 终表写回 `types:15`（正文已表示中立化，见 D-13 重开记录）。owning 句柄的 `dup`/`drop`/`mark_mt` 是既有规则推论；boxed 句柄与 borrowed 视图的 witness 集合、以及 `dyn Trait + ?Dup`（affine payload）下的取舍待定。
- **状态**：`open`
- **复核**：omp @ 2026-12-10（语法侧已随 C-09 落地；`data` 语义定案并入 ABI 批次，与 M-16/M-17 一并处理）

## 3. `G##` — 词法 / 文法缺陷

> **已退役**：G-01 `@(self)` 不可解析（移除 `anchor_list`/`place_type`）· G-02 `t.0.1` lex 冲突（lex 层 `TUPLE_INDEX` 单 token）· G-03 `fn_mod*` 无界前瞻（有界有序 `fn_prefix`）· G-04 token 表不全（补全运算符 + maximal-munch 顺序）· G-05 缺 `RangeToInclusive`（已补）· G-06 `fn(mut T)` 二义（仅作 `param_mode`）· G-07 `closure_expr` 缺 `-> T => expr`（已补）· G-08 字面量无指数/后缀/默认类型（已补，默认 `i32`/`f64`）。

### [G-09] Pratt Level 1 的复合赋值不完整

- **严重度**：S2
- **位置**：`docs/syntax-and-grammar.md:342`、`docs/syntax-and-grammar.md:331-337`
- **主张 A**（`syntax:342`）：
  > `| 1 |`=`,`+=`,`-=`,`*=`,`/=`| Infix right (assignment) |`
- **问题**：Level 11 有 `%`，Level 9 有 `<<` `>>`，Level 8/7/6 有 `&` `^` `|`，但 Level 1 只列了 `= += -= *= /=`。缺 `%=` `<<=` `>>=` `&=` `^=` `|=`。而 `memory:93` 明确说 "Assignments (`lhs = rhs`, `lhs += rhs`) evaluate `rhs` before locking `lhs` `mut`"——这条规则应覆盖全部复合赋值。
- **建议**：Level 1 补全为 `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `<<=`, `>>=`, `&=`, `^=`, `|=`；`memory:93` 的措辞改为"所有赋值与复合赋值"。
- **状态**：`open`
- **复核**：—

### [G-10] `extern` 单项形式的属性位在 `extern` 之后不可用

- **严重度**：S3
- **位置**：`docs/syntax-and-grammar.md:87-95`、`docs/syntax-and-grammar.md:157-160`、`examples/sample-sqlite.brl:22-23`
- **主张 A**（`syntax:87-95`）：
  > `item = attr_block* vis? ( type_decl | const_decl | … | extern_decl | … ) ;`
- **主张 B**（`syntax:157-160`）：
  > `extern_decl = "extern" STR_LIT? ( "affine"? "type" IDENT ";" | fn_sig ";" | "{" ( attr_block* ( "affine"? "type" IDENT ";" | fn_sig ";" ) )* "}" ) ;`
- **问题**：`attr_block*` 在 item 层（`extern` **之前**），块形式内部也有 `attr_block*`。单项形式（`extern "C" fn f();`）的 `attr_block*` 只能写在 `extern` 之前 ⇒ `extern "C" #[link_name("x")] fn f();`（属性在 `extern` 之后）无法解析。块形式可以（`sample:22-23` 用的是块形式，所以没暴露）。单项形式恰好只含一个 item，所以语义上等价，但语法位置不同。
- **建议**：给单项形式也加 `attr_block*`：`extern_decl = "extern" STR_LIT? ( attr_block* ( "affine"? "type" IDENT ";" | fn_sig ";" ) | "{" … "}" ) ;`。或者在 `syntax` 里明确"单项形式的属性写在 `extern` 之前"。
- **状态**：`open`
- **复核**：—

---

## 4. `M##` — 规则缺失（被引用但从未定义）

> 这一类的判据是：**编译器无法判定**。规范里出现了某个名字/概念/约束，但既无签名、也无语法条目、也无推导规则。

> **已退役**：M-01 `anchor`/`unanchor`（`std::ffi` 定义）· M-02 `panic`/`Never`（已定义）· M-03 `PhantomData` 传播（§2 & §4 补齐）· M-04 关联类型 `Escapable`（随 `?Escapable` 移除）· M-05 锚点省略（随 `glvalue` 消除）· M-06 `Weak` auto-trait（`!Send + !Sync`）· M-07 `move fn` auto-trait（已定案）· M-08 auto-trait 真源表（`core-and-std.md` §4）· M-09 `From`（已补）· M-10 `?Escapable` 错误类型（随移除）· M-11 `core::intrinsics`（清单补全）· M-12 `ptr::read/write/drop_in_place`（签名补全）· M-13 `mem::replace`/`swap`（已补）· M-14 `Cell` API（已定义）· M-21 `as_slice`/`as_str`（统一 `v[..]`/`with_slice`）· M-22/M-23/M-26/M-27/M-28 锚点相关（随 `glvalue` 消除）· M-24 `!Escapable` 参数双语义（随移除）· M-25 place-yielding 迭代器（`|>` 管道 + `PullIter` 双轨制）· M-18 调用点实参顺序（memory:86-91 已落定「实参先行、无 two-phase」；2026-12-10 定案维持现状，omp 复核）· M-29 整数转换缺失（定案 Rust 全量：`From` 无损矩阵 + `TryFrom`/`TryInto`（收窄返回 `Result@(T, TryFromIntError)`）+ `as` 截断/饱和语义入文法 Level 12；示例恢复 `as`；omp 复核 @ 2026-12-10）。

### [M-15] `Drop::drop` 的两条限制没有执行机制

- **严重度**：S2
- **位置**：`docs/types-and-resources.md:66-68`、`docs/memory-and-ownership.md:54`
- **主张 A**（`types:68`）：
  > `mut self` inside `Drop::drop` is strictly non-escaping (preventing object resurrection and recursive drops). **User code cannot call `x.drop()` directly.**
- **主张 B**（`memory:54`）：
  > Auto-Deref & safe prefix `*`: … Auto-deref on `.field` / `.method()` access …
- **问题**：
  1. **"User code cannot call `x.drop()` directly"** —— `Drop` 是 trait，`drop` 是它的方法。`x.drop()` 会通过常规方法解析命中。没有机制被规定来阻止它（保留方法名？`Drop` 标记为 compiler-known？`drop` 不参与方法解析？）。若可调用，则 double-drop。
  2. **`mem::forget(self)` 在 `Drop::drop` 内部是否允许？** `unsafe:17` 说 `unsafe` 不绕过 affine 检查；`mem::forget` 会抑制字段 drop → 泄漏。未规定。
  3. `Drop::drop(mut self)` 的 `mut self` 在 `memory:48` 的表里是 "Unmarked on `mut self`"（调用点无标记）——编译器调用它，用户不能调。
- **建议**：(a) 明确 `Drop` 是 compiler-known trait，其 `drop` 方法**不参与方法解析**（`x.drop()` 解析失败；`Drop::drop(x)` 路径调用也拒绝），只由编译器在 teardown 位置插入；(b) 明确 `mem::forget(self)` 在 `Drop::drop` 内是否合法（建议**禁止**——会导致字段泄漏与 typestate 违规）；(c) 在 `syntax` 的 trait 声明里给 `Drop` 加保留标记。
- **状态**：`open`
- **复核**：—

### [M-16] `extern fn` 形参的 ABI 未定义（`[T]` / `mut [T]` / 闭包 / `Rc`）

- **严重度**：S1
- **位置**：`README.md:25`、`docs/unsafe-and-ffi.md:84`、`docs/unsafe-and-ffi.md:79`、`docs/memory-and-ownership.md:81`
- **主张 A**（`README:25`）：
  > `fn c_write(f: RawFile, buf: [u8]) -> i32;`
- **主张 B**（`unsafe:84`）：
  > Typed C buffers and `#[repr(C)]` structs pass as `*T` / `*mut T` (`&place` / `&mut place`) …
- **问题**：`README` 的语法示例把 `[u8]` 直接作为 `extern fn` 形参，而 `unsafe:84` 说 typed C buffer 应以 `*T`/`*mut T` 传递。`extern fn` 形参的 ABI 从未定义：
  - `[T]` / `mut [T]` 是 `{ptr, len}` 还是别的？C 侧期望什么？
  - 闭包类型 `fn(T) -> R` 作为 `extern fn` 形参（C 回调）——ABI 是什么？`{fn_ptr, env_ptr}`？C 侧只接受 `fn_ptr`（需要一个 trampoline）——未定义。
  - `Rc@(T)` / `Vec@(T)` / `String` 作为 `extern fn` 形参——ABI 是什么？`void*`？
  - `Option@(T)` / `Result@(T, E)` 的 ABI（tag + payload？）——未定义。
  - 哪些类型**禁止**作为 `extern fn` 形参/返回值？
  - `extern "C"` 之外的 ABI（`extern "stdcall"` 等）是否支持？`syntax:157` 的 `STR_LIT?` 暗示支持，但只给了 `"C"` 的例子。
- **建议**：在 `unsafe:79-84` 加一节 **"extern ABI 规则"**：
  1. 允许作为 `extern fn` 形参/返回值的类型清单及其 lowering（`i8..i64`/`u8..u64`/`f32`/`f64`/`bool`/`char`/`()`/`*T`/`*mut T`/`extern type`/`[T]`(→`{ptr,len}`)/`mut [T]`/`[T; N]`/`#[repr(C)]` struct）；
  2. **禁止**的类型（`Rc`/`Arc`/`Vec`/`String`/`str`/`Slice`/`Cell`/`RefCell`/`Mutex`/闭包——必须先 `as_ptr` 或 `into_raw`）；
  3. C 回调的 trampoline 规则（若支持 `fn(...)` 作为 `extern fn` 形参）；
  4. `Option`/`Result` 的 ABI（建议禁止，除非 `#[repr(C)]`）；
  5. `extern` 的 ABI 字符串清单。
- **状态**：`open`
- **复核**：—

### [M-17] layout / ABI 规范整体缺失

- **严重度**：S1
- **位置**：`docs/unsafe-and-ffi.md:34`、`docs/unsafe-and-ffi.md:39`、`docs/unsafe-and-ffi.md:59`、`docs/compiler-architecture.md:56`、`docs/memory-and-ownership.md:29-34`、`docs/types-and-resources.md:49`
- **问题**：separate compilation（`compiler-architecture:54-57`）要求 `.bmeta` 携带 "type layouts"，但 layout 规则从未定义：
  1. **`#[repr(C)]` 的语义**：`unsafe:34`/`:39` 提到它，但字段重排？tag 布局？padding？未定义。
  2. **默认 layout**：非 `repr(C)` 的 struct/enum 是否重排字段？enum 的 tag 在哪（前置/后置/指针压缩）？未定义。
  3. **`[T; N]` 的 stride**：`N` 个 `T` 的连续存储？`stride == N * size_of(T)`？未定义。
  4. **`Option@(ref T)` / `Option@(mut T)` 的 null 优化**：`OPEN_QUESTIONS:93-98` 讨论 nullable place-returns 作为 post-v1 优化，但 `Option@(ref T)` 在 v1 的 layout 未定义。
  5. **`offset_of_payload(T)`**（`unsafe:59`）：payload 相对 `rc_word` 的偏移是否总是 `size_of(isize)`（8 字节）？`T` 的对齐是否影响 payload 偏移（若 `T` 的对齐 > 8，payload 需要 padding）？未定义。
  6. **`rc_word` 的位布局**：`memory:31-34` 只用散文描述（ST: `1..2^62-1`；`rc_word == 0` persistent；`rc_word < 0` MT + `HAS_WEAK_BIT` bit 62 + 原子计数）。没有位图。ST 范围（`1..2^62-1`）与 MT 需要 bit 62 作 `HAS_WEAK_BIT` 的关系没有说明（只有 `2^60` 的饱和阈值让它恰好不出错）。
  7. **`Copy` 类型的 layout**：`types:49` 说 `Copy` 蕴含 "unboxed inline layout (no Perceus RC header)"，但 `Copy` struct 的字段重排规则未定义。
  8. **`extern type` 的 layout**（C-08）。
- **建议**：加一份 `docs/layout-and-abi.md`，内容：默认 layout 规则（字段重排策略、enum tag 位置与编码）、`#[repr(C)]` 的完整语义、`[T; N]` 的 stride、`rc_word` 的位图（含 ST/MT/persistent/saturated 四态的编码与转换）、`Rc` cell 的 payload 偏移与对齐规则、内建类型的 size/align 表、`Option@(ref T)` 的 v1 layout、以及 `.bmeta` 需要序列化的 layout 描述格式。这份文档是 separate compilation 的前置条件。
- **状态**：`open`（部分关闭：`rc_word` 位图与 `offset_of_payload` 已由第一批定入 docs/memory-and-ownership.md 状态表；问题 5、6 已关闭，其余 layout/ABI 项仍待定）
- **复核**：—

### [M-19] 诊断（错误信息）规范整体缺失

- **严重度**：S1
- **位置**：全文档（无任何 diagnostics 章节）
- **问题**：规范完全没有诊断策略。以下是用户 90% 时间面对的错误，而规范对它们的报错方式零规定：
  - 锚点歧义（`memory:85` 的 "Ambiguous or multi-source functions"）
  - 锚点 root 违规（`memory:89` 的 `roots ⊆ allowed_param_anchors`）
  - move-after-use（`memory:52`）
  - 隐式 CoW 提示（`memory:52` 说 "making potential CoW sharing visible in review"——但 `.dup()` 之后的 CoW 克隆如何提示？）
  - affine typestate 违规（`types:37` / `memory:101`）
  - `!Escapable` 进 `let`（`memory:90`）
  - `#[derive(Copy)]` 被拒（`types:49` 的 5 个拒绝条件）
  - 闭包 kind 不匹配（C-01）
  - `Dup`/`Send`/`Sync` 结构化推导失败
  - 切片/编译分期的"此特性在 Slice N 不可用"
  跨 agent 协作时，每个实现者会自己发明错误信息，导致同一个错误在不同 pass 里报不同的话。
- **建议**：加一份 `docs/diagnostics.md`，至少规定：(a) 每类错误的**错误码**（`E0001`…）与**稳定标识**；(b) 每类错误的**必含信息**（例如锚点歧义必须列出候选锚点及其来源行号；move-after-use 必须指出 move 点与 use 点；CoW 提示必须指出 `.dup()` 点）；(c) 错误层级（parse / typecheck / ownership / anchor / codegen）与**不重复报错**规则；(d) 一份"错误码 → 规范条款"的映射表，让诊断与规范可双向追溯。
- **状态**：`open`
- **复核**：—

### [M-20] 成本模型缺失：多处宣称 "zero-cost" 但无成本表

- **严重度**：S2
- **位置**：`README.md:15`、`docs/memory-and-ownership.md:31`、`docs/design-note-containers-and-projections.md:180`、`docs/compiler-architecture.md:34`、`docs/types-and-resources.md:56-57`、`docs/unsafe-and-ffi.md:55`
- **问题**：规范在至少 6 处宣称零成本或近似零成本，但没有任何成本表：
  - `README:15` "Zero-cost resource discipline where it matters"
  - `memory:31` ST 快速路径 "zero atomic instructions or fences"
  - `design-note:180` "un-inlined `with` calls already incur **zero heap allocations** and **zero Perceus `dup`/`drop` RC traffic**"
  - `compiler-architecture:34` "un-inlined `with { ... }` brackets already incur zero heap allocation and zero Perceus RC traffic"
  - `types:56` `mark_mt` 的 $O(1)$ short-circuit
  - `types:57` `Vec::mark_mt` 的 $O(N)$ 遍历（`design-note:52` 自己承认 vs Hylo 的 $O(1)$）
  - `unsafe:55` `downgrade` 把整个图升到 MT
  而实际成本：
  - `with` 降级后每层 `let!` 是一次间接调用（`{fn_ptr, env_ptr}`）+ `__WithExit` enum 构造/匹配（无 MIR inliner，Slice 1–4）；
  - `Vec::mark_mt` 是 $O(N)$ 指针追踪；
  - 一次 `downgrade` 让整个对象图的 RC 永久走原子路径；
  - `place::cast` 的锚点检查是编译期成本，但 `CowBox`/`Vec` 的 `is_unique` 检查是每次 `mut` 访问的运行时成本。
- **建议**：加一份成本表（可以放在 `docs/compiler-architecture.md` 或单独文件），列出每个操作的**指令数/内存序/分配**：

  | 操作 | ST 成本 | MT 成本 | 备注 |
  | --- | --- | --- | --- |
  | `.dup()` on inline type | 字段拷贝 + 嵌套 RC `+1` | 同 + atomic | |
  | `.dup()` on `Rc` | `rc += 1` | `fetch_add(1, Relaxed)` | |
  | `drop` (last) | `free` | `fetch_sub(Release)` + `fence(Acquire)` + `free` | S-07 |
  | `mut` on unique `Vec` | `is_unique` 读 | 同 + Acquire fence | |
  | `mut` on shared `Vec` | CoW 克隆 $O(N)$ | 同 | |
  | `let!` bracket | 1 间接调用 + enum 构造/匹配 | 同 | 无 inliner 时 |
  | `Arc::new(vec)` | — | $O(N)$ 遍历 | types:57 |
  | `Rc::downgrade` | ST→MT 提升整个可达图 + 表插入 | 表插入 | unsafe:55 |
  并把 `design-note:52` 的 "Beryl $O(N)$ vs Hylo $O(1)$" 对比保留在成本表旁边，让 trade-off 可见。

- **状态**：`open`（`v0.3` 已移除 `Vec::mark_mt`、biased ST/MT、`CowBox` 与 Perceus cell reuse；仍缺一份针对 `Box`/`Rc`/`Arc`/原子 `boxed`/drop-flag 的成本表）
- **复核**：—

---

## 5. `P##` — 编译切片分期的循环依赖

> **已退役**：P-01 五切片硬循环依赖（改三 Phase 单向依赖计划，退出标准见 docs/compiler-architecture.md §1）· P-02 "零 MIR 优化"承诺与 `with` 间接调用成本矛盾（引入后置 Perceus 的 MIR Inline Beta-Reduction Pass）—— **无未决条目**。

---

## 6. `E##` — `examples/sample-sqlite.brl` 自身与规范不符

> 样例应当是规范的可执行一致性检查。它现在无法通过规范自身的规则。

> **已退役**：E-03 `for_each_row@(B)` 界挡 `affine` `__WithExit`（改非泛型 `LoopCtrl` + 栈槽退出）· E-04 `with { for! }` 体 `rows.push` 触发闭包 kind（默认 `fn` = `FnMut`）· E-05 `ControlFlow` 路径三处不一（`core::ops` 为源 + `LoopCtrl`）· E-02 `Query@(State)` 缺 `PhantomData`（样例补 `phantom` 字段与三处构造/析构点；承载规则已在 core-and-std.md §2 落定，复核 omp @ 2026-12-10）· E-01 inherent impl 重叠（types:11 定规则：concrete 优先、双 blanket 同名报错、`where` 不参与消歧；样例加注释——方案 A 定案）· E-07 调用点锁序演示（样例加被拒写法注释示例；M-18 定案后关闭）。

### [E-06] 注释与规则不符：`sample:166-167` 的 "guarantees" 与 `sample:294` 的 "Explicit … (unmarked move)"

- **严重度**：S3
- **位置**：`examples/sample-sqlite.brl:166-167`、`examples/sample-sqlite.brl:294`、`docs/types-and-resources.md:69`
- **主张 A**（`sample:166-167`）：
  > // Affine typestate wrapper. Field declaration order **guarantees** `stmt`
  > // finalizes BEFORE `conn` decrements DbConnInner's refcount.
- **主张 B**（`sample:294`）：
  > // Explicit fallible close (unmarked move); using `query` after this line is a compile error
- **问题**：
  1. `sample:166-167` 的 "guarantees" 把库约定写成编译器保证（见 C-18）。而且此例中 `OwnedStmt` 的 teardown（`c_finalize`）不依赖 `DbConnInner`，字段顺序与安全性无关。
  2. `sample:294` 把无标记的 `query.close()` 称作 "**Explicit** fallible close (unmarked move)"——"explicit" 与 "unmarked" 自相矛盾。`memory:49` 说 `move self` 方法在调用点无标记（这是 v0.1.4 → v0.2 的变化，见 X-04），所以 "explicit" 是残留的 v0.1.4 措辞。
- **建议**：(a) `sample:166-167` 改为"字段声明顺序决定 drop 顺序（`stmt` 先于 `conn`）；`OwnedStmt` 的释放不依赖 `DbConnInner`"；(b) `sample:294` 改为"Fallible close（`move self` 方法，调用点无标记）；此后使用 `query` 是编译错误"。
- **状态**：`open`
- **复核**：—

---

## 7. `D##` — 文档漂移 / 过度宣称

> **已退役**：D-01/D-02 design note 旧语法与过期 TODO（文件已删除，失效）· D-03 `(self)` 记法（随 `glvalue` 消除）· D-04 `Range*` `Copy` 条件（统一 `when T: Copy`）· D-05 inline "header" 措辞（已修正）· D-06 `!Dup ⇒ !Send` 误读（措辞对齐）· D-10 README 未列 design note（文件已删除，失效）· D-12 `extern type` 与 `affine` 位置不一致（`v0.3` 移除 `affine` 修饰符并在 `unsafe` §5 明确 `extern type` 语义）· D-14 `Escapable` 术语与过期机制残留（8 处清扫：memory 闭包档位括注与标题、`.bmeta` tier 清单、OQ #3/#4 注释、OQ #14 改写为存档态；复核 omp @ 2026-12-10）· D-15 全仓描述扫描（9 处断裂锚点、OQ #3/#5/#6 归档注释旧机制、示例 `as` 转换 2 处（后经 M-29 补入 `as` 语义，示例已恢复原写法）、X-12 词数——已全部修复；复核 omp @ 2026-12-10）。

### [D-07] `variant_field` 没有 `vis?`，而 `struct_field` 有

- **严重度**：S3
- **位置**：`docs/syntax-and-grammar.md:115`、`docs/syntax-and-grammar.md:124`
- **主张 A**（`syntax:115`）：
  > `struct_field = attr_block* vis? IDENT ":" type ;`
- **主张 B**（`syntax:124`）：
  > `variant_field = attr_block* IDENT ":" type ;`
- **问题**：struct variant 的字段不能标 `pub`/`pub(pkg)`。这可能是有意的（variant 字段随 variant 可见），但规范没说。若是有意的，应加注释。
- **建议**：在 `syntax:124` 加注释"variant 字段的可见性随 variant（不可单独标注）"，或补 `vis?`。
- **状态**：`open`
- **复核**：—

### [D-08] `README:94` 的 license 段提到 `src/`，仓库里没有这个目录

- **严重度**：S3
- **位置**：`README.md:94`
- **主张**：
  > - **Code & Examples (`src/`, `examples/`):** Licensed under the [Apache License, Version 2.0](LICENSE-APACHE) (Apache-2.0).
- **问题**：仓库里没有 `src/`（只有 `docs/`、`examples/`、根目录的 `README.md`/`OPEN_QUESTIONS.md`/`summary.md`）。license 段引用了一个不存在的目录。
- **建议**：改为 "`examples/`（及未来的 `src/`）"，或直接删掉 `src/`。
- **状态**：`open`
- **复核**：—

### [D-09] `summary.md` 是 3 行个人陈述，与 v0.2 规范无关，也没被任何文档引用

- **严重度**：S3
- **位置**：`summary.md`（全文 3 行）
- **内容**：

  > # Beryl
>
  > I am a great fan of the ML family and functional programming concepts, but I do realize that the general object-oriented programming (including the modernized ones) don't get popularity for no reason. Rust is a pretty good engineering middle-ground for.
- **问题**：文件名叫 `summary.md`，内容是个人动机陈述（且最后一句未完成）。没有任何文档引用它。跨 agent 复核时它会被当成"规范摘要"读取，产生误导。
- **建议**：改名为 `MOTIVATION.md` 或 `NOTES.md` 并在 `README.md` 的文档表里加一行说明它是个人动机而非规范；或删除（内容可移入 `README` 的 Design Philosophy 段）。同时补完最后一句。
- **状态**：`open`
- **复核**：—

### [D-11] v0.1.3 自己标记的 4 个 spec bug，v0.2 只真正关闭了 1 个

- **严重度**：S2
- **位置**：~~`docs/design-note-inline-layout-and-mvs.md:54-59`、`docs/design-note-containers-and-projections.md:176`~~（两份 design note 已删除；**v0.1.3 四条的唯一存档即本条正文**）、`docs/memory-and-ownership.md:47`、`docs/memory-and-ownership.md:57`、`docs/syntax-and-grammar.md:189-190`
- **v0.1.3 标记的 4 条**（原 `design-note-inline:56-59`）：
  1. **Hidden `dup` → surprise CoW + `x: T` 四种逃逸契约**：v0.2 删了 `local`，但仍有三档（`Dup` / `affine` / `Copy`），且 `memory:47` 的表在同一行里给 `Dup` 档 "Strictly non-escaping read; callee must `.dup()` to retain/return"、给 `Copy` 档 "Register copy"——**同一语法 `let b = x` 在 `Copy` 是拷贝、在 `Dup` 是移动、在 `affine` 是失效**，三套语义。v0.1.3 提出的决策（"unmarked `x: T` 是否跨所有档位严格非逃逸"）**没有结论**。
  2. **调用点模式不对称**：v0.2 把 `move self` 的 `!` 去掉了（`memory:49` "**Unmarked** at call sites"），但不对称**没有消失**，只是换了形态：自由函数要 `mut x`（`sample:244` `add_record(mut stats, self[i])`），`mut self` 方法禁止任何标记（`sample:286` `query.for_each_row()`），`move self` 方法无标记（`sample:295` `query.close()`）。`move self` 调用与 `mut self` 调用在调用点**完全无法区分**——读者无法从 `query.close()` 看出 `query` 被消费。
  3. **缺 `[T; N]` 与 const generics**：`[T; N]` 补上了，但 `array_len = INT_LIT | path`（`syntax:190`）的 `path` 形式依赖 `const` 项，而 `const_decl` 被限制为字面量 + 基本运算 + earlier `const` paths（`syntax:100`），`@(const N: usize)` 泛型在 post-v1（`OPEN_QUESTIONS:27`）。`path` 形式在 v1 能不能用（能否引用泛型参数）没说。
  4. **`local fn` 外层 `mut` move-and-reinit**：`local` 删了，但同一类问题在 `with { let! }` 里回来了：v0.1.3 当时的记录承认 "conditional partial moves of outer `affine` bindings inside `with` still follow closure capture rules"。
- **问题**：4 条里只有第 3 条（`[T; N]` 的**类型**部分）真正关闭。第 1 条的开放决策没有结论，第 2 条的不对称换形态而非消除，第 4 条的问题在新机制里重现。
- **建议**：为 4 条分别定案或建 `OPEN_QUESTIONS.md` 条目。特别是第 1 条的决策（unmarked `x: T` 是否跨所有档位严格非逃逸）必须定案——它决定 `memory:47` 表格的语义。
- **状态**：`open`（`v0.3` 已合并 `Dup` 与 `affine` 为统一 move-only 默认，消除了第 1 条中的三语义分裂；第 2–4 条仍未决）
- **复核**：—

### [D-13] `dyn Trait` vtable 的 ownership witness 终表随 OQ #10（Q1 × Q3）定案（重开：范围收窄）

- **严重度**：S3（原措辞缺陷已修，剩余为待定项挂账）
- **位置**：`docs/types-and-resources.md:15`、`docs/types-and-resources.md:71-76`、`docs/unsafe-and-ffi.md:44-64`
- **原始问题**（2026-12-09 审计）：`types:15` 原 "no full generic `size`/`align`/`stride` VWT machinery" 会让 Phase 3 实现者以为 vtable 只有 trait 方法；实际 `data` 为 owning 句柄时 `dup`/`drop`/`mark_mt` 只能经 vtable 分派（Perceus 必插、`types:76` 跨线程边界、具体类型擦除），漏写即 double-free 级实现错误。
- **2026-12-10 复核更正**：当日曾以「trait 方法 + witness thunk（owning → `dup`/`drop`/`mark_mt`；borrowed → none）」措辞**关闭**本条——草率，错误有二：(1) 本条建议原写明「与 C-20 一并修正」，而 C-20 已定案并入 ABI 批次，witness 终表实为 OQ #10 **Q1（表示）× Q3（`+ ?Dup` 分层界）** 的函数，不应提前给平答案；(2) "borrowed 视图无 witness" 是未明文推理（借用不能被 escaping 闭包捕获 → 到不了 `thread::spawn`），不应未经定案写入正文。经项目所有者确认按选项 1 重开。
- **现状**：`types:15` 已降为表示中立表述（"ownership/RC witness thunks the chosen `data` representation requires"，清单显式指向 OQ #10）；同句的 `!Escapable` 术语残留与 `"dyn"` reserved-in-`KW_RESERVED` 过期注记一并清除（`dyn` 已转硬关键字）。
- **建议**：ABI 批次（M-16/M-17/C-20）定案 Q1 × Q3 时把 witness 终表写回 `types:15`，并顺手验证「borrowed 参数视图无 witness」推论。
- **状态**：`open`（范围收窄为 witness 终表 + borrowed-view 推论随 ABI 批次定案）
- **复核**：omp @ 2026-12-10（重开，经项目所有者确认）

---

## 8. `X##` — 方向性批评（目标、权衡、流程）

> 这一节不是单点缺陷，而是对设计方向本身的判断。**每条都给出可反驳的论据**，反驳请直接改本节。
> 排序大致按"如果这条成立，其他条目的修复优先级会变"排列。

> **已退役**：X-01 锚点推断系统模型（随 `glvalue` 消除）· X-03 `fip`/`fbip` 可验证零分配退化（`v0.3` 移除 Perceus cell reuse 与自动 RC，改用显式 `Box`/`Vec` + lexical `Drop`）· X-06 所有权轴过多（`core-and-std.md` §4 唯一真源矩阵）· X-07 `place::cast` 单点故障（改作用域 `ptr::with_*` / `slice::with_raw*`）· X-08 `affine` 兼 interior mut（引入 `UnsafeCell`）· X-09 缺少退出 Perceus 通道（`v0.3` 移除强制 Perceus RC，默认无头 inline + `Box`/`Vec`）· X-10 `Weak` 无威胁模型（双轨 `Weak`/`ArcWeak`）· X-13 归档文档污染（design note 已删除；防误读由 README "Common Misreadings" 无版本快照表承担，2026-12-10 定案不建 CHANGELOG）。

### [X-02] 编译切片的顺序按"什么容易演示"排，而不是按"什么降低风险"排

- **论据**：
  - Slice 1 = 完整 parser + `with` 降级 + 闭包 + 基础 Perceus。这是**最大、最常规**的一块（parser 是已解决问题）。
  - 真正新颖且有风险的部分——auto-trait 结构化推导（含递归类型的不动点、幽灵参数）、affine CFG move-state、`Send::mark_mt` 的正确性、`Rc` 协议——全在后面。
  - P-01 已经证明切片之间有硬循环，所以"渐进"本身不成立。在此之上还把最常规的部分放最前面，等于把风险推到最晚暴露。
- **建议**：把顺序改为"风险优先"：auto-trait 推导与类型骨架最先（手写 AST，不做 parser，目标是**证明 `Dup` 的推导规则可判定、递归类型有不动点**），parser 放后（它没有设计风险，只有工作量）。
- **反驳条件**：若 parser 的实现难度被低估（例如 `@(...)` 的多重用途、退役项 G-01–G-04 的修复会引入真实复杂度），则 parser 应保持在早期。可接受"parser 与类型骨架并行"。

### [X-04] 显式 `move` 被取消，v0.2 的调用点比 v0.1.4 更难读——而 v0.1.3 自己把这列为 bug

- **论据**：
  - v0.1.4 要求 `foo(move x)` / `query.close!()` / `let mut b = move x`。v0.2 全部改为未标记（`memory:49` "**Unmarked** at call sites and owned sinks"）。
  - v0.1.3 的记录把"调用点模式不对称"列为 **spec bug**。v0.2 没有消除不对称，只是换了形态：自由函数要 `mut x`（`add_record(mut stats, …)`），`mut self` 方法禁止标记（`query.for_each_row()`），`move self` 方法无标记（`query.close()`）。**`move self` 调用与 `mut self` 调用在调用点完全无法区分。**
  - 后果：`query.close()` 之后 `query` 被消费，读者从调用点看不出来。`sample:294` 的注释不得不写 "using `query` after this line is a compile error"——**注释在补偿语法的信息缺失**。
  - 更广地说：v0.2 把"last-use 自动 move"作为默认，把 `.dup()` 作为显式 fork。`memory:52` 的理由是"making potential CoW sharing visible in review"。但**移动**（消费）也是不可逆的副作用，而它现在完全不可见。`move self` 方法是唯一一类"调用即消费"的 API，恰好也是最危险的一类（typestate 转换、资源释放）。
- **建议**：不必恢复 v0.1.4 的 `!` 后缀（它与 `let!`/`for!`/`break!`/`continue!` 冲突），但应给 `move self` 方法一个**调用点可见**的标记。选项：
  1. `move self` 方法的调用点要求 `move`：`query.move.close()` 或 `move query.close()`；
  2. `move self` 方法名约定（`close`/`finalize`/`into_*`）**且**编译器在"消费了一个仍被后续使用 / 仍在作用域内"的 `move self` 接收者时报 warning；
  3. 至少要求 `move self` 方法在声明处标 `#[consuming]`，让 IDE/文档工具能高亮调用点。
  建议 1 或 2。这条改动的成本很低（只影响 `move self` 方法的调用点语法），但直接改善可读性。
- **反驳条件**：若认为"last-use 自动 move"的一致性比"消费可见性"更重要，则应接受现状，但必须在 `README` 的 Design Philosophy 里明确"移动是隐式的"这一 trade-off（目前 README 只说 "Reads and last-use transfers (`move` parameters/sinks) are silent"，没说这带来的可读性代价）。

### [X-05] `fn` 关键字的语义在两个版本之间被反转，`!` 被重新用途化——迁移与跨 agent 协作的隐患

- **论据**（v0.1.4 → v0.2 的实际 diff）：

  | 概念 | v0.1.4 | v0.2 |
  | --- | --- | --- |
  | `fn(...)` 闭包 | **逃逸**闭包，只读 auto-capture（RC 值 `dup`） | **非逃逸**闭包，直接借用外部栈槽位 |
  | `local fn(...)` | 非逃逸闭包（借用栈槽位） | 已删除（`fn` 承担此角色） |
  | 逃逸闭包 | `fn(...)` | `move fn(...)` |
  | 强制格 | `fn ⊑ local fn` | `move fn ⊑ fn` |
  | `move self` 调用点 | `query.close!()`（后缀 `!`） | `query.close()`（无标记） |
  | `!` 的用途 | `MOVE_SELF_BANG` | `let!` / `for!` / `break!` / `continue!` |
  | 显式 move | `foo(move x)` / `let mut b = move x` | 无标记（last-use 自动） |
  | 隐式 dup on reuse | "Regular RC implicitly `dup`s in $O(1)$" | 编译错误（必须显式 `.dup()`） |
  | `fip`/`fbip` | 可验证零分配 | 已删除，改为静默优化 |
  | GATs | "clean, first-order type families"（卖点） | deferred post-v1 |
  | `RcRaw` | `!Send`（Sync 未定），有 `unsafe impl@(T: Send) Send` opt-in | `Rc` `!Send + !Sync`，新增 `Arc` |

- **问题**：
  1. `fn` 是语言里最常用的关键字，它的语义被**反转**。任何 v0.1.x 的代码/笔记/对话在 v0.2 语境下读都会得出相反结论。
  2. `!` 从"消费标记"变成"with 糖转义标记"。v0.1.4 的 `query.close!()` 在 v0.2 里会被读成"`close` 是 `break!` 之类的逃逸形式"。
  3. 跨 agent 协作时，模型会从训练数据/历史对话里带入 v0.1.x 的语义。
- **建议**：本条的核心诉求（防旧语义误读）已由 README 的 "Common Misreadings" 无版本快照表承担（2026-12-10 定案：不稳定期不建 CHANGELOG，见 X-13 退役记录）。**是否划去本条待项目所有者定案**；若保留，仅剩"v0.1.x 代码误读示例"一项未做。
- **反驳条件**：—（原反驳条件"预规范阶段 CHANGELOG 价值下降"已被上述定案吸收）。

### [X-11] 错误模型与 FFI/锁的交互没有被正面处理

- **论据**：
  - `types:80`：`panic` 打印诊断并**终止，不 unwind**。`OPEN_QUESTIONS:54-59` 把 task 级隔离推到 v2。
  - 后果链：
    1. `with { let! mut buf = m.lock(); … }` 持有 `Mutex` 时 panic ⇒ 进程 abort。锁状态无关紧要（进程死了）。
    2. C 库回调 Beryl 函数时 panic ⇒ 进程 abort，**在 `sqlite3_step` 中途**。C 侧的状态（事务、prepared statement、文件锁）不会被清理——但进程死了，OS 回收。对 SQLite 这类嵌入式库通常可接受。
    3. 但 `README:15` 宣称 "Zero-cost resource discipline where it matters"，而 `types:82` 说 v1 有 OS threads（`thread::spawn`）。**一个线程 panic 会 abort 整个进程**——OS 线程的隔离性为零。Rust 在 `panic = abort` 下也是如此，但 Rust 默认是 unwind，且 `std::thread` 的 `join` 能捕获 panic。
    4. `OPEN_QUESTIONS:57` 承认 "aborting a lightweight task or fiber without running `Drop::drop` would leak `affine` OS handles and leave shared `Mutex`es permanently locked or un-poisoned"——但 v1 只有 OS threads，所以泄漏不是问题（进程死了）。**真正的 v1 问题是：线程 panic = 进程死亡，没有 per-thread 隔离。**
  - `README` 完全没有提到"任何逻辑错误 = 进程 abort"这一 trade-off。
- **建议**：
  1. 在 `README` 的 Design Philosophy 或一份 "Guarantees and Non-Guarantees" 段里明确写："v1 的 `panic` 是进程级 abort：一个线程的逻辑错误会终止整个进程。`thread::spawn` 不提供 panic 隔离（v2 的 task 隔离待定）。"
  2. 明确 `with { let! }` 持有锁时 panic 的行为（v1：abort，锁状态无关）。
  3. 在 `OPEN_QUESTIONS:54-59` 补一句"v1 的 OS threads 无 panic 隔离"，让 v2 的 task 设计知道要解决什么。
- **反驳条件**：若认为"abort 是系统语言的正确选择"（避免 unwind 的 landing pad 与跨 FFI 的 UB），则本条只需文档，不需要设计改动。这正是 Rust 的 `panic = abort` 立场。

### [X-12] v2 预留过多，且 `dyn` 的预留是**功能缺失**而非预留

- **论据**：
  - `KW_RESERVED`（`syntax:50`）保留 10 个词：`effect` `handle` `async` `await` `gen` `yield` `for` `constexpr` `consteval` `constinit`（`dyn` 已于 2026-12-10 随 `dyn_type` 产生式转硬关键字）。
  - 语法预留：`with cap_expr { ... }`（`syntax:265` 的 v2 hook）、`fn_sig`/`fn_type` 的 `( "with" effect_row )?`（`syntax:149`/`:205`）、GAT 的 `generic_params?`（`syntax:126`/`:132`/`:142`）、`FnType` 的 `async`/`gen` flag（`compiler-architecture:35`）。
  - ~~**问题 1：`dyn` 是功能缺失**。`types:15` 与 `compiler-architecture:23` 都把 `dyn Trait` 算作 Slice 4 基线，但 `type` 产生式没有 `dyn` 形式（C-09）。保留关键字但不留产生式，使 Slice 4 基线不可达。~~（已随 C-09 于 2026-12-10 关闭：`dyn_type = "dyn" trait_bounds` 已落产生式；本条剩余 `for` 预留与产生式预留两项）
  - **问题 2：`for` 是纯未来税**。v1 没有 `for` 循环（只有 `while`/`loop`/`for!`），但 `for` 被 lexer 拒绝作标识符。用户不能有名为 `for` 的变量/函数/字段，收益为零。
  - **问题 3：产生式预留会引入"今天的成本"**。`syntax:265` 为了给 v2 的 `with cap_expr` 让路，v1 的 `with_expr` 必须 peek `"{"`；`syntax:149`/`:205` 在 `fn_sig`/`fn_type` 里留了 `( "with" effect_row )?` 槽。这意味着 parser 今天就要写这些分支（哪怕是 no-op），且"无回溯"的承诺依赖这些 peek。
  - `OPEN_QUESTIONS:105` 说 "v1 reserves grammar slots and keywords … while deferring implementation post-v1"。但**产生式预留 ≠ 关键字预留**。
- **建议**：
  1. **只保留关键字，不保留产生式**。`effect_row`、`with cap_expr`、GAT `generic_params?` 的产生式在 v1 删掉（v2 加回来时 parser 改动是局部的）。保留 `KW_RESERVED` 里的词（成本只是一个标识符黑名单）。
  ~~2. **`dyn` 必须现在补产生式**（C-09）——它不是 v2 特性，是 Slice 4 基线。~~（已关闭）
  3. **`for` 从 `KW_RESERVED` 移除**，或明确 v1 有 `for` 循环（目前没有）。若移除，`for!` 仍然是 attached token，不受影响。
  4. 在 `syntax` 的 v2 hook 注释里说明"产生式在 v2 加回时的最小改动面"，让今天的 parser 不必为未来的语法留分支。
- **反驳条件**：若 parser 的设计哲学是"预留产生式以避免 v2 破坏 LL(1) 性质"，则保留是合理的——但需要论证"v2 的 `with cap_expr` 若今天不留槽，v2 会破坏什么"。目前 `syntax:265` 只说 "disambiguates from `with { ... }` in LL(1) by peeking `\"{\"`"，这说明今天的 peek 已经足够，v2 的槽不是必需的。

### [X-14] 规范在"机制"上详尽，在"保证"上只有一句话——而其中几句是假的

- **论据**：文档对**机制**的描述非常详细：`rc_word` 的 ST/MT/persistent 三态、`with` 降级、Pratt 优先级表、完整的 EBNF。但对**保证**只有一句话，且多句不成立：

  | 宣称 | 位置 | 实际 |
  | --- | --- | --- |
  | "zero `'a` lifetime annotations" | `README:5` | 推断式 lifetime；负担从"写出来"变成"猜编译器为什么报错" |
  | "Zero-cost resource discipline where it matters" | `README:15` | 未定义 "where it matters"；Perceus 开销不可消除（X-09） |
  | "zero compiler special-casing" | `unsafe:46` | `PhantomData`/`dup_unchecked`/`is_copy`/`#[derive]`/`mark_mt`/`__WithExit`/`offset_of_payload` 全是特判（C-17 退役） |
  | "strictly non-escaping" | `memory:47` | `Dup` 档要求显式 `.dup()`，`Copy` 档直接返回——同一语法三套语义（D-11 第 1 条） |
  | "enforced by storing an owning `Rc` handle" | `types:69` | 库约定，编译器不强制（C-18） |
  | "Field declaration order **guarantees**" | `sample:166` | 同上（E-06） |
  | "zero heap allocation and zero Perceus RC traffic" | `compiler-architecture:34` | 零 RC 流量对，但每层 `let!` 有一次间接调用 + enum 构造/匹配（P-02 退役） |
  | "no pinning required since Perceus is non-moving" | `unsafe:84` | 这一条**成立**（Perceus 不移动对象），是少数可靠的宣称 |

- **问题**：一份"机制详尽、保证薄弱"的规范会被**正确实现**然后被发现**不健全**。因为实现者会照机制写，而保证只在最后被检验。
- **建议**：加一节 **"Guarantees and Non-Guarantees"**（放在 `README` 或单独文件），用**可反驳**的语言列出：
  1. **编译器证明什么**（每条指向规范里建立它的规则）：例如"`affine` 类型至多一个 owner（`memory:101` + CFG move-state pass）"、"跨线程 payload 的所有 Perceus 头在转移前升到 MT（`types:55-58`）"。
  2. **编译器不证明什么**：例如"不保证 cell reuse 发生（`memory:35` 是优化）"、"不保证 `with` 括号被内联"、"不保证 `Drop` 的父-子顺序（库约定）"、"不保证 `Vec::mark_mt` 是 $O(1)$（`types:57` 是 $O(N)$）"。
  3. **每条 "zero" / "enforced" / "strictly" / "never" 宣称必须指向建立它的规则**；无规则可指的宣称要么补规则、要么改措辞。
  这份清单会成为跨 agent 复核的**核对表**——比缺陷清单更能防止新缺陷产生。
- **反驳条件**：若认为"保证清单"会限制未来演进，可以只列 v1 的保证并标"v2 可能扩展"。清单的价值在于**当前可核对**。

### [X-15] 样例没有承担"可执行一致性检查"的职责

- **论据**：
  - `examples/sample-sqlite.brl`（315 行）是规范唯一的端到端样例，`README:59` 把它作为 "a fuller end-to-end example covering C FFI, `CStr`/`CString`, `Rc@(DbConnInner)`, `affine` typestate queries, `with { for! ... }`, and `[T]` slice borrows"。
  - 但它**无法通过规范自身的规则**：注释与规则不符（E-06）。（E-01 / E-02 已于 2026-12-10 关闭。）
  - 更根本的是：规范没有**测试策略**。没有"每条规则至少一条正例 + 一条反例"的要求，没有 compile-fail 测试清单，没有"样例必须通过类型检查"的约束。
  - 对跨 agent 协作，这尤其致命：每个 agent 会写自己的示例代码，示例之间会互相矛盾，而没有机械手段发现。
- **建议**：
  1. 把 `examples/sample-sqlite.brl` 升级为**规范的一致性检查**：要求它能通过规范的所有规则，且每条被演示的规则在注释里标注规则位置（`// memory:87`）。
  2. 加一份 `examples/compile-fail/` 清单：每条 `C##`/`M##` 至少一条反例。
  3. 在规范里加一条元规则："**每条规范性陈述必须有至少一个正例或反例**；无例子的规则视为未完成"。这会直接暴露"只有名字没有签名"的条目。
  ~~4. 把 `OPEN_QUESTIONS.md` 里"依赖未批准特性"的样例用法（E-01）标为 `needs-decision`，不作为规范演示。~~（E-01 已于 2026-12-10 随 inherent impl 重叠规则定案关闭）
- **反驳条件**：若项目阶段是"先定规范再写测试"，则第 1–3 项可以推迟，但**第 4 项（样例不依赖未批准特性）现在就该做**——招牌样例依赖 open question 会让所有读者以为该特性已批准。

### [X-16] 版本演化模式：架构层被重做，子系统层被逐字继承——这是本清单多数健全性缺陷的根因

- **论据**（v0.1.4 → v0.2 的实际 diff 证据）：
  - **架构层被重做**：默认布局（堆 RC → 内联优先）、闭包 kind（`fn` 逃逸 → `fn` 非逃逸）、move 显式性（显式 → 无标记）、`!` 的含义（消费标记 → with 糖转义）、tier 集合（`local`/`?Global`/`#[stack_first]`/`fip`/`fbip` 删除，新增 second-class places）、GATs（卖点 → deferred）、`RcRaw`（`!Send` + opt-in → `Rc` `!Send + !Sync` + `Arc`）。
  - **子系统层被逐字继承**（v0.1.4 与 v0.2 的文本几乎相同），由此产生了 S-03/S-04/S-05 与 C-06 的并发缺陷——即"架构层变更后未重新推导依赖该前提的子系统"。附录 B 完整记录了这批对照。
  - **问题**：v0.2 改了 `Rc` 的 auto-trait、改了闭包语义、删了 `fip` 验证，但没有重新推导依赖这些前提的子系统。
- **建议**：
  1. 为每个**架构层变更**列出"必须重新推导的子系统"清单（附录 B 即该清单的原始证据）。
  2. 在规范流程里加一条元规则："**架构层变更必须附带子系统影响分析**"，并在 `OPEN_QUESTIONS.md` 里为每条"待重新推导"的子系统建条目。
- **反驳条件**：若 v0.2 是"快速重写架构、子系统待后续统一"的中间状态，则逐字继承是有意的临时措施——但需要在文档里标出"这些子系统尚未按 v0.2 前提重新推导"，否则读者会以为它们已对齐。

---

## 9. 建议的修复优先级（剩余未决项）

按「风险 × 耦合度 × 修复成本」排序。S0 已全清（原第 1 组退役）；已关闭项已从下列各组移除。

### 第 1 组：核心语义与接口规则缺失（`C##` / `M##`）

- ~~**Trait 与 `dyn`**：C-09 / E-01 / E-02 / M-18~~（已于 2026-12-10 关闭；C-20 的 `data` 语义并入下一条）
- **ABI / 布局与求值**：**M-16**（`extern` ABI）· **M-17**（layout/ABI 独立文档，separate compilation 前置；**C-20** 的 `dyn data` 语义并入本批次定案，**D-13** 的 witness 终表随之写回）
- **其他局部规则**：**M-15**（`x.drop()` 与 `Drop` 内 `mem::forget`）· **M-19**（诊断）· **M-20**（成本表）

### 第 2 组：剩余文法（`G##`）

**G-09**（Pratt Level 1 复合赋值补全）· **G-10**（`extern` 单项属性位）

### 第 3 组：文档清理（`D##` / `E##`）

**C-18** · **C-19** · **D-07**–**D-09** · **D-11** · **E-06**

### 方向项（`X##`，待反驳或定案）

**X-02**（切片风险排序）· **X-04**（`move self` 调用点可见性）· **X-05**（防误读已由 README 表承担，划去待定）· **X-11**（panic 隔离文档面）· **X-12**（v2 预留）· **X-14**（Guarantees 段）· **X-15**（样例一致性检查）· **X-16**（架构变更影响分析元规则）

---

## 附录 A：审计覆盖的文件清单

| 文件 | 行数 | 审计深度 |
| --- | --- | --- |
| `README.md` | 98 | 全文 |
| `docs/memory-and-ownership.md` | 125 | 全文 |
| `docs/types-and-resources.md` | 83 | 全文 |
| `docs/unsafe-and-ffi.md` | 84 | 全文 |
| `docs/syntax-and-grammar.md` | 359 | 全文（含 EBNF 逐产生式、Pratt 表、14 条 parser note） |
| `docs/compiler-architecture.md` | 57 | 全文 |
| `docs/design-note-containers-and-projections.md` | 186 | 全文（**文件已删除**，内容存档于本清单当时的引用） |
| `docs/design-note-inline-layout-and-mvs.md` | 73 | 全文 + 与 v0.1.4 diff（**文件已删除**，v0.1.3 四条存档于 D-11） |
| `OPEN_QUESTIONS.md` | 109 | 全文 |
| `examples/sample-sqlite.brl` | 315 | 全文 |
| `summary.md` | 3 | 全文 |
| **合计** | **1492** | |

**v0.1.4 对照**（`git show HEAD:<file>`）：`docs/memory-and-ownership.md`（63 行）、`docs/types-and-resources.md`（58 行）、`docs/unsafe-and-ffi.md`（63 行）、`docs/syntax-and-grammar.md`（322 行）、`docs/compiler-architecture.md`（56 行）、`OPEN_QUESTIONS.md`（138 行）、`README.md`（81 行）。v0.1.3（`ca9be4d`）只有单文件 `DESIGN.md`（539 行）+ `sample-sqlite.brl`（311 行），未单独审计。

## 附录 B：v0.1.4 → v0.2 的语义变更清单（X-05 / X-16 的证据基础）

| 概念 | v0.1.4 | v0.2 | 影响的条目 |
| --- | --- | --- | --- |
| 默认 layout | Perceus 堆 RC cell（`[rc_word \| payload]`） | 内联优先（无 `rc_word` 头） | C-07, M-08, M-17 |
| `fn(...)` 闭包 | **逃逸**，只读 auto-capture（RC 值 `dup`） | **非逃逸**，直接借用外部栈槽位 | C-01, M-07 |
| `local fn(...)` | 非逃逸闭包（借用栈槽位） | 已删除（`fn` 承担） | C-01 |
| 逃逸闭包 | `fn(...)` | `move fn(...)` | C-01, M-07 |
| 闭包强制格 | `fn ⊑ local fn` | `move fn ⊑ fn`（单向） | C-01 |
| `move self` 调用点 | `query.close!()`（后缀 `!`） | `query.close()`（无标记） | X-04, E-06 |
| `!` 的用途 | `MOVE_SELF_BANG` | `let!` / `for!` / `break!` / `continue!` | X-05 |
| 显式 move | `foo(move x)` / `let mut b = move x` | 无标记（last-use 自动） | X-04 |
| 复用时的隐式 dup | "Regular RC implicitly `dup`s in $O(1)$" | 编译错误（必须显式 `.dup()`） | D-11 |
| `x: T` 逃逸契约 | 4 档（Regular RC / affine / local / Copy） | 3 档（Dup / affine / Copy） | D-11 |
| `fip` / `fbip` | 可验证零净堆分配 + `fip` 尾递归强制 | 已删除，改为静默优化 | X-03 |
| `local type` / `?Global` | 存在 | 已删除（second-class places 取代） | M-04, M-05 |
| `#[stack_first]` | 存在（软提示） | 已删除（内联优先） | — |
| GATs | "clean, first-order type families"（卖点） | deferred post-`v1` | X-12 |
| `RcRaw@(T)` | `!Send`（Sync 未定）+ `unsafe impl@(T: Send) Send` opt-in | `Rc@(T)` `!Send + !Sync` + 新增 `Arc@(T)` | C-06, C-11, X-10, S-03 |
| `&x` 的目标 | "for Regular RC types, `&x` points to the storage slot holding the RC handle" | "`&x` points directly to `x`'s inline value/slot" | 随 layout 翻转，正确 |
| `*T` / `*mut T` 界 | `T: ?Dup + ?Global` | `T: ?Dup`（`?Escapable` 随 `glvalue` 消除删除） | M-08 |
| `*T` 字段禁止于 | Regular RC `type` | `boxed type` | C-07 |
| `Result` layout | `#[stack_first]`（unboxed） | 普通 inline `type` + `#[derive(Copy, Eq, Debug)]` | — |
| `Send` opt-out | `extern type` / `*T` / `RcRaw` → `!Send` | 同样的 + `Rc` → `!Send + !Sync`；新增 `Cell`/`RefCell`/`Mutex`/`Arc` 规则 | C-11, M-06 |
| `OnceLock@(T)` | 存在于 `RcRaw` 的 rationale | 已删除 | — |
| 溢出饱和 | `rc_word = 0` / clamp | CAS + 饱和哨兵（S-04/S-05 修复） | S-04, S-05 |
| `Send::mark_mt` 合成 | "skipping `Copy`/`!Send` fields" | 全可达头字段覆盖（S-03 修复） | S-03 |
| `WeakBlock` + ST→MT on downgrade | 存在 | 双轨 `Weak`/`ArcWeak`（C-06/X-10 修复） | C-06, X-10 |
| `anchor` / `unanchor` | `anchor` / `unanchor!`（仅名字） | 随 `glvalue` 消除整体移除 | M-01 |
| "enforced by storing an owning `Rc` handle" | `types` §4.2 | 仍逐字相同 | C-18 |
| `Vec::mark_mt` $O(N)$ | 存在 | 仍逐字相同 | M-20 |
| "no pinning required since Perceus is non-moving" | 存在 | **逐字相同** | （成立） |

---

**清单结束。** 新增条目请遵循 §0 的 ID 与字段约定（退役编号不回收）；复核请改 **状态** / **复核** 字段，关闭后移入该节「已退役」索引，不要新建平行文档。
