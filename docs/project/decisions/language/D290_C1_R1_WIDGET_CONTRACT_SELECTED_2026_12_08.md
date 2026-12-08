# D290-C1-R1 — Selected initial semantic widget and terminal contract

**Owner-approved, design-ratified and product-published on 2026-12-08.
I201 merged; final Project verification remains pending.**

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

## Completed design review and remaining product gate

The exact owner-approved R1 is unchanged. The previously outstanding scoped
whole-document normative review and GITHUB021 invariant/delta check are now
complete at [Protos 2465200b](https://github.com/guillermomolina/protos/commit/2465200bf0b31db07d5e94d893cb56f2de44ce17).
See [final normative review and design ratification evidence](../../evidence/D290/D290_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_08.md).
D283-B1 and LIB034 are integrated and compatible with the selected contract.
No repeat owner approval is required unless an actual new decision emerges.

[D286-A1 #1393](https://github.com/guillermomolina/protos/issues/1393) /
[I199 #1402](https://github.com/guillermomolina/protos/issues/1402) remains the
sole identified first-TUI foundation dependency. The implementation and
normative specification must be published together in one independent I-family
follow-up; keep implementation blocked until that prerequisite is published
and required coordination gates are satisfied. [I201 #1413](https://github.com/guillermomolina/protos/issues/1413)
now owns that follow-up; its unique identifier, blocked status, family and
independent top-level placement were reread. The exact native blocked-by
I199 edge is still pending (the read returned an empty list). INC001 retains
its independent exploratory identity.

D290 remains open pending product normative publication and final closure
verification. Project routing and native dependency state are not certified
by this connector. No product edits, executable conformance, tests, benchmarks
or browser validation are claimed.

## Product publication — 2026-12-08

D290-C1-R1 is published with I201 in [PR #1425](https://github.com/guillermomolina/protos/pull/1425), exact PROTOS_REVISION `b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368`. The [normative owner](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/spec/ui/WIDGETS.md) and implementation are integrated together. [Publication and validation evidence](../../evidence/D290/D290_I201_WIDGETS_PUBLICATION_AND_VALIDATION_2026_12_08.md) records local acceptance and 20/20 successful CI jobs. This supersedes the earlier pending-product checkpoint; it does not extend the selected design or certify the unavailable Project verification.
