# I207 / D294-C1-R3 — Safe byte publication and bounded reads: merge and validation

Date: 2026-12-11. Historical, non-normative implementation evidence.

## Publication identity

- Owning issue: [I207 #1463](https://github.com/guillermomolina/protos/issues/1463), automatically closed as completed by [PR #1474](https://github.com/guillermomolina/protos/pull/1474), merged 2026-12-11 12:26:14 UTC.
- Selected contract: [D294 #1462](https://github.com/guillermomolina/protos/issues/1462), R3 clause 3; [exact selection and owner approval](../D294/D294_C1_R3_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_10.md). R4 changes the editing measurement discriminator, not the publication contract.
- PROTOS_REVISION: [dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6](https://github.com/guillermomolina/protos/commit/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6).
- Tested PR head: 266f829cff1cdb2ac50172b0fecd1e5e7375714b; base: 39ac84993e81eec7df8391a293b27286ac407c63 (PERF080). Both the tested and published Git trees are df36a1b51189d64ca71b19334af672c565eedd97, independently read from GitHub.
- Development version remains 0.4.287-SNAPSHOT. Pending implementation and specification changelog fragments are retained under the GITHUB028 release-cycle policy.

## Delivered contract

- `std:io/files.readBoundedBytes(fs, path, maxBytes)`: strict existing regular-file admission, explicit inclusive octet bound, at most one extra octet to detect excess, no partial result, retained close/cleanup custody; no weaker open fallback or concurrent-content snapshot guarantee.
- `std:io/files.publishBytes(fs, path, entropy, expectedBytes, newBytes, maxBytes)`: synchronous independent Bytes snapshots and a frozen receipt with completion and observable outcome. Null expected content selects exclusive creation; non-null selects byte conflict checking before atomic replacement.
- Publication policy is composed in Protos, using private provider operations and existing namespace/open/File commitment, ordered I/O, cancellation and ownership mechanisms. Private staging is synced and closed before commitment; existing ordinary single-link writable target owner/group/mode must be compatible. Cleanup preserves exact operation Futures and owned staging identity; it never rolls back the destination.
- Initial publication provider is reinforced Linux with explicitly host-assured ordinary POSIX access profile and protected bindings. No inference from path, mode, provider name or ordinary CLI grant. No generic public permission/ACL/hardlink API, CAS guarantee, crash-durable namespace guarantee or portable publication fallback. Completion cancellation can coexist with committed publication; outcome distinguishes publication, retained staging and cleanup failure.
- Normative reconciliation, API documentation, guides, examples, tutorials and both pending changelog families shipped in the same PR. The library has 23 exports; a residual summary count of 22 in the library navigation table is documentation-only drift, not a public API restriction.

Pinned product sources: [Filesystem specification](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/spec/io/FILESYSTEM.md), [library module](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/protos/lib/io/files/module.protos), [private policy](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/protos/lib/io/files/internal/Publication.protos), [I/O guide](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/docs/guide/library/io.md), [public conformance case](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/protos/tests/conformance/library/io/publication/publish-bytes-public.protos).

## Validation

Local execution is owner-reported from the development container. Remote CI and tree identities were independently verified through GitHub.

| Gate | Result |
|---|---|
| Initial static and Truffle generated BCI compilation checks | PASS; no permanent compilation failures |
| JVM affected selection | 350 discovered; 347 passed after surface-test reconciliation, 3 environment-dependent omissions; 35/35 confirmation passed |
| JVM after PERF080 rebase | PASS, confirmed by the gated subsequent Native execution and PR record |
| Native O2 selected JUnit | 93/93, zero failures or skips: library 32, surface 3, Linux backend 52, embedding 6 |
| Native production rebuild | PASS, 105.75 MiB executable; 57 registered downcalls |
| Production Native ordinary-grant admission | PASS with genuine Entropy; IOError completion, unpublished outcome, no staging or cleanup error, zero filesystem effects |
| Final make check-all | Exit 0; 1617/1617 Protos cases |
| Final diff check | Owner-reported clean |
| Exhaustive PR CI | [30/30 jobs successful](https://github.com/guillermomolina/protos/actions/runs/48780558475); [required protos-pr-exhaustive check successful](https://github.com/guillermomolina/protos/actions/runs/48780558475/job/149973550147) |
| Tested/published tree identity | PASS |

Three JVM omissions were the existing Windows-only reserved names/junctions test and the same-/other-device bind-mount cases requiring host admission; not counted as passes. The initial Native 92/93 result exposed missing FFM registration for the independent signed timestamp probe, not the publication implementation. The exact registration was added only to [test reachability metadata](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/src/test/resources/META-INF/native-image/com.guillermomolina/protos-filesystem-tests/reachability-metadata.json); rebase and rerun yielded 93/93. No production FFM metadata expansion was required for that probe. The positive publication test uses explicit host assurance in Native JUnit, not the ordinary production CLI grant. Post-merge push CI was still running when inspected; PR acceptance is independently complete.

## Coordination and residual scope

- I207 is completed; no review gate remains for this implementation.
- D294 remains design-completed. [I208 #1464](https://github.com/guillermomolina/protos/issues/1464) is independently ready and was open at verification. [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465) now has only I208 as an unfinished implementation prerequisite, including its own CLI authority/provisioning and editor acceptance obligations. Do not mark the bundled editor delivered by I207.
- [INC008 #1267](https://github.com/guillermomolina/protos/issues/1267) remains an exploratory filesystem inventory: bounded reads and scoped safe publication are delivered; generic no-clobber rename, link creation, permissions/ACL APIs, automatic general temporary cleanup, and directory crash durability are not delivered by this work.
- GitHub native blocked-by list for TOOL019 was empty when read. Exact prerequisite I208 is textually documented; native dependency mutation is unavailable through the current connector, so reconciliation remains explicitly pending. Historical approved dependencies are not inferred from textual prose.
