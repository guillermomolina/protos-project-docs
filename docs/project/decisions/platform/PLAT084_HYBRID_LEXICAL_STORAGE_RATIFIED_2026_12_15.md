# PLAT084 — Hybrid lexical storage and selective materialization

**Ratified 2026-12-15 — architecture selection only.** [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) remains open. Owner approval in the active interaction: “ok acepto la propuesta.” This directly follows the Batch 10C twelve-disposition proposal to preserve the I115 hybrid model, reject general frame-only capture, and converge selectively with GraalPy. The owner also explicitly authorized this bounded project-record commit/push. No specific Java change, normative change or implementation acceptance follows from that approval.

## Authority and invariant consistency (GITHUB021)

This is a non-normative physical implementation choice. The canonical semantics remain CALLABLES, EXECUTION_AND_CONTROL, OBJECT_MODEL, PARALLEL_EXECUTION and FUTURES_AND_TASKS at the inspected [Protos baseline aea61567](https://github.com/guillermomolina/protos/tree/aea615670e90a4367202c060276f34240d24eeee/spec). Preserve genuine lexical Context capture by reference, one Context identity per semantic activation, dynamic insertion/removal/recreation and shadowing, selected-write destination before RHS evaluation, guest null distinct from absence, OPEN/CLOSED/FROZEN rules, receiver fallback, module/private/public/prelude authorities, error and control ordering, return-home validity, cancellation and suspension. No normative delta.

[PLAT084-C shared executable ownership](PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md) remains ratified and implemented: compatible language-owned physical code may be shared; independent Context/Actor/P state, capabilities, resources, cancellation, tooling, source identities and separate Engines/incompatible sharing layers remain separate. [PLAT083-C+](PLAT083_C_PLUS_SHARED_PREPARED_CODE_RATIFIED_2026_12_08.md) retains its prepared-code ownership, deterministic bootstrap and cutover obligations. No revision to either approved contract. Preserve I115 hot operations, one Bytecode DSL backend, Protos-first, minimal Java, guest long/double/boolean, no legacy fallback, fabricated frames, duplicate binding authority, private scheduler/dispatch/JIT framework or global disabling of splitting. Actors remain threads; no JSON transport.

**Exact invariant delta:** the Phase 0/1 investigation hypothesis that general declaration-frame capture should replace independent capture cells is rejected; it was never ratified. No previously ratified semantic or ownership invariant is reopened. The approved hybrid policy reinforces I115, not every existing Java implementation detail. DECISION_INVARIANT_CONSISTENCY=PASS for this bounded selection. All new implementation choices must independently meet GITHUB010 and exact upstream equivalence; unsettled semantics require separate owner decision.

## Approved dispositions

1. Preserve LOCAL, CELL and NAME storage classifications.
2. Keep shared reference cells for lexical captures.
3. Do not retain the owner's frame for an ordinary capture when unnecessary.
4. Keep ordinary locals in the standard Bytecode DSL.
5. Materialize only when observation requires it.
6. Evaluate standard BytecodeFrame to simplify observable frame access; this is a feasibility task, not approval of a mechanical replacement.
7. Investigate and reduce redundant argument references using verified GraalPy precedents, only after proving all ABI consumers and observable behavior.
8. Investigate and reduce unnecessary cell-to-owner retention without weakening Context structural rules or identity.
9. Preserve splitting, no private clone/executable registry.
10. Preserve current suspension, ReturnHome, cancellation and unwind guarantees.
11. Preserve P projection isolation without fabricating source/destination frames.
12. Introduce no additional assumption, specialization or infrastructure without verified precedent and demonstrated benefit.

A new assumption per cell/root, broad argument clearing, global block scoping, global boxing-elimination changes, or a new storage backend is **not** authorized. Preserve long/double/boolean as guest representations; Python int is not a guest representation precedent for Protos. No production identifiers named after work items and no other-language references in production comments.

## Rationale and alternatives

[Phase 1 evidence](../../evidence/PLAT084/2026-12-15-phase1/phase1-viability-and-closure.md) records 1019 historical heterogeneous checkpoints, 236 previous regressions, final 90/90 separate processes and 13/13 production focal methods. GraalPy's PFunction/PCell and standard DSL cell operations are direct production precedents. Its observable-frame proxy uses BytecodeFrame and a separate store for additional names. Ruby/JS/FastR declaration-frame techniques are useful comparisons, but not a sufficient reason to override this release-aligned precedent.

| Alternative | Disposition | Justification |
| --- | --- | --- |
| General capture of original materialized frames | Rejected | Tested cross-split profile contamination, wider retention, no demonstrated advantage over selective cells; full dynamic Context/control/P replacement not proven. |
| LOCAL/CELL/NAME hybrid with selective frame publication | Selected | Existing production behavior and direct GraalPy precedent; preserve capture selectivity and ordinary DSL locals. Exact simplifications still require proof. |
| Cell for every binding | Rejected as general model | Unnecessary allocation/indirection for ordinary locals, weak direct precedent as a universal policy. |
| Retain baseline without further convergence | Valid fallback for an individual unproven optimization, not a second runtime path | Avoid speculative code; does not satisfy independently evidenced caller/ABI/retention/strict-gate obligations. |

No equivalent workload performance ranking between these architectures has been demonstrated. Do not infer causality for historical A–E regressions or that all cell operations are optimal. Minimal implementation is the existing hybrid plus independently justified simplifications; defer speculative machinery. Strongest counterargument is that directly captured typed locals may reduce boxing; its benefit is unmeasured and must not compensate for failed isolation or retention guarantees. Existing semantic requirements compose with mutation, nested capture, inline reuse, suspension and P without duplicating authorities; new implementations must reproduce those guarantees. Review shape-driven dynamic lookup, inline callback lifetime, cross-context shared code, instrumentation and retained state at their respective phase gates.

## Revised original plan (numbering preserved)

The original 0–10 plan remains the work breakdown. The Batch 10C table of suggested follow-up lines 2A–2F was a thematic decomposition of storage work, not a replacement of the original Phase 2 Prelude/Phase 3 ABI schedule. Retain the original phase boundaries; revise the objective of Phase 4 and its dependent obligations. Preserve the [Phase 0 D1–D12, N01–N22 and F01–F03 reconciliation](../../evidence/PLAT084/2026-12-15-phase0/divergence-reconciliation.md) as historical definitions.

| Phase | Current objective and boundary |
| --- | --- |
| 0 | Baseline acquired; limitations and strict failure retained. |
| 1 | Research complete; viability/evidence and architecture selection ratified, not implementation acceptance. |
| 2 | Prelude and execution state: one effective authority, avoid unnecessary ancestral activation/caller demand. Original D1/D3/D4/D10 and N10/N11/N13 obligations remain. Next work, subject to normal implementation authorization. |
| 3 | Invocation, ABI and dispatch: stable roles, actual/effective target, common preparation, clone/caller demand and direct/indirect paths. Preserve D2/D7/D8/D9/D11 and N12/N15/N19 obligations; no alternative dispatch. |
| 4 | **Hybrid lexical storage convergence (replaces general frame-only capture).** Keep cells/arrays and native locals; compare existing constant-accessor operations with GraalPy cell operands, allocation/layout and captured-parameter liveness. Reclassify N01/N02 as architectural convergence, not mandatory removal; N03 remains an unproven boxing cost lead; N04/N05/N20/N21/N22 and D6/D12 remain scoped investigation as applicable. Preserve selective retention and identity. |
| 5 | Contexts and dynamic resolution: one authority; investigate standard BytecodeFrame, exact owner/coordinates, cell-owner retention, dynamic presence, names and overflow. Preserve N05–N07 and all Context mutation rules; no copied live binding, no requirement to remove cells or all authority machinery. PERF079 coordinates remain independently owned. |
| 6 | Callbacks and structured execution: examine inline activation/detach/reuse (N08/N09/N20/N22); the current final frame field remains after detach, a structural lead only. Seek existing upstream mechanism, preserve real Context identity and cell semantics, no new callback execution architecture. |
| 7 | Caller, non-local return and continuations: original D1/D2/D4/D5/D6/D8/D9/D11/D12, N11/N13/N14/N16/N17/N22 obligations remain. Incorporate actual frame argument array identity, standard continuation lifetime, argument/temporary liveness and control boundaries. Clear only proven dead supplied-argument references, not required headers; no invented cleanup mechanism. |
| 8 | Specialized operations: retain numeric, indexing, matching, boolean and collection work with exact precedents; N18/N20 and F02 remain. PERF080 remains separate and paused. |
| 9 | Remove only proven redundant classes, fields, operations and routes after consumers disappear; no mandatory removal of cells, captured arrays, live authorities or standard continuation infrastructure. Audit shared state and retention (N21). |
| 10 | Integrated correctness, official cold/warm/mature benchmarks, allocations/retention, compiler graphs, JVM/Native, both unchanged strict modes, BCI/PE, full required validation and publication. Preserve all phase gates, no candidate acceptance with unexplained regression. |

F01 is an independent strict-gate obligation already owned by PLAT084 (BUG055 transferred residual scope). Resolve with exact equivalent upstream behavior and rerun both modes on the identical 81-case plan before candidate acceptance; isolate from unrelated changes. No waiver, no changed warning policy. F02/F03 remain as documented. Rebase to current main when authorized and revalidate affected baseline differences; do not cherry-pick the historical A–E branch automatically.

## Coordination and implementation boundaries

Do not create a formal Issue for each phase. PLAT084 is the existing top-level convergence workstream; preserve its Ready status and unset priority. Scope independent consuming implementation work under the formal I family when its deliverable and acceptance are established, not by guessing a new issue or dependency now. PERF080 #1468 stays paused until the existing owner-directed integration condition; PERF079 #1443 remains blocked until its own coordinate/compilation prerequisites; I190/PLAT083-C+ retain their separate obligations. No closure or status release inferred for any of them. F01 remains unresolved. No product commit, version, changelog, CI or release claimed.

Every concrete production Java change requires a verified equivalent method, annotation or behavior in a relevant Truffle language, preferably pinned GraalPy; compare alternatives, prove semantic and ownership behavior, then measure using only the official harness. A positive experimental checkpoint does not approve any concrete production replacement. Use minimal focal checks until final integration. Preserve all Phase 1 sources and logs; the archive identity is recorded in the evidence document, not asserted uploaded.
