# Recap of activities, 2026-09-18 to 2026-10-16

Prepared 2026-12-04 on resuming work after a seven-week break.

## Sources

- Git history of branch `new-statistical-methods` (commits `e3b0bc6` through `77292f0`).
- The two Claude Code session transcripts from that period: 2026-10-12 (`2ce81996…`) and 2026-10-15 (`88535039…`), under `~/.claude/projects/-workspaces-bench-utils/`.
- `_todo/TODOs.md` (untracked, last modified 2026-10-16 12:41 EDT).
- `reference/archive/Warm_up_considerations-20261012.md`.

The last code commit was `77292f0` on 2026-10-16. Nothing was committed between then and 2026-12-04, when `f35b611` moved files into `reference/` and `reference/archive/`.

## Context going in

The branch `new-statistical-methods` is 50 commits ahead of `main` (`ca711c8`) and has not been merged. Most of those commits are from July 2026, when you:

- built the batching-bias-corrected robust estimators (`BenchOut::median_rob`, `mean_rob`, Rousseeuw–Croux Q_n, S-hat), backed by the analyses now in `reference/`;
- changed `BenchCfg::DEFAULT_RECORDING_UNIT` to `LatencyUnit::sub_sec(11)` (2026-07-22);
- recalibrated `BusyWork` (SHA-256) and added `examples/mean_and_median_estimates.rs` and `examples/q_resolution_analysis.rs`;
- added the `whitepaper` and `grill-me` skills (2026-07-23/24).

Work then paused from 2026-07-24 to 2026-09-18.

## What was done

### 1. Housekeeping (2026-09-18 to 2026-10-02)

- `e3b0bc6` (09-18): updated the license and the `.claude/agents/*` files.
- `4bdb2b8` (10-01): aligned the devcontainer with `ev-cost-recovery`, without the GUI, and removed the old devcontainer and setup files.
- `a5d1b4a` (10-02): reorganized `reference/`. `Optimum_estimators_of_mean_and_median-20260717.md` became the canonical file and `Fable-edited-…` became a symlink to it. The `Google_*` power-function notes and `Prompt_Statistical_hypothesis_tests-20260723.md` moved to `reference/archive/`. `src/lib.md` was updated.

### 2. Clock overhead and batch sizing (2026-10-03 to 2026-10-11)

- `48b8df2` (10-03): fixed an error message in `src/bench_out.rs`. The unit test `bench_out::test::test_stdev_panics_on_empty` still expects the old wording (see §6).
- `5797888`, `b2b174e` (10-03/04): added `bench_run::overhead()` and `bench_run::overhead_x(exec_count, groups)`. Both estimate the clock overhead of `bench_run` by benchmarking a no-op, and `examples/bench_run_overhead.rs` was reworked to match. "Clock overhead" is defined as the time between the two clock reads around each timed execution or batch.
- `a08c88b` (10-11): added `bench_run::suggested_batch_size(rough_latency, overhead, tolerance) = overhead / (rough_latency × tolerance)`. This is the batch size `B` for which `overhead / (rough_latency · B) = tolerance`.

### 3. `BusyWork` (SHA) calibration study (2026-10-12; session `2ce81996`)

Commits `8616fe0`, `093903c`, `52e26b7`, `7f0a5c8`, `06fe36a`.

- **Why `busy_work_sha` tests took 2–3 s each:** the per-test fixed costs were the `overhead()` warm-up (1000 ms), the preliminary-calibration warm-up (500 ms) and the tests' own warm-up (500 ms).
- **Calibration changes:** `Calibration` gained an `overhead` field, and calibration sizes its batch with `suggested_batch_size`. `TOLERANCE` was settled at `0.005`. You asked about both 0.05 and 0.005.
- **New test module `validate_proportionality`:** it checks that latency is proportional to effort, using a ratio of robust means. You argued that `mean_rob` is the right statistic here, rather than `ratio_medians_f1_f2_rob`, because the mean of batch means is unbiased whatever the batch size. The session agreed.
- **Findings:**
  - Latency is only approximately proportional to effort. Per-unit cost was 27.4–28.9 ns when calibrated at effort 1 and 26.2–26.8 ns at efforts ≥ 3,597. That fits a fixed per-call cost of about 1 ns, about 2.5% of one unit. The sign of the deviation at small efforts differed between the test binary and a scratch binary.
  - The large misses come from CPU level shifts (about 25.2 ↔ 28.8 ns per unit) between calibration and use, which no calibration design can remove. A run under the `performance` CPU governor was proposed as a diagnostic and was not done.
  - Raising `ITER_EFFORT` from 1 to about 1000 roughly halved the typical error in a small experiment but did not improve the tail. You judged the evidence not compelling, and `ITER_EFFORT` stayed at 1.
- **Documentation:** the docs of `Calibration`, `latency_for_effort` and `effort_for_latency` now state that latency is only approximately proportional to effort and that the achieved latency is typically within a few percent of the target.
- **Warm-ups:** these were reduced to 100 ms (`06fe36a`) on cold-start evidence: the no-op settled within 20 ms and the SHA work within 10–20 ms. The rationale is recorded in `reference/archive/Warm_up_considerations-20261012.md`, with a comparison against Criterion's 3 s default. **Caveat:** the commit message says `bench_run::overhead` was reduced, but only `overhead_x`, `BusyWork::WARMUP_MILLIS` and `tcommon::WARMUP_MILLIS` changed. The public `overhead()` still uses `with_warmup_millis(1000)` (`src/bench_run.rs:203`).

### 4. Batched execution status reporting (2026-10-15; session `88535039`; commit `529af0f`)

- **Bug:** with batching, the main-phase status line paired a batch count `i` with an execution count `est_count`, for example "200 of (approx.) 2200 executions". `main_est_time` was off by the same factor `bsz`. Updates also came `bsz` times less often than configured. Warm-up looked right only because its time-based `est_count` was computed from a batch rate.
- **Fix:** everything is now reported in executions. `execute` calls `exec_status(i * bsz)` and converts the status interval with `status_count.div_ceil(bsz)` (`src/multi/bench_run.rs:37,69`). Estimates are taken from an executions-per-second rate. Short estimated times (< 10 ms) are displayed in fractional millis (`src/status.rs:135`).
- **Tests:** added `multi::bench_run::…::status1::test_batched_1_10_1_400`. `tests/bench_run_validate.rs` was substantially rewritten: `FnsSrc` now exposes `batch_sz()` and `base_tgt_ltncy()` and uses `suggested_batch_size` and `Calibration`.

### 5. "Iterations vs. executions" cleanup (2026-10-16; commit `77292f0`, no session transcript)

- Terminology is now consistent. An *iteration* is one item from a `LatencySrc` (a batch). An *execution* is one call of the target function. `RunLength` docs now say "executions".
- `dev_support::batched_run_length` was renamed `batched_iters_run_length`. `BenchCfg::execs_per_sec_budget` was renamed back to `iters_per_sec_budget`, and `execs_per_sec` now logs both rates.
- New test `BenchCfg::test::test_src_execs_per_sec_batched`.
- Removed `latency::median_batch_latency` and deleted `src/load/busy_work_simple.rs`. `busy_work_sha` is now the only `BusyWork`.
- `_todo/TODOs.md` was updated the same day.

### 6. State at the end of the period

- `./check.sh` passes, re-verified 2026-12-04.
- `bench_out::test::test_stdev_panics_on_empty` fails. It expects the panic substring "number of recorded values is zero" but gets "number of recorded values is less than 2: …". This was noted on 2026-10-15 and is still failing on 2026-12-04.
- `cargo nextest` is not installed in the container, so `./test.sh` cannot run there. Use `cargo test -r --lib --features _ALL_NON_TEST,_test`.

## Earlier material now in `reference/archive/`

The `_nogit` files moved on 2026-12-04 are mostly from May–June 2026, before the July statistics work. They are prompts and reports on: test-gap elaborations (05-11), `comp_aok` and `remove_aok` (05-17, 06-09), status-test diagnoses (05-22, 05-28), removing `reporting_unit` (05-25), `usize`→`u64` (05-29), coverage (05-30), a `curl` failure analysis by several models (06-02), divide-by-zero sites (06-09), the test-improvement plan (06-08) and finite `LatencySrc` edge cases (06-10). The work they describe is reflected in the "Done" section of `_todo/TODOs.md`.
