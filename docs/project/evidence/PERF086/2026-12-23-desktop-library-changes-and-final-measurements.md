# PERF086 — Desktop library changes and final measurements

**Date:** 2026-12-23

**Disposition:** three library changes integrated into `main` through [PR #1617](https://github.com/protoslang/protos/pull/1617), [PR #1619](https://github.com/protoslang/protos/pull/1619) and [PR #1623](https://github.com/protoslang/protos/pull/1623), and the acceptance measurements of the whole work item. [PERF086 #1606](https://github.com/protoslang/protos/issues/1606) stays open until its owner decides on closure. This record is evidence, not approval.

The two earlier runtime changes, #1613 and #1614, have [their own record](2026-12-23-prelude-and-object-body-module-reads.md).

## 1. Identity

| Item | PR #1617 | PR #1619 | PR #1623 |
|---|---|---|---|
| Integrated product | [`202fa69e`](https://github.com/protoslang/protos/commit/202fa69e77c2ac596faeab41053704d3f721600c), `0.4.328-SNAPSHOT` | [`bcbffd78`](https://github.com/protoslang/protos/commit/bcbffd78c03b074cafd6ceea9e2e4933f3e5639c), `0.4.331-SNAPSHOT` | [`457745d2`](https://github.com/protoslang/protos/commit/457745d23fb193e6b3963f6080a2ae6846c6aa2b), `0.4.332-SNAPSHOT` |
| Substantive head | `99789cef18faf53a83bf5a8a184ded25268fe7b6` | `ca46ad9a1f870f50aab1cdbb78d81fb0280aa737` | `6796275f90bbae4fb83ca4c43962d8aefee88497` |
| Finalized head | `ee6cd1728e81f19e74e9a91336f00ae4cdaf58ff` | `31f8e724f68a6387680bdd60a8a22cdbfb64e411` | `88877e367bff35ec636f95859d2a72afaf089dd3` |
| Finalized tree, equal to the integrated tree | `ff8a18828c2501609d125f48262a2a053b3eaaa5` | `05ced0d93ac9c45bd8ce54c5d174ac0d4a26cbb6` | `c56869346577a888dcbcbba821f1cc990ed00f14` |
| FULL validation of the substantive head | [CI 51312849204](https://github.com/protoslang/protos/actions/runs/51312849204): 33 of 33 jobs successful | [CI 51324334319](https://github.com/protoslang/protos/actions/runs/51324334319): 33 of 33 jobs successful | [CI 51329262053](https://github.com/protoslang/protos/actions/runs/51329262053): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51315876853](https://github.com/protoslang/protos/actions/runs/51315876853): 2 jobs successful, 12 skipped | [CI 51327890950](https://github.com/protoslang/protos/actions/runs/51327890950): 2 jobs successful, 12 skipped | [CI 51332270784](https://github.com/protoslang/protos/actions/runs/51332270784): 2 jobs successful, 12 skipped |

Skipped jobs are not new test executions.

## 2. Integrated changes

- **#1617, text measurement.** A Screen validated and measured every character of every write again. It now keeps the record of each distinct one-scalar grapheme it has admitted. Rejected and composed graphemes are still evaluated every time.
- **#1619, covered cells.** The desktop painted every surface completely, back to front. An editor's background is no longer filled twice, and each surface now paints only the cells that no surface above it covers.
- **#1623, publication.** `present` erased the native window and wrote every cell. It now writes only the cells that differ from those the native window holds. The first publication, one after a resize and `forceRedraw: true` still write everything.

No public API or visible result changes. Spec impact: none.

## 3. Effect of each library change

JVM desktop workload of section 4, 117x26 terminal, last 120 frames, two runs per version in the order before, after, after, before. Milliseconds per key press.

| Change | Phase it targets | Before | After |
|---|---|---:|---:|
| #1617 | `draw` | 99.6 | 55.7 |
| #1619, background | `draw` | 57.3 | 47.9 |
| #1619, covered cells | `draw` | 50.1 | 26.1 |
| #1623 | `present` | 29.9 | 1.5 |

Each row is a separate session, so the "before" of one row need not equal the "after" of the previous one.

## 4. Final measurements: method

- **Baseline:** [`2957aafa`](https://github.com/protoslang/protos/commit/2957aafab600fafe3c5e4c77bf2e2f11981faf9b), `0.4.323-SNAPSHOT`. **Final:** [`6796275f`](https://github.com/protoslang/protos/commit/6796275f90bbae4fb83ca4c43962d8aefee88497), the substantive head of #1623. Both distributions were built from clean trees.
- The range also contains [#1618](https://github.com/protoslang/protos/pull/1618) (LIB036) and [#1620](https://github.com/protoslang/protos/pull/1620) (PERF085). **The final figures are the effect of the whole range, not of PERF086 alone.**
- GraalVM CE 25.6.5.1, Linux x86_64, AMD Ryzen 7 3700X. Order: baseline, final, final, baseline.
- Desktop workload: three overlapping editor windows, 240 alternating insert and backspace events, each followed by one `draw` and one `present`. All 240 events were accepted in every run.
- The one-minute load average was between 5.8 and 7.4 during the desktop runs, on 16 hardware threads.
- The desktop was measured only on the JVM. The Native executable refuses `--foreign-provider-path`, which this workload needs.

## 5. Desktop, JVM

Milliseconds per key press, average of the last 120 frames.

| Run | Version | `handle` | `draw` | `present` | Total |
|---|---|---:|---:|---:|---:|
| 1 | baseline | 1.0 | 131.0 | 28.1 | 160.2 |
| 2 | final | 1.3 | 25.1 | 1.6 | 28.0 |
| 3 | final | 2.2 | 28.4 | 1.6 | 32.1 |
| 4 | baseline | 1.0 | 129.2 | 30.4 | 160.6 |

Average total: 160.4 to 30.0 ms (−81 %). Average `draw`: 130.1 to 26.7 ms (−79 %). Average `present`: 29.3 to 1.6 ms (−95 %).

`handle` rose from 1.0 to 1.7 ms on average. Run 3 warmed up more slowly than run 2. In the last 40 frames, `handle` was 1.2 ms in both final runs and 1.0 ms in both baseline runs. The cause was not established.

## 6. Compiled code, JVM

Compiler trace of the same desktop workload, in separate runs. Code size and compilation time add up every successful compilation, including those later replaced.

| Run | Version | Tier 1 / Tier 2 compilations | Code size | Compilation time |
|---|---|---:|---:|---:|
| 1 | baseline | 451 / 165 | 14.59 MB | 148.6 s |
| 2 | final | 256 / 69 | 6.52 MB | 63.5 s |
| 3 | final | 252 / 69 | 6.37 MB | 65.2 s |
| 4 | baseline | 450 / 166 | 14.61 MB | 151.5 s |

No compilation failed. The reduction cannot be attributed to PERF086 alone: #1620 also targets compiled size, and less repeated work leaves fewer roots hot enough to compile.

The Native executable grew from 109,710,376 to 109,775,912 bytes (+0.06 %).

## 7. Startup

Wall time of complete processes, 12 per version, alternating. Median in milliseconds.

| Program | Baseline | Final |
|---|---:|---:|
| Print one line, JVM | 949 | 975 |
| Import `std:ui` and `std:ui/terminal`, JVM | 2956 | 2936 |
| Print one line, Native | 33.8 | 34.0 |

The individual JVM times of both versions overlap (922 to 975 ms and 928 to 1021 ms for the first program).

## 8. Bubble-sort reference

`run` of [`cases/bubble-sort`](https://github.com/protoslang/protos-benchmarks/blob/7a587ae5f2567682bb17033f3e05b8310e1abfa1/cases/bubble-sort/bubble-sort.protos) in `protos-benchmarks`, unchanged, under a local timing loop instead of that repository's harness. Five seconds of warm-up, then five blocks of one second. Average of the last three blocks, in microseconds per call. Every checksum was correct.

| Mode | Baseline, runs 1 and 4 | Final, runs 2 and 3 |
|---|---:|---:|
| JVM | 2.06 and 2.08 | 1.68 and 1.74 |
| Native | 1.93 and 2.02 | 1.86 and 1.84 |

There is no regression. Blocks of one run differ by up to 68 %, so these figures do not establish an improvement.

In one traced JVM run per version, the final version compiled 299 KB in total against 277 KB. It also logged 42 deoptimizations of one loop within about 0.1 seconds during warm-up, all without invalidating code. They did not recur later in the run.

## 9. Reduced calls and reads

Nanoseconds per call or read, average of two runs per version.

| Operation | JVM baseline | JVM final | Native baseline | Native final |
|---|---:|---:|---:|---:|
| Positional call | 13.5 | 13.1 | 13.9 | 14.1 |
| Named call | 434.8 | 430.7 | 920.9 | 903.9 |
| Prelude name, in a loop | 76.0 | 3.8 | 98.7 | 4.5 |
| Prelude name, straight-line code | 77.3 | 3.2 | 93.0 | 4.5 |
| `{ held: MODULE_NAME }` | 110.4 | 25.2 | 157.3 | 26.2 |
| `{ held: PRELUDE_NAME }` | 176.4 | 189.1 | 243.6 | 310.9 |

Across the ten positional cases, the change was between −4 % and +5 % on the JVM and between −3 % and +7 % in Native. The case at +7 % is a method call: one final run matched the baseline and the other did not.

**One case is slower.** Reading a prelude name inside an object body, as in `{ held: Array }`, took 28 % longer in Native. Both final runs (294.7 and 327.0 ns) were slower than both baseline runs (259.4 and 227.7 ns). On the JVM the runs overlap (+7 %). This read still takes the general lookup, which #1613 and #1614 do not cover. The cause of the difference was not established.

## 10. Local validation

| Check | PR #1617 | PR #1619 | PR #1623 |
|---|---|---|---|
| Focal tests | 11 run, 0 failures | UI corpus: 799/799 | 11 run, 0 failures |
| `make check-all` | PASS, 1628/1628 | PASS | PASS, 1628/1628 |

The foreign-provider tests on a real terminal also passed locally for #1623 (175/175), except the Wayland clipboard compositor check, whose tools were not installed. Its CI jobs passed in the FULL validation.

## 11. Acceptance of the Issue

| Criterion | State |
|---|---|
| Matched before/after of reduced calls and of `handle`, `draw` and `present` | Met |
| Material reduction of `draw` | Met: −79 % over the range |
| No material regression in positional calls | Met |
| No material regression in startup | Met |
| No material regression in compiled size | Met |
| No material regression in bubble-sort | Met |
| JVM and Native reported separately | Met; the desktop does not apply to Native |
| Focal regressions, `make check-all`, FULL PR validation | Met |

The slower read of section 9 is outside these criteria and is left for the owner to weigh.

## 12. Limitations

- One workload and one machine. The raw logs are local and not published.
- Frames where most cells change, such as scrolling, were not measured.
- Memory use was not measured.
- The named-argument call path is unchanged. It is not a material cause of `draw`, but a named call still costs about 33 times a positional one on the JVM and about 64 times in Native.
