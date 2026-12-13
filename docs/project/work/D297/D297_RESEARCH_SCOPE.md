# D297 — General standalone cooperative interruption

Issue: [D297 #1488](https://github.com/guillermomolina/protos/issues/1488).
**Historical research scope; exact decision selected on 2026-12-13.** See the
[owner-selected decision](../../decisions/tooling/D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md) and
[implementation I211 #1493](https://github.com/guillermomolina/protos/issues/1493).
The original unresolved research questions below are preserved as history.
Established by the approved
[D294-C1-R5/R5-R1 amendment](../../decisions/tooling/D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md).
Product research baseline:
[506a12257ce8afa541cfd869ef08dd9080b3a2a2](https://github.com/guillermomolina/protos/commit/506a12257ce8afa541cfd869ef08dd9080b3a2a2).

## Observed need and constraints

PROCESS_IO section 28 distinguishes semantic Process termination from OS
signals; arbitrary guest execution inside a signal handler is not admitted.
The existing interactive Test Tool interrupt path is private and not an
ordinary application contract. TOOL019 needs cooperative cleanup and exact
observation of pending publication results, not a forced-termination guarantee.
Investigate reuse of existing RootTask/Task cancellation and unwind contracts;
no new Actor, scheduler, public signal subsystem or default behavior change
is preselected. Preserve embedding and Process ownership boundaries.

## Original research and delivery requirements

Compare ordinary host termination, asynchronous exception, event/polling,
cancellation request and signal subscription approaches under GITHUB010.
Preliminary prior art includes Python KeyboardInterrupt, Go NotifyContext,
Node.js signal events, Rust ctrlc and Deno explicit signal subscriptions.
These are semantic research leads, not verified per-edit Java equivalence.
Determine supported invocation modes and hosts, startup/completion races,
repeated interrupt, terminal restoration, cleanup failure precedence,
exact publication custody and exit status; do not assume platform portability.
At original allocation no option spelling, implementation technique or exact
contract was selected. D297-C1-R1 supersedes that unresolved disposition.

After ratification, allocate the appropriate I-family implementation, with
normative reconciliation in that same Issue (no separate normative Issue),
affected spec fragment, focused and integrated tests, guide/CLI help,
tutorials/examples and changelog. Every production Java change must first
have a pinned equivalent method, annotation and behavior in another Truffle
language, preferably GraalPy; guest long/double/boolean, no invention or
bypass. TOOL019 consumes actual delivery, not merely this design's selection.
Live status and scheduling belong to the owning Issue, not this record.
