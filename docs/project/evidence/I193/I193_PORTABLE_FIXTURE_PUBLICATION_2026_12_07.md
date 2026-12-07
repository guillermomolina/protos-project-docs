# I193 — Portable live read-only Filesystem fixture publication and acceptance

Date: 2026-12-07. Non-normative implementation and closure evidence.

## Publication identity

- Owning issue: [I193 #1372](https://github.com/guillermomolina/protos/issues/1372).
- [PR #1378](https://github.com/guillermomolina/protos/pull/1378), squash-merged 2026-12-07 at 13:18:36 UTC.
- PROTOS_REVISION: [c5e7099f5038fe4c38521899debaa4413f94cd43](https://github.com/guillermomolina/protos/commit/c5e7099f5038fe4c38521899debaa4413f94cd43), verified on main.
- Validated PR head: [bdcbc63703bf0e2960ee1ec501744e336fafbb54](https://github.com/guillermomolina/protos/commit/bdcbc63703bf0e2960ee1ec501744e336fafbb54); base 52c37d8a8bff0ec602657579ee1e5b43498148e3. Exact Git tree identity was not independently exposed by the connector.
- Authority: [D280-P1 ratification](../../decisions/language/D280_P1_PORTABLE_FILESYSTEM_AUTHORITY_RATIFIED_2026_12_07.md), [research and approval](../D280/D280_P1_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md); project-record revision d4dd568abceda4a5df624ea3be8381b54145efb3.
- Diagnostic provenance: [BUG052 #1370](https://github.com/guillermomolina/protos/issues/1370), closed as not planned under the former contract. D279 is partially superseded by D280, not reopened.
- 17 changed files, 2,004 insertions and 168 deletions. Development cycle 0.4.286-SNAPSHOT; no new release claimed.

## Implemented scope

The explicit external-project fixture grant selects an ordinary live read-only controlled namespace under the host assumptions of D280-P1. The standard read-only provider mediates exact-component resolution, grouped no-follow metadata, entries and existing regular-file acquisition. Each selected Case receives separate custody, with retirement of outstanding Files at cleanup. Invalid native components, static intermediate indirections, ambiguous classifications and denied or uncertain observations fail; only proven final or necessary-ancestor absence is reported absent. Final dangling links are observed without following. Stable selected channels retain File identity across ordinary same-kind pathname replacement. Mutations remain denied. Existing secure project/package/source custody and reinforced application providers retain their distinct guarantees; no automatic downgrade, new kernel requirement, guest API or Standard Library algorithm is introduced.

Normative reconciliation and implementation publish together. Revision-bound references:

- [FILESYSTEM.md](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/spec/io/FILESYSTEM.md), sections 20.1 and 20.5.
- [Test Tool guide](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/docs/guide/tools/test-tool.md).
- [NIO backend](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/src/main/java/com/guillermomolina/protos/execution/host/io/ProtosNioReadOnlyTreeFilesystemBackend.java).
- [Ordinary fixture regressions](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/src/test/java/com/guillermomolina/protos/execution/integration/filesystem/ProtosNioOrdinaryReadOnlyFilesystemTest.java) and [external project fixture](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/src/test/resources/tool017-external-project/tests/fixture/StrictObservationTest.protos).
- [Implementation fragment](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/changelog/pending/I193.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/c5e7099f5038fe4c38521899debaa4413f94cd43/spec/changelog/pending/D280-P1.md).

## Validation

Maintainer-executed local validation, as reported in the interactive record and PR:

| Gate | Result |
| --- | --- |
| Ten focused JVM classes | 179 accounted for; 176 passed, 3 skipped, zero failures/errors; Maven 02:39 |
| make check-all | PASS |
| Protos suite | 1,614 passed, zero failed |
| make test-native | PASS |
| Native TLS JUnit | 38/38 passed, zero skipped; peer integration and trust provenance PASS |
| Original independent external project reproduction | Baseline 5/14 passed, 9 failed; rebuilt Native 14/14 passed, zero failed, same original project and fixtures |

The reproduction was run with the checkout's rebuilt Native executable, not an installed public release artifact. No benchmark was requested or performed. The first attempt in the devcontainer found no temporary project; the subsequent invocation using the original copied project completed 14/14. The skipped tests are not counted as passes.

Remote [FULL PR CI 47826641502](https://github.com/guillermomolina/protos/actions/runs/47826641502) independently verified completed successfully for the PR head. All 20 returned jobs concluded success, including prepare, compilerability, native-image, four Java parallel shards, Java serial, two Protos plan jobs, eight Protos suite shards, Protos foreign and the required protos-pr-exhaustive aggregate.

## Owner-directed closure and limits

The owner explicitly directed that downstream website validation (24 repository and 91 functional cases) be performed by the website repository, and requested integration/closure based on the focused Protos acceptance. No downstream rerun or installed public release acceptance is claimed. Windows/macOS execution and the precise real-provider acquisition/revocation race remain unverified; shared cancellation regressions passed. The backend exceeds the preferred size guideline. Ordinary authorization depends on the documented controlled-namespace conditions, not adversarial topology protection. The owner accepts closure of the bounded fixture implementation; application opt-in [I194 #1375](https://github.com/guillermomolina/protos/issues/1375) and reinforced acquisition research [PLAT085 #1373](https://github.com/guillermomolina/protos/issues/1373) remain separate and open. No priority or assignment change.
