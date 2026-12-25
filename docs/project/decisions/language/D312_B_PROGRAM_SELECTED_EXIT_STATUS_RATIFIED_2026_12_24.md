# D312-B — Program-selected exit status

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `96350d44`](https://github.com/protoslang/protos/commit/96350d44403d9f85c53fb77cb7f4a2470bee68ec); see the [evidence record](../../evidence/I223/I223_D312_B_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D312 #1673](https://github.com/protoslang/protos/issues/1673).
- Comparison and evidence: [decision packet](../../work/D312/D312_PROGRAM_SELECTED_EXIT_STATUS_PACKET.md), candidate B.
- Product baseline of the decision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7).
- Normative owner: `spec/io/PROCESS_IO.md` §§22, 26, 28, 28.1 and 28.2.

## Approval

The candidates, the scores and the exact contract below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve D312-B as written, naming three points explicitly: the name `process.setExitCode`, the RootActor limit, and the change to the status 0 case of D297. The owner answered "Apruebo D312-B". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

```protos
process.setExitCode(main(process.args()))
```

1. **Operation.** `process.setExitCode(code)` records the status and returns `null`. It ends and interrupts nothing.
2. **Range.** `code` is an Integer from 0 to 255. Any other value fails in the call, without truncation and without changing the recorded status.
3. **Allowed values.** All of them, including 1, 2, 70 and 130, which the launcher also uses. The number alone does not prove who selected it.
4. **Repetition.** The last valid call wins. 0 restores success.
5. **Authority.** Only the RootActor. An imported module must receive `process`. Another Actor fails even if it holds a Process proxy.
6. **Extent.** Until the RootTask is terminal, including its children and `ensure` cleanup.
7. **Precedence.** Internal failure (70); then guest failure or unrelated cancellation (1); then accepted interruption (130); then the selected status; then 0. [D314-B](D314_B_COOPERATIVE_TERMINATION_REQUEST_RATIFIED_2026_12_24.md) later extended "130" to "130 or 143", in the same position.
8. **Output.** Output already written is kept. The program must wait for its writes. If one fails and its Error escapes, the status is 1.
9. **Other Actors.** They are stopped as today. They can delay the exit but cannot change the status.
10. **Scope.** Direct SOURCE, `-e`, `run` and `debug`. In the REPL, services, embedding, bundled Tools and Test Tool Cases the call fails.
11. **Children.** A normal exit is passed on with `process.setExitCode(status.exitCode())`. After signal termination `exitCode()` is `null`, so the call fails and the program must choose a status.

**Accepted cost:** the call does not stop execution. A program that records 2 and does not return continues running.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D297-C1-R1 rule 7: 0 for normal completion without accepted interruption | **Changed with explicit approval.** It becomes the selected status, or 0 when none was selected. |
| D297-C1-R1: precedence of 70, 1 and 130 | Preserved. |
| PROCESS_IO §28: termination runs no cleanup, performs no flush and is not operating-system exit | Preserved. The operation does not terminate the Process. |
| D312 boundary: no embedded program may end its host process | Preserved. The call fails there. |
| Structured ownership: the RootTask waits for its children | Preserved. |
| Process delegation to Actors | Preserved. The new operation is not available through another Actor's proxy. |
| D229-B1: no signal number and no `128 + signal` inference | Preserved. |
| D307-C: closed set of default grants | Unchanged. No new bootstrap slot or grant. |

## Publication

[I223 #1695](https://github.com/protoslang/protos/issues/1695) published the normative text, launcher, tests and documentation (specification 0.1.547).

## Deferred

- An operation that ends the program at once.
- Statuses above 255, such as 32-bit Windows codes.
- Reading back the recorded status.
- SIGTERM ([D314 #1675](https://github.com/protoslang/protos/issues/1675)) and process trees ([D313 #1674](https://github.com/protoslang/protos/issues/1674)).
