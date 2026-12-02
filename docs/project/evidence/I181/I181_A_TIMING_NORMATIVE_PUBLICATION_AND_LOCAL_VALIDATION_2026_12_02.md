# I181-A / D269-F2 and F2.1-B — Timing normative publication and local validation

Date: 2026-12-02. Non-normative implementation and validation evidence; the product specification is authoritative.

## Revision and approval

- PROTOS_REVISION: [94f4ef7dfef29445c1023bb4806e8af8410beef0](https://github.com/guillermomolina/protos/commit/94f4ef7dfef29445c1023bb4806e8af8410beef0), published on main; parent comparison against [5a014d12](https://github.com/guillermomolina/protos/commit/5a014d12bc53afcf3801fff81708ab7b5c477c22).
- Implementation version: 0.4.262-SNAPSHOT; global specification revision: 0.1.522. Both verified against the published product metadata.
- [D269 #1197](https://github.com/guillermomolina/protos/issues/1197) owns the design; [I181 #1200](https://github.com/guillermomolina/protos/issues/1200) owns the consolidated implementation.
- [F2 selection](../../decisions/language/D269_F2_EXPLICIT_MONOTONIC_TIMING_AND_DEADLINE_OBSERVATION_SELECTED_2026_11_26.md), [F2 approval evidence](../D269/D269_F2_GITHUB010_GITHUB021_OWNER_APPROVAL_2026_11_26.md), [F2.1-B approval evidence](../D269/D269_F2_1_B_ACTOR_TERMINATION_AND_OWNER_APPROVAL_2026_11_27.md).
- The owner authorized combined normative and implementation publication on 2026-11-28, superseding the earlier separate-publication instruction. No new approval inferred.

## Published contract and implementation

[Timing normative owner](https://github.com/guillermomolina/protos/blob/94f4ef7dfef29445c1023bb4806e8af8410beef0/spec/io/TIMING.md), [specification changelog](https://github.com/guillermomolina/protos/blob/94f4ef7dfef29445c1023bb4806e8af8410beef0/spec/PROTOS_SPEC_CHANGELOG.md), [implementation changelog](https://github.com/guillermomolina/protos/blob/94f4ef7dfef29445c1023bb4806e8af8410beef0/CHANGELOG.md).

Independent default-denied Timing authority; exact nonnegative nondecreasing Integer coordinates, absolute one-shot timers, non-owning deadline observation, equality favors expiry, original source terminal frontier rather than callback delivery, exact mirrored value/Error identity. Ordinary cancellation before selection requires a valid reading; failed reading yields IOError. Host retirement has one retained coordinate, using the last established coordinate if the final sample fails. Pending Timing Futures cancel at Actor termination even if internally selected but unpublished; terminal Futures and observed sources remain unchanged. Explicit same-Process spawn-only provisioning, no ordinary messaging/P transfer or ambient authority. No generic Future race, implicit producer cancellation, transport abort or hard real-time guarantee.

Three new production Java classes, source-backed public protocol and validation in Protos, existing Future and Actor machinery, lazy host scheduler, finite implementation-defined registration capacity including installation and withdrawal custody. Ordinary Future transitions do not unconditionally sample time or allocate a publication carrier. Timing-specific cancellation and post-selection methods have TruffleBoundary annotations; the capability class is physically under runtime/io/timing to preserve the directory limit. The earlier review identified an exact setRemoveOnCancelPolicy precedent in Graal Compiler/Native Image rather than a verified Truffle language; GraalPy asyncio and GraalJS waiter removal provide functional analogues. Do not claim exact language-level equivalence for that policy. Source-backed operation and host-boundary precedents remain in the earlier D269 evidence.

## Validation provenance

Maintainer-supplied pre-finalization Maven transcripts (2026-12-02):
- Core bootstrap: 11/11, no failures/errors/skips; production and test compilation passed (555 and 797 source files).
- Timing lifecycle 14, observation 20, timer 18, transfer 7: 59/59 passed, no failures/errors/skips.
- CLI, embedding, service, architecture, packaged Core and workspace isolation: 39/39 passed, no failures/errors/skips.
- Total focal/integration: 109/109. These counts precede the final TruffleBoundary and physical-file-location adjustments; they are not a separate post-commit rerun.
- Initial Native runtime analysis failed with 119 blocklist and four neverPartOfCompilation violations. Two localized Timing boundaries removed the reported violations. The subsequent directory-limit failure was repaired by moving the capability source to its dedicated subdirectory without changing the Java package.
- Maintainer then reported all remaining gates green (Java smoke, full Protos Core conformance, Native executable validation) and clean diff; reiterated all local tests pass and clean diff after publication. No exact final per-gate counts or final raw Native transcript supplied in this exchange.
- Final version/changelog metadata was added after substantive validation. No post-version test rerun claimed. Full exhaustive Java CI results, installed release archive/installer evidence, numerical unused-Timing/Future overhead or cancellation-storm/concurrent-Actor benchmark measurements are not independently established. Structural no-unconditional-sample and finite-capacity regression evidence is not a quantitative benchmark.

## Disposition

Implementation and normative publication verified at the exact product revision. The selected F2/F2.1-B invariants above are reconciled in the published primary owner; the earlier whole-document audit caveat is not silently converted into a certified exhaustive audit. This record supplies publication and local acceptance evidence, not proof of every original acceptance checkbox. Native Project routing/dependency verification is unavailable through the current connector. Preserve the remaining acceptance qualifications rather than infer a benchmark result, distribution release, CI success or separate approval.

## Owner-directed closure — 2026-12-02

The maintainer explicitly directed closure of both D269 and I181 after confirming clean diff and all local tests green. The owner accepts the published implementation and normative contract at PROTOS_REVISION=94f4ef7dfef29445c1023bb4806e8af8410beef0 on that validation basis; additional quantitative performance measurements or installed-release archive evidence are not required as closure gates for this work. Historical acceptance wording and validation provenance above remain visible. No new measurements, CI result, or installed-archive execution are claimed. This supersedes the earlier Review disposition. The D269 decision record contains the revision-bound invariant reconciliation. Native Project routing/dependency verification remains unavailable through the connector; no priority or hierarchy is inferred.
