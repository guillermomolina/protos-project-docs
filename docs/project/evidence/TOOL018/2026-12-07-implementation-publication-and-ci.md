# TOOL018 — Per-source external project test progress: publication and acceptance

Date: 2026-12-07. Non-normative implementation and closure evidence.

## Publication identity

- Owning issue: [TOOL018 #1367](https://github.com/guillermomolina/protos/issues/1367), closed by the merge.
- Pull request: [#1368](https://github.com/guillermomolina/protos/pull/1368), squash-merged on 2026-12-07 at 08:37:36 UTC.
- PROTOS_REVISION: [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3).
- Validated PR head: [cc4261d3cef353466bce7414a04b9fbe7a9952b2](https://github.com/guillermomolina/protos/commit/cc4261d3cef353466bce7414a04b9fbe7a9952b2).
- GitHub reports the same Git tree for the tested PR head and integrated commit: `1838b4136136798d4db404a8bb7e2abdcc3599c6`.
- Development version: `0.4.286-SNAPSHOT`; no release or specification revision change. [Pending changelog fragment](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/changelog/pending/TOOL018.md).
- Seven changed files, 520 additions and 25 deletions. Production changes are confined to two Protos files; Java changes are test-only.

## Implemented scope

External project progress now uses the validated package identity, selected manifest group and canonical project-relative SOURCE path. Each distinct SOURCE owning retained logical Cases has an independent progress group, ordered by first retained Case. The complete path distinguishes identical basenames in different directories. Deterministic lowercase UTF-8 percent escaping protects component boundaries and removes raw terminal control characters from group labels. No group is emitted for an empty retained sequence.

The grouping projection is built after selection and sharding, using existing progress machinery. It is not an execution or selection authority. Discovery, CaseRefs, listing JSON, scheduling, resource grants, captured output and repository-mode progress are preserved. No new Java production infrastructure, new design decision or language/specification change was required.

Revision-bound sources:

- [ProjectSuite.protos](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/protos/tools/test/ProjectSuite.protos) and [Main.protos](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/protos/tools/test/Main.protos).
- [Project policy fixture](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/protos/tests/tooling/project/tool017-project-identity.protos) and [external project integration tests](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/test/java/com/guillermomolina/protos/cli/project/ProtosTestToolExternalProjectPublicIntegrationTest.java).
- [Packaged-runtime smoke](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/dist/smoke/smoke_project_test_tool.sh) and [Test Tool guide](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/docs/guide/tools/test-tool.md#progress-in-an-external-project).

## Validation

Maintainer-supplied local command results and PR validation record:

| Gate | Outcome |
| --- | --- |
| Focused policy, architecture, public integration and progress regressions | 54 tests, zero failures, errors or skips; 03:04 Maven total |
| Portable JVM development distribution, dirty source allowed for pre-commit validation | DIST_BUILD: PASS; runtime projection, archive CRC, layout, source identity, runtime metadata and launcher mode PASS |
| External project installed-toolchain smoke | TOOL017_PROJECT_TEST_TOOL_SMOKE: PASS |
| Final local make check-all | PASS, including native runtime compilation checks |
| Local Java smoke | 40/40 PASS, as recorded in the PR |
| Local Protos suite | 1614 passed, 0 failed |

The local Protos suite reported 32 seconds. These are execution records, not comparative performance measurements. No independent local rerun, public release artifact or downstream website rerun is claimed.

GitHub Actions [FULL PR CI 47779827189](https://github.com/guillermomolina/protos/actions/runs/47779827189) independently verified: pull_request event, exact PR head above, attempt 1, completed successfully. All 20 returned jobs concluded success: prepare, compilerability, native-image, four Java parallel shards, Java serial, two Protos plan jobs, eight Protos suite shards, Protos foreign and the required `protos-pr-exhaustive` aggregate. The tested and integrated trees are identical.

## Closure

All bounded TOOL018 acceptance criteria are satisfied. The source-qualified groups, focal selectors, sharding, empty shards, parallel failure attribution, listing and identity preservation, and repository-mode compatibility are covered by the published regression tests. The earlier website repository-test failures identified in the issue motivation remain outside this scope. TOOL017 and D278-C1 are not reopened. No additional implementation slice or blocker is identified for TOOL018.
