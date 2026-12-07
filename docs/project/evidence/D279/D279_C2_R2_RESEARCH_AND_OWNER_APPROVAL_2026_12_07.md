# D279-C2-R2 — Research, reproduction and owner approval (2026-12-07)

## Provenance and evidence boundary

The project owner explicitly approved **D279-C2-R2** in the active design interaction on 2026-12-07, after the C2-R1 comparison and supplemental investigation. The owner explicitly authorized updating Issues in guillermomolina/protos and direct commit/push in guillermomolina/protos-project-docs. [Selected contract](../../decisions/language/D279_C2_R2_STRICT_LIVE_READ_ONLY_FILESYSTEM_RATIFIED_2026_12_07.md). [D279 #1371](https://github.com/guillermomolina/protos/issues/1371), [BUG052 #1370](https://github.com/guillermomolina/protos/issues/1370).

Product research baseline: [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3). The two research rounds were read-only. Some long secondary normative documents and historical records were inspected by relevant ranges rather than in full; the complete Truffle implementation-space survey and exact per-change Java equivalences remain incomplete. This limitation was explicitly reported before approval. No product edits, builds, new tests, Native security proof or benchmarks were performed by the agent. Approval is semantic; not a claim that the implementation is feasible in all interleavings or already compliant.

## Independent human reproduction

[Maintainer report in D279](https://github.com/guillermomolina/protos/issues/1371#issuecomment-7477988520) and [BUG052](https://github.com/guillermomolina/protos/issues/1370#issuecomment-7477987828), 2026-12-07: installed Protos reports 0.4.286-SNAPSHOT. Dependency-free temporary package, root-only manifest/lock, one registered source, 14 Cases, explicit fixtures and one job. Exit 1; **5 passed, 9 failed**.

Pass: whole-file read, Core entries, denied write, denied final-link read, intermediate-link metadata negative control (unsupported-provider refusal alone suffices). Fail: regular/root metadata, proven final absence, isFile, isDirectory, exists, isLink, walk and glob. Fixture listing unchanged, no written.txt. Exact executable source revision was not independently inspected. This confirms the provider-contract gap, not each individual downstream failure's cause.

Downstream website report: 138 Cases discovered; functional 91/91; repository 15/24 after TOOL018; PackageContractTest 3 failures, SourceContractTest 6, HistoricalRoutes 5/5, BrowserSafety 6/6. No performance Cases run. Target post-repair 14/14, 24/24 and retain 91/91.

## Source audit

All product paths below refer to the product research baseline above (source links pin that revision). The existing refusal conforms to [FILESYSTEM.md §20.5](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/spec/io/FILESYSTEM.md). D276 grants strict observation to captured and confined mutable providers; the NIO live read-only backend inherits NONE. Its negative test `liveNioTreeGainsNoLibraryGuaranteesFromNoFollowLookup` must stay valid. Existing std:io/files source algorithms and private bridge already implement the provider support distinction; no public library additions needed.

| Component | Finding |
| --- | --- |
| [ProtosCli.java](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java#L1618-L1722) | acquireProjectTestTool checks project inputs, prepares package resolver, then retains NIO planning/fixture root. |
| ProtosPackageRunDriver.prepare; ProtosExactExternalRequirementsPreflight, ProtosWorkspacePackagePreflight, ProtosExternalPackagePlanningPreflight | Each preflight opens its own NIO root; preparation does not return a shared native root. |
| [ProtosWorkspacePackageSourceLookup](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/main/java/com/guillermomolina/protos/execution/workspace/ProtosWorkspacePackageSourceLookup.java), ProtosWorkspacePackageProjectIndex, workspace and V2 resolvers | Workspace source selection uses exact name/ownership checks and toRealPath; [ProtosModuleSource.fromPath](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/src/main/java/com/guillermomolina/protos/execution/modules/ProtosModuleSource.java) reads a physical pathname. No joint immutable physical-root proof. Replacing all of this is disproportionate and excluded. |
| ProtosTestToolFileSelectionFacility.ProjectSources and resolveFixtureDirectory | Concrete NIO custody, validates relative locator, selects temporary subtree and retains components. |
| ProtosTestLogicalCaseAttemptBridge | After successful signature validation, opens independent subtree; closes after Process termination. Keep this timing and isolation. |
| ProtosNioReadOnlyTreeFilesystemBackend | SecureDirectoryStream provides relative operations, no public descriptor export; no proof of strict mount/regular-file semantics. Do not promote or reflect into JDK internals. |
| ProtosLinuxConfinedReadWriteTreeFilesystemBackend | Constructor takes selected root fd and worker; current provision(Path) opens root by pathname and installs mutable Landlock. No existing safe read-only subtree provisioning entry. |
| ProtosLinuxConfinedFilesystemNative, Names | Existing openBeneath uses RESOLVE_BENEATH, NO_SYMLINKS, NO_MAGICLINKS, NO_XDEV, O_NOFOLLOW, O_CLOEXEC. Empty components select ".". fstat and O_PATH metadata already exist. |
| ProtosLinuxConfinedFilesystemWorker | Two platform threads per grant, driver plus restricted syscall executor, bounded queue, independent shutdown. With one parent and J active Cases, structural estimate 2(J+1) threads; not a benchmark. |
| ProtosLinuxConfinedReadWriteTreeFileResource | Existing capability traits include seek, size, sync; writable gates truncate/setTimes. Do not extend fixture File surface silently. |
| Main.protos, ProjectSuite.protos, Options.protos | Existing selection, listing and sharding pipeline; listing exits before scheduling. Existing architecture/public integration tests cover signature-before-grant and listing with fixtures. |

Relevant normative/decision material: FILESYSTEM §§18,20–20.5, IO_CORE and PROCESS_IO lifecycle/authority sections, MODULES resolution and ownership; D248-B, D250-B1, D276-L2-R1, D278-C1, PLAT072-E and PLAT073-C. D250 explicitly deferred live read-only derived modes; D276 restricts strict provider guarantees; PLAT072 rejected pathname/mountinfo/fileKey checks. D279 makes only the explicit deltas recorded in the selected contract.

## Comparative research and choice

C1 (compatibility mode) supplies strict fixtures where proved, otherwise old Core-only fixtures. C2 mandates strict observation whenever a retained Case needs fixtures. C2-R1 was refined to R2 after the resolver/custody audit: avoid general package resolver migration, preserve listing and empty-shard behavior without unused strict grants, reject final root link for strict authority, and retain independent module authority. Strongest objection to C2 is reduced fixture-execution portability versus C1; explicit unsupported-platform failure is preferable to a silent capability profile that makes ordinary repository checks fail at runtime. C2 uses no new public operation, not a new rights DSL.

Initial C2-R1 qualitative GITHUB010 comparison (1–5, total 60, not measured performance). R2 narrows implementation scope and qualifies listing/empty-shard compatibility; no new quantitative score or runtime proof was claimed.

| Criterion | A: unchanged | C1: compatibility | C2: strict | Rationale |
| --- | ---: | ---: | ---: | --- |
| Correctness | 3 | 4 | 5 | A cannot meet consumer need; C1 varies capability; C2 requires proof. |
| Protos alignment | 3 | 4 | 5 | Explicit capability failure instead of hidden substitution. |
| Proportionality | 2 | 5 | 4 | C1 cheapest compatibility; C2 bounded backend extension. |
| Incremental growth | 2 | 5 | 5 | Existing provider support level and source algorithms suffice. |
| Future options | 3 | 5 | 5 | Preserve provider abstractions and defer other rights. |
| Scalability | 4 | 4 | 4 | Bounded active work; grant cost remains unmeasured. |
| Simplicity | 4 | 3 | 5 | C2 one execution guarantee rather than two modes. |
| Portability | 5 | 5 | 3 | C2 refuses unsupported fixture-execution hosts. |
| Cost | 5 | 4 | 4 | A no change; others need custody work. |
| Failure/operability | 2 | 3 | 5 | Explicit admission rather than downstream unsupported errors. |
| Reversibility | 2 | 4 | 4 | Preserve public shape, bounded provider changes. |
| Evidence maturity | 5 | 3 | 3 | Existing behavior known; proposed provider proof pending. |
| Total | 40 | 49 | 52 | Semantic confidence higher than implementation/security confidence. |

Reject promoting NIO on no-follow alone, captured snapshots (not live), hidden mutable wrapper, generic rights matrix, reflective fd extraction, path reauthorization, pathname/inode check-then-reopen, proc/self/fd bridge, duplicate native backend, and complete Package System migration. The preferred direction is existing native descriptor acquisition from initial fixture authorization and existing backend/worker extension, conditional on proving custody. The owner did not approve any new architecture or Java patch.

Prior art (primary links): Linux [openat2](https://man7.org/linux/man-pages/man2/openat2.2.html), [landlock](https://man7.org/linux/man-pages/man7/landlock.7.html), [path_resolution](https://man7.org/linux/man-pages/man7/path_resolution.7.html); Java [SecureDirectoryStream](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/nio/file/SecureDirectoryStream.html); Go [os.Root](https://pkg.go.dev/os#Root) (not mount exclusion); Rust [cap_std::fs::Dir](https://docs.rs/cap-std/latest/cap_std/fs/struct.Dir.html), [WASI filesystem](https://github.com/WebAssembly/wasi-filesystem), FreeBSD [Capsicum](https://man.freebsd.org/cgi/man.cgi?query=capsicum&sektion=4). Capability-relative operations and observation independent of write authority are precedents, not a Linux security proof. Windows reparse points and macOS limitations require separate platform proof; no portable fallback.

GraalPy exact revision [5feac27b73ad18a91b1ac63e89a65b36bd73e42d](https://github.com/oracle/graalpython/tree/5feac27b73ad18a91b1ac63e89a65b36bd73e42d): [NativePosixSupport.java](https://github.com/oracle/graalpython/blob/5feac27b73ad18a91b1ac63e89a65b36bd73e42d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/NativePosixSupport.java), openat L774, close L789, dup L855, dup2 L865, fstatat L1170, fstat L1191, fdopendir L1436, closedir L1446, each Override and TruffleBoundary. [PosixModuleBuiltins.java](https://github.com/oracle/graalpython/blob/5feac27b73ad18a91b1ac63e89a65b36bd73e42d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/PosixModuleBuiltins.java): OpenNode.open, StatNode.doStatPath/doStatFd, LStatNode.doStatPath and ScandirNode.scandirFd/ListdirNode.listdirFd use Specialization and delegate to the existing Posix support; fd enumeration uses dupAndFdopendir. These verify operation-level behavior, not an equivalent Landlock Case-provisioning architecture. One PosixSupportLibrary source lookup returned 404; no equivalence claim based on that missing source. Truffle FileSystems.ReadOnlyFileSystem delegates reads while refusing mutation; not proof of strict confinement. Further cross-Truffle investigation is mandatory before concrete Java changes where correspondence has not been verified.

## Falsification and handoff

- Verify same-root and subdirectory selection from retained authority, root replacement and rename/swap races, closure concurrent with descriptor handoff, descriptor-number reuse, no authority resurrection or double close.
- Verify both same-device and different-device mount crossings, intermediate and final links, proven necessary-ancestor absence, non-directory intermediates and denied/uncertain errors. Do not claim mount test success where privileges cause a skip.
- Metadata must describe selected entry and classify final link without following. Existing Linux full-path ENOENT and captured missing-ancestor behavior motivate the explicit clarification; not permission to hide arbitrary errors. Prove the existing strict regular-file guarantee under replacement races. Existing Linux open uses O_NONBLOCK/O_NOCTTY and fstat after open; special-file open effects are an unresolved proof concern, not a security PASS.
- Reject every mutation route including read-only create options, timestamps and copy destination. Read-only Landlock alone is insufficient; enforce backend admission and preserve optional File surface.
- Signature mismatch/discovery/listing/valid empty shard must not provision Case authority. Global unsupported fixture execution refuses before body; no-fixture and other provider/repository behavior unchanged. Validate independence and cleanup with parallel jobs and cancellation.
- Post-repair reproduction 14/14, website repository 24/24 and functional 91/91, actual JVM and rebuilt installed Native, focused regressions then check-all and exhaustive PR CI. No benchmark required now.
- If proof needs new durable platform architecture or any broader semantic change, stop for the appropriate exact decision. Otherwise extend existing mechanisms within PLAT072/073. Normative reconciliation governs dependent production changes; the specification and implementation publish together in one slice and PR.

GITHUB021: exact owner-approved deltas and preserved invariants are enumerated in the selected contract. Design selection is complete. Post-ratification coordination correction (2026-12-07): the owner rejected assigning new capability implementation to BUG052 and directed that normative reconciliation and implementation belong to the same slice. [I193 #1372](https://github.com/guillermomolina/protos/issues/1372) owns both, published together in one PR. BUG052 is the completed diagnostic intake for conforming prior behavior, not an implementation owner. The original approval, reproduction and research results are unchanged. No implementation acceptance is claimed.
