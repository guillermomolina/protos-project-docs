# PERF084: compiled acceptance measurement

**Date:** 2026-12-23

**Disposition:** no steady-state compiled regression is visible in any of the five workloads. This completes the measurement that the [numeric results record](2026-12-23-numeric-results-on-the-operand-stack.md) left outstanding for [PERF084 #1560](https://github.com/protoslang/protos/issues/1560). This record is evidence, not approval.

## 1. Method

- **Before:** `c6e6c3c03142ae9304e372128594ac7744e1bd15`. **After:** its direct child `f9f8d50aa4da770f32caa2844149f9bd99aa1ff4`, the numeric results change. It was integrated through [PR #1626](https://github.com/protoslang/protos/pull/1626) as `d84640ec436f79d8846c2952e1101c01bbc7258c`, which also contains #1624 and was not measured itself.
- GraalVM CE 25.6.5.1, JVM, guest compilation on, AMD Ryzen 7 3700X.
- `protos-benchmarks` `a6fa7be5836af3dd392cb153820fd883eec2eeda` plus one local commit, not published, that raises the warmup from 10,000 to 100,000 calls.
- Two rounds per version in the order before, after, after, before. Eight processes per round, so 16 per version and workload. Correctness PASS in every series.

## 2. Results

ns per call:

| Workload | Before: median (range) | After: median (range) |
|---|---:|---:|
| `factorial` | 200 (160–280) | 160 (120–270) |
| `integer-loop` | 330 (300–490) | 355 (290–470) |
| `integer-switch` | 1,300 (1,290–1,900) | 1,300 (1,280–1,910) |
| `method-call` | 400 (320–530) | 355 (320–500) |
| `bubble-sort` | 1,810 (1,750–2,650) | 1,815 (1,760–1,950) |

The ranges overlap for every workload. No speedup of compiled code is claimed.

### Per-process samples

| Workload | Version, round | Samples | Host |
|---|---|---|---|
| `factorial` | before 1 | 200 / 180 / 200 / 180 / 190 / 190 / 200 / 160 | idle |
| `factorial` | after 1 | 190 / 120 / 180 / 220 / 200 / 270 / 160 / 190 | idle |
| `factorial` | after 2 | 180 / 150 / 120 / 160 / 140 / 150 / 160 / 150 | idle |
| `factorial` | before 2 | 200 / 200 / 230 / 180 / 200 / 200 / 170 / 280 | idle |
| `integer-loop` | before 1 | 330 / 380 / 330 / 300 / 330 / 330 / 370 / 490 | busy (1.116) |
| `integer-loop` | after 1 | 450 / 310 / 440 / 300 / 460 / 300 / 360 / 370 | busy (0.924) |
| `integer-loop` | after 2 | 390 / 470 / 430 / 330 / 300 / 290 / 330 / 350 | idle |
| `integer-loop` | before 2 | 370 / 410 / 460 / 320 / 330 / 340 / 330 / 330 | idle |
| `integer-switch` | before 1 | 1,300 / 1,300 / 1,810 / 1,290 / 1,320 / 1,330 / 1,900 / 1,290 | idle |
| `integer-switch` | after 1 | 1,290 / 1,310 / 1,290 / 1,300 / 1,380 / 1,290 / 1,300 / 1,340 | idle |
| `integer-switch` | after 2 | 1,280 / 1,350 / 1,300 / 1,300 / 1,310 / 1,910 / 1,310 / 1,290 | idle |
| `integer-switch` | before 2 | 1,300 / 1,290 / 1,300 / 1,310 / 1,300 / 1,310 / 1,300 / 1,310 | idle |
| `method-call` | before 1 | 400 / 530 / 390 / 390 / 390 / 470 / 480 / 380 | idle |
| `method-call` | after 1 | 350 / 350 / 470 / 350 / 500 / 360 / 350 / 390 | idle |
| `method-call` | after 2 | 320 / 440 / 400 / 400 / 350 / 350 / 390 / 320 | idle |
| `method-call` | before 2 | 320 / 400 / 320 / 400 / 490 / 400 / 350 / 400 | idle |
| `bubble-sort` | before 1 | 1,770 / 1,780 / 1,810 / 1,780 / 1,750 / 1,820 / 1,820 / 2,650 | busy (0.891) |
| `bubble-sort` | after 1 | 1,770 / 1,830 / 1,830 / 1,760 / 1,840 / 1,780 / 1,760 / 1,810 | idle |
| `bubble-sort` | after 2 | 1,790 / 1,780 / 1,820 / 1,950 / 1,860 / 1,760 / 1,840 / 1,840 | idle |
| `bubble-sort` | before 2 | 1,860 / 1,780 / 1,870 / 1,760 / 1,810 / 1,830 / 1,860 / 1,790 | idle |

The number after "busy" is the harness count of foreign CPUs. Three of the 20 series were busy. Every workload has at least one idle series per version. Using only the idle series, the medians are 335 before and 340 after for `integer-loop`, and 1,820 before and 1,815 after for `bubble-sort`.

## 3. What remains true

- Under the reference warmup of 10,000 calls, `factorial` exceeded 1,000 ns in 1 of 12 processes before and in 6 of 12 after. The traced slow processes had not compiled the host entry before sampling. Why this is more frequent after the change is not established. It is a warmup effect and does not persist in steady state.
- The interpreter is still slower than its fastest peers on loops. Peers were not measured again after these changes.
- Native Image timing of the numeric change, startup and cold calls were not measured.
