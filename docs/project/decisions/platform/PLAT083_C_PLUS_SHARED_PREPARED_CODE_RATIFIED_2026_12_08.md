# PLAT083-C+ — Compatible shared prepared executable ownership

Status: explicitly approved and ratified, 2026-12-08, for the C+ ownership refinement. Non-normative platform architecture; not I190 product publication.

## Authority and approved delta

The project owner explicitly stated “Apruebo PLAT083-C+” in the active interaction on 2026-12-08, immediately following the recommendation to approve the demonstrated sharing architecture while retaining residual performance investigations and separate merge gates.

- [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241), [I190 #1249](https://github.com/guillermomolina/protos/issues/1249).
- [B ratification](PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md), [C selection](../../evidence/PLAT083/2026-12-04-c-owner-selection-and-baseline-custody.md), [C-R1 owner approval](../../evidence/PLAT083/2026-12-05-c-r1-owner-approval-and-reconstruction-contract.md).
- [PLAT084-C ratification](PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md) already explicitly superseded mandatory Context-local physical executable ownership in PLAT001 and C-R1 item 4. This C+ approval applies that approved policy to I190 prepared frontend/Core code; it does not reopen other C-R1 requirements.
- Candidate [e220c9b755d7705a939e88e87cf5dcb901c9e9be](https://github.com/guillermomolina/protos/commit/e220c9b755d7705a939e88e87cf5dcb901c9e9be), published prerequisite [dee986a1ab492a864aef7fa5c55f5e6bf5927b4e](https://github.com/guillermomolina/protos/commit/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e). [Revision-bound evidence](../../evidence/PLAT083/2026-12-08-c-plus-shared-prepared-code-acceptance.md).

## Exact selected architecture

1. Reuse PLAT084's existing Truffle ContextPolicy.SHARED and language-owned executable caches. Admission precedes access to the prepared-code cache; bind source identity/characters and payload/projection digests. Share admitted inert code and restored physical Bytecode DSL groups/CallTargets only within a compatible language instance and sharing layer. Distinct Engines or incompatible layers must not share physical targets.
2. Keep the existing generated serializer/deserializer, deterministic group/member identity, phase-correct Object preparation, root metadata restoration, selected callback dependency ordering, pending cell/freeze discipline, private artifact integrity and build staging from C/C-R1. No general heap serializer, duplicate backend, Java recognizer fallback or forced Engine sharing.
3. Keep each requesting Context and its private compiler Context/frontend independently owned, with distinct guest object/module state, captures, return homes, mutable storage, permissions, cancellation and resources. Shared code must not retain an owner's guest identity/authority. Continue to pass only inert Surface data/diagnostics across the private compiler boundary. Closing one Context does not close another. P semantics and destination isolation remain unchanged; compatible physical code can be reused under the PLAT084 contract.
4. Preserve one Protos lexical/syntactic authority for production execution and tooling, existing Java canonicalizer and Truffle Bytecode DSL backend, I115 optimized internal hot paths, guest long/double/boolean and minimum Java. No new normative semantics or public artifact format. Existing per-production-Java method/annotation/behavior precedent rule remains binding; refer to the release-aligned PLAT084 and C-R1 prior-art records rather than treating this approval as a new implementation license.

## Invariant and evidence review

Only the physical executable ownership restriction of C-R1 item 4 is replaced, as already explicitly authorized in PLAT084-C and now approved specifically for C+. No other B/C/C-R1 invariant is waived. The smallest sufficient architecture uses existing shared language caches instead of retaining a global compiler Context, sharing guest instances or building new runtime infrastructure. Deferral would preserve repeated executable reconstruction and warmup. The strongest remaining counterargument is cost of self-hosted parsing and compiler failures; neither establishes a failure of physical ownership/isolation in the tested scenarios.

Owner-run direct identity probe: 70/70 prepared map entries, 502 restored groups, 1606/1606 targets reused, zero new targets for compatible Context, no cross-Engine identity, AST parity and isolation/concurrency/close PASS. Lifecycle warm shared parse 132.052 ms vs retained 133.020 ms in final round. Native strict analysis and focal smoke PASS. Historical phase Protos 1460 to 328 s; comparative caveats and JFR failure evidence are in the linked evidence record.

DECISION_APPROVAL_PROVENANCE=PASS for exact C+; DECISION_INVARIANT_CONSISTENCY=PASS for its bounded ownership delta. This ratification does not certify unresolved C-R1 implementation-wide evidence, the absence of all legacy frontend paths, full native regression or exact-candidate exhaustive PR CI. The permanent allOwnersFrozen() compilation failures and residual frontend cost are not C+ design blockers; keep them visible as independent optimization concerns. No additional candidate selection or repeated diagnostics required for C+. I190 remains subject to its own acceptance and integration process. No new issue/slice or release authorized.
