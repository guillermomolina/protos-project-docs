# D316-A+D — No hidden-input API; documented recipe

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The guide was published on 2026-12-25; there is no normative text to publish.

- Owning decision: [D316 #1677](https://github.com/protoslang/protos/issues/1677).
- Comparison and evidence: [decision packet](../../work/D316/D316_HIDDEN_TERMINAL_INPUT_PACKET.md), candidates A and D.
- Product baseline of the decision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d).
- Normative owners to update: none.

## Approval

The candidates, the scores and the contract below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve D316-A+D on condition that the check in a real terminal succeeded, and answered "apruebo D316-A+D", with the output of that check. This is agent-recorded approval provenance, not an owner-authored comment.

That output showed a hidden read and `echo` enabled after a normal read. The owner then ran the Ctrl+C check, which also left `echo` enabled, so the condition is met. The [packet](../../work/D316/D316_HIDDEN_TERMINAL_INPUT_PACKET.md) lists the results and their limits.

## Selected contract

1. No module, capability, grant or normative change is added. `TERMINAL.md`, `PROCESS_IO.md` and `EXTERNAL_PROCESS.md` stay as they are.
2. The guide recommends an environment variable first, and then the interactive recipe.
3. The recipe reads from `/dev/tty` and writes its prompt there. Without a terminal it fails; it never reads visibly.
4. The secret arrives through the child's pipe, never in arguments or the environment. The result is a `String`, with no promise of erasure.
5. Ctrl+D or a non-zero status means cancellation. Empty input is valid, and the program validates it.
6. Documented limits:
   - Linux truncates a line longer than 4095 bytes.
   - Invalid UTF-8 is an error.
   - No `Screen` may be open, and nothing else may be reading the terminal.
   - Windows is not covered.
   - SIGKILL does not guarantee restoration.

## GITHUB021 invariant and delta audit

D316 had no earlier owner-approved candidate. The contract was checked against the boundaries of the Issue and related decisions:

| Boundary or decision | Result |
|---|---|
| No general terminal-mode API | Preserved. |
| No promise that the secret is erased | Preserved. |
| The `Screen` contract does not change | Preserved. |
| No silent fallback to visible input | Preserved. |
| D307-C: closed set of default grants | Unchanged. The recipe uses the existing `execution` grant. |
| D313-C: `start` does not change | Compatible. The recipe uses `start`, never `startGroup`. |

## Follow-up

[DOC032 #1700](https://github.com/protoslang/protos/issues/1700) published the guide and the example, and completed the remaining terminal checks. See its [evidence](../../evidence/DOC032/DOC032_PUBLICATION_AND_VALIDATION_2026_12_25.md).

## Deferred

- A module over `std:ffi` or a host capability for hidden input. Reconsider it if several distributed programs need secrets, or if systems without `bash` or Windows must be supported.
- An API that asks for other kinds of terminal input.
