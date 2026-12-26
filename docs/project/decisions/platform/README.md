# Platform decision records

This role contains durable `PLATxxx` records for non-normative implementation
architecture tied to a concrete runtime, VM, operating system, or host substrate.
They must not be used as an alternate source of observable Protos semantics.

New unambiguous `PLATxxx` records use this directory. DOC002-F3 migrated the
residual legacy flat platform-decision records here, and DOC002-F5A moved the
separate platform decision registry to
[`../../registries/PLATFORM_ARCHITECTURE_DECISIONS.md`](../../registries/PLATFORM_ARCHITECTURE_DECISIONS.md).

## Current platform decision records

- [`PLAT001_TRUFFLE_RUNTIME_HOSTING.md`](PLAT001_TRUFFLE_RUNTIME_HOSTING.md)
- [`PLAT002_NETWORK_CAPABILITY_REPRESENTATION.md`](PLAT002_NETWORK_CAPABILITY_REPRESENTATION.md)
- [`PLAT003_TCP_LIVE_RESOURCE_ARCHITECTURE.md`](PLAT003_TCP_LIVE_RESOURCE_ARCHITECTURE.md)
- [`PLAT004_TRUFFLE_SOURCE_SECTION_OWNERSHIP.md`](PLAT004_TRUFFLE_SOURCE_SECTION_OWNERSHIP.md)
- [`PLAT005_TRUFFLE_INSTRUMENTATION_ARCHITECTURE.md`](PLAT005_TRUFFLE_INSTRUMENTATION_ARCHITECTURE.md)
- [`PLAT006_TCP_HOST_IO_OPERATION_ENGINE.md`](PLAT006_TCP_HOST_IO_OPERATION_ENGINE.md)
- [`PLAT007_IPV6_ONLY_TCP_LISTENER_ENFORCEMENT.md`](PLAT007_IPV6_ONLY_TCP_LISTENER_ENFORCEMENT.md)
- [`PLAT008_TRUFFLE_REPLAY_SITE_IDENTITY.md`](PLAT008_TRUFFLE_REPLAY_SITE_IDENTITY.md)
- [`PLAT009_BYTEWRITABLE_FIRST_EFFECT_GATE.md`](PLAT009_BYTEWRITABLE_FIRST_EFFECT_GATE.md)
- [`PLAT010_ACTOR_PLATFORM_CARRIERS.md`](PLAT010_ACTOR_PLATFORM_CARRIERS.md)
- [`PLAT011_RUNTIMEHOST_CARRIER_SUBSTRATE.md`](PLAT011_RUNTIMEHOST_CARRIER_SUBSTRATE.md)
- [`PLAT012_VERIFIED_EXTERNAL_PACKAGE_CUSTODY_SOURCE_RESOLUTION.md`](PLAT012_VERIFIED_EXTERNAL_PACKAGE_CUSTODY_SOURCE_RESOLUTION.md)
- [`PLAT013_TRUFFLE_DEBUGGER_INTEROP_VALUE_PROJECTION.md`](PLAT013_TRUFFLE_DEBUGGER_INTEROP_VALUE_PROJECTION.md)
- [`PLAT014_TRUFFLE_COOPERATIVE_CONTINUATIONS.md`](PLAT014_TRUFFLE_COOPERATIVE_CONTINUATIONS.md)
- [`PLAT015_TRUFFLE_DEBUGGER_SCOPE_PROJECTION.md`](PLAT015_TRUFFLE_DEBUGGER_SCOPE_PROJECTION.md)
- [`PLAT067_UNIFIED_PROOF_OPTIMIZED_BYTECODE_DSL_WITH_LAZY_TOOLING.md`](PLAT067_UNIFIED_PROOF_OPTIMIZED_BYTECODE_DSL_WITH_LAZY_TOOLING.md) — 2026-10-19 owner-ratified Candidate B: single optimized semantic stream, lazy Truffle source/tags/instrumentation; narrow supersession of NORMAL/DEBUG physical-profile architecture.
- [`PLAT068_R2_FLOAT_ADAPTIVE_MATRIX.md`](PLAT068_R2_FLOAT_ADAPTIVE_MATRIX.md) — 2026-11-23 owner-approved R3 private `long[]`/`double[]`/`Object[]` Vector/Matrix alignment, preserving 2026-10-25 Matrix R2-Float and SIMD deferral; [exact GITHUB010/GITHUB021 evidence](../../evidence/PLAT068/PLAT068_R3_OWNER_APPROVED_NUMERIC_STORAGE_INVARIANTS_2026_11_23.md). I172 completed. Explicit SIMD, BLAS and GPU rejected on 2026-12-25.
- [`PLAT072_LINUX_CONFINED_FILESYSTEM_BACKEND_RATIFIED.md`](PLAT072_LINUX_CONFINED_FILESYSTEM_BACKEND_RATIFIED.md) — 2026-11-07 owner-ratified Linux openat2 + Landlock + JNI isolated-workers architecture; kernel race proof and JVM/Native implementation remain I156/I155 work.
- [`PLAT073_JAVA_25_FFM_AMENDMENT_TO_PLAT072_E.md`](PLAT073_JAVA_25_FFM_AMENDMENT_TO_PLAT072_E.md) — 2026-11-07 owner-ratified prospective Java 25 + FFM-only bridge amendment to the historical PLAT072-E; DIST022/I156 implementation and security proofs remain pending.

- [`PLAT075_PROTOS_FIRST_MODULE_IMPORT_POLICY_RATIFIED.md`](PLAT075_PROTOS_FIRST_MODULE_IMPORT_POLICY_RATIFIED.md) — 2026-11-15 owner-ratified Protos-first import policy; preserves PLAT025 C-prime module lifecycle and delegates production migration to I-family work.
- [`PLAT077_GENERIC_NATIVE_IMAGE_FFM_PROVIDER_A_RATIFIED_2026_11_22.md`](PLAT077_GENERIC_NATIVE_IMAGE_FFM_PROVIDER_A_RATIFIED_2026_11_22.md) — 2026-11-22 owner-ratified Candidate A: minimal existing generic FFM provider in Native Image, finite downcall metadata, no bundled external libraries. Implemented by [I170 #1148](https://github.com/protoslang/protos/issues/1148) at exact [Protos `9c56aba2`](https://github.com/guillermomolina/protos/commit/9c56aba2c8b84a9c44440cb361db85b53fcf30b4); [revision-bound Native acceptance and closure evidence](../../evidence/I170/I170_GENERIC_FFM_NATIVE_IMAGE_IMPLEMENTATION_AND_CLOSURE_2026_11_22.md).

- [`PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md`](PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md) — 2026-12-07 owner-selected A1: system ncursesw directly through existing FFM R2; RootActor custody; [bounded native feasibility and approval evidence](../../evidence/PLAT078/PLAT078_A1_NATIVE_FEASIBILITY_AND_OWNER_APPROVAL_2026_12_07.md). D260 normative publication and LIB032 product conformance pending.

- [`PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md`](PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md) — 2026-12-03 owner-ratified candidate B: generated Surface AST seed, process-free private frontend, distribution-defined Object and complete Java lexer/parser removal through I190-B.
- [`PLAT083_STAGED_PREPARED_CODE_RATIFIED_2026_12_25.md`](PLAT083_STAGED_PREPARED_CODE_RATIFIED_2026_12_25.md) — owner-ratified: prepared code first with the Java frontend, then the switch to the Protos parser; slow-path callback roots are created by compiling the source again.
- [`PLAT083_FRONTEND_PACKAGED_SOURCES_RATIFIED_2026_12_26.md`](PLAT083_FRONTEND_PACKAGED_SOURCES_RATIFIED_2026_12_26.md) — owner-ratified: the Protos frontend reads its sources from inside the JAR or Native executable, without unpacking them.
- [`PLAT083_FRONTEND_SEED_FORMAT_RATIFIED_2026_12_26.md`](PLAT083_FRONTEND_SEED_FORMAT_RATIFIED_2026_12_26.md) — owner-ratified: the frontend seed is a build-only data file that holds sources and their trees.

- [`PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md`](PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md) — owner-ratified hybrid lexical storage and selective materialization; preserves the original 0–10 phase sequence and existing PLAT084-C shared executable ownership. [Phase 1 evidence](../../evidence/PLAT084/2026-12-15-phase1/phase1-viability-and-closure.md).

- [`PLAT084_F08F_R1_BOOLEAN_BOXING_POLICY_RATIFIED_2026_12_16.md`](PLAT084_F08F_R1_BOOLEAN_BOXING_POLICY_RATIFIED_2026_12_16.md) — owner-ratified retention of the I115 boolean boxing policy; [F08F evidence](../../evidence/PLAT084/2026-12-16-f08f/boolean-boxing-policy.md). No production changes.
- [`PLAT085_A_REINFORCED_REGULAR_FILE_ACQUISITION_RATIFIED_2026_12_25.md`](PLAT085_A_REINFORCED_REGULAR_FILE_ACQUISITION_RATIFIED_2026_12_25.md) — owner-ratified candidate A: the reinforced Linux grant keeps `openat2` followed by `fstat` of the same descriptor; no production change or new kernel floor. Tests published by TEST014 in [main `a7b1b0f2`](https://github.com/protoslang/protos/commit/a7b1b0f2d0b3d0b35fd3e1b0b6731e859177251c).
- [`PLAT088_B_MEMBER_OR_ENCLOSING_READ_RATIFIED_2026_12_23.md`](PLAT088_B_MEMBER_OR_ENCLOSING_READ_RATIFIED_2026_12_23.md) — owner-ratified candidate B: reads such as `{ x: x }` no longer materialize the Closure root frame; [implementation evidence](../../evidence/PLAT088/2026-12-23-member-or-enclosing-read-publication.md)
- [`PLAT089_B_DEFERRED_SLOW_PATH_CALLBACK_ROOTS_RATIFIED_2026_12_25.md`](PLAT089_B_DEFERRED_SLOW_PATH_CALLBACK_ROOTS_RATIFIED_2026_12_25.md) — owner-ratified candidate B: the separate root of an inline callback is lowered on first slow-path use; [implementation evidence](../../evidence/I228/I228_PLAT089_B_PUBLICATION_AND_VALIDATION_2026_12_25.md).
- [`PLAT090_C_PER_USER_PREPARED_CODE_CACHE_RATIFIED_2026_12_26.md`](PLAT090_C_PER_USER_PREPARED_CODE_CACHE_RATIFIED_2026_12_26.md) — owner-ratified candidate C: the launcher keeps prepared code of application sources in a private per-user cache; [measurements and packet](../../evidence/PLAT090/2026-12-26-startup-measurement-and-decision-packet.md)

PLAT014 was created directly at the canonical role-first path before F3; F3 preserves it in place. Identifier gaps or future additions do not imply missing migration work by themselves. This list records the post-F3 execution-time set and is not a closed manifest for future platform decisions.
