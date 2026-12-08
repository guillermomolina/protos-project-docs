# D290-C1-R1 — Exact owner approval and invariant/delta evidence

Date: 2026-12-08. Non-normative evidence for
[D290 #1399](https://github.com/guillermomolina/protos/issues/1399).

## Approval provenance

- Prior architecture selection: owner statement “Apruebo D290-C1”;
  [C1 evidence](D290_C1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md).
- Exact residual candidate presented at
  [project-record revision e5bc15ebf005ccf4d8ccd3ad34e4a3d2002de05e](https://github.com/guillermomolina/protos-project-docs/blob/e5bc15ebf005ccf4d8ccd3ad34e4a3d2002de05e/docs/project/work/D290/D290_C1_R1_CONTRACT_COMPLETION_PROPOSAL_2026_12_08.md),
  blob `fd10c1e4d4a5316546a4fb66db127ae22b0c9482`.
- Active-conversation owner statement: “apruebo D290-C1-R1.”
  The same request explicitly authorizes Issue updates and direct publication
  in guillermomolina/protos-project-docs.
- Agent-recorded provenance, not an owner-authored Issue comment.
  No generic continuation or permission to write is treated as semantic approval.
- [Selection record](../../decisions/language/D290_C1_R1_WIDGET_CONTRACT_SELECTED_2026_12_08.md).
- PROTOS_REVISION rechecked:
  [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
  D290, INC001 and I199 were re-read before publication; I199 remains open
  with status:ready. No product revision change observed.

## GITHUB021 selected delta against recorded invariants

| Preserved invariant | Exact R1 selection / delta |
| --- | --- |
| C1 and INC001 minimal progressive architecture | Same seven prototypes and two modules. Ordinary role protocol and initial role domains, no shared superclass or extensibility registry. |
| Core ordinary object semantics | Initialization and receiver-local state, frozen shallow Array snapshots, identity-based graph validation. No visual-parent/delegation conflation, deep freeze or type registry. |
| Core ordinary Closure/invocation rules | Explicitly selected ordinarily invokable values (not a Closure-only restriction); preserve exact callback reference, no accidental method rebinding. No new recognizer, arity rules, hidden await or rollback. |
| C1 explicit validation and application persistence | Null/nonempty single-line String validation results; cancel bypasses validation; no automatic commit or transaction. Ordinary failure/control transfers preserved. |
| D157 scalar String indexing and Unicode identity | Common Unicode storage stays intact. Initial printable-ASCII terminal editing boundary now explicitly selected; no normalization, implicit grapheme indexing or changes to Core. |
| D286-A1 exact width-only Screen measurement | Static Unicode measured and admitted by existing Screen contract once I199 is published. Fixed text fits intact; physical-edge status clipping uses Screen, not a private Unicode fitter or new public measurement API. |
| D260/PLAT078 explicit RootActor Screen authority | Owned and borrowed modalities remain distinct, guard is Actor-local, no competing acquisition/proxy/transfer/fallback or extra native authority. |
| Core Task/ensure and resource close rules | One guard spans explicit callback suspension and owned cleanup; no hidden scheduling, preemption, cancellation observation, implicit Future adoption or modified cleanup precedence. |
| C1 backend separation and proportionality | Deterministic terminal layout/focus without universal geometry, no mandatory observation, transport, CSS or speculative future UI machinery. |
| Protos-first implementation constraints | No production Java or Core delta, no new primitive, no bypass of Truffle or Screen. |

The approved proposal resolves the previously surfaced editing restriction,
role/callback semantics, layout, focus, state refresh and modal reentry
questions. No inconsistent change to a previously selected architecture or
foundation contract is identified in this bounded delta. The full invariant
and normative review required for formal ratification remains to be completed;
do not certify a ratification-wide PASS from the selection check alone.

## Gate accounting

- DECISION_APPROVAL_PROVENANCE=PASS for exact C1-R1.
- BOUNDED_SELECTED_DELTA_CHECK=PASS against recorded C1 and foundation
  invariants, subject to outstanding exhaustive normative coverage.
- RATIFICATION_WHOLE_DOCUMENT_REVIEW=PENDING.
- RATIFICATION_PUBLICATION=PENDING; this change publishes selection evidence,
  not a claim of completed formal ratification.
- IMPLEMENTATION_ALLOCATION=PENDING.
- I199 publication remains the concrete first-TUI-slice dependency.
- Product tests/builds/benchmarks: NOT RUN; native and browser behavior not
  verified. No GitHub Project state or native edge verification claimed.

The previous candidate remains intact as a historical snapshot. Selection
records and evidence here cannot substitute for normative product publication
or live Issue authority. If remaining review reveals a materially new decision,
obtain exact approval under DESIGN.md rather than silently changing the
selected contract. Otherwise continue the bounded review without requesting
approval of the same candidate again.
