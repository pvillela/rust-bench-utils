# Prompt 1

Review all of this project's library functions that take a `LatencySrc` as an argument and describe each function's behaviour in the following cases for the `LatencySrc` argument:
  1. it is empty
  2. it yields a single item
  3. it yields exactly 2 items
  4. it is finite and yields > 2 items.

Report your findings in file `finite-latency-src-report.md`

# Prompt 2

Your analysis failed to consider that `multi::bench_run_x` calls `BenchCfg::src_execs_per_sec` which consumes items from the latency source before warmup. Correct your analysis to take this into account.

Also consider this additional case for the `LatencySrc` argument:
  5. it is infinite and yields a constant `Duration::ZERO`.
