# D299-C — Cooperative suspension of standard embedding host entries

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. **The normative text is not yet published:** until it is, HOST-FUT-1 rules 7 and 9 remain in the specification as written.

- Owning decision: [D299 #1501](https://github.com/protoslang/protos/issues/1501).
- Exact selection target: [decision packet](../../work/D299/D299_EMBEDDING_HOST_ENTRY_SUSPENSION_PACKET.md), candidate C.
- Normative owners to update: [`FUTURES_AND_TASKS.md` §29](https://github.com/protoslang/protos/blob/41df7f9f36512baba61560accdb99be9ffadd30b/spec/concurrency/FUTURES_AND_TASKS.md#L405) and `ACTORS.md` §24C.
- Product baseline: [`41df7f9f3`](https://github.com/protoslang/protos/commit/41df7f9f36512baba61560accdb99be9ffadd30b), specification 0.1.536.

## Approval

After reviewing the comparison in the active interaction, the project owner was asked to approve D299-C, that is, to reopen HOST-FUT-1 rules 7 and 9 (and the equivalent part of D215 F10-C/F11) so that a suspended `execute()` entry lets the work of its own RootActor progress serially, without admitting other host entries. The owner answered "apruebo D299-C". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

While a host-initiated RootActor entry is suspended at an explicit suspension point:

1. The entry keeps exclusive custody against other host entries. An unsafe concurrent entry is still rejected.
2. It releases execution exclusivity of its suspended segment only. Other eligible work of the same RootActor, including the producer of the observed Future, may execute.
3. That work runs serially, one segment at a time, under the ordinary weak-fairness and non-preemption rules.
4. Actor-local state may therefore change across the suspension, as at any other explicit suspension point (ACTORS §5).
5. The entry still creates no implicit Task, and its continuation resumes once, without replay.

**Accepted cost:** host authors cannot assume that RootActor state is unchanged across a `value()` inside a host call.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Result |
| --- | --- |
| HOST-FUT-1 rule 7: exclusivity during suspension | **Reopened and replaced**, with explicit approval. |
| HOST-FUT-1 rule 9, D215 F10-C/F11: no same-Actor task progress | **Reopened and replaced** for that part, with explicit approval. |
| HOST-FUT-1 rule 9: no implicit Task; root asynchronous scope ownership | Preserved. |
| HOST-FUT-1 rules 1–6 and 8 | Preserved. |
| PROCESS_IO: rejection of unsafe concurrent host entries | Preserved. |
| ACTORS §5, §6, §7, §24D: serial, explicit, weakly fair, non-preemptive | Preserved; the entry now follows §5. |
| Synchronous foreign callbacks never suspend | Preserved. |
| D251-A1: exclusive Actor initialization | Preserved. |
| D298-C2-R1: persistent CLI REPL | Preserved; its contrast with rule 7 needs rewording. |
| D306-A and D308-B2 | Preserved. |

`FUTURES_AND_TASKS.md` and `ACTORS.md` were read in full for this check. Other owners were read only in their applicable sections. No further conflict was found.

## Remaining work

- Normative text and its specification changelog fragment.
- A test that requires the cooperative outcome, replacing the characterization that accepts both.
- The embedding guide, which does not yet say that state may change across the suspension.

By source reading, the runtime already behaves as selected, so no production Java change is expected. No test was run for this decision.

## Deferred

- The difference between `Context.eval`, which runs a root Task, and `Value.execute`.
- Tasks left pending after `execute()` returns.
- Suspension of a nested `eval` made from a synchronous callback; reachability not established.
