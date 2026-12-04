# PERF050 — Actor and isolated-parallel transfer publication and benchmarks

Date: 2026-12-04. Non-normative snapshot evidence.

## Publication and authority

- Owning issue: [PERF050 #1235](https://github.com/guillermomolina/protos/issues/1235).
- Product publication: [194f2e5ac82273d90a6c205fe00d7ccc632c4e63](https://github.com/guillermomolina/protos/commit/194f2e5ac82273d90a6c205fe00d7ccc632c4e63), implementation 0.4.281-SNAPSHOT, parent [3458b6ccb82d9c89f54f32a758d3d767a61838c4](https://github.com/guillermomolina/protos/commit/3458b6ccb82d9c89f54f32a758d3d767a61838c4). Verified on main by the coordinator. Sixteen changed paths: seven production Java files, five Java test files, two guest conformance files, pom.xml and CHANGELOG.md. The published changelog describes implementation, not measured performance.
- Design: [D275 C2 ratification](../../decisions/language/D275_C2_VALUE_OWNERSHIP_ISOLATION_AND_TRANSFER.md), at [a753ef1f07fb1a315adc50854c25faff91d78207](https://github.com/guillermomolina/protos-project-docs/blob/a753ef1f07fb1a315adc50854c25faff91d78207/docs/project/decisions/language/D275_C2_VALUE_OWNERSHIP_ISOLATION_AND_TRANSFER.md); [D275 #1266](https://github.com/guillermomolina/protos/issues/1266) completed. No specification changes, new public ownership types, capability delegation, writable regions, universal COW, remote transport or JSON serialization introduced. Native blocked-by list for PERF050 is empty.
- Normative owners: [ACTORS.md §§16–18](https://github.com/guillermomolina/protos/blob/194f2e5ac82273d90a6c205fe00d7ccc632c4e63/spec/concurrency/ACTORS.md), [PARALLEL_EXECUTION.md §71](https://github.com/guillermomolina/protos/blob/194f2e5ac82273d90a6c205fe00d7ccc632c4e63/spec/concurrency/PARALLEL_EXECUTION.md), [BYTE_IO.md](https://github.com/guillermomolina/protos/blob/194f2e5ac82273d90a6c205fe00d7ccc632c4e63/spec/io/BYTE_IO.md). Preserve invocation-time snapshots, distinct logical identities, graph aliases/cycles, slot and delegation edges, admission restrictions, and write snapshots.

## Implementation and causal source evidence

The exact product diff is linked above. Runtime paths remain ordinary same-Process snapshot formation and materialization; no alternate transport path is introduced.

| Family | Removed cost | Retained cost / boundary |
| --- | --- | --- |
| Bytes | Previous octetSnapshot plus append copied the logical octets twice; copyOctetsForRuntime uses Arrays.copyOf of logical length directly into an empty open destination. | One independent physical payload copy per affected transfer stage, plus ordinary graph, I/O and scheduling costs. No zero-copy claim. |
| Primitive Array | IndexedGeneration.publishPrimitiveTransferGeneration makes a distinct published generation sharing protected primitive backing; transferShellForRuntime avoids per-element population and boxing. | Logical destination object/generation, slot/parent validation, existing writable-generation detachment when mutated; reference backing never shared. |
| Reference Array | Allocate owned Object[] placeholders directly rather than intermediate collection plus copy. | Recursive reference validation/population, aliases/cycles, slot/parent transfer. |
| Primitive Vector | transferShellForRuntime clones long[] or double[] directly. | Independent destination storage, descriptors, slots, reference/rich-number path for other representations. |
| Integer Matrix | transferShellForRuntime clones long[] directly with exact dimension checks. | Independent storage; Float Matrix packing/reification unchanged, reference/rich-number path retained. |
| Ordinary graphs, Map/IdentityMap, scalar values, capability references | No new storage or capability mechanism. | Existing traversal, identity memoization, admission and semantic-record materialization. |

Affected integration owners: ProtosActorValueTransfer, ProtosParallelRuntime, ProtosDetachedExecutionValue. Existing Actor send/request/spawn/reply/Group routes retain their graph snapshot and materialization contract. P and detached boundaries retain their distinct eligibility rules. No assertion that a frozen wrapper makes its reachable mutable graph transitively immutable. The existing semantic-record materialization phase is retained, not treated as an unconditional second copy of every ordinary graph.

Upstream precedent consulted during implementation review (physical representation mechanisms, not imported Actor semantics):
- [GraalPy SequenceStorageNodes.java](https://github.com/oracle/graalpython/blob/5feac27b73ad18a91b1ac63e89a65b36bd73e42d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/objects/common/SequenceStorageNodes.java): CopyNode, @GenerateUncached, @GenerateInline, @GenerateCached(false), typed @Specialization doByte/doLong/doDouble/doBoolean using logical-length array copies. ByteSequenceStorage and typed storage constructors adopt owned arrays; ObjectSequenceStorage adopts reference storage. PythonUtils.arrayCopyOf delegates to Arrays.copyOf. This supports single-copy primitive adoption, not a new Protos node hierarchy.
- [TruffleRuby ArrayCopyOnWriteNode](https://github.com/oracle/truffleruby/blob/7e4212d5bab07445e27fc79ffe6907e7a730a0f1/src/main/java/org/truffleruby/core/array/ArrayCopyOnWriteNode.java): mutable/nonmutable @Specialization paths, cached storage libraries, distinct delegated views; ArrayDupNode creates a fresh array, ArrayWriteNormalizedNode generalizes nonmutable storage by allocating/copying before writing. Protos reuses its own existing published-generation write path rather than importing another storage hierarchy.
- GraalJS ConstantIntArray and AbstractDoubleArray at 2a4e048a67efac0429bfab75cf8885fa9f7ed1c8 provided supporting backing-copy precedent; guest Integer representation in Protos remains long, not int.
- Retained Float Matrix policy: [PLAT068 R2](../../decisions/platform/PLAT068_R2_FLOAT_ADAPTIVE_MATRIX.md) and [I171/I172 publication](../I171/I171_I172_PRIMITIVE_VALUE_STORAGE_PUBLICATION_2026_11_24.md). Universal COW, shared mutable regions, new ownership API and eager Float repacking were not selected; the first two would exceed the ratified scope or require additional semantics, and Float reification remains required. These source-level mechanisms do not independently establish a throughput improvement.

## Maintainer-executed validation

- Focal Java: 101 tests, zero failures/errors/skips; affected regressions reported successful. Exact additional regression aggregate not supplied.
- Actor bytes-transfer 14/14; Group bytes-transfer 10/10; filesystem writeAllBytes snapshot JUnit 1/1. Initial direct Test Tool selector for the filesystem fixture was invalid, then the owning JUnit method passed; not a runtime failure.
- Existing direct Bytes operations, semantic transfer materialization/family, P acceptance, Actor delivery/admission/request/Group, exact execution and Test Tool discovery were included in the targeted regression command.
- Published tests cover distinct primitive generations and protected backing, reference placeholders, independent Bytes octets, invalid destinations, mutation and independent deliveries, rejection of nontransferable slots/parents, P, and cross-Prelude transfer. Test count is not evidence that every conceivable concurrent interleaving was exercised.
- Local make check-all: terminal output 1567 passed, 0 failed (Protos Test Tool bootstrap completed, 28 seconds for Protos tests); maintainer confirms all local tests pass and clean git diff --check after publication. No coordinator-run tests. Owner directs local gate to be make check-all; exhaustive CI is separate, not claimed locally or remotely.
- Product commit and version independently verified. At evidence capture the product commit check-runs endpoint returned no runs; CI outcome not established.

## Benchmark identity and methodology

Human-executed bounded A/B tests in one local environment, same workloads per backend, alternating independent processes before/after/after/before. Candidate packaged JVM artifact initially protos-0.4.279-SNAPSHOT.jar. Reference exported from local HEAD using git archive, built with mvn package -DskipTests. Reference product revision inferred from version and adjacent publication: [7959aabcf3127bb88badb95ffdbcf9f63c49b6c9](https://github.com/guillermomolina/protos/commit/7959aabcf3127bb88badb95ffdbcf9f63c49b6c9); the initial BASELINE_REVISION and CANDIDATE_DIFF_SHA256 lines were not retained in supplied logs, so exact measured artifact identity is not independently established. Native builds used make build-native for each checkout and explicit PROTOS_HOME. Build success and measurement samples were supplied by the maintainer; binary digests, host CPU/GC settings and allocation profiler output were not supplied.

During Native measurements, PERF054 was published at 07:15:44 UTC (3458b6cc; parent 7959aabc), shortly after reported Native build completion at 07:15:36 UTC. The final unchanged-HEAD/diff assertion failed after the measurements. The 14 PERF050 paths were still the only modified paths, 651 insertions and 88 deletions, clean diff check, no pom/changelog modifications, and current diff SHA-256 c115b0d1e9b21ff3aaabd15e40f4437d7f5e418dd25ea558760a5933aa376e1b. PERF054 touches JSON source/test files and version/changelog, not PERF050 paths. The subsequent product commit changes those same 14 paths and version/changelog. This explains the HEAD movement, but without the initial hash the final unchanged-candidate assertion cannot be reported PASS. Measurements are bounded local evidence for the implementation, not exact final-commit binary certification. No rerun requested by the owner.

Actor echo returns a copied value; consume returns its size. P uses the same work with closure.parallel(...).value(). Payloads prepared outside timing: deterministic byte pattern i mod 256, graph of two small Integer arrays, array of 65,536 Integers. Timing uses monotonicNanoseconds; results checked inside operation, warm-up excluded, six samples per workload/backend/variant (three per process). Counts per sample: scalar 1000, small graph 256, Bytes 64 KiB 256, 1 MiB 32, 16 MiB 4, arrays 64. Warm-up counts: 1000, 128, 4 per Bytes case, 8 per array case. Reported medians per operation in microseconds; timings include runtime scheduling and validation, not just physical copy time.

### JVM (microseconds per operation)

| Workload | Actor before | Actor after | Actor speedup | P before | P after | P speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Scalar | 87.039 | 81.931 | 1.06x | 86.536 | 78.338 | 1.10x |
| Small graph | 191.804 | 217.880 | 0.88x | 203.350 | 149.069 | 1.36x |
| Bytes 64 KiB send | 153.290 | 163.463 | 0.94x | 218.187 | 180.769 | 1.21x |
| Bytes 64 KiB echo | 209.163 | 186.941 | 1.12x | 267.127 | 221.203 | 1.21x |
| Bytes 1 MiB send | 410.305 | 284.493 | 1.44x | 392.735 | 239.696 | 1.64x |
| Bytes 1 MiB echo | 817.282 | 538.521 | 1.52x | 874.050 | 480.788 | 1.82x |
| Bytes 16 MiB send | 7918.388 | 2830.101 | 2.80x | 6906.050 | 2944.166 | 2.35x |
| Bytes 16 MiB echo | 16070.310 | 6252.967 | 2.57x | 13858.960 | 6352.566 | 2.18x |
| Integer Array send | 1904.232 | 66.963 | 28.44x | 1822.218 | 48.493 | 37.58x |
| Integer Array echo | 3606.725 | 81.560 | 44.22x | 3105.574 | 55.519 | 55.94x |
| Integer Array echo + mutation | 3571.002 | 153.808 | 23.22x | 3037.085 | 129.896 | 23.38x |

### Native Image (microseconds per operation)

| Workload | Actor before | Actor after | Actor speedup | P before | P after | P speedup |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Scalar | 25.126 | 20.173 | 1.25x | 24.614 | 24.561 | 1.00x |
| Small graph | 97.295 | 89.836 | 1.08x | 61.591 | 51.829 | 1.19x |
| Bytes 64 KiB send | 133.097 | 68.461 | 1.94x | 165.714 | 163.164 | 1.02x |
| Bytes 64 KiB echo | 213.541 | 165.127 | 1.29x | 285.309 | 247.376 | 1.15x |
| Bytes 1 MiB send | 1809.531 | 962.531 | 1.88x | 1887.517 | 1207.102 | 1.56x |
| Bytes 1 MiB echo | 3739.494 | 2106.044 | 1.78x | 3574.524 | 2416.196 | 1.48x |
| Bytes 16 MiB send | 14195.601 | 8762.155 | 1.62x | 18305.784 | 9900.652 | 1.85x |
| Bytes 16 MiB echo | 26546.109 | 18417.577 | 1.44x | 37845.552 | 20138.246 | 1.88x |
| Integer Array send | 2954.270 | 44.173 | 66.88x | 3846.934 | 68.408 | 56.23x |
| Integer Array echo | 5787.980 | 55.789 | 103.75x | 7496.748 | 65.025 | 115.29x |
| Integer Array echo + mutation | 5677.230 | 361.330 | 15.71x | 7663.495 | 489.492 | 15.66x |

All four JVM Actor, four JVM P, four Native Actor and four Native P processes reported BENCHMARK=PASS. The two small JVM Actor regressions (13.60% and 6.64% longer) are retained, not dismissed as proven noise. No statistically controlled confidence interval or universal speedup claim.

### Real byte-I/O pipeline

16 MiB deterministic file SHA-256 341aacac661ccb210720bedaa9ead5d668fe5ea41a73532fc147c71e34040df1. RootActor reads through granted Filesystem; output uses an explicitly authorized dd child sink (same sink in both modes). Two-Actor mode delegates execution grant explicitly at spawn, sends Bytes to the writer Actor and awaits acknowledgement; one outstanding write, overlapped next read. File/child endpoints never transferred. No shell, JSON transport or durability sync. SHA-256 verification outside each timed interval. All 24 initial JVM, 48 longer-warm-up JVM and 48 Native copies verified. Requested 1 MiB reads still returned 256 blocks of 64 KiB in each copy. First JVM run had only one warm-up per mode; longer JVM and Native runs use three warm-ups per mode and six measured samples per variant/mode.

| Run | Single Actor before/after ms | Two Actors before/after ms | Two Actor MiB/s before/after | Actor time reduction | Excess two-Actor time before/after ms |
| --- | --- | --- | --- | --- | --- |
| JVM initial | 120.441 / 110.774 | 181.300 / 190.449 | 88.25 / 84.01 | -5.05% | 60.859 / 79.675 |
| JVM longer warm-up | 110.481 / 90.859 | 170.689 / 120.210 | 93.74 / 133.10 | 29.57% | 60.208 / 29.351 |
| Native longer warm-up | 363.364 / 297.212 | 511.899 / 446.875 | 31.26 / 35.80 | 12.70% | 148.535 / 149.663 |

The initial JVM pipeline worsened; later JVM pipeline improved with a simultaneous improvement in the single-Actor control. Native total pipeline time improved but excess two-Actor time did not decrease. These observations are end-to-end throughput, not isolated causal estimates or proof of a Native pipeline-specific gain. The source-level copy reduction and isolated transfer results establish the targeted mechanism much more directly. No additional profiling, distinct throughput measurement of fan-out, nontransferred access, Vector/Matrix or allocation counts was performed. Copy volume is established by implementation inspection, not a profiler. No broad performance claim beyond the measured workloads.

## Closure disposition

Maintainer explicitly confirms publication, clean diff and all local tests passing, and directs closure without leaving completed work in review. The bounded implementation objective is delivered and large isolated transfer improvements are observed in both backends. Remaining measurement limitations above are disclosed, not asserted to pass; no separate new work or normative blocker is required by this implementation. Integrated CI outcome and exact final-commit artifact performance are not certified. No new tests or benchmarks were executed by the coordinator.
