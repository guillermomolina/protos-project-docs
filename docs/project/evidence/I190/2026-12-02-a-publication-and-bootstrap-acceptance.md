# I190-A — Experimental frontend bootstrap publication and acceptance

Date: 2026-12-02. Non-normative evidence; not production cutover approval.

## Revision and authority

- Product publication: [1b60de7e2ad851ed512d89eb833f20ecf21c56d3](https://github.com/guillermomolina/protos/commit/1b60de7e2ad851ed512d89eb833f20ecf21c56d3), `0.4.267-SNAPSHOT`, “I190-A: Bootstrap an experimental Protos-native compiler frontend from a generated Surface AST seed”.
- Parent of publication: `4af16e2461e92d2448e1da92c1af9b0cdef141d0`. The stage-zero build checkout was `e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8` plus the uncommitted reconciled A changes. The intervening commit changes CI/toolchain/Makefile, not frontend implementation.
- [I190 #1249](https://github.com/guillermomolina/protos/issues/1249), native parent [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241). [Owner authorization and release-aligned input](https://github.com/guillermomolina/protos-project-docs/blob/ea9d27d620108deca4a1194a6f699c6884c2ba4c/docs/project/evidence/I190/2026-12-02-a-owner-authorization-and-release-aligned-implementation-input.md).
- [D272-C1 ratification](https://github.com/guillermomolina/protos-project-docs/blob/241ceaf07a9d03483f40739f6bcbf8774d94285c/docs/project/decisions/language/D272_C1_FRONTEND_STANDARD_LIBRARY_RATIFIED_2026_12_02.md), [I191 #1252](https://github.com/guillermomolina/protos/issues/1252). A was reconciled with the published library layout before publication.

## Implemented candidate

The experiment uses a finite generated Java Surface AST seed; the generator and recognition are ordinary Protos. A private lazy compiler Context per owner uses existing Core initialization, module execution, direct typed Surface projection, canonicalization, binding analysis and the sole Bytecode DSL backend. The existing Java lexer/parser remains the ordinary production authority and independent oracle, not a candidate fallback. The experimental owner is test-scoped.

Current canonical MODULE keys are `std:source/parser` and `std:source/lexer`; SOURCE keys use exact Standard Library paths. The inventory, emitter and maintainer direct-file entry are `protos/lib/source/internal/bootstrap/sources.txt`, `protos/lib/source/internal/bootstrap/SeedEmitter.protos` and `protos/lib/source/internal/GenerateBootstrapSeed.protos`. The existing Standard Library resolver and whole-lib internal resource packaging replace former package-specific routing and packaging. No compatibility package or duplicate authored frontend.

## Human-executed evidence

The owner supplied the local execution output and subsequently confirmed publication, clean git diff check, and all local tests passing. The agent verified the published commit, version, changelog, and paths by reading GitHub; did not execute product tests. The full ordinary suite was reserved for B; the owner's final statement does not establish a separately witnessed full-suite command.

### Before I191 reconciliation (historical candidate)

- A01 positive bootstrap and six negative admission witnesses passed; exact 68-source closure, 23 initialized modules, 45 guest recognitions. A02/A03 full self-parse and deterministic regeneration passed on JVM. A04 Surface/Canonical parity passed after null-safe inert traversal correction; A05/A06 passed. A07 established the three compatibility deltas below, rather than semantic parity. A08/A10 passed targeted tests.
- JVM poison: immediate assertion at legacy parser and lexer entry points; bootstrap, application Core, ordinary source, imports and self-parse succeeded on candidate route. Routes SEED/GUEST.
- Experimental Native built successfully; explicit Engine bootstrap, parity, whole-inventory maintenance, embedding, isolation, cancellation, root matrix and Native poison passed. Ordinary implicit Engine internal-resource acquisition failed. No unconditional Native acceptance is claimed.
- Consolidation: opt-in expensive tests, one shared initialized owner for compatible witnesses, maintenance separated from ordinary suite, independent Surefire outcomes, bounded subprocesses and isolation, exact cancellation classification/closure/reference release, probe contract, isolated Native poison build. After correction to cancellation observation, two targeted JVM cancellation tests passed (91.18 s). Native explicit Engine isolation and cancellation: 52 PASS witnesses. Launcher synthetic smoke passed.
- Original-frontend-only Native diagnostic: in a fresh executable, first implicit Context resource acquisition failed (missing packaged sha256), second succeeded; original Java frontend eval of 1+1 likewise failed first and succeeded second. This confirms the symptom is not unique to the guest frontend; no exact upstream root cause or remedy established. Do not repeat this diagnostic merely to reconfirm it.
- Earlier static check rejected the experimental deferred initialization option. Its test now explicitly checks the exact experimental profile args and retains all production restrictions. Targeted guard test and owner-reported check-all passed.

### After I191 reconciliation (published candidate)

Stage-zero: Maven package BUILD SUCCESS (33.146 s), 279 library files packaged. Protos 0.4.266-SNAPSHOT; GraalVM CE 25.6.5.1+2.1 / Java 25.0.5.1 / JVMCI 25.6-b29. Checkout launcher SHA-256 `7d60556509776eccd5dceadccdf43e2fc9f011e3a9b91637d5b27ee0ada004fb`; selected JAR SHA-256 `ea5c4cf7da7b052659424a89f58dd7ca716a77c3a57e2ea98eaedbca34c77f52`. The launcher recorded individual runtime JAR hashes and Java identity in local target/i190-a/stage0-provenance.txt. Generated seed: 1,849,363 bytes, 68 sources (45 Core, 16 source-analysis library, 7 other Standard Library dependencies), generator identity std:source/internal/bootstrap/SeedEmitter 1.

- `mvn -DskipTests test-compile`: BUILD SUCCESS (42.148 s).
- `JAVA_TOOL_OPTIONS="-Xbatch" mvn -Dprotos.i190a=true -Dtest='ProtosI190AFrontendTest#a01*+a02*+a08PostReadinessFailureEvictsTheModuleAndKeepsTheOwner+a10*' surefire:test`: 5/5 PASS, zero failures/errors/skips, 262.3 s. Bootstrap exact closure 68, 23 initialized modules now under canonical library paths, 45 guest parses; all six negative admission cases witnessed.
- `JAVA_TOOL_OPTIONS="-Xbatch" python3 scripts/i190-a.py accept --phase jvm-poison`: phase PASS, A10 PASS; overall PARTIAL (only one selected phase).
- `mvn -Pnative-i190-a -DskipTests package`: BUILD SUCCESS; Native Linux x86_64 experimental image 100.19 MiB executable, 4,137 runtime-compiled methods, contract ends std-source-layout-1.
- `target/i190-a/native/protos-i190-a-probe -Dprotos.i190a.explicitEngine=true bootstrap`: all 16 PASS witnesses, including exact inventory closure, exact packaged hashes, one private Context/Core bootstrap, parse-only no application Process, parsed program result 6, no seed compilation after readiness and guest recognition.
- Same executable, explicit Engine, `maintenance "$PWD"`: all 68 individual self-parses guest=true and seedEqual=true; complete inventory including UnicodeData, regenerated seed byte-identical, inventory order preserved, exact input bytes, generator compiled by candidate, both witnesses share one initialized frontend. Six aggregate PASS witnesses. This validates relocation and regeneration without rerunning the whole historical matrix.
- Final `git diff --cached --check` / `make check-all` requested; owner confirmed clean diff and all local tests passing on publication. No benchmark measurements repeated. Full historical matrix, post-relocation Native poison, complete ordinary suite and installed-production cutover are not claimed as freshly executed on this revision.

## Compatibility and remaining gate

A is published as feasibility evidence, not unconditional acceptance or PLAT083 ratification. The exact unresolved CoreRoot observations from the historical A07 matrix, on JVM and explicit-Engine Native, are:

| Witness | Baseline | Candidate |
|---|---|---|
| Structurally changed Object | value:structurally-changed, rootFrozen=true | value:1, rootFrozen=true |
| Missing Object source | error, rootFrozen=false | error, rootFrozen=true |
| Malformed Object source | ParseError expected primary found RPAREN, rootFrozen=false | value:1, rootFrozen=true |

Cancellation during root publication leaves an unfrozen partial root with already-created slots; a later ordinary bootstrap publishes the root correctly. This is observed behavior, not an approved change in compatibility policy.

Native ordinary implicit Engine: unresolved packaged internal-resource failure; explicit Engine and resource copying are experiment configuration only. No required explicit Engine for ordinary clients, unsupported Truffle reset or resource fallback has been approved.

A's production seam and generated seed are an experiment. Before B, PLAT083 must resolve the exact CoreRoot/invariant and implicit Engine compatibility contract, audit production Java methods/annotations/behavior against release-aligned upstream precedent, finish the GITHUB010/GITHUB021 decision packet, obtain explicit owner approval and durably ratify it. Do not quietly accept a semantic change or use the experimental seam as production authority. I190-B then integrates every production and tooling consumer, removes the handwritten Java lexer/parser from normal build and shipped artifacts, and runs its final complete validation. No hidden fallback, second execution backend or new general serialization. No repeat of I189 benchmarks or already demonstrated A feasibility without a concrete changed precondition.

The current I190 issue covers both slices and remains open; PLAT083 remains open. This record is evidence only, not a decision or formal closure.
