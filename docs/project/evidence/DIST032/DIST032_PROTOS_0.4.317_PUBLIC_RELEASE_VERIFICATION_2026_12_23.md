# DIST032 — Protos v0.4.317 public JVM + Native prerelease verification (2026-12-23)

Formal owner: [DIST032 #1593](https://github.com/protoslang/protos/issues/1593).
Public release: [v0.4.317](https://github.com/protoslang/protos/releases/tag/v0.4.317), the first published from the `protoslang` organization.
This is a durable evidence snapshot, not live issue or scheduling authority.

## Exact selection and authorization

- Baseline: [3ce82af2e61bcd59bc605363c0516e2c2c064b4c](https://github.com/protoslang/protos/commit/3ce82af2e61bcd59bc605363c0516e2c2c064b4c), `0.4.317-SNAPSHOT`, the `merge_commit_sha` of [PR #1590](https://github.com/protoslang/protos/pull/1590).
- Candidate: [3febf9314865d5dc308990b9e91606af9ea8c171](https://github.com/protoslang/protos/commit/3febf9314865d5dc308990b9e91606af9ea8c171).
- Core specification `0.1.534`; JVM_PLUS_NATIVE.
- The maintainer explicitly approved the [baseline selection](https://github.com/protoslang/protos/issues/1593#issuecomment-7978113912) and, separately, the [exact publication](https://github.com/protoslang/protos/issues/1593#issuecomment-7978232107) of the candidate and manifest.

## Validation evidence

The maintainer ran `tools/merge_metadata/evidence.py pr --pr 1590 --run-id 51235966139 --attempt 1` and reported `verdict: FULL PASS`:

- FULL run [51231965092](https://github.com/protoslang/protos/actions/runs/51231965092), attempt 1; acceptance run [51235966139](https://github.com/protoslang/protos/actions/runs/51235966139), attempt 1.
- Validated commit `c4c82a200dfefadee934a0cd4c2f05facc1c5304`; finalized head `e73f2a99f5f9b94aa136030c50a601bf6fc08065`.
- Validated and integrated tree `3a3a3b1ec9989e45c6b4d3c0e954769770a0a5c1`.

The baseline had no pending changelog fragments. I023 #39 and B007 #220 were closed. No product tests were run during preparation or publication, as release policy requires.

## Preparation

The log of the maintainer's `dist/prepare_release.py` run records `DIST005_RELEASE_PREPARATION: PASS`, `COMMON_CANDIDATE_IDENTITY=PASS` and `CANDIDATE_FINAL_STATUS=CLEAN`. Separate read-only inspection confirmed:

- a candidate whose only parent is the baseline and whose only change is the root `pom.xml` version;
- `source_repository=https://github.com/protoslang/protos` in both archives;
- `LICENSE.TXT` in both archives identical to the candidate's, SHA-256 `ffb25561e15189525a3693f75b5ad1eedfd6feea0f2e7771410f00834c80b1bf`, naming `https://github.com/protoslang/protos`;
- GraalVM `25.6.5.1`, JDK `25.0.5.1`; Native for Linux x86_64 with declared glibc minimum `2.39`.

## Publication

GitHub Release ID `493975144`, published 2026-12-23T03:46:20Z, prerelease=true, draft=false. The log of the maintainer's `dist/publish_release.py` run records `DIST005_RELEASE_PUBLICATION: PASS`. Independent GitHub API inspection confirmed the tag at the candidate, the release body, and these five assets:

| Asset | SHA-256 |
| --- | --- |
| protos-0.4.317-native-linux-x86_64.zip | c84c3086ee701eb3452b4dd3163935c99bafd829939beec06a662b1991736c5b |
| protos-0.4.317-native-linux-x86_64.zip.sha256 | f453112989d3c758b50d82b5932ed5e672ba72aa145ee4576d0aa1fe2db9cce1 |
| protos-0.4.317-posix-jvm.zip | 8fd03c169288829945404de2991d003a2b294eda72093356fd87daaa4b06b902 |
| protos-0.4.317-posix-jvm.zip.sha256 | cf8804830cb32e3c73d160528243290ef0e5e6e7de03e5f32b64d66cece8089b |
| RELEASE_MANIFEST.txt | 531945dfd534bdb1799f530074527375d0d14dd2de9f662bf50786a781ef2f85 |

Release notes SHA-256: `b89788903996a9e9f8e5ce04c812e9db9e3bea43455f471aa81ce2f943feaf70`. The API inspection compared metadata digests and did not repeat the downloads.

## Installer

The published installer was byte-identical to the baseline's `dist/install.sh`. The maintainer ran it without installing anything, and the log records exit status 0 for each command:

- `--inspect` selected `v0.4.317` at the exact candidate and Native ZIP digest;
- `--verify-download --tag v0.4.317` passed checksum, archive and layout verification;
- `--verify-download --tag v0.4.287` passed the same verification for the previous release, published before the organization move.

## Limits

- Standard Library documentation (D064) is not a release asset and was not published for this revision. On 2026-12-23 `ghcr.io/protoslang/protos-stdlib-documentation` was publicly readable and listed only `rev-14558fd9ea6758698ae4a8d4d38a273438212176`.
- BUG044 #1225 and PERF085 #1576 remain open and are disclosed in the release notes. Whether PERF085 is a regression since v0.4.287 is not established. No performance improvement is claimed.
- Announcements are not an artifact gate; their URLs are recorded in the issue when available.

## Durable coordinates

```text
WORK_ITEM=DIST032
PROTOS_BASELINE_REVISION=3ce82af2e61bcd59bc605363c0516e2c2c064b4c
PROTOS_REVISION=3febf9314865d5dc308990b9e91606af9ea8c171
RELEASE_VERSION=0.4.317
RELEASE_MANIFEST_SHA256=531945dfd534bdb1799f530074527375d0d14dd2de9f662bf50786a781ef2f85
OWNER_EXACT_PUBLICATION_AUTHORIZATION=PASS
PUBLIC_TAG_RELEASE_ASSET_METADATA=PASS_GITHUB_API
INSTALLER_VERIFICATION=PASS_LOGGED
D064_PUBLICATION=NOT_INCLUDED
```
