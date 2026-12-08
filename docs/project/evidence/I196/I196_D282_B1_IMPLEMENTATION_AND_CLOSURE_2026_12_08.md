# I196 — Explicit Network and Resolver grants: implementation and closure evidence

Date: 2026-12-08.

## Stable identities

- [I196 #1384](https://github.com/guillermomolina/protos/issues/1384), native child of [D282 #1382](https://github.com/guillermomolina/protos/issues/1382).
- [D282-B1 owner-selected contract](https://github.com/guillermomolina/protos-project-docs/blob/cfe29f68a4081d73fae2a81fa2d1d2f0e6c32bf0/docs/project/decisions/tooling/D282_B1_EXPLICIT_EXTERNAL_PROJECT_TEST_NETWORK_RESOLVER.md) and [approval evidence](https://github.com/guillermomolina/protos-project-docs/blob/cfe29f68a4081d73fae2a81fa2d1d2f0e6c32bf0/docs/project/evidence/D282/D282_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md).
- [PR #1394](https://github.com/guillermomolina/protos/pull/1394), merged 2026-12-08 02:50:19 UTC.
- PROTOS_REVISION: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d), verified reachable from main.
- Accepted PR head: b70740f8c2eaf4bbfdc8d8956a6aa3f57a724bf7.
- [Final CI 47972394749](https://github.com/guillermomolina/protos/actions/runs/47972394749), attempt 1; [required aggregate](https://github.com/guillermomolina/protos/actions/runs/47972394749/job/147166761094).

## Published scope

The external-project Test Tool accepts independent, valueless, default-off, at-most-once `--allow-network` and `--allow-resolver` options only after the test subcommand and with explicit project selection. Leading application permissions remain unavailable to bundled Tools. Literal option values are not grants. The authorized capabilities appear only in the admitted Case's frozen environment after declaration rematerialization and signature validation; absent authorization means absent slot. Discovery, listing, valid empty shards and unadmitted Cases receive no grants. Existing host provisioning, fresh semantic Processes, custody and termination are reused. Network is ordinary host-authorized TCP, not a loopback-only sandbox; Resolver is independent. No new runtime class, provider, scheduler or fixture framework is introduced.

The 31-file PR contains two Protos production Tool files and three Java production wiring files, tests, distribution smoke updates, guides and independent changelog fragments. Normative eligibility is reconciled in [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/PROCESS_IO.md); see [Test Tool guide](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/docs/guide/tools/test-tool.md), [CLI guide](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/docs/guide/tools/cli.md), [product fragment](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/changelog/pending/I196.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/changelog/pending/D282-B1.md). Existing Network, Timing, Resolver, Actor and Future contracts are preserved; no new public release is asserted.

## Validation

Maintainer/PR-reported local evidence (not re-executed by the coordinating agent): Java compilation PASS, exhaustive focused regression validation PASS, confirmation 117/117 PASS, logical Case attempt bridge 15/15 PASS, make check-all PASS. Coverage includes independent grants, numeric loopback exchange, local resolution, declaration/import/Actor absence, cancellation and cleanup, concurrent Cases and malformed options.

The [initial run 47888246689](https://github.com/guillermomolina/protos/actions/runs/47888246689) had 18/20 successful jobs. [Native Image](https://github.com/guillermomolina/protos/actions/runs/47888246689/job/146872953368) built successfully, but two old Resolver smoke assertions expected exit 2 for trailing Test Tool options rejected in the Tool-owned configuration lane (actual exit 1). The aggregate failed because Native failed. The [corrected script](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/scripts/native-test.sh) keeps exit 2 for leading application permissions and other Tools, and expects exit 1 for the two invalid trailing Test Tool forms. No production change was needed for this correction.

Independently verified final run 47972394749 on the accepted PR head: all 20 jobs PASS, including four Java parallel shards, serial Java, eight Protos suite shards, foreign, compilerability, Native Image and required exhaustive aggregate. [Final Native log](https://github.com/guillermomolina/protos/actions/runs/47972394749/job/147162579341) confirms BUILD SUCCESS, TOOL-PREFIX-test status 2, TOOL-SUFFIX-test status 1, TOOL-MALFORMED-test status 1, NATIVE_RESOLVER_FAILURES=0 and NATIVE_RESOLVER=PASS. The [distribution project smoke](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/dist/smoke/smoke_project_test_tool.sh) includes the independent and combined grants and negative modes; a separate installed JVM/Native archive smoke run was not independently verified in this closure. No benchmark was requested or repeated.

## Closure and downstream boundary

GitHub auto-closed I196 as completed after merge. D282 remains closed as the previously ratified decision; its native child relation is verified. This is product implementation closure, not completion of the website migration. The separate consumer work must use an appropriate published release, preserve five real numeric-loopback HTTP transport checks with Network and Timing only (resolver: null), validate all 143 Cases, and retire the obsolete runner and fixture only after equivalent coverage and other consumers are checked. No website production authority change or consumer acceptance is claimed.
