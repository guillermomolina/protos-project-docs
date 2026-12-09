# I202 / D292-C1-R1 — Interactive Test Tool publication and closure

Date: 2026-12-09

## Authority and publication

- [I202 #1430](https://github.com/guillermomolina/protos/issues/1430); [D292 #1428](https://github.com/guillermomolina/protos/issues/1428).
- Exact owner-approved [R1 contract](https://github.com/guillermomolina/protos-project-docs/blob/2af2ec2006049f70fb304c644502ef90f3aafbcf/docs/project/evidence/D292/D292_C1_RESIDUAL_DECISION_PACKET_2026_12_09.md) and [final normative ratification](https://github.com/guillermomolina/protos-project-docs/blob/788fb47bfb894ba7fb98e5043cec13276602f41b/docs/project/evidence/D292/D292_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_09.md).
- [PR #1444](https://github.com/guillermomolina/protos/pull/1444), merged 2026-12-09 at 13:46:11 UTC.
- PROTOS_REVISION: [9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296](https://github.com/guillermomolina/protos/commit/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296); PR base 1657516761332b97ad87fe8c9486daa511c7293f; final PR head 46a3430be0ebeac7e793901f56be6b7423cae1c1.
- Development cycle 0.4.287-SNAPSHOT; no release or version increment claimed. Publication comprises 70 files including the final test-guard reconciliation.

## Delivered contract

The existing Test Tool accepts the explicit first-token `test --tui` selector. The read-only live view and post-run keyboard inspection use the existing CasePlan, CaseRef, logical runner and result classifications. Human-readable selectors and source/corpus context are presentation only; captured bytes are escaped once in bounded pages. Successful runs close automatically; normal summaries and requested captured output follow closure. No separate runner or scheduler, editor, interactive rerun or fallback.

The interactive Tool alone receives fixed ncursesw/libc aliases and Timing. Cases use a separate shared runtime host with original configuration and grants; existing discovery/rematerialization, execution and snapshot routes retain authority separation. The RootTask and one cooperative presentation child reuse existing Task/Future and one-shot Timing facilities. The independent D176 stderr watchdog remains active; subsequent complete publication can recover from disturbance, with no unconditional recovery guarantee.

`Screen.present(forceRedraw: false)` admits exact Booleans; true requests full publication of the pending image, retaining cells/styles and lifecycle. Normative publication: [TERMINAL.md](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/spec/io/TERMINAL.md), [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/spec/io/PROCESS_IO.md), [D292 fragment](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/spec/changelog/pending/D292.md). The [implementation fragment](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/changelog/pending/I202.md), [Test Tool guide](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/docs/guide/tools/test-tool.md), [Terminal guide](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/docs/guide/library/terminal.md), [example](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/protos/examples/test-tool-tui/README.md) and [tutorial 20](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/protos/tutorials/20-interactive-tools/README.md) are integrated together.

## Interruption regression and correction

A maintainer-observed Ctrl+C during inspection left terminal attributes altered and alternate-screen state unrestored. The executable-only private interruption bridge temporarily installs/restores SIGINT handling and requests cancellation of the existing Tool RootTask; no guest execution or Screen operations in the handler. Programmatic invocation does not install a process-wide handler. The subsequent PTY run restored the terminal but returned 1: the closing parent re-signalled the cancelled presentation child's Future. The Protos-side correction distinguishes genuinely cancelled Futures from failed Futures storing a Cancelled Error, accepts the former only during final retirement, retains the child-terminal barrier and preserves actual failure identity. Four real PTY scenarios per backend verify keyboard Ctrl+C and direct SIGINT in both live execution and inspection, exit 130, original termios and alternate-screen restoration, and no fabricated Case/presentation failure.

Production Java changes are confined to [ProtosCli.java](https://github.com/guillermomolina/protos/blob/9f79bb5b0b16fdb73bd46c13bfa094e0ab7dd296/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java). The implementation review used existing explicit hosting and native Closure seams, and method-specific peer precedents for temporary signal registration/restoration and main-task cancellation: [SignalModuleBuiltins.java](https://github.com/oracle/graalpython/blob/26a3a1bce267e43abddccb76c3805b438b2784c0/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/SignalModuleBuiltins.java#L630-L664), [JLineConsoleHandler.java](https://github.com/oracle/graalpython/blob/26a3a1bce267e43abddccb76c3805b438b2784c0/graalpython/com.oracle.graal.python.shell/src/com/oracle/graal/python/shell/JLineConsoleHandler.java#L237-L274), and [asyncio Runner](https://github.com/oracle/graalpython/blob/26a3a1bce267e43abddccb76c3805b438b2784c0/graalpython/lib-python/3/asyncio/runners.py#L95-L159). No second-interrupt forced termination behavior adopted. Signal handling is cooperative; no guarantee for a crash, SIGKILL or arbitrary non-suspending code. Tool failure retains its own diagnostic/code.

## Validation

Maintainer-reported local evidence (not independently rerun by the coordinating agent):

| Gate | Result |
| --- | --- |
| Focused Java and Protos adapters | 177/177 PASS |
| Cancellation correction focal regression | 19/19 PASS |
| JVM and Native distribution builds | PASS |
| Final JVM terminal acceptance | 21/21 PASS (14 I202, 7 terminal/widget regressions) |
| Native terminal acceptance | 21/21 PASS |
| Real interruption cases | 4/4 JVM and 4/4 Native, included above |
| PTY harness unit tests | 60/60 PASS |
| Native FFM harness unit tests | 73/73 PASS |
| Final local make check-all | PASS; Java smoke 40/40, Protos core 1614/1614 |

Local final JVM evidence directory: `/tmp/protos-i202-final-jvm-47jvj4jw/evidence`. Local interrupt evidence: `/tmp/protos-i202-interrupt-jvm-j2p75uch/evidence`. Local paths are diagnostic provenance, not publicly downloadable artifacts. The trailing blank line in PresentationDoubles was removed before staging.

Remote independently verified: initial [CI 48306671986](https://github.com/guillermomolina/protos/actions/runs/48306671986) failed two Java architecture assertions (native Closure inventory and CLI routing), causing the aggregate gate to fail. The final patch updates both test guards while retaining the exact audited native count and process-scoped routing assertions. Final [CI 48311840419](https://github.com/guillermomolina/protos/actions/runs/48311840419) completed successfully, 20/20 jobs PASS, including both formerly failing Java partitions, Native Image, foreign tests, all core/library shards and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/48311840419/job/148345113019). Exact tested PR head and integrated revision are named above; no independently verified Git tree hash equality is claimed.

## Closure boundary

The merged implementation and normative fragments satisfy the bounded I202/D292 publication scope. D293 [#1440](https://github.com/guillermomolina/protos/issues/1440) remains independent open design work for richer dashboard and execution controls; no pause/resume, live failure navigation or widget expansion is claimed here. The prior ratification is unchanged. No unrelated Observable work is part of this closure. Live Project field verification is unavailable through the connector; GitHub Issues remain authoritative. The final Issue comments must identify this record at its exact project-record revision.
