# PERF085: final comparison and acceptance

**Date:** 2026-12-24

**Disposition:** the owner accepted the result with the three limits of section 7 and approved closing [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) as completed. This record is evidence; live state belongs to the Issue.

## 1. Identity

| Item | Before | After |
|---|---|---|
| Product revision | [`3ce82af2e`](https://github.com/protoslang/protos/commit/3ce82af2e61bcd59bc605363c0516e2c2c064b4c), the parent of the first PERF085 change | [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7) |
| Version | 0.4.317, built from release candidate `3febf9314865d5dc308990b9e91606af9ea8c171` | 0.4.358-SNAPSHOT |
| JVM JAR SHA-256 | `2f7778aa0182a364c94a9875e5c6f953e8e838fc1f609a70e527debca73e6573` | `bfa06e4ed2688c559c0745aca3df340fd5081b8330a3ef7afef68913d41097b2` |
| Native executable SHA-256 | `b8f0e8ecfb1fa6661c3895e0ec7352461c3c486f655ca24f7416d0e44a91d247` | `f5078b4335126e3e9b5091a504e5c8247393227abe2be6e71c287070aa7283e9` |
| Native executable size | 108,268,584 B | 112,593,960 B |

Both were built from clean trees. Environment: GraalVM CE 25.6.5.1, Linux x86_64, AMD Ryzen 7 3700X, default compiler policy.

PERF085 changes in the range: [#1595](https://github.com/protoslang/protos/pull/1595), [#1620](https://github.com/protoslang/protos/pull/1620), [#1632](https://github.com/protoslang/protos/pull/1632), [#1636](https://github.com/protoslang/protos/pull/1636), [#1641](https://github.com/protoslang/protos/pull/1641), [#1652](https://github.com/protoslang/protos/pull/1652), [#1663](https://github.com/protoslang/protos/pull/1663), [#1669](https://github.com/protoslang/protos/pull/1669). **The range also contains other work**, mainly PLAT084, PLAT088, PERF084 and PERF086. Every figure below is the effect of the whole range, not of PERF085 alone.

The JSON, lexer and Markdown library sources are the same in both versions. The desktop libraries are not: PERF086 changed them.

## 2. Compiled code of the reported functions

One traced process per version and workload. The website suite is the `performance` group of `protos-website` at `c221a515bdc4fe071b2d003823dbd30cc1cb7f9f`; 24 of 24 cases passed in both versions. Figures are the largest Tier 1 machine code of each function.

| Function | Website, before | Website, after | Own workload, before | Own workload, after |
|---|---:|---:|---:|---:|
| Markdown `Blocks` `2866+19156` | too large, not installed | 462,382 B | too large, not installed | 385,649 B |
| Markdown `Inlines` `8118+12513` | too large, not installed | 303,629 B | too large, not installed | 236,953 B |
| Markdown `Inlines` `2914+4987` | too large, not installed | 164,002 B | too large, not installed | 158,955 B |
| JSON `TreeParser` `1796+10996` | 428,587 B | 217,917 B | 441,226 B | 222,217 B |
| Lexer `Scanner` `2548+9554` | 425,688 B | 140,997 B | 447,525 B | 138,761 B |
| `Unicode` `1615+9359` | not compiled in this run | 148,050 B | not exercised | not exercised |

In their own workloads, all of these functions except `Unicode` also install in Tier 2 after the change.

| Whole workload | Compilations | Machine code | Compilation time | Failed installations |
|---|---:|---:|---:|---:|
| Website, before | 407 | 22.90 MB | 173 s | 3 |
| Website, after | 438 | 13.56 MB | 130 s | 0 |
| Desktop, before | 483 | 20.09 MB | 164 s | 1 |
| Desktop, after | 200 | 4.31 MB | 45 s | 0 |

Compilation time adds up parallel compiler threads. In the website suite, invalidations went from 67 to 74 and deoptimizations from 52 to 60. In the desktop they went from 11 to 6 and from 22 to 8.

## 3. Loop (OSR) compilations

| Function | Before | After |
|---|---:|---:|
| JSON `TreeParser` | 255 B, useless code | 564,764 B |
| Lexer `Scanner` | 513,037 B | 490,544 B |
| Markdown `Blocks` | 248 B, useless code | too large, not installed |

The cause of the remaining size is known. A fix was measured and [discarded](2026-12-24-exit-frame-copy-discarded.md), because it made steady Markdown parsing 4.2 % slower.

## 4. Times: method

- One process at a time, alternating which version ran first. Four pairs on the JVM; two pairs for the large Native programs and the desktop.
- **Large programs:** each round parses 50 small documents and a large one. "Steady" is the median of the last 10 rounds; "warm-up" is the total of the first 15.
- **Small programs:** 3 s of warm-up and 3 s measured, for `bubble-sort` from `protos-benchmarks`, one short JSON document and one short source text, in that order in one process.
- **Desktop:** 240 key presses on three windows in a 117x26 terminal; average of the last 120. All events were accepted.
- **Rule fixed before measuring:** a regression is a mean more than 5 % slower that also loses in every pair.

## 5. Times: results

| Measure | JVM before | JVM after | Change | Native before | Native after | Change |
|---|---:|---:|---:|---:|---:|---:|
| Large JSON, steady | 475.3 ms | 88.6 ms | −81.4 % | 383.3 ms | 184.0 ms | −52.0 % |
| Large JSON, warm-up | 10,280 ms | 7,097 ms | −31.0 % | 9,765 ms | 5,308 ms | −45.6 % |
| Large lexer, steady | 351.6 ms | 203.4 ms | −42.2 % | 857.4 ms | 453.5 ms | −47.1 % |
| Large lexer, warm-up | 10,076 ms | 5,952 ms | −40.9 % | 16,056 ms | 8,596 ms | −46.5 % |
| Large Markdown, steady | 1,207.2 ms | 501.4 ms | −58.5 % | 1,839.7 ms | 769.9 ms | −58.2 % |
| Large Markdown, warm-up | 37,316 ms | 16,750 ms | −55.1 % | 32,829 ms | 18,417 ms | −43.9 % |
| Bubble-sort, per call | 3.1 µs | 2.7 µs | −12.3 % | 3.5 µs | 2.6 µs | −26.2 % |
| Small JSON, per call | 66.5 µs | 18.0 µs | −72.9 % | 107.8 µs | 31.8 µs | −70.5 % |
| Small lexer, per call | 301.5 µs | 106.4 µs | −64.7 % | 453.2 µs | 156.1 µs | −65.6 % |
| Desktop, per key press | 251.1 ms | 24.9 ms | −90.1 % | not applicable | not applicable | |
| Startup, `print("hello")`, 12 pairs | 961.9 ms | 1,020.3 ms | **+6.1 %** | 36.5 ms | 37.9 ms | +3.9 % |

Except for startup, the new version was faster in every pair.

Interpreter only (`engine.Compilation=false`, JVM), per call:

| Program | Before | After | Change |
|---|---:|---:|---:|
| Bubble-sort | 965.7 µs | 596.9 µs | −38.2 % |
| Small JSON, after bubble-sort in the same process | 159.1 µs | 175.2 µs | **+10.1 %** |
| Small lexer | 1,723 µs | 1,179 µs | inconclusive: slower in 2 of 4 pairs |

## 6. The two results that met the regression rule

**JVM startup: not caused by PERF085.** Fifteen starts of seven versions gave medians of 863 to 879 ms from 0.4.317 to 0.4.356, which already contains every PERF085 change, and 932 ms in 0.4.358. In 0.4.358, starting without the default host capabilities (`--restricted`) took 876 ms against 962 ms. The cost comes from [#1670](https://github.com/protoslang/protos/pull/1670) and is tracked in [PERF087 #1706](https://github.com/protoslang/protos/issues/1706).

**Small JSON in the interpreter: not reproduced on its own.** Run alone, six processes per version:

| Version | Median per call |
|---|---:|
| 0.4.317 | 157.5 µs |
| 0.4.327 | 142.3 µs |
| 0.4.330 | 133.4 µs |
| 0.4.338 | 126.5 µs |
| 0.4.349 | 124.7 µs |
| 0.4.356 | 127.8 µs |
| 0.4.358 | 123.8 µs |

The slower result appeared only after bubble-sort in the same process. The state of the Java compiler after running another program may explain it, but this was not proven. Two of these 42 runs were outliers, at 256 µs (0.4.338) and 301 µs (0.4.358).

These two checks used one library directory for every version and changed only the JAR. The intermediate JARs were earlier local builds, whose exact source trees were not verified again.

## 7. Limits accepted by the owner

1. The OSR compilation of Markdown `Blocks` still fails with `code is too large`. Its normal compilations install in both tiers.
2. `Blocks` takes 462 KB in the website suite, above the 400 KB target set for this comparison. The Issue does not set that maximum.
3. The desktop function `Structure` `3640+10743` no longer fails, but it did not run often enough to be compiled in the new version. No improvement is claimed for it.

## 8. Acceptance

| Criterion of the Issue | State |
|---|---|
| Baseline tied to revisions, with growth attributed to mechanisms | Met, in the earlier PERF085 records and Pull Requests |
| Material reduction of the functions above 400 KB | Met: −49 % for `TreeParser` and −67 % for `Scanner` in the website suite |
| Previously failing functions install under the default policy | Met for normal compilations; limits 1 and 3 |
| Website suite, desktop and small reference programs | Met |
| No material regression in interpreter, compiled speed or cold behavior | Met for PERF085, with the two explanations of section 6 |
| JVM and Native measured separately | Met; the desktop workload does not run in Native |
| Validation of each change | Met in each Pull Request |

## 9. Other limitations

- One machine. The raw logs are local and not published.
- Memory use was not measured.
- Compiled code comes from one traced run per version. Its size varies with profiles, as `Blocks` shows between the two workloads.
- Rejected OSR entries remain in [UPSTREAM009 #1649](https://github.com/protoslang/protos/issues/1649).
