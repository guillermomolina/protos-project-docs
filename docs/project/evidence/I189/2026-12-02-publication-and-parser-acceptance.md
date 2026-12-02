# I189 — Published Protos-native parser and acceptance evidence

Date: 2026-12-02. Historical implementation/validation evidence, not a normative specification or design ratification.

## Identities and scope

- Product publication: [90daaf45391ab6104561d5f2dc4c57b212fec688](https://github.com/guillermomolina/protos/commit/90daaf45391ab6104561d5f2dc4c57b212fec688), `I189: Implement the complete Protos-native language parser`, verified on main; Maven version 0.4.264-SNAPSHOT. This is a main-branch implementation publication, not evidence of a tagged public release.
- [I189 #1236](https://github.com/guillermomolina/protos/issues/1236), [D271 #1238](https://github.com/guillermomolina/protos/issues/1238), [I185 #1208](https://github.com/guillermomolina/protos/issues/1208), [BUG047 #1246](https://github.com/guillermomolina/protos/issues/1246), [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241), [INC005 #1031](https://github.com/guillermomolina/protos/issues/1031).
- Approved D271-D1 candidate and approval provenance: [exact prior evidence](https://github.com/guillermomolina/protos-project-docs/blob/af562d1dcccf007481e81b6fd0d944cbf8e3a4eb/docs/project/evidence/D271/D271_D1_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_02.md). The earlier full normative audit and formal ratification were explicitly not certified. Implementation was subsequently published by the owner; this record does not retrospectively certify or waive the prerequisite.
- The 20-file product delta is confined to the source package, dependent acceptance fixture, Java test-only differential/oracle, Native acceptance script, Maven version and CHANGELOG. No production Java or normative specification changes. All 14 new source/test/script files include the project Part 5 license notice in the published diff. Existing modified source notices were not removed.

## Implementation

[Published Parser module](https://github.com/guillermomolina/protos/blob/90daaf45391ab6104561d5f2dc4c57b212fec688/protos/packages/source/Parser/module.protos) and [package documentation](https://github.com/guillermomolina/protos/blob/90daaf45391ab6104561d5f2dc4c57b212fec688/protos/packages/source/README.md). The existing protos-source package exports Parser, Lexer and Highlight. Parser.parse consumes one strict Lexer.lex result, produces the written Surface AST with half-open Unicode scalar spans and actual literal payloads, and optionally retains the original source and unchanged lexer pieces. Default retention is false. ParseError and ParserLimitError are package-local exports; lexical errors propagate. Structural budgets are inclusive, account for pending enclosing records, and use continuation-based recognition without recursive host-stack growth. No execution of analyzed source, new privilege, canonicalizer migration, bootstrap change or production frontend cutover is implied.

## Functional acceptance

Evidence provenance: maintainer-supplied local command transcripts and explicit confirmation in the active conversation. The coordination agent did not execute builds or tests.

| Gate | Result and boundary |
|---|---|
| Compilation and package contracts | PASS, reported before publication; focused hosted package route includes ParserContract, ParserGrammar and ParserLimits. |
| Initial bounded differential | FAIL with 11 discrepancies due to contextual return mutation-target lookahead in the existing Java parser. BUG047 was fixed separately; no discrepancy allowlist or weakening of the guest parser. |
| Bounded differential after BUG047 | PASS, 1 JUnit test, 0 failures/errors/skips, 8.731 s. |
| Opt-in exhaustive differential | PASS, 1 JUnit test, 0 failures/errors/skips, 409.7 s. 1,301 compared, 1,284 accepted, 17 rejected; 34/34 required own-source inputs accepted; 106 documents, 540 extracted Protos blocks, 523 accepted; Markdown exclusion protos/tests/conformance. |
| Ordinary suite isolation | PASS: explicit JUnit EnabledIfSystemProperty with protos.sourceParser.exhaustive=true; maintainer's git grep over Makefile, pom.xml, .github and scripts returned no activations. Bounded coverage remains automatic. |
| JVM and installed Native acceptance | PASS: SOURCE_PARSER_JVM_NATIVE_PARITY=PASS and SOURCE_PARSER_NATIVE_ACCEPTANCE=PASS. The script runs both modes' bounded smoke, independent Process isolation, package contracts and exact projections for 20 valid/invalid inputs. |
| make check-all | PASS, actual transcript: toolchain/PE guards, NATIVE_RUNTIME_COMPILATION_CHECK=PASS, Java smoke 40 tests / 0 failures/errors/skips, Protos Core 1,542 passed / 0 failed. Two previously baselined PE index risks remain, not newly introduced or proven safe. |
| Final integrated functional validation and whitespace | Owner explicitly reports all local tests pass and git diff check clean, then confirms I189 pushed. make test-all was the requested FULL final gate; its individual full-suite transcript/counts are not supplied in the final report, so the record does not invent them. |

Exhaustive command (manual only):

```sh
mvn test -Dtest='ProtosI189ParserDifferentialTest#exhaustiveRepositoryCorpusMatchesTheJavaOracle' -Dprotos.sourceParser.exhaustive=true
```

Local acceptance was conducted on the pre-version-bump candidate. The JVM and Native launchers both reported 0.4.263-SNAPSHOT, Native source revision 1ca66d47c685efb4db8f2c107f078adcf0e902d4 with source_dirty=true, artifact kind development-native-distribution, Linux x86_64, outer SHA-256 409124239765978fa4d0a60121111c8ca4d4c14da8187f3a1775e120cb302f9b. Native layout, no-JVM-plane and internal checksum checks passed. The version/CHANGELOG publication increment is 0.4.264-SNAPSHOT; no post-bump functional rerun is claimed. Dirty artifact metadata is not an immutable source-tree identity or a public release checksum.

## Performance baseline

GraalVM CE 25.6.5.1, JDK 25.0.5.1, Native Image optimization level 2, target compatibility, Serial GC, Truffle runtime compilation feature included. Both runs completed 10 deterministic workload families at sizes 32, 128, 512 and 2048, with 2 warm-ups and 5 measured repetitions per mode (lexer, full parser retention false/true). Across JVM and Native: 1,680 observations including 480 warm-ups, 1,200 measurements; identical final checksum 13426140. All timing values below are medians of the five measured rounds at size 2048, milliseconds, recomputed from supplied transcripts. The full parser includes strict lexing.

| Family | JVM lexer | JVM parse false | JVM parse true | Native lexer | Native parse false | Native parse true |
|---|---:|---:|---:|---:|---:|---:|
| flat | 89.923 | 338.702 | 341.437 | 101.443 | 348.159 | 382.234 |
| sequences | 932.624 | 1471.337 | 1985.080 | 762.610 | 2147.344 | 2042.906 |
| arguments | 138.081 | 378.571 | 375.123 | 135.061 | 472.072 | 346.588 |
| binary | 84.566 | 156.834 | 155.733 | 185.869 | 408.979 | 341.308 |
| postfix | 179.742 | 451.358 | 464.475 | 463.536 | 962.975 | 927.514 |
| groups | 50.664 | 170.502 | 162.022 | 99.499 | 400.719 | 528.255 |
| objects | 78.996 | 265.419 | 256.390 | 196.904 | 771.376 | 772.702 |
| closures | 189.586 | 441.239 | 447.322 | 475.784 | 1213.227 | 1202.938 |
| contextual | 1438.114 | 3928.627 | 3939.302 | 3813.399 | 10152.621 | 10017.087 |
| mixed | 1308.389 | 3990.539 | 4123.830 | 3796.560 | 10244.522 | 10397.375 |

Mixed size 2048: 137,216 scalars, 116,737 pieces, 63,489 labelled records. Mixed size 512 parse without retention: JVM 1060.833 ms, Native 2516.167 ms; quadrupling workload increases measured median by 3.76x and 4.07x respectively. Native/JVM ratios at size 2048 are about 2.90x for mixed lexing and 2.57x for mixed full parsing without retention. This warrants separate performance investigation, not a claim that the parser is incorrect. The observed slowdown predates parser-only work within these workloads. The precise causes, GC contribution, CPU effects and actual guest Tier-2 compilation remain unestablished. No cold-start, allocation/retained-heap, or guest Tier-2 measurement was supplied; Native build analysis is not proof of guest optimization. Fixed-order timings and limited warm-up do not establish peak throughput. No performance threshold or optimization claim is inferred. Do not repeat expensive measurements merely for coordination.

## Governance and remaining scope

The published ordinary parser is a concrete incremental self-hosting milestone. It does not replace the production Java lexer/parser, canonicalizer or compiler. PLAT083 remains the separate bootstrap/cutover investigation, and INC005 remains exploratory. D271-D1 exact owner selection is recorded, but the prior GITHUB010 full normative audit and durable ratification gate remain unresolved in the live record. This implementation evidence is not a D271 ratification or release of the prerequisite. I189 publication and functional acceptance are established; formal closure must reconcile that gate, remaining acceptance evidence (cold/allocations/retention/Tier-2 where applicable), and coordination postconditions. No priority/assignee/project relation invented.

The owner authorized direct publication of this bounded documentation record. Repository policies inspected: product AGENTS.md, AGENTS.work/IMPLEMENTATION.md, COORDINATION.md, REFERENCE.md; docs AGENTS.md and docs/project/README.md. Exact product delta, Parser export, package manifest, README, CHANGELOG and Maven version inspected. Documentation whitespace checked before upload (no trailing spaces, final newline); connector has no local Git checkout, so no separate executed docs git diff --check or Project/native dependency verification is claimed.
