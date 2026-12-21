# PLAT070 — Truffle direct unwind for internal control transfers

- Decision: [PLAT070 / #1049](https://github.com/guillermomolina/protos/issues/1049).
- Selection: **`ADOPT_UNWIND_EXCEPTIONS`**, as implemented in main.
- Approval: 2026-12-21. The candidate was presented as already implemented in main: direct unwind for `ProtosNonLocalReturnException` and `ProtosTaskCancellationException`, with active `TryFinally` cleanup and no visibility to guest `catch` handlers. The project owner then explicitly approved it ("sí, apruebo el diseño, cerrá PLAT070"). This reports approval in the active interaction. It is not a fabricated owner comment, and it is not inferred from the earlier implementation commit.
- Product revision at approval: [`05e0b4b3d4b20953c9d76ba04784c09a71351a49`](https://github.com/guillermomolina/protos/tree/05e0b4b3d4b20953c9d76ba04784c09a71351a49) (0.4.305-SNAPSHOT).
- Implementation: [`678708969`](https://github.com/guillermomolina/protos/commit/6787089691803824d7596e02c98ab69c4d3c92e3) (0.3.444, 2026-11-05). [Implementation evidence](../../evidence/PLAT070/PLAT070_TRUFFLE_25_5_DIRECT_UNWIND_0_3_444_PUBLICATION_2026_11_05.md).
- This is a non-normative architecture record. It makes no normative change and claims no performance measurement.

## Selected architecture

- `ProtosBytecodeRootNode` declares `@GenerateBytecode(unwindExceptions = {ProtosNonLocalReturnException.class, ProtosTaskCancellationException.class})`. Non-local return and Task cancellation are true control transfers: they unwind directly through generated frames and run active Bytecode `TryFinally` cleanup (`ensure`). Guest `TryCatch` handlers never see them, and neither do debuggers as uncaught guest Errors.
- Guest Errors (`ProtosSignalException`) stay on the ordinary guest Error path, outside direct unwind.
- No backend bridge exists: `ProtosBytecodeControlTransferException` and its root interceptor were removed.
- Invocation-owned materialized ReturnHomes record their owning Task. `RaiseNonLocalReturn` checks ownership at the `^` instruction. An invalid cross-Task or completed-home return raises an ordinary guest `InvalidReturn` at the source site.

## Invariant/delta consistency (GITHUB021)

No owner-approved invariant was recorded for PLAT070 before this approval. The check therefore covers the ratified decisions that now constrain it.

| Constraint | Disposition |
|---|---|
| PLAT070 issue question: keep identity, ownership, suspension/resumption, `finally`/`ensure` cleanup and non-catchability | Preserved by the implementation evidence and by current main |
| Issue question: "the already ratified C-prime/Bytecode DSL architecture" | **Superseded, not contradicted.** [PLAT086](PLAT086_P3_STACK_PRESERVING_EXECUTION_RATIFIED_2026_12_20.md) replaced C′ with stack-preserving Task threads (I217). Direct unwind now crosses real parked stacks instead of terminal transports. The C′ boundaries listed in the 0.3.444 evidence (terminal continuation, published Task continuation) no longer exist. |
| PLAT086 lifecycle-release exception | Consistent. The release driver's PLAT070 transfer cleanup inside Bytecode `TryFinally` is the reason that driver keeps its own `Yield` without guest threads. It resumes through `continueWith` and completes the owned home for a control transfer that escapes on resume. |
| [D306-A](../language/D306_A_SUSPENSION_WITHOUT_GUEST_THREADS_RATIFIED_2026_12_20.md) | Consistent. Cancellation of a waiting Task, including the cancellation-first rule at rejected or parked waits, is delivered as `ProtosTaskCancellationException` through direct unwind. |

No new semantic consequence was introduced after the implementation, and no invariant is reopened.

```text
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
```

## Limits

- No pre/post performance measurement was reported. Removing the stack walk on a valid non-local return is a verified mechanism, not a measured speedup.
- [BUG025 / #940](https://github.com/guillermomolina/protos/issues/940) was closed on its own evidence. [PLAT071 / #1054](https://github.com/guillermomolina/protos/issues/1054), dynamic guest Error catch classification, remains independent. [PLAT069 / #1048](https://github.com/guillermomolina/protos/issues/1048) is closed and unaffected.
