# D311-A+P — Tasks started by an embedding host entry

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. **The normative text and the implementation are published** in specification 0.1.539 and Protos 0.4.362-SNAPSHOT, by product revision [`a9af2c79c`](https://github.com/protoslang/protos/commit/a9af2c79c21f945f46827878bad854654184e16c).

- Owning decision: [D311 #1664](https://github.com/protoslang/protos/issues/1664). Implementation: [I220 #1687](https://github.com/protoslang/protos/issues/1687).
- Exact selection target: [decision packet](../../work/D311/D311_HOST_ENTRY_LEFTOVER_TASKS_PACKET.md), candidate A + P, as published at [`3905fe5f4`](https://github.com/protoslang/protos-project-docs/blob/3905fe5f4045080d211ff804818ce9b565a25f6c/docs/project/work/D311/D311_HOST_ENTRY_LEFTOVER_TASKS_PACKET.md).
- Product baseline of the decision: [`da0b27dd5`](https://github.com/protoslang/protos/commit/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0).
- Normative owner: [`FUTURES_AND_TASKS.md` §29, HOST-FUT-1, including new rule 10](https://github.com/protoslang/protos/blob/a9af2c79c21f945f46827878bad854654184e16c/spec/concurrency/FUTURES_AND_TASKS.md#L406). [`MODULES.md`](https://github.com/protoslang/protos/blob/a9af2c79c21f945f46827878bad854654184e16c/spec/semantics/MODULES.md#L695) and [`PROCESS_IO.md`](https://github.com/protoslang/protos/blob/a9af2c79c21f945f46827878bad854654184e16c/spec/io/PROCESS_IO.md#L149) refer to it.

## Approval

After the packet was published, the project owner was asked in the active interaction to approve D311 A + P, that is, that `eval` neither creates a root Task nor waits for its Tasks, and that pending work advances only while a host entry is suspended. The owner answered "apruebo D311 A + P". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

1. Every standard embedding evaluation, including the first, is a host-initiated entry under HOST-FUT-1. It creates no Task.
2. Returning from a host entry neither waits for nor cancels the work it started.
3. Between host entries no guest work of the RootActor runs. Eligible work, including I/O completions, advances while an entry is suspended. A Future may therefore stay pending indefinitely.
4. Failure and termination keep their existing rules, including required cancellation cleanup when the Process terminates.

A host that needs a result uses an entry that calls `value()`, including on `Future.all(...)`.

Program files, `-e`, the CLI REPL, service sessions and spawned Actors do not change.

**Accepted costs:**

- Work that a program forgets to await may never run, and is cancelled when the Context closes, without a diagnostic.
- If an `eval` fails, cleanup of its pending Tasks is no longer guaranteed before the Error reaches the host.
- If the Process terminates while an `eval` is suspended, the evaluation never resumes, so its own `ensure` blocks do not run.
- A nested `eval` made from a synchronous callback cannot suspend.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Result |
| --- | --- |
| HOST-FUT-1 rules 1–9, including D299-C | Preserved, and applied to `eval`. |
| ACTORS §24C: a host-initiated entry does not become a Task | Preserved. |
| PLAT054: no universal Task; unsafe concurrent entries rejected | Preserved. |
| D306-A: no guest code on hidden threads when guest threads are not permitted | Preserved. |
| D298-C2-R1, D297-C1-R1, D251-A1 | Unchanged. |
| ACTORS §7 weak fairness | Preserved. Rule 3 states when an embedded RootActor has a scheduling point. |

No recorded invariant is reopened. The approval of HOST-FUT-1 had named only `Value.execute()`; this decision extends it to `eval` explicitly.

## Publication

[PR #1688](https://github.com/protoslang/protos/pull/1688) was integrated on 2026-12-24. `PROTOS_REVISION=a9af2c79c21f945f46827878bad854654184e16c`. It contains the normative text, the runtime change with its tests, and the embedding and futures guides. As expected, it adds no class, thread, queue or API.

The [I220 evidence record](../../evidence/I220/I220_D311_A_P_PUBLICATION_AND_VALIDATION_2026_12_24.md) has the revisions, validation and limits.

## Related defects

Both were found during this investigation and are independent of the decision:

- [BUG065 #1681](https://github.com/protoslang/protos/issues/1681): `Context.close(true)` does not stop an `eval` that waits for Tasks that never finish. Fixed separately by [PR #1685](https://github.com/protoslang/protos/pull/1685).
- [BUG066 #1682](https://github.com/protoslang/protos/issues/1682): `Context.close()` hangs when a leftover Task has pending TCP work.

## Deferred

- A host operation that runs pending work (candidate Q). It can be added later without changing this contract.
- A diagnostic for Tasks cancelled at `close` before they started.
