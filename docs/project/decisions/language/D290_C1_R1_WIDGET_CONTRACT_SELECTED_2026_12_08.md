# D290-C1-R1 — Selected initial semantic widget and terminal contract

**Owner-selected on 2026-12-08. Outstanding exhaustive normative review,
formal ratification, product specification and implementation pending.**

This is a non-normative selection record, owned by
[D290 #1399](https://github.com/guillermomolina/protos/issues/1399).
The project owner explicitly stated “apruebo D290-C1-R1.” after the exact
residual contract was presented, and separately authorized Issue updates and
commit/push of this bounded project-documentation change.

## Exact selection

The authoritative evidence of the presented candidate is the immutable
[complete C1-R1 proposal](https://github.com/guillermomolina/protos-project-docs/blob/e5bc15ebf005ccf4d8ccd3ad34e4a3d2002de05e/docs/project/work/D290/D290_C1_R1_CONTRACT_COMPLETION_PROPOSAL_2026_12_08.md)
at project-record revision `e5bc15ebf005ccf4d8ccd3ad34e4a3d2002de05e`,
blob `fd10c1e4d4a5316546a4fb66db127ae22b0c9482`.
Sections 1–5 of that document are selected **without alteration**. Section 6
records the review coverage and outstanding gate at presentation time.
Its historical pending-approval status is superseded by this selection record,
not by rewriting the presented candidate.

[Original C1 selection](D290_C1_MINIMAL_WIDGET_LIBRARY_SELECTED_2026_12_08.md)
remains historical evidence of the architectural choice. C1-R1 resolves
its residual contract questions within the same bounded hybrid. Where the
original C1 summary differs from the exact selected R1, use R1; in particular
callbacks are ordinarily invokable values, typically Closures, and no new
Closure recognition or arity-checking mechanism is introduced.

Product revision rechecked:
[4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
[Approval provenance and invariant/delta review](../../evidence/D290/D290_C1_R1_EXACT_OWNER_APPROVAL_AND_INVARIANT_REVIEW_2026_12_08.md).

## Selected scope at a glance

- Two Standard Library MODULEs: `std:ui` and `std:ui/terminal`; seven
  ordinary widget prototypes, ordinary role() and role-specific protocols,
  no required shared Widget superclass or registry.
- Receiver-local initialized state, shallow frozen child/weight snapshots,
  independent visual containment and immutable delegation, structural
  identity checks, explicit updates, ordinary invocation and Error semantics.
- Exact callback storage and invocation without accidental rebinding;
  validation returns null or a nonempty single-line String, no implicit
  Future await/adoption and no implicit application transaction.
- Common TextBox Unicode storage; initial terminal editable values restricted
  to printable ASCII U+0020–U+007E (empty allowed). Unsupported input leaves
  value and caret unchanged with visible status; incompatible programmatic
  values rejected. Static Unicode is admitted and measured by Screen.
  No public grapheme-segmentation API or new width/fitting behavior selected.
- Terminal natural/minimum geometry, proportional weighted allocation,
  intact fixed labels, ASCII viewport, safe physical-edge status clipping,
  explicit focus/key rules and insufficient-size mode.
- Explicit owned versus borrowed Screen lifetime; one Actor-local modal
  guard including callback suspension and owned cleanup. Preserve synchronous
  polling, RootActor/native authority, existing ensure/close failure precedence
  and ordinary cancellation boundaries.
- No new Core or production Java, no raw terminal bypass, no alternate
  width engine, no mandatory observables, CSS, transport, Tasks, Actors or
  speculative framework machinery. WUI/GUI remain later independent probes.

This summary is navigation only, not a second or extended exact contract.

## Remaining gate and dependency

The owner selected both C1 and R1. The previous packet explicitly disclosed
that whole-document coverage of larger cross-domain normative owners was
still incomplete under AGENTS.work/DESIGN.md. That gate remains outstanding;
do not infer ratification, implementation release or conformance from
selection. Complete the remaining review, preserving the approved exact
contract; return to the owner only for materially new or conflicting choices.
No additional decision is requested merely to reapprove the unchanged R1.

[D286-A1 #1393](https://github.com/guillermomolina/protos/issues/1393) /
[I199 #1402](https://github.com/guillermomolina/protos/issues/1402) remains the
only concrete identified first-TUI-slice foundation publication dependency.
No changes to I199 scope or state. No blanket dependency on other Screen,
localization, observables or incubation work. INC001 retains its independent
exploratory identity.

D290 stays open for the outstanding review. No implementation identifier,
native dependency or hierarchy edge, priority or assignee is allocated
by this selection record. No product files, tests, builds, benchmarks,
native or browser validation are claimed.
