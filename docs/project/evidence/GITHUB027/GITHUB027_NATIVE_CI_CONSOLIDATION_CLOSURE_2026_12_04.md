# GITHUB027 — Native Image CI consolidation and closure

Date: 2026-12-04. Non-normative, revision-bound evidence.

## Scope and publication

- Owning issue: [GITHUB027 #1275](https://github.com/guillermomolina/protos/issues/1275); [investigation](https://github.com/guillermomolina/protos/issues/1275#issuecomment-7400371396).
- Baseline: [d8314be256e0cc667239ef166c595e4e02fcbc9d](https://github.com/guillermomolina/protos/commit/d8314be256e0cc667239ef166c595e4e02fcbc9d), 0.4.274-SNAPSHOT, automatic CI [47260995050](https://github.com/guillermomolina/protos/actions/runs/47260995050). Earlier investigation baseline [47254709249](https://github.com/guillermomolina/protos/actions/runs/47254709249): native lane 17m12s, total approximately 20m06s.
- Implementation: [ad46930cf5d7d116f6be40d2440c210c33c20398](https://github.com/guillermomolina/protos/commit/ad46930cf5d7d116f6be40d2440c210c33c20398), 0.4.275-SNAPSHOT, same Git tree d4ca211520deb3bbc351d31d6bf134d68037b11e as the initially tested commit [1a3d10720cc1f69a7158a9091f3475c7b92d7dca](https://github.com/guillermomolina/protos/commit/1a3d10720cc1f69a7158a9091f3475c7b92d7dca). Tree identity and changed-file blob identities verified from GitHub.
- PROTOS_REVISION: [abbb50afec87402ecc7fb361f6506c3fc907cdc0](https://github.com/guillermomolina/protos/commit/abbb50afec87402ecc7fb361f6506c3fc907cdc0), 0.4.276-SNAPSHOT. Its parent is the implementation commit above. The follow-up synchronizes standard Object protocol installation in 39 existing Java test classes on the same shared root monitor used by Core publication. No production Java or guest semantics changed.
- Final automatic push CI: [47273078549](https://github.com/guillermomolina/protos/actions/runs/47273078549), main, success, 20/20 jobs including mandatory aggregate. No PR run is claimed for this revision.

## Selected implementation and coverage

The former successful CI path generated two full O2 images and one reachability-only image. The production O2 executable now supplies the strict runtime-compilation inventory and runs the existing native regression script. The separate TLS JUnit image uses quick-build optimization (-Ob) in the compilerability job; it runs concurrently with the production job. Both full images remain, but the independent analysis build is removed from the successful mandatory CI path. The original local analysis and full native targets remain available. On a genuine blocklist rejection, diagnostic collection and graph phases are non-authoritative; they cannot convert a rejected executable into a pass.

The retained JUnit image is justified by the 38 existing TLS tests: in-process JSSE peer integration and internal assertions covering trust provenance, runtime trust-store behavior, identity, fragmentation, cancellation and lifecycle cannot be assumed equivalent to existing CLI guest regressions. All original assertions remain; there is no replacement of the distributed O2 executable with -Ob, no production test hook and no test omission. Offline Maven preparation from BUG046 and mandatory aggregation remain in place. The toolchain verifier, Python detector tests and Java architecture assertions cover the new topology, exact command contracts and fail-closed verdicts.

Relevant upstream references: [TruffleFeature policy checks](https://github.com/oracle/graal/blob/vm-25.6.5.1/substratevm/src/com.oracle.svm.truffle/src/com/oracle/svm/truffle/TruffleFeature.java#L979-L1055); [Native Build Tools NativeTestMojo](https://github.com/graalvm/native-build-tools/blob/1.1.14/native-maven-plugin/src/main/java/org/graalvm/buildtools/maven/NativeTestMojo.java#L168-L225). No production Java change needed.

## Local validation

Maintainer-reported evidence on the implementation delta: clean git diff --check; detector 128/128; toolchain verifier PASS with zero drift; aggregate tests 27/27; targeted Java architecture tests 7/7; production native inventory and regression suite PASS; quick-build native TLS 38/38; local make check-all PASS. The separate local analysis entry point remains operational. Local Native Image timings were obtained on a 16-processor host and are not compared directly with four-processor CI runners.

The first automatic CI [47268265834](https://github.com/guillermomolina/protos/actions/runs/47268265834) passed both new native lanes, but [Java shard 4](https://github.com/guillermomolina/protos/actions/runs/47268265834/job/144825053716) failed one of 1848 tests, and aggregate correctly failed. The failing B3C fixture called ProtosStandardObjectProtocol.install directly while another class performed Core bootstrap. Truffle asserted object.getShape() == oldShape in [ObsolescenceStrategy.java:201](https://github.com/oracle/graal/blob/vm-25.6.5.1/truffle/src/com.oracle.truffle.api.object/src/com/oracle/truffle/api/object/ObsolescenceStrategy.java#L201). The maintainer reproduced the same failure using only ProtosPerf006B3CSuspensionCapableNativeLeafTest and ProtosFileFlowWriteFailureTest with two concurrent JUnit class workers (16 tests, one failure). After the test-only monitor correction: 16/16 and 281/281 affected tests PASS; maintainer reports clean diff and all local tests passing. The exact concurrent writer was not independently instrumented; reproduction and correction support the diagnosis. No CI parallelism disabled.

## Automatic CI acceptance

All times are observed GitHub job or builder wall-clock durations, not benchmarks.

| Metric | Baseline 47260995050 | First implementation CI 47268265834 | Final green CI 47273078549 |
| --- | ---: | ---: | ---: |
| Entire workflow | 19m22s | 18m02s (failed) | 19m36s |
| Native Image job | 16m19s | 7m06s | 9m02s |
| Compilerability job | 5m44s | 6m18s | 5m55s |
| Combined native + compilerability runner time | 22m03s | 13m24s | 14m57s |
| Full O2 images | 2 | 1 | 1 |
| Full quick-build images | 0 | 1 | 1 |
| Independent reachability-only images | 1 | 0 | 0 |

Final native job duration decreased 44.6% (437s); combined native and compilerability job wall-time sum decreased 32.2% (426s). Builder-only elapsed-time sum decreased from 14m47s (production 6m28s, TLS 6m10s, analysis 2m09s) to 9m32s (production 6m34s, TLS 2m58s), or 35.5%. These are runner-time/elapsed-work proxies, not measured billing or CPU consumption. Actual end-to-end wall time did not improve in this comparison. The first implementation run is retained as failure evidence, not treated as an accepted green baseline.

Final [native job 144841391895](https://github.com/guillermomolina/protos/actions/runs/47273078549/job/144841391895): offline Maven, optimization level 2, full image PASS, analysis and global inventory complete, blocklist 0, neverPartOfCompilation 0, call tree COMPLETE, compilation check PASS, guest JIT PASS, native regression suite PASS. [Compilerability job 144841391846](https://github.com/guillermomolina/protos/actions/runs/47273078549/job/144841391846): optimization level b, 38/38 JVM and 38/38 native TLS tests successful. [Java shard 4 job 144841391925](https://github.com/guillermomolina/protos/actions/runs/47273078549/job/144841391925): B3C 5/5, shard 1848 tests including two skips, zero failures/errors. [Aggregate job 144848029375](https://github.com/guillermomolina/protos/actions/runs/47273078549/job/144848029375): success.

Revision-bound artifact metadata verified (archives not independently downloaded):
- [Native diagnostics 15812682715](https://github.com/guillermomolina/protos/actions/runs/47273078549/artifacts/15812682715), sha256:9894db1be3505ca68ba89a23e6ef145a113eba6ed9c95e49e111b8dbf85861fa.
- [Compilerability diagnostics 15812122603](https://github.com/guillermomolina/protos/actions/runs/47273078549/artifacts/15812122603), sha256:76f49a0bc4e61cf214ff03ab8b4ae60c0558dc3cd70296271c38f0fad673cdb1.
- [Aggregate evidence 15812916797](https://github.com/guillermomolina/protos/actions/runs/47273078549/artifacts/15812916797), sha256:e216f2ce741811e441fd0a1868f414cde0829bc6339330ba7777d23202e0c8da.

## Residual critical path and closure boundary

The remaining workflow bottleneck is independent of Native Image. Final [libraries shard 4](https://github.com/guillermomolina/protos/actions/runs/47273078549/job/144841391890) passed 1489 Cases and took 16m18s (50s CLI packaging, 171s two listings, 716s execution, 41s other). It ended 7m16s after native-image. Other library shards: 8m11s, 10m54s, 11m45s. Current CI uses four available processors and two Protos workers per runner; ordered round-robin partitions and repeated listing are candidates for separate investigation, not approved changes. No further speedup is claimed or promised.

GITHUB027 acceptance is satisfied by the measured reduction in native validation cost with complete successful mandatory CI. Do not retain it in review merely because unrelated library execution now dominates wall time. DURABLE_RECORD_DECISION=REQUIRED under GITHUB020 and the explicit issue closure contract. The exact project-record revision and cross-reference verification belong in the final issue comment after this publication is verified. No language/platform decision or normative spec change; no new work identifier allocated by this record.
