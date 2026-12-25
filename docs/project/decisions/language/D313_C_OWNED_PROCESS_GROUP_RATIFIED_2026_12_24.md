# D313-C — Owned process group for external processes

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `a0ad7f63`](https://github.com/protoslang/protos/commit/a0ad7f63e2911bcd88090ac540d8159923c27373); see the [evidence record](../../evidence/I224/I224_D313_C_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D313 #1674](https://github.com/protoslang/protos/issues/1674).
- Comparison and evidence: [decision packet](../../work/D313/D313_PROCESS_GROUP_TERMINATION_PACKET.md), candidate C.
- Product baseline of the decision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d).
- Normative owners: `spec/io/EXTERNAL_PROCESS.md` §§2, 4, 6–8 and 10, and `spec/io/PROCESS_IO.md` §28. `spec/io/COMMANDS.md` §1 has a reference.

## Approval

The candidates, the scores and the exact contract below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve option C with that contract, naming two points explicitly: the names `startGroup` and `endGroup`, and reopening the exclusion of process groups and force-kill in D229-B1. The owner answered "Apruebo la opcion C". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

```text
execution.startGroup(executable, arguments, environment, workingDirectory)
    -> Future<ChildProcess>
child.endGroup() -> Future
```

1. **Launch.** `startGroup` follows the rules of `start`, but the child begins in a group of its own before it executes its program. `start` does not change.
2. **Unsupported host.** `startGroup` fails with `IOError`. It never falls back to an ordinary launch.
3. **Reach.** The group contains the child and every descendant that does not leave it. Descendants that create another group or session, or that another service starts, are not guaranteed.
4. **`endGroup()`.** It forces the end of the group, with no graceful phase. It works even when the direct child has already exited.
5. **Result.** The Future resolves to `null` when no member is still executing. It may stay pending. It fails with `IOError` when the request cannot be submitted or its result cannot be verified.
6. **Repetition and cancellation.** Repeating it after the group has ended succeeds without effect. Cancelling after the request was submitted does not undo it.
7. **Child of `start`.** `endGroup()` fails with `InvalidIOArgument`.
8. **`terminate()` and `wait()`.** They still refer only to the direct child.
9. **EOF.** Ending the group closes the endpoint writers its members held. A process that left the group can still delay EOF.
10. **Actor death.** It does not end the group.
11. **Process termination.** The host requests termination and then forces the end of the whole group, even when the direct child has already exited. This remains best-effort.
12. **Authority.** The existing execution grant is enough. The operation gives no sandbox and no authority over other processes.

The program chooses the deadline and the escalation, for example with `child.terminate()`, `timing.observeUntil` over `child.wait()`, and then `child.endGroup()`.

**Accepted costs:** a group is not every descendant, and a child in its own group does not receive Ctrl+C from the terminal. If the Protos host dies abruptly, the group can stay alive.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D229-B1: exact list of public operations | **Changed with explicit approval.** Two operations are added. |
| D229-B1: process groups and force-kill are deferred | **Reopened with explicit approval,** only for a group created by `startGroup`. |
| D229-B1: no raw signals, PIDs, sessions, PTY or detach | Preserved. The native mechanism is not exposed. |
| D229-B1: `terminate()` is a best-effort request | Preserved, for both kinds of child. |
| D229-B1: `wait()` is independent of EOF; cancelling it does not end the child | Preserved. |
| D229-B1: launch commitment and Process custody | Preserved. Custody covers the group for children of `startGroup`. |
| D229-B1: Actor death does not end a child | Preserved. |
| D229-B1: descendant cleanup is not guaranteed at Process termination | Preserved for `start`. For `startGroup` the host attempts it, without a guarantee. |
| D274-C1: `std:io/commands` adds no timeout or descendant termination | Preserved. The library does not change. |
| D307-C: closed set of default grants | Unchanged. No new grant. |

## Publication

[I224 #1699](https://github.com/protoslang/protos/issues/1699) published the normative text, runtime, tests and documentation (specification 0.1.546).

## Deferred

- A graceful request to the whole group.
- Forced termination of a child of `start`.
- Several children in one group, and direct support in `std:io/commands`.
- A strict mode based on Linux cgroups or an equivalent.
- SIGTERM cleanup ([D314 #1675](https://github.com/protoslang/protos/issues/1675)) and pseudoterminals ([D317 #1678](https://github.com/protoslang/protos/issues/1678)).
