# PERF049 — Typed root-call adoption and publication evidence

Date: 2026-12-06. Non-normative snapshot. Owner: [PERF049 #1230](https://github.com/guillermomolina/protos/issues/1230); parent [UPSTREAM007 #1229](https://github.com/guillermomolina/protos/issues/1229). Maintainer approved combined adoption after the measurements.

## Publication

- [PR #1319](https://github.com/guillermomolina/protos/pull/1319), merged 2026-12-06 02:25:56 UTC.
- Base: `01ac52d7b22915c4dead191c08d1aea4b437d4ec`.
- PR head: `2d11982ee48a0f269d90680afe725cbc1274fe6c`.
- [Integrated revision](https://github.com/guillermomolina/protos/commit/9f8adc779bacb54c474d53595b427020ec7b77dd): `9f8adc779bacb54c474d53595b427020ec7b77dd`.
- Head and integration tree: `f10ae675d4bfedae82bf871e6ef66753f29bfc6a` (identical).
- Three changed files, 401 insertions and 3 deletions: dispatcher (30 additions/3 deletions), existing test class (370 additions), pending changelog (1 addition). No new production class, version change or stack-budget change.
- [CI run 47596808608](https://github.com/guillermomolina/protos/actions/runs/47596808608), attempt 1: 20/20 jobs successful, including [mandatory exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/47596808608/job/145919939674), compilerability and Native Image. Finished 02:25:53 UTC.

## Implementation and source authority

`ProtosFunctionCallDispatchers.java`: extend existing typed invocation to captured-home direct, general source/builtin direct (framed), and known source/builtin indirect (including frameless). Preserve existing unobservable-home route, generic/frameless direct handling, caller preparation, B5, ReturnHome ownership, task and suspension sealing. Use the actual effective target for indirect and builtin selection; no alternate execution infrastructure. BCI remains -1. Source precedent: [released Truffle API](https://github.com/oracle/graal/tree/db58d6521e3030e12eb3a26bfb1a92f0123c6de9), [GR-81313](https://github.com/oracle/graalpython/commit/cb3e2dcefd6877db6fe22a096515e3dbf13c4ba5), [pinned CallDispatchers.java](https://github.com/oracle/graalpython/blob/a0c7f5ca28ae9773781a5d4291e91d33591d3a9b/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/CallDispatchers.java#L105-L240): `SimpleDirectInvokeNode`, `SimpleIndirectInvokeNode`, `executeBuiltin`, `executePFunction`, `@GenerateInline`, `@GenerateCached(false)`, `@Specialization`. Prior typed unobservable route from [BUG044 commit](https://github.com/guillermomolina/protos/commit/0d108637668d7e8e4284970c996f98ec412dabe8) is not new work.

## Local validation

Maintainer-provided output, GraalVM CE 25.6.5.1, Protos 0.4.286-SNAPSHOT. Focal Maven run: PERF032G7 25/25, PERF025 60/60, I115B 66/67. One newly added artificial-frame fixture lacked an explicit caller; corrected only the test to carry exact Activation, then reran that method (1/1). Aggregate focal evidence 152/152, not a single all-green invocation. Added framed home checks, native and source PIC saturation, slot redefinition, caller demand, guest error category and indirect suspension/non-local return checks. `git diff --check` clean; `make check-all` successful, 1614/1614 Protos cases, 28 s; static PE/BCI and Native runtime compilation gates passed. Historical baselined risks not claimed proven safe. Final source integration verified by remote CI.

## Equal-budget comparative measurements

Maintainer-executed diagnostic builds: baseline dispatcher from local HEAD, candidate dirty dispatcher, other checkout content held fixed, both 64 MiB. Exact local HEAD and SHA-256 values were saved by the runner to metadata.json but not included in the supplied console output; do not identify the later PR base as the measured baseline SHA. Artifacts retained locally at `target/perf049-comparison-sra4k4tp/`: before.jar, after.jar, Measure.java, metadata.json, samples.jsonl and corrected per-process logs. Both packaged using `make prepare-protos-tests` (tests skipped). Original benchmarks unchanged. Each run used a new JVM, the existing hosted executeFile API in a 64 MiB carrier, validated terminal Integer result, and measured elapsed time across one-shot bootstrap, execution and close. Ten alternating-order BEFORE/AFTER pairs for each mode/workload. Java arguments included `--enable-native-access=ALL-UNNAMED --sun-misc-unsafe-memory-access=allow -Dpolyglot.engine.AllowExperimentalOptions=true -Dpolyglot.engine.Compilation=true|false`. The false mode disables guest compilation, not JVM JIT. An initial run lacking experimental-option authorization failed before measurements and was corrected without rebuilding.

| Mode | Workload | Expected | Before median ms | After median ms | Reduction % | Paired median % | Faster pairs | SD before/after ms |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Normal | micro/closure-call | 42 | 1149.220 | 1130.533 | 1.63 | 1.42 | 8/10 | 36.744/31.096 |
| Normal | micro/method-call | 42 | 1133.156 | 1143.333 | -0.90 | 0.19 | 5/10 | 59.794/20.005 |
| Normal | runtime/polymorphic-dispatch | 15000 | 1217.805 | 1198.707 | 1.57 | 2.45 | 6/10 | 34.568/24.520 |
| Guest compilation disabled | micro/closure-call | 42 | 1033.746 | 1022.175 | 1.12 | 1.49 | 7/10 | 30.144/33.026 |
| Guest compilation disabled | micro/method-call | 42 | 1040.216 | 1025.484 | 1.42 | 1.16 | 6/10 | 34.299/23.807 |
| Guest compilation disabled | runtime/polymorphic-dispatch | 15000 | 1072.839 | 1062.896 | 0.93 | 0.74 | 7/10 | 34.159/26.196 |

Positive values represent elapsed-time reduction. 120/120 correct outputs; AFTER faster in 39/60 pairs. Five of six median elapsed times favor AFTER; normal method-call median is 0.90% slower. Results are modest relative to dispersion. Maintainer accepted the combined candidate; isolated A1/A2/A3 benefits, physical stack utilization, host inlining, allocation/GC differences, warmed steady-state and Native performance were not separately measured. No statistical certainty, per-call speedup, or independent route-specific gain claimed. Remote compilerability/Native gates establish acceptance, not benchmark gains.

## BUG044 remains independent

[BUG044 #1225](https://github.com/guillermomolina/protos/issues/1225) remains open/blocked on [oracle/graal #15311](https://github.com/oracle/graal/issues/15311). The temporary 64 MiB mitigation was integrated by [PR #1316](https://github.com/guillermomolina/protos/pull/1316) at the base revision above. The unchanged regression was run in ten independent processes for each dispatcher at 16 MiB using `PROTOS_REPOSITORY_TEST_SCOPE=core bin/protos test --jobs 1 --file protos/tests/conformance/regression/deep-recursive-closure-call-stack-capacity.protos`. Both 10/10 PASS; all return codes zero. The intermittent baseline failure did not reproduce, so no causal reduction in stack usage or definitive fix is established. Original 64 MiB budget restored and repackaged. Do not remove the temporary budget, weaken tests or close BUG044 on this evidence.
