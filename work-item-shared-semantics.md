# Work Item: 共享值语义、模式家族与 RC 家族规范

| 字段 | 内容 |
| --- | --- |
| **状态** | Draft v3 — 共享容器 / 模式家族 / 原子传播定案（2026-12-18）；剩余开放项见 §10 |
| **模块** | Type System / MIR / Runtime / ABI |
| **前置假设** | Affine-by-default、无一等逃逸引用（仅词法借用 + CPS 视图）、`Send` / `Sync` 约束、`work-item-abi.md` A-25 内部调用约定 |
| **核心目标** | 在保留默认零隐式拷贝与确定性资源管理的前提下，提供低摩擦、静态无环的纯值共享域；`shared`（扁平内联）与 `boxed`（堆 CoW 节点）声明模式泛型家族，原子性由根类型选择并向下传播，`impl generic` 让全模式 impl 内未 pin 共享家族跟随 `Self`；与 v0.3 的 `Rc`/`Arc`/`boxed`/`RefCell` 家族为**替换**关系，非并存 |

---

## 0. 决议记录（2026-12-18 讨论收敛项）

| 议题 | 决议 |
| --- | --- |
| `cow struct` / `cow enum` / `ref type` | 拒绝。保留 `boxed type`（布局词，属 `type_mod` 家族）；`CoW` 仅作文档叙述词 |
| `boxed` 默认语义 | `boxed type` ≡ `boxed(generic) type`：声明一个模式泛型家族；裸类型使用仍默认 non-atomic |
| 固定模式声明 | `boxed(atomic) type` / `boxed(non_atomic) type` 是声明级 pin；相反的使用点限定或原子传播与之矛盾时拒绝，不重写 |
| 原子性表达 | 类型根前缀 `atomic` / `non_atomic`，均为上下文关键字、LL(2)；不污染 `@(...)` 泛型参数表；`sync::` 别名集取消 |
| `shared type` | 新增：扁平内联 `Share` 模式泛型家族（零堆头、自动 `Share`、禁自定义 `Drop` / `#[repr(C)]`）；普通 `type` 仍非模式家族，传播不改写其具体字段，v1 不开字段级 `generic` |
| `impl` 模式选择 | `impl generic Family` / `impl Trait for generic Family` 为全模式 impl，头与体内未 pin 共享家族跟随 `Self`（抽象 `M_self` 检查一次）；`impl Family` 等价 `impl non_atomic Family`，裸名全局恒等于 `non_atomic` |
| 原子传播 | `atomic` 从根向下传播到未显式 pin 的具体共享家族（`shared`、`boxed` 及内建共享家族），包括声明字段与嵌套泛型实参；可穿过无模式普通泛型构造器（仅改写其泛型实参）；`non_atomic` 不传播 |
| 混合模式 | `atomic Shared@(non_atomic Shared)` 拒绝；`non_atomic Shared@(atomic Shared)` 合法。原子外层不能借传播吞掉显式 local pin |
| 普通类型参数 | 传播到 `T` 即停止；`T` 始终是调用者给出的精确类型，绝不因外层 atomic 被重写。线程安全由 `Send` / `Sync` 与载荷约束检查 |
| 共享缓冲容器 | `SharedString` / `SharedVec@(T: Share)` 进入 v1：一句柄、单分配、整缓冲 CoW；`SharedMap` 等另案，不机械扩族 |
| `^M` 表面模式参数 / ZST marker / 默认类型参数 | 拒绝。编译器内部保留模式实例化键，但源语言不暴露第二套 generic kind |
| `SharedCell` → `RcCell` | 与 `Rc@(Cell@(T))` 严格同构，类型删除 |
| `Arc` / `ArcWeak` | 死亡。`atomic Rc` / `atomic Weak` 接管 |
| `Freezable` | 改名 `Freeze`；`!Freeze` 结构属性别名退役，统一叫 `interior` |
| `Frozen@(T)` | 保留，作为模式泛型只读快照家族；A-25 的 "frozen caller slot" 改 read-locked |
| `.alias()` | 删除，统一 `.clone()` |
| `+0` / `+1` / `inout` | Perceus 词汇弃用，对齐 A-25 参数模式 |
| O-S7 — exact RC / Reuse Token | **不作语言承诺**。词法 `Drop` 与 raw-pointer liveness 保持规范；唯一 `mut` 与 consuming move 复用为基线；编译器只能在不可观察时做 as-if 提前释放/复用 |
| 闭包环境 | owning `move` 闭包按 captures 结构推导 `Share` / `Freeze`；全部 captures 为 `Share` 则闭包为 `Share`，全部为 `Freeze` 则闭包为 `Freeze` |
| 重入策略 | 无 panic。分层：`MutBox` 编译期 / `Cell::compare_and_swap` 数据期 / `set` 发布语义（last-writer-wins） |
| `try_update`（块内版本字） | 拒绝。由句柄载荷上的 `Cell::compare_and_swap` 取代 |
| 跨线程快照槽 | v1 不提供。`atomic Rc@(Cell@(...))` 中 `Cell: !Sync` 结构性覆盖；post-v1 arc-swap 类原语 |

---

## 1. 定位：替换关系与目标

### 1.1 设计目标

1. **默认安全与零意外深拷贝**：`String`、`Vec@(T)`、`Map` 与普通 `type` 默认仿射；共享缓冲必须显式选择 `SharedString` / `SharedVec`，普通业务代码不承担计数维护与静默深拷贝风险。
2. **纯值域天然无环**：所有共享纯值类型在类型层面构成 DAG；无需 tracing cycle collector，纯值侧不支付 `Weak` 计数开销。
3. **根类型显式染色**：堆共享与原子 RC 均由类型拼写可见；`atomic` 只需标在根，未 pin 的共享子图继承；`non_atomic` 保留局部精确控制，但不制造无用的 atomic-outer/local-inner 组合。
4. **缓冲与节点各司其职**：`boxed` 提供名义节点浅 split，`SharedString` / `SharedVec` 提供整缓冲 CoW，`Frozen` 提供一次性只读发布；禁止用 `Frozen` 充当所有普通字符串/数组叶子的通用替代品。
5. **低摩擦且可预测的 ABI**：无一等逃逸引用保证平凡可重定位；内部调用约定完全复用 A-25；所有模式在单态化后消失，无运行时 mode 分支。

### 1.2 非目标

* 不引入一等逃逸生命周期标注。
* 不在纯值域内支持共享内部可变性。
* 不提供通用 `Cow<T>` 包装器。
* 不提供源语言 `^M` 模式参数、模式 bound 或跨普通 `T` 的类型重写。
* 不做自下而上的 atomic 推断：atomic 子节点不会把父节点提升为 atomic。
* 不把传播当作既有值转换：non-atomic 分配转为 atomic 仍须消费唯一句柄的 `try_into_atomic`（v1 仅在 `Frozen` / `Rc` 上提供）。
* 不提供源语言 exact-RC 或 Reuse Token 保证；生命周期优化不得改变可观察行为。
* **不做运行时 ST/MT 提升**：原子性钉进编译期类型身份，运行时转换仅保留 `try_into_atomic` 一个受控口子。

### 1.3 对 v0.3 的替换映射（clean cutover，无兼容层）

| v0.3 现行 | 新体系 | 备注 |
| --- | --- | --- |
| `Box@(T)` | 保留不变 | 零头唯一指针 |
| `Rc@(T)` / `Weak@(T)` | 模式泛型家族 `Rc` / `Weak` | 裸用 non-atomic；`atomic Rc` / `atomic Weak` 为原子实例 |
| `Arc@(T)` / `ArcWeak@(T)` | **删除** → `atomic Rc@(T)` / `atomic Weak@(T)` | 统一根前缀，不再生成 `sync::` 别名 |
| `boxed type` | **默认 ≡ `boxed(generic)`** | 字段仍须 `Share`；atomic 实例额外地要求字段 `Send + Sync`；split 为浅 `dup` |
| —（新增 pin） | `boxed(atomic)` / `boxed(non_atomic)` | 固定声明模式，禁止相反限定或传播覆盖 |
| —（新增共享缓冲） | `SharedString` / `SharedVec@(T: Share)` | 一句柄、单分配、整缓冲 CoW，均属于 `Share` 纯值域 |
| `RefCell@(T)` | **删除** → `MutBox@(T)` | 见 §3.3 |
| `Cell@(T)` | 保留名字，语义修订 | `get: T: Share`；经共享访问可变 |
| —（新增） | `Frozen` 模式家族、`Share` / `Freeze` / `Boxed` 封闭 trait、`Cell::compare_and_swap` | 本 work item 主体 |

`work-item-abi.md` 的 A-10 / A-11 / A-12 / O-05 中冲突条款由本 work item supersede；mangling 与 `.bmeta` 增补挂 O-11。

### 1.4 命名原则

* **纯值域用语义名**（`Share`、`Freeze`、`Frozen`、`SharedString`、`SharedVec`）；**可变逃生舱用机制名**（`Rc`、`Weak`、`Cell`、`MutBox`、`Boxed`）。
* `SharedVec@(T)` 不等于 `Rc@(Vec@(T))`：前者是可写值语义整缓冲 CoW，后者是共享身份、只读访问。
* `Frozen` 是仿射图的一次性只读发布边界，不是普通共享字符串/向量的拼写替代。
* `Box`（唯一）/ `boxed`（共享 CoW 节点）加入 `str`/`String`、`CStr`/`CString` 的既有 DNA；README Common Misreadings 增行说明。

---

## 2. 类型层级与封闭 Trait

层级：`Copy ⊆ Share ⊆ Freeze`，且 `Share ⊆ Clone`。

| 约束 / 类别 | 编译器封闭 | 允许内部可变性 / 副作用 `Drop` | 复制语义与重入安全性 | 典型类型 |
| --- | --- | --- | --- | --- |
| **Affine（默认）** | — | 均允许 | 仅 `move` 与词法借用，不可隐式复制 | `File`、`Mutex`、`String`、`Vec@(T)`、`Cell@(T)`、`Rc@(T)` |
| **`Freeze`** | 是 | 均禁止（仅放行纯内存回收 `Drop`） | 不限复制成本；允许装入 `Frozen` | 所有 `Share` 类型、`String`、`Vec@(T: Freeze)` |
| **`Share`** | 是 | 允许内部可变性禁止；仅放行 `#[unsafe(pure_drop)]` `Drop` | $O(1)$ 句柄复制或按活跃字段浅复制、不可失败、**绝不执行用户代码** | `Copy`、`#[derive(Share)]`、`shared`、`boxed`、`Frozen`、`SharedString`、`SharedVec` |
| **`Copy`** | 是 | 均禁止（且无 `Drop`） | 纯按位 `memcpy`，无计数胶水 | 基础数值、纯 POD 结构体 |
| **`Clone`** | **否**（开放） | 均允许 | 任意成本（可能 $O(N)$），允许执行用户代码 | `String`、`Vec@(T: Clone)`、所有共享句柄（无条件计数 +1） |

### 2.1 强制不变量

* **`Share` 与 `Freeze` 禁止手写实现**：仅由编译器基于递归字段检查自动验证并合成，确保 `Cell::get` 快照零重入漏洞、纯值图严格无环。
* **消除双写税**：`#[derive(Copy)]` 自动推导 `Share` 与 `Freeze`；`#[derive(Share)]` 自动推导 `Freeze` 与 `Clone`。
* **闭包环境结构推导**：owning `move` 闭包的所有 owned captures 均为 `Freeze` 时闭包为 `Freeze`，均为 `Share` 时闭包为 `Share`。`Share` 闭包由编译器生成的 `Clone` 仅逐 capture 发射 `dup`，析构仅逐 capture 释放，不执行开放用户代码；仅满足 `Freeze` 而非 `Share` 的闭包（如捕获 `String`）不享有 `dup_glue`，捕获 `Rc` / `Weak` / `Cell` 等逃生舱时自动排除。borrowing `remote` 闭包不可存储，不进入该规则；无捕获函数指针沿用 `Copy ⊆ Share ⊆ Freeze`。
* **`Clone` 与 `Freeze` 正交**：`Clone` 不蕴含 `Freeze`；`Freeze` 不蕴含 `Clone`。
* **`Freeze := !interior ∧ 纯 Drop`**：
  * 无自定义 `impl Drop` 的类型：自动满足 `Freeze` iff `!interior` 且所有字段（含 `PhantomData@(T)`；`PhantomData@(OpaquePointee)` 豁免值检查）均满足 `Freeze`，显式排除的 `Rc`/`Weak` 逃生舱除外。
  * 自定义 `impl Drop`：默认 `!Freeze`，除非块标注 `#[unsafe(pure_drop)]`，由库作者承诺仅做内存回收与字段析构；编译器仍强制检查 `!interior` 与全字段 `Freeze`。
  * `Box`、`Vec`、`String`、`Map`、`Slab`、`CString`、`SharedString`、`SharedVec` 均依此标注。
  * 既有 `!Freeze` 别名退役，结构属性统一称 `interior`。

### 2.2 freeze 词族

```text
trait Freeze {
    fn freeze(move self) -> Frozen@(Self);
}
```

* `Frozen` 是模式泛型家族。`Freeze::freeze` 是编译器已知的家族构造器，其隐藏返回模式由期望类型选择；无约束调用（或作为无期望模式的函数值使用）默认 non-atomic。这是内建构造器规则，普通用户函数不会仅因返回裸 `Frozen` 就获得返回模式多态：

```text
let local = v_local.freeze();
let shared: atomic Frozen@(Vec@(u8)) = v_shared.freeze();
```

* `Frozen` 通过只读 `Deref` 暴露内容，不实现 `DerefMut`；下列全模式 impl 中的 `Self` 是当前具体实例，`try_thaw` / `thaw` 等使用关联函数，避免遮蔽 `T` 上同名方法：

```text
impl@(T: Freeze) generic Frozen@(T) {
    fn try_thaw(move f: Self) -> Result@(T, Self);       // 唯一时零拷贝移出
    fn thaw(move f: Self) -> T where T: Clone;          // 唯一时零拷贝移出；共享时显式深拷贝
    fn as_ptr(f: Self) -> *T;
    unsafe fn into_raw(move f: Self) -> *T;
    unsafe fn from_raw(ptr: *T) -> Self;
}
```

---

## 3. 语法形态与家族矩阵

### 3.1 纯值域

* **扁平纯位拷贝**：`#[derive(Copy)] type Point { x: f32, y: f32 }` — 布局不变。
* **扁平浅共享**：`#[derive(Share)] type Pair@(T, U) { first: T, second: U }` — 布局不变；浅复制按活跃字段发射 `dup`，生成条件实现 `T: Share, U: Share`。
* **扁平内联模式泛型家族（`shared type`）**：

```text
shared type Author {
    name: SharedString,
    email: SharedString,
}
// 扁平内联布局（无 RC 控制块），自动满足 Share（无需手写 #[derive(Share)]）；
// Author 为 non_atomic 实例，atomic Author 将未 pin 字段传播为 atomic。
```

  所有值字段必须满足 `Share`（泛型参数同 `boxed` 须显式标 `T: Share`；atomic 实例额外要求 `Send + Sync`）；允许在单个字段上显式标 `non_atomic` 以停止传播。禁止手写 `impl Clone` / `impl Drop` / `#[derive(Copy)]` 与 `#[repr(C)]` / `extern`。普通 `type`（不含 `shared` / `boxed`）**不是**模式泛型家族；`atomic` 传播不改写其具体字段，v1 亦不提供字段级 `generic`。
* **名义装箱写时复制（默认模式泛型）**：

```text
boxed type Ast { ... }                 // ≡ boxed(generic)：裸用 local，atomic Ast 为原子实例
boxed(generic) type Json { ... }       // 同一语义的显式形式
boxed(atomic) type RouteTable { ... }  // 固定 atomic pin
boxed(non_atomic) type LocalAst { ... }// 固定 non-atomic pin
```

  堆上单一 RC 控制块；`enum` 判别式与载荷连续存放同箱；所有字段必须满足 `Share`（泛型 `boxed type` 用于值字段的类型参数须显式标 `T: Share`；`PhantomData@(T)` 按 `field_ty: Share` 统一检查，会拒绝 `interior` 的 `T`）。atomic 实例 / `boxed(atomic)` 声明额外要求字段 `Send + Sync`（`boxed(atomic)` 须在声明处显式标 `T: Share + Send + Sync`）。v1 禁止泛型 `boxed` 的非正则自引用（多态递归，如 `Nested@((T, T))`），后续可按需放宽为有限展开深度或随 post-v1 VWT 解除。`mut` 投影且计数大于 1 时自动 `split`（浅 `dup`，绝不执行用户代码）；禁止手写 `impl Clone` / `impl Drop` / `#[derive(Copy)]`。
  `*T` / `*mut T` 作为 `Copy ⊆ Share` 可进入 `Share` / `boxed` 字段；裸指针仍 `!Send + !Sync`，因此拒绝 atomic 实例，且解引用必须通过 `unsafe`。

* **共享缓冲叶子**：

```text
type SharedString;                    // 模式泛型家族
type SharedVec@(T: Share);            // 模式泛型家族；atomic 实例要求 T: Send + Sync

boxed type Config {
    name: SharedString,
    items: SharedVec@(SharedString),
}
// local Config：全部默认 local；atomic Config：根与两个共享字段均 atomic。
```

  `SharedString` / `SharedVec` 均为 1-word 句柄指向单分配 `[rc_word | len | cap | bytes/elements]`；`.clone()` 为 $O(1)$ 计数 +1。唯一时原地修改并沿用几何增长；共享时 `mut` 自动整缓冲 CoW：复制字节或逐个 `dup` 活跃元素，不调用开放 `Clone`。`SharedVec` 的元素 bound 为 `Share`，避免共享 mutation 静默深拷贝任意用户图。普通切片/子串读取沿用 `str` / `[T]` 非逃逸视图，v1 不承诺可逃逸共享子切片。

* **粗粒度只读快照**：`Frozen@(T) where T: Freeze` — 承接仿射类型（含 `String`、`Vec@(T)`）构建完成后的只读共享；不是 `SharedString` / `SharedVec` 的替代。
* **`SharedMap` 等容器**：不进入本批次。整表 CoW 与持久 map 是不同成本模型，须单独设计，不因命名相似机械扩族。

### 3.2 模式选择、传播与 pin

1. **声明默认 generic**：`boxed type` ≡ `boxed(generic) type`。`boxed(atomic)` / `boxed(non_atomic)` 是固定 pin，不是另一套默认。
2. **裸使用的默认**：非传播上下文中的裸共享家族选择 non-atomic；`non_atomic` 在根位置仅是更显式的同义选择。
3. **atomic 向下传播**：`atomic Family` 将根固定为 atomic，并把未显式 pin 的具体共享家族（`shared`、`boxed` 与内建共享家族）字段与泛型实参选择为 atomic。传播可穿过 `Option`、`Vec`、普通 affine 泛型 wrapper 等无模式构造器的**泛型实参**，但不改变这些构造器自身或其具体声明字段。
4. **non-atomic 不传播**：`non_atomic Outer` 只 pin 外层；内层裸家族各自默认 local，显式 `atomic Inner` 合法。
5. **矛盾 pin 拒绝**：atomic 传播遇到 `non_atomic` 字段、实参或固定声明即报错，不静默覆盖。因此 `atomic Shared@(non_atomic Shared)` 非法，`non_atomic Shared@(atomic Shared)` 合法。
6. **普通 `T` 是精确类型**：`atomic SharedVec@(T)` 只选择外层；传播在 `T` 停止。若实例化 `T = non_atomic SharedString` 不满足 atomic 容器载荷约束则报错，绝不重写为 `atomic SharedString`。
7. **抽象与合约边界**：普通 `type`（非 `shared`/`boxed`）、固定模式声明和按 RHS 已选实例定名的 type alias 不被重建；传播不改写普通函数签名、裸指针或 FFI 合约。需要变化这些位置时必须逐点显式书写（`impl generic` 除外，见规则 9）。
8. **构造表达式不做反向提升**：`let x: atomic Json = Json::parse(s);` 由期望返回类型选择 atomic；struct 字面量（如 `let c: atomic Config = Config { name: SharedString::from("a"), ... };`）同样将期望模式向下传至字段初始化表达式；`let x = Json::parse(s);` 在构造点无约束即默认 local。禁止 `atomic Json::parse(s)` 表达式拼写。可由调用点选择的关联构造器必须定义在 `impl generic` 中并返回 `Self`；普通固定模式函数不能靠调用点改写返回类型。
9. **impl 选择**：对模式泛型家族，`impl generic Json`（及 trait impl `impl Trait for generic Json`）是全模式实现，其头部与体内未 pin 的共享家族默认跟随 `Self` 的模式（编译器以抽象 `M_self` 检查一次；显式 `atomic` / `non_atomic` 仍固定具体模式）。`impl atomic Json` / `impl non_atomic Json` 是具体实例实现；**不写修饰词的 `impl Json` 等价 `impl non_atomic Json`**（在 `atomic Json` 上误调时诊断建议改为 `impl generic Json`）。固有方法冲突时具体 impl 优先；全模式 trait impl 与具体 atomic/non-atomic trait impl 重叠，无 specialization，按普通 coherence 拒绝。
10. **传播不等于线程安全**：`Cell`、裸指针及其他载荷仍由结构 `Send` / `Sync` 与各 atomic 家族载荷约束裁决。

```text
SharedVec@(SharedString)                    // local / local
atomic SharedVec@(SharedString)             // atomic / atomic
atomic SharedVec@(non_atomic SharedString)  // error：矛盾 pin
non_atomic SharedVec@(atomic SharedString)  // local / atomic，合法

atomic SharedVec@(Option@(SharedString))     // atomic Vec，Option@(atomic SharedString)
atomic SharedVec@(T)                        // atomic Vec；T 不重写
```

### 3.3 可变逃生舱家族（全部严格 `!Share` 且 `!Freeze`）

| 类型 | 语义定位 | 关键约束与接口 |
| --- | --- | --- |
| **`Rc` + `Weak`** | 任意仿射资源的按需 RC；裸用 local，`atomic Rc` / `atomic Weak` 为原子实例 | 2 字头 `[strong \| weak \| T]`；接受任意 `T`；`.clone()` 无条件；`try_with_mut` 需 `strong == 1 ∧ weak == 0`；唯一可能成环的逃生舱，配套 `Weak` |
| **`Cell@(T)`** | 单线程 inline 可变槽位，经共享访问可变 | 透明内联布局；仿射；`set`/`replace`/`into_inner` 对任意 `T` 开放；`take` 要求 `Default`；`get` 要求 `T: Share`；`compare_and_swap` 见 §3.4；恒 `!Sync` |
| **`MutBox@(T)`** | 词法作用域原地独占访问 | `with_mut(mut self, f)` 独占性全静态；透明内联布局，无守卫无标志位；`Rc@(MutBox)` 因只读 Deref 而成为死端 |

`Cell` 恒已初始化。`take(self)` 等价于 `self.replace(Default::default())`，默认值在置换前求值；`Option@(U)` 对任意 `U` 提供无条件 `Default = None`，因此 `Cell@(Option@(U))::take()` 始终可用。

`Cell` 自身没有 RC 模式，也不执行原子操作。`get` 调用 `Share` 的 `dup_glue`；CAS 对 `T: Boxed` 使用编译器已知的 `Clone::clone` 句柄 retain（封闭家族保证不执行开放用户代码）；析构统一走 `drop_glue`。`T` 为 atomic 句柄时由该句柄自己的实现执行原子计数，比较本身仍是单线程重入检测。

### 3.4 重入语义与 `compare_and_swap`

重入的正确性答案分层，**无 panic 模型**：

| 场景 | 层 | 失败表现 |
| --- | --- | --- |
| 词法可追踪的独占访问 | `MutBox::with_mut` | **编译错误** |
| 重入窗口 + 句柄槽载荷 | `Cell::compare_and_swap` | 显式失败返回，调用方收敛 |
| 纯发布（最新值槽） | `Cell::set` | 文档化 last-writer-wins |
| 积累热点 | 原子整数 / channel | — |

```text
impl Cell@(T) {
    fn compare_and_swap(self, expected: T, move new: T) -> Result@((), T)
        where T: Boxed
    -- Ok(())       落槽：new 所有权转入槽，被换下的旧句柄 rc_dec
    -- Err(current) new 析构；current 为槽内现值 clone/retain，重试循环自包含
}
```

* **`Boxed`**：封闭 marker，收"1 字 RC 句柄族"——`boxed`、`Frozen`、`Rc`、`Weak`、`SharedString`、`SharedVec`。`Option@(T)` 即使在 A-15 下具有 1 字空位优化，v1 也不纳入 `Boxed`。
* `expected` 按 **1 字句柄指针身份**比较（非值相等 `==`；两个空 `Weak` 句柄均视为 `0 == 0`）。
* `Cell` 恒 `!Sync`，compare 与 swap 之间不可能跨线程穿插；风险窗口在 `get` 与 CAS 之间的用户代码。即便载荷是 atomic 句柄，CAS 仍只检测单线程重入，**没有 atomic Cell 路径**。
* `Boxed` 是封闭家族，其 `Clone::clone` 均为编译器已知的句柄 retain；因此 `Rc` / `Weak` 虽为 `!Share`，也可在 `Err(current)` 路径安全复制。CAS 不调用 `Share` 专属的 `dup_glue`。
* 内存安全依赖"先完成槽位写入（`Ok`）或先 `clone(current)`（`Err`），最后析构被换下旧值或被拒 `new`"。
* **失败返回 `current` 而非退款 `new`**；绝不自动重试。
* v1 不给 `Cell` 加 observer / set 回调。
* 扁平多字载荷不给 CAS；扁平单字槽的 RMW 属原子整数 / `MutBox` 地盘。

槽载荷优先声明为 `boxed type`，可同时满足 `Share` 与 `Boxed`：

```text
boxed type AppState { ... }
state: Rc@(Cell@(AppState))
type AppStateSlot = Rc@(Cell@(Frozen@(AppState)))

Rc@(Cell@(atomic Frozen@(AppState)))
// 推荐：外层 Rc 默认 non_atomic（因 Cell: !Sync 留在当前线程），仅叶子 Frozen 为 atomic。
atomic Rc@(Cell@(Frozen@(AppState)))
// 合法但通常不划算：atomic 沿泛型实参传播到 Frozen，外层 Rc 也被迫走原子 RC，却仍因 Cell: !Sync 不能跨线程。
```

既有类型别名是组合咒语的泄压阀，不新增单实参去括号或第二套 atomic 拼写。

---

## 4. Grammar Patches（syntax-and-grammar.md 候选批次）

```text
(* `boxed` 为硬关键字；shared / atomic / non_atomic 保持上下文关键字。
   generic 仅在 boxed(...) 与 impl self-type 槽位按 IDENT 文本识别，不占用普通标识符。 *)
KW_HARD    += "boxed" ;
KW_CONTEXT += "shared" | "atomic" | "non_atomic" ;

attr = ( path | "unsafe" ) ( "(" attr_arg_list? ")" )? ;

mode_lit   = "atomic" | "non_atomic" ;
family_lit = "generic" | mode_lit ;
type_mod   = "remote" | "shared" | "boxed" ( "(" family_lit ")" )? ;

(* 普通类型/泛型参数语法不变，不加入 ^M。 *)
generic_param = IDENT ( ":" trait_bounds )? ;
generic_args  = "@(" type_list? ")" ;

(* 模式限定只接受 path_type，不接受 atomic *T / atomic (T, U) 等形态。
   `generic` 仅允许出现在 `impl_decl` 的 self-type 位置（impl generic T / impl Trait for generic T）。 *)
qualified_type = mode_lit path_type ;
type += qualified_type ;
impl_type      = family_lit path_type | type ;
```

解析器注记：

1. **`boxed(...)` 仍严格 LL(1)**：`boxed` 为硬关键字，后随 `(` 或 `type`；`generic` / `atomic` / `non_atomic` 在该槽位直接比对 IDENT 文本。
2. **类型根前缀为 LL(2)**：解析 `type` 时若当前 IDENT 文本为 `atomic` / `non_atomic` 且下一 token 为 `IDENT`，提交 `qualified_type`；否则沿普通 `path_type`。
3. 因此 `atomic::T`、`atomic@(T)`、单独 `atomic`、`impl atomic for T` 都仍是普通路径；`atomic T` 为限定类型。两个相邻 IDENT 本来就不可能组成合法 `type`，不存在两个合法解析竞争。
4. `impl_decl` 复用 `impl_type`：`impl generic T`、`impl atomic T`、`impl non_atomic T`、`impl Trait for generic T`、`impl Trait for atomic T`、`impl@(T: Freeze) non_atomic Frozen@(T)` 均为 LL(2)。`generic` 不允许出现在 `let`、字段或函数参数等普通 `type` 位置。
5. `impl generic Trait for T`、`impl atomic Trait for T`、`T: atomic Trait`、`dyn atomic Trait` 均可解析，但语义拒绝：模式限定属于共享 self type 家族，不属于 trait。`impl@(T) atomic T` / `impl@(T) generic T` 同样语义拒绝，因为普通 `T` 不是模式家族构造器。
6. 表达式 grammar 不增加 `atomic Json::parse()`；构造点由期望类型选择，见 §3.2 规则 8。
7. `#[unsafe(pure_drop)]` 仍由 `attr` 头允许硬关键字 `unsafe`，语义层限制只能贴在 `impl ... Drop for ...` 上。

---

## 5. 隐藏模式实例化、auto-trait 与可靠性

### 5.1 编译器内部模式键

模式仍是具体类型身份与 codegen 键，但不是源语言 generic kind。编译器可把 `boxed(generic)` 与内建共享家族 Desugar 为隐藏模式形参，把根限定与传播 Desugar 为具体模式实参；源语言不暴露 `^M`、mode bound、mode variance 或第二套参数推断。

默认与传播只解析**未 pin 的具体共享家族出现位置**。普通类型参数、alias、函数/指针/FFI 合约不参与重写。atomic 子节点不能反向提升父节点。

### 5.2 统一拼写

```text
Rc@(T)                    // local
atomic Rc@(T)             // atomic

Frozen@(T)                // local
atomic Frozen@(T)         // atomic

SharedString              // local
atomic SharedString       // atomic

boxed(atomic) type GlobalState { ... }
// 已固定 atomic；使用点直接写 GlobalState。
```

不再提供 `sync::Rc` / `sync::Weak` / `sync::Frozen` / `sync::SharedVec` 别名；`atomic` 是用户家族与内建家族的唯一通用拼写。

### 5.3 `Send` / `Sync` 与载荷规则

* non-atomic `Frozen` / `boxed` / `Rc` / `Weak` / `SharedString` / `SharedVec` 恒 `!Send + !Sync`，禁止 scoped thread 借共享引用并发执行非原子 clone/drop。
* atomic 版本 `Send + Sync` iff 载荷 / 字段满足各家族 `Send + Sync` 规则；`boxed` atomic 实例在类型形成时即要求字段 `Share + Send + Sync`，`SharedVec` atomic 实例要求 `T: Share + Send + Sync`。因此 `impl` 头 well-formedness 会拒绝 `impl@(T: Share) atomic Foo@(T)`（缺失形成 `atomic Foo@(T)` 所需的 `Send + Sync` bound）。
* generic 家族声明与 `impl generic` 体内以抽象模式键 `M_self` 检查（保守按 `!Send` / `!Sync` 裁决，未 pin 共享家族跟随 `M_self`，与固定 `non_atomic`/`atomic` 签名冲突当场报错），落定具体实例后按具体规则解析；需要跨线程的普通泛型函数直接写 `T: Send + Sync`。
* 原子传播只选择共享家族模式，不豁免 `Cell: !Sync`、裸指针、FFI 或其他 payload 约束。

### 5.4 `try_into_atomic`（唯一的纪律翻转口）

```text
impl@(T: Freeze) non_atomic Frozen@(T) {
    fn try_into_atomic(move f: non_atomic Frozen@(T)) -> Option@(atomic Frozen@(T))
        where T: Send ;
}

impl@(T) non_atomic Rc@(T) {
    fn try_into_atomic(move r: non_atomic Rc@(T)) -> Option@(atomic Rc@(T))
        where T: Send ;
}
```

可靠性论证：

1. **签名 consuming**：`Frozen` 前置 `strong == 1`，`Rc` 前置 `strong == 1 ∧ weak == 0`，消费后不存在残留 non-atomic 句柄。
2. non-atomic 家族恒 `!Send + !Sync`，翻转时刻既无跨线程所有者，也无 scoped thread 共享借用者；同线程普通写后转入原子纪律合法。
3. `Rc` 的 `weak == 0` 不可省，避免存活的 local `Weak` 继续非原子访问。
4. `where T: Send` 足以保证转换本身安全；若 `T: !Sync`，得到的 `atomic` 实例仍按 §5.3 保持 `!Send + !Sync`，不会因转换而意外跨线程。
5. 模式传播不构成此转换：传播只选择新构造值的类型，不能重解释已有分配。
6. v1 仅在 `Frozen` / `Rc` 上提供 `try_into_atomic`，不提供 `boxed` / `SharedString` / `SharedVec` 版本；Atomic → Local 反向原理同样可靠，v1 亦不提供。

### 5.5 mangling 与元数据（挂 O-11）

* 具体模式进 mangling 短标记；generic 家族按声明身份 + 模式实例编码；裸用默认 non-atomic 必须规约为同一符号。
* `.bmeta` 序列化家族模式（generic / atomic pin / non-atomic pin）、具体实例模式与传播后的字段/实参类型。
* **POD-Canon 永不按布局折叠跨模式实例**（布局同构、胶水不同；`LifecycleFlags` 为键）。
* **VWT / dyn witness 按 (trait, concrete mode) 键**；v1 若开模式擦除载荷需先定此规则。

---

## 6. 编译器实现：Lifecycle Flags 与胶水生成

### 6.1 三类胶水

* **`dup_glue`**：仅对 `Share` 类型存在（浅复制 / 计数 +1；按具体实例发射非原子或 RMW 指令）。
* **`drop_glue`**：对所有 `NEEDS_DROP` 类型存在（释放 / 计数 -1，归零进入 `dealloc_glue`）。
* **`split_glue`**：对可写 `boxed` 与共享缓冲存在；`boxed` 复制节点并浅 `dup` 活跃字段，共享缓冲复制活跃字节/元素。

### 6.2 自底向上标志位

```text
bitflags struct LifecycleFlags {
    NEEDS_DROP,
    NEEDS_DUP,
    IS_RC_HANDLE,  // boxed/Frozen/Rc/Weak/SharedString/SharedVec；表面即 Boxed
}
```

模式属于具体类型身份；`LifecycleFlags` 遇堆间接边界即截断，无需不动点。递归与互递归 `boxed` 的模式传播、`Send` / `Sync` 与 atomic 字段检查以 `(TypeId, ConcreteMode, SubstArgs)` 为键维护余归纳 visited 集合（同向显式 `atomic` pin 不构成矛盾），确保终止。owning 闭包环境按 capture 字段计算同样的 flags 与 `Share` / `Freeze` 能力。

### 6.3 生成规则

1. **活跃字段提取**：扁平 `Share` 的 `dup` 与 `boxed` 的 `split` 先整块 `memcpy` 载荷字节，再仅对 `NEEDS_DUP` 字段发射 `dup`。
2. **共享缓冲 split**：`SharedString` 复制活跃字节；`SharedVec` 按活跃元素 `dup`，不得调用开放 `Clone`。新缓冲完整初始化后才递减旧句柄。
3. **Tag Enum 分发**：按判别式 `switch`，跳过全 POD 或空变体；`Option@(boxed T)` 借非空句柄 niche 判空分发。
4. **仿射局部移动**：MIR Drop Elaboration 按字段初始化状态逐字段发射 `drop`。
5. **`boxed split_glue` 顺序**：新块全部活跃字段 `dup` 完成后才对旧指针完整计数 -1；atomic 版 `fetch_sub` 后仍可能归零，`dealloc` 分支不可省。
6. **永生哨兵位**：静态常量计数跳过逻辑收口于 `rc_inc` / `rc_dec`；位型与 ABI v1 锁定归 O-S6。
7. **深递归 `boxed` 链归零**：`dealloc_glue` 可重排无副作用字段（`Share` / `pure_drop`），将单个自引用子句柄（含借 null niche 的 `Option@(Self)`）放在尾位置做迭代释放，不引入延迟释放队列。多子节点树与互递归链（如 `Even` / `Odd`）在 v1 仍可能栈递归。

### 6.4 生命周期与复用优化边界（O-S7 定案）

* **词法语义优先**：`Drop`、RC 句柄存活与 raw-pointer liveness 保持词法规范；不提供源语言 exact-RC / Reuse Token 承诺，也不要求代码依赖 last-use 释放。
* **基线复用**：唯一 `mut` 直接原地修改；consuming `move` API 可在所有权转移后复用分配。两者均不推进词法析构。
* **可选 as-if 优化**：编译器仅在能证明行为不可观察时提前释放或复用分配；证明必须覆盖用户 `Drop`、nested `Frozen::try_thaw` / `Rc::is_unique` 等唯一性观察、Weak 生命周期、指针身份、raw-pointer liveness 与 FFI。
* `Rc` / `Weak` / `Frozen` 不作语言级 exact-release；`boxed` 仅在上述证明成立时参与。优化失败只能影响性能，不能改变结果或使既有指针失效。
* v1 不引入公共 reuse token、exact-transparent trait 或第二套生命周期规则；只有代表性剖析证据显示保守优化不足时才重议显式合约。

---

## 7. ABI 与 FFI 契约

### 7.1 调用约定

| 本设计早期 Perceus 词汇 | A-25 对齐 |
| --- | --- |
| `+0` | `x: T` / `mut x: T` 借用模式 |
| `+1` | `move x: T` 所有权移交 |
| `inout` 二级指针 | `mut x: T` 独占槽指针，CoW split 经槽指针回写 |
| Reuse Token | 不在 A-25；另案或 v1 不做 |

* **平凡可重定位**：所有类型移动均为纯按位拷贝，满足尺寸阈值直接经寄存器传参返回。
* **A-25 行文 patch**："frozen caller slot" → "read-locked caller slot"。

### 7.2 控制块与符号布局

| 类型 | 栈表示 | 堆控制块最小布局 | 备注 |
| --- | --- | --- | --- |
| `boxed` | 1 word 指针 | `[rc_word \| payload]` | 无 Weak；`enum` 判别式在 payload 内；按具体模式选择计数胶水 |
| `Frozen` | 1 word 指针 | `[rc_word \| T]` | 无 Weak，无 split |
| `Rc` | 1 word 指针 | `[strong \| weak \| T]` | `Weak` 支持 |
| `Weak` | 1 word 指针 | 指向对应 `Rc` 块 | 空句柄 null 快路径 |
| `SharedString` | 1 word 指针 | `[rc_word \| len \| cap \| bytes]` | 单分配，整缓冲 CoW |
| `SharedVec` | 1 word 指针 | `[rc_word \| len \| cap \| elements]` | 单分配，整缓冲 CoW |
| `Cell@(T)` | 同 `T` | 无 | 透明内联，无模式 |
| `MutBox@(T)` | 同 `T` | 无 | 透明内联，无标志位 |

* local / atomic 的同家族实例布局相同、对齐相同，但符号与生命周期胶水不同。
* 堆头宽度（1 字 vs 2 字 `[rc_word | type_metadata_ptr]`）仍归 O-S4 / OPEN_QUESTIONS #10。
* 跨动态库释放仍归 ABI 批次：统一全局分配器 ABI 或头内 `dealloc` 回调。

### 7.3 C FFI 红线

1. 禁止将 `boxed` / 共享缓冲内部数据指针交给 C 侧写入；写前必须独占或显式 thaw。
2. 禁止 C 侧外部线程操作 non-atomic 家族计数。
3. 禁止任何语言 unwinding 穿过 C 栈帧。

---

## 8. 实施任务清单

### Frontend / Type Checker

* [ ] 内置封闭 trait：`Copy`、`Share`、`Freeze`、`Boxed`；完成 `pure_drop` 与 `interior` 检查。
* [ ] `#[derive(Copy)]` / `#[derive(Share)]` 递归字段校验与泛型条件 impl 生成；owning 闭包环境按 captures 推导 `Share` / `Freeze`。
* [ ] `shared type`（扁平内联 `Share` 模式家族）、`boxed` 默认 generic、两类声明 pin、内建共享家族注册；禁止手写 `Clone`/`Drop` 与 `#[repr(C)]`。
* [ ] `atomic` / `non_atomic` 根类型限定与 `impl generic` LL(2) 解析；拒绝普通 `type` 位置的 `generic` 与字段级 `generic`。
* [ ] atomic 自根向下传播：模式家族声明字段 + 嵌套泛型实参；穿过无模式普通构造器（仅泛型实参）；遇普通 `type` 具体字段 / `T` / alias / 合约边界停止。
* [ ] non-atomic pin 不传播；atomic 遇相反 pin 或固定 local 声明产生确定性诊断。
* [ ] 构造点期望类型选择；无约束默认 local；拒绝表达式 `atomic Json::parse()`。
* [ ] `impl generic`（抽象 `M_self` 检查）、`impl`（＝ `non_atomic` 及误调 fix-it 诊断）、具体模式 impl、trait impl coherence 与具体优先规则。
* [ ] `Cell` / `MutBox` / `Rc` / `Weak` 的 `!Share` / `!Freeze` 校验；`Frozen` 与共享缓冲的正向 `Share` / `Freeze` 校验。
* [ ] auto-trait：具体实例 per-family 规则；全模式声明/impl 保守检查；atomic `SharedVec` 载荷检查。

### MIR / Codegen

* [ ] `LifecycleFlags` 计算与缓存（mode 属具体类型身份）。
* [ ] MIR 显式 `dup` / `drop` / `split`；`boxed` 与共享缓冲分别生成 split glue。
* [ ] `SharedString` 字节复制、`SharedVec` 活跃元素 dup、新旧缓冲释放顺序。
* [ ] `dup_glue` / `drop_glue` / `dealloc_glue`、Tag Enum 分发与尾位置迭代释放。
* [ ] mangling：家族 + 具体模式短标记；默认规约等价；`.bmeta` 序列化传播后的类型。

### Stdlib / Runtime

* [ ] `SharedString` / `SharedVec@(T: Share)`：单分配布局、只读视图、唯一原地修改、共享整缓冲 CoW、local/atomic 两套胶水。
* [ ] `Frozen`：`.freeze()`、只读 `Deref`、`try_thaw` / `thaw` / `try_into_atomic` / raw 互操作。
* [ ] `Rc` / `Weak`：`try_with_mut`、`downgrade`、`try_into_atomic`。
* [ ] `Cell` / `MutBox` 与 `Cell::compare_and_swap`；明确不存在 atomic Cell CAS 路径。
* [ ] 单元测试：
  * `shared type` 扁平内联传播（含 `atomic` 字段检查、禁 `#[repr(C)]`），以及普通 `type` 具体字段不参与传播；
  * `boxed` 默认 generic 与两类 pin；
  * 根 atomic 跨字段/嵌套泛型传播、non-atomic 不传播、矛盾 pin 拒绝；
  * `atomic SharedVec@(T)` 不重写 `T`，local/atomic 实例的 `Send`/`Sync`；
  * `let x: atomic Json = Json::parse()` 期望类型选择及无约束默认；
  * `impl generic`（含块内 `M_self` 跟随与固定 local 冲突即时报错）、`impl`＝`non_atomic`、具体优先与 trait overlap；
  * `SharedVec` 共享 split 不调用用户 `Clone`，缓冲 drop 完整；
  * owning 闭包全 `Share` / 全 `Freeze` / 混合 captures 的能力推导、clone/drop 胶水及 `Rc` / `Cell` 排除；
  * `Rc@(Cell@(Frozen@(...)))` 重入与 CAS 冲突路径，含 `Rc` / `Weak` 载荷的 `Err(current)` retain；
  * local → atomic 唯一转换，已有别名时拒绝；
  * 生命周期优化保留 nested `Frozen::try_thaw`、raw-pointer liveness 与词法 `Drop` 的可观察行为。

---

## 9. Spec Impact Map

| 文件 | 动作 |
| --- | --- |
| `work-item-abi.md` | A-10/A-11/A-12/O-05 按新模式家族修订；删除 Arc；`boxed` 默认 generic；增 SharedString/SharedVec 单分配布局；字段 `Clone`→`Share`；A-25 frozen→read-locked；O-11 收编 mangling/元数据；同步清理 A-02/A-08/A-13/A-15/A-18/A-20/O-09 中 `Arc`/`ArcWeak`/`RefCell`/`boxed` 禁 `*T` 旧文，并在 A-15 `Option` null niche 增列 `Frozen`/`SharedString`/`SharedVec` |
| `docs/memory-and-ownership.md` §1 | 堆家族全面重写；增 SharedString/SharedVec；明确 `Rc@(Vec)` 与 `SharedVec` 差异；记录 atomic 根传播、pin 与 mixed-mode 规则 |
| `docs/types-and-resources.md` §2/§3 | `Share`/`Freeze` 封闭 trait；`shared type` 内联模式家族；owning 闭包 captures 结构推导；`impl generic`（`M_self`）与 `impl`＝`non_atomic`、具体 impl coherence；auto-trait 规则；`RefCell`→`MutBox` |
| `docs/core-and-std.md` §4 | Auto-Trait & Layout Matrix 增模式列与共享缓冲行；相关 `Drop` 标 `#[unsafe(pure_drop)]`；`Option@(U)` 增无条件 `Default = None`；说明 `PhantomData@(OpaquePointee)` 对 `Freeze` 的豁免与 `Cell::update` 去留 |
| `docs/syntax-and-grammar.md` | 并入 §4：`shared type`、`boxed(generic)`、类型根前缀 LL(2)、`impl_type` 支持 `impl generic`；不加入 `^M` 或模式 generic arg |
| `docs/unsafe-and-ffi.md` | 修订裸指针字段与 `pure_drop` 契约；传播不得改写 FFI 合约；既有分配不得直接重解释为 atomic |
| `OPEN_QUESTIONS.md` | #1 增 LifecycleFlags/POD-Canon 约束；#10 关联堆头宽度与模式擦除 witness |
| `examples/sample-sqlite.brl` | `Rc@(DbConnInner)` 保留；全仓 Arc/RefCell/boxed 用例按新家族改写 |
| `README.md` | 家族清单更新；Common Misreadings 增 `Box`/`boxed`、`Rc@(Vec)`/`SharedVec`、`atomic`/线程安全行 |
| `SOUNDNESS.md` | M-20 成本表补 SharedVec/String split 与 local/atomic glue；S-04/S-05 对照论证归 O-S6；O-S7 记录词法生命周期与 as-if 优化边界 |

---

## 10. 剩余开放项

### 本批次 / ABI 需关闭

* **O-S1 — Auto-Deref 的索引覆盖**：`Frozen` 只读 `Deref` 与关联函数形态已定案；仍需明确 Auto-Deref 是否统一覆盖 `[]` / `[a..b]`，避免 `Frozen` 与其他 Deref 家族的读取能力分裂。
* **O-S4 — 堆头宽度与跨 DSO 释放**：1 字 vs 2 字 `[rc_word | type_metadata_ptr]` 与 OPEN_QUESTIONS #10 联合决策；同时锁定统一全局分配器 ABI 或头内 `dealloc` 回调。
* **O-S6 — 永生哨兵位型**：交付位型、全部 `rc_inc`/`rc_dec` 路径成本与 S-04/S-05 对照论证。
* **O-S11 — 成本表（规范交付物）**：列明 `clone` / `drop` / `freeze` / `thaw`、unique/shared `boxed` mutation、SharedString/SharedVec split、local/atomic RC 内存序、分配与用户代码执行，关闭 M-20 对本设计的缺口。

### 明确推迟，不阻塞 v1

* **O-S8 — 后续共享容器**：`SharedString` / `SharedVec` 已定案；`SharedMap` 等须另选整表 CoW 或持久结构成本模型。
* **O-S9 — 跨线程快照槽**：post-v1；v1 `atomic Rc@(Cell@(...))` 仍因 `Cell: !Sync` 不能承担跨线程快照槽。
* **O-S10 — 槽组合别名**：出现真实高频证据时再提供领域具名透明 alias；alias 固定 RHS 已选实例，不被外层 atomic 重建。
