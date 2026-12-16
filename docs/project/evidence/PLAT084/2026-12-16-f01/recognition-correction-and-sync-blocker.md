# PLAT084 F01 — Recognition kernel correction and publication

Date: 2026-12-16. Product publication: [PR #1544](https://github.com/guillermomolina/protos/pull/1544), merged into main at 10:35:28 UTC. This is a bounded implementation publication, not final PLAT084 acceptance or a new architectural decision.

## Revision and integration identity

| Identity | Value |
| --- | --- |
| Baseline | `cea1864f6fe074290f05809a879826ac1cd8c483` |
| Substantive PR head | `41e1336d212204d869f310e4931719b43998dd1d` |
| Initial PR merge candidate | `6b814e0518bc5d3ac56e044cde988866b2dc0d0a` |
| FULL prospective validated commit | `f307962048496984bed14611065e980289680679` |
| Finalized head | `f4159c9d9df66b108374a198995cec77c637e61f` |
| Final acceptance candidate | `addc4d5947f2b86ecc6988f3d934ec33bea49502` |
| PROTOS_REVISION (integrated squash commit) | `e52bf22e64b44f675edc6598dfbf352822df9ee8` |
| Validated/finalized/acceptance-candidate tree | `2698f51599cba783e5d6ee27874cf24f7b7d62b1` |
| Version in integrated POM | `0.4.298-SNAPSHOT` |

- [FULL CI run 49773799856](https://github.com/guillermomolina/protos/actions/runs/49773799856), attempt 1: SUCCESS. The aggregate job [153347317380](https://github.com/guillermomolina/protos/actions/runs/49773799856/job/153347317380) confirmed prospective FULL validation at the validated revision above. Aggregate artifact 16988750182, SHA-256 `3c651d3e6c9880313cd0ccbdbae9983c00dab97c15d3fcf680a9a69d7b9372cf`.
- [Exhaustive acceptance run 49776367392](https://github.com/guillermomolina/protos/actions/runs/49776367392), attempt 1: SUCCESS. [Acceptance job 153348146599](https://github.com/guillermomolina/protos/actions/runs/49776367392/job/153348146599) emitted verdict ACCEPTED and equal validated, finalized and event-candidate trees. Acceptance artifact 16987366998, SHA-256 `2db9948e4ea13b03c0d69a40152bbec057ea579e7743dd138ffb4ae0ccc50ba3`. This was identity/evidence acceptance, not a second FULL test execution.
- The PR merge metadata, integrated POM, consolidated changelog, and product changes were re-read. The connector does not expose the integrated commit's root tree directly; equality of the three pre-merge trees is verified by the acceptance record, not an independently read fourth root-tree SHA. No claim is made that the entire historical SYNC audit passed in CI.

## Correction and architecture

The historical strict audit failed on a residual virtual Predicate.test(Object) call in ProtosStandardRecognition.Body.recognize. Isolated baseline probes reproduced this in String, Array, Integer, SmallInteger, BigInteger, Fraction, Float and Complex. The first attempted candidate was withdrawn. The published correction uses eight concrete Truffle DSL recognition kernels, with the existing builtin declaration/factory/root architecture, shared executable code, compact operands and installation-local receiver authority. It preserves exact family membership, receiver and arity checks and dynamic method selection. The existing native-body entry retrieves the uncached instance from the invoked declaration's factory; direct-body equivalence is tested for selected activations, not every embedding entry. No new root, ABI, Prelude, Task or lexical-storage infrastructure, guest primitive representation or normative specification changes. No matched throughput improvement is claimed.

Governing [value semantics](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/spec/semantics/VALUES_AND_COLLECTIONS.md). Mechanism-level upstream references used in the local investigation:

- GraalJS Bytecode DSL [JSIsArrayNode](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/unary/JSIsArrayNode.java#L61-L105) and [ArrayFunctionBuiltins](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/builtins/ArrayFunctionBuiltins.java#L145-L170): concrete specialization and adopted child/factory.
- GraalPy [TpSlotInquiry](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/type/slots/TpSlotInquiry.java#L133-L166): typed boolean execution and final adapter; [PyUnicodeCheckNode](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/lib/PyUnicodeCheckNode.java#L70-L104): generated boolean checks; [BytesCommonBuiltins.ConcatNode](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/bytes/BytesCommonBuiltins.java#L254-L265): generated factory and uncached execution; [CallUnaryMethodNode.callSelfMethod](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/call/special/CallUnaryMethodNode.java#L136-L142): code identity separate from invocation receiver.
- TruffleRuby [CallInternalMethodNode.getUncachedAlwaysInlinedMethodNode](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/methods/CallInternalMethodNode.java#L138-L176): existing declaration factory retrieval. This does not establish equivalence of arbitrary Protos activation semantics.

## Maintainer-executed local validation

| Batch | Validation | Observed outcome |
| --- | --- | --- |
| 2B | Isolated strict JVM recognizers | 8/8 PASS; 16 Tier 2 selected-root compilations, no warnings or residual Predicate.test |
| 2B | Focal JUnit; Protos conformance | 33/33; 29/29 |
| 2C | Shared ownership and architecture JUnit | 57/57 |
| 2C | Historical unchanged BACKGROUND plan | 81/81 PASS; 8.6 s |
| 2C, 2G | Historical strict SYNC | TIMEOUT at 120 s and 300 s; no completed corpus summary, no observed explicit compiler failures, perf warnings or residual Predicate.test |
| 2E | Native build and functional recognition | PASS; 8/8 probes, 29/29 focal and 81/81 historical |
| 2F | I115, topology and Rosetta regressions | 703 PASS, one opt-in diagnostic skipped; no failures |
| 2F | Native strict dynamic programs | 8/8 PASS; 34 Tier 2 events across programs, no individual builtin attribution |
| 2G | check-all | PASS, 1626/1626 Core and 40/40 smoke JUnit |
| 2G | Native runtime-compilation reachability | Complete global inventory, zero blocklist and neverPartOfCompilation violations |

Before the substantive commit, the maintainer reverified all eleven candidate source hashes and added the pending changelog fragment without changing the root POM or consolidated changelog. GITHUB034 subsequently consolidated the fragment and incremented the version in the separate finalization commit. The user-executed local tests preceded metadata finalization. FULL CI tested the deterministic prospective finalized candidate.

## Independent defect: BUG058

[BUG058 #1543](https://github.com/guillermomolina/protos/issues/1543) remains open. The 300-second SYNC acquisition recorded 633 completed compilations, 442 deoptimizations and 92 local-tag invalidations. Batch 2H identified [RepositoryCorpusPlans.load](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/protos/tools/test/RepositoryCorpusPlans.protos), selector `protos-root:d0ea7cd2c6d7abba`, span 2273+10652. Batch 2I isolated that root; Batch 2J built the original baseline from an exact Git archive and used identical JVM, strict options, historical corpus, selector and twelve runtime dependency hashes. Both processes timed out (exit 124) at 60 seconds with five Tier 2 compilations, five local-tag invalidations and no other root compilations.

| Attempt | Initial IR (both) | Baseline final IR | Candidate final IR | Baseline code B | Candidate code B | Baseline ms | Candidate ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1418 | 1150 | 1147 | 5617 | 5601 | 591 | 561 |
| 2 | 7944 | 5860 | 5800 | 23841 | 23469 | 5364 | 5701 |
| 3 | 9016 | 6624 | 6564 | 27397 | 27021 | 10182 | 9920 |
| 4 | 10171 | 7471 | 7411 | 31458 | 31086 | 14431 | 14961 |
| 5 | 11311 | 8301 | 8241 | 35354 | 34986 | 21000 | 20464 |

The raw automated exact-graph comparison returned NOT_DEMONSTRATED because optimized metrics were not identical. The matching initial IR sequence, semantic root, invalidation sequence and growth establish that this isolated pathology predates F01. They do not prove the full baseline strict audit outcome, precise cause of the transitions, or statistical performance equivalence. Generated Truffle setCachedLocalTagInternal updates the tag and invokes reportReplace; the affected local indices and lifetimes require separate investigation. Do not remove or bypass standard Truffle profiling, splitting, quickening, boxing elimination or continuation infrastructure; do not suppress warnings or inflate thresholds. No BUG058 fix or Phase 2/4 attribution is approved.

### Local evidence identities

Raw archives remain local, not uploaded. The archive SHA-256 values were recorded in the prepared local evidence packet.

| Archive | SHA-256 |
| --- | --- |
| plat084-f01-batch2b-20261216T084255Z-compact.tar.gz | `3e13a1db8fe3e3b3276fcdf53a910c3c908fd70cebba84d1390decdcad1458e7` |
| plat084-f01-batch2c-20261216T084739Z-compact.tar.gz | `c476b6759ab4490ba9198e0161c42998848cc422e872514eb06b01d4cab36830` |
| plat084-f01-batch2d-20261216T085515Z-compact.tar.gz | `5c6d1e74611f000b606828392d9c5d29dba7d5df4cc7a31222e86ae0e40c1e88` |
| plat084-f01-batch2e-20261216T090123Z-compact.tar.gz | `81d6138b240af6d05e3822e4357445c8818eeb31a0c03a1ded93620fbf07a53b` |
| plat084-f01-batch2f-20261216T090856Z-compact.tar.gz | `02c505362fdbf2fa094c8ebb247b3d22eeef17de9f6fe0ac747f070929056839` |
| plat084-f01-batch2g-20261216T091754Z-compact.tar.gz | `f4278c5d613b5342462364ad923d3bb02d766ada5410267feddb3eb0b234c30b` |
| plat084-f01-batch2h-20261216T093016Z-compact.tar.gz | `814e1c485dbbe98b81fb9927c4700cc4c6c155727218bde19cdce6981d6eb4bf` |
| plat084-f01-batch2i-20261216T094202Z-compact.tar.gz | `9243ba1255f81f7d4aca061154568b36a7d9314bd8073d395cf69b6456821567` |
| plat084-f01-batch2j-20261216T095034Z-compact.tar.gz | `543a253c4c4b1bb8c18bdc1aa2e1292c5fc88c151a1374d8c1f8f893a52279f0` |

Baseline JAR SHA-256 `d47626f5039d08c1f20e40d469bf8b99d710a2d73c9ffb773cc486bfb0dc1adc`; local candidate JAR `0ec8fad0e768d4682f9cadba574f5860ea31d5a9b812034e1d41c875d6fe2d6b`; Native executable `49971381850614b7e8fbd59d6bd6fd90fe3decb83e6bdaf71ed1267b6618d0a9`.

## Disposition

F01 is a delivered incremental correction, not a standalone formal Issue. [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) remains open and actionable for subsequent convergence; no unrelated phase, ratified hybrid architecture, dependencies or paused performance work is changed. BUG058 remains separately actionable. Both unmodified strict modes remain required for final PLAT084 acceptance. No gate waiver or new semantic decision is inferred. The earlier uncommitted evidence packet is superseded as a publication-status record by this integrated revision; historical observations remain unchanged.
