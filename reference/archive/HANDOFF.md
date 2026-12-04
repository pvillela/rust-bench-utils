# HANDOFF — bench_utils

Last updated 2026-12-04. Read this together with `AGENTS.md`, which covers build, test, features and architecture. This file does not repeat it.

## Where things stand

- **Branches:** `HEAD` is `aicode`, which points to the same commit as `new-statistical-methods` (`f35b611`; pushed to `origin`). `new-statistical-methods` is 50 commits ahead of `main` (`ca711c8`) and has not been merged. It holds all the robust-estimator work from July 2026 and the October 2026 work.
- **Last code change:** `77292f0` (2026-10-16). Work paused from then until 2026-12-04.
- **History:** see `reference/archive/Recap-activities_2026-09-18_to_2026-10-16.md` for what was done and why.
- **Build:** `./check.sh` passes as of 2026-12-04.
- **Tests:** `cargo nextest` is not installed in the devcontainer, so `./test.sh` fails there. Use `cargo test -r --lib --features _ALL_NON_TEST,_test [-- <name>]`.

## Uncommitted changes, 2026-12-04

The datestamp renames are staged with `git mv` and not committed. All files in `reference/` and `reference/archive/` now carry a `-YYYYMMDD` suffix giving the date of their last content change:

- Git-tracked files: the date of the last commit that changed the content. Pure renames are ignored.
- Three files whose identical untracked copies in `analysis/` have earlier, individual mtimes use the copy's date: `Assessment_Criterion_vs_median_of_means` 0714, `Assessment_Improved_Estimators` 0714 and `Mean_check_threshold_calibration` 0723. The `analysis/` mtimes of 2026-07-13 20:58 were ignored because many files share that time, which points to a bulk copy.
- Files moved from `_nogit`: the OS mtime as a US Eastern date. Two of them fall on the previous day compared with UTC: `Prompt-fix_validate_latency_overhead` 0509 and `Report-code_seek-Explain why test \`multi::…` 0528.
- `Fable-edited-Optimum_estimators_of_mean_and_median-20261002.md` is a symlink, dated to when it became one. It was re-pointed from an absolute host path to the relative `Optimum_estimators_of_mean_and_median-20260717.md`.
- `Prompt-20261204.md` was already datestamped and was left alone.

## Known issues and loose ends

1. **Failing unit test:** `bench_out::test::test_stdev_panics_on_empty` expects the panic substring "number of recorded values is zero", but `src/bench_out.rs:407` now panics with "number of recorded values is less than 2: …". The message probably changed in `48b8df2`. Either the test or the message needs updating.
2. **`overhead()` warm-up:** commit `06fe36a` says the warm-up for `bench_run::overhead` was cut to 100 ms, but `pub fn overhead()` still uses `with_warmup_millis(1000)` (`src/bench_run.rs:203`). Only `overhead_x`, `BusyWork::WARMUP_MILLIS` and `tcommon::WARMUP_MILLIS` changed. Decide whether to align it. The rationale is in `reference/archive/Warm_up_considerations-20261012.md`.
3. **References to renamed docs:** these were updated to the datestamped names on 2026-12-04, in `src/`, `examples/`, `reference/` and `reference/archive/`. References that pointed into `analysis/` now point to the tracked copies in `reference/`. What remains:
   - `reference/Mean_check_threshold_calibration-20260723.md` links to `analysis/Mean_check_threshold_calibration_data.txt`, and `reference/Histogram_vs_Vec_sample_storage-20260722.md` links to `analysis/bench_run_overhead.txt`. Neither file is tracked in git, so these links work only on your machine.
   - `.claude/skills/whitepaper/SKILL.md:108` mentions `Assessment_Improved_Estimators.md` as an example of how to cite a document. It is not a link and was left unchanged.
   - Three over-long `println!` lines (336, 337 and 350) in `src/test_support/mean_check_calibration.rs` are not rustfmt-clean. This predates the link updates and was left as is.
4. **`BusyWork` accuracy:** CPU level shifts of about 25.2 ↔ 28.8 ns per unit cause occasional 5%-tolerance failures in `busy_work_sha::validate_latency`. A diagnostic run under the `performance` governor was proposed and not done. The governor must be set on the host, for example with `sudo cpupower frequency-set -g performance`. `validate_proportionality` at n = 3600 uses only 50 samples, and raising it to 200 was suggested.
5. **`TODOs.md`:** the open list is in `_todo/TODOs.md`, which is untracked (last edited 2026-10-16). Items at the top:
   - review the validation tests;
   - clean up the public API and doc comments;
   - look for `u64`s that could become `usize`/`u32`;
   - decide whether batch means are recorded with counts or as single observations;
   - lib-level docs on panics and `black_box`;
   - improve coverage of `busy_work`;
   - port `bench_diff` validations to `duo` and deprecate `bench_diff`.

## Conventions worth knowing

- **Iteration vs. execution:** an *iteration* is one `LatencySrc` item (one batch). An *execution* is one call of the target function. User-facing counts, `RunLength` and status lines are in executions.
- **Statistic for ratio tests:** prefer `mean_ratio_f1_f2_rob` over the median-based ratios, because the mean of batch means is unbiased whatever the batch size.
- **Batch sizing:** use `suggested_batch_size(rough_latency, overhead().median_r(), tolerance)` with tolerance 0.005 to size batches in validations.
- **Untracked working dirs:** `analysis/` holds analysis drafts and their originals (read-only files). `_nogit` is a symlink to `/home/pvillela/DEV/_nogit/bench_utils` on the host and may be dangling in the container. `_todo/` holds the TODO list. All three are gitignored.
- **User rules:** follow the user's rules in `~/.claude/CLAUDE.md` and `~/.claude/docs/action-rules.md`. Use literal paths, confirm before irreversible actions, and don't run `./validate.sh` or the benchmark scripts unless asked.
- **Analytical documents:** invoke the `whitepaper` skill for analysis or assessment documents.
