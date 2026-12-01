# I185 — Protos-native lossless source lexer and highlighting: publication and conformance

Date: 2026-12-01.
Live work: [I185 #1208](https://github.com/guillermomolina/protos/issues/1208).
Approved contract: [PLAT079-C1](../../decisions/platform/PLAT079_C1_LOSSLESS_PROTOS_NATIVE_LEXER_RATIFIED_2026_11_27.md), [PLAT079 #1206](https://github.com/guillermomolina/protos/issues/1206).
PROTOS_REVISION=257ba17193a27f256466de1a661eac88c1f7adc5
IMPLEMENTATION_VERSION=0.4.259-SNAPSHOT
PACKAGE_VERSION=1.0.0

## Published product

The maintainer explicitly reported the commit and push. The exact [implementation commit](https://github.com/guillermomolina/protos/commit/257ba17193a27f256466de1a661eac88c1f7adc5) is the observed main head, with parent 473d7b59f395bb19becedbd633eda7e12f60616e (TEST012). GitHub commit metadata reports 44 changed files, 5,950 insertions and 28 deletions; verify against the exact commit file list. The Maven version and root changelog agree. One integrated implementation slice, not multiple publications.

- [Package manifest](https://github.com/guillermomolina/protos/blob/257ba17193a27f256466de1a661eac88c1f7adc5/protos/packages/source/package.toml) and [package documentation](https://github.com/guillermomolina/protos/blob/257ba17193a27f256466de1a661eac88c1f7adc5/protos/packages/source/README.md): ordinary first-party protos-source 1.0.0, Lexer and Highlight MODULE exports, package-local private SOURCE components and exact lock.
- Lexer.lex and Highlight.runs implement the selected lossless piece/run contract with strict and recovering recognition, scalar intervals, raw text and decoded String values, fresh diagnostic/limit errors, bounded resource policy, independent presentation roles. Unicode 17 XID and NFC, exact BOM/NUL and physical line-ending fidelity. No evaluation of source.
- Ordinary Protos implementation, including a bounded chunk accumulator, source cursor, UTF-8 helpers, Unicode reader/normalization, scanners and independent classifier. Shared data generated from the existing unicode17.bin with an offline carrier-generation option; Unicode notice updated. No file in src/main/java, Core, spec, Java lexer/parser, canonicalizer, runtime dispatch, Bytecode DSL, bootstrap or existing Java Unicode resource changed in the published file list. No new public std: protocol.
- Package-local tests, exact-byte fidelity fixtures, two test-only Java files, a bounded default differential test, an opt-in exhaustive differential method, section-selectable manual conformance and installed Native smoke scripts, and ordinary Protos benchmark workloads. The ordinary JUnit test performs one package run; the exhaustive method is disabled unless protos.sourceLexer.exhaustive=true. Static inspection of the published class confirms the separate opt-in annotation and bounded batching (200 inputs and 1,500,000 bytes, allowing an individual larger file rather than truncating it).
- Package staging and consumer authority remain ordinary. WEB016 owns site integration, HTML/Markdown/theme parity, budget enforcement and prospective TextMate-policy reconciliation. D271 owns the independently governed parser/source-model decision; I189 consumes that decision. No parser or compiler is implemented by I185.

## Maintainer-executed evidence retained in the active interaction

The following are reported pre-publication results, not tests rerun against the post-version-bump SHA. The maintainer supplied terminal output; there is no public raw-log permalink. The tested checkout had parent revision 473d7b59f395bb19becedbd633eda7e12f60616e and version 0.4.258-SNAPSHOT before publication. Exact post-version-bump equivalence of every local byte to the published tree was not independently hashed; the published commit and version metadata are verified separately.

| Gate | Observed result |
| --- | --- |
| Changed-path/whitespace checks | git diff --check and git diff --cached --check returned no diagnostics; targeted grep likewise clean, excluding intentional exact-byte fidelity fixtures. |
| Java test compilation | BUILD SUCCESS, 25.910 s total. |
| Ordinary differential | 2 methods reported, 1 intentionally skipped, 0 failures, 0 errors; class elapsed 7.605 s; BUILD SUCCESS. |
| Package contracts, JVM checkout | 5 suites, 69 tests passed, 0 failed, exit 0. |
| Generated carrier | SECTION carrier PASS (57540 bytes in 19 chunks). |
| XID | SECTION xid PASS (U+0000..U+10FFFF). |
| NFC | SECTION nfc PASS (100182 cases). |
| Exhaustive Java-oracle corpus and Markdown method | 2 methods executed, 0 failures, 0 errors, 0 skipped; combined class elapsed 521.7 s, Maven BUILD SUCCESS (9:08 total). |
| Native Image build | BUILD SUCCESS, 2:24 total; 97.32 MiB executable. |
| Native development distribution | CRC, layout, no-JVM-plane and internal checksum checks PASS; dirty allowed, development artifact, not public release. |
| Installed Native smoke | PASS smoke (27 checks); PASS independent Processes do not share mutable module state; PASS package contracts (5 suites, 69 tests); I185_NATIVE_SOURCE_LEXER_SMOKE=PASS. |

The manual Unicode command selected only carrier, xid and nfc, so its aggregate result was PARTIAL (contracts, corpus, markdown skipped in that invocation). Contracts and the Java-oracle corpus/Markdown gate have independent successful reports; do not relabel the partial invocation as a complete script PASS. The published test's corpus scope is the actual declared roots and exclusions, not every arbitrary file in the repository; no exact file/block counts were supplied. No need to repeat the passed expensive gates absent a relevant substantive change.

Native proof: GraalVM CE 25.6.5.1 / JDK 25.0.5.1, Linux x86_64, glibc ABI policy 2.39, observed maximum symbol 2.34; build container ol-10.3. The distribution was extracted outside the checkout into a temporary directory, and the smoke identified mode native. Development archive protos-0.4.258-SNAPSHOT-native-linux-x86_64.zip; outer SHA-256 31a73fbfe0cad232e5f55fb7c64e680bfd2e6498a12f9149e9f77121e4c74ae5. No public release or clean-source attestation is implied.

## Acceptance and closure boundaries

The substantive package implementation and the recorded targeted, exhaustive Unicode/differential and installed-Native functional gates passed as above. The default class stays below 10 seconds in the recorded run; this is test duration, not a lexer throughput benchmark. The opt-in class's 521.7 s includes the ordinary method. No claim of performance speedup from the accumulator or classifier representation changes.

No terminal result for the final make check / make test invocation was provided in this interaction. The owner reported push, not an explicit integrated-suite PASS. Cold/warm JVM and Native performance, allocation/throughput scaling, and actual guest Tier-2 evidence for this package remain unreported. The agent's report identified the directly applicable lexical/Unicode/value/module/error/encoding clauses inspected; do not upgrade this to a certified complete whole-document GITHUB010 audit. [CI for the exact published revision](https://github.com/guillermomolina/protos/actions/runs/46720395004) was in progress at evidence capture. Native Image host compilation is not guest Tier-2 execution evidence. Record the remaining evidence when available; do not weaken acceptance or allocate a duplicate issue.

The publication is recorded, not certified closed. I185 remains in review pending reconciliation of the remaining acceptance evidence. PLAT079-C1 is already selected/ratified; its feasibility evidence is materially advanced, but formal closure still requires the outstanding coordination/coverage verification. INC005 remains broad incubation; I189 remains governed by D271. No website migration or parser completion is inferred.

Coordination agent inspected the exact product commit, Maven version, changelog, package manifest/documentation, differential test and applicable root/coordination instructions, live related issues, project-record instructions, decision/registry records and CI status. No product tests or builds were executed by this agent.

## Subsequent maintainer confirmation — 2026-12-01

The maintainer explicitly confirmed: **"todos los tests han pasado en local"** (all tests passed locally). Record local test acceptance as PASS (maintainer report), following the requested final integrated validation. This supersedes the earlier lack of a local test-result report. The exact command transcript, per-suite totals, and separate make check result were not supplied; no specific command timings or non-test validation results are inferred. No tests were rerun by the coordinating agent.

The published product revision remains 257ba17193a27f256466de1a661eac88c1f7adc5. The exact-revision CI run 46720395004 was still in progress at this follow-up capture. Cold/warm performance, allocation/throughput scaling, guest Tier-2 evidence and outstanding normative/coordination certification remain distinct from local functional test success. Preserve the existing review disposition until those acceptance boundaries are reconciled; do not repeat already-passed tests merely to obtain duplicate evidence.
