# Test Improvement Report for `bench_utils`

## Feature Gating Context

Relevant internal features (see `AGENTS.md` for the full table):

| Feature | Composition | Used By |
|---|---|---|
| `_test_support` | `basic_stats/_dev_utils` + `dep:regex` | Test utilities, `StringWriter`, lognormal sample generators |
| `_test` | = `_test_support` | All unit tests (`#[cfg(feature = "_test")]`) |
| `_bench` | = `_test_support` + `busy_work` + `dep:criterion` | Long-running validation tests; also gates `bench_support` |
| `_experimental` | = `basic_stats/wilcoxon` | Wilcoxon rank sum methods on `Comp` |

Tests gated behind `_bench` are excluded from `./test.sh` and require `./validate.sh` (which **must not** be run unless explicitly requested).

## Synthetic Latency Sources

The crate provides four synthetic `LatencySrc` implementations in `multi::latency_src::test_support` (gated behind `_test` = `_test_support`):

| Source | Behavior | Best Use |
|---|---|---|
| `EmptyLatencySrc<K>` | Yields `None` immediately | Empty-sample panic tests |
| `ConstLatencySrc<K>` | Infinite, yields the same `[Duration; K]` every iteration | Deterministic value correctness |
| `LognormalLatencySrc<K>` | Infinite, draws from K lognormal distributions with configurable target medians and sigmas | Realistic distribution validation, Student's/Welch t-tests |
| `ConvergingLatencySrc<K>` | Infinite, durations converge to target latency (alternating above/below, shrinking delta) | Deterministic convergence testing, noise-free median checks |

Additionally, `crate::test_support` (gated behind `_test_support`) provides helper functions:
- `lognormal_samp`, `lognormal_out`, `lognormal_moments_ln` — lognormal BenchOut/SampleMoments generation
- `lognormal_out_jittered`, `lognormal_moments_ln_jittered` — jittered variants for robustness testing

---

## Current Test Inventory

### Well-covered modules
- `bench_cfg.rs` — defaults, builder chaining, RunLength variants, `panic_if_needed`
- `bench_out.rs` (K=1) — descriptive stats, Student's t (null/alt), empty-sample panics, `iter_with_counts`, `iter_flat`
- `comp.rs` — record-unit mismatch panic, full comparison suite (diff, ratio, Welch t/ci/p/test/value_position), Wilcoxon rank sum
- `multi/bench_out.rs` (K=2) — descriptive stats per-k, Student's t per-k, deref, comp, flatten, reset
- `busy_work.rs` — latency accuracy (multiple durations), ratio proportionality
- `fake_work.rs` — latency accuracy (multiple durations)
- `multi/bench_run.rs::status` — K=1 and K=2 status output format validation

### Thinly covered modules
- `summary_stats.rs` — only one test: `test_summary_stats_panics_on_empty`

### Modules tested indirectly through other modules
- `multi/bench_run.rs::simple_tests` — count/time/timeout with `LatencySrc1` (but these use `thread::sleep`, not synthetic sources)
- `latency.rs::test_execs_per_second` — `fn_execs_per_sec` and `src_execs_per_sec` with lognormal src

### Untested public API
- `status.rs` — `NoStatus`, `DefaultStatus`, `Status::part_apply` have **no direct tests**
- `bench_support.rs` — `validate_latency_overhead` has **no direct tests** (used inside `latency.rs::validate` but never tested in isolation)

### Untested synthetic sources
- `ConstLatencySrc` — no tests
- `EmptyLatencySrc` — no tests (used indirectly in `from_iter` with `std::iter::empty`, but never tested with `LatencySrc` trait methods)
- `ConvergingLatencySrc` — no tests
- `LognormalLatencySrc` — one test only (`test_lognormal_src`), `new` (with explicit sigmas) is untested

---

## Improvement Recommendations

### Priority 1 — High-value gaps

#### 1.1 `summary_stats` value correctness tests
Currently only tests panic on empty. The struct has 11 fields (n, mean, stdev, median, p1, p5, p10, p25, p75, p90, p95, p99, min, max). None of these are validated against expected values.

**Recommended synthetic source**: `ConstLatencySrc<1>` with known durations → deterministic output.
**Or**: `ConvergingLatencySrc<1>` → converges to known median, stdev computable from convergence formula. **PV:** INSTEAD, use `LognormalLatencySrc` with a sufficiently large sample size.

#### 1.2 `ConstLatencySrc` constructor and iteration
Untested. Constructor panics? Yields correct constant? `LatencySrc` trait `aggregate()` works?

**Recommended synthetic source**: `ConstLatencySrc` itself (test the source directly).

#### 1.3 `EmptyLatencySrc` exhaustion behavior
Untested. `LatencySrc` trait `aggregate()` works? `BenchOut::from_iter` terminates correctly?

**Recommended synthetic source**: `EmptyLatencySrc` itself.

#### 1.4 `ConvergingLatencySrc` convergence accuracy
Untested. Does it actually converge to target? What's the stdev at N iterations? `target_latencies()` getter returns correct values?

**Recommended synthetic source**: `ConvergingLatencySrc` itself.

#### 1.5 `LognormalLatencySrc::new` (explicit sigmas)
Only `new_with_default_sigmas` is tested. The `new` constructor with explicit `(target, sigma)` pairs is untested. Assertion that all must be positive is untested.

**Recommended synthetic source**: `LognormalLatencySrc` itself.

### Priority 2 — Missing panic paths

#### 2.1 `BenchOut::summary` panic on empty (when `panic_on_error=false`)
Currently tested with `panic_on_error=true`. The `false` path is implicitly exercised but never explicitly verified to NOT panic and return tainted values.

#### 2.2 `BenchOut` panic path consistency for K=2
`multi::BenchOut<2>` lacks empty-sample panic tests. The K=1 `BenchOut` tests them. K=2 delegates to the same `BenchOut` methods via `Deref`/indexing, but panic propagation through the multi-index layer should be verified.

**Recommended synthetic source**: `EmptyLatencySrc<2>`.

#### 2.3 `Comp` panic paths on zero/single sample
`Comp::new` succeeds with empty samples (only checks recording_unit match). But downstream calls (`welch_ln_t`, `welch_ln_df`, `welch_ln_p`, `welch_ln_ci`, `welch_ln_test`) document panic conditions for `n_ln <= 1` and `both stdev == 0`. These are untested.

**Recommended synthetic source**: `EmptyLatencySrc<1>` for zero-observation `BenchOut` inputs. `ConstLatencySrc<1>` with a single observation for `n_ln <= 1` case.

#### 2.4 `Comp` panic path: both stdev == 0
When both samples have zero variance (all observations identical with n > 1), Welch's t is undefined.

**Recommended synthetic source**: `ConstLatencySrc<1>` with ≥2 identical durations.

### Priority 3 — Feature-gated API that may be untested

#### 3.1 `_experimental` Wilcoxon rank sum empty-sample panic
`rank_sum()` documents panic on empty samples with `panic_on_error=true`. Untested.

**Recommended synthetic source**: `EmptyLatencySrc<1>` to produce two empty `BenchOut`s.

#### 3.2 `_experimental` Wilcoxon rank sum on equal samples
`wilcoxon_rank_sum_test` with identical distributions should accept Null. Currently only tested with different distributions.

**Recommended synthetic source**: `LognormalLatencySrc<2>` with same target for both components.

### Priority 4 — Direct tests for untested modules

#### 4.1 `status.rs` unit tests
`NoStatus` yields `None` for both `warmup_status` and `exec_status`. `Status::part_apply` correctly curries. `DefaultStatus` format output specific patterns (newlines, backspaces). Currently only tested indirectly through `multi::bench_run::status` tests.

**Recommended approach**: Direct instantiations, no `LatencySrc` needed — these are pure unit tests on the `Status` trait and its implementations.

#### 4.2 `bench_support.rs` unit tests
`validate_latency_overhead` is only exercised inside `latency.rs::validate` which gates on `_bench`. It has no focused correctness test.

> **Note**: These tests are gated behind `_bench` and excluded from `./test.sh`. They can only be run via `./validate.sh`, which per `AGENTS.md` must not be executed unless explicitly requested.
**Requires actual closure execution**: `BusyWork` + `bench_run_with_status_arg_cfg` — cannot use synthetic sources.

---

## Tests Requiring Actual Closure Execution


> **Note**: Most of these tests are gated behind `_bench` and excluded from `./test.sh`. They require `./validate.sh`, which per `AGENTS.md` must not be run unless explicitly requested. The remaining tests (e.g., `simple_tests`, integration) run under `_test` and are covered by `./test.sh`.
The following test categories **cannot** use synthetic `LatencySrc` sources because they validate the measurement harness itself:

| Area | Why Real Execution Needed |
|---|---|
| `src/multi/bench_run.rs::validate` | Validates that `bench_run_arg_cfg` correctly measures wall-clock latency of `BusyWork` closures; must execute real code against the harness |
| `src/bench_run.rs::simple_tests` (time/timeout variants) | Tests `RunLength::Time`/`CountWithTimeout` with `thread::sleep`; timing-based termination requires real passage of time. **PV:** This is not entirely true. The multi::BenchOut::execute method will also exit based on the accumulated latency, which simulates wall clock time. For small time/timeout `RunLength`s, you may execute an actual function but, for `RunLength`s of 0.5 seconds or higher, a synthetic latency source should be used. |
| `src/busy_work.rs::validate_latency` | Validates `BusyWork::new(dur).fun()` produces expected wall-clock latency; measures actual SHA-256 work |
| `src/busy_work.rs::validate_ratio` | Validates that `BusyWork::from_effort(e)` latencies are proportional to effort |
| `src/fake_work.rs::validate` | Validates `fake_work(dur)` produces expected wall-clock latency |
| `src/latency.rs::validate` | Validates that `latency(f)` measurement error is within acceptable threshold |
| `src/bench_cfg.rs::test_bench_cfg_execs_per_second` | Measures executions-per-second of a real no-op closure. **PV:** Better tests are needed to check the estimation logic using a synthetic latency source. |
| `src/latency.rs::test_execs_per_second::no_op_fn_yields_positive_finite_estimate` | Measures executions-per-second of a real no-op closure |
| `tests/bench_run_integration.rs` | End-to-end `bench_run_arg_cfg` → `Comp` roundtrip with real closures.  **PV:** Better tests are needed to check end-to-end with closer tolerances than the existing test -- use `LognormalLatencySrc`. |
| `src/bench_support.rs` (proposed tests) | Must use `BusyWork` + `bench_run_with_status_arg_cfg` |
| `benches/` | All benchmark validation |

---

## Summary

| Priority | Item | Lines of Test Needed | Synthetic Source |
|---|---|---|---|
| 1 | `summary_stats` value correctness | ~20 | `ConstLatencySrc<1>` or `ConvergingLatencySrc<1>` |
| 1 | `ConstLatencySrc` constructor + iteration | ~15 | Self |
| 1 | `EmptyLatencySrc` exhaustion | ~10 | Self |
| 1 | `ConvergingLatencySrc` convergence | ~15 | Self |
| 1 | `LognormalLatencySrc::new` explicit sigmas | ~15 | Self |
| 2 | `BenchOut::summary` no-panic on empty with `panic_on_error=false` | ~5 | `std::iter::empty()` (no src needed) |
| 2 | `BenchOut<2>` empty-sample panics | ~30 | `EmptyLatencySrc<2>` |
| 2 | `Comp` panic paths (n_ln ≤ 1, both stdev=0) | ~30 | `EmptyLatencySrc<1>` + `ConstLatencySrc<1>` |
| 2 | `Comp` both stdev==0 panic | ~10 | `ConstLatencySrc<1>` |
| 3 | Wilcoxon empty-sample panic | ~10 | `EmptyLatencySrc<1>` |
| 3 | Wilcoxon equal-distribution Null acceptance | ~15 | `LognormalLatencySrc<2>` same target |
| 4 | `status.rs` unit tests | ~25 | None needed |
| 4 | `bench_support.rs` unit tests | ~20 | **Real execution required** |
