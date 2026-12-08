# PLAT083-C+ — Shared prepared code acceptance

Date: 2026-12-08. Owner-executed diagnostic evidence, not a product publication or a new normative contract.

## Custody and scope

- Product candidate: [e220c9b755d7705a939e88e87cf5dcb901c9e9be](https://github.com/guillermomolina/protos/commit/e220c9b755d7705a939e88e87cf5dcb901c9e9be), branch i190, verified local HEAD/origin/i190 and remote branch tip; working-tree status output empty. Artifact: target/protos-0.4.286-SNAPSHOT.jar. No JAR digest supplied in this run.
- Published prerequisite: [PLAT084-C / dee986a1ab492a864aef7fa5c55f5e6bf5927b4e](https://github.com/guillermomolina/protos/commit/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e), [PR #1376](https://github.com/guillermomolina/protos/pull/1376), [full CI](https://github.com/guillermomolina/protos/actions/runs/47830180166).
- Operational issues: [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241), [I190 #1249](https://github.com/guillermomolina/protos/issues/1249). Owner explicitly approved C+ on 2026-12-08: “Apruebo PLAT083-C+”. See [ratification](../../decisions/platform/PLAT083_C_PLUS_SHARED_PREPARED_CODE_RATIFIED_2026_12_08.md).
- Probes under target/i190-c-plus/frontend-lifecycle; temporary diagnostic Java only. No production edits or repeated full-suite/benchmark execution for this acceptance.

## Lifecycle measurement

Input: protos/lib/source/internal/ArrayBuilder.protos, 6007 bytes. Four rounds, retained Context, new Context sharing Engine, new Engine/Context. Six expressions each, probe PASS. Times in ms, interleaved within one JVM; not independent samples or statistical throughput measurements.

| Round | Retained parse | Shared init | Shared parse | Fresh init | Fresh parse |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1 | 983.872 | 160.402 | 396.116 | 358.530 | 535.101 |
| 2 | 304.502 | 99.116 | 224.487 | 311.438 | 486.028 |
| 3 | 247.455 | 81.726 | 244.306 | 257.799 | 351.437 |
| 4 | 133.020 | 57.238 | 132.052 | 217.377 | 358.495 |

Initial retained initialization 1021.944 ms. Final shared full cycle (open/init/parse/close) 190.213 ms; fresh 577.004 ms, about 3.03x. Shared parse converges with retained in this run; independent JVM/Engine warmup and workload ordering are confounders. No universal speed guarantee.

## Direct physical identity and isolation

PreparedCodeSharingProbe corrected after a diagnostic error: entryPlan() is Closure-specific and InvalidReturn.protos has a module entry. The final probe enumerates isRestored(group), rootNodes(group).getNodes() and each root.getCallTarget(), without restoring deferred groups. getCallTarget() may initialize a target of an already restored root.

| Inventory | First shared Context | Second shared Context | Separate Engine |
| --- | ---: | ---: | ---: |
| Prepared-code map entries | 70 | 70 | not reported |
| Restored physical groups | 502 | 502 | 492 |
| Deferred groups | 0 | 0 | 0 |
| CallTargets | 1606 | 1606 | 1589 |

70/70 original prepared map entries and 1606/1606 physical targets reused by identity; zero additional roots/targets, same restored root inventory. The separate Engine shares no target identities; the inventory difference is observed, not attributed to a particular cause. Same compiler language, distinct owner Contexts, frontend objects and private compiler Contexts. Equivalent Surface AST values with distinct identities, separate Engine AST parity, different-input AST distinction, concurrent per-Context parity, surviving Context and other Engine after first close all PASS. This is bounded probe evidence, not proof of every possible guest-state isolation path. General PLAT084 isolation/cancellation/ownership tests and exhaustive CI remain separate published evidence.

## JFR diagnosis

Existing lifecycle.jfr, 7 s, 259 Truffle compilation events, 216 successful, 43 unsuccessful, 14 explicit permanent failures, 7 Truffle deoptimizations (6 invalidating). Engine 1: 112 target IDs, 118 compilation events, 100 successful, 14 permanent failures, zero Truffle deoptimizations; fresh Engines 2–5: 30/37/35/29 target IDs, 32/41/37/31 events, 27/33/30/26 successes, no recorded permanent failures, 1/4/1/1 deoptimizations. Total distinct target IDs across Engines 243. Ordinary JVM deoptimizations (180) are not Truffle deoptimizations.

All 14 permanent failures are in Engine 1: too many loop explosion iterations in ProtosValueLookup.StructuralSelection.allOwnersFrozen(). Generated DSL code calls the method during cache initialization. Source diff of ProtosValueLookup.java against the local origin/main ref was empty. This establishes pre-existing source, not equal runtime frequency or absence of interaction with sharing. No production fix, compiler limit change, or fallback approved. Treat this as a separately tracked optimization concern, not a C+ ownership blocker; residual frontend cost remains a separate performance question. No new issue identifier allocated by this record.

## Functional and native evidence

Owner-supplied local smoke report inventory: 40 tests, zero failures/errors/skips; cumulative JUnit class time 90.247 s (not elapsed wall clock). Historical post-PLAT084 check-all log of 2026-12-07 reports 1614 passed, zero failed, with 40 Java smoke tests; exact historical command and timings below. The log does not independently attest the exact branch SHA at its start. No claim that current I190 has passed exhaustive PR CI.

Native smoke on candidate HEAD above: native executable target/native/protos, 118033448 bytes, SHA256 461c1cf0c1d4aa30e6305f7a70d4da50d39240b5f54fe4f130dc53c00d5d273e. Existing native-analysis report PASS: complete strict inventory and analysis, zero blocklist and NeverPartOfCompilation violations, graph diagnostic not run. Six focal checks PASS: bootstrap arithmetic, Closure execution, imports std:source/parser, std:source/lexer, std:source/highlight, invalid syntax rejected without tested internal Java exceptions. Existing binary and report reused; no fresh native build or exhaustive native regression run asserted. Artifact digest identifies the tested binary; no independent source-to-binary reproducibility proof.

## Historical timing reconciliation

Same reported command: make check-all JAVA_TEST_JOBS=6 PROTOS_TEST_JOBS=8. Before sharing: Protos phase 1460 s, wall 31:39.99, peak RSS 10171196 KiB. After PLAT084: original owner log 2026-12-07, 1614 passed, Protos phase 328 s, wall 16:59.86, peak RSS 3579768 KiB. Protos phase approximately 4.45x faster (77.5% reduction), overall wall approximately 46.3% lower, peak RSS approximately 64.8% lower. Historical comparison across revisions, not a controlled isolated causal measurement. Prior Java frontend phase estimates 31–33 s imply roughly 10x residual cost, but exact comparator revisions and equivalent workload conditions are not established. Do not equate test-smoke with check-all or repeat benchmarks without a changed need.

## Acceptance boundary

C+ ownership and lifecycle evidence accepted by owner. No claim of I190 merge, release, full production absence/cutover audit, independent per-method Java precedent completion, or exhaustive PR gate for this candidate. No production changes, new work slice, new semantic contract, general serializer, Engine forcing, or additional benchmark requested. Preserve prior B/C/C-R1 invariants except the explicitly superseded physical ownership restriction. Remaining implementation-specific gates must be reconciled in I190; the C+ selection is not to be requested again.
