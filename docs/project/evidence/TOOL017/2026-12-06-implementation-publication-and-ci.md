# TOOL017 — Implementation publication and exhaustive PR validation

Date: 2026-12-06. Non-normative implementation and closure evidence.

## Publication identity

- Owning issue: [TOOL017 #1355](https://github.com/guillermomolina/protos/issues/1355), closed as completed by the merge.
- Design: [D278-C1 #1350](https://github.com/guillermomolina/protos/issues/1350), already closed; [ratification at ee9408f731ddbed2f22fc46f25b6134eb8c8695c](https://github.com/guillermomolina/protos-project-docs/blob/ee9408f731ddbed2f22fc46f25b6134eb8c8695c/docs/project/decisions/tooling/D278_EXTERNAL_PROJECT_TEST_DISCOVERY_EXECUTION.md).
- Pull request: [#1361 — TOOL017: Support external project test discovery and execution](https://github.com/guillermomolina/protos/pull/1361), merged into main on 2026-12-06 at 16:52:02 UTC.
- PROTOS_REVISION: [0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d](https://github.com/guillermomolina/protos/commit/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d). The GitHub comparison with main was identical at reconciliation.
- Validated PR head: `90650f0193f23f30d0e8e221b0ee583b1b374f10`.
- Version at merge: `0.4.286-SNAPSHOT` from the exact published pom.xml. This is not a public release announcement.
- [Implementation changelog](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/changelog/pending/TOOL017.md).

## Published implementation

The bundled Test Tool supports ordinary external package projects selected explicitly with `protos test --project PATH`. Repository mode remains unchanged. A root `tests.toml` descriptor declares ordered, exact SOURCE membership and a default group plus optional named groups. Package preparation uses the existing package manifest, consistent lock and verified local dependencies. There is no recursive discovery, implicit registration, fallback or dependency acquisition. Listing, focal/exact selection, deterministic sharding and bounded jobs share the existing logical Case pipeline.

Project CaseRefs derive from package identity, canonical source path and test name. The package ID encoding reserves a prefix for hexadecimal UTF-8 fallback, avoiding collisions with already admissible corpus identities. Discovery has no Case environment and does not run bodies. Execution rematerializes and validates declarations in a fresh Process per Case. Test callables forward ordinary arguments; external Cases receive a frozen environment with private captured streams. Timing and read-only fixture filesystem access require explicit grants. The fixture selection is confined relative to the held-open project root without following symlink aliases. Captured output is optional, ordered by Case, attributed to CaseRef and stream, with escaped payload lines. Existing repository invocation uses no Case argument.

Revision-bound implementation and acceptance surfaces:

- [Project manifest policy](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tools/test/ProjectManifest.protos), [ProjectSuite](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tools/test/ProjectSuite.protos), [Main](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tools/test/Main.protos), [CaseRef](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tools/test/CaseRef.protos), [CapturedOutput](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tools/test/CapturedOutput.protos).
- [Test callable](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/lib/test/test/module.protos), [argument forwarding regression](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tests/conformance/library/test/test-argument-forwarding.protos), [project policy fixtures](https://github.com/guillermomolina/protos/tree/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/protos/tests/tooling/project).
- [External project public integration tests](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/src/test/java/com/guillermomolina/protos/cli/project/ProtosTestToolExternalProjectPublicIntegrationTest.java), [external project fixtures](https://github.com/guillermomolina/protos/tree/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/src/test/resources/tool017-external-project), including import boundaries, isolation, output, failure, fixture, Timing and offline Markdown rendering.
- [Read-only filesystem backend regression](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/src/test/java/com/guillermomolina/protos/execution/integration/filesystem/ProtosNioReadOnlyTreeFilesystemBackendTest.java).
- [Test Tool guide](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/docs/guide/tools/test-tool.md#testing-an-external-project), [distribution smoke](https://github.com/guillermomolina/protos/blob/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d/dist/smoke/smoke_project_test_tool.sh).

The diff includes guest-side policy and production Java changes at existing CLI, package resolver, filesystem and logical Case host boundaries. The native boundary inventory test was reconciled in the PR. The merge evidence does not establish an independent audit of exact Truffle equivalence for every Java change; no such audit is claimed here.

## Validation

The PR description reports focused tests and local `make check-all` passing. No independent local command transcript or separate focal test count was supplied for this reconciliation.

GitHub Actions [CI run 47673582818](https://github.com/guillermomolina/protos/actions/runs/47673582818), event pull_request, exact head `90650f0193f23f30d0e8e221b0ee583b1b374f10`: completed successfully. All 20 returned jobs concluded success, including:

| Lane | Verified outcome |
| --- | --- |
| prepare | success |
| java-serial and four java-parallel lanes | 5/5 success |
| compilerability | success |
| native-image (compilation inventory and regressions) | success |
| protos-foreign | success |
| core and libraries plan generation | 2/2 success |
| core shards | 2/2 success |
| library shards | 6/6 success |
| [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47673582818/job/146164503934) | success; revision-bound dependencies and coverage verification |

The [post-merge CI run 47675632517](https://github.com/guillermomolina/protos/actions/runs/47675632517) at `0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d` was in progress when inspected; no final result is claimed. Post-merge [Project status sync](https://github.com/guillermomolina/protos/actions/runs/47675634122) and [Issue intake](https://github.com/guillermomolina/protos/actions/runs/47675634147) completed successfully. The issue timeline records a Project status change after closure. The actual current Project field value was not exposed by the REST timeline.

The installed-toolchain smoke script and Make target are published. The script supports both extracted JVM and Native distributions outside the checkout, checks default execution (17 expected passes), focal execution (4 expected passes), deterministic disjoint shards, explicit grants, offline Markdown parse and HTML render timing, guest failure capture and verified dependency materialization. Those numbers are expected fixture assertions, not a separate observed execution result. Independent execution of that specific archive smoke on both distribution types was not established by the available run summaries. Do not equate Native compilation/regression CI with installed-archive smoke acceptance. No fresh tests or benchmarks were executed during closure coordination.

## Closure reconciliation

- D278-C1 remains the selected design; do not reopen it or duplicate its durable record.
- TOOL017 was already closed completed by PR #1361. The published implementation and exhaustive pre-merge gate are recorded here. No further implementation slice is inferred, and no issue is left in Review.
- Installed-archive smoke execution remains an explicit verification limitation, not a claimed pass. Downstream website migration and website-specific performance tests are separate from TOOL017; no website migration or speedup is claimed.
- No priority, assignee, milestone, release or unrelated issue changes are inferred.

