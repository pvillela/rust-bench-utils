# Warm-up considerations

## Recap your suggestions for warm-up time reductions.

There are two reductions, both speed choices rather than accuracy fixes, and neither has been applied or tested at the reduced value.

| Warm-up | Where | Now | Suggested | Saving per `calibrate()` call |
|---|---|---|---|---|
| No-op warm-up inside `overhead()` | `bench_run.rs:200` | 1000 ms | 100 ms | 0.9 s |
| Preliminary calibration, `BusyWork::WARMUP_MILLIS` | `busy_work_sha.rs:71` | 500 ms | 100 ms | 0.4 s |

Together they would cut the fixed cost of calibrate() from about 1.5 s to about 0.2 s, and each validate_latency or validate_ratio test from about 2.0 s to about 0.7 s.

- Evidence: from a cold process with no warm-up, the no-op latency settled within 20 ms and the SHA work within 10–20 ms, in all 6 runs of each. So 100 ms is roughly a 5× margin.
- Why overhead() can be rough: its result only sizes the batch, so a 10% error in it changes the batching bias from 0.5% to 0.55% at the current TOLERANCE.
- Why the calibration warm-up is partly redundant: it runs straight after overhead() has kept the CPU busy, so the processor is already ramped.
- Caveat: this is one machine (intel_pstate, powersave governor). A VM or a different CPU and governor could ramp more slowly, so I would not go below about 100 ms in a published crate.

Three related points:

- The overhead() change affects all callers, not just BusyWork, since it is a public function in bench_run. overhead_x has the same 1000 ms warm-up at bench_run.rs:175.
- Caching is an alternative to shortening. A static LazyLock<FpSeconds> for the overhead would make it a once-per-process cost, at the price of fixing the estimate for the life of the process.
- The tests' own 500 ms warm-up (tcommon::WARMUP_MILLIS) is a third 0.5 s per test. I did not suggest changing it, but the same evidence applies, and at 100 ms each test would drop to about 0.3 s.

## Why does the Criterion crate use a 3s warm-up default and why would I be able to get away with 100ms?

Criterion's 3 s is a conservative default for arbitrary, unknown code; your two warm-ups are for one known, tiny workload whose transient I measured, and whose results only need to be rough.

### Why Criterion uses 3 s

This is from my memory of Criterion's documentation, not checked in this session:

- Stated purpose: the warm-up runs the routine repeatedly to give the OS, CPU and (for other languages) JIT compilers time to adapt, so that cold caches and similar effects do not distort the measurement.
- Second job: Criterion uses the warm-up to estimate time per iteration, which it then uses to choose iteration counts for the measurement phase. A longer warm-up gives a better estimate for slow routines.
- The number itself: I'm not aware of a published derivation for 3 s specifically. It is a general-purpose default that has to be safe for any benchmark a user writes, and it is configurable via warm_up_time.

### Why arbitrary code needs more than yours

A general benchmark may need to settle things that take far longer than a CPU frequency ramp:

- Lazy initialisation: statics, thread-locals, connection pools.
- Memory: allocator growth, page faults on first touch, large data sets filling caches and TLBs.
- Code size: branch predictors and instruction caches training on a large code path.
- I/O: the OS file cache.

BusyWork::work and the no-op in overhead() have none of these. They allocate nothing, touch 64 bytes of stack and do no I/O. The only thing left to settle is the CPU itself, which took under 20 ms in every cold-start run here.

### Why roughness is acceptable in your two cases

- overhead() only sizes a batch, so even a 10% error barely moves the batching bias.
- The 500 ms calibration phase only produces a preliminary estimate, which the final run then replaces.

Criterion, by contrast, feeds its measurements straight into change detection at the level of a percent or so.

### What 100 ms does not cover

- Slow drift. In my cold-start traces the SHA latency crept up by about 2% (25.2 → 25.7 ns) somewhere between 0.5 s and 1.5 s in several runs. Neither 100 ms nor the current 500 ms gets past that, and I did not test whether Criterion's 3 s does.
- Level shifts. The 14% jumps happened at arbitrary times, so no warm-up length addresses them.
- Other machines. My evidence is one machine and governor.

This argument applies only to those two internal warm-ups. The BenchCfg default warm-up, which applies to users' own functions, faces the same unknowns Criterion does and should stay conservative.