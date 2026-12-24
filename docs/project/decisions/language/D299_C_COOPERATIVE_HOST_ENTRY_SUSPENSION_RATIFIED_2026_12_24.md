# D299-C — Cooperative suspension of standard embedding host entries

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. **The normative text is published** in specification 0.1.537, by product revision [`11f02e8c3`](https://github.com/protoslang/protos/commit/11f02e8c382651fc368918cf1c10f00d60d97596).

- Owning decision: [D299 #1501](https://github.com/protoslang/protos/issues/1501).
- Exact selection target: [decision packet](../../work/D299/D299_EMBEDDING_HOST_ENTRY_SUSPENSION_PACKET.md), candidate C.
- Normative owners: [`FUTURES_AND_TASKS.md` §29, HOST-FUT-1 rules 7 and 9](https://github.com/protoslang/protos/blob/11f02e8c382651fc368918cf1c10f00d60d97596/spec/concurrency/FUTURES_AND_TASKS.md#L441) and [`ACTORS.md` §24C](https://github.com/protoslang/protos/blob/11f02e8c382651fc368918cf1c10f00d60d97596/spec/concurrency/ACTORS.md#L1070).
- Product baseline of the decision: [`41df7f9f3`](https://github.com/protoslang/protos/commit/41df7f9f36512baba61560accdb99be9ffadd30b), specification 0.1.536.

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
| D298-C2-R1: persistent CLI REPL | Preserved; its contrast with rule 7 was reworded. |
| D306-A and D308-B2 | Preserved. |

`FUTURES_AND_TASKS.md` and `ACTORS.md` were read in full for this check. Other owners were read only in their applicable sections. No further conflict was found.

## Publication

[PR #1661](https://github.com/protoslang/protos/pull/1661) was integrated on 2026-12-24 as Protos 0.4.350-SNAPSHOT, specification 0.1.537. `PROTOS_REVISION=11f02e8c382651fc368918cf1c10f00d60d97596`. It contains:

- the normative text and its specification changelog entry;
- `ProtosHostEntryFutureSuspensionTest`, which now requires the producer to progress during the suspension, and checks that the resumed entry sees Actor-local state changed meanwhile;
- the Java embedding guide, which warns that state may change across `value()`.

The runtime already behaved as selected, so no production Java logic changed.

Validation:

- Before the PR, on a candidate based on `5d5064b98`: the focal class passed (59 tests), and the owner reported that `make check-all` passed.
- The remote FULL validation succeeded in [run 51528549324](https://github.com/protoslang/protos/actions/runs/51528549324), for the unpublished prospective revision `e96568aababd9b114de000b06139fe3c7cab6367` named by its artifacts.
- `protos-pr-exhaustive` succeeded on the finalized PR head `d30c8c73c9a9681bbda3ade7a2ae270b76e8a3e6`, whose tree equals that of the integrated revision.

## Deferred

- The difference between `Context.eval`, which runs a root Task, and `Value.execute`.
- Tasks left pending after `execute()` returns.
- Suspension of a nested `eval` made from a synchronous callback; reachability not established.
