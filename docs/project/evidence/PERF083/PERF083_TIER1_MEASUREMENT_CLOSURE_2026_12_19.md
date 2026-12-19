# PERF083 — Array iteration gap is a Tier 1 measurement artifact

Closure evidence, 2026-12-19. Non-normative; live coordination remains in the product repository.

## Identity

- [PERF083 #1559](https://github.com/guillermomolina/protos/issues/1559), closed as not planned. No Protos production change.
- PROTOS_REVISION: [ec0254486fd0e532151c0fff67ef6da273a9ae09](https://github.com/guillermomolina/protos/commit/ec0254486fd0e532151c0fff67ef6da273a9ae09), Protos 0.4.303-SNAPSHOT, GraalVM CE 25.6.5.1.
- Benchmark evidence: `guillermomolina/protos-benchmarks` reference campaigns `CMP-cbd4bf4-protos-ec025448` (issue baseline), `CMP-f6c463d-protos-ec025448` and `CMP-8835532-protos-ec025448` (idle host, revision [d64ae3489cf518b0c01893ef7a973873d45d7f0a](https://github.com/guillermomolina/protos-benchmarks/commit/d64ae3489cf518b0c01893ef7a973873d45d7f0a)).
- The attribution diagnostic (`ProtosPerf083ArrayIterationCensusTest`) was local and uncommitted; its results are recorded in the issue work updates.

## Finding

The issue reported Protos at about 500 ns per call on `array-iteration-sum`, `-for` and `-callback`, 2–3× the best peer. The reference policy for these workloads is 50 warmup and 10 steady samples of 1,000 calls (60,000 calls, about 40 ms).

A long-window traced run of `array-iteration-sum` in a single Context built like the benchmark surface showed:

| Point (samples of 1,000 calls) | Event | ns/call |
|---|---|---:|
| −50 | `run` installed at Tier 1 | ~990 |
| −48 | `run` Tier 2 queued | |
| 0–9 (reference steady window) | still Tier 1 | 600–750 |
| 252 | `run` Tier 2 installed (211 ms compile) | |
| 323 | host `Value.execute` Tier 2 installed (226 ms compile) | |
| ≥325 | steady | ~150 (median 158.3, min 144.6) |

At Tier 2, Protos is about 150 ns, below TruffleRuby (about 179–188 ns). The reference window ends long before Tier 2 compilation, which takes more than 200 ms per target. The intermittent 330–370 ns level seen in later campaigns is processes caught mid-transition.

Consequences:

- The about 130 ns Array literal construction cost observed during attribution is a Tier 1 effect. The copy-on-write constant literal candidate (GraalJS `ConstantArrayLiteralNode` precedent) is withdrawn; it would also have required a `src/AGENTS.md` rule 5 exception.
- Shared-Engine lexical lookup cost (`ProtosLexicalSelectionNode.readOwnerOrNull`) and the fixed host-entry boundaries belong to PLAT084 [#1366](https://github.com/guillermomolina/protos/issues/1366), not to this issue.

## Limitations and follow-up

- One traced run inside the development container. Compile times vary, but the margin (more than 200 ms of compilation against a window of about 40 ms) is large.
- The idle-host campaign `CMP-8835532` still uses the 50 × 1,000-call policy and reports Protos at 411–561 ns on these workloads; those values are Tier 1 numbers, not a Protos gap.
- Follow-up belongs to `guillermomolina/protos-benchmarks`: extend the Array workload warmup, or wait for last-tier installation before steady samples, then re-baseline. The cross-runtime interpreter gap on loop workloads is tracked separately as [PERF084 #1560](https://github.com/guillermomolina/protos/issues/1560).
