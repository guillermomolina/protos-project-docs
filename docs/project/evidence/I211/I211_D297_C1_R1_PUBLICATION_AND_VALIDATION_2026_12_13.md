# I211 / D297-C1-R1 — Standalone cooperative interruption: integration and validation

Date: 2026-12-13. Historical, non-normative implementation evidence.

## Publication identity

- [I211 #1493](https://github.com/guillermomolina/protos/issues/1493) delivered by [PR #1502](https://github.com/guillermomolina/protos/pull/1502), merged 2026-12-13 09:42:18 UTC.
- PROTOS_REVISION: [4895fea9d5c79114f4c595ff836b1f9db797d7d3](https://github.com/guillermomolina/protos/commit/4895fea9d5c79114f4c595ff836b1f9db797d7d3), verified on main. Base: `441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5`; final PR head: `b9214f4c8a6da2f0b32a8e54758b090edc7214f1`.
- Authority: [D297 #1488](https://github.com/guillermomolina/protos/issues/1488), [owner-selected D297-C1-R1](../../decisions/tooling/D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md), and [implementation scope](../../work/I211/I211_D297_C1_R1_IMPLEMENTATION_SCOPE.md).
- [Final FULL CI](https://github.com/guillermomolina/protos/actions/runs/49093097849): 30/30 jobs successful; required [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/49093097849/job/151016952962) successful. Tested merge revision `0c0a962674cb07abdfd3791a10887314ce2ff070`, final PR head and integrated revision have identical Git root tree `2ba34cbdd7bbd75785ec8cd0b3bddc28fdae463b`, independently verified through GitHub.
- Development version remains `0.4.287-SNAPSHOT`; [implementation fragment](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/changelog/pending/I211.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/spec/changelog/pending/D297-C1-R1.md) are integrated. No release or version bump claimed.

## Delivered scope

- Default-off, valueless, executable-only `--cooperative-interrupt` before SOURCE, inline source or ordinary MODULE entry. Both pre-entry run option positions are supported; post-entry tokens are guest arguments. Duplicate, attached-value and incompatible selections are usage errors.
- Linux x86-64 JVM and Native SIGINT, including real terminal Ctrl+C and external delivery without a controlling terminal. Exact application RootTask association before guest execution, after ordinary preparation/preflight; pending pre-association request, existing cancellation, idempotent repeats, acceptance sealing before retirement and previous-handler restoration.
- Exit precedence: 0 ordinary completion; 1 guest/provision/cleanup failure or unrelated cancellation; 2 usage; 70 internal/restoration failure; 130 accepted interruption with completed/cancelled guest outcome and no prevailing error. Preserve guest identity, diagnostics, and primary/suppressed retirement failures.
- Cooperative suspension and structured cleanup, not forced preemption. No new guest API, Task/Future state, scheduler, Context-wide cancellation, implicit authority, escalation or timeout. Preserve I210 independent grants, committed publication receipts and producer/consumer custody. No rollback, autosave, retry or forced-cleanup guarantee.
- REPL, services, debugging, bundled Tools and embedding are excluded from the selected policy. The standalone Editor application is not delivered here.

Pinned sources: [PROCESS_IO section 28](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/spec/io/PROCESS_IO.md), [CLI](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java), [CLI guide](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/docs/guide/tools/cli.md), [structured concurrency guide](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/docs/guide/08-futures-and-structured-concurrency.md), [runnable terminal example](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/protos/examples/terminal/cooperative-interruption.protos), [terminal tutorial](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/protos/tutorials/19-terminal-and-ui/README.md), [shared PTY harness](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/dist/terminal_screen_pty.py), [interruption tests](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/src/test/java/com/guillermomolina/protos/cli/interruption/ProtosI211StandaloneInterruptionTest.java), [routing architecture test](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/src/test/java/com/guillermomolina/protos/cli/contracts/ProtosCliPolyglotRoutingArchitectureTest.java), [Native validator](https://github.com/guillermomolina/protos/blob/4895fea9d5c79114f4c595ff836b1f9db797d7d3/dist/validate_native.py).

## Validation

Local execution results are maintainer-reported; remote publication, CI and tree identities were independently verified through GitHub.

| Gate | Result |
|---|---|
| Initial JVM focal | 2,311 tests; 1 failure, 1 error, 4 skipped; both failures resolved by targeted corrective runs |
| JVM interruption and publication corrections | 13/13 interruption tests; publication custody regression 1/1 PASS |
| Python | Interop 102/102; aggregate 52/52; PTY harness 81/81 PASS |
| Real JVM acceptance | 12/16 initially; four corrected scenarios 4/4 PASS; accumulated 16/16 |
| Rebuilt Native acceptance | 16/16 PASS |
| Local final gate | make check-all PASS |
| CI corrective focal | Routing architecture 1/1 and interruption 13/13, 14/14 PASS; subsequent make check-all PASS |
| Final remote FULL acceptance | 30/30 successful jobs; required aggregate green; tested and published root tree identical |

The initial real JVM acceptance exposed missing Workspace fixture directory creation, a CPU completion witness affected by cancellation, and a diagnostic oracle incorrectly requiring the prototype name in rendered text. The corrected test fixture checks the actual Cancelled family and re-signals the same Error, uses ordinary ensure for the post-calculation witness, and creates the module directory. No production Java changes were needed for those corrections. The deterministic JVM CPU test is the stronger non-preemption proof; the external marker alone does not establish exact signal-handler processing time.

The [first remote CI failure](https://github.com/guillermomolina/protos/actions/runs/49091881556/job/151010559050) was one architecture-test assertion in 2,192 tests (16 skipped). Two stale textual assertions were identified and updated to preserve resource close ordering and the already-terminated Process guard. The corrective commit modified the test only; the final FULL run passed.

Local evidence paths (not uploaded as repository artifacts): `target/i211-validation/jvm-standalone-acceptance.log`, `jvm-standalone-r3.log`, `native-standalone-acceptance.log`, `ci-interop-r2.log`, `ci-aggregate-r2.log`, `harness-r3.log`, `ci-corrective.log`, `check-all.log`. Remote aggregate artifact ID 16667722628.

## Coordination and residual boundary

I211 product delivery and validation are complete; D297 remains closed. [I210 #1492](https://github.com/guillermomolina/protos/issues/1492) is independently completed. I207 and I208 and the D294, D296 and D297 decisions are closed. Native blocked-by readback for [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465) now includes the direct I211 delivery edge as well as D294, D296, D297 and I210. I211 is the final outstanding prerequisite at pre-closure readback; once its durable record is published and Issue closed, TOOL019 can be Ready. Preserve the [maintained standalone Editor scope](../../work/TOOL019/TOOL019_STANDALONE_EDITOR_SCOPE.md). No Editor implementation, new design decision, scheduling priority or release is claimed.
