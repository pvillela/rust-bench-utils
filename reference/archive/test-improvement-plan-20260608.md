# Test Improvement Plan — bench-utils

## Summary

The bench-utils crate has a moderately thorough test suite with ~45 `#[test]` functions spanning unit tests,
status-output validation tests, long-running benchmark validation tests, and comprehensive statistical tests
for `BenchOut`/`Comp` that cross-validate against `basic_stats` reference implementations.

**Strengths**:
- Statistical tests for `BenchOut` and `BenchOut<K>` are thorough: they generate deterministic lognormal
  samples, compute expected theoretical values (mean, stdev, percentiles, t-statistics, CIs), and assert
  against them with tight epsilon tolerances.
- Status output is validated with regex parsing against known-schema output strings.
- Long-running validation tests (`_bench_long_test`) cross-check benchmark runner output against
  raw-latency measurements.
- Panic paths for recording-unit mismatch and zero-count execution are explicitly tested via
  `catch_unwind`.
- `fake_work` and `busy_work` latency calibration is tested across 7+ order-of-magnitude scales.

**Critical weaknesses**:
- 10+ fully public API entry points and methods have zero direct test coverage.
- Several documented `# Panics` paths lack any test that exercises them.
- The `Comp` test module requires `_experimental` but the experimental (Wilcoxon) methods are never tested.
- `PanicIfNeeded` — the crate's error-handling bridge — is completely untested.
- No integration/roundtrip test for the full `bench_run → BenchOut → Comp` pipeline.
- Doc-tests are all `no_run` (never executed).

---

## 1. Test Coverage Gaps

### 1.1 `bench_run::bench_run()` — HIGH

**Module**: `src/bench_run.rs`

**Gap**: The simplest, most user-facing entry point `pub fn bench_run(f, exec_run_length) -> BenchOut` has
no test. Both `bench_run_arg_cfg` and `bench_run_with_status_arg_cfg` are tested, but the default-configured
version that users encounter first is not.

**Why it matters**: This is the function shown in the crate's doc-test quick-start. If it breaks (e.g. if
`Default::default()` for `BenchCfg` changes), no test catches it.

**Recommendation**: Add a test in `bench_run::simple_tests`:
```rust
#[test]
fn test_bench_run_default() {
    let out = bench_run(|| (), RunLength::Count(5));
    assert_eq!(out.n(), 5);
}
```

### 1.2 `bench_run::bench_run_with_status()` — HIGH

**Module**: `src/bench_run.rs`

**Gap**: `pub fn bench_run_with_status(f, exec_run_length) -> BenchOut` is not tested.

**Recommendation**: Add a simple test analogous to the `bench_run_with_status_arg_cfg` tests.

### 1.3 `bench_run::bench_run_x()` — HIGH

**Module**: `src/bench_run.rs`

**Gap**: `pub fn bench_run_x(cfg, f, exec_run_length, s) -> BenchOut` is not tested directly for K=1.
The K=2 version via `multi::bench_run_x` is tested in the status module, but the single-closure
convenience wrapper is not independently tested.

**Recommendation**: Add a test in `bench_run::simple_tests` that passes a `StringWriter`-based
`DefaultStatus` and validates the output.

### 1.4 `BenchOut` zero-sample panic paths — HIGH

**Module**: `src/bench_out.rs`

**Gap**: `BenchOut::mean()`, `stdev()`, `median()`, `mean_ln()`, `stdev_ln()`, `student_ln_t()`,
`student_ln_p()`, `student_ln_ci()`, `student_median_ci()`, `student_ln_test()` all have documented
`# Panics` paths when `panic_on_error() == true` and the sample is empty or too small. Only the
status test at `bench_run::status::test_0_10_0_0` exercises a zero-count code path (via the runner),
but no test directly calls these `BenchOut` methods on an empty sample.

**Why it matters**: If the `.aok().panic_if_needed(...)` chain breaks (e.g., `PanicIfNeeded` semantics
change, or `AokValue` behavior changes in `basic_stats`), these silently return NaN/tainted values
when they should panic.

**Recommendation**: Add a test:
```rust
#[test]
fn test_bench_out_mean_panics_on_empty() {
    let cfg = BenchCfg::default().with_panic_on_error(true);
    let out = BenchOut::from_iter(&cfg, std::iter::empty());
    let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| out.mean()));
    assert!(result.is_err(), "expected panic on empty sample");
}
```
Repeat for `stdev()`, `mean_ln()`, `stdev_ln()`, and `student_ln_t(0.0)` with different min-sample
requirements. The `student_*` methods require `n_ln > 1` — test with a single observation too.

### 1.5 `PanicIfNeeded` trait — HIGH

**Module**: `src/bench_cfg.rs`

**Gap**: The `PanicIfNeeded` extension trait is the crate's error-handling bridge, used pervasively
in `BenchOut` and `Comp` (`.panic_if_needed(panic, msg)`). It has zero tests.

**Why it matters**: This trait is the sole mechanism controlling whether the library panics or returns
NaN on error. It is defined as a trivial blanket impl over `AokValue`, but any regression in its
behavior affects every statistical method in the crate.

**Recommendation**: Add a test:
```rust
#[test]
fn test_panic_if_needed() {
    use crate::PanicIfNeeded;
    use basic_stats::aok::AokValue;

    // Should not panic on non-tainted value
    let val: f64 = 42.0;
    assert_eq!(val.panic_if_needed(true, "msg"), 42.0);

    // Should not panic when panic=false even if tainted
    let nan = f64::NAN;
    assert!(nan.panic_if_needed(false, "msg").is_nan());

    // Should panic when panic=true and tainted
    let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
        let _ = f64::NAN.panic_if_needed(true, "expected panic");
    }));
    assert!(result.is_err(), "expected panic on tainted value");
}
```

### 1.6 `Comp` Wilcoxon methods entirely untested — HIGH

**Module**: `src/comp.rs`

**Gap**: `Comp::wilcoxon_rank_sum_w()`, `wilcoxon_rank_sum_z()`, `wilcoxon_rank_sum_p()`,
`wilcoxon_rank_sum_test()` are gated behind `_experimental` and have no tests. The test module
also requires `_experimental`, but it only tests the Welch methods — the Wilcoxon methods are
never exercised.

**Why it matters**: These methods use `RankSum::from_iters_with_counts()` which has its own error paths
(empty sample, too many ties). The `Comp::rank_sum()` private helper has a documented `.panic_if_needed()`
path. If a user enables `_experimental` and calls these, there's no test coverage.

**Recommendation**: Add test cases in `comp::test` that construct two `BenchOut` instances and exercise
all four Wilcoxon methods, verifying against expected reference values or at minimum checking that they
return finite values and don't panic on well-formed data.

### 1.7 `BenchOut::iter_with_counts()` and `iter_flat()` — MEDIUM

**Modules**: `src/bench_out.rs` (and `src/multi/bench_out.rs` for K>1)

**Gap**: Both public methods returning iterators over histogram data are not tested.

**Why it matters**: These are the primary ways to access raw latency data iteratively. The `FlatIterator`
helper has non-trivial logic (maintaining state across value-count tuples). A regression could silently
produce wrong counts or skip values.

**Recommendation**:
```rust
#[test]
fn test_iter_with_counts() {
    let cfg = BenchCfg::default();
    let out = BenchOut::from_iter(&cfg, [Duration::from_millis(1), Duration::from_millis(1), Duration::from_millis(2)].into_iter());
    let pairs: Vec<_> = out.iter_with_counts().collect();
    assert_eq!(pairs.len(), 2); // two distinct values
    // First value=1ms, count=2; Second value=2ms, count=1
}

#[test]
fn test_iter_flat_count() {
    let cfg = BenchCfg::default();
    let out = BenchOut::from_iter(&cfg, [Duration::from_millis(1), Duration::from_millis(2)].into_iter());
    assert_eq!(out.iter_flat().count(), 2);
}
```

### 1.8 `BenchOut<K>::comp()` and `BenchOut<K>::flatten()` — MEDIUM

**Module**: `src/multi/bench_out.rs`

**Gap**: `BenchOut<2>::comp()` returns a `Comp` but is never tested. `BenchOut<1>::flatten()` is
not tested either.

**Why it matters**: `comp()` is a key user-facing method for the K=2 case, enabling direct comparison.
`flatten()` unwraps the K=1 wrapper — a regression could break the ergonomic path from multi to single.

**Recommendation**: Add a test that constructs K=2 output and validates `comp()` returns a correctly
configured `Comp`. Add a test that calls `flatten()` and verifies the inner values match.

### 1.9 `fn_executions_per_milli()` and `ltn_src_executions_per_milli()` — MEDIUM

**Module**: `src/latency.rs`

**Gap**: The standalone functions `fn_executions_per_milli()` and `ltn_src_executions_per_milli()`
are not directly tested. `BenchCfg::fn_execs_per_milli()` is tested indirectly (asserts `is_finite()`),
but the underlying `ltn_src_execs_per_milli` is not.

**Why it matters**: The `ltn_src_executions_per_milli` function has non-trivial logic (iterates a `LatencySrc`,
handles time-based and count-based budgets). A regression in calibration could cause benchmarks to
overrun or underrun their targets.

**Recommendation**: Add a test that verifies `fn_executions_per_milli(|| {}, RunLength::Count(10))`
returns a finite positive value. Add a test for `ltn_src_executions_per_milli` with a known-quantity
iterator.

### 1.10 `summary_stats::summary_stats()` panic path — MEDIUM

**Module**: `src/summary_stats.rs`

**Gap**: The function has a documented panic for n==0 when `panic_on_error() == true`, but this
path is untested.

**Recommendation**: Add a test:
```rust
#[test]
fn test_summary_stats_panics_on_empty() {
    use crate::summary_stats;
    let cfg = BenchCfg::default().with_panic_on_error(true);
    let out = BenchOut::from_iter(&cfg, std::iter::empty::<Duration>());
    let result = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| summary_stats(&out)));
    assert!(result.is_err(), "expected panic on empty sample");
}
```

### 1.11 `BenchOut::reset()` and `BenchOut<K>::reset()` — MEDIUM

**Module**: `src/bench_out.rs`, `src/multi/bench_out.rs`

**Gap**: Both `#[doc(hidden)]` `reset()` methods are untested.

**Why it matters**: These are used internally and by `bench_diff`. A regression could silently corrupt
benchmark state during reuse.

**Recommendation**: Quick test that populates a `BenchOut`, calls `reset()`, and verifies `n() == 0`.

### 1.12 `Comp::mean_diff_f1_f2()` with empty samples — LOW

**Module**: `src/comp.rs`

**Gap**: The panic path for `mean_diff_f1_f2()`, `mean_diff_ln_f1_f2()`, `ratio_medians_f1_f2_from_lns()`
when one or both samples are empty and `panic_on_error() == true` is untested. These chain through
`BenchOut::mean()` etc. but the `Comp` wrapper adds no additional testing.

**Recommendation**: Low priority if the underlying `BenchOut` empty-sample tests are added.

### 1.13 `DefaultStatus` and `NoStatus` direct tests — LOW

**Module**: `src/status.rs`

**Gap**: `NoStatus` is used as the no-op default in `bench_run_arg_cfg` but never tested directly.
`DefaultStatus` is tested indirectly via the regex-based status tests.

**Why it matters**: Low. The status regex tests already exercise `DefaultStatus` output. `NoStatus`
is trivial (returns `None`).

### 1.14 `LatencySrc1` and `LatencySrc2` direct tests — LOW

**Module**: `src/multi/latency_src.rs`

**Gap**: Both `LatencySrc` implementations are only tested through `bench_run_x` integration tests.

**Why it matters**: The implementations are trivial (one-liner `next()` bodies). Low priority, but a
regression would be caught by integration tests.

---

## 2. Test Anti-Patterns

### NO! 2.1 Status tests depend on brittle regex pattern — MEDIUM

**Location**: `src/bench_run.rs:status` and `src/multi/bench_run.rs:status`

**Problem**: Status output validation depends on a precise multi-line regex:
```rust
r"Warming up for \(approx.\) (\d+) millis: (\d+) of \(approx.\) (\d+) executions.\nExecuting bench_run for \(approx.\) (\d+) millis: (\d+) of \(approx.\) (\d+) executions."
```
This regex is fragile: any change to the formatting string in `DefaultStatus` will silently cause
all 6+ status tests to fail with an obscure "no captures in regex" panic.

**Impact**: Every status-related test fails if the format string changes, creating a maintenance
burden that discourages format improvements. The format string is in a different module
(`src/status.rs`) and the test doesn't share a reference to it.

**Recommendation**: Extract the format string or its key tokens into a shared constant, or make the
regex less brittle by using looser patterns (e.g., `Warming up for.*(\d+).*millis.*(\d+).*of.*(\d+)`
instead of matching the exact sentence structure).

### NO! 2.2 `println!`-debugging without meaningful assertions — MEDIUM

**Location**: Multiple test modules (`bench_run::long::validate`, `bench_run::status`,
`multi::bench_run::long::validate`, `multi::bench_run::status`)

**Problem**: Several test helper functions (`run` in validate modules, `run_test` in status modules)
emit extensive `println!` diagnostics but only assert a single relation at the end. The diagnostic
output is useful for debugging but creates noise in test output and cannot be validated by CI.
Several assertions are redundant (e.g., checking `raw_mean` vs `out_mean` with `rel_approx_eq_dur`
when all branches are identical except epsilon).

**Impact**: If a test fails, the logs are helpful; but passing tests generate significant output
that can mask real issues. The test helpers are also complex (50+ lines with capture closures) which
makes failures harder to diagnose than smaller, more targeted tests.

**Recommendation**: Split large validation tests into smaller focused assertions. Remove `println!`
calls that merely print values that are then asserted (the test harness already shows failed
assertions). Consider `#[cfg_attr(not(feature = "_bench_long_test"), ignore)]` instead of
feature-gating to allow running specific subsets.

### 2.3 `test_0_10_0_0` uses `EPSILON = f64::NAN` — LOW

**Location**: `src/bench_run.rs:376`, `src/multi/bench_run.rs:704`

**Problem**: The zero-count panic test sets `const EPSILON: f64 = f64::NAN` which is never actually
used (the test expects a panic before any assertion that would use it). This is confusing — anyone
reading the test wonders why `run_test` is called with a NaN epsilon.

**Impact**: Misleading. The epsilon parameter suggests it's relevant when it isn't, since `run_test`
will panic before reaching any assertion that uses it.

**Recommendation**: Remove the `EPSILON` constant entirely and pass a dummy value (e.g. `0.0`),
or better, inline the panic-catching logic directly and avoid calling `run_test` with meaningless
parameters.

### 2.4 Comp test requires `_experimental` but doesn't test experimental methods — HIGH

**Location**: `src/comp.rs:366-368`

**Problem**: The test module is gated on `#[cfg(feature = "_experimental")]`, but the tests inside
only exercise the non-experimental (Welch) methods. The Wilcoxon methods — the sole reason
`_experimental` is required — have no test coverage at all. This means:
- Tests run only when `_experimental` is enabled, but don't test the experimental features.
- Tests don't run in configurations without `_experimental`, even though the code they test
  (Welch methods, `Comp::new`, medians/ratios) is not experimental.

**Impact**: Tests for the core `Comp` functionality are unnecessarily gated. The experimental
`_experimental` Wilcoxon code is untested despite the gate.

**Recommendation**: Split the test module: gate core `Comp` tests on `_test` alone (they test
Welch code which is not experimental), and add a separate `#[cfg(feature = "_experimental")]`
submodule for Wilcoxon tests.

### NO! 2.5 Timing-dependent tests have implicit quality-of-service assumptions — MEDIUM

**Location**: `fake_work` and `busy_work` tests, validation tests

**Problem**: `fake_work` tests assume `thread::sleep(1ns)` completes quickly enough to measure
with `EPSILON=2.0` (200% tolerance). Status tests assume benchmark counts/durations match
estimates within tight epsilons. Validation tests assume `BusyWork` with microsecond targets
produces stable latencies. All of these are inherently timing-dependent and can fail on
loaded CI systems or different hardware.

**Impact**: Flaky CI — tests may pass locally but fail on constrained runners.

**Recommendation**: 
- Mark timing-sensitive tests with `#[ignore]` and add documentation explaining when to run them.
- For status tests, use looser epsilon tolerances for sub-millisecond targets.
- Document that `fake_work`/`busy_work` timing tests are best-effort and run with `cargo test -r`.

### YES! 2.6 Redundant tests across multi module — LOW

**Location**: `multi/bench_run.rs:long` replicates `bench_run.rs:long` with K=1 and K=2

**Problem**: The `multi::bench_run` module has its own long/status/simple_tests that test both
K=1 and K=2 paths. The non-multi `bench_run` module duplicates the K=1 testing for every
combination of parameters (with_status/without_status, millis/micros, etc.).

**Impact**: High maintenance burden — every change to test parameters must be replicated in both
modules. 4 validate sub-modules × 2 test cases each in both non-multi and multi = 16 test functions
doing essentially the same thing.

**Recommendation**: The non-multi `bench_run` tests could be reduced to just testing the wrapping
logic (they delegate to `multi` internally). Keep the multi tests as the source of truth for
benchmark validation.

---

## 3. Structural / Organizational Issues

### 3.1 Doc-tests are all `no_run` — HIGH

**Location**: `src/lib.rs` (2 doc-tests)

**Problem**: Both doc-tests use ````rust,no_run````, meaning they are never compiled or executed.
Users copying the quick-start code may find it doesn't compile or behaves differently.

**Why it matters**: The doc-tests are the first code a user sees. If they are not verified, they
can silently become stale or incorrect.

**Recommendation**: Mark at least the first doc-test as ````rust```` (compiled and run) instead of
`no_run`. If runtime is a concern (the benchmark runs for real), consider a shorter workload:
```rust
/// ```rust
/// use bench_utils::{bench_run, BenchCfg, RunLength};
/// let out = bench_run(|| {}, RunLength::Count(5));
/// assert_eq!(out.n(), 5);
/// ```
```

### 3.2 No `tests/` integration tests — MEDIUM

**Structure**: All tests are inline in `src/`. There are no integration tests.

**Why it matters**: Integration tests exercise the crate as an external consumer would, testing
only the public API through the crate's published interface. Inline tests have access to
`pub(crate)` and `#[doc(hidden)]` items, which means they can pass where an external user
would fail.

**Recommendation**: Add one or more integration tests in `tests/` that:
- Exercise the full `bench_run → BenchOut → Comp` pipeline.
- Test `test_support` utilities through public API only.
- Verify that the example from the crate-level doc-test actually works.

### YES! 3.3 Feature-gating for tests is overly granular — LOW

**Structure**: Tests are gated on `_bench_long_test` > `_bench` > `_test` > `_test_support`.

**Why it matters**: It's impossible to run "all non-long tests" with a single cargo command.
`./test.sh` needs two separate commands for `_test` and `_bench` tests. `_test` and `_bench`
both include `_test_support`, but `_bench` also includes `busy_work` and `criterion`, which
are unnecessary for the simple tests that only use lognormal generators.

**Recommendation**: Consider simplifying: `_test` could imply `_bench` for test runs (or vice versa).
The `_test` feature (which currently only means `_test_support`) could be merged into `_test_support`
since nothing depends on `_test` alone.

### YES! 3.4 `default` feature not sufficient for test compilation — LOW

**Structure**: Tests require additional features beyond `default`. `cargo test --lib` with
default features fails because test code depends on `_test_support`/`_bench` features.

**Why it matters**: New contributors running `cargo test` out of the box get confusing compilation
errors.

**Recommendation**: Document this clearly in the README and `AGENTS.md` (already done partially).
Consider adding a `[dev-dependencies]`-only resolution that enables test features automatically
when building tests (though this has complex interactions with the current feature system).

### 3.5 `env_logger::try_init()` in tests may interfere across tests — LOW

**Location**: `src/multi/bench_run.rs:266`, called in long validation test helper `run()`

**Problem**: `env_logger::try_init()` sets a global logger. If called from multiple tests running
in parallel, the second call returns `Err` (already initialized). This is silently ignored via
`_ = env_logger::try_init()`, but means test ordering matters for log output behavior.

**Impact**: Minimal (the `_ =` pattern handles it), but could mask initialization issues.

**Recommendation**: Move to a single `#[ctor]`-style initialization or use `env_logger::try_init()`
in a shared test helper. Alternatively, remove `env_logger` from test code since it's not
essential to test correctness.

---

## 4. Recommended Actions (Priority Order)

### P0 — Fix immediately (correctness/panic paths)

1. **Add empty-sample panic-path tests for `BenchOut::mean()`, `stdev()`, `mean_ln()`, `stdev_ln()`,
   `student_ln_t()`, and `student_ln_p()`**. These are documented `# Panics` paths with zero coverage.
   A regression here could cause silent NaN propagation instead of panics.

2. **Add tests for `PanicIfNeeded` trait**. The crate's error-handling contract is guaranteed by this
   trait; it needs at least basic positive/negative case coverage.

3. **Separate Comp core tests from `_experimental` gate**. Move Welch tests to `#[cfg(feature = "_test")]`
   (no `_experimental` required) so they run in standard test configurations. Add separate
   `#[cfg(feature = "_experimental")]` submodule for Wilcoxon tests.

### P1 — Important (untested public API)

4. **Add tests for `bench_run()` and `bench_run_with_status()`**. The two simplest entry points are
   untested. Add count/duration basic tests in `bench_run::simple_tests`.

5. **Add tests for `BenchOut::iter_with_counts()` and `iter_flat()`**. These are public iteration
   methods with non-trivial internal logic (`FlatIterator` state machine).

6. **Add tests for `BenchOut<K>::comp()` and `BenchOut<K>::flatten()`**. K-arity convenience methods
   are untested.

7. **Add tests for `fn_executions_per_milli()` and `ltn_src_executions_per_milli()`**. Calibration
   functions with complex budget logic have no direct tests.

8. **Test `summary_stats::summary_stats()` panic path on empty sample**.

### P2 — Quality (anti-patterns, brittleness)

9. **Replace brittle regex matching in status tests** with shared format constants or looser patterns.
   Currently a format string change in `status.rs` breaks every status test with an opaque error.

10. **Clean up `test_0_10_0_0` panic tests**: remove `EPSILON = f64::NAN` constant, either inline
    the panic-catching logic or pass a dummy value.

11. **Make doc-tests actually run**: change at least the first crate-level doc-test from `no_run`
    to a compilable+executable short test.

### P3 — Structural improvements

12. **Reduce duplication between `bench_run::long` and `multi::bench_run::long`**: Since the
    non-multi functions are wrappers around multi functions, the K=1 validation tests in
    `bench_run::long` are redundant with `multi::bench_run::long::without_status1` and
    `multi::bench_run::long::with_status1`. Keep multi tests as canonical; simplify non-multi.

13. **Add integration test in `tests/`**: Create `tests/bench_run_integration.rs` with a
    simple roundtrip test that external consumers would write.

14. **Add `#[ignore]` documentation for timing-sensitive tests**: Mark tests that depend on
    specific timing behavior with `#[ignore]` and a comment explaining when to run them
    (release mode, dedicated hardware).

---

## 5. Approved Actions

### Batch 1
  1. Implement the recommendations for all HIGH and MEDIUM items, except items I prefixed with "NO!".
  2. Implement just the recommendations for LOW items which I prefixed with "YES!".
