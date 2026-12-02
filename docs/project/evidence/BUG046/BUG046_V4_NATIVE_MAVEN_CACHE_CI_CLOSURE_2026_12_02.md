# BUG046 — Native Maven cache completion and full CI acceptance

Date: 2026-12-02.

## Revision-bound publication

- Owning issue: [BUG046 #1244](https://github.com/guillermomolina/protos/issues/1244).
- PROTOS_REVISION: [4af16e2461e92d2448e1da92c1af9b0cdef141d0](https://github.com/guillermomolina/protos/commit/4af16e2461e92d2448e1da92c1af9b0cdef141d0) (0.4.266-SNAPSHOT).
- First repair: [819e1da7cbceb4db1057156d3fbd12d9dacc4b6c](https://github.com/guillermomolina/protos/commit/819e1da7cbceb4db1057156d3fbd12d9dacc4b6c) (0.4.265-SNAPSHOT).
- Earlier immutable [publication/local-validation checkpoint](https://github.com/guillermomolina/protos-project-docs/blob/3dc25efeb413a2aee299c9650a2010eded77f562/docs/project/evidence/BUG046/BUG046_MAVEN_CACHE_PUBLICATION_AND_LOCAL_VALIDATION_2026_12_02.md).
- Corrected [CI run 46933672789](https://github.com/guillermomolina/protos/actions/runs/46933672789), attempt 1, completed success. GitHub API and job logs independently inspected.

## Why v3 was insufficient

The [v3 run 46912949855](https://github.com/guillermomolina/protos/actions/runs/46912949855)
confirmed the Java correction: prepare created v3 after a successful offline
Surefire probe, all five Java lanes restored the exact key and passed offline.
Native Image and aggregate failed. The [Native job](https://github.com/guillermomolina/protos/actions/runs/46912949855/job/143573051528)
restored a partial v2 seed and attempted to resolve
`org.graalvm.buildtools:native-maven-plugin:1.1.14` before compilation.
Artifact descriptor resolution failed; the log does not establish HTTP 429
for this failure. Compilerability passed but issued 70 Central download
requests. Historical [29 November Native success](https://github.com/guillermomolina/protos/actions/runs/46258419512/job/141332287476)
issued 92 Central download requests even after an exact v2 hit.

This was a pre-existing completeness gap, not evidence of a Native compiler
or guest-language regression. Upstream Native Build Tools 1.1.14
[AbstractNativeMojo](https://github.com/graalvm/native-build-tools/blob/1.1.14/native-maven-plugin/src/main/java/org/graalvm/buildtools/maven/AbstractNativeMojo.java)
and [NativeTestMojo](https://github.com/graalvm/native-build-tools/blob/1.1.14/native-maven-plugin/src/main/java/org/graalvm/buildtools/maven/NativeTestMojo.java)
confirm dynamic reachability-metadata and Native JUnit dependency resolution.

## v4 correction and local evidence

The maintainer reproduced missing Native plugin resolution offline using the
isolated Maven repository previously populated by the v3 experiment.
Five online preparation commands succeeded without building a Native Image;
the subsequently executed real `make test-native` passed offline, including
the Native regression suite and 38/38 TLS cases. The new
`prepare-native-maven-dependencies` target re-executed all five commands
offline successfully (3.496 seconds aggregate Maven wall time, not a benchmark).

The final five-path CI/build-infrastructure delta changes the immutable cache
schema to v4; resolves the Native plugin, reachability metadata ZIP, Native
JUnit support, and JUnit console/reporting transitives; verifies the Java and
Native preparation offline before save; and makes compilerability, foreign
and Native wait for prepare and use the explicit repository/offline flags.
Exact hits use offline mode; a missing or unavailable cache keeps the
existing online path. Mandatory execution and failure propagation remain.
Version correspondence, preparation order, offline flags and dependencies
are regression-checked. No product Java or dependency-version change.

Maintainer-supplied local transcripts: patch PASS, clean diff, toolchain
verifier PASS, drift zero, offline preparation 5/5 PASS, offline
`make check` PASS (runtime compilation blocklist and never-part-of-compilation
counts zero; directory limit PASS). The earlier offline Native gate was
executed before the final infrastructure patch. The final full local
`make test-all` transcript was not supplied; no independent execution or
additional local full-suite success is asserted.

## Verified CI acceptance

[Prepare](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649293213) restored the v3 partial seed
(`MAVEN_CACHE_HIT=false`, online), issued 76 Central download requests,
then emitted both `MAVEN_JAVA_DEPENDENCIES_OFFLINE=PASS` and
`MAVEN_NATIVE_DEPENDENCIES_OFFLINE=PASS` before saving:

`Linux-maven-v4-63e150a96607521b30e55b08ff5dce703e1ae2185748049232bb5471d3665d85`

All 18 Maven-consuming jobs then restored this exact v4 key, reported
restore success, exact hit and offline mode. Their logs contain zero
`Downloading from central:` lines.

| Job | Stable evidence | Outcome |
| --- | --- | --- |
| Java parallel 1 | [143649788076](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788076) | 1860 reported, 3 skipped, 0 failures/errors |
| Java parallel 2 | [143649788067](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788067) | 1748 reported, 3 skipped, 0 failures/errors |
| Java parallel 3 | [143649788042](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788042) | 1823 reported, 4 skipped, 0 failures/errors |
| Java parallel 4 | [143649788021](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788021) | 1827 reported, 5 skipped, 0 failures/errors |
| Java serial | [143649787980](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649787980) | 42 reported, 0 skipped/failures/errors |
| Core plan | [143649787981](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649787981) | PASS |
| Libraries plan | [143649787995](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649787995) | PASS |
| Core shards 1–4 | [1](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788295), [2](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788185), [3](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788422), [4](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788169) | 4/4 PASS |
| Library shards 1–4 | [1](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788117), [2](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788145), [3](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788147), [4](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788144) | 4/4 PASS |
| Compilerability | [143649787972](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649787972) | PASS |
| Foreign | [143649787977](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649787977) | PASS |
| Native Image | [143649788054](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143649788054) | regression suite PASS, 38/38 Native TLS PASS |
| Aggregate | [143653033413](https://github.com/guillermomolina/protos/actions/runs/46933672789/job/143653033413) | PASS, all eight dependency results success |

Surefire total: 7,300 reported, 15 skipped, 7,285 non-skipped, zero failures
and errors. Native TLS is a separate gate; do not add its count to Java
partition coverage. Aggregate evidence artifact:
[15635902753](https://github.com/guillermomolina/protos/actions/runs/46933672789/artifacts/15635902753).
Overall 20/20 jobs completed successfully on attempt 1, including prepare
and aggregate. This is a demonstrated v4 cache miss/seed, successful save,
and exact-hit execution in a single workflow, not a claim that future cache
service failures cannot occur or that no other network traffic is possible.

## Closure boundary

The explicit BUG046 acceptance is met, including the formerly outstanding
remote evidence. The first v3 record remains historical; its remote-pending
conclusion is superseded by this checkpoint. No additional issue allocation,
runtime/release change, or performance claim is required. Related TOOL015
[#1216](https://github.com/guillermomolina/protos/issues/1216) and GITHUB026
[#1176](https://github.com/guillermomolina/protos/issues/1176) retain independent lifecycle and
acceptance.
