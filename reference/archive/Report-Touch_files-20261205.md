# Report: resetting modification times in `reference/`

Prepared 2026-12-05 in response to `Prompt_Touch_files-20261205.md`.

I reset the modification times of 42 files in `reference/` and `reference/archive/`. Only timestamps changed: no file content and no git state. Every file's date in Toronto time now matches its name's date suffix, and all the ordering rules hold except the four listed under "Rules that couldn't be fully met".

## Why the times needed resetting

On 2026-12-04 at 17:26:42 EST, `git checkout new-statistical-methods` wrote out the files under their names from before the datestamp renames. At 17:26:45, `git merge aicode` (a fast-forward to `0674ecc`) replaced them with the datestamped files. Git doesn't store mtimes, so every file it wrote got 17:26:45 EST (22:26:45 UTC).

## Where each file's timestamp came from

Git records only when a change was committed, not when a file was last edited. Commit times are therefore stand-ins: the real last edit was at or before the commit.

1. **Files in git before `f35b611`** (most of `reference/`, plus `Prompt_Statistical_hypothesis_tests`): the author date of the last commit that changed the file's content. I ignored the two Dec 4 commits that only renamed files (`19edb08`) or updated links to the new names (`0674ecc`). These are commit times, not mtimes.
2. **Three files with identical copies in `analysis/`** (`Assessment_Criterion_vs_median_of_means`, `Assessment_Improved_Estimators`, `Mean_check_threshold_calibration`): the copy's mtime, which is a real mtime.
3. **Files moved from `_nogit`:** their real mtimes. Git never had these, because the files were first committed in `f35b611` on 2026-12-04. The Claude Code session of 2026-12-04 listed their mtimes at 16:55 UTC, before the checkout and merge rewrote the files, and that listing survives in the session log `~/.claude/projects/-workspaces-bench-utils/a51b6563-6155-4538-9cc0-502f323a1de8.jsonl`. `_nogit` is a broken link in the devcontainer, so the log is the only remaining record.
4. **`HANDOFF.md` and `Recap-activities_2026-09-18_to_2026-10-16.md`:** the author date of commit `0674ecc` (2026-12-04 12:09:36 EST). That commit was amended up to 12:14:35, so the content may be up to five minutes newer. Neither the dates nor the order would change.
5. **`Prompt-20261204.md` and `Prompt_Touch_files-20261205.md`:** unchanged, because their mtimes are real.

The `Fable-edited-Optimum_estimators_of_mean_and_median-20261002.md` symlink got its own timestamp (`touch -h`), the time of commit `a5d1b4a` (2026-10-02 03:06:36 EDT). Its target was not touched.

## Changes made to satisfy the ordering rules

- **Same-time pairs:** where a file and a file it links to had the same time, the linking file was moved 1–2 s later:
  - `Optimum_estimators_of_mean_and_median` (+1 s) and `Reconciliation_notes_Contamination_vs_Optimum_mean_estimators` (+2 s), after `Assessment_Contamination_Robustness`. All three come from commit `d5cd681`.
  - `Default_recording_unit` (+1 s), after `Histogram_vs_Vec_sample_storage`. Both come from commit `068ef13`.
  - `HANDOFF.md` (+1 s), after the Recap.
- **Prompts saved after the reports they asked for:** each prompt was moved to 1 s before its earliest report.

  | Prompt | Original mtime | New mtime |
  |---|---|---|
  | `Prompt-remove_aok` | 2026-06-09 18:27:59 EDT | 18:14:29 |
  | `Prompt-latency_src_edge_cases` | 2026-06-10 11:05:45 EDT | 10:25:39 |
  | `Prompt-provide_a_detailed_diagnosis_for_curl_failure` | 2026-06-02 14:54:30 EDT | 10:08:31 |

  The curl prompt asks for "a detailed diagnosis" without naming a file. Its move assumes that the four `*curl_failure_analysis*` reports count as files it asked for. If they don't, it can go back to 14:54:30.

## Rules that couldn't be fully met

- **Links to the `Fable-edited…` symlink:** four July files link to it by name. They are counted as links to its target, `Optimum_estimators_of_mean_and_median-20260717.md`. Taken literally, they point at the symlink itself, which is dated 2026-10-02, so all four would break the ordering rule.
- **Four links still point to a later file:**
  - `Assessment_Contamination_Robustness`, `Optimum_estimators_of_mean_and_median` and `Reconciliation_notes_…` (all dated 0717) each link to the other two, so no order can put every file after the ones it links to. They are ordered as their `analysis/` copies were saved (Contamination, then Optimum, then Reconciliation). That leaves three forward links:
    - Contamination → Optimum
    - Contamination → Reconciliation
    - Optimum → Reconciliation
  - `Assessment_Improved_Estimators` (dated 0714) links to `Assessment_Contamination_Robustness` (dated 0717). It can't come after that file without breaking the date rule.

## Resulting timestamps (Toronto time)

| Timestamp | File |
|---|---|
| 2026-05-09 20:29:43 EDT | `archive/Prompt-fix_validate_latency_overhead-20260509.md` |
| 2026-05-11 18:38:55 EDT | `archive/Report-code_seek-Here are the detailed elaborations on each gap-20260511.txt` |
| 2026-05-17 08:37:22 EDT | `archive/Prompt-comp_aok-20260517.txt` |
| 2026-05-22 15:34:06 EDT | `archive/Report-code_seek-Explain why test_bench_run_with_status i-20260522.txt` |
| 2026-05-25 08:19:46 EDT | `archive/Report-code_seek-I want to remove the reporting_unit field-20260525.txt` |
| 2026-05-26 14:41:56 EDT | ``archive/Prompt-Create a test submodule in module `bench-20260526.txt`` |
| 2026-05-28 21:42:19 EDT | ``archive/Report-code_seek-Explain why test `multi::bench_run::vali-20260528.txt`` |
| 2026-05-29 18:44:30 EDT | `archive/usize to u64-20260529.txt` |
| 2026-05-30 12:27:36 EDT | `archive/Report-code_seek-iImplement test coverage reporting for this project-20260530.txt` |
| 2026-06-02 10:08:31 EDT | `archive/Prompt-provide_a_detailed_diagnosis_for_curl_failure-20260602.txt` |
| 2026-06-02 10:08:32 EDT | `archive/Report-code_seek-curl_failure_analysis-20260602.txt` |
| 2026-06-02 12:09:29 EDT | `archive/Report-omp_ds_flash-curl_failure_analysis-20260602.md` |
| 2026-06-02 14:57:56 EDT | `archive/Report-omp_ds_pro-curl_failure_analysis-v1-20260602.md` |
| 2026-06-02 14:58:00 EDT | `archive/Report-omp_ds_pro-curl_failure_analysis-v2-20260602.md` |
| 2026-06-08 15:09:00 EDT | `archive/Prompt-test_improvements-20260608.txt` |
| 2026-06-08 15:30:21 EDT | `archive/test-improvement-plan-20260608.md` |
| 2026-06-08 17:33:01 EDT | `archive/test-improvements-20260608.md` |
| 2026-06-09 16:06:06 EDT | `archive/Report-code_seek-div-by-zero-20260609.txt` |
| 2026-06-09 18:14:29 EDT | `archive/Prompt-remove_aok-20260609.txt` |
| 2026-06-09 18:14:30 EDT | `archive/Report-remove_aok-20260609.md` |
| 2026-06-10 10:25:39 EDT | `archive/Prompt-latency_src_edge_cases-20260610.md` |
| 2026-06-10 10:25:40 EDT | `archive/Report-omp_ds_flash-finite_latency_src-20260610.md` |
| 2026-06-10 11:11:29 EDT | `archive/Report-code_seek-finite_latency_src-20260610.md` |
| 2026-07-04 19:11:25 EDT | `Google_ Power_function_for_KS_test-20260704.md` |
| 2026-07-04 19:11:25 EDT | `Google_Welch_and_Student_t_test_power_functions-20260704.md` |
| 2026-07-04 19:11:25 EDT | `Google_Wilcoxon_rank_sum_test_power_function-20260704.md` |
| 2026-07-10 20:30:33 EDT | `Lognormal_distribution-20260710.txt` |
| 2026-07-13 13:20:27 EDT | `Equivalence_of_thresholds_based_on_CV_and_S_hat-20260713.md` |
| 2026-07-14 09:59:20 EDT | `Assessment_Criterion_vs_median_of_means-20260714.md` |
| 2026-07-14 11:00:47 EDT | `Assessment_Improved_Estimators-20260714.md` |
| 2026-07-17 19:03:07 EDT | `Assessment_Contamination_Robustness-20260717.md` |
| 2026-07-17 19:03:08 EDT | `Optimum_estimators_of_mean_and_median-20260717.md` |
| 2026-07-17 19:03:09 EDT | `Reconciliation_notes_Contamination_vs_Optimum_mean_estimators-20260717.md` |
| 2026-07-22 20:31:59 EDT | `Q_n_resolution_and_outlier_analysis-20260722.md` |
| 2026-07-22 20:33:46 EDT | `Histogram_vs_Vec_sample_storage-20260722.md` |
| 2026-07-22 20:33:47 EDT | `Default_recording_unit-20260722.md` |
| 2026-07-23 12:28:26 EDT | `archive/Prompt_Statistical_hypothesis_tests-20260723.md` |
| 2026-07-23 22:32:35 EDT | `Mean_check_threshold_calibration-20260723.md` |
| 2026-10-02 03:06:36 EDT | `Fable-edited-Optimum_estimators_of_mean_and_median-20261002.md` (symlink) |
| 2026-10-12 14:40:14 EDT | `archive/Warm_up_considerations-20261012.md` |
| 2026-12-04 11:49:47 EST | `archive/Prompt-20261204.md` (unchanged) |
| 2026-12-04 12:09:36 EST | `archive/Recap-activities_2026-09-18_to_2026-10-16.md` |
| 2026-12-04 12:09:37 EST | `archive/HANDOFF.md` |
| 2026-12-05 12:24:02 EST | `archive/Prompt_Touch_files-20261205.md` (unchanged) |

## Note

Git doesn't store mtimes, so a fresh clone or checkout will not reproduce these timestamps. This report and its table are the record of them.
