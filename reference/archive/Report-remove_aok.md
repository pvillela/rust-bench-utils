# Report: Remove `basic_stats::aok` — All Functions Always Panic On Error

## Summary

Remove all dependency on `basic_stats`'s `aok` feature/module. Instead of the current pattern `.aok().panic_if_needed(panic_on_error, msg)` which conditionally returns NaN or panics, **all statistics functions will unconditionally panic on error** (as if `panic_on_error` were always `true`). This eliminates:

- The `use basic_stats::aok::{Aok, AokValue}` imports
- The `basic_stats/aok` feature flag in `Cargo.toml`
- The `PanicIfNeeded` trait and its `is_tainted()` / `panic_if_needed()` methods
- The `panic_on_error` field and its plumbing (`with_panic_on_error()`, `panic_on_error()` getters, `DEFAULT_PANIC_ON_ERROR`)
- The `panic_on_error.rs` example (it only demonstrated a distinction that no longer exists)

Every `.aok().panic_if_needed(self.panic_on_error(), msg)` becomes a simple `.expect(msg)`. The `.aok()` call on `student_1samp_test(...)` (which had no `.panic_if_needed()` after it) becomes `.expect("…")` too.

The `summary_stats()` function in `summary_stats.rs` no longer checks `panic_on_error` — it calls `out.mean()` which itself panics unconditionally.

---

## 1. `Cargo.toml` — Feature flag change

**File:** `Cargo.toml`, lines 37-40

**Change:** Remove `"basic_stats/aok"` from the `default` list.

```diff
 default = [
     "basic_stats/normal",
-    "basic_stats/aok",
 ]
```

**Rationale:** This is the only place `basic_stats/aok` is enabled. Once removed, the `aok` module in `basic_stats` is dead code for this crate.

---

## 2. `src/bench_cfg.rs` — Remove `PanicIfNeeded`, `AokValue`, and `panic_on_error`

**File:** `src/bench_cfg.rs`

### 2a. Delete `use basic_stats::aok::AokValue` (line 2)

Simply remove the line.

### 2b. Delete the `PanicIfNeeded` trait and its blanket impl (lines 273-285)

Delete the entire block:
```rust
#[doc(hidden)]
/// Extends [`AokValue`].
pub trait PanicIfNeeded: AokValue + Sized {
    ...
}
impl<T> PanicIfNeeded for T where T: AokValue + Sized {}
```

Nothing uses `PanicIfNeeded` once call sites change to `.expect()`.

### 2c. Remove `panic_on_error` field, constant, getter, and builder

- Delete line 98: `pub const DEFAULT_PANIC_ON_ERROR: bool = false;`
- Delete the field `panic_on_error: bool,` from the `BenchCfg` struct (line 85)
- Delete line 268: `panic_on_error: Self::DEFAULT_PANIC_ON_ERROR,` in `Default::default()`
- Delete lines 124-127: `pub fn panic_on_error(&self) -> bool { ... }`
- Delete lines 155-158: `pub fn with_panic_on_error(mut self, panic_on_error: bool) -> Self { ... }`

### 2d. Update `BenchCfg` doc comment (lines 71-78)

**Current:**
```rust
/// - `panic_on_error`: determins whether library functions that don't return a [`Result`] should panic upon
///   encountering an error condition:
///   - when `true` and an error occurs, the function panics;
///   - when `false` and an error occurs:
///     - functions returning a floating point value (or a struct with a floating point field) return a
///       tainted value, i.e., a non-finite value such as `NaN` (or a data structure that has non-finite values in
///       one or more fields);
///     - functions returning `Duration` values return zero durations.
```

**Change:** Remove the entry entirely from the list of fields, or rewrite it to be a stub noting it's no longer configurable:

```rust
/// - (Removed: `panic_on_error` — statistics functions always panic on error.)
```

### 2e. Update test `test_bench_cfg_builder_method_chaining` (lines 308-322)

**Current:**
```rust
let cfg = BenchCfg::default()
    .with_recording_unit(LatencyUnit::Micro)
    .with_warmup_millis(100)
    .with_sigfig(5)
    .with_status_millis(200)
    .with_panic_on_error(true);
...
assert!(cfg.panic_on_error);
```

**Change:** Remove the `with_panic_on_error(true)` call and the `cfg.panic_on_error` field access. Test should now be:

```rust
let cfg = BenchCfg::default()
    .with_recording_unit(LatencyUnit::Micro)
    .with_warmup_millis(100)
    .with_sigfig(5)
    .with_status_millis(200);
```

Remove the `cfg.panic_on_error` assert.

### 2f. Update test import (line 291)

Remove `PanicIfNeeded` from the import:
```diff
- use crate::{BenchCfg, LatencyUnit, PanicIfNeeded, RunLength};
+ use crate::{BenchCfg, LatencyUnit, RunLength};
```

---

## 3. `src/bench_out.rs` — Replace `.aok()` calls, remove `panic_on_error`

**File:** `src/bench_out.rs`

### 3a. Remove `aok::Aok` from imports (lines 8-12)

**Current:**
```rust
use basic_stats::{
    aok::Aok,
    core::{AltHyp, Ci, HypTestResult, PositionWrtCi, SampleMoments, sample_mean, sample_stdev},
    normal::{student_1samp_ci, student_1samp_p, student_1samp_t, student_1samp_test},
};
```

**Change:** Delete the `aok::Aok,` line.

### 3b. Remove `PanicIfNeeded` from the crate import (line 6)

**Current:**
```rust
use crate::{
    BenchCfg, LatencyUnit, PanicIfNeeded, SummaryStats, Timing, multi, new_timing, summary_stats,
};
```

**Change:** Remove `PanicIfNeeded,` from the list.

### 3c. Remove `panic_on_error` field and getter

- Remove the `panic_on_error: bool,` field from `BenchOut` struct (line 62)
- Remove line 84: `panic_on_error: cfg.panic_on_error(),` from `BenchOut` constructor
- Delete lines 167-170: the `pub fn panic_on_error(&self) -> bool { ... }` method

### 3d. Replace all `.aok()` call sites (9 call sites)

All follow the same pattern. Change every:

```rust
result.aok().panic_if_needed(self.panic_on_error(), "message")
```

to:

```rust
result.expect("message")
```

And the solitary `.aok()` at line 395 (`student_1samp_test(...)` with no `panic_if_needed`):

```rust
student_1samp_test(&moments, ln_mu0, alt_hyp, alpha).aok()
```

becomes:

```rust
student_1samp_test(&moments, ln_mu0, alt_hyp, alpha).expect(
    "`number of observations <= 1` or `self.stdev_ln() == 0` or `alpha` not in open interval `(0, 1)`"
)
```

**Complete call site inventory:**

| Line | Current | Replacement `expect(...)` message |
|------|---------|-----------------------------------|
| 200 | `sample_mean(self.n(), self.sum).aok().panic_if_needed(self.panic_on_error(), "number of observations is zero")` | `sample_mean(self.n(), self.sum).expect("number of observations is zero")` |
| 211 | `sample_stdev(self.n(), self.sum, self.sum2).aok().panic_if_needed(self.panic_on_error(), "number of observations is zero")` | `sample_stdev(self.n(), self.sum, self.sum2).expect("number of observations is zero")` |
| 230 | `sample_mean(self.n_ln, self.sum_ln).aok().panic_if_needed(self.panic_on_error(), "number of observations is zero")` | `sample_mean(self.n_ln, self.sum_ln).expect("number of observations is zero")` |
| 240 | `sample_stdev(self.n_ln, self.sum_ln, self.sum2_ln).aok().panic_if_needed(self.panic_on_error(), "number of observations is zero")` | `sample_stdev(self.n_ln, self.sum_ln, self.sum2_ln).expect("number of observations is zero")` |
| 262 | `student_1samp_t(&moments, ln_mu0).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` or \`self.stdev_ln() == 0\`")` | `student_1samp_t(&moments, ln_mu0).expect("\`number of observations <= 1\` or \`self.stdev_ln() == 0\`")` |
| 297 | `student_1samp_p(&moments, ln_mu0, alt_hyp).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` or \`self.stdev_ln() == 0\`")` | `student_1samp_p(&moments, ln_mu0, alt_hyp).expect("\`number of observations <= 1\` or \`self.stdev_ln() == 0\`")` |
| 318 | `student_1samp_ci(&moments, alpha).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` or \`alpha\` not in open interval \`(0, 1)\`")` | `student_1samp_ci(&moments, alpha).expect("\`number of observations <= 1\` or \`alpha\` not in open interval \`(0, 1)\`")` |
| 395 | `student_1samp_test(&moments, ln_mu0, alt_hyp, alpha).aok()` | `student_1samp_test(&moments, ln_mu0, alt_hyp, alpha).expect("\`number of observations <= 1\` or \`self.stdev_ln() == 0\` or \`alpha\` not in open interval \`(0, 1)\`")` |

### 3e. Update doc comments

Every `/// # Panics` doc comment currently says:
> Panics if `self.panic_on_error() == true` **and** ...

Replace all with:
> Panics if ...

There are 7 doc comments to update (lines 189, 197, 208, 219, 227, 237, 257, 291, 313, plus the `summary()` comment at 189).

**Example diff:**
```diff
-    /// Panics if `self.panic_on_error() == true` **and** the number of observations is zero.
+    /// Panics if the number of observations is zero.
```

---

## 4. `src/comp.rs` — Replace `.aok()` calls, remove `panic_on_error`

**File:** `src/comp.rs`

### 4a. Remove `aok::Aok` from imports (lines 2-6)

**Change:** Delete the `aok::Aok,` line so the import block reads:
```rust
use basic_stats::{
    core::{AltHyp, Ci, HypTestResult, PositionWrtCi, SampleMoments},
    normal::{welch_ci, welch_df, welch_p, welch_t, welch_test},
};
```

### 4b. Remove `PanicIfNeeded` from the crate import (line 1)

```diff
- use crate::{BenchOut, PanicIfNeeded};
+ use crate::BenchOut;
```

### 4c. Remove `panic_on_error()` method (lines 42-45)

Delete:
```rust
/// The value of [`BenchCfg::panic_on_error`](crate::BenchCfg::panic_on_error) at the time `self` was constructed.
pub fn panic_on_error(&self) -> bool {
    self.out_f1().panic_on_error()
}
```

### 4d. Replace all `.aok()` call sites (9 call sites)

Same pattern as `bench_out.rs`: `.aok().panic_if_needed(self.panic_on_error(), msg)` → `.expect(msg)`.

**Complete call site inventory:**

| Line | Current | Replacement `expect(...)` message |
|------|---------|-----------------------------------|
| 139 | `welch_t(...).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` | `welch_t(...).expect("\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` |
| 159 | `welch_df(...).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` | `welch_df(...).expect("\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` |
| 184 | `welch_p(...).aok().panic_if_needed(self.panic_on_error(), "\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` | `welch_p(...).expect("\`number of observations <= 1\` for either sample or \`both standard deviations == 0\`")` |
| 209 | `welch_ci(...).aok().panic_if_needed(self.panic_on_error(), "…")` | `welch_ci(...).expect("…")` |
| 285 | `welch_test(...).aok().panic_if_needed(self.panic_on_error(), "…")` | `welch_test(...).expect("…")` |
| 308 | `RankSum::from_iters_with_counts(…).aok().panic_if_needed(self.panic_on_error(), "either sample is empty")` | `RankSum::from_iters_with_counts(…).expect("either sample is empty")` |
| 333 | `self.rank_sum().z().aok().panic_if_needed(self.panic_on_error(), "either sample is empty or too many rank ties")` | `self.rank_sum().z().expect("either sample is empty or too many rank ties")` |
| 349 | `self.rank_sum().z_p(alt_hyp).aok().panic_if_needed(self.panic_on_error(), "either sample is empty or too many rank ties")` | `self.rank_sum().z_p(alt_hyp).expect("either sample is empty or too many rank ties")` |
| 369 | `self.rank_sum().z_test(alt_hyp, alpha).aok().panic_if_needed(self.panic_on_error(), "…")` | `self.rank_sum().z_test(alt_hyp, alpha).expect("…")` |

### 4e. Update `ratio_medians_f1_f2` conditional assert (lines 73-79)

**Current:**
```rust
pub fn ratio_medians_f1_f2(&self) -> f64 {
    if self.panic_on_error() {
        assert!(
            self.out_f1().n() == 0 || self.out_f2().n() == 0,
            "`self.out_f1()` and `self.out_f2()` must both be positive"
        );
    }
    self.0.median().as_secs_f64() / self.1.median().as_secs_f64()
}
```

**Change:** Remove the `if self.panic_on_error()` guard — make the `assert!` unconditional:
```rust
pub fn ratio_medians_f1_f2(&self) -> f64 {
    assert!(
        self.out_f1().n() == 0 || self.out_f2().n() == 0,
        "`self.out_f1()` and `self.out_f2()` must both be positive"
    );
    self.0.median().as_secs_f64() / self.1.median().as_secs_f64()
}
```

### 4f. Update doc comments

Every `/// # Panics` doc comment currently says:
> Panics if `self.panic_on_error() == true` **and** ...

Replace all with:
> Panics if ...

Affected methods: `ratio_medians_f1_f2`, `mean_diff_f1_f2`, `mean_diff_ln_f1_f2`, `ratio_medians_f1_f2_from_lns`, `welch_ln_t`, `welch_ln_df`, `welch_ln_p`, `welch_ln_ci`, `welch_ratio_ci`, `welch_value_position_wrt_ratio_ci`, `welch_ln_test`, `wilcoxon_rank_sum_z`, `wilcoxon_rank_sum_p`, `wilcoxon_rank_sum_test`.

---

## 5. `src/multi/bench_out.rs` — Remove `panic_on_error()` method

**File:** `src/multi/bench_out.rs`

### 5a. Remove `panic_on_error()` method (lines 142-145)

Delete:
```rust
/// The value of [`BenchCfg::panic_on_error`] at the time `self` was constructed.
pub fn panic_on_error(&self) -> bool {
    self.first().panic_on_error()
}
```

### 5b. Update doc comments

All `/// # Panics` comments saying "Panics if `self.panic_on_error() == true` **and** ..." should lose the conditional. Affected methods: `means`, `stdevs`, `mean_lns`, `stdev_lns`, `student_ln_ts`, `student_ln_ps`, `student_ln_cis`, `student_median_cis`, `student_value_position_wrt_median_cis`, `student_ln_test`.

---

## 6. `src/summary_stats.rs` — Update doc comment

**File:** `src/summary_stats.rs`, lines 57-59

**Current:**
```rust
/// Panics if the current value of [`crate::BenchCfg::panic_on_error`] is `true` **and** the number of observations is zero.
```

**Change:**
```rust
/// Panics if the number of observations is zero.
```

(The `summary_stats` function body itself needs no code change — `out.mean()` and `out.stdev()` now unconditionally panic, so the conditional behavior disappears naturally.)

---

## 7. `examples/panic_on_error.rs` — Delete the example

**File:** `examples/panic_on_error.rs`

This example demonstrates the difference between `panic_on_error=true` and `panic_on_error=false`. Since all functions now always panic on error, **the example has no purpose**. Delete the file.

---

## 8. Test updates

All tests that conditionally exercise `panic_on_error` by setting it to `true` will continue to work (panics still happen), but they should be simplified since the conditional is gone.

### 8a. Remove `with_panic_on_error(true)` from test setups

The following tests set `panic_on_error: true` explicitly. Since that's now the only behavior, the `.with_panic_on_error(true)` call is unnecessary but not harmful (the method won't exist). **These tests must be updated** because the builder method is deleted — they cannot reference `.with_panic_on_error(true)` anymore:

| File | Test | Line |
|------|------|------|
| `src/bench_out.rs` | `test_bench_out_mean_panics_on_empty` | 689 |
| `src/bench_out.rs` | `test_bench_out_stdev_panics_on_empty` | 697 |
| `src/bench_out.rs` | `test_bench_out_median_panics_on_empty` | 705 |
| `src/bench_out.rs` | `test_bench_out_mean_ln_panics_on_empty` | 713 |
| `src/bench_out.rs` | `test_bench_out_stdev_ln_panics_on_empty` | 721 |
| `src/bench_out.rs` | `test_bench_out_student_ln_t_panics_on_single` | 729 |
| `src/comp.rs` | `test_comp_panics_on_empty_sample` | 651 |
| `src/comp.rs` | `test_comp_panics_on_singleton_sample` | 684 |
| `src/comp.rs` | `test_comp_panics_on_both_stdev_zero` | 717 |
| `src/comp.rs` | `test_wilcoxon_empty_sample_panic` | 756 |
| `src/multi/bench_out.rs` | `test_bench_out_2_panics_on_empty` | 632 |
| `src/summary_stats.rs` | `test_summary_stats_panics_on_empty` | 94 |
| `src/bench_cfg.rs` | `test_bench_cfg_builder_method_chaining` | 314 |

**Fix:** Replace every `BenchCfg::default().with_panic_on_error(true)` with `BenchCfg::default()`.

### 8b. Delete test `test_summary_stats_no_panic_on_empty_with_panic_off`

**File:** `src/summary_stats.rs`, lines 146-170

This test verifies that an empty sample does NOT panic when `panic_on_error` is `false`. Since all functions now **always** panic on error, this test would fail. **Delete it entirely.**

### 8c. Update bench_cfg test builder (see §2e above)

---

## 9. `AGENTS.md` — Documentation updates

**File:** `AGENTS.md`

### 9a. Feature flags section (line 25)

**Current:**
```
- **Public features**: `default` (= `basic_stats/normal` + `basic_stats/aok`)
```

**Change:**
```
- **Public features**: `default` (= `basic_stats/normal`)
```

### 9b. Key design patterns section (line 63)

**Current:**
> All results are unwrapped via `.aok()` (an extension trait from `basic_stats` that panics on error with a message).

**Change:**
> All results are unwrapped via `.expect()` and always panic on error. There is no non-panicking path.

### 9c. panic_on_error description (line 70)

**Current:**
> The [`PanicIfNeeded`] extension trait bridges this flag to the `AokValue` pattern from `basic_stats`.

**Change:**
> (Removed — `panic_on_error` is no longer configurable; statistics functions always panic on error.)

### 9d. bench_cfg module description (line 49)

**Current:**
> `BenchCfg` struct (warmup millis, recording/reporting units, sigfig, status interval, panic_on_error)

**Change:**
> `BenchCfg` struct (warmup millis, recording/reporting units, sigfig, status interval)

---

## Summary of all changes

| # | File | Change |
|---|------|--------|
| 1 | `Cargo.toml:38-39` | Remove `"basic_stats/aok"` from `default` features |
| 2 | `src/bench_cfg.rs:2` | Delete `use basic_stats::aok::AokValue` |
| 3 | `src/bench_cfg.rs:71-78` | Update `BenchCfg` doc comment — remove `panic_on_error` field description |
| 4 | `src/bench_cfg.rs:85` | Remove `panic_on_error: bool` field |
| 5 | `src/bench_cfg.rs:98` | Remove `DEFAULT_PANIC_ON_ERROR` constant |
| 6 | `src/bench_cfg.rs:125-127` | Remove `panic_on_error()` getter |
| 7 | `src/bench_cfg.rs:155-158` | Remove `with_panic_on_error()` builder |
| 8 | `src/bench_cfg.rs:268` | Remove `panic_on_error: Self::DEFAULT_PANIC_ON_ERROR` from `Default` |
| 9 | `src/bench_cfg.rs:273-285` | Delete `PanicIfNeeded` trait and blank impl |
| 10 | `src/bench_cfg.rs:291` | Remove `PanicIfNeeded` from test import |
| 11 | `src/bench_cfg.rs:314,321` | Remove `with_panic_on_error(true)` and `cfg.panic_on_error` from test |
| 12 | `src/bench_out.rs:6` | Remove `PanicIfNeeded` from crate import |
| 13 | `src/bench_out.rs:9` | Delete `aok::Aok` from `basic_stats` import |
| 14 | `src/bench_out.rs:62` | Remove `panic_on_error: bool` field |
| 15 | `src/bench_out.rs:84` | Remove `panic_on_error: cfg.panic_on_error()` from constructor |
| 16 | `src/bench_out.rs:167-170` | Remove `panic_on_error()` getter |
| 17 | `src/bench_out.rs:189-395` | Update 7 doc comments (remove `"if self.panic_on_error() == true"`) |
| 18 | `src/bench_out.rs:200,211,230,240,262,297,318,395` | Replace 8 `.aok().panic_if_needed(...)` / `.aok()` with `.expect(...)` |
| 19 | `src/bench_out.rs:689,697,705,713,721,729` | Remove `.with_panic_on_error(true)` from 6 test setups |
| 20 | `src/comp.rs:1` | Remove `PanicIfNeeded` from crate import |
| 21 | `src/comp.rs:2-6` | Delete `aok::Aok` from `basic_stats` import |
| 22 | `src/comp.rs:42-45` | Remove `panic_on_error()` getter |
| 23 | `src/comp.rs:73-79` | Make `ratio_medians_f1_f2` assert unconditional |
| 24 | `src/comp.rs:139,159,184,209,285,308,333,349,369` | Replace 9 `.aok().panic_if_needed(...)` with `.expect(...)` |
| 25 | `src/comp.rs:651,684,717,756` | Remove `.with_panic_on_error(true)` from 4 test setups |
| 26 | `src/multi/bench_out.rs:142-145` | Remove `panic_on_error()` getter |
| 27 | `src/multi/bench_out.rs:632` | Remove `.with_panic_on_error(true)` from test setup |
| 28 | `src/summary_stats.rs:57-59` | Update Panics doc comment |
| 29 | `src/summary_stats.rs:146-170` | Delete `test_summary_stats_no_panic_on_empty_with_panic_off` test |
| 30 | `src/summary_stats.rs:94` | Remove `.with_panic_on_error(true)` from test setup |
| 31 | `examples/panic_on_error.rs` | Delete file |
| 32 | `AGENTS.md:25,49,63,70` | Update docs to remove `aok` / `panic_on_error` references |

## Post-change verification

1. `cargo check --all-targets --all-features` — must compile cleanly.
2. `./check-features.sh` — verify all feature combinations still compile.
3. `./test.sh` — all tests pass (the deleted `no_panic_on_empty` test is removed, panic tests still pass since they call `.expect()`).
4. `cargo doc --no-deps --features busy_work` — docs build with no broken links.
