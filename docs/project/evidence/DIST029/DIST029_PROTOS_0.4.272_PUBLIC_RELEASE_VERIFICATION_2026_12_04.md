# DIST029 — Protos v0.4.272 public JVM + Native prerelease verification (2026-12-04)

Formal owner: [DIST029 #1271](https://github.com/guillermomolina/protos/issues/1271). Public release: [v0.4.272](https://github.com/guillermomolina/protos/releases/tag/v0.4.272). Consumer: [WEB016-E #12](https://github.com/guillermomolina/protos-website/issues/12). This record is immutable evidence, not live issue state.

## Exact identity and authorization

- Selected development baseline: [5b17d8c6f936c8c815deacb6abbd81a452c42483](https://github.com/guillermomolina/protos/commit/5b17d8c6f936c8c815deacb6abbd81a452c42483), 0.4.272-SNAPSHOT.
- Public release-only candidate: [e40f28f4f257056560d6eadfc615c510d23852b9](https://github.com/guillermomolina/protos/commit/e40f28f4f257056560d6eadfc615c510d23852b9).
- Core specification 0.1.524; JVM_PLUS_NATIVE; GitHub Release ID 468642260; published 2026-12-04T03:16:34Z; prerelease=true; draft=false.
- The maintainer explicitly selected the exact baseline, version, tag and channel, and subsequently explicitly authorized publication of the exact candidate and manifest SHA-256 `29b355d8eec6e10fd5b9a1d4f9fe95f016fbaaad41622ec10ea4180121cad2e4`. See [issue publication checkpoint](https://github.com/guillermomolina/protos/issues/1271#issuecomment-7399921194).
- Independent GitHub tag and compare inspection confirms the lightweight public tag points at the authorized candidate and the baseline-to-candidate delta is one commit modifying only pom.xml (one insertion and one deletion); the harness reported exact POM transition, single-parent lineage and clean detached candidate. Later development main commits were not included.

## Existing validation and distribution execution

The [baseline CI run 47179541756](https://github.com/guillermomolina/protos/actions/runs/47179541756) and [preceding executable revision CI run 47135683217](https://github.com/guillermomolina/protos/actions/runs/47135683217), source `6c4f3070b1f5ff17867de276f534bf032d51a221`, were independently observed successful. The intervening commit changes only three documentation guide files. Java serial/parallel, Core, affected Standard Library, foreign-provider, compilerability and Native Image jobs were observed successful across these runs; this is not a new full-suite result on the detached release candidate.

The initial Native build failed in an obsolete GraalVM 25.5.5.0.3 devcontainer. The maintainer rebuilt the devcontainer to the pinned GraalVM CE 25.6.5.1/JDK 25.0.5.1 toolchain, retained the exact candidate, and successfully resumed preparation. No product source fix or candidate revision change was required.

Maintainer-reported preparation: DIST005_RELEASE_PREPARATION: PASS; DIST001_B5_ARCHIVE_VERIFICATION: PASS; DIST005_D1_MULTI_ASSET_ENVELOPE: PASS; COMMON_CANDIDATE_IDENTITY=PASS; CANDIDATE_FINAL_STATUS=CLEAN. Archive identity, runtime metadata, checksums, license and notices passed. Publication was not authorized by preparation.

After separate exact authorization, the maintainer ran the existing publisher and reported DIST005_RELEASE_PUBLICATION: PASS, PUBLIC_TAG_IDENTITY=PASS, GITHUB_PRERELEASE_METADATA=PASS, PUBLISHED_ASSET_SET=PASS, PUBLISHED_ASSET_DIGESTS=PASS, RELEASE_MANIFEST_IDENTITY=PASS and RELEASE_PUBLICATION_AUTHORIZED=YES.

No additional product test suite, guest probe, smoke test, compilerability harness or benchmark was requested or executed by the distribution workflow, consistent with [release policy at the selected baseline](https://github.com/guillermomolina/protos/blob/5b17d8c6f936c8c815deacb6abbd81a452c42483/AGENTS.work/RELEASE.md) and DIST027. Compilation and archive/integrity verification are not runtime execution evidence.

## Verified public assets

| Asset | SHA-256 (GitHub API and authorized envelope agree) |
| --- | --- |
| protos-0.4.272-native-linux-x86_64.zip | 063c0d2f50973ee0c0699b5d98c61fd09020277e18d1ce4f2e219a4536cfce8c |
| protos-0.4.272-native-linux-x86_64.zip.sha256 | c7b0c90f212059e4b9a029e3da7532770a294462b71d5c3f20d07b49a4130fb4 |
| protos-0.4.272-posix-jvm.zip | 38d662366860f3bc9bbaacbe7a5a60c8fac6b5bc2c38c5bef8e784fbc1a907a3 |
| protos-0.4.272-posix-jvm.zip.sha256 | ebf2f1929cca8aecd59d6b6765468e1411ecf4ff1caa00d14399824bc2ed9608 |
| RELEASE_MANIFEST.txt | 29b355d8eec6e10fd5b9a1d4f9fe95f016fbaaad41622ec10ea4180121cad2e4 |

The independent GitHub API verification checked the exact asset set, metadata digests and tag identity, not an additional download or execution. The official publisher reported downloaded-asset digest verification PASS. Release notes are the release body, not a sixth asset. Prepared release notes SHA-256: `a611eb6ac1d1fe2d9512ff255da8ad83f7b6e779228460a02b6cfdc37a188faa`.

Native: Linux x86_64, declared glibc minimum 2.39, observed maximum GLIBC symbol requirement 2.34, dynamic linkage, compatibility ISA build, Oracle Linux 10.3 build host, GraalVM 25.6.5.1/JDK 25.0.5.1, no external Java. Portable POSIX/JVM fallback: GraalVM CE 25.6.5.1 for JDK 25.0.5.1, Truffle 25.6.5.1, expected HotSpotTruffleRuntime. License and notices are independently envelope-verified. No new platform, compatibility or measured performance guarantee is made.

## Release delta and consumer handoff

The released tree includes std:source lexer/highlighter/parser (I191), structured HTML and safe social metadata (I179/I192), monotonic Timing (I181), XML conformance integration (I182-C), HTTP/TLS and Markdown facilities, Actor and return-home corrections (BUG045/BUG047/BUG048), SHA-256 and Integer bitwise improvements (PERF052), documentation (DOC030), and toolchain alignment (DIST028). I190-A remains experimental; the Java production frontend remains authoritative. BUG044 remains disclosed as an unresolved deep recursive Closure execution limitation. Core 0.1 remains experimental; finite native FFI signatures, trusted in-process native code, external native dependencies and separate portable JVM FFI provider limitations remain disclosed in the public release.

[WEB016 local acceptance](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7399154915) used development Native 0.4.272-SNAPSHOT at the preceding executable revision, reporting 90/90 Native application tests, 22/22 repository checks and 5/5 real transport checks. It is not a test of the public distribution. [Public runtime handoff](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7399921888) records the verified Native archive and manifest identities. WEB016-E is ready for separate production-image acceptance; browser parity, image publication, deployment and owner-approved cutover are not claimed or authorized by DIST029.

- [Native archive](https://github.com/guillermomolina/protos/releases/download/v0.4.272/protos-0.4.272-native-linux-x86_64.zip)
- [Release manifest](https://github.com/guillermomolina/protos/releases/download/v0.4.272/RELEASE_MANIFEST.txt)

## Durable coordinates

```text
WORK_ITEM=DIST029
PROTOS_BASELINE_REVISION=5b17d8c6f936c8c815deacb6abbd81a452c42483
PROTOS_REVISION=e40f28f4f257056560d6eadfc615c510d23852b9
RELEASE_VERSION=0.4.272
RELEASE_MANIFEST_SHA256=29b355d8eec6e10fd5b9a1d4f9fe95f016fbaaad41622ec10ea4180121cad2e4
DIST005_RELEASE_PREPARATION=PASS_REPORTED
OWNER_EXACT_PUBLICATION_AUTHORIZATION=PASS
DIST005_RELEASE_PUBLICATION=PASS_REPORTED
PUBLIC_TAG_RELEASE_ASSET_METADATA=PASS_GITHUB_API
DISTRIBUTION_PRODUCT_TEST_EXECUTION=NONE
PROJECT_RECORD_REVISION=SEE_PUBLISHING_COMMIT_AND_LIVE_ISSUE
```

English GitHub Discussions Announcements, r/Protos Release-flair and @ProtosLang drafts were prepared for maintainer publication. Actual publication URLs are pending and are not release artifact acceptance gates.
