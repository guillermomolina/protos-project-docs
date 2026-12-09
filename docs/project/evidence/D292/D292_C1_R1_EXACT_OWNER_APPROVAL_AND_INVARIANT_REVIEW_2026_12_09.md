# D292-C1-R1 — Exact owner approval and scoped invariant/delta review

Date: 2026-12-09.
Issue: [D292 #1428](https://github.com/guillermomolina/protos/issues/1428).
PROTOS_REVISION (investigated baseline):
`f706f6b9725f87493138831e60461f1d77c61202`.
Presented proposal revision: `2af2ec2006049f70fb304c644502ef90f3aafbcf`.
Presented proposal blob: `3ad9463708c79db1dc4becdd3549d5fddc94dbb4`.

## Owner approval

In the active conversation, after the exact residual candidate and its
observable presentation deltas were presented, the owner explicitly stated:

> apruebo D292-C1-R1

The same message explicitly authorized issue updates and commit/push in
guillermomolina/protos-project-docs, and requested necessary implementation
issues according to AGENTS.md. This records the actual owner selection; it
does not impersonate an owner-authored comment or broaden approval.

The [immutable exact proposal](https://github.com/guillermomolina/protos-project-docs/blob/2af2ec2006049f70fb304c644502ef90f3aafbcf/docs/project/evidence/D292/D292_C1_RESIDUAL_DECISION_PACKET_2026_12_09.md)
was reread by exact revision and blob. Its eight contract clauses are selected
without change. The earlier [C1 direction approval](https://github.com/guillermomolina/protos-project-docs/blob/e52c1d48445e0dcfc6c580250e50b54c021ee9d5/docs/project/evidence/D292/D292_C1_DIRECTION_APPROVAL_AND_RESIDUAL_RESEARCH_2026_12_09.md)
remains historical evidence.

## GITHUB021 scoped review at selection

| Applicable invariant | Exact selected treatment |
| --- | --- |
| INC001 narrow first application, C1 read-only progress and failure inspection | Preserved. No editing, selecting, rerunning, Package Tool UI, generic framework or WUI/GUI. |
| D120 bounded deterministic plain stderr reporting | Preserved for non-TUI. Explicitly reopened for active opt-in TUI only: replace live ordinary lines with bounded display, then publish aggregate/failure summary after close. Owner approved exact R1 after this consequence was surfaced. |
| D174 presentation-neutral facts and no mandatory per-Case terminal write | Preserved. Existing scheduler and observer facts are authoritative; presentation runs outside observer callbacks. |
| D176 independent one-shot stalled-Case diagnostic | Preserved. At least one in-flight Case, 30 seconds without CaseTerminal, at most eight references and omitted count, one snapshot per episode, stderr independent of guest progress, no timeout/retry/failure/cancellation. Shared TTY emergency disturbance is explicitly accepted; full subsequent publication can recover, not atomic and not guaranteed before next frame. |
| D155 distinct PASS, FAIL, INFRA and logical Case exit precedence | Preserved for Case results and non-TUI. Explicit TUI-only known presentation error changes overall healthy-run exit to 1 without a fictional Case FAIL; Case INFRA retains 3. This delta was surfaced and approved. |
| D185 opaque canonical CaseRef, display separate from authority | Preserved. No parsing display, new Case authority, second plan or scheduling path; final failure inspection in logical plan order. |
| D260 and later Screen contracts | Preserve RootActor custody, nontransferability, explicit publication and existing failure/lifecycle rules. Reopen only the additive optional forceRedraw argument; owner explicitly approved it. No default change. |
| Existing FFI/native authority and Timing | Preserve Case grants, discovery/rematerialization boundaries, Tool-only native provider aliases and Timing. Distinct existing hosts, no new infrastructure or authority API; negative authority probes still required. |
| Ordinary structured Task/Actor semantics | Preserve actual RootTask entry, explicit suspension, one owned presentation child and timer retirement; no new scheduler, preemption, implicit wait-any or detached work. |

Reviewed current D292/INC001 and related D120 #455, D174 #673, D176 #674,
D290 #1399 and I201 #1413 Issue records, canonical D176/D174/D155/D185
tooling decisions and DESIGN.md approval/invariant rules. The already-recorded
source investigation establishes the candidate's concrete route evidence.
This scoped check identifies no newly selected consequence beyond the presented
R1 contract. It does not certify the full normative coverage expressly
outstanding in the proposal.

## Remaining verification

- Complete the whole-document governing normative review and final invariant
  consistency/ratification review; record exact reviewed source revision and
  any drift. No new approval is needed for unchanged selected R1.
- Before any production Java modification, establish its verifiable equivalent
  method, annotation or behavior in another Truffle language, preferably
  GraalPy. The preliminary evidence for API reuse is not blanket permission.
- Subsequent implementation owns normative Screen and Tool reconciliation,
  conformance, PTY tests, authority isolation probes, noninteractive regression
  and performance measurements specified in the immutable proposal.
- Do not claim project routing, full normative review, implementation,
  tests or benchmarks passed. No implementation issue is necessary until
  exact final ratification releases the bounded implementation; do not allocate
  a speculative duplicate or treat D292 as implementation work.

```text
DECISION_APPROVAL_PROVENANCE=PASS
EXACT_CANDIDATE_CHANGED=NO
SCOPED_INVARIANT_DELTA_REVIEW=RECORDED
DECISION_INVARIANT_CONSISTENCY=FINAL_REVIEW_PENDING
RATIFICATION_WHOLE_DOCUMENT_REVIEW=PENDING
IMPLEMENTATION_RELEASED=NO
PRODUCT_NORMATIVE_PUBLICATION=NO
PRODUCT_TESTS_EXECUTED=NO
```
