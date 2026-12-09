# DIST030 — Protos v0.4.286 public JVM + Native prerelease verification (2026-12-09)

Formal owner: [DIST030 #1434](https://github.com/guillermomolina/protos/issues/1434). Public release: [v0.4.286](https://github.com/guillermomolina/protos/releases/tag/v0.4.286). This record documents the verified public release, not live issue state.

## Exact selection and authorization

- Development baseline: [bd90afa10b46581a9755e04bc7cc4dc6c36fede9](https://github.com/guillermomolina/protos/commit/bd90afa10b46581a9755e04bc7cc4dc6c36fede9), 0.4.286-SNAPSHOT.
- Public release-only candidate: [c1c4786b7db60d68f8aaf1d3488112838311547e](https://github.com/guillermomolina/protos/commit/c1c4786b7db60d68f8aaf1d3488112838311547e).
- Core specification 0.1.526; JVM_PLUS_NATIVE; GitHub Release ID 475057933; published 2026-12-09T11:07:46Z; prerelease=true; draft=false.
- The maintainer explicitly approved the [exact baseline and public version](https://github.com/guillermomolina/protos/issues/1434#issuecomment-7548676567), then separately [authorized publication](https://github.com/guillermomolina/protos/issues/1434#issuecomment-7548932083) of the exact candidate and manifest SHA-256 `988a79bf4c20ea7325070e668b2222fbf55c061b2ed7b9b5909838983a962534`.
- Independent GitHub tag and compare inspection confirms the lightweight public tag points at the authorized candidate. The candidate has exactly one parent, the selected baseline, and its sole change is the root Maven version transition from 0.4.286-SNAPSHOT to 0.4.286. Development main was unchanged during publication.

## Prerequisites and validation

- DOC031 closed following [PR #1437](https://github.com/guillermomolina/protos/pull/1437) and [exhaustive CI](https://github.com/guillermomolina/protos/actions/runs/48272498520), integrated product revision [c44cc9153ab0fdb46a3c3462498114012c2f8160](https://github.com/guillermomolina/protos/commit/c44cc9153ab0fdb46a3c3462498114012c2f8160). See [durable DOC031 evidence](https://github.com/guillermomolina/protos-project-docs/blob/9412663b32a75ade772da5636ffcb3135e096617/docs/project/work/DOC031/DOC031_LEARNING_MATERIALS_COVERAGE.md). Visual CJK acceptance was deferred; no complete visual coverage is claimed.
- The maintainer previewed and applied the existing implementation and specification consolidation commands: 52 implementation and 12 specification fragments, 66 changed paths, no executable or normative changes. Diff review, whitespace check and empty pending-fragment previews passed. [PR #1439](https://github.com/guillermomolina/protos/pull/1439) integrated the consolidation. [Required exhaustive CI](https://github.com/guillermomolina/protos/actions/runs/48281917426/job/148232851209) passed at PR head 209364db171885112e007a95fea90cac6daf9630; its Git tree is identical to the integrated baseline (6b3cfd6cad30577f4299c7ef5d64616c9f9d249d). Both pending directories contained only their README.md at baseline selection.
- I023 (#39) and B007 were verified closed. The blocker registry's current status entries were reviewed; no independent release blocker was identified. BUG044 remains an explicitly disclosed limitation.
- No local product tests were requested for the consolidation after the maintainer's explicit direction. Remote exhaustive CI was not bypassed.

## Distribution execution

The maintainer ran the existing `dist/prepare_release.py` in the canonical Oracle Linux 10 builder using the selected baseline. Reported results: DIST005_RELEASE_PREPARATION: PASS; DIST001_B5_ARCHIVE_VERIFICATION: PASS; DIST005_D1_MULTI_ASSET_ENVELOPE: PASS; COMMON_CANDIDATE_IDENTITY=PASS; CANDIDATE_FINAL_STATUS=CLEAN. Archive identity, runtime metadata, internal checksums, license and notices, and the independent release envelope passed. Both archive SHA-256 digests were also calculated by the maintainer and matched the manifest.

The first publisher invocation stopped because GitHub CLI was not authenticated in the devcontainer. The maintainer authenticated and resumed the existing `dist/publish_release.py` with the unchanged candidate and authorization. Reported DIST005_RELEASE_PUBLICATION: PASS, PUBLIC_TAG_IDENTITY=PASS, GITHUB_PRERELEASE_METADATA=PASS, PUBLISHED_ASSET_SET=PASS, PUBLISHED_ASSET_DIGESTS=PASS, RELEASE_MANIFEST_IDENTITY=PASS and RELEASE_PUBLICATION_AUTHORIZED=YES.

No additional product test suite, guest probe, smoke test, compilerability harness or benchmark was executed as part of distribution preparation or publication, consistent with [release policy at the selected baseline](https://github.com/guillermomolina/protos/blob/bd90afa10b46581a9755e04bc7cc4dc6c36fede9/AGENTS.work/RELEASE.md) and DIST027. Compilation and archive verification are not execution-test evidence.

## Verified public assets

| Asset | SHA-256 (GitHub API and authorized envelope agree) |
| --- | --- |
| protos-0.4.286-native-linux-x86_64.zip | 3b597f55b57c9b057a899767696c66945acc1d72b3747ccc0748647be1baa2b8 |
| protos-0.4.286-native-linux-x86_64.zip.sha256 | b9443777e4460be5a9cf6b91045e00766459dfac1531a6506e203fa7fb588f1e |
| protos-0.4.286-posix-jvm.zip | 5a7b205aecea90a2ac2c69304efc921f4c604c96d882b1ec04a9679c66d360ba |
| protos-0.4.286-posix-jvm.zip.sha256 | 5166f273ae665f9002092cfe5737a5d1e9720e291d701f791857f2d03b32220f |
| RELEASE_MANIFEST.txt | 988a79bf4c20ea7325070e668b2222fbf55c061b2ed7b9b5909838983a962534 |

Independent GitHub API verification matched the exact five asset names, metadata digests, tag and release identity. The publisher reported public downloaded-asset digest verification PASS; the independent API check did not repeat downloads. Release notes are the release body, not a sixth asset. Prepared release notes SHA-256: `80937cd61fb4c40516c978bcd8e14a4227406cd8746d2f6a7034201e4a23c849`.

Native: Linux x86_64, declared glibc minimum 2.39, observed maximum GLIBC symbol requirement 2.34, dynamic linkage, compatibility ISA build, Oracle Linux 10.3 build host, GraalVM 25.6.5.1/JDK 25.0.5.1, no external Java. Native ZIP 47,003,553 bytes. Portable POSIX/JVM fallback: GraalVM CE 25.6.5.1 for JDK 25.0.5.1, Truffle 25.6.5.1, expected HotSpotTruffleRuntime; ZIP 37,297,161 bytes. License and notices independently envelope-verified.

- [Native ZIP](https://github.com/guillermomolina/protos/releases/download/v0.4.286/protos-0.4.286-native-linux-x86_64.zip)
- [Portable JVM ZIP](https://github.com/guillermomolina/protos/releases/download/v0.4.286/protos-0.4.286-posix-jvm.zip)
- [Release manifest](https://github.com/guillermomolina/protos/releases/download/v0.4.286/RELEASE_MANIFEST.txt)
- [Live verification checkpoint](https://github.com/guillermomolina/protos/issues/1434#issuecomment-7549029117)

## Release delta and limitations

Compared with v0.4.272, the baseline includes portable Paths and capability-confined Filesystem utilities (LIB033), ordinary read-only Test Tool fixtures (I193), explicit variadic FFI (I195), interactive terminal screens (LIB032), external project test execution and per-source progress (TOOL017/018), explicit Network and Resolver grants (I196), terminal Hangul admission, mouse events, width measurement, background colors and reverse video (I197–I200), signal-independent resize (LIB034), semantic UI widgets and keyboard-only terminal modal presentation (I201), compatible Context executable sharing (PLAT084), TruffleString and internal execution improvements, Protos-first library optimizations, ActorGroup routing and Polyglot syntax error corrections, and DOC031 learning materials. I202 is not included in the published baseline.

Core 0.1 is experimental. The production Java compiler frontend remains authoritative; the Protos-native compiler frontend remains experimental. Native FFI supports a finite registered signature set; native libraries are trusted in-process code and external dependencies must be supplied. Portable JVM FFI requires a separately loaded provider JAR. Terminal rendering is backend-dependent, modal text editing is printable ASCII, and Markdown supports selected documented GFM extensions. BUG044 remains open for definitive recursive Closure execution resolution; a temporary 64 MiB guest carrier stack budget is not a resolution. No quantified performance gain or new platform support is claimed.

## Development-cycle handoff

The maintainer explicitly approved 0.4.287-SNAPSHOT after public release verification. [PR #1441](https://github.com/guillermomolina/protos/pull/1441) was observed open with squash auto-merge enabled and head afb7c617d743e9fe4543a01e5b192d1af8452a38 when this record was prepared. Integration and its required exhaustive CI were not yet verified. DIST030 closure remains contingent on that integration and the final cross-referenced evidence. The public release itself is complete and unaffected by this pending step.

English announcements for GitHub Discussions, r/Protos (Release flair), and the ProtosLang X account are maintainer-published; actual publication URLs are not yet available and are not release artifact gates.

## Durable coordinates

```text
WORK_ITEM=DIST030
PROTOS_BASELINE_REVISION=bd90afa10b46581a9755e04bc7cc4dc6c36fede9
PROTOS_REVISION=c1c4786b7db60d68f8aaf1d3488112838311547e
RELEASE_VERSION=0.4.286
RELEASE_MANIFEST_SHA256=988a79bf4c20ea7325070e668b2222fbf55c061b2ed7b9b5909838983a962534
DIST005_RELEASE_PREPARATION=PASS_REPORTED
OWNER_EXACT_PUBLICATION_AUTHORIZATION=PASS
DIST005_RELEASE_PUBLICATION=PASS_REPORTED
PUBLIC_TAG_RELEASE_ASSET_METADATA=PASS_GITHUB_API
DISTRIBUTION_PRODUCT_TEST_EXECUTION=NONE
NEXT_CYCLE_INTEGRATION=PENDING_AT_RECORD_CREATION
PROJECT_RECORD_REVISION=SEE_PUBLISHING_COMMIT_AND_LIVE_ISSUE
```
