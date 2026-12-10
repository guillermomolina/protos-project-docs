# D288-C1-R1 — Residual approval and consistency review

Date: 2026-12-10. Non-normative decision evidence; not the final closure record.

## Authority and provenance

- Operational owner: [D288 #1396](https://github.com/guillermomolina/protos/issues/1396).
- Original [D288-C1 selection](../../decisions/language/D288_C1_EXPLICIT_OBSERVABLES_SELECTED_2026_12_09.md), recorded at project-record revision `e7665bb98286eb8352a9d92ca52512278ebc8a1b`.
- Exact [residual candidate](https://github.com/guillermomolina/protos/issues/1396#issuecomment-7582219477).
- The owner explicitly stated “ok apruebo D288-C1-R1” on 2026-12-10 in the active interaction; [approval provenance](https://github.com/guillermomolina/protos/issues/1396#issuecomment-7582706788).
- DECISION_APPROVAL_PROVENANCE=PASS for C1 and R1. R1 confirms the residual choices of the published C1 implementation; it does not replace the original selected contract or retroactively make the original implementation sequencing compliant.

## Exact approved residual contract

1. Preserve ordinary shallow exterior freeze and close. An initialized Observable or subscription's contained state remains mutable; public set, subscribe and unsubscribe, and emission-guard cleanup, continue to work under the ordinary object model. No deep freeze, hidden state, or special transfer rule. Reflective tampering with internal records remains outside the supported protocol.
2. Preserve ordinary overridable reflective source admission, not a privileged recognizer. Computed retains intact admitted library-owned source states and captures exact stored values without invoking the source's overridden value method or sending reflection messages to the admitted source during capture.
3. Preserve all remaining C1 semantics: synchronous identity-based registration-order fail-fast notification, independent subscription identity, source-local guard across ordinary suspension, exact control transfer and ordinary ensure, fixed explicit source list, evaluation on demand, grouped invalidation without automatic evaluation, and existing Actor/P transfer rules.
4. Editorial reconciliation stays within I203: no executable behavior change, production Java, Core/Truffle/Prelude change, or new issue.

## Revision-bound review

PROTOS_REVISION=`dbdb0c39d520a867c7404cdffee909933b34ccef` ([I203 merge #1450](https://github.com/guillermomolina/protos/pull/1450)).

The current main blobs of the Observable specification, implementation and all ten referenced governing documents checked below matched the blobs at that exact product revision. The Observable specification and implementation were read in full, the directly applicable normative sections and relevant conformance cases were inspected, and the ten selected C1 clauses were compared with the residual candidate.

| Authority / invariant | Residual consistency finding |
| --- | --- |
| [OBJECT_MODEL §§3, 23–24 and reflection](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/OBJECT_MODEL.md) | Local writes and shallow structural state preserved; contained state is not frozen by exterior freeze. Reflection is ordinary, not a security boundary. |
| [CALLABLES](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/CALLABLES.md), [ERRORS](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/ERRORS.md) | Exact Closure identity and receiver binding; ordinary invocation; semantic Closure-only admission using Error.handle. No required exact callback arity. |
| [VALUES_AND_COLLECTIONS](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/VALUES_AND_COLLECTIONS.md) | Primitive identity, shallow Array copy, identity-key registration order and snapshot; active membership checked before callback. |
| [EXECUTION_AND_CONTROL](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/EXECUTION_AND_CONTROL.md), [FUTURES_AND_TASKS](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/concurrency/FUTURES_AND_TASKS.md) | Suspension is not scope exit; source-local guard and ordinary unwind/cleanup. Existing cleanup failure precedence remains authoritative. No new task or implicit await. |
| [MODULES](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/MODULES.md) | Ordinary Actor-local module; no shared mutable registry or new authority. |
| [ACTORS](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/concurrency/ACTORS.md), [PARALLEL_EXECUTION](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/concurrency/PARALLEL_EXECUTION.md) | Complete graph transfer and Closure rejection/projection remain unchanged; no implicit propagation or shared mutable graph. |
| [WIDGETS](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/ui/WIDGETS.md) | Independent explicit presentation; no automatic binding requirement. |

No conflicting C1 invariant was identified in the bounded review. The only residual public choices are the explicitly approved confirmations above. The original exhaustive whole-document coverage requirement for referenced large normative owners has not yet been certified. Do not treat this bounded result as the final formal ratification or as a claim of exhaustive consistency.

## Editorial follow-up inside I203

- `spec/semantics/OBSERVABLES.md` §2 and the opening comment in `protos/lib/observable/internal/Observables.protos`: distinguish receiver-local state from the erroneous universal one-slot claim; Computed uses three own slots.
- §5.1: describe admission and duplicate identity checking in declaration order per source, as implemented; keep malformed reflective behavior outside the supported domain.
- §5.3: describe retaining the complete fixed Array of source states before insertion and skipping absent associations on cleanup.
- `docs/guide/library/observable.md`: clarify ordinary Closure argument binding rather than requiring exact declared arity. No public API change.

Keep I203's functional publication and existing test evidence intact. Reconcile the editorial follow-up in the same work scope, not a new implementation or specification issue. Follow current product publication and validation policy; do not mutate product main directly.

## Existing validation

[I203 publication and validation evidence](../I203/I203_OBSERVABLES_PUBLICATION_2026_12_09.md), exact prior project-record revision `fcc77dd84451a1bb6450b99948c24d71a77716e6`, records 84/84 Observable and 3/3 Actor focal cases, 51/51 validation-impact and 10/10 corpus-plan checks, seven tutorial/example checks, make check-all PASS and [FULL PR CI 48332699988](https://github.com/guillermomolina/protos/actions/runs/48332699988) PASS for the accepted I203 candidate. No new build, test or validation execution is claimed here.

D288 stays open only for completion of the remaining normative coverage and editorial/publication/closure gates. No repeat approval of unchanged C1-R1 is required. This record supplies durable approval and bounded residual-review evidence, not final closure evidence.
