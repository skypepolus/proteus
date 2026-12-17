# Proteus benchmark results

This document summarizes the Apple M5 Max benchmark runs performed on
2026-12-15. It covers:

1. the Apple arm64 `hybrid-lock` optimization;
2. its effect on the Proteus allocator; and
3. Proteus compared with the macOS system allocator.

These are throughput and memory-footprint measurements. They are not
request-level LLM tail-latency measurements.

## Test environment

| Item | Value |
| --- | --- |
| Hardware | Apple M5 Max |
| Logical / physical CPUs | 18 / 18 |
| Cache line | 128 bytes |
| Operating system | macOS 27.0.1, build 26A434 |
| Architecture | Native arm64 |
| Compiler | Apple Clang 21.0.0 |
| Proteus profile | `posix-mt/libproteus-cr3.dylib` (`benchcr`, `-O3`, LTO) |
| Benchmark suite | `proteus-bench`, native arm64 binaries |
| Concurrent workload setting | 16 workers unless noted otherwise |

Apple arm64 builds use the hardware architecture reported by `hw.machine` and
`-mcpu=native`. The Proteus library was injected with
`DYLD_INSERT_LIBRARIES`; system-allocator runs used `SYSMALLOC=1` without
preloading.

## Method

For the Proteus-versus-system comparison, each benchmark was run in three
paired repetitions. Allocator order alternated between repetitions:

```text
system -> Proteus
Proteus -> system
system -> Proteus
```

For each elapsed-time workload, the speedup for a pair was calculated as:

```text
system elapsed time / Proteus elapsed time - 1
```

For throughput benchmarks, the ratio was:

```text
Proteus throughput / system throughput - 1
```

The result tables report the median paired gain. Negative values mean Proteus
was slower. RSS changes use `Proteus RSS / system RSS - 1`.

Aggregate comparisons use geometric means and exclude workloads shorter than
0.2 seconds because the benchmark timer has 0.01-second resolution.
Sub-second cache microbenchmarks remain listed for visibility but should not
be interpreted as precise percentage measurements.

## Apple arm64 hybrid-lock result

On Apple arm64, `hybrid-lock` was changed from the previous Grand Central
Dispatch semaphore backend to `os_unfair_lock`. Lock objects and whole arena
and global-state boundaries use 128-byte cache-line alignment on M-series
processors. Compile-time assertions verify that adjacent arenas cannot share a
cache line.

The standalone 8-thread lock stress test performs 8 million acquisitions:

| Backend | Throughput |
| --- | ---: |
| Previous dispatch-spin-semaphore backend | about 0.85 million operations/second |
| Apple arm64 `os_unfair_lock` backend | 53-62 million operations/second |

This is approximately a **65-70x improvement in the isolated lock
microbenchmark**. The final repeated native run measured 57.53 million
operations/second, with the expected counter value preserved.

In a separate 18-thread production-header check:

- contended: 70.75 million operations/second;
- independent locks: 1,950.59 million operations/second.

ASan, UBSan, allocator integrity, cross-thread stress, try-lock, and at-fork
checks passed with the new backend.

## Effect on Proteus end-to-end performance

The lock improvement did not produce an equivalent allocator-level speedup.
The same current Proteus sources were compared with the previous hybrid-lock
header and 64-byte layout:

| Group | Geometric mean change |
| --- | ---: |
| Stable control workloads, 3 repetitions | -0.9% |
| Contention workloads, 16 workers, 3 repetitions | -1.1% |

Notable end-to-end results were:

| Workload | Proteus lock improvement |
| --- | ---: |
| `xmalloc-testN` | +6.0% |
| `cache-scratchN` | +25.0% |
| `cache-thrashN` | +25.0% |
| `larsonN` | -0.5% |
| `larsonN-sized` | -1.1% |
| `mstressN` | -3.3% |
| `glibc-thread` | -10.0% |

The cache results are only 0.04-0.05 seconds long and are timer-resolution
limited. Overall, the data indicates that lock acquisition is no longer the
primary end-to-end allocator bottleneck on this machine. The current
benchmarks do not isolate the remaining costs, which include arena search,
splitting/coalescing, `mmap`/`madvise`, and benchmark work outside allocator
calls.

## Proteus compared with system malloc

### Summary

| Group | Proteus versus system |
| --- | ---: |
| Stable control workloads | -0.27% |
| Stable contention workloads | +0.28% |
| Contention core, including `rptest` | 0.00% |
| Stable control RSS | +1.6% |
| Stable contention RSS | +2.5% |
| Contention-core RSS | +1.8% |

The practical conclusion is that Proteus and Apple system malloc were
**effectively tied end to end** on this workload set. The differences are
small relative to run-to-run noise, and RSS behavior is workload-dependent.

### Control workloads

| Workload | Proteus gain | RSS change |
| --- | ---: | ---: |
| `cfrac` | -1.6% | +4.7% |
| `espresso` | -0.8% | +3.5% |
| `alloc-test1` | +0.3% | -0.3% |
| `alloc-testN` | -0.7% | -0.8% |
| `glibc-simple` | +1.1% | +2.7% |
| `malloc-large` | 0.0% | 0.0% |

`barnes`, `mleak10`, and `mleak100` were also run, but `barnes` and `mleak10`
were too short for precise percentage comparisons at 0.01-second timer
resolution.

### Contention and allocation-stress workloads

The System and Proteus columns are median measurements. The gain column is
the median within-pair ratio, so it need not equal the ratio of the two
displayed medians.

| Workload | System | Proteus | Proteus gain | RSS change |
| --- | ---: | ---: | ---: | ---: |
| `larsonN` | 23.154 s | 23.502 s | -0.6% | -1.0% |
| `larsonN-sized` | 23.185 s | 23.222 s | -0.3% | +14.3% |
| `mstressN` | 0.290 s | 0.290 s | 0.0% | -4.1% |
| `xmalloc-testN` | 0.347 s | 0.331 s | +4.8% | +1.6% |
| `rptestN` | 3.92 Mops/CPU-s | 3.21 Mops/CPU-s | -2.0% | -3.3% |
| `glibc-thread` | 2.296 s | 2.387 s | -3.8% | +4.2% |
| `cache-scratch1` | 0.490 s | 0.480 s | 0.0% | +1.7% |
| `cache-thrash1` | 0.490 s | 0.480 s | +2.1% | +1.8% |

`cache-scratchN` and `cache-thrashN` completed in approximately 0.04-0.05
seconds. Their recorded results varied by one timer tick and are not reliable
enough for a percentage comparison.

### Interpretation

- Proteus showed its clearest win in the asymmetric `xmalloc-testN`
  producer/consumer workload, at 4.8% faster.
- The long Larson workloads were within 0.6% of system malloc for elapsed
  time, although sized Larson used 14.3% more RSS.
- `mstressN` was effectively tied.
- `rptestN` and `glibc-thread` favored system malloc by about 2-4%.
- Proteus did not show a general RSS disadvantage. Peak footprint changes
  ranged from 4% lower to 14% higher depending on workload.
- The three-repetition sample is too small to establish statistical
  significance; differences near zero should be treated as measurement noise.

## LLM workload and P99 measurement

The current `proteus-bench` data does not establish P99 LLM latency.
`bench.sh` reports aggregate elapsed time, CPU time, RSS, and page faults; it
does not record per-request histograms.

A representative LLM benchmark should separately record:

- request arrival time;
- queue/decode start time;
- time to first token (TTFT);
- timestamp of every generated token;
- final completion time;
- input and output token counts;
- request failures and timeouts.

Measure these distributions:

| Metric | Definition |
| --- | --- |
| TTFT P99 | 99th percentile from request arrival to the first output token |
| Inter-token P99 | 99th percentile of the interval between generated tokens |
| End-to-end P99 | 99th percentile from arrival to final completion |
| Queue P99 | 99th percentile from arrival to inference start |

Use an open-loop load generator so it does not delay the next request while
waiting for the previous one. Warm up the model, test at several fractions of
sustainable capacity, collect at least 10,000 completed requests per
configuration, and store the samples in a high-dynamic-range histogram such
as HdrHistogram. Calculate P99 as the value at index
`ceil(0.99 * sample_count) - 1` in the sorted samples.

For allocator comparison, run the same fixed model, prompts, token
distribution, concurrency, and arrival schedule with system malloc and then
with the Proteus preload. Compare TTFT P99, inter-token P99, end-to-end P99,
throughput, failure rate, and RSS. Run each configuration at least three times
and report the median P99 rather than relying on one run.

## Reproduction

Build Proteus:

```bash
make -C posix-mt benchcr
```

Build the local macOS benchmark binaries from a sibling `proteus-bench`
checkout:

```bash
cmake -S ../proteus-bench/bench \
  -B ../proteus-bench/out/bench \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_OSX_ARCHITECTURES=arm64

cmake --build ../proteus-bench/out/bench --parallel 18 --target \
  cfrac espresso barnes larson larson-sized alloc-test \
  xmalloc-test cache-scratch cache-thrash malloc-large \
  mstress mleak rptest glibc-simple glibc-thread
```

From `proteus-bench/out/bench`, register a local Proteus library and compare it
with system malloc:

```bash
printf 'procr3 /absolute/path/to/proteus/posix-mt/libproteus-cr3.dylib\n' \
  > /tmp/proteus-external.txt

# Repeat this pair three times. Reverse the two allocator arguments on the
# second repetition so system and Proteus do not always run in the same order.
arch -arm64 /bin/bash ../../bench.sh \
  sys --external=/tmp/proteus-external.txt \
  -j=16 \
  -r=1 \
  cfrac espresso alloc-test malloc-large glibc-simple

arch -arm64 /bin/bash ../../bench.sh \
  sys --external=/tmp/proteus-external.txt \
  -j=16 \
  -r=1 \
  larson larson-sized mstress rptest xmalloc-test \
  cscratch cthrash glibc-thread
```

For the reverse-order repetitions, replace `sys --external=<file>` with
`--external=<file> sys`.

Results are written to `benchres.csv`.

## Limitations

- These results are specific to one M5 Max system and macOS 27.
- The external benchmark suite's native macOS set was used; Linux-only and
  unavailable large external workloads were not included.
- Some `larson`, `rptest`, `xmalloc`, and `glibc-thread` runs intermittently
  produced no final workload summary even though the process exited
  successfully. Malformed rows were excluded, and complete reserve pairs were
  used for the affected elapsed-time benchmarks. The current `bench.sh`
  rejects a missing or invalid metric as a failed run instead of appending a
  malformed row.
- Under a Rosetta shell, `uname -m` reports `x86_64` for an M5 Mac. Proteus
  installation now uses `sysctl hw.machine` for target selection. The timeout
  wrapper is also launched before allocator preload so an x86 Homebrew
  `gtimeout` is not required to load the arm64 Proteus dylib.
- `rptestN` was rerun directly with 100 loops because the 500-loop harness run
  did not consistently emit its operations-per-second line.
- Very short benchmarks are subject to coarse timer quantization.
- No statistical claim is made from these three-repetition samples. A larger
  run count would be needed for tight confidence intervals.
- The results do not measure security, allocator correctness beyond the
  included tests, P99 latency, or behavior on other operating systems.
