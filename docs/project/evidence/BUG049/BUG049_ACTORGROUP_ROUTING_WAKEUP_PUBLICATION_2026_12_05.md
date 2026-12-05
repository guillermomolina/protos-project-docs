# BUG049 — ActorGroup routing wakeup repair publication and acceptance

Date: 2026-12-05

- [BUG049 #1296](https://github.com/guillermomolina/protos/issues/1296).
- [Implementation commit `0c2130467b100a8d7543d6602e0a2ceb3d7fa920`](https://github.com/guillermomolina/protos/commit/0c2130467b100a8d7543d6602e0a2ceb3d7fa920).
- [PR #1295](https://github.com/guillermomolina/protos/pull/1295), accepted into main as [`c647f157a158aaa7a18efff6b305d35e1e5184cc`](https://github.com/guillermomolina/protos/commit/c647f157a158aaa7a18efff6b305d35e1e5184cc) at 06:29:00 UTC.
- Maven `0.4.286-SNAPSHOT`, pending changelog fragment `changelog/pending/BUG049.md`.

## Defect and repair

The deterministic original RED regression submitted another routing operation during a bounded drain and observed only the first callback, with one request stranded (expected pending count zero, actual one). The original CI stall motivated the investigation; its exact causal interleaving was not independently captured.

The published repair changes the existing ProtosActorGroupRuntime drain ownership and activation reconciliation. The owner retains a coalesced request for genuine concurrent/reentrant activations and renews a bounded pass or releases ownership under the existing monitor. Only the exact operation's synchronous pre-acceptance retry is excluded from budget renewal; admission and transport calls remain outside the monitor. No new executor, thread, polling or timeout workaround is introduced. Existing delivery ownership and cancellation behavior are preserved by the implementation and regression coverage.

Prior investigation recorded SOMns actor drain completion/reconciliation and GraalPy reentrant handler drain/ownership as mechanism precedents; this record does not claim that GraalPy's single-thread reentrant handler is by itself a complete cross-thread equivalent.

## Evidence

- Original deterministic RED: routingSubmittedDuringDrainDoesNotRemainPending (one test failed before repair).
- Prior focal transcript: 29/29 PASS (23 Group routing, 6 remote transport; zero failures/errors/skips).
- Published regression coverage includes concurrent submission during final callback, READY notification, synchronous pre-acceptance boundedness, cross-thread requeue, different-operation requeue, and persistent synchronous remote send/request failure with later local-member progress.
- Maintainer reports clean diff and all local tests passing; individual final local logs are not independently reproduced.
- [Required exhaustive PR CI 47487261549](https://github.com/guillermomolina/protos/actions/runs/47487261549): all 20 jobs PASS, including both Core and full Standard Library scopes, Java, foreign providers, compilerability and Native Image. The test merge `1fe2af9396258e91e233c1364fee7558659bd99d` and the integrated revision have identical tree `adefb38ca4eb3ea1ec36197c7b741b11e0b0ed82` and identical parents. The previously cancelled libraries shard 3 also passed. See [GITHUB028 integration evidence](../GITHUB028/GITHUB028_MANDATORY_PR_GATE_ACTIVATION_2026_12_05.md).
- Post-merge push CI was in progress at checkpoint; no final post-merge result is asserted.

The deterministic defect and its acceptance coverage are repaired and integrated. The observed successful CI is consistent with the earlier stall being related, but does not prove that every historical cancellation was caused by this defect. No performance benchmark or additional semantic change is claimed.
