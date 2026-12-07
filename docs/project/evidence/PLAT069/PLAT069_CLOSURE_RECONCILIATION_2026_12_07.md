# PLAT069 — Closure reconciliation of the historical GraalVM 25.5 evaluation

Date: 2026-12-07

## Owner disposition

The maintainer explicitly indicated on 2026-12-07 that [PLAT069 / protos#1048](https://github.com/guillermomolina/protos/issues/1048) should already be closed. Reconcile the stale paused coordination state to closed/completed for the historical evaluation work item. This is not a new platform design selection or ratification.

## Revision-bound evidence

- The [historical pause record](https://github.com/guillermomolina/protos-project-docs/blob/c05fa0c314cecf939927be2afc36abd25a2ab819/docs/project/evidence/PLAT069/PLAT069_PAUSE_PENDING_I115_SHAPE_CONVERGENCE_2026_11_04.md) documents why the 25.5 evaluation was paused: the published I115 shape/storage convergence was not yet available.
- [I115 #931](https://github.com/guillermomolina/protos/issues/931) is now closed/completed. Its [final evidence at f261ca9be05eecb79cabd883ca5e402801078b1a](https://github.com/guillermomolina/protos-project-docs/blob/f261ca9be05eecb79cabd883ca5e402801078b1a/docs/project/evidence/I115/I115_FINAL_CLOSURE_ALL_WORKLOADS_STRUCTURAL_CONVERGENCE_2026_11_20.md) identifies product revision [2df251847ead94012f8d5a87c2b81d2d981882c7](https://github.com/guillermomolina/protos/commit/2df251847ead94012f8d5a87c2b81d2d981882c7).
- [DIST017 #968](https://github.com/guillermomolina/protos/issues/968) historically owned the 25.5 compatibility migration. It did not itself approve optional capability adoption.
- The active product baseline has moved to GraalVM/Truffle 25.6.5.1: [DIST028 #1226](https://github.com/guillermomolina/protos/issues/1226), adoption revision [ad7270526751cadd5c4f2ea60aa6a1e0fbe804aa](https://github.com/guillermomolina/protos/commit/ad7270526751cadd5c4f2ea60aa6a1e0fbe804aa). Read-only inspection of [pom.xml at 52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/blob/52c37d8a8bff0ec602657579ee1e5b43498148e3/pom.xml) confirms the 25.6.5.1 version property.
- [UPSTREAM007 #1229](https://github.com/guillermomolina/protos/issues/1229) is closed following explicit owner approval of its bounded 25.6 evaluation, documented in [UPSTREAM007-R1 at 148af32874f33d24fd6c6c5a03ce244d863fcf96](https://github.com/guillermomolina/protos-project-docs/blob/148af32874f33d24fd6c6c5a03ce244d863fcf96/docs/project/work/UPSTREAM007/2026-12-05-truffle-25.6-adoption-evaluation.md). Its actionable typed-root-call follow-up [PERF049 #1230](https://github.com/guillermomolina/protos/issues/1230) was integrated by [PR #1319](https://github.com/guillermomolina/protos/pull/1319), with [publication evidence](https://github.com/guillermomolina/protos-project-docs/blob/55585a504bdbfbd6a1cdc77f09b943d297de7e3a/docs/project/evidence/PERF049/PERF049_TYPED_ROOT_CALLS_PUBLICATION_2026_12_06.md).

## Independent ownership and limits

- [PLAT070 #1049](https://github.com/guillermomolina/protos/issues/1049) independently owns direct unwind; its source publication and separate review/ratification requirements remain unchanged.
- [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) independently owns current runtime-wide Context and executable-code sharing investigation and convergence. This closure neither approves SHARED nor its implementation.
- No new adoption, code, specification, dependency, version, benchmark or test result is claimed. The complete historical per-facility 25.5 inventory after I115 was not independently recovered or rerun for this reconciliation; UPSTREAM007's narrower 25.6 inventory is not proof of every PLAT069 acceptance item. Do not mark the original research checklist verified or infer rejection/approval of individual APIs.
- The closure basis is the owner's explicit completion direction and the verified evolution of the project's baseline and separate work ownership. The historical pause record remains unchanged.

This is non-normative coordination evidence. No new semantic or durable architecture decision is ratified.
