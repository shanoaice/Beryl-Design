# Design Limits & Escape Hatches (`v0.3` LIFO CPS + `view type`)

> **Scope:** Known expressiveness boundaries of Beryl's zero-`'a` LIFO CPS model (`with { let! ... }`, parameter-only views, `view type`, and NLL-lite restricted to `let`-bound borrowing closures), plus practical workarounds.

---

## 1. Inherent Limits of Strict LIFO CPS

Expression-scoped CPS outside `with` (`v[i]`, `v[a..b]`, `*x`) finishes at `;`, and `let`-bound borrowing closures (`let f = |...| ...`) unfreeze at last use via NLL-lite. The remaining genuinely hard limits all reduce to **non-LIFO (interleaved, out-of-order) lifetimes** inside `with { ... }`:

1. **Hand-over-hand locking (lock coupling):**
   `lock(A) -> lock(B) -> unlock(A) -> use(B)` cannot be expressed with lexical LIFO `with { let! ... }` blocks (even with recursion, `A`'s lock frame stays on the stack until `B` finishes).
   * *Workaround:* Use coarse locks, channels/actors, `Slab` index arenas, or explicit `unsafe`/raw lock-unlock primitives for concurrent data structures.
2. **Non-LIFO interleaved container borrows with mutation:**
   * Independent lifetimes can simply be reordered (`b` outside `a`), and indexable buffers can use `Copy` `Range@(usize)` / `SlabKey` cursors.
   * **Truly un-rewritable without re-lookup or `unsafe`:**
     * *Dependent simultaneous overlap:* `b` is derived from `a`, `a` and `b` must be used together (`use_both(a, b)`), and `a`'s owner must mutate while `b` remains borrowed.
     * *Ping-pong / alternating loops:* iteration `k` drops `a` and mutates `A` while holding `b`, then opens `a2`; iteration `k+1` drops `b` and mutates `B` while holding `a2`.
3. **Address-pinned FFI stack guards built *from* a `let!` borrow:**
   If `guard` is initialized using `let! s` inside `with { ... }`, pins `&guard` into C/FFI before `s` ends, and must survive unmoved after `s`'s container mutates, returning `guard` out of `with` relocates it in memory.
   * *Workaround:* `Box::new(...)` (heap-pinning the address) or pre-allocating an outer `Option` / `Uninit` slot before `with { ... }`.
   * *(Note: CPS beta-reduction must stay **post-ownership** in Phase 3; running it before borrow-check leaks `unsafe` raw pointers out of `std` wrappers, couples acceptance to inline heuristics, and re-creates multi-branch `remote` provenance.)*

---

## 2. Zero-Copy Lockstep Iteration (`step` + `current() ~>`)

Pure push-CPS (`for_each_row`) cannot merge-join two view-producing streams in lockstep (`if a.key < b.key { step a } else { step b }`).

* **Solvable in `v1` for explicit state-machine cursors (`Query`, `BufReader`, slice tokenizers):**
  Split **advancing** from **borrowing** so the view never escapes a `with` bracket:
  * `fn step_row(mut self) -> DbResult@(bool)` — advances cursor state; returns a `Copy` status (zero borrows).
  * `fn current(self) -> Option@(~> RowView)` — borrows the buffered row via CPS (`self` vs `mut self` prevents calling `step_row()` while `RowView` is live inside `with`).
* **Remaining `v1` gap (recursive call-stack push producers):**
  An arbitrary recursive push traversal (e.g., recursive tree visitor `walk(node, on_elem)`) holds its traversal state on the call stack and cannot be split into `step()` + `current() ~>` without either rewriting the recursion to an explicit `Vec` stack in `v1`, or adding **`v2` / post-`v2` coroutine suspension** (`move gen` / scoped `gen` or scoped stackful fibers) that exposes the same `step() -> bool` + `current() -> Option@(~> View)` interface without returning views across function boundaries.
