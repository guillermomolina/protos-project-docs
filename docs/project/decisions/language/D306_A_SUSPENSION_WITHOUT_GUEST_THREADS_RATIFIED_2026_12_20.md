# D306-A — Suspension in a Process without guest thread creation

Owner-selected and ratified design, 2026-12-20. Durable non-normative decision record. The normative text is in Protos commit `6aef96839` on branch `i217-task-threads` (unpublished at the time of recording). Implementation is delivered by I217-C.

- Owning decision: [D306 #1565](https://github.com/guillermomolina/protos/issues/1565).
- Triggering work: [I217 #1564](https://github.com/guillermomolina/protos/issues/1564), implementing [PLAT086 #1563](https://github.com/guillermomolina/protos/issues/1563).
- Exact selection target: [decision packet](../../work/D306/D306_SUSPENSION_WITHOUT_GUEST_THREADS_PACKET.md), candidate A.

## Approval and precedence

After reviewing the packet, the project owner approved the prerequisite P0 in the active interaction ("sí, apruebo P0"). P0 gives Contexts of the standalone host thread capacity and was delivered as I217-B4.

The owner then selected candidate A ("apruebo A para D306"). After the invariant audit below and the draft normative text were presented, the owner confirmed the generic `Error` category ("sí, confirmo Error genérico").

This is agent-recorded approval provenance, not an owner-authored GitHub comment.

## Selected contract

In a Process whose host does not permit guest thread creation, every execution other than a host-initiated entry follows these rules when it reaches an explicit suspension point:

1. An already-satisfied prerequisite completes normally.
2. When the operation would actually suspend, a pending cancellation of the waiting task is honored first.
3. Otherwise a fresh standard failure occurrence of category `Error` is signaled before the suspension commits. No waiter, Task, thread or continuation is created, and the observed Future is unaffected.
4. The Error follows the ordinary handling, Future-failure and §24C rules. Cleanup that would suspend during a cancellation unwind fails the same way.
5. Applicability is fixed by the host thread policy for the life of the Process.

Waits that are internal to the runtime are not governed by these rules. Callbacks of synchronous foreign operations remain under their own rule.

Normative owner: `spec/concurrency/FUTURES_AND_TASKS.md` §29, "Suspension in a Process without guest thread creation". `ACTORS.md` §5 and `PROCESS_IO.md` §22 reference it.

## Clarification approved during I217-C1 (2026-12-20)

Whether a particular observation actually suspends depends on the unspecified execution order of independent work (ACTORS §7). A program without guest threads may therefore complete under one conforming order and signal the Error under another. Implementation surfaced this consequence: a Task waiting on a sibling Task that had not yet run. The owner asked for it to be stated explicitly in §29 rule 5 ("Agrega a §29 la frase que deja explícito que el resultado depende del orden de ejecución").

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Selected result |
| --- | --- |
| PROCESS_IO §22: no hidden guest-executing threads | Preserved. |
| §29 atomic registration and lost-wakeup exclusion | Preserved; no waiter is ever registered. |
| §23 cancellation first | Preserved (rule 2). |
| HOST-FUT-1, D251, D298 | Unchanged. Host entries wait on the host thread; REPL and service run on the standalone host, which has threads after P0. |
| Synchronous foreign callback rule | Preserved as the exclusive owner of callbacks. |
| PLAT086 binding: arbitrary-depth pending Future observation | **Narrowed by owner approval:** in a Process without guest thread creation, an actual suspension outside a host entry signals `Error`. Recorded as a delta on PLAT086. |
| I217-C obligation | The waits internal to the runtime I/O drivers (packet F3) must be realized without C′ and without signaling this Error. |

## Deferred

- Host-provided stack capacity for sandboxes that deny threads.
- The three issues found outside D306, listed at the end of the packet.
