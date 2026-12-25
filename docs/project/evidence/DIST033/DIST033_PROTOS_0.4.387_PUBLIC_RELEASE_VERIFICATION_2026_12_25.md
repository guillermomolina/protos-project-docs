# DIST033 — Protos v0.4.387 public JVM + Native prerelease verification (2026-12-25)

Formal owner: [DIST033 #1761](https://github.com/protoslang/protos/issues/1761).
Public release: [v0.4.387](https://github.com/protoslang/protos/releases/tag/v0.4.387). Preceding public release: v0.4.317.
This is a durable evidence snapshot, not live issue or scheduling authority.

## Exact selection and authorization

- Baseline: [96350d44403d9f85c53fb77cb7f4a2470bee68ec](https://github.com/protoslang/protos/commit/96350d44403d9f85c53fb77cb7f4a2470bee68ec), `0.4.387-SNAPSHOT`, the `merge_commit_sha` of [PR #1727](https://github.com/protoslang/protos/pull/1727).
- Candidate: [06e9eab7b6d6c502698003b9532ece6e320e0264](https://github.com/protoslang/protos/commit/06e9eab7b6d6c502698003b9532ece6e320e0264).
- Core specification `0.1.547`; JVM_PLUS_NATIVE.
- The maintainer selected the baseline and, separately, explicitly authorized the [exact publication](https://github.com/protoslang/protos/issues/1761#issuecomment-8074030577) of the candidate and manifest.

## Validation evidence

The log of the maintainer's `tools/merge_metadata/evidence.py pr --pr 1727 --run-id 51830899355 --attempt 1` run records `FULL PASS`:

- FULL run [51828830551](https://github.com/protoslang/protos/actions/runs/51828830551), attempt 1; acceptance run [51830899355](https://github.com/protoslang/protos/actions/runs/51830899355), attempt 1.
- Validated commit `f4fc9a3ffa1021b5b86ca780c75defd7f8e5f0a9`; finalized head `d93717d88b0318fcd76cac548f2b0011c599aeb1`.
- Validated and integrated tree `2013cdfddf3d2f82fdb72d91472fc1b6b5f7068f`.

The baseline had no pending changelog fragments. I023 #39 and B007 #220 were closed. No product tests were run during preparation or publication, as release policy requires.

## Preparation

The log of the maintainer's `dist/prepare_release.py` run records `DIST005_RELEASE_PREPARATION: PASS`, `COMMON_CANDIDATE_IDENTITY=PASS` and `CANDIDATE_FINAL_STATUS=CLEAN`.

The first release notes contained `<file>`, which GitHub hides as an HTML tag. Before authorization, the notes, checksum files and manifest were regenerated with `dist/prepare_release_metadata.py` from the same two ZIPs, changing only that text to `FILE`. `dist/verify_release_metadata.py` passed on the result. The first manifest, `c22aba4315d4df2caae210030074a0627c341c7b99be5ceffd4ef3dff834220e`, was never authorized or published.

Separate read-only inspection confirmed:

- a candidate whose only parent is the baseline and whose only change is the root `pom.xml` version;
- the candidate revision and `source_repository=https://github.com/protoslang/protos` in both archives;
- `LICENSE.TXT` in both archives identical to the candidate's, SHA-256 `ffb25561e15189525a3693f75b5ad1eedfd6feea0f2e7771410f00834c80b1bf`;
- GraalVM `25.6.5.1`, JDK `25.0.5.1`; Native for Linux x86_64 with declared glibc minimum `2.39`.

## Publication

GitHub Release ID `497629697`, published 2026-12-25T18:59:55Z, prerelease=true, draft=false. The log of the maintainer's `dist/publish_release.py` run records `DIST005_RELEASE_PUBLICATION: PASS`. Independent GitHub API inspection confirmed the tag at the candidate, the release body, and exactly these five assets:

| Asset | SHA-256 |
| --- | --- |
| protos-0.4.387-native-linux-x86_64.zip | 2f5833b90aba791f985f4ba7ada0d3a4b415ebc6edbece3ccd585930e941ef57 |
| protos-0.4.387-native-linux-x86_64.zip.sha256 | 25824d65c04ff9514e0e6b666bf3b903ddbd54b016381205b9b70f41465e827e |
| protos-0.4.387-posix-jvm.zip | 751043ffae7de91faf572822b43bf634a5f57488849f309ef2744553f215c8a4 |
| protos-0.4.387-posix-jvm.zip.sha256 | 8abc5aa520af227f128dc7466a1dac720e14eda6eaa99646c24b9af7e89b9627 |
| RELEASE_MANIFEST.txt | ab0bc2fb7661f1c54c55705ad2dc4e1ee0637ca357340619d3278ef0b1c9d917 |

Release notes SHA-256: `65798ea847f6870012c195cf2d2d7b0c5388bd64eff39486a27d8d094dc9af89`. The API inspection compared metadata digests and did not repeat the downloads.

## Installer

The maintainer ran the baseline's `dist/install.sh` (SHA-256 `4e025df0531fc21f7c307261e88b09f54872a3bd0981ab70f9ec571a29a7c172`) without installing anything. The log records that every command passed:

- `--inspect` selected `v0.4.387` at the exact candidate and Native ZIP digest;
- `--verify-download --tag v0.4.387` passed Native checksum, archive and layout verification;
- `--verify-download --portable --tag v0.4.387` passed the same verification for the Portable JVM ZIP;
- `--verify-download --tag v0.4.317` passed for the preceding release.

## Limits

- No installation or execution of the published artifacts is claimed.
- Standard Library documentation (D064) is not a release asset and was not included in this release.
- AUD028 #1751 (first-party launchers and the new default permissions) and the remaining items of I221 #1691 were open and were not release gates.
- Announcements are not an artifact gate; their URLs are recorded in the issue when available.

## Durable coordinates

```text
WORK_ITEM=DIST033
PROTOS_BASELINE_REVISION=96350d44403d9f85c53fb77cb7f4a2470bee68ec
PROTOS_REVISION=06e9eab7b6d6c502698003b9532ece6e320e0264
RELEASE_VERSION=0.4.387
RELEASE_MANIFEST_SHA256=ab0bc2fb7661f1c54c55705ad2dc4e1ee0637ca357340619d3278ef0b1c9d917
OWNER_EXACT_PUBLICATION_AUTHORIZATION=PASS
PUBLIC_TAG_RELEASE_ASSET_METADATA=PASS_GITHUB_API
INSTALLER_VERIFICATION=PASS_LOGGED
D064_PUBLICATION=NOT_INCLUDED
```
