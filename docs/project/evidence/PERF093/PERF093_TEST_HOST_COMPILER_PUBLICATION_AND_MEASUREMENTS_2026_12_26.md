# PERF093 — Cost of `protos test`: profile, publication and measurements

Historical, non-normative evidence for [PERF093 #1789](https://github.com/protoslang/protos/issues/1789). The Issue stays open; section 7 lists what is missing.

The main cost found was not the Protos parser. Graal, acting as the JVM's own compiler, kept recompiling the bytecode interpreter. `protos test` now leaves that work to C2, and the library shards in CI went from a median of 39:54 to 22:41 in total.

## 1. Identity

| Item | Value |
|---|---|
| Pull Request | [#1800](https://github.com/protoslang/protos/pull/1800), merged 2026-12-26 17:38:01 UTC |
| Integrated revision | [`ef69ec7af57fe088b6304c6464a7eb54f20540e4`](https://github.com/protoslang/protos/commit/ef69ec7af57fe088b6304c6464a7eb54f20540e4), 0.5.4-SNAPSHOT |
| Parent on `main` | `9acd9099cecca5a637896c7c164912a7b8c7ee2e` |
| Substantive head | `c5c38aa8150de9f8a171d93a2e93172af7979e64` |
| Finalized head | `433d59c000f0028742e209c1b14f2203f7240954` |
| Common tree of the finalized and integrated revisions | `f2d086c0951d9b60e668fd3c9b9f29a2de957e3d` |
| FULL validation of the substantive head | [CI 51981734060](https://github.com/protoslang/protos/actions/runs/51981734060): 34 of 34 jobs successful |
| Acceptance of the finalized head | [CI 51983674989](https://github.com/protoslang/protos/actions/runs/51983674989): `protos-pr-exhaustive` successful |

## 2. Integrated change

`bin/protos` adds `-XX:+UnlockExperimentalVMOptions -XX:-UseJVMCICompiler` when the command is `test`, also after `--foreign-provider-path <paths>`. It applies to the checkout and to the JVM distribution. C2 then compiles the Java code of the runtime, and Truffle still compiles Protos code with Graal.

Other commands and the Native executable are unchanged. There is no change to Java code, Protos libraries or `spec/`.

No equivalent was found in the launchers of other Truffle languages. The precedent is the Java test configuration of this repository, which uses the same option since I190.

## 3. Method of the local measurements

- Run by the maintainer on 2026-12-26 on an AMD Ryzen 7 3700X, in the development container, with GraalVM CE 25.6.5.1 (JDK 25.0.5.1).
- The packaged JAR was built from `main` at `be4c73f54`, before the I229 namespace rename.
- Each run was limited to 4 CPUs with `taskset`. The shards used `--jobs 2`. This is the CPU and job count of the CI runners.
- The profile used Java Flight Recorder with exact method timing. The comparisons ran without it.
- In the shard comparisons, both variants ran at the same time on separate physical cores, and the second round swapped the cores.
- The compared variants differ only in `-XX:-UseJVMCICompiler`. `-XX:+UnlockExperimentalVMOptions` was added later, so that `protos test` also starts on a JDK where the other option is experimental.

## 4. Profile before the change

| | Libraries, shard 6 of 6 | Core, shard 1 of 2 |
|---|---:|---:|
| Whole run | 162 s | 32 s |
| Cases | 1,252 | 817 |
| Engines created | 3 | 24 |
| Discovery of test sources | 340 in 33 s | 222 in 18 s |
| Sources recognized by the Protos parser | 422 in 24 s | 277 in 18 s |
| Creation of private parser Contexts, included above | 410 in 3.4 s | 249 in 3.9 s |

- **Recompilation:** in the library shard, Graal compiled `continueAt` and `continueAt_1`, the loop of the bytecode interpreter, 58 times. That is 137 s of compilation in a run of 162 s. These counts include only compilations long enough for the recording to keep.
- **CPU:** compiler threads used about 2.5 of the 4 CPUs until the end of the run.
- **Longest case:** "default maxNodes inclusive boundary" in `library/xml/resource-limits.protos` took 2 min 1 s and decided the length of the shard. 44% of its samples were in interpreted `continueAt` frames. It parses XML with 250,000 nodes and is older than I190.
- **Cold Engines:** the Issue suspected that every new Engine starts with a cold parser. The library shard created only 3 Engines, so that does not explain its time.
- **Repeated work:** every shard discovers all the sources in its scope before it selects its own cases. The six library shards therefore recognize the same sources six times.

## 5. Local comparison

| 4 CPUs | Before | After | Change |
|---|---:|---:|---:|
| Libraries, shard 6 of 6 | 165 s, 151 s | 74 s, 74 s | -53% |
| Core, shard 1 of 2 | 32 s, 32 s | 18 s, 18 s | -44% |
| `public-module-pricing` project, mean of 5 | 3.02 s | 2.58 s | -14% |

In the small project, the slowest run after the change (2.64 s) was faster than the fastest one before it (2.93 s).

## 6. Continuous integration

Sum of the job times, in minutes and seconds. Every run is a complete FULL validation with 34 of 34 jobs successful.

| Run | Libraries, 6 shards | Longest library shard | Core, 2 shards | All jobs | Start to end |
|---|---:|---:|---:|---:|---:|
| Median of 6 runs before I190 | 29:44 | 6:16 | 3:22 | 101:00 | 16:00 |
| [51960038613](https://github.com/protoslang/protos/actions/runs/51960038613), I190 | 39:53 | 8:50 | 5:29 | 118:05 | 15:06 |
| [51972289092](https://github.com/protoslang/protos/actions/runs/51972289092) | 38:39 | 7:16 | 5:48 | 113:35 | 15:14 |
| [51975882182](https://github.com/protoslang/protos/actions/runs/51975882182) | 42:24 | 9:25 | 6:37 | 118:36 | 14:24 |
| [51978238545](https://github.com/protoslang/protos/actions/runs/51978238545) | 39:56 | 7:39 | 6:24 | 119:57 | 15:51 |
| Median of the 4 runs above | 39:54 | 8:14 | 6:06 | 118:20 | 15:10 |
| [51981734060](https://github.com/protoslang/protos/actions/runs/51981734060), PERF093 | **22:41** | **4:17** | **3:11** | **92:26** | 15:34 |

- Against the median since I190, libraries fell 43%, Core 48% and the sum of all jobs 22%.
- The library, Core and total sums of the PERF093 run are lower than in any of the four runs since I190.
- The time from start to end did not improve. The jobs run in parallel and others are longer, such as `native-image`.
- The six earlier runs are the ones listed in the Issue. The Issue adds the median of each shard and reports 27:22 for libraries and 3:21 for Core; this table takes the median of the sum of each run.
- There is only one run with the change, and hosted runners vary.

## 7. Limits and remaining work

- The version before I190 was not profiled. These results do not show how much of the increase came from this cause.
- 82 recognitions in the library shard and 55 in the Core shard happened outside the count of discovered sources. They were not attributed, so it is not known whether any source was recognized twice in one run.
- `protos test` was not measured on Native. This change does not affect it, because Native does not compile the interpreter at run time.
- The repeated discovery between shards remains.
- The owner has not set a target time.
- Timings measured inside `protos test` on the JVM are not comparable with earlier ones. The Test Tool guide does not say yet that this command uses a different host compiler from `protos run`.

## 8. Validation

Run by the maintainer on the final change:

| Check | Result |
|---|---|
| `tools/tests/test_truffle_jvm_launch.py` | 5 passed; one is new and covers both JVM layouts |
| `make check-all` | PASS: 40 Java and 1,633 Protos tests, 0 failures |
