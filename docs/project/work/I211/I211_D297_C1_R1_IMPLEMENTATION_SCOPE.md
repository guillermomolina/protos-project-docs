# I211 — Standalone cooperative interruption delivery

Issue: [I211 #1493](https://github.com/guillermomolina/protos/issues/1493).
Authority: [D297-C1-R1 selected contract](../../decisions/tooling/D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md) at
[013939c23bb35df19a0295bd9194c7039a898c8e](https://github.com/guillermomolina/protos-project-docs/commit/013939c23bb35df19a0295bd9194c7039a898c8e).
Approval provenance: [D297 #1488 exact selection](https://github.com/guillermomolina/protos/issues/1488#issuecomment-7666181113).

## Scope

Implement only the selected ordinary standalone CLI policy, not the editor.
Reuse existing Task cancellation and ordinary Protos suspension composition.
No new guest API, privileged Tool path, Java infrastructure, old path or
Truffle bypass. Every production Java change needs an exact pinned equivalent
method, annotation and behavior in another Truffle language, preferably
GraalPy. Guest primitives only long/double/boolean; no issue identifiers in
production identifiers or cross-language references in production comments.
Re-audit current main and preserve PLAT084 convergence; product main during
decision publication preparation was
[65a7fcc7dd31defb4fc3b313390c55080b484107](https://github.com/guillermomolina/protos/commit/65a7fcc7dd31defb4fc3b313390c55080b484107).

All normative reconciliation (PROCESS_IO and genuinely affected owners),
spec changelog fragment, implementation, focused and integrated tests, CLI
help, guide/tutorials/examples and implementation changelog are I211
deliverables. No separate normative Issue. Exact acceptance is in the decision
and owning Issue, including JVM/rebuilt Native real PTY, cancellation/custody,
startup and sealing races, handler restoration, failure precedence and
unselected path regression. Human executes focal tests, final make check-all
and publication of product changes; no version bump before validation or
tests after the version-only bump.

TOOL019 #1465 needs actual I211 delivery alongside independent I210 #1492.
Retain existing design dependency history; native direct delivery blocker
registration is not established by this text. No priority/assignee or native
parent inferred. At allocation, no code, tests, release or implementation acceptance was claimed.

## Delivery checkpoint — 2026-12-13

[PR #1502](https://github.com/guillermomolina/protos/pull/1502) integrated I211 at
[`4895fea9d5c79114f4c595ff836b1f9db797d7d3`](https://github.com/guillermomolina/protos/commit/4895fea9d5c79114f4c595ff836b1f9db797d7d3).
[Revision-bound publication and validation evidence](../../evidence/I211/I211_D297_C1_R1_PUBLICATION_AND_VALIDATION_2026_12_13.md) records FULL CI and both JVM/Native acceptance results. The direct native delivery edge to TOOL019 was verified before I211 closure. No separate Editor implementation or release is claimed.
