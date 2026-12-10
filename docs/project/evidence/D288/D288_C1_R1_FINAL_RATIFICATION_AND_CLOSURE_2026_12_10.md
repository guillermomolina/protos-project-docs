# D288-C1-R1 — Final residual ratification and publication evidence

Date: 2026-12-10. Non-normative project record. The normative contract remains in the Protos specification.

## Authority and approval

- [D288 #1396](https://github.com/guillermomolina/protos/issues/1396) is the decision owner.
- [I203 #1435](https://github.com/guillermomolina/protos/issues/1435) owns implementation and normative reconciliation.
- [C1 selection, 2026-12-09](https://github.com/guillermomolina/protos-project-docs/blob/e7665bb98286eb8352a9d92ca52512278ebc8a1b/docs/project/decisions/language/D288_C1_EXPLICIT_OBSERVABLES_SELECTED_2026_12_09.md): owner explicitly approved D288-C1.
- [Exact residual C1-R1 proposal](https://github.com/guillermomolina/protos/issues/1396#issuecomment-7582219477) and [approval on 2026-12-10](https://github.com/guillermomolina/protos/issues/1396#issuecomment-7582706788): owner stated “ok apruebo D288-C1-R1”.
- [Durable residual approval and review](https://github.com/guillermomolina/protos-project-docs/blob/de8ea6602f60aeabf4eb866805f0d73b9ad0bdc9/docs/project/evidence/D288/D288_C1_R1_RESIDUAL_APPROVAL_AND_REVIEW_2026_12_10.md).

C1 remains in force with the explicitly approved R1 confirmations. The owner did not approve any additional behavior. The historical sequencing deviation (functional I203 integration before final residual ratification) is preserved in the earlier records; this ratification does not retroactively erase it.

## Product publication

| Publication | Exact revision / evidence |
| --- | --- |
| Functional I203 | [PR #1450](https://github.com/guillermomolina/protos/pull/1450), merge `dbdb0c39d520a867c7404cdffee909933b34ccef` |
| Functional publication evidence | [I203 evidence](https://github.com/guillermomolina/protos-project-docs/blob/fcc77dd84451a1bb6450b99948c24d71a77716e6/docs/project/evidence/I203/I203_OBSERVABLES_PUBLICATION_2026_12_09.md) |
| Editorial reconciliation | [PR #1459](https://github.com/guillermomolina/protos/pull/1459), merged 2026-12-10 11:01:26 UTC |
| Reconciliation candidate | `dee848857fa3d8b1280f8f88f604c35b34f9d73b` |
| PROTOS_REVISION | `4617718b1758aa02b80eb490252598a1702bf9d5` |
| PR base | `d41399fc898b8c35c39624a5f9ebcbbd580784b6` |

The accepted patch has exactly three files, 32 insertions and 24 deletions:

- [OBSERVABLES.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/OBSERVABLES.md): correct receiver-local representation, per-source admission/duplicate-check order, complete retained source-state Array before grouped insertion, and ordinary cleanup precedence.
- [Observables.protos](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/protos/lib/observable/internal/Observables.protos): opening comment only. Non-comment source lines are identical to the functional merge.
- [Observable guide](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/docs/guide/library/observable.md): ordinary method override terminology and no exact declared calculation arity requirement.

All three blobs were read back at the merge revision and matched current main. The public module blob is unchanged since functional publication. The language specification navigation still points to OBSERVABLES as the normative owner. No production Java, Core, Truffle, Prelude, executable library, test, version, or changelog changes occur in this editorial patch. Existing tutorials and examples remain applicable.

## Invariant and delta consistency

The original ten C1 clauses and R1 confirmations were compared against the published normative owner and implementation. The full Observable owner and implementation were read. For the residual cross-owner review, the complete section inventories of the ten governing documents were obtained at the exact reconciliation revision, screened by section, and directly governing normative clauses were inspected, including segmented reads of parameter binding, Map iteration, Actor turns and unwind/cleanup. Each governing document's blob was compared to the functional I203 merge and was identical. This is a whole-document section-coverage review of the residual decision, not a fresh line-by-line audit of unrelated domains such as numeric arithmetic, network provisioning, or distributed placement.

| C1 invariant | Governing authority and finding |
| --- | --- |
| 1. Optional ordinary library; no ambient facility | MODULES; OBJECT_MODEL; CALLABLES; WIDGETS. Ordinary module and construction, no automatic UI binding or interception, no Core changes. |
| 2. Exact values and independent receiver-local state | OBJECT_MODEL §§3, 23–24 and reflection; CALLABLES construction. No copying or implicit Future observation. |
| 3. Identity comparison | VALUES_AND_COLLECTIONS §21, numeric/string identity and signed zero. Primitive semantic identity, not customizable equality. |
| 4. Independent subscriptions and lifetime | VALUES_AND_COLLECTIONS IdentityMap identity-key semantics and removal. Fresh handles, idempotent removal, retained references released. |
| 5. Synchronous ordered post-commit emission | VALUES_AND_COLLECTIONS Map iteration and IdentityMap snapshot; CALLABLES exact argument passing. Membership checked before invoking each callback. |
| 6. Per-source guard and ordinary suspension | ACTORS §5; FUTURES_AND_TASKS §§23, 29 and task/host/foreign boundaries. No new suspension permission or Task. Guard persists across ordinary suspension. |
| 7. Fail-fast and ordinary unwind | ERRORS; EXECUTION_AND_CONTROL ensure and cancellation-safe cleanup; CALLABLES return homes. Normal cleanup preserves pending transfer; existing precedence and forced-termination limits remain. |
| 8. On-demand computation | CALLABLES binding/spread; VALUES_AND_COLLECTIONS Array recognition/copy/iteration. Fixed ordered shallow references, non-suspending capture, ordinary callback binding and no cache. |
| 9. Grouped invalidation | IdentityMap and ensure. Complete retained source-state list precedes insertion; removal skips absent associations, no result-change guarantee or reliable delivery. |
| 10. Isolation and no implicit propagation | ACTORS §16 and graph closure; PARALLEL_EXECUTION §§71.2–71.4, 71.14; WIDGETS §7.6. No transfer exception, shared mutable state or automatic binding. |

R1 preserves ordinary shallow freeze/close; mutable contained state remains writable. Source admission uses ordinary overridable reflection and requires initialized own library state, not inherited state or a privileged recognizer. The capture path reads the retained intact states, not public source methods. Reflective interference with private records is outside the supported protocol. Existing taskless entry and foreign suspension restrictions are not altered by the library. Nothing in R1 creates a new semantic category or bypasses existing language rules.

The original C1 invariants remain preserved. The residual choices were explicitly presented and approved; the editorial patch adds no materially new choice. No further implementation or separate issue is warranted within the approved scope.

DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS

## Validation and accepted integration

- Maintainer reported PASS for `git diff --check`, `make test-protos-lib LIB=observable`, and `make check-all` before the editorial publication. The earlier failed invocation using an environment variable was a command-selection error before tests ran; the corrected invocation passed. The new exact focal count was not separately supplied.
- Functional publication's prior validation evidence remains unchanged (84/84 Observable cases, 3/3 Actor cases and the other recorded gates).
- [CI run 48528927358](https://github.com/guillermomolina/protos/actions/runs/48528927358) was fetched for the exact editorial PR head. All 20 returned jobs completed successfully, including compilerability, native image, Java serial/parallel, foreign conformance, core and library plans/suites, and [required protos-pr-exhaustive job 149098090864](https://github.com/guillermomolina/protos/actions/runs/48528927358/job/149098090864).
- PR #1459 was confirmed merged into main; its complete patch matches the approved editorial changes.

No agent-executed build or test is claimed. The maintainer's local report and the remote CI are distinct evidence sources.

## Closure disposition

D288-C1-R1 is the final selected and reconciled contract of this design. I203 remains completed; its editorial follow-up is integrated. Preserve the earlier selection, implementation and residual records as historical snapshots. No new issue, additional approval or review status is necessary. The coordinating agent must read back this exact project-record revision, link it from both issues and establish the live closure gates before marking D288 completed.

DURABLE_RECORD_DECISION=REQUIRED
CLOSURE_EVIDENCE_IDENTIFIED=PASS
