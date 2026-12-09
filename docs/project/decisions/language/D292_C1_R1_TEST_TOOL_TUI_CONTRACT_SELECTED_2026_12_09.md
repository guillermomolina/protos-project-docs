# D292-C1-R1 — Selected minimal Test Tool TUI and Screen redraw contract

**Owner-selected and design-ratified on 2026-12-09; normative product publication and implementation pending.**

Owning issue: [D292 #1428](https://github.com/guillermomolina/protos/issues/1428).
This non-normative decision record belongs in the language decision role because
the selected TUI contract includes an observable Standard Library Screen API
extension. It is not itself the normative Screen specification.

## Exact selection and approval provenance

The project owner explicitly stated "apruebo D292-C1-R1" in the active
decision interaction on 2026-12-09 after presentation of the exact residual
candidate and separately authorized issue reconciliation and direct commit/push
in guillermomolina/protos-project-docs. This is agent-recorded provenance, not
an owner-authored GitHub comment.

The selected contract is the eight numbered clauses under "Exact residual
candidate" in the immutable [D292-C1-R1 residual decision packet](https://github.com/guillermomolina/protos-project-docs/blob/2af2ec2006049f70fb304c644502ef90f3aafbcf/docs/project/evidence/D292/D292_C1_RESIDUAL_DECISION_PACKET_2026_12_09.md),
revision `2af2ec2006049f70fb304c644502ef90f3aafbcf`, blob
`3ad9463708c79db1dc4becdd3549d5fddc94dbb4`. No clause is silently extended or
replaced by this record. The original C1 direction and its approval are retained
in [historical C1 evidence](https://github.com/guillermomolina/protos-project-docs/blob/e52c1d48445e0dcfc6c580250e50b54c021ee9d5/docs/project/evidence/D292/D292_C1_DIRECTION_APPROVAL_AND_RESIDUAL_RESEARCH_2026_12_09.md).

`DECISION_APPROVAL_PROVENANCE=PASS` for exact C1-R1. A historical proposal's
pending-approval label is superseded by this selection record, not by rewriting
the historical proposal.

## Selected scope (navigation summary only)

- Explicit optional read-only TUI for the existing Test Tool, Native and JVM as
  specified in the selected packet. Existing selection and noninteractive
  output remain unchanged. Reject incompatible list mode before acquisition.
- Preserve the authoritative CasePlan, CaseRef, logical runner, lifecycle and
  completion hooks, bounded jobs, Case-private captured output and classification.
- Reuse the current RootTask path, one cooperative presentation child Task,
  the existing Timing facility and existing Screen. No additional Actor,
  scheduler, callback mechanism, public reporting protocol or widget framework.
- TUI-only native authority and Timing belong to the Tool. Reuse an independent
  existing unprivileged Case RuntimeHost and a shared Case Engine; preserve
  existing discovery and snapshot boundaries, and all Case grants.
- Keep the independent D176 stderr watchdog, including bounded diagnostics and
  unchanged trigger/episode policy. Explicitly tolerate temporary shared-terminal
  disturbance; recover on a later complete publication, not through a guest
  dependency or host renderer. No guarantee of immediate restoration when no
  subsequent frame is published.
- Add the selected optional Boolean `Screen.present(forceRedraw: false)`.
  Default presentation, pending image, ownership, lifecycle and render error
  semantics are retained; true requests complete physical publication.
- Bounded dirty/resize-driven refresh, keyboard-only post-run inspection on
  unsuccessful runs, all-success automatic close, safe escaped available
  evidence, existing captured-output policy and deterministic ordinary cleanup.
- Explicit TUI-only presentation error precedence, independent of Case
  classification; no fallback, manufactured Case failure, retry or cancellation
  semantics. Product exit code 3 retains precedence over a known presentation
  failure. Unexpected runtime failures retain existing handling.

## Final normative review and ratification

The [final normative review and ratification evidence](../../evidence/D292/D292_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_09.md) completes the previously outstanding scoped whole-document and invariant review at product baseline [f706f6b9725f87493138831e60461f1d77c61202](https://github.com/guillermomolina/protos/commit/f706f6b9725f87493138831e60461f1d77c61202). The exact R1 candidate is unchanged; the existing owner approval is sufficient. The [earlier approval and invariant/delta evidence](../../evidence/D292/D292_C1_R1_EXACT_OWNER_APPROVAL_AND_INVARIANT_REVIEW_2026_12_09.md) remains historical.

- DECISION_APPROVAL_PROVENANCE=PASS
- DECISION_INVARIANT_CONSISTENCY=PASS
- RATIFICATION_WHOLE_DOCUMENT_REVIEW=PASS
- DESIGN_RATIFICATION=COMPLETE
- PRODUCT_NORMATIVE_PUBLICATION=PENDING
- PRODUCT_IMPLEMENTATION=PENDING

## Implementation handoff

The owner directed that one I-family issue own implementation and normative reconciliation together, including specification, documentation, tutorials, examples, tests and pending changelog fragments. No separate normative issue. [I202 #1430](https://github.com/guillermomolina/protos/issues/1430) is the independent, ready implementation follow-up. Identifier uniqueness was checked before allocation and verified again afterward. No separate normative or library issue or inferred native hierarchy. Exact per-change production Java precedent verification remains a prerequisite to those changes, not a pending design decision. D292 remains open until the product reconciliation is merged and closure evidence verified.

No product source, specification, changelog, version or implementation was changed by selection or ratification. No runtime tests, benchmarks, local git diff --check or PTY checks were executed. INC001 remains independent and exploratory.
