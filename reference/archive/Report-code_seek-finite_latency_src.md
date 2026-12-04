# Finite `LatencySrc` Behavior Report

This report describes how each library function that accepts a `LatencySrc` (or its associated `Iterator` types) behaves when fed a non-standard source. Five cases are analyzed for each function:

1. **Empty** — `src.next()` returns `None` immediately.
2. **Single item** — yields exactly one `[Duration; K]`, then `None`.
3. **Exactly 2 items** — yields two arrays, then `None`.
4. **Finite, > 2 items** — yields `N > 2` arrays, then `None`.
5. **Infinite, all `Duration::ZERO`** — `src.next()` returns `Some([Duration::ZERO; K])` forever.

## Overview of relevant functions

| # | Function | Signature | Module |
|---|----------|-----------|--------|
| 1 | `bench_run_x` | `(cfg, src: impl LatencySrc<K>, exec_run_length, s)` | `multi::bench_run` |
| 2 | `bench_run` | `(src: impl LatencySrc<K>, exec_run_length)` | `multi::bench_run` |
| 3 | `bench_run_arg_cfg` | `(cfg, src: impl LatencySrc<K>, exec_run_length)` | `multi::bench_run` |
| 4 | `bench_run_with_status` | `(src: impl LatencySrc<K>, exec_run_length)` | `multi::bench_run` |
| 5 | `bench_run_with_status_arg_cfg` | `(cfg, src: impl LatencySrc<K>, exec_run_length)` | `multi::bench_run` |
| 6 | `BenchOut::<K>::from_iter` | `(cfg, src: impl Iterator<Item=[Duration; K]>)` | `multi::bench_out` |
| 7 | `BenchOut::from_iter` | `(cfg, src: impl Iterator<Item=Duration>)` | `bench_out` |
| 8 | `BenchCfg::src_execs_per_sec` | `(&self, src: &mut impl LatencySrc<K>, exec_run_length)` | `bench_cfg` |
| 9 | `src_execs_per_sec` | `(src: impl Iterator<Item=Duration>, budget)` | `latency` |

Functions 2–5 are thin wrappers that delegate to function 1 (`bench_run_x`). Function 8 delegates to function 9 via `src.aggregate()`.

**Not in scope:** The top-level functions in `src/bench_run.rs` (`bench_run`, `bench_run_x`, `bench_run_arg_cfg`, etc.) take closures (`impl FnMut()`), not `LatencySrc`. They wrap the closure in `LatencySrc1` (which is always infinite) and delegate to the `multi` functions below.

---

## 1–5. `multi::bench_run_x` and its wrappers

These functions all call `bench_run_x`, which consumes items from `src` in **three sequential phases** using the same `&mut src`:

```
Phase 1: CALIBRATION — cfg.src_execs_per_sec(&mut src, exec_run_length)
Phase 2: WARM-UP      — state.execute(&mut src, warmup_run_length, …)
          → state.reset() discards warm-up data
Phase 3: EXECUTION    — state.execute(&mut src, exec_run_length, …)
```

Items consumed in phases 1 and 2 are **not available** in phase 3. All three phases drain the same mutable source.

### Phase 1: Calibration (`BenchCfg::src_execs_per_sec`)

Calls `execs_per_second_budget(exec_run_length)` to compute a calibration budget, then calls `latency::src_execs_per_sec(src.aggregate(), budget)`.

The budget is derived as follows (from `execs_per_second_budget`):

| `exec_run_length` variant | Calibration budget |
|---|---|
| `Count(N)` | `Count(N / 30)` |
| `Time(D)` | `Time(D / 30)` |
| `CountWithTimeout(N, D)` | `CountWithTimeout(N / 30, D / 30)` |

The calibration loop uses exponential batching: iteration `i` takes `2^(i-1)` items via `take(2^(i-1)).sum()`, accumulating latency and execution counts until the budget is met. See §9 for the detailed behavior of the calibration loop.

If calibration returns **`f64::INFINITY`** (because the source is exhausted before the budget is met, causing division by zero), then downstream estimates become pathological:

- `status_count` = `u64::MAX`
- `warmup_est_count` (for `Time`-based warm-up) = `u64::MAX`
- `exec_est_count` (for `Time`-based execution) = `u64::MAX`
- `exec_est_time` (for `Count`-based execution) = `Duration::ZERO`

### Phase 2: Warm-up

Uses `RunLength::Time(Duration::from_millis(cfg.warmup_millis()))` — i.e., `exec_count = u64::MAX`, `run_time = warmup_duration`.

The private `execute` method iterates `1..=exec_count`, calling `src.next()` on each iteration:
- `Some(latencies)` → capture data, continue.
- `None` → set `iter_finished = true`, break at next status/termination check.

Termination: `i == exec_count`, `elapsed >= run_time`, `acc_latency >= run_time`, or `iter_finished`.

After warm-up, `state.reset()` discards all captured data.

### Phase 3: Execution

Same `execute` method, using the user-provided `exec_run_length`. Termination conditions are the same, plus source exhaustion.

### `capture_data` and `Duration::ZERO`

The `capture_data` method (`src/bench_out.rs:119`) records every latency into the HDR histogram, but **skips log-space statistics** when `latency == Duration::ZERO`:

```rust
if latency > Duration::ZERO {
    let ln = self.recording_unit.latency_as_f64(latency).ln();
    self.n_ln += 1;
    self.sum_ln += ln;
    self.sum2_ln += ln.powi(2);
}
```

So `n_ln` counts only strictly-positive latencies. Student-t methods depend on `n_ln`; they panic if `n_ln ≤ 1` even when `n()` is large.

### Case-by-case analysis

For concreteness, assume the default `BenchCfg` (warmup_millis = 3000) and `exec_run_length = RunLength::Count(100)`, unless otherwise noted.

#### Case 1: Empty source

- **Calibration:** `src.aggregate()` is empty. Every `take(N).sum()` returns `Duration::ZERO`. The calibration loop iterates until `acc_execs >= budget_count` where `budget_count = 100/30 = 3`. This takes 2 iterations (acc_execs: 1 → 3). Returns `2.0 / 0.0 = INFINITY`.
- **Warm-up:** `exec_count = u64::MAX`. Iteration 1: `src.next()` → `None` → break. 0 items captured. `state.reset()`.
- **Execution:** Iteration 1: `src.next()` → `None` → break. 0 items captured.
- **Result:** `n() = 0`. All statistical methods **panic** (zero sample size).

#### Case 2: Single-item source (yields `[d₁; K]`, `d₁ > Duration::ZERO`)

- **Calibration:** Budget = `Count(3)`, `budget_dur = Duration::MAX`.
  - i=1: `take(1).sum()` = `d₁`. `acc_latency = d₁`, `acc_execs = 1`. `1 < 3` → continue.
  - i=2: `take(2).sum()` = `Duration::ZERO` (source exhausted). `acc_latency = d₁`, `acc_execs = 3`. `3 >= 3` → exit.
  - Return: `max(2.0 / 0.0, 3.0 / d₁_secs)` = **`INFINITY`**.
  - **The single item was consumed** by `take(1)` in iteration 1.

- **Warm-up:** `src.next()` → `None` (exhausted) → break. 0 items. `state.reset()`.
- **Execution:** `src.next()` → `None` → break. 0 items.
- **Result:** `n() = 0`. All statistics **panic**.

  > With `exec_run_length = RunLength::Time(D)` where the calibration budget is `Time(D/30)`, if `d₁ >= D/60` the calibration exits on iteration 1, returning a finite estimate. The item is still consumed by calibration. The result is still `n() = 0`.

  > With `exec_run_length = RunLength::Count(1)` (or any N < 30), the calibration budget is `Count(0)`. Calibration exits on iteration 1 (`acc_execs = 1 >= 0`), returning `1.0 / d₁_secs` (finite). The item is consumed by calibration. Result remains `n() = 0`.

#### Case 3: Exactly 2 items (yields `[d₁; K]`, `[d₂; K]`, both `> Duration::ZERO`)

- **Calibration:** Budget = `Count(3)`.
  - i=1: `take(1).sum()` = `d₁`. `acc_execs = 1 < 3` → continue.
  - i=2: `take(2).sum()` = `d₂` (1 item left). `acc_latency = d₁ + d₂`, `acc_execs = 3 >= 3` → exit.
  - Returns `max(2.0 / d₂_secs, 3.0 / (d₁+d₂)_secs)` — **finite** if both latencies are non-zero.
  - **Both items consumed.**

- **Warm-up:** `src.next()` → `None` → break. 0 items. `state.reset()`.
- **Execution:** `src.next()` → `None` → break. 0 items.
- **Result:** `n() = 0`. All statistics **panic**.

  > With `exec_run_length = RunLength::Count(1)` (budget = `Count(0)`): calibration exits on i=1, consuming 1 item. Warm-up consumes 0 (but: warm-up uses `Time(warmup_millis)`. With warmup_millis=0, it consumes 1 item because `acc_latency >= Duration::ZERO` triggers). Actually: warm-up always runs with `Time(warmup_millis)`. With warmup_millis > 0, iteration 1 gets the 2nd item, `acc_latency` is `d₂`. If `d₂ < warmup_duration`, iteration 2 gets `None` → break. One item captured then reset. Execution gets 0. Result: `n() = 0`.

  > Even in the most favorable scenario (calibration exits after 0 or 1 items, warm-up exits after 0 items), at most 1 item survives to execution — and Student-t methods require `n_ln > 1`.

#### Case 4: Finite source with > 2 items

Whether execution captures ≥ 2 non-zero-latency items depends on how many survive calibration and warm-up.

- **Calibration** consumes items in exponentially growing batches. With budget = `Count(N/30)`, the loop runs `⌈log₂(N/30 + 1)⌉` iterations (typically ≤ 6 for reasonable N). Items consumed: `2^final_i - 1` items, which is bounded by the budget count.

  With budget = `Time(D/30)`, calibration runs until `iter_latency >= D/60` or `acc_latency >= D/30`. Items consumed depend on actual latency values.

- **Warm-up** runs for `warmup_millis` of wall-clock time (or until source exhaustion). With default 3000 ms warm-up, it can consume many items.

- **Execution** gets whatever remains. If ≥ 2 items with non-zero latency are captured, all statistics work. If < 2 non-zero-latency items, Student-t methods panic. If 0 items, all statistics panic.

- **Practical outcome:** A finite source used with `bench_run_x` **always loses items** to calibration and warm-up before execution. The only way to guarantee ≥ 2 items in execution is to provide a source with enough items to survive both calibration and warm-up. For `Count(100)` with a 3000 ms warm-up, the source needs at least `calibration_items + warmup_items + 2` items. Calibration consumes ~3 items (budget count), warm-up consumes many (~hundreds to thousands depending on latency). Use `BenchOut::from_iter` instead for finite sources.

#### Case 5: Infinite source, all `Duration::ZERO`

- **Calibration:** Every `take(N).sum()` returns `Duration::ZERO`. The calibration loop behaves identically to the empty-source case: it spins for up to 64 iterations until `acc_execs` reaches `u64::MAX`, then returns `INFINITY`.  No actual latency data is consumed because `take(N)` on an infinite iterator of zeros returns N zeros — but wait, `take(N)` does consume N items from the source. Actually, `take` is lazy; `sum()` consumes them. So `2^63 - 1` items are consumed during calibration.
- **Warm-up:** `exec_count = u64::MAX`, `run_time = 3000 ms`. The loop iterates, each iteration getting `Some([Duration::ZERO; K])`, capturing it, and continuing. `acc_latency` stays at `Duration::ZERO`. `elapsed` grows with real wall-clock time. After ~3000 ms, `elapsed >= run_time` triggers → break. Many items consumed, then `state.reset()`.
- **Execution:** For `Count(100)`: iterates exactly 100 times. Each captures `Duration::ZERO`. `n() = 100`, **`n_ln = 0`**.
  - `mean()` → `Duration::ZERO` (OK)
  - `stdev()` → `Duration::ZERO` (OK)
  - `median()` → `Duration::ZERO` (OK)
  - `mean_ln()` → **panics** (`n_ln = 0`)
  - `stdev_ln()` → **panics**
  - `student_ln_t()`, `student_ln_p()`, `student_ln_ci()`, `student_ln_test()` → **panic** (n_ln ≤ 1)

  For `RunLength::Time(D)`: similar to warm-up, runs for ~D wall-clock time, capturing many `Duration::ZERO` items. `n()` is large, `n_ln = 0`. Same panic pattern for log-based statistics.

  For `RunLength::CountWithTimeout(N, D)`: captures min(N, time-limited) items. Same log-statistics panics.

---

## 6. `BenchOut::<K>::from_iter`

`pub fn from_iter(cfg: &BenchCfg, src: impl Iterator<Item = [Duration; K]>) -> Self`

A **synchronous collector** — consumes the iterator completely, recording every yielded array. No warm-up, no calibration. **Hangs if the iterator is infinite.**

### Case 1: Empty

`n() = 0`. All statistics **panic** (zero sample size).

### Case 2: Single item (duration > 0)

`n() = 1`, `n_ln = 1`. `mean()`, `stdev()`, `median()`, `mean_ln()`, `stdev_ln()` all work. `student_ln_*()` **panic** (n_ln ≤ 1).

If the single item has `Duration::ZERO`: `n() = 1`, **`n_ln = 0`**. `mean_ln()`, `stdev_ln()`, all `student_ln_*()` **panic**.

### Case 3: Exactly 2 items (both > 0)

`n() = 2`, `n_ln = 2`. All descriptive statistics work. Student-t methods work **unless** `stdev_ln == 0` (i.e., both latencies are identical), which also panics.

### Case 4: > 2 items (all > 0)

All methods work normally.

### Case 5: Infinite, all `Duration::ZERO`

**Hangs forever.** The `for` loop never terminates. `from_iter` is documented as: "May hang if the iterator is not finite."

---

## 7. `BenchOut::from_iter` (single, K=1)

`pub fn from_iter(cfg: &BenchCfg, src: impl Iterator<Item = Duration>) -> Self`

Identical behavior to the K-generic version above, but for single `Duration` values. Same cases, same panic conditions, same hang on infinite input.

---

## 8. `BenchCfg::src_execs_per_sec`

`pub fn src_execs_per_sec<const K: usize>(&self, src: &mut impl LatencySrc<K>, exec_run_length: RunLength) -> f64`

Computes a calibration budget via `execs_per_second_budget`, then calls `latency::src_execs_per_sec(src.aggregate(), budget)`. Takes `&mut src` — items consumed here are gone from the caller's source.

### Calibration budget derivation

| `exec_run_length` | Budget | `(budget_count, budget_dur)` |
|---|---|---|
| `Count(N)` | `Count(N / 30)` | `(N/30, Duration::MAX)` |
| `Time(D)` | `Time(D / 30)` | `(u64::MAX, D/30)` |
| `CountWithTimeout(N, D)` | `CountWithTimeout(N / 30, D / 30)` | `(N/30, D/30)` |

Integer division truncates: `Count(1)` through `Count(29)` all produce `Count(0)`.

### Case-by-case (delegates to §9)

See §9 for the detailed analysis of the calibration loop. The key difference is that `src_execs_per_sec` takes `&mut impl LatencySrc<K>` and calls `.aggregate()`, which maps each `[Duration; K]` to the sum of its elements.

---

## 9. `latency::src_execs_per_sec`

`pub fn src_execs_per_sec(mut src: impl Iterator<Item = Duration>, budget: RunLength) -> f64`

The core calibration loop. Uses exponential batching:

```
for i in 1..:
    iter_execs = 2^(i-1)
    iter_latency = src.take(iter_execs).sum()
    acc_latency += iter_latency
    acc_execs += iter_execs

    if iter_latency >= budget_dur / 2
    || acc_latency >= budget_dur
    || acc_execs >= budget_count:
        return max(iter_execs / iter_latency_secs, acc_execs / acc_latency_secs)
```

### Case 1: Empty source

Every `take(N).sum()` returns `Duration::ZERO`. `acc_latency` stays at `Duration::ZERO`.

- If budget is `Count(C)` with `C > 0`: loop runs until `acc_execs >= C`. Since `acc_execs` doubles each iteration (1, 3, 7, 15, …), this takes `⌈log₂(C+1)⌉` iterations (max 64 for `u64::MAX`). On exit, `iter_latency = Duration::ZERO`, so `iter_execs_per_sec = iter_execs / 0.0 = INFINITY`. Returns **`INFINITY`**.

- If budget is `Time(D)` with `D > Duration::ZERO`: `budget_count = u64::MAX`, `budget_dur = D`. Loop runs for 64 iterations (until `acc_execs` reaches `u64::MAX`) because neither `acc_latency >= D` (`Duration::ZERO >= D` is false) nor `iter_latency >= D/2` is ever true. Returns **`INFINITY`**.

- If budget is `Count(0)`: exits on iteration 1 (`acc_execs = 1 >= 0`). `1.0 / 0.0 = INFINITY`. Returns **`INFINITY`**.

### Case 2: Single item (duration `d₁ > Duration::ZERO`)

- i=1: `take(1).sum()` = `d₁`. `acc_latency = d₁`, `acc_execs = 1`. **Item consumed.**
  - If `d₁ >= budget_dur / 2` or `d₁ >= budget_dur` or `1 >= budget_count`: exit with finite estimate `max(1/d₁_secs, 1/d₁_secs)`. Returns a **finite** value.
  - Otherwise continue.
- i=2: `take(2).sum()` = `Duration::ZERO` (exhausted). `acc_latency = d₁`, `acc_execs = 3`.
  - If `d₁ >= budget_dur` or `3 >= budget_count`: exit. `iter_execs_per_sec = 2.0 / 0.0 = INFINITY`. Returns **`INFINITY`**.
  - Otherwise continue.
- i=3+: Same pattern — `iter_latency = Duration::ZERO`, `acc_latency = d₁`. Eventually `acc_execs >= budget_count` triggers (at most 64 iterations), returning **`INFINITY`**.

**Summary:** If `d₁` is large enough to satisfy the budget in iteration 1 (e.g., `d₁ >= D/60` for a `Time` budget), returns a finite estimate. Otherwise returns `INFINITY`. The item is always consumed.

### Case 3: Exactly 2 items (durations `d₁, d₂ > Duration::ZERO`)

- i=1: `take(1).sum()` = `d₁`. **Item 1 consumed.** If budget satisfied → finite return.
- i=2: `take(2).sum()` = `d₂`. **Item 2 consumed.** `acc_latency = d₁ + d₂`, `acc_execs = 3`. If budget satisfied → finite return.
- i=3+: `take(4).sum()` = `Duration::ZERO` (exhausted). Returns **`INFINITY`** eventually.

### Case 4: Finite source with > 2 items

Calibration consumes items in batches of 1, 2, 4, 8, … until the budget is satisfied. If enough items exist → finite estimate. If source is exhausted first → eventually **`INFINITY`**.

### Case 5: Infinite source, all `Duration::ZERO`

Every `take(N).sum()` returns `Duration::ZERO`. Identical to the empty-source case: loop runs until `acc_execs >= budget_count` (64 iterations max), then returns **`INFINITY`**. `2^63 - 1` items are consumed from the source by the `take().sum()` calls, all returning `Duration::ZERO`.

---

## Summary table

| Function | Empty | 1 item (>0) | 2 items (>0) | > 2 items (>0) | Infinite `Duration::ZERO` |
|----------|-------|-------------|--------------|-----------------|---------------------------|
| **`multi::bench_run_x`** (and wrappers) | n=0, stats **panic** | Calibration consumes the item → n=0, stats **panic** | Calibration consumes both → n=0, stats **panic** | ≥ 2 may survive to exec if N large enough; otherwise n<2 and Student-t **panics** | n>0 but n_ln=0. `mean()`/`stdev()`/`median()` OK. `mean_ln()`/`stdev_ln()`/Student-t **panic**. Calibration spins 64 iters returning INFINITY. |
| **`BenchOut::<K>::from_iter`** | n=0, stats **panic** | n=1; Student-t **panics** (n_ln≤1) | n=2; all OK unless stdev_ln=0 | All OK | **Hangs forever** |
| **`BenchOut::from_iter`** (single) | n=0, stats **panic** | n=1; Student-t **panics** | n=2; all OK unless stdev_ln=0 | All OK | **Hangs forever** |
| **`src_execs_per_sec`** (both) | Returns **INFINITY** | **INFINITY** (unless d₁ triggers budget exit on iter 1) | **INFINITY** (unless cumulative latency triggers budget exit by iter 2) | Finite estimate if enough items; **INFINITY** if exhausted | Returns **INFINITY** after up to 64 iterations |

### The three-phase consumption in `bench_run_x`

```
src ──► CALIBRATION (src_execs_per_sec)  ──► WARM-UP (execute + reset)  ──► EXECUTION (execute)
         consumes N_calib items               consumes N_warmup items          captures N_exec items
                                                                               → returned BenchOut
```

Items consumed in calibration and warm-up are **permanently lost** from the perspective of the returned `BenchOut`. For any finite source, `N_exec = max(0, total_items - N_calib - N_warmup)`.

### Key takeaways

1. **`multi::bench_run_x` is not designed for finite sources.** A source must survive calibration + warm-up with ≥ 2 non-zero-latency items remaining to produce valid inferential statistics. Sources with ≤ 2 items will always yield `n() = 0` or `n() ≤ 1` in the execution phase.

2. **`BenchOut::from_iter` is the correct API for finite sources.** It performs no calibration and no warm-up. However, ≥ 2 non-zero-duration items are still required for Student-t statistics.

3. **Calibration with insufficient data returns `INFINITY`.** This cascades into pathological estimates (`u64::MAX` counts, `Duration::ZERO` times) that cause the warm-up/execution loop to spin or exit immediately. The calibration loop itself spins for up to 64 iterations in the worst case.

4. **`Duration::ZERO` latencies are excluded from log-space.** Even an infinite source of zeros produces `n_ln = 0`, making all Student-t methods panic. Only `mean()`, `stdev()`, and `median()` survive.
