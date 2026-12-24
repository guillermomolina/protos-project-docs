# D317-A — No pseudoterminal support for external processes

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. **Nothing is added to Protos:** no API, grant, normative text or implementation work follows from this decision.

- Owning decision: [D317 #1678](https://github.com/protoslang/protos/issues/1678).
- Comparison and evidence: [decision packet](../../work/D317/D317_PSEUDOTERMINAL_SUPPORT_PACKET.md), candidate A.
- Product baseline of the decision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88).
- Normative owners to update: none.

## Approval

The candidates, the scores and the points below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve D317-A, that is, not to add pseudoterminal support now, with the listed conditions for reopening. The owner answered "Apruebo D317-A". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected decision

1. **No change.** No API, grant or normative change is added. Pseudoterminals stay undefined in `EXTERNAL_PROCESS.md` and `COMMANDS.md`.
2. **Test harnesses.** The terminal observers stay in Python. `script` may be used like any other external program, with no guarantee from Protos.
3. **Conditions for reopening.** Any one is enough:
   - an approved application that hosts terminal programs;
   - a decision to offer terminal testing to Protos users; or
   - a migration in which pseudoterminals are the only blocker.
4. **Starting point if reopened.** Candidate D, an opt-in launch mode, after D313. This shape is **not approved**:
   - a separate operation, with an initial size and a way to change it;
   - one byte channel;
   - close defined as hang-up;
   - a uniform end of data;
   - explicit rejection on hosts without support; and
   - the existing `execution` grant.

**Accepted cost:** Protos users cannot test their own terminal applications from Protos.

## Change since the packet was presented

The packet treated D313 as open. [D313-C](D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md) was ratified the same day, before this record was published. It does not affect candidate A, and it satisfies the "after D313" condition in point 4. How a terminal session would relate to a group created by `startGroup` remains open.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D229-B1: exact list of public operations, and `start` with four arguments | Preserved by this decision. D313-C extends the list separately. |
| D229-B1: three separate byte endpoints | Preserved. |
| D229-B1: closing an endpoint is not a termination request | Preserved. Candidate D would have needed a different kind of child. |
| D229-B1: PTY and sessions are deferred | Preserved; the deferral is confirmed. |
| D274-C1: `std:io/commands` has no PTY | Preserved. |
| D313-C: no sessions or PTY | Preserved. |
| D307-C: closed set of default grants | Unchanged. |
| D317 boundaries: no job control, terminal emulation or shell semantics; the Python observers are not replaced | Preserved. |
