# Beryl `v0.3` Desugaring Reference

> **Status:** Reference Examples (Canonical `v0.3` Spec — CPS Projections, `with`/`let!`/`if let!`, `for!`/`|>`/`LoopCtrl`, & Monomorphized `Fn*`)  
> **Related:** [Memory & Ownership](../docs/memory-and-ownership.md) · [Types & Resources](../docs/types-and-resources.md) · [Core & Std](../docs/core-and-std.md) · [Sample SQLite Pipeline](./sample-sqlite.brl)

---

## 1. Container & Slice Projections (`Index`, `IndexMut`, `SliceRange`, `Deref`)

### 1.1 Simple Assignment (Supports move-only `new_val` via `FnOnce`)

```beryl
// Surface
container[i] = new_val;

// HIR Desugared
let __rhs = new_val;
let __idx = i;
IndexMut::index_mut(mut container, __idx, fn(mut __slot) => {
    __slot = __rhs;
});
```

### 1.2 Chained Struct + Container Compound Mutation

Struct fields (`.rows`, `.score`) compile to direct static offsets; only `[]` expands to `IndexMut`:

```beryl
// Surface
db[table_id].rows[i].score += 10;

// HIR Desugared
let __t_id = table_id;
let __i = i;
IndexMut::index_mut(mut db, __t_id, fn(mut __t) => {
    IndexMut::index_mut(mut __t.rows, __i, fn(mut __r) => {
        __r.score += 10;
    });
});
```

### 1.3 Read-Only & Narrowed Sub-Slice Indexing

```beryl
// Surface (zero-copy read of large inline struct)
let n = map[k].len();

// HIR Desugared
let n = Index::index_read(map, k, fn(__v) => __v.len());
```

```beryl
// Surface (narrowed sub-slice bounds check: checks `i < (b - a)`)
v[a..b][i].score += 10;

// HIR Desugared
SliceRangeMut::slice_mut(mut v, a..b, fn(mut __s) => {
    IndexMut::index_mut(mut __s, i, fn(mut __elem) => {
        __elem.score += 10;
    });
});
```

---

## 2. Evaluation Order & Aliasing Safety

### 2.1 Same-Container RHS-First & Index-Before-Lock

```beryl
// Surface
dp[dp.len() - 1] = dp[i - 1] + dp[i - 2];

// HIR Desugared
let __rhs = Index::index_read(dp, i - 1, fn(__a) =>
    Index::index_read(dp, i - 2, fn(__b) => __a + __b)
);
let __idx = dp.len() - 1;
IndexMut::index_mut(mut dp, __idx, fn(mut __dst) => {
    __dst = __rhs;
});
```

### 2.2 Owned/Scalar Arguments vs. Non-`Copy` Borrowed Projections

```beryl
// Surface: owned/scalar arg evaluated before locking `mut v`
v[i].push(v.len());

// HIR Desugared
let __arg = v.len();
let __idx = i;
IndexMut::index_mut(mut v, __idx, fn(mut __elem) => {
    __elem.push(__arg);
});
```

```beryl
// Surface: non-`Copy` read-borrowed projections (`foo(x: Big, y: Big)`)
foo(a[i], b[j]);

// HIR Desugared (zero copy; `index_read` wraps outside)
Index::index_read(a, i, fn(__x) =>
    Index::index_read(b, j, fn(__y) => foo(__x, __y))
);
```

### 2.3 Control-Flow Transparency Outside `with { ... }`

```beryl
// Surface (inside a fn returning Result@((), DbError), no explicit `with`)
db[id].rows[parse_idx(raw)?].score += 10;

// HIR Desugared (auto-synthesizes __WithExit when `?`/`return`/`break` crosses nested `[]`)
type __ProjExit = | Next | Ret(Result@((), DbError));

let __id = id;
match IndexMut::index_mut(mut db, __id, fn(mut __t) -> __ProjExit => {
    let __idx = match parse_idx(raw) {
        Ok(v) => v,
        Err(e) => return __ProjExit::Ret(Err(e)),
    };
    IndexMut::index_mut(mut __t.rows, __idx, fn(mut __r) => {
        __r.score += 10;
    });
    __ProjExit::Next
}) {
    Next => {},
    Ret(r) => return r,
}
```

---

## 3. `with { ... }`, `let!`, `if let!` (`Try`), `match!`, `for!`, & `LoopCtrl`

### 3.1 `let!`, `if let!` (`Try`), & `for!`

```beryl
// Surface
while has_more() {
    with {
        let! mut buf = m.lock();

        // `if let!` LHS binds ONLY the callback parameter; outer `Option`/`Result`/`Try`
        // wrapper is dispatched via `core::ops::Try@(R)` (no outer `Some` written).
        if let! mut entry = map.try_modify(key) {
            entry.count += 1;
        } else {
            map.insert(key, Entry { count: 1 }); // `map` is already unlocked here!
        }

        for! row in q.for_each_row()? {
            if row.skip  { continue; }      // next row inside `for!`
            if row.done  { break; }         // exit `for!`, run `buf.sort()` below
            if row.abort { continue!; }     // 2-layer shorthand -> unlock `m`, continue `while`
            if row.fatal { return Ok(()); } // unlock `m`, return from fn
            buf.push(row.id);
        }
        buf.sort();
    }
}
```

```beryl
// HIR Desugared (non-generic 1-byte `LoopCtrl` + caller stack-slot `__exit`)
type __WithExit  = | Next | OuterCont | OuterRet(DbResult@(()));
type __LoopBreak = | LocalBreak | Exit(__WithExit);

while has_more() {
    match m.lock(fn(mut buf) -> __WithExit => {
        match map.try_modify(key, fn(mut entry) => {
            entry.count += 1;
        }) {
            Some(()) => {},
            None => {
                map.insert(key, Entry { count: 1 });
            }
        }

        let mut __exit: Option@(__LoopBreak) = None;
        match q.for_each_row(fn(row: RowView) -> LoopCtrl => {
            if row.skip  { return LoopCtrl::Continue; }
            if row.done  {
                __exit = Some(__LoopBreak::LocalBreak);
                return LoopCtrl::Break;
            }
            if row.abort {
                __exit = Some(__LoopBreak::Exit(__WithExit::OuterCont));
                return LoopCtrl::Break;
            }
            if row.fatal {
                __exit = Some(__LoopBreak::Exit(__WithExit::OuterRet(Ok(()))));
                return LoopCtrl::Break;
            }
            buf.push(row.id);
            LoopCtrl::Continue
        }) {
            Ok(()) => {},
            Err(e) => return __WithExit::OuterRet(Err(e)), // `?` unlocks `m`
        }

        match __exit {
            None | Some(LocalBreak) => {},
            Some(Exit(e))           => return e, // skips `buf.sort()`, unlocks `m`
        }
        buf.sort();
        __WithExit::Next
    }) {
        Next        => {},
        OuterCont   => continue,
        OuterRet(r) => return r,
    }
}
```

### 3.2 `let! ... else` & `match!` (`Variant => fn(...) { ... }`) for `Result` / Custom Enums

```beryl
// Surface: diverging `let! ... else` (via `Try`)
with {
    let! mut buf = m.try_lock() else {
        return Err(LockError::Busy);
    };
    buf.push(1);
}

// Surface: `match!` separates outer variant (`Found`) from callback param (`mut val`)
with {
    match! cache.with_entry(key) {
        Found => fn(mut val) {
            if val.bad { return Err(BadVal); }
            val.hits += 1;
        }
        Expired(ts) => {
            log(ts);
            cache.remove(key); // `cache` is already unlocked here!
        }
        Missing => {
            cache.insert(key, default_val());
        }
    }
}
// Single-branch custom enum match without `Try`:
// match! cache.with_entry(key) { Found => fn(mut val) { ... }, _ => { ... } }
```

```beryl
// HIR Desugared (`match!` with `Found => fn(mut val) { ... }`)
type __CacheExit = | Next | OuterRet(Result@((), CacheError));

match cache.with_entry(key, fn(mut val) -> __CacheExit => {
    if val.bad { return __CacheExit::OuterRet(Err(BadVal)); }
    val.hits += 1;
    __CacheExit::Next
}) {
    Found(__e) => match __e {
        Next => {},
        OuterRet(r) => return r,
    },
    Expired(ts) => {
        log(ts);
        cache.remove(key);
    },
    Missing => {
        cache.insert(key, default_val());
    },
}
```

---

## 4. `|>` Iteration Pipelines & `PushStep*` (Outside `with`)

### 4.1 Terminal Pipeline + `PushStep*` + MIR Beta-Reduction

```beryl
// Surface
fn sum_top5(vec: Vec@(i32)) -> i32 {
    vec.for_each()
        |> filter(fn(x) => x > 0)
        |> map(fn(x) => x * 2)
        |> take(5)
        |> fold(0, fn(acc, x) => acc + x)
}

// HIR Desugared (via PushStep* traits)
fn sum_top5(vec: Vec@(i32)) -> i32 {
    let mut __acc: i32 = 0;
    let mut __s1 = Filter { pred: fn(x) => x > 0 };
    let mut __s2 = Map { f: fn(x) => x * 2 };
    let mut __s3 = Take { rem: 5 };

    vec.for_each(fn(x: i32) -> LoopCtrl => {
        __s1.step(x, fn(x1) =>
            __s2.step_to_move(x1, fn(move x2) =>
                __s3.step_move(x2, fn(move x3) => {
                    __acc = __acc + x3;
                    LoopCtrl::Continue
                })
            )
        )
    });
    __acc
}

// Monomorphized `Fn*` + MIR Inline Beta-Reduction (both Cranelift Debug & LLVM Release):
// Zero closure env heap allocations, zero indirect calls.
fn sum_top5__beta_reduced(vec: Vec@(i32)) -> i32 {
    let mut __acc: i32 = 0;
    let mut __rem: usize = 5;
    let mut __i: usize = 0;
    while __i < vec.len {
        let x = unsafe { *vec.ptr.add(__i) };
        __i += 1;
        if !(x > 0) { continue; }
        let x2 = x * 2;
        if __rem == 0 { break; }
        __rem -= 1;
        __acc = __acc + x2;
    }
    __acc
}
```

### 4.2 Two-Arg `enumerate` `(val, idx: usize)` & `?` Outside `with`

```beryl
// Surface: `enumerate` passes `(mut T, usize)` without packing `mut T` into a tuple
for! (mut item, idx) in vec.for_each_mut() |> enumerate() {
    item.score += idx as i32;
}

// HIR Desugared
let mut __idx: usize = 0;
vec.for_each_mut(fn(mut item) -> LoopCtrl => {
    let idx = __idx;
    __idx += 1;
    item.score += idx as i32;
    LoopCtrl::Continue
});
```

```beryl
// Surface: `?` inside pipeline outside `with`
fn find_first_valid(lines: Vec@(str)) -> Result@(Option@(i32), ParseError) {
    let found = lines.for_each()
        |> map(fn(s) => parse_i32(s)?)
        |> find(fn(n) => n > 100);
    Ok(found)
}

// HIR Desugared
fn find_first_valid(lines: Vec@(str)) -> Result@(Option@(i32), ParseError) {
    let mut __res: Option@(i32) = None;
    let mut __exit: Option@(Result@(Option@(i32), ParseError)) = None;

    lines.for_each(fn(s: str) -> LoopCtrl => {
        let __mapped = match parse_i32(s) {
            Ok(v) => v,
            Err(e) => {
                __exit = Some(Err(e));
                return LoopCtrl::Break;
            }
        };
        if __mapped > 100 {
            __res = Some(__mapped);
            return LoopCtrl::Break;
        }
        LoopCtrl::Continue
    });

    match __exit {
        Some(ret) => return ret,
        None => {},
    }
    Ok(__res)
}
```
