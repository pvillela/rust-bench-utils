# Behaviour of `LatencySrc`-Accepting Functions with Finite Sources

## Functions Surveyed

All public functions that accept a `LatencySrc<K>` argument (not a raw `FnMut` that gets wrapped):

| Function | Module | Signature |
|---|---|---|
| `bench_run_x` | `multi::bench_run` | `fn(cfg, src: impl LatencySrc<K>, exec_run_length: RunLength, s: impl Status) -> BenchOut<K>` |
| `bench_run` | `multi::bench_run` | `fn(src: impl LatencySrc<K>, exec_run_length: RunLength) -> BenchOut<K>` |
| `bench_run_arg_cfg` | `multi::bench_run` | `fn(cfg, src: impl LatencySrc<K>, exec_run_length: RunLength) -> BenchOut<K>` |
| `bench_run_with_status` | `multi::bench_run` | `fn(src: impl LatencySrc<K>, exec_run_length: RunLength) -> BenchOut<K>` |
| `bench_run_with_status_arg_cfg` | `multi::bench_run` | `fn(cfg, src: impl LatencySrc<K>, exec_run_length: RunLength) -> BenchOut<K>` |
| `BenchCfg::src_execs_per_sec` | `bench_cfg` | `fn(&self, src: &mut impl LatencySrc<K>, exec_run_length: RunLength) -> f64` |
| `src_execs_per_sec` | `latency` | `fn(src: impl Iterator<Item = Duration>, budget: RunLength) -> f64` |
| `BenchOut::from_iter` | `multi::bench_out` | `fn(cfg, src: impl Iterator<Item = [Duration; K]>) -> BenchOut<K>` |

(Wrapper functions in `src/bench_run.rs` accept `impl FnMut()` and wrap in `LatencySrc1` internally — they follow the same behaviour as the `multi` versions for the generated infinite source, so they are omitted.)

---

## How the functions consume the source

### Calibration preamble (`bench_run_x` and its wrappers)

Before warm-up or measurement, `bench_run_x` calls `cfg.src_execs_per_sec(&mut src, exec_run_length)` to estimate how many items the source can produce per second. This:

1. Calls `execs_per_second_budget(exec_run_length)` which divides the user's run length by a divisor (warmup/3, status/1, exec/30) and takes a median. For `Count(N)` the budget is `Count(N/30)`; for `Time(D)` it is `Time(D/30)`.
2. Calls `latency::src_execs_per_sec(src.aggregate(), budget)`.

`src_execs_per_sec` iterates in doubling batches (1, 2, 4, 8, … items) until one of:
- `iter_latency ≥ budget_dur / 2`
- `acc_latency ≥ budget_dur`
- `acc_execs ≥ budget_count`

Since the source is consumed during this calibration, **the items consumed here are lost to the warm-up and execution phases**.

### Warm-up phase

After calibration, `bench_run_x` runs `state.execute(&mut src, warmup_run_length, …)` for `BenchCfg::warmup_millis` milliseconds. Items consumed here warm the CPU caches/jit; then `state.reset()` discards these observations.

### Execution phase

Finally `state.execute(&mut src, exec_run_length, …)` records observations. The loop stops when any of:
- `i ≥ exec_count` (iteration ceiling reached)
- `elapsed ≥ run_time` (wall-clock timeout exceeded)
- `acc_latency ≥ run_time` (cumulative observed latency exceeded)
- `src.next()` returns `None` (source exhausted — `iter_finished = true`)

---

## Case-by-case analysis

### Notation
- `D` = duration of a single item from the source.
- Budget for `Count(N)` caller argument = `Count(N/30)` (with default cfg).
- `bench_run_x` default cfg: warmup=3000 ms, status_millis=1000 ms.

---

### 1. Empty source (yields `None` immediately)

#### `latency::src_execs_per_sec` / `BenchCfg::src_execs_per_sec`

**Returns `∞`.** Empty `take(n)` yields `Duration::ZERO` for all n, so the `iter_latency ≥ budget_dur / 2` check never triggers (ZERO never ≥ positive-divided-by-2). The loop continues until `acc_execs ≥ budget_count`. For `budget = Count(N)` this happens once enough zero-latency batches have accumulated. The final computation `N_as_f64 / 0.0 = ∞`.

**For `budget = Time(budget_dur)` the loop never exits** — ZERO never reaches `budget_dur / 2`, accumulated ZERO never reaches `budget_dur`, and `budget_count = u64::MAX` is practically unreachable. Once `2u64.pow(i-1)` overflows (i=65), `iter_execs` wraps to 0 and iteration stalls. In debug mode `2u64.pow(64)` panics. **In practice: hangs or panics for Time-based budgets with an empty source.**

#### `bench_run_x` (and all bench_run variants)

After calibration (which returns `∞`):
- `execs_per_second = ∞`, `status_count = u64::MAX`
- `warmup_est_count = u64::MAX` (for `Time(3000ms)`: `3000ms × ∞ = ∞, ∞.round() as u64 = u64::MAX`)
- `exec_est_count` = user's count (for `Count(N)`: the count itself)

**Warm-up:** `state.execute` runs with `(exec_count=u64::MAX, run_time=3000ms)` but `src.next()` immediately returns `None`. The loop exits at i=1 with `iter_finished=true`. **0 observations collected.**

`state.reset()` is a no-op.

**Execution:** `state.execute` runs with user's `exec_run_length`. `src.next()` immediately returns `None`. **0 observations collected.**

**Result: `BenchOut<K>` with 0 observations.** Calling `.mean()`, `.stdev()`, `.summary()`, `.mean_ln()`, `.stdev_ln()`, `.student_ln_t()`, `.student_ln_ci()`, etc. **panics** with `"number of observations is zero"` (from `basic_stats::sample_mean`/`sample_stdev`).

#### `BenchOut::from_iter`

Iterates `for lat_arr in src { … }`. Empty source → loop body never executes. Returns `BenchOut<K>` with 0 observations. Same panics on stats methods as above. **Does not hang** — the "may hang" doc warning refers to infinite iterators, not empty ones.

---

### 2. Single-item source (yields `Some([…])` once, then `None`)

#### `latency::src_execs_per_sec` / `BenchCfg::src_execs_per_sec`

**Returns `∞`.** The first batch (1 item) consumes the single value, giving `iter_latency = D`. For default cfg with `exec_run_length = Count(N)`:

`budget = Count(N/30)`, `budget_dur = Duration::MAX`. Check: `D ≥ Duration::MAX/2`? No (sensible D values). So the loop continues. Subsequent batches consume from an exhausted source → zero latency → the same zero-division path as the empty case.

If `D` is extraordinarily large (≥ Duration::MAX/2 ≈ 1.5e12 s ≈ 48,000 years), the loop exits at i=1 with a finite estimate. For all practical D values: **returns `∞`**.

(The `test` module's `no_op_src_yields_positive_finite_estimate` test in `latency.rs` line 301 does NOT use `bench_run_x`'s calibration path — it directly calls `src_execs_per_sec` with a small `Count(1000)` budget on an *infinite* no-op source, so finite estimate works there.)

#### `bench_run_x` (and all bench_run variants)

After calibration consumes the only item: source is exhausted. Same as empty case:

- Warm-up: `src.next()` → `None` → break at i=1. **0 observations.**
- `state.reset()`.
- Execution: `src.next()` → `None` → break at i=1. **0 observations.**

**Result: `BenchOut<K>` with 0 observations. Stats methods panic.**

#### `BenchOut::from_iter`

Captures the one item, returns `BenchOut<K>` with `n() = 1`. Calling `.mean()`, `.stdev()` works (n=1 means mean = that value, stdev = 0 / NaN depending on `basic_stats`). Calling `.summary()` works (percentile queries from histogram with 1 value). Calling `.mean_ln()`, `.stdev_ln()` works when the captured duration > 0 (ln tracking is skipped for zero durations). Calling `.student_ln_t()` / `.student_ln_ci()` **panics** (requires n > 1).

---

### 3. Two-item source (yields 2 items, then `None`)

#### `latency::src_execs_per_sec` / `BenchCfg::src_execs_per_sec`

Calibration consumes items in batches. For `budget = Count(N/30)`:

- i=1: take(1) → `iter_latency = D1`. acc_execs=1.
- Exit check: `1 ≥ N/30`? Usually no for N≥60. Continue.
- i=2: take(2) → only 1 remains → `iter_latency = D2`. acc_execs=3.
- Exit check: `3 ≥ N/30`? Usually no for N≥120. Continue.
- i=3: take(4) → exhausted → ZERO. acc_execs=7.
- … continues until `acc_execs ≥ budget_count` or a zero-latency batch triggers the first condition.

**Same `∞` outcome** as single-item/empty once the source is exhausted.

**Time-based budget** problem applies here too (same as empty case).

#### `bench_run_x` (and all bench_run variants)

Calibration consumes at least 1, possibly both items. If both consumed: same as empty.

If only 1 consumed (budget count reached before exhausting):

**Warm-up:** Remaining 1 item is consumed. `src.next()` → `Some(item2)` at i=1, then `None` at i=2 → break. Warm-up captured 1 observation; `state.reset()` discards it.

**Execution:** Source exhausted → `src.next()` → `None` → break at i=1. **0 observations.**

**Result: `BenchOut<K>` with 0 observations. Stats methods panic.**

If all items consumed during warm-up: same as empty for execution phase.

The only way 2 items yield non-zero execution is if warmup is zero (`warmup_millis=0`) and calibration consumed 0 items (unlikely given the doubling-batch check). With `quick_cfg()` (warmup=0, status_millis=1) and `Count(5)`:

- `execs_per_second_budget(Count(5))`: adj_exec = Count(5/30=0). `counts = [0]`. `budget = Count(0)`.
- `src_execs_per_sec(src, Count(0))`: `budget_count=0`, `budget_dur=Duration::MAX`. i=1: take(1) → D. Check: `1 ≥ 0`? Yes. Return `1/D`. Calibration consumed 1 item.
- Warm-up: Time(0ms) → `(exec_count=u64::MAX, run_time=ZERO)`. First `src.next()` → item2. `elapsed ≥ ZERO` → finished. Break. state.reset().
- Execution: Count(5) → `(exec_count=5, run_time=Duration::MAX)`. Source exhausted → None at i=1. 0 observations.

Still 0.

**With a 3-item source and warmup=0**: calibration takes 1, warm-up takes 1, execution gets the remaining 1. `n() = 1`. Stats work but student methods panic.

#### `BenchOut::from_iter`

Captures both items. `n() = 2`. `.mean()`, `.stdev()`, `.summary()` work. `.mean_ln()`, `.stdev_ln()` work if at least one duration > 0. `.student_ln_t(...)` works (2 observations is the minimum for a t-statistic). `.student_ln_ci(...)` works (df=1, confidence interval computed, though wide).

---

### 4. Finite source with > 2 items

#### `latency::src_execs_per_sec` / `BenchCfg::src_execs_per_sec`

The calibration loop consumes items in doubling batches until the exit conditions are met. For a source with many items (e.g., 1000) and sensible durations:

- Uses `execs_per_second_budget` which shrinks the user's run length.
- For `budget = Count(N/30)` where N/30 is fairly small (e.g., N=1000 → budget=33), it often exits on the first or second batch because `iter_latency` (D or 2×D) may already satisfy `iter_latency ≥ budget_dur / 2` when budget_dur = Duration::MAX... wait, Duration::MAX/2 is huge. So it's driven by `acc_execs ≥ budget_count`.

For 1000 items with default cfg and `Count(1000)`:
- budget = Count(33), budget_count=33, budget_dur=Duration::MAX.
- i=1: take(1), acc=1. 1 ≥ 33? No.
- i=2: take(2), acc=3. 3 ≥ 33? No.
- i=3: take(4), acc=7. 7 ≥ 33? No.
- i=4: take(8), acc=15. 15 ≥ 33? No.
- i=5: take(16), acc=31. 31 ≥ 33? No.
- i=6: take(32), acc=63. 63 ≥ 33? **Yes.** Return estimate.

Calibration consumes 1+2+4+8+16+32 = 63 items. **63 items consumed by calibration alone.**

Returns a finite, reasonable estimate (total_latency / total_items).

#### `bench_run_x` (and all bench_run variants)

After calibration consumes items:

**Warm-up:** Runs for `warmup_millis` (default 3000 ms). For fast items (~1 µs each), thousands more items are consumed. With ~937 items remaining (1000 − 63), a 3000 ms warm-up at 1 µs per item would consume ~3,000,000 items in that time — so the source would be **fully exhausted during warm-up** for any source shorter than ~3M items. After `state.reset()`, source is exhausted.

**Execution:** Source exhausted → 0 observations. Same panic outcome.

**With zero warmup** (`warmup_millis=0`):

- Warm-up: `Time(0ms)` → `run_time = ZERO`. First `next()` → some item. `elapsed ≥ ZERO` → finish immediately. state.reset().
- Execution: runs from remaining items. For Count(N), runs up to N iterations or until source exhausted.

With the example above (1000 items, calibration consumed 63, warmup consumed 1):
- Execution had 936 items available.
- For `Count(500)`: captures 500 items. `n() = 500`. All stats work.
- For `Count(5000)`: captures 936 items (source exhausted). `n() = 936`. All stats work.
- For `Time(D)`: runs for duration D or until source exhausted.

**With non-zero warmup**, the source is very likely exhausted during warm-up unless the warmup millis is tiny relative to item duration and source size.

#### `BenchOut::from_iter`

Consumes all items unconditionally. Returns `BenchOut<K>` with `n() = item_count`. Behaves identically regardless of count (no calibration, no warmup).

---

## Summary Table

| Scenario | `src_execs_per_sec`/`BenchCfg::src_execs_per_sec` | `bench_run_x` (default cfg) | `bench_run_x` (0 warmup) | `BenchOut::from_iter` |
|---|---|---|---|---|
| **Empty** | Returns `∞` (or hangs/panics with Time budget) | 0 observations; stats panic | 0 observations; stats panic | 0 observations; stats panic |
| **1 item** | Returns `∞` (practical D) or finite (D ≥ Duration::MAX/2) | 0 observations; stats panic | 0 observations; stats panic | `n()=1`; mean/stdev work; student methods panic |
| **2 items** | Returns `∞` (practical D); same hang risk | 0 observations; stats panic | 0 observations; stats panic | `n()=2`; all basic stats work; student methods work (wide CI) |
| **> 2 items** | Finite estimate (may consume many items) | 0 observations unless source large enough to survive warmup | n = (source_size − calibration_consumption − 1) capped by run length; all stats work | `n() = source_size`; all stats work |

### Key design implications

1. **Calibration is destructive** — `src_execs_per_sec` consumes items from the source. All `bench_run` variants do this before warm-up.

2. **The calibration estimate is `∞` for any source exhausted before `budget_count` items** — this includes all empty, 1-item, and most 2-item sources. Infinity propagates to `warmup_est_count = u64::MAX` but the warm-up loop's actual termination is driven by `iter_finished`, not the estimate, so it exits quickly. The execution phase also exits quickly (empty source). The downside: zero observations returned.

3. **For sources large enough to survive calibration**, the default 3000 ms warmup will exhaust most finite sources anyway. Only sources larger than roughly `(calibration_consumption + warmup_duration / item_duration + exec_run_length)` items will yield non-zero execution-phase observations.

4. **`BenchOut::from_iter`** is the only path that handles all finite source sizes predictably — no calibration, no warmup, no destructive pre-phases. Its documented "May hang" warning applies to infinite iterators, not finite ones.

5. **Student's t methods require n > 1.** Single-observation `BenchOut`s from `from_iter` (n=1) will panic when calling `student_ln_t`, `student_ln_ci`, etc.
