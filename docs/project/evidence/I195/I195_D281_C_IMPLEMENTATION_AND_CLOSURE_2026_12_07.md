# I195 — Explicit variadic FFM bindings: implementation and closure evidence

Date: 2026-12-07.

## Stable identities

- Owning Issue: [I195 #1380](https://github.com/guillermomolina/protos/issues/1380).
- Ratified parent: [D281 #1377](https://github.com/guillermomolina/protos/issues/1377); [owner approval](https://github.com/guillermomolina/protos/issues/1377#issuecomment-7483647259).
- [Selected D281-C contract](https://github.com/guillermomolina/protos-project-docs/blob/6c1beace1c0c2b824ac34a320faf4debf0ba0da2/docs/project/decisions/language/D281_C_EXPLICIT_VARIADIC_FFM_BINDINGS_SELECTED_2026_12_07.md) and [comparative research](https://github.com/guillermomolina/protos-project-docs/blob/6c1beace1c0c2b824ac34a320faf4debf0ba0da2/docs/project/evidence/D281/D281_C_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md).
- [PR #1383](https://github.com/guillermomolina/protos/pull/1383), merged 2026-12-07 15:51:37 UTC.
- PROTOS_REVISION: [33e5220d0efc3bde2d2b91f2db7db52b58b8a73b](https://github.com/guillermomolina/protos/commit/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b); verified against main.
- Accepted PR head: `b18738dd5db2d891c67da3d8b07b9b8ddaac660f`.
- [Final PR CI](https://github.com/guillermomolina/protos/actions/runs/47856575490), attempt 1; [required aggregate](https://github.com/guillermomolina/protos/actions/runs/47856575490/job/146768209050).

## Published scope

The standard library exposes `bindVariadic` and `bindVariadicPreserving`. The two descriptor Arrays are snapshotted, the fixed C boundary is explicit (including when the variadic tail is empty), and invocation uses a fresh ordinary Closure of declared arity. Public validation and composition remain in Protos. Existing fixed calls are unchanged.

The existing provider signature records the boundary and passes the standard FFM linker option `firstVariadicArg`. Logical admission precedes physical promotions: signed and unsigned 8- and 16-bit integers become C int with appropriate extension, and f32 is rounded to binary32 before widening to double. Nine exact Native Image shapes include their variadic boundary; registered fixed or differently bounded shapes do not authorize an unregistered signature. Existing RootActor authority, resource custody and borrowing are retained. The final PR changes 24 files, with no new production Java class, Core or Bytecode DSL change.

Revision-bound product sources:

- [Normative FFI contract](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/spec/semantics/FFI.md) and [public guide](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/docs/guide/library/ffi.md).
- [Protos bindings](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/protos/lib/ffi/internal/Bindings.protos) and [provider signature, admission and promotions](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmBinding.java).
- [Genuine variadic C fixture](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/protos/tests/foreign-provider/native/ffi_test.c), [variadic test programs](https://github.com/guillermomolina/protos/tree/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/protos/tests/foreign-provider/variadic), [Java ABI fixture tests](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/src/test/java/com/guillermomolina/protos/execution/foreign/api/ProtosI144FfmFixtureAbiTest.java).
- [Implementation fragment](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/changelog/pending/I195.md) and [normative fragment](https://github.com/guillermomolina/protos/blob/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b/spec/changelog/pending/D281-C.md). Release-cycle versioning is unchanged.

The earlier D281 evidence records the revision-bound Truffle NFI signature builder, variadic promotion and serialization precedents. The existing provider implements equivalent logical admission, boundary and physical promotion using FFM rather than importing a second native-call architecture.

## Validation

Maintainer-reported local execution (not independently re-executed by the coordinating agent):

| Gate | Result |
| --- | --- |
| Java FFM and module resolver focal tests | 80/80 across the initial run and corrected public-inventory test |
| Standard library ffi | 11/11 |
| Native FFM | 32/32 |
| Native variadic registered and unregistered cases | Both exit status 0 |
| Native regression suite | PASS |
| Native fallback runtime markers / compilation failures | 0 / 0 |
| make check-all | PASS, Protos smoke/conformance 1614/1614 |

The initially stale public-surface assertion was updated to 13 descriptors plus 31 Closures, 44 members total. The first remote run [47852754679](https://github.com/guillermomolina/protos/actions/runs/47852754679) had 18 successful jobs; compilerability failed only at the directory-file inventory (33 tracked files, limit 30), and the aggregate consequently failed. The local pre-staging check had counted only indexed paths, not the three new untracked test files. The final PR places the three programs in the variadic subdirectory and updates their consumers without relaxing the limit.

Independently verified through GitHub: final run 47856575490 succeeded on the accepted PR head, with all 20 jobs successful, including compilerability, four parallel Java jobs, serial Java, eight Protos suite shards, foreign-provider validation, Native Image and the required exhaustive aggregate. This is the definitive acceptance evidence after the fixture relocation. No benchmark was requested or performed.

## Boundary and downstream handoff

The LP64 ioctl-compatible shape was tested using a genuinely variadic C fixture, not a real terminal ioctl. The result establishes the generic FFI prerequisite; it does not establish PTY resize, signal-handler preservation or end-to-end LIB032/D260 acceptance. The initial LIB032 delivery remains independent. Actual terminal integration and its real PTY JVM/Native gates belong to subsequent terminal work. Unsupported variadic positions and unregistered Native signatures remain excluded by the normative contract.

The directory-limit pre-staging coverage gap is a separate repository-validation concern; it is not an outstanding I195 ABI implementation defect.

## Closure

I195 is complete on main; the native parent D281 is closed and the native child relationship remains intact. GitHub auto-closed I195 as completed through the merged PR, and the final durable record and closure comment reconcile that automatic closure. The separate LIB032 outcome is not closed by this publication.
