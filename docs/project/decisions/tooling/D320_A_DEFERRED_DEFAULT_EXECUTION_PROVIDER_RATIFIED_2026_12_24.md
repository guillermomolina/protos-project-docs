# D320-A — Deferred native provider of the default execution capability

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on the same day in [`6ffd5106b`](https://github.com/protoslang/protos/commit/6ffd5106b22d19d5460541f73b43fbfd27c2e4a7); see the [evidence](../../evidence/PERF087/2026-12-24-deferred-execution-provider.md).

- Owning decision: [D320 #1709](https://github.com/protoslang/protos/issues/1709).
- Comparison and evidence: [decision packet](../../work/D320/D320_DEFAULT_EXECUTION_PROVIDER_PACKET.md), candidate A.
- Product baseline: [`a9af2c79c`](https://github.com/protoslang/protos/commit/a9af2c79c21f945f46827878bad854654184e16c).
- Refines one clause of [D307-C](D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md).
- Normative owner to update: `spec/io/PROCESS_IO.md`.

## Approval

The measurements, the behavior for the default and for the explicit option, the change visible to the user and the alternative of keeping the contract were presented to the project owner in the active interaction. The question was whether to defer the native load to the first `start` only for the default grant, add the corresponding sentence to `PROCESS_IO.md` and register the decision. The owner answered "sí, apruebo, registra el D y sigue". This is agent-recorded approval provenance, not an owner-authored comment.

The twelve-axis scores and the wider survey in the packet were completed after the approval. They introduced no new consequence. The exact sentence below was written after the approval and follows the approved behavior.

## Selected contract

1. **Default grant, before the program starts.** The host checks only what is cheap: the operating system is supported and the native library is packaged. If a check fails, the launcher reports it on standard error, `execution` is absent and the program continues.
2. **Default grant, first `start`.** The host then extracts, loads and links the native library. If that fails, the `start` Future fails with `IOError`. No child exists, and the slot stays present.
3. **Explicit `--allow-execution`.** Unchanged. The provider is loaded before the program starts, and a failure refuses the bootstrap.
4. **Unchanged.** The default set, `--restricted`, services, bundled Tools, embedding, and the absence of any fallback provider.

Text for the paragraph "Unavailable default capability" of `PROCESS_IO.md`:

> For an `execution` capability granted only by default, the host may defer the part of its provisioning that can be verified only by loading its native process provider until the first `start`. A failure found then fails that `start` with `IOError` and creates no child; the slot remains present.

**Accepted cost:** when the library is packaged but cannot be loaded, for example because the temporary directory is full or mounted `noexec`, the program learns it from `start` and not from a startup notice.

## GITHUB021 invariant and delta audit

| Approved rule | Result |
| --- | --- |
| D307-C 8: an unavailable implicit grant is reported on stderr and its slot is absent | Reopened and narrowed by the owner for load failures of `execution`. It still applies to what the cheap checks detect. |
| D307-C 8: an explicit grant still fails before guest execution | Preserved. |
| D307-C 2, 4, 5, 7: default set, replacement, `--restricted`, no default for services, Tools and embedding | Preserved. |
| D229: a start failure is an `IOError` and publishes no child | Preserved. |
| D229: no fallback to another process provider | Preserved. |

```text
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
```

## Publication

[PERF087 #1706](https://github.com/protoslang/protos/issues/1706) published the normative text, implementation, tests and measurements.
