# Instructions

Read files @benches/validate_latency_overhead.rs, @src/bench_run.rs, @src/bench_cfg.rs, as well as others as needed.

When @bench-validate_latency_overhead.sh is executed, there are some obvious problems as shown in the output @_nogit/validate_latency_overhead.txt:
-   The execution of run_bench with a group_size of 100 produces outputs for solo_f and group_f both of which have a count value of 0.
-   A relative equality assertion at the end of function run_bench in file benches/validate_latency_overhead.rs fails.

Identify the root cause(s) of these problems and propose steps to fix them.