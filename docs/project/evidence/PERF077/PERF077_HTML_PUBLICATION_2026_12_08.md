# PERF077 — HTML construction, escaping and serialization

Publication evidence, 2026-12-08. Non-normative; live coordination remains in the product repository.

## Publication identity

- [PERF077 #1419](https://github.com/guillermomolina/protos/issues/1419).
- [PR #1424](https://github.com/guillermomolina/protos/pull/1424), merged 2026-12-08 10:42:54 UTC.
- PROTOS_REVISION: [f706f6b9725f87493138831e60461f1d77c61202](https://github.com/guillermomolina/protos/commit/f706f6b9725f87493138831e60461f1d77c61202).
- Validated PR head: a8488600e39c866c9e1ab5923daf9dbbd34cc23e.
- Measured HTML implementation commit: [2241e0ffb44522e55df6dc18f8de21802c615dfb](https://github.com/guillermomolina/protos/commit/2241e0ffb44522e55df6dc18f8de21802c615dfb).
- Test-only CI correction: [0f51bf6997a626ee741617ee615af16b3a7edb58](https://github.com/guillermomolina/protos/commit/0f51bf6997a626ee741617ee615af16b3a7edb58).
- Measurement baseline: a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29.
- Measured candidate diff SHA-256: cd659611b17150bbb79ce646856e62721a5d267d916c0a457203ea9ae1b1b3b8.
- Native executable SHA-256: 784840eed31bfec0567454d17030e62fe0f69f5279c8348f6a231c3cbc23b2d7.

Verified all 20 tracked blobs in the HTML library, HTML conformance, HTML benchmarks and PERF077 pending fragment against the measured implementation commit and the merged product revision: no differences. The runtime baseline itself predates the final main synchronization; the measurements are not a fresh benchmark of the entire merged runtime. PR metadata records 20 files, 2334 insertions and 377 deletions. No production Java, public HTML API or normative specification changes. No per-PR version bump.

## Engineering opportunity inventory and disposition

| Area | Implemented opportunity | Boundary or rejected alternative |
| --- | --- | --- |
| Public constructors and initialization | Reuse invocation-owned frozen rest Arrays when admissible, use direct small suffix construction and private prepared element descriptors. | Preserve ordinary callable Closures and public exports; no public representation, invocation or initialization mechanism changes. |
| Node construction | Avoid redundant child-array copies and repeated vocabulary queries; preserve shallow snapshots and child identity. | Never trust construction provenance at render time; retain structural reflection and per-occurrence admission. |
| Attribute admission and ordering | Consolidate private policy lookups; avoid no-op validation callbacks; charge all entries before omission of false flags; compact emitting entries; reuse encoded extension keys; skip small or ascending sorts, reverse strictly descending private Arrays in place; standard sort for mixed order. | Preserve caller Map observations and exact ASCII ordering, including stable equal-key behavior. No general sorting infrastructure. |
| Metadata and URI admission | Reuse private selector policies, consolidate numeric dimension and ASCII screening work, reduce repeated encoding and scans. | Retain authoritative std:uri parsing and all scheme, host, port, path and metadata checks. No alternative parser or std:uri changes. |
| Escaping | Share classification and measurement, scan ordinary runs and reuse unchanged Strings after validation; materialize escaped output only after capacity admission. | Preserve NUL rejection, BOM, Unicode scalars, CR and exact entity spellings. No raw or trusted HTML mode. |
| Serialization | Recycle private traversal frames, retain active-path identity checks, precomputed fixed markup and render-local bounded String-fragment aggregation. | Preserve ordinary reflective observations, iterative traversal, DAG accounting, pre newline compensation and cycle rejection. No alternate serializer or host helper. |
| Limits | Share immutable defaults and private bound data after ordinary limit capture; avoid redundant private operations. | Preserve inclusive limits, exact work/output accounting, caller Map observation sequence and fresh limit errors. |
| Allocation and initialization | Reduce intermediate arrays, encoding and redundant work; bounded fan-in fragment aggregation. | No speculative runtime caching or Java primitives. Aggregation may copy output across levels; not claimed strictly linear in fragment count. Process RSS is not a direct allocation counter. |

The initial implementation was corrected to preserve ordinary reflective and collection observations, avoid nonlocal returns from the nested traversal closure, and return a transferable outcome from a new test. The additional ascending/descending ordering optimization was validated against the existing ordered and reverse-ordered stress cases.

## Correctness and integration

| Check | Result | Provenance |
| --- | --- | --- |
| HTML focal conformance | 221/221 passed | Maintainer terminal, including rerun after descending-order optimization |
| Benchmark smoke | 147 workload cases + 3 series cases passed | Maintainer terminal |
| JVM and Native benchmark verification | PASS | Maintainer terminal; exact independent workload checks |
| Local make check-all | PASS | Maintainer terminal; Protos Core 1614/1614 |
| External process custody fixture class after repair | 56/56 passed | Maintainer Maven output |
| Initial PR CI and failed-job retry | FAIL, one real test in each attempt | [Run 48034041375](https://github.com/guillermomolina/protos/actions/runs/48034041375) |
| Final remote FULL PR CI | 20/20 jobs successful | [Run 48039038465](https://github.com/guillermomolina/protos/actions/runs/48039038465) |
| Required exhaustive aggregate | PASS | [Job 147390969215](https://github.com/guillermomolina/protos/actions/runs/48039038465/job/147390969215) |
| Integration into main | PASS | PR #1424 merge metadata |

The initial Java parallel partition 2 failures concerned lib027PendingWaitObservationIsNotStranded, not HTML. The first attempt observed an exited child; the retry failed to observe pending cleanup dependencies. The test originally cancelled the owner as soon as the shell process was acquired, without evidence that it had installed its TERM disposition. The test-only fix explicitly waits for a readiness file written after the shell installs that disposition. It retains the original assertions, production behavior and timeouts. The focal class and final CI passed. No claim is made that every possible concurrency failure has been eliminated.

## Matched performance measurements

Human-executed on the development checkout using GraalVM 25.6.5.1. Two isolated toolchain homes used canonical std:html imports and the same runtime per comparison. Each of 18 families used two sizes; one first sample, three warm-up samples and five subsequent samples per combination (324 timed samples per variant). Verification was outside the measured operation. String results were checked against independent exact expected output and byte length/SHA-256 identities; structural results were verified by workload oracles. All recorded identities matched between baseline and candidate and across JVM and Native.

Times below are medians of the five subsequent samples in milliseconds. JVM refers to the refined candidate with descending-order optimization; the original candidate measurement was retained separately. Speedups are baseline/candidate, rounded.

| Workload | Size | JVM baseline | JVM candidate | JVM speedup | Native baseline | Native candidate | Native speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| construct-small | 256 | 227.350 | 199.118 | 1.14x | 112.767 | 94.413 | 1.19x |
| construct-small | 1024 | 398.196 | 232.172 | 1.72x | 396.511 | 344.687 | 1.15x |
| construct-wide | 256 | 6.985 | 1.527 | 4.57x | 1.438 | 0.799 | 1.80x |
| construct-wide | 1024 | 21.412 | 5.602 | 3.82x | 5.221 | 2.928 | 1.78x |
| construct-attributes | 256 | 36.042 | 36.065 | 1.00x | 8.490 | 7.022 | 1.21x |
| construct-attributes | 1024 | 136.616 | 28.044 | 4.87x | 34.623 | 18.901 | 1.83x |
| construct-uris | 256 | 351.137 | 235.969 | 1.49x | 190.517 | 165.388 | 1.15x |
| construct-uris | 1024 | 488.178 | 378.817 | 1.29x | 672.049 | 585.137 | 1.15x |
| construct-metadata | 256 | 8.680 | 1.093 | 7.94x | 2.023 | 1.316 | 1.54x |
| construct-metadata | 1024 | 32.587 | 2.141 | 15.22x | 4.446 | 2.291 | 1.94x |
| escape-text-plain | 4096 | 59.964 | 27.708 | 2.16x | 73.083 | 47.244 | 1.55x |
| escape-text-plain | 16384 | 229.182 | 65.826 | 3.48x | 284.472 | 94.148 | 3.02x |
| escape-attribute-replacements | 4096 | 297.100 | 246.297 | 1.21x | 457.881 | 376.606 | 1.22x |
| escape-attribute-replacements | 16384 | 1165.742 | 790.704 | 1.47x | 1914.754 | 1432.023 | 1.34x |
| escape-unicode | 4096 | 126.983 | 67.696 | 1.88x | 195.579 | 117.389 | 1.67x |
| escape-unicode | 16384 | 507.490 | 261.020 | 1.94x | 846.536 | 472.822 | 1.79x |
| escape-dense | 4096 | 72.184 | 62.546 | 1.15x | 101.964 | 95.623 | 1.07x |
| escape-dense | 16384 | 287.398 | 249.347 | 1.15x | 410.409 | 412.386 | 1.00x |
| render-wide | 256 | 135.531 | 101.587 | 1.33x | 51.771 | 47.387 | 1.09x |
| render-wide | 1024 | 288.334 | 260.137 | 1.11x | 190.221 | 130.966 | 1.45x |
| render-deep | 32 | 6.169 | 5.918 | 1.04x | 3.013 | 3.112 | 0.97x |
| render-deep | 128 | 23.391 | 21.664 | 1.08x | 12.766 | 11.709 | 1.09x |
| render-shared | 256 | 104.919 | 60.188 | 1.74x | 44.850 | 35.256 | 1.27x |
| render-shared | 1024 | 366.976 | 260.383 | 1.41x | 146.172 | 118.596 | 1.23x |
| render-ordered-attributes | 256 | 80.909 | 54.741 | 1.48x | 56.406 | 23.366 | 2.41x |
| render-ordered-attributes | 1024 | 364.868 | 94.581 | 3.86x | 214.768 | 81.373 | 2.64x |
| render-reversed-attributes | 256 | 77.852 | 28.692 | 2.71x | 47.213 | 20.298 | 2.33x |
| render-reversed-attributes | 1024 | 140.632 | 101.716 | 1.38x | 214.359 | 76.525 | 2.80x |
| render-large-text | 4096 | 109.618 | 20.668 | 5.30x | 168.272 | 28.285 | 5.95x |
| render-large-text | 16384 | 437.291 | 80.068 | 5.46x | 711.850 | 112.344 | 6.34x |
| render-mixed-text | 4096 | 221.528 | 155.444 | 1.43x | 306.855 | 244.668 | 1.25x |
| render-mixed-text | 16384 | 771.608 | 538.746 | 1.43x | 1333.968 | 1011.684 | 1.32x |
| document | 64 | 260.227 | 549.489 | 0.47x | 428.215 | 331.297 | 1.29x |
| document | 256 | 1047.491 | 785.305 | 1.33x | 1674.415 | 1321.130 | 1.27x |
| limit-rejection | 254 | 6.039 | 1.570 | 3.85x | 1.475 | 1.261 | 1.17x |
| limit-rejection | 256 | 3.635 | 1.498 | 2.43x | 0.653 | 0.793 | 0.82x |

JVM: 34/36 medians improved. Native: 33/36 medians improved. Native whole benchmark process elapsed 139.08 to 105.99 seconds (-23.79%); peak RSS 951736 to 972980 KiB (+2.23%); three startup/import samples had medians 219.031 to 230.028 ms (+5.02%). Initial JVM startup/import medians 2371.436 and 2348.287 ms were for the pre-refinement candidate, not remeasured after refinement.

## Regressions and interpretation

The first JVM candidate regressed on reversed attributes (0.89x/0.79x); the refined monotonic-order recognition improved these to 2.71x/1.38x. The document workload remains sensitive to execution history. A separate JVM diagnostic isolated each size/variant in its own process, with five warmups and seven subsequent measurements, and timed construction and rendering separately:

| Sections | Construction baseline/candidate ms | Render baseline/candidate ms | Total baseline/candidate ms |
| ---: | --- | --- | --- |
| 32 | 160.962 / 127.217 | 285.367 / 195.172 | 446.329 / 322.929 |
| 64 | 323.456 / 351.263 | 537.009 / 537.999 | 853.814 / 877.434 |
| 128 | 266.822 / 234.418 | 373.495 / 435.282 | 640.317 / 760.498 |
| 256 | 344.646 / 252.135 | 673.373 / 526.910 | 1013.896 / 782.217 |

The isolated 64-section slowdown was approximately 2.8% rather than 111.2%; the 128-section isolated total was approximately 18.8% slower. Baseline timings themselves were non-monotonic across sizes, and samples within processes changed as execution progressed. JIT warm-up is a plausible contributor, not a proven sole cause. Native document medians improved by 22.63% and 21.10% respectively. Native negative deltas were 1.977 ms for dense escaping, 0.099 ms for shallow render and 0.140 ms for limit rejection; samples overlapped. These results and process memory/startup tradeoffs do not justify another speculative production change.

The maintainer archived 23 local evidence files outside target at /home/vscode/perf077-evidence.a20Dkj before integrated validation. This record transcribes the supplied measurement summaries, not the underlying local raw logs or per-result digests, which were not directly available to the documentation publisher. No direct allocation or GC measurements, deployment, website speedup or release claim is made. Historical PERF062/PERF063 and website measurements are distinct workloads; no historical baseline was substituted.

## Disposition

Implementation and integration complete; retain the measured tradeoffs and the test-only CI fix. Independent consumer-side [WEB016](https://github.com/guillermomolina/protos-website/issues/12) remains outside this closure. No new semantic decision or additional runtime infrastructure is implied.

Product references: [benchmark definitions](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/protos/benchmarks/html/Workloads.protos), [benchmark README](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/protos/benchmarks/html/README.md), [pending changelog](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/changelog/pending/PERF077.md).
