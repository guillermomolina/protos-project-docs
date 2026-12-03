# PLAT083 — Native resource registration: successful bootstrap witness

Date: 2026-12-03. Non-normative experimental acceptance, not B ratification or shipping release acceptance.

Continues [registration diagnosis](2026-12-03-native-resource-cache-registration.md) at published I190-A product baseline 1b60de7e2ad851ed512d89eb833f20ecf21c56d3 (0.4.267-SNAPSHOT). Owner ran the temporary two-annotation change: ProtosCoreResource @InternalResource.Id(value = ProtosCoreResource.ID, componentId = ProtosLanguage.ID, optional = true), removal of direct internalResources registration from ProtosLanguage; existing strict class-based resource acquisition unchanged. A temporary test-only stack trace was also enabled; no exception printed. Temporary POM selected -H:-CopyLanguageResources -H:+IncludeLanguageResources; no seed or compiler backend edits.

## Observed results

- git diff --check clean before build; three modified Java files (two production annotations and one diagnostic test line).
- Native Image build with GraalVM 25.6.5.1 succeeded; executable target/i190-a/native-registered/protos-i190-a-probe, 102.19 MiB, Native generation 1m47s, Maven total 2m29s, completed 2026-12-03T07:45:05Z. Tests skipped during build.
- Generated META-INF/services/com.oracle.truffle.api.provider.InternalResourceProvider names com.guillermomolina.protos.execution.ProtosCoreResourceProvider.
- First implicit Engine in fresh executable process extracted the versioned Core resource at /home/vscode/.cache/org.graalvm.polyglot/protos/core/ff8a19b0711f656b861f6dbd991e8e2c52ceaa49ac0e5841e322a6e61cd30f0d. All bootstrap assertions passed.
- Separate explicit Engine process used existing files in the same versioned directory. All bootstrap assertions passed.
- Both reported rootPublishedBefore=false, 68 seeded sources, exact inventory and packaged byte hashes, no admission failure, one compiler Context and Core bootstrap, inner compiler Context identity, compiler Prelude numeric factory, frozen shared root, no application Process during parse-only, execution result 6, no post-readiness seed compilation, application recognized by Protos parser, guestParses=45.

| Registration | Resource mode | Implicit | Explicit |
| --- | --- | --- | --- |
| Direct | External | FAIL | PASS |
| Direct | Included | FAIL (NPE) | FAIL (missing sha256) |
| Provider-discovered | Included | PASS | PASS |

This controlled change removes both observed bootstrap failures. Source-level explanation is consistent with shared optional-resource supplier identity; exact runtime cache identities were not instrumented. No production fallback, forced explicit Engine, private Truffle mutation, or added production method. Optional describes discovery rather than permission to omit the distributed Core; existing strict acquisition remains. The ordinary Native profile uses default resource options. Recommend retaining the two registration annotations, removing test-only diagnostic printing and reconciling the experimental profile to the demonstrated included-resource mode, pending owner acceptance and focused packaged-Core JVM test. Full Native A09/A10 and shipping artifact acceptance are not implied by this bootstrap witness; remaining CoreRoot compatibility and tooling ownership decisions remain open. No version bump, benchmark rerun, product commit or issue closure.

## JVM regression witness (same local registration change)

Owner reports `mvn -Dtest=ProtosPackagedCoreEmbeddingTest test`: 5 tests, 0 failures, 0 errors, 0 skipped; class time 4.458 s; Maven BUILD SUCCESS, total 44.498 s, 2026-12-03T07:48:19Z. This validates the existing option-free packaged Core embedding, lazy binding acquisition, standard module imports, context sharing/isolation and Java argument admission under the changed resource registration. Product publication not yet reported; full implicit Native acceptance and poison remain outstanding. Do not repeat this focused JVM class merely to re-establish the same witness.

## Implicit-Engine Native A09/A10 acceptance (2026-12-03)

Owner executed the existing acceptance driver with `--phase native --phase native-poison --native-probe "$PWD/target/i190-a/native-registered/protos-i190-a-probe"`. Both selected phases passed; A09 and A10 passed, overall PARTIAL (unselected JVM/focused/exhaustive phases are not failures). Native A10 poison passed with the old Java source recognizer disabled on the candidate route. The reused ordinary image contained temporary test-only stack-trace instrumentation; this is feasibility evidence, not final shipping artifact certification. No seed regeneration outside the existing maintenance witness, no separate performance measurements. Exactly three compatibility differences remain in fresh-process Native root matrix, matching the prior JVM observations:

| Scenario | Baseline | Candidate |
| --- | --- | --- |
| structural | value:structurally-changed, rootFrozen=true | value:1, rootFrozen=true |
| missing | invalid CoreRoot error, rootFrozen=false | invalid CoreRoot error, rootFrozen=true |
| malformed | ParseError: Expected a primary expression but found RPAREN, rootFrozen=false | value:1, rootFrozen=true |

Owner reports clean `git diff --check`; the local product working tree contains only pom.xml, ProtosCoreResource.java and ProtosLanguage.java modifications. Product commit not yet reported. Native resource acquisition/implicit-engine feasibility is resolved by the provider-discovered resource registration; no exact runtime cache identity trace is asserted. Do not repeat A09/A10 without a changed precondition. Do not claim approval of CoreRoot deltas, complete production cutover or final installed distribution validation. PLAT083 remains open and I190-B remains gated by the exact integration/compatibility decision and ratification.
