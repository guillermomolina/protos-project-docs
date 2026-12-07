# PLAT084-C — Compatible shared executable ownership

Status: ratified and implemented, 2026-12-07. This is a non-normative platform decision and publication record, not a change to observable Protos semantics.

## Authority and bounded invariant delta

- [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366)
- [Exact owner approval](https://github.com/guillermomolina/protos/issues/1366#issuecomment-7474909102): “apruebo PLAT084-C, incluyendo la revisión de la restricción Context-local de PLAT001 y PLAT083-C-R1”.
- [Technical audit checkpoint](https://github.com/guillermomolina/protos/issues/1366#issuecomment-7475476289)
- Product research baseline: [0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d](https://github.com/guillermomolina/protos/tree/0ba1c746a229a90b6bbf11eb38cf0ef354c24d2d).
- Release-aligned comparative baseline: [GraalPy 8315e7d6ba8203d81e1c444400f2644b2793e406](https://github.com/oracle/graalpython/tree/8315e7d6ba8203d81e1c444400f2644b2793e406), graal-25.6.5.1.

The owner explicitly superseded mandatory Context-local physical executable ownership in [PLAT001](PLAT001_TRUFFLE_RUNTIME_HOSTING.md) and item 4 of [PLAT083-C-R1](../../evidence/PLAT083/2026-12-05-c-r1-owner-approval-and-reconstruction-contract.md), only to permit compatible Contexts in the same Truffle sharing layer to reuse executable code. The earlier records remain historical evidence. One Context per hosted Process, Actor/P isolation, independent captures, activations, module instances, permissions, cancellation, resources, source provenance and tooling remain invariant. Distinct Engines and incompatible sharing layers do not share physical targets. PLAT083's prepared group reconstruction, phase-correct Object preparation, deterministic generation and private artifact admission remain separate obligations; this decision does not certify the unfinished I190 bootstrap implementation.

## Selected architecture

Use Truffle ContextPolicy.SHARED and language-owned executable roots, CallTargets, source admission caches and inert-template projections. Keep ordinary single-context specialization and select shared-context dispatch by physical target/template where compatible, not retained guest identity. Read actual live storage and invocation-owned state. Share builtin wrapper code by Kind, not native-body instances; each invocation supplies its actual body. The seven structured execution plan holders share only executable code, not Task, I/O or continuation state.

Globally published source-backed Object closures retain inert definitions/templates and no physical bootstrap plan. Admission distinguishes prepublication and postpublication lowering. An already prepared plan may be reused only when its owning language and publication phase are compatible. Parallel execution can reuse such code while constructing independent semantic closures and execution state; foreign Engines project into their own language. Preserve the existing Bytecode DSL execution backend, I115 specialized operations, long/double/boolean guest primitives, source and debugger identities, and return-home/continuation semantics. No global compiler Context, legacy AST replay route or new semantic state-sharing mechanism is authorized.

The technical checkpoint identifies release-aligned precedent for wrapper-root caching and invocation-owned callable bodies, live global storage, shape-based selection, weak profiling, CallTarget PICs, inert executable definition metadata and source-target caches. See that checkpoint for method names and the scope of the comparison. The present closure record does not claim a fresh independent per-method upstream audit.

## Integration and validation

- Published product revision: [dee986a1ab492a864aef7fa5c55f5e6bf5927b4e](https://github.com/guillermomolina/protos/commit/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e), [PR #1376](https://github.com/guillermomolina/protos/pull/1376), merged 2026-12-07 13:42:47 UTC.
- Final PR head: fd4144bf17f14d8108d0d1a9e7dd271934858971; base c5e7099f5038fe4c38521899debaa4413f94cd43; CI merge candidate 90f98c41b287fe7d889e45da95b33aa290d2dce8.
- Initial local focal report: 1,269 tests, no failures or errors, one skipped. Initial make check-all passed. The first remote run exposed 25 failures/errors: synthetic yielding roots lacking publication-phase metadata and outdated architecture assertions. The 17-file test-only repair preserves suspension bodies and proofs, verifies admitted synthetic plans after Object publication, adapts source-backed/native-kind assertions, and tests same-language parallel reuse, independent invocation state and foreign-Engine projection. No production Java changed in the repair.
- Repair focal run: 157 tests across 21 classes, zero failures, errors or skips; 45.217 s. Maintainer-reported make check-all passed; Protos suite 1,614/1,614. Diagnostic markers confirmed same-language executable reuse, independent invocation state, foreign-Engine projection, no AST replay fallback in P, and repeated suspension without replay.
- The [initial failed CI](https://github.com/guillermomolina/protos/actions/runs/47821437488) and [automatic-rebase CI](https://github.com/guillermomolina/protos/actions/runs/47829217979) precede the test repair. The [final CI](https://github.com/guillermomolina/protos/actions/runs/47830180166) completed all 20 jobs successfully, including four Java parallel partitions, Java serial, compilerability, Native Image, foreign providers, eight Protos suite partitions and the [required exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/47830180166/job/146678133966).
- [Pending product changelog](https://github.com/guillermomolina/protos/blob/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e/changelog/pending/PLAT084.md). No version bump or release publication in this work.

No new performance measurements are claimed. Earlier diagnostic observations motivated the decision but do not quantify the benefit of the merged implementation. The remote exhaustive gate is the final acceptance evidence; the smaller repair focal run is not presented as exhaustive runtime coverage. Future prepared-code work and performance evaluation remain separately scoped.
