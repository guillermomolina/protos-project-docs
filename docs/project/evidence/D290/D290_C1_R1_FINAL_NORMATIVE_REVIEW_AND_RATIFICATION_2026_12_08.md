# D290-C1-R1 — Final normative review and design ratification

Date: 2026-12-08. Durable non-normative design evidence.
[D290 #1399](https://github.com/guillermomolina/protos/issues/1399).
PROTOS_REVISION: [2465200bf0b31db07d5e94d893cb56f2de44ce17](https://github.com/guillermomolina/protos/commit/2465200bf0b31db07d5e94d893cb56f2de44ce17).
Previous selected record: [24871a76](https://github.com/guillermomolina/protos-project-docs/blob/24871a76f8b67d7af748ec41925560a4c9636db2/docs/project/decisions/language/D290_C1_R1_WIDGET_CONTRACT_SELECTED_2026_12_08.md).
Exact approved [proposal, sections 1–5](https://github.com/guillermomolina/protos-project-docs/blob/e5bc15ebf005ccf4d8ccd3ad34e4a3d2002de05e/docs/project/work/D290/D290_C1_R1_CONTRACT_COMPLETION_PROPOSAL_2026_12_08.md), blob
`fd10c1e4d4a5316546a4fb66db127ae22b0c9482`, unchanged.
The owner said “apruebo D290-C1-R1.” The continuation directs completion
without unnecessary repeat approval, not authorization of a new semantic choice.

## Review closure

The earlier comparative and selection evidence expressly left whole-document
normative coverage incomplete. Across the evaluation and subsequent segmented
reads, the following complete direct normative owners have now been reviewed.
The baseline comparison from 4f340f8d to 2465200b confirms
that TERMINAL.md is the only changed file among these owners. The current
TERMINAL.md was read in full after both foundation changes. Current blob
identities and line counts were verified independently.

| Normative owner under spec/ | Lines | Current Git blob |
| --- | ---: | --- |
| semantics/OBJECT_MODEL.md | 851 | 61c620d6eb26d543e2c91113c214df516e0790e2 |
| semantics/CALLABLES.md | 1034 | f5fe08897eb7d81a4efac6c7a1e783d3ad61d481 |
| semantics/EXECUTION_AND_CONTROL.md | 1006 | b83175f9118fedde39c3300fea20363c27fff247 |
| semantics/ERRORS.md | 538 | 99bc3c062f6f79ddf1f5828ab38ad786bd355d37 |
| semantics/MODULES.md | 1029 | dbdf066ba3ba01361d368be75be977ea2840bce5 |
| semantics/VALUES_AND_COLLECTIONS.md | 5251 | 547de4111af23d08ed30e47b5bc71554a2b7e7bf |
| concurrency/ACTORS.md | 2614 | 4f0093ca85b377cd844d382b41e8b46f5d6d8934 |
| concurrency/FUTURES_AND_TASKS.md | 1348 | c43b49ea2d58082127e11fcb3573da95704b1d7d |
| concurrency/PARALLEL_EXECUTION.md | 1100 | d5e70f1f9d2b3a18a34bae2024aa1e243c2effdf |
| io/IO_CORE.md | 686 | 0d07e0b104696fbc9a86aee0a768b19160869ef6 |
| io/TERMINAL.md | 379 | 2f0952c9cce687f78190f6ed67e14dcc913b7bf5 |

This is a scoped whole-owner review, not a claim to have audited unrelated
numeric, grammar, network, FFI-provider or distributed-runtime implementation
changes. No such substrate contract is changed by R1. The governing AGENTS
and DESIGN, REFERENCE, COORDINATION and INCUBATOR instructions were consulted
across the evaluation.

## Final invariant and feasibility audit (GITHUB021)

| Approved obligation | Result and reason |
| --- | --- |
| Ordinary construction and delegation | PASS. Object.construct invokes init on a fresh child; object-body syntax is distinct. Receiver-local state and ordinary missing/extra/named parameter semantics require no new runtime mechanism. |
| Identity and composition | PASS. Standard spread/Array construction captures exact element references; shallow freezing protects only collection structure. IdentityMap distinguishes repeated identity without custom equality. Containment never changes immutable delegation. |
| Callback shape and exact receiver | PASS. CALLABLES callability inspection tests selected call Closure without executing it or pinning later lookup. Standard empty Array.each has that admission with zero visits. slotValue reads the exact local stored reference; invocation as a local value preserves captured/bound receiver and ordinary relookup. Successful structural admission does not promise later invocation succeeds. |
| Errors and controls | PASS. Validation uses canonical null or admitted nonempty String; invalid normal result signals ordinary Error. Callback failure/non-local return is not false, and no transaction, rollback, implicit Future observation or new control-flow construct is introduced. |
| MODULE and authority | PASS. Two ordinary source-backed Actor-local modules, private guard and inert resource acquisition. The pinned product library directory has no existing ui namespace collision. No prelude surface or ambient host authority is needed. |
| Text and admission | PASS. Scalar-based String access remains separate from Screen width and grapheme policy. ASCII edit/check can use existing String operations or exact scalar equality; no second width classifier, scalar-to-width assumption for static Unicode, new grapheme API or normalization. Control/line-separator validation is ordinary value policy. |
| Geometry | PASS. The approved integer cumulative quotient allocation uses nonnegative exact Integers; the sum telescopes to the available allocation. For shrink capacity W and S <= W, each increment lies between zero and that child's capacity. No Float conversion or host-width overflow. Fixed Unicode text must fit intact; only the full-width status row uses Screen's physical-right-edge clipping. |
| Focus and refresh | PASS. Ordinary traversal, per-presentation caret and state, explicit refresh/revalidation before processing/rendering/acceptance. No dynamic slot interception. A malformed custom protocol is not granted new runtime enforcement or isolation. |
| Resource ownership and unwind | PASS. Screen keeps existing RootActor authority and exclusivity. Owned close is explicitly observed with value() in ensure; borrowed Screen is neither closed nor promised restoration. Cleanup transfer precedence, cancellation and close commitment remain ordinary. Forced process loss is not a semantic unwind and carries no ensure guarantee. |
| Reentry and execution domains | PASS. The Actor-local guard survives explicit suspension through owned cleanup. Synchronous nextEvent polling does not yield. The existing direct-root and initialization exclusivity exceptions still apply; R1 adds no guarantee of progress or hidden scheduling. No public Task or Session is needed. |
| Actor/P boundary | PASS. No live Screen/native authority transfer. Widgets follow ordinary graph rules, including delegation edges: a graph containing a Closure is not Actor-transferable merely because its local fields are data. P projection does not retain source captures or grant I/O. No transfer or transparent remote presentation is promised. |
| Progressive portability | PASS at design level only. C1 keeps ordinary application composition, no universal geometry/backend factory or premature transport. The browser probe remains a future falsification test rather than a portability claim. |

D283-B1 has since been integrated by [PR #1404](https://github.com/guillermomolina/protos/pull/1404)
at fe734dcfccf33d24d9782f9163dab65be399a61d; LIB034 by
[PR #1405](https://github.com/guillermomolina/protos/pull/1405) at the reviewed
main revision. Modern Hangul admission affects static Screen-admitted text,
not the selected ASCII edit policy. Physical resize detection still produces
ordinary Screen resize events; no direct native resize call, handler or
polling bypass is needed. R1 remains compatible with both changes.

I199 remains open. Its exact approved D286-A1 public width operation is the
sole identified concrete first-TUI implementation prerequisite. Do not copy
private Unicode segmentation, access Screen internals or introduce a fallback
to circumvent the missing operation. No D284/D285/D287/D288/D289 dependency.

The [six-system comparative evidence](D290_C1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md)
and [R1 selection/delta evidence](D290_C1_R1_EXACT_OWNER_APPROVAL_AND_INVARIANT_REVIEW_2026_12_08.md)
remain applicable. C1 retains its comparative 57/60 judgment, not a measured
score. The main counterargument remains premature abstraction without a second
backend, and the escape remains ordinary backend-specific composition rather
than enlarging the first contract. R1 deliberately accepts limited editing
and no interior Unicode clipping until independent justified extensions.
No semantic choice is reopened by this review. No new approval required.

## Decision and coordination boundary

- DECISION_APPROVAL_PROVENANCE=PASS for exact C1-R1.
- DECISION_INVARIANT_CONSISTENCY=PASS for the reviewed exact delta.
- RATIFICATION_WHOLE_DOCUMENT_REVIEW=PASS for the direct normative owners above.
- Design ratification is limited to the exact previously approved proposal;
  no product conformance or normative publication is claimed.
- Allocate one bounded independent I-family follow-up for normative publication
  and first common/terminal implementation in a coherent product PR.
  Its lifecycle must remain blocked pending I199 publication. Do not release
  implementation while that prerequisite or required coordination gates fail.
- GitHub Project item read via the issue project_items endpoint returned 404;
  available connector has no Project or dependency mutation tool. Native
  dependency publication and Project routing are not certified by this record.
  Retain D290 open until product normative publication and closure verification.
- No product files, tests, builds, benchmarks, UI execution or new native
  validation performed. Prior foundation PRs are observed, not re-tested.
- Documentation connector validation checks introduced whitespace, path
  consistency, exact revisions and post-push reread; local git diff --check
  cannot be run through this connector and is not claimed.

The maintained [decision record](../../decisions/language/D290_C1_R1_WIDGET_CONTRACT_SELECTED_2026_12_08.md)
supersedes the previous pending-review checkpoint. Issue state and the
eventual implementation allocation remain live GitHub authority.
