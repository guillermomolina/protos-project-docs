# DIST031 — Protos v0.4.287 public JVM + Native prerelease verification (2026-12-13)

Formal owner: [DIST031 #1455](https://github.com/guillermomolina/protos/issues/1455).
Public release: [v0.4.287](https://github.com/guillermomolina/protos/releases/tag/v0.4.287).
This is a durable evidence snapshot, not live issue or scheduling authority.

## Exact selection and authorization

- Development baseline: [994dd4b6514bdada8f7d285da2e627eefe1d7ea3](https://github.com/guillermomolina/protos/commit/994dd4b6514bdada8f7d285da2e627eefe1d7ea3), 0.4.287-SNAPSHOT.
- Public release-only candidate: [e55197acf55b418941d427b86f218deeb43e2a4e](https://github.com/guillermomolina/protos/commit/e55197acf55b418941d427b86f218deeb43e2a4e).
- Core specification 0.1.527; JVM_PLUS_NATIVE; GitHub Release ID 480319643; published 2026-12-13T10:58:07Z; prerelease=true; draft=false.
- The maintainer explicitly approved [baseline selection](https://github.com/guillermomolina/protos/issues/1455#issuecomment-7670843646) and separately [exact publication](https://github.com/guillermomolina/protos/issues/1455#issuecomment-7670932621) of the candidate and manifest SHA-256 `2a289933e4f6daf1c375569e0ab0c3a70afdb86231fb8fdd76ac5936cce317dc`.
- Independent GitHub tag and commit inspection confirms a lightweight tag at the authorized candidate, with exactly one parent (the selected baseline) and only the root pom.xml version transition from 0.4.287-SNAPSHOT to 0.4.287. Main remained at the consolidated baseline during publication.

## Prerequisites and validation

- The maintainer previewed and applied the existing implementation and specification consolidation commands: 23 implementation fragments and 13 specification fragments, 38 changed paths, 304 insertions and 264 deletions, with no executable or normative changes. Both applications reported MODE=applied and git diff --check was clean.
- [PR #1506](https://github.com/guillermomolina/protos/pull/1506) integrated the consolidation. [Required exhaustive CI](https://github.com/guillermomolina/protos/actions/runs/49099162940/job/151036237890) passed at PR head e89f745d504dae55421fcb98daea31d18ebcc0df. Its Git tree f9240204ec2ae2b69addaca7c770ebe78dd7703a is identical to the integrated baseline. Both pending directories contained only README.md at selection. Post-merge [main CI](https://github.com/guillermomolina/protos/actions/runs/49100207096) was subsequently observed successful, including aggregate and JVM/Native Wayland interoperability.
- I023 (#39) and B007 (#220) verified closed. No existing public tag or release for v0.4.287 before selection. BUG044 remains an explicitly disclosed limitation; PLAT084 and the self-hosted frontend remain incomplete.
- No local product tests were requested for consolidation following explicit maintainer direction. Required remote exhaustive CI was not bypassed.

## Distribution execution

The maintainer ran the existing dist/prepare_release.py harness. Reported DIST005_RELEASE_PREPARATION: PASS, DIST001_B5_ARCHIVE_VERIFICATION: PASS, DIST005_D1_MULTI_ASSET_ENVELOPE: PASS, COMMON_CANDIDATE_IDENTITY=PASS and CANDIDATE_FINAL_STATUS=CLEAN. Archive identity, runtime metadata, internal checksums, license and notices, and the independent release envelope passed. The maintainer calculated the manifest SHA-256 and supplied its contents and generated release notes; the ZIP digests below are those reported in the manifest and harness evidence.

The maintainer ran dist/publish_release.py after exact authorization and reported DIST005_RELEASE_PUBLICATION: PASS for the authorized candidate and version. No additional product test suite, guest probe, smoke test or benchmark was requested during distribution preparation or publication, consistent with [release policy at the baseline](https://github.com/guillermomolina/protos/blob/994dd4b6514bdada8f7d285da2e627eefe1d7ea3/AGENTS.work/RELEASE.md). Compilation and archive verification are not execution-test evidence.

## Verified public assets

| Asset | SHA-256 (GitHub API and authorized envelope agree) |
| --- | --- |
| protos-0.4.287-native-linux-x86_64.zip | 5028409575166063b7402fadede54de13748eed068297c64d2b06028ce8e4d4d |
| protos-0.4.287-native-linux-x86_64.zip.sha256 | b78c0736fb2257902d042d79b27e47ffb6af8885fd2ca39e698a9f080a5c3485 |
| protos-0.4.287-posix-jvm.zip | 4f9aaef7efb7c0a6c11b0f2fd41d178eaf88e9d400e2ce4430d97c22f25d0666 |
| protos-0.4.287-posix-jvm.zip.sha256 | e797c6b70fd8491d773cf10e5488caa150db6b97fb83dbd1f152f55b671e2d1a |
| RELEASE_MANIFEST.txt | 2a289933e4f6daf1c375569e0ab0c3a70afdb86231fb8fdd76ac5936cce317dc |

Independent GitHub API verification matched the exact five asset names, metadata digests, tag and release identity. The independent verification did not repeat downloads or hash archive bytes locally. Release notes are the release body, not a sixth asset. Prepared release notes SHA-256: `95d05932540b2e502ae1bf41ed51c2c7495c0a883ceefbd155aedda5719b0563`.

Native: Linux x86_64, declared glibc minimum 2.39, observed maximum GLIBC symbol requirement 2.34, dynamic linkage, compatibility ISA build, Oracle Linux 10.3 build host, GraalVM 25.6.5.1/JDK 25.0.5.1, no external Java. Native ZIP 46,083,005 bytes. Portable POSIX/JVM fallback: GraalVM CE 25.6.5.1 for JDK 25.0.5.1, Truffle 25.6.5.1, expected HotSpotTruffleRuntime; ZIP 37,938,960 bytes. License and notices envelope-verified.

- [Native ZIP](https://github.com/guillermomolina/protos/releases/download/v0.4.287/protos-0.4.287-native-linux-x86_64.zip)
- [Portable JVM ZIP](https://github.com/guillermomolina/protos/releases/download/v0.4.287/protos-0.4.287-posix-jvm.zip)
- [Release manifest](https://github.com/guillermomolina/protos/releases/download/v0.4.287/RELEASE_MANIFEST.txt)
- [Live verification checkpoint](https://github.com/guillermomolina/protos/issues/1455#issuecomment-7670960745)

## Release delta and limitations

Compared with v0.4.286, the baseline includes the interactive Test Tool and adaptive terminal presentation (I202, I206, I209), observables and computed values (I203), internationalization with Unicode CLDR 49 (I204), cooperative Wayland clipboard (I205), bounded reads and safe byte publication (I207), Unicode 17 grapheme segmentation and borrowed editing (I208), portable writable filesystem grants (I194), explicit standalone filesystem publication assurance (I210), opt-in cooperative interruption (I211), persistent REPL Future progress and suspension (BUG057), additional runtime correctness fixes (BUG053–056), numeric execution improvements (PERF080), incremental executable ownership convergence (PLAT084), and build/CI reuse (GITHUB032/033). The release does not claim delivery of the standalone Editor Tool.

Compatibility changes: standalone Filesystem grants default to portable mode; reinforced confinement requires explicit mode and safe publication requires further explicit authority and host assurance. Persistent REPL sessions reserve stdin for command input; guest stdin and stdinEncoding are unavailable in that mode. Core 0.1 is experimental. The production Java compiler frontend remains authoritative; the self-hosted frontend remains experimental. Wayland Clipboard needs compatible compositor, explicit connection parameters and native library authority. Native FFI has a finite registered signature set and native libraries are trusted in-process code. BUG044 remains unresolved despite the increased guest carrier stack budget; PLAT084 convergence remains ongoing. No quantified performance gain or new platform support is claimed.

## Development-cycle handoff

The maintainer [explicitly selected 0.4.288-SNAPSHOT](https://github.com/guillermomolina/protos/issues/1455#issuecomment-7670980000). The maintainer reported the cycle-opening PR merged, but at independent inspection [PR #1507](https://github.com/guillermomolina/protos/pull/1507) was still open with squash auto-merge enabled and head 7a18020274e9022ba490a38db8d741e7306a89f8; [required CI](https://github.com/guillermomolina/protos/actions/runs/49101335517) was in progress. The PR changes only the root Maven version; main still reported the selected 0.4.287-SNAPSHOT baseline. Final integration and issue closure remain pending independent verification. This does not affect the completed public release.

English announcements are prepared for maintainer publication. Actual GitHub Discussions, Reddit and X publication URLs are not available; social publication is not a release artifact gate.

## Durable coordinates

```text
WORK_ITEM=DIST031
PROTOS_BASELINE_REVISION=994dd4b6514bdada8f7d285da2e627eefe1d7ea3
PROTOS_REVISION=e55197acf55b418941d427b86f218deeb43e2a4e
RELEASE_VERSION=0.4.287
RELEASE_MANIFEST_SHA256=2a289933e4f6daf1c375569e0ab0c3a70afdb86231fb8fdd76ac5936cce317dc
DIST005_RELEASE_PREPARATION=PASS_REPORTED
OWNER_EXACT_PUBLICATION_AUTHORIZATION=PASS
DIST005_RELEASE_PUBLICATION=PASS_REPORTED
PUBLIC_TAG_RELEASE_ASSET_METADATA=PASS_GITHUB_API
DISTRIBUTION_PRODUCT_TEST_EXECUTION=NONE_REQUESTED
NEXT_CYCLE_INTEGRATION=PENDING_AT_RECORD_CREATION
PROJECT_RECORD_REVISION=SEE_PUBLISHING_COMMIT_AND_LIVE_ISSUE
```

## Owner-directed closure scope clarification (2026-12-13)

The maintainer explicitly directed that the new development-cycle PR is independent of DIST031 and must not delay its closure. The earlier handoff snapshot above remains historical evidence; integration of the next cycle is not claimed or required for this work-item closure. DIST031's public release, exact authorization, artifact verification and durable evidence are complete. No mutation of the next-cycle PR or other open technical work is implied. The public release remains unchanged.
