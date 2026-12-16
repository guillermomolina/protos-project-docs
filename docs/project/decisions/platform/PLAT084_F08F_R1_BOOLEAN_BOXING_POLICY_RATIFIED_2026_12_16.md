# PLAT084-F08F-R1 — Retain existing boolean boxing elimination policy

**RATIFIED — 2026-12-16.** The project owner explicitly stated “ok ratifico **PLAT084-F08F-R1**” in the active interaction and authorized bounded publication in this repository. This closes Phase 8F research, not [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) or any implementation gate. [Revision-bound evidence](../../evidence/PLAT084/2026-12-16-f08f/boolean-boxing-policy.md).

## Selected disposition

Retain `boxingEliminationTypes = {long.class, double.class}` in the existing Bytecode DSL root, as established by I115. Retain primitive Java boolean specializations and canonical guest Boolean semantics. Do not enable global boolean boxing elimination, replace the current `LocalAccessor.getObject()` consumption with `getBoolean()`, bypass LocalAccessor with direct frame access, install parallel boolean storage, or encode guest booleans as longs. No production modification, implementation Issue, version change, changelog, or product publication is authorized by this decision.

The observed reference representation is a standard Truffle API consequence, not evidence of per-comparison Boolean allocation. The tested baseline is stable on the I115 bubble-sort workload; the two pinned Bytecode DSL reference languages exclude boolean from global boxing elimination. Typed Ruby frame access is not equivalent to changing the DSL's global policy. See the evidence record for exact revisions and limits. Retention is the smallest justified choice; a future bounded reconsideration requires a demonstrated problem, verified equivalent Truffle-language method, annotation and behavior, and owner approval of any changed architecture. The existing decision is not a claim that every boolean path is optimal.

## GITHUB021 invariant and delta review

- Preserve [PLAT084-C shared executable ownership](PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md), [hybrid LOCAL/CELL/NAME storage and selective materialization](PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md), and PLAT083-C+ obligations. No new ownership, caller, Task, continuation, capture or frame layout policy.
- Preserve I115 internal specialized hot paths, one standard Bytecode DSL execution backend, no legacy fallback or bypass, Protos-first/minimum Java, guest long/double/boolean, strict guest control semantics, Context/Actor/P isolation, slot mutation, suspension, return and cancellation behavior. Actors remain threads. No production issue identifiers or other-language references in production comments. KISS and pay as you grow.
- No observable semantic or normative delta, no reopened invariant, no new infrastructure. DECISION_INVARIANT_CONSISTENCY=PASS for this retention disposition; DECISION_APPROVAL_PROVENANCE=PASS for the exact owner approval above.

## Coordination

Phase 8F is a bounded sub-slice of Phase 8, not a separate formal Issue. F08F experimental variant and A/B validation do not proceed. Phases 2 and 4 retain their independent scopes; other Phase 8 obligations and final Phase 10 integration gates remain unchanged. [BUG058 #1543](https://github.com/guillermomolina/protos/issues/1543) remains independent and unresolved; the selected bubble-sort evidence does not certify the strict SYNC corpus or waive either strict audit mode. No dependency edge, scheduling priority, assignment or milestone change is inferred. No Native, integrated-suite or CI acceptance is claimed for F08F.
