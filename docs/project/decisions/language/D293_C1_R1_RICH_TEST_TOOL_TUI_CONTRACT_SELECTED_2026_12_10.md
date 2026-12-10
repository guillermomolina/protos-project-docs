# D293-C1-R1 — Selected rich Test Tool TUI and non-modal composition

**Owner-selected and design-ratified on 2026-12-10; product normative publication and implementation pending.**

Owning issue: [D293 #1440](https://github.com/guillermomolina/protos/issues/1440).
This is a non-normative language decision record because the decision includes
observable Standard Library widget and terminal presentation APIs.

## Exact selection and provenance

The owner stated “apruebo D293-C1” during the direction checkpoint and
“Apruebo D293-C1-R1.” after the exact residual candidate was presented.
The latter expressly authorizes live Issue reconciliation and bounded direct
commit/push to guillermomolina/protos-project-docs, and requires one I-family
implementation issue including normative reconciliation, documentation,
tutorials and examples. This is agent-recorded approval provenance, not an
owner-authored GitHub statement.

The selected contract is exactly clauses 1–8 of the
[immutable residual candidate](https://github.com/guillermomolina/protos-project-docs/blob/7699a77a9c6cf95f47569803cdb34b6993b2f76a/docs/project/evidence/D293/D293_C1_R1_EXACT_RESIDUAL_CANDIDATE_2026_12_10.md)
(blob `ca4ce86798ddead02e98867a4696a4dd34ad0537`), copied verbatim with a final
newline from [the approved Issue comment](https://github.com/guillermomolina/protos/issues/1440#issuecomment-7583259648)
and reread byte-for-byte after publication. The historical proposal's pending
approval wording is superseded by this selection record, not by modifying
the proposal. [C1 direction checkpoint](https://github.com/guillermomolina/protos/issues/1440#issuecomment-7582801790).

PROTOS_REVISION: [d41399fc898b8c35c39624a5f9ebcbbd580784b6](https://github.com/guillermomolina/protos/commit/d41399fc898b8c35c39624a5f9ebcbbd580784b6),
reverified as main on 2026-12-10. No candidate clause changed during selection.

## Selected scope (navigation summary only)

- Extend the existing ordinary semantic widgets by Panel and ProgressBar;
  preserve structural admission of old widgets and ordinary exact callback
  behavior. Presentation-local style and enabled state, rather than mandatory
  new queries on old structural widgets.
- Borrowed non-modal composition through the exact approved terminal API;
  no ownership of Screen, input acquisition, global clear, present or close
  by that composition; caller explicitly coordinates rendering and input.
  Regional addressing does not override the existing wide-grapheme overwrite
  contract. Preserve modal behavior.
- Rich bounded responsive Test Tool dashboard, keyboard controls, live failure
  inspection and exact CaseRef-based selection, one existing runner and the
  existing explicit TUI-only authority boundary.
- Cooperative admission-only Pause/Resume and irreversible graceful Stop,
  with admitted Cases draining normally; one shared pause-only timer in
  addition to the existing presentation timer, no new Task or Actor for
  waiting, and no new Core mechanism. Recover an orphaned temporary pause on
  known presentation failure, never reopen permanent Stop.
- Partial invocation outcome and agreed exit precedence, without fabricated
  Case classifications or results; preserve noninteractive output and
  logical capture attribution. Existing host Ctrl+C cancellation is distinct.
- Bounded reversible Raw evidence and Readable LF view, fixed source-byte
  blocks for both directions of navigation; never interpret captured ANSI or
  terminal control bytes. Keep exact captured Bytes.
- Preserve D176 independent watchdog, Screen ownership and lifecycle,
  Timing semantics, isolation and all Case grants; no automatic terminal
  backend fallback. No mouse, editor, selection/rerun, Package Tool UI,
  WUI/GUI or IDE implementation in this slice.

## Final normative and invariant review

The approved candidate's section 7 records the scoped whole-owner review
and GITHUB021 delta comparison, including exact normative blob identities.
Reverified the current product tree and prior complete reviews at project
record revision `de8ea6602f60aeabf4eb866805f0d73b9ad0bdc9`:
[D290 review](https://github.com/guillermomolina/protos-project-docs/blob/de8ea6602f60aeabf4eb866805f0d73b9ad0bdc9/docs/project/evidence/D290/D290_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_08.md)
and [D292 review](https://github.com/guillermomolina/protos-project-docs/blob/de8ea6602f60aeabf4eb866805f0d73b9ad0bdc9/docs/project/evidence/D292/D292_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_09.md).
Unchanged content is covered by those full reviews and exact blob equality,
not a claim of repeating every line today. Subsequent IO_CORE, PROCESS_IO and
TERMINAL deltas were inspected against the earlier baseline; OBSERVABLES was
read in full. Direct owners and constraints are enumerated in the immutable
candidate. The comparison and scope are documentary, not runtime validation.

| Existing obligation | Selected delta and preservation |
| --- | --- |
| D290 construction, structure, callback | Add two roles and a borrowed composition object; preserve old structural role queries and exact activation, ordinary Errors, non-local return and cancellation. |
| D260–D286 Screen | No new operation, palette, key, width classifier or authority; honor wide-cell overwrite, close and explicit publication. |
| D269 Timing and Core concurrency | Existing one-shot Futures and same-Actor non-suspending admission cutover; bounded shared pause wait; preserve cancellation identity, cleanup and task lifetime. |
| D152/D153/D185 CasePlan and isolation | Same order, identity, runner and fresh Case execution; admission may be temporarily closed or permanently stopped, not redefined. |
| D155 | Existing PASS/FAIL/INFRA classifications; explicit stopped invocation and exit precedence, never invent a result for an unadmitted Case. |
| D174/D176 | Existing lifecycle events only for admitted Cases; independent watchdog and trigger/rearm policy unchanged. |
| D282 and PROCESS_IO | Existing grants unchanged, no extra native aliases, no grant inherited by Cases. |
| D288 | No mandatory subscription or changes to synchronous Observable semantics. |
| D292 | Explicitly selected additions to the read-only UI, temporary admission gate, graceful stop, bounded evidence, style, elapsed display and additional pause-only timer. Plain CLI/list/CI and existing Ctrl+C behavior remain. |

No conflicting owner invariant is silently reopened. Exact candidate deltas
are expressly selected, including no SGR interpretation, byte-block evidence
navigation and the regional wide-glyph limitation.

- DECISION_APPROVAL_PROVENANCE=PASS
- DECISION_INVARIANT_CONSISTENCY=PASS
- RATIFICATION_WHOLE_DOCUMENT_REVIEW=PASS (scoped, including prior verified full reviews)
- EXACT_CANDIDATE_CHANGED=NO
- DESIGN_RATIFICATION=COMPLETE
- PRODUCT_NORMATIVE_PUBLICATION=PENDING
- PRODUCT_IMPLEMENTATION=PENDING

## Implementation boundary

[I206 #1460](https://github.com/guillermomolina/protos/issues/1460) is the
independent, ready I-family follow-up, following the D290/D292 handoff model.
Identifier uniqueness was verified before and after allocation; no native
hierarchy or blocking edge is inferred. It owns all product changes in the
approved clauses, normative
reconciliation, both applicable pending changelog fragments, tests, help,
documentation, tutorials and examples. Do not allocate a separate specification,
library or Tool issue for this work. D293 remains open until the corresponding
product publication and closure evidence, not for additional design review.

No production Java change identified as necessary; if one is later proposed,
exact verifiable equivalent method, annotation and behavior in another Truffle
language (prefer GraalPy) must be established before including that change.
No new Java infrastructure, legacy path or bypass. Respect guest
long/double/boolean and production naming/comment constraints.
No new substantive design choice is authorized by implementation convenience.

The current ratification does not modify Protos product files, versions,
specifications or changelogs. No build, test, PTY, benchmark, local
git diff --check or CI run was executed. Connector publication uses exact
content readback and whitespace checks; local git validation is not claimed.
GitHub Project routing requires separate verification.
