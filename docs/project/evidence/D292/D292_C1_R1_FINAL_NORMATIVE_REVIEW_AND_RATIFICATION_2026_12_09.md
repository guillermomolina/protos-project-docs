# D292-C1-R1 — Final normative review and design ratification

Date: 2026-12-09. Decision: [D292 #1428](https://github.com/guillermomolina/protos/issues/1428).

## Authority and exact baseline

The owner expressly approved D292-C1-R1 on 2026-12-09 and authorized publication of the decision in this repository. The subsequent instruction expressly places all product reconciliation, including normative specifications, documentation, tutorials and examples, inside one implementation issue of family I. This is agent-recorded approval provenance, not a purported owner-authored GitHub statement.

The selected contract remains exactly the eight numbered clauses in the [immutable R1 proposal](https://github.com/guillermomolina/protos-project-docs/blob/2af2ec2006049f70fb304c644502ef90f3aafbcf/docs/project/evidence/D292/D292_C1_RESIDUAL_DECISION_PACKET_2026_12_09.md), blob `3ad9463708c79db1dc4becdd3549d5fddc94dbb4`. See also [prior approval and invariant/delta review](D292_C1_R1_EXACT_OWNER_APPROVAL_AND_INVARIANT_REVIEW_2026_12_09.md). The product baseline is [f706f6b9725f87493138831e60461f1d77c61202](https://github.com/guillermomolina/protos/commit/f706f6b9725f87493138831e60461f1d77c61202), verified as main during the review. No candidate clause has been changed.

## Complete review of the directly governing normative owners

The following nine owners were read in full, in segmented reads where necessary, across the investigation and final review at the same product revision. The line totals include the complete file coverage, not just keyword hits.

| Normative owner | Lines reviewed | Blob | Result |
| --- | ---: | --- | --- |
| spec/io/TERMINAL.md | 1–530 | `03a3db08ce5eab710381c3ef58a695728fdbe74c` | Explicitly selected additive present argument; preserve pending image, styles, owner, resize, input, failure and close rules. |
| spec/io/TIMING.md | 1–270 | `57b88cc750510a887a804c65a9d96062de820bd7` | Existing monotonic one-shot timer and explicit retirement suffice; no timer service or new scheduling guarantee. |
| spec/concurrency/FUTURES_AND_TASKS.md | 1–1348 | `c43b49ea2d58082127e11fcb3573da95704b1d7d` | Existing structured child Task, explicit wait and terminal observation; no race, wait-any, preemption or cancellation change. |
| spec/concurrency/ACTORS.md | 1–2614 | `4f0093ca85b377cd844d382b41e8b46f5d6d8934` | Same RootActor, existing cooperative scheduling, no interleaving during synchronous foreign calls and no new Actor. |
| spec/semantics/FFI.md | 1–1142 | `2ecb21caf481ad9fd1f3c1f47fc80f645c67fc7f` | Explicit host aliases and trusted native code; no implicit grant, new ABI, provider SPI or guest native pointer. |
| spec/io/PROCESS_IO.md | 1–821 | `257e94dea81de47d72ccef0347e6070542a7803e` | Existing capability boundaries; document selected Tool-only authorization exception, not generic application grants for bundled Tools. |
| spec/semantics/ERRORS.md | 1–538 | `99bc3c062f6f79ddf1f5828ab38ad786bd355d37` | Existing Error and ensure precedence preserved; presentation outcome handled explicitly within Tool. |
| spec/io/IO_CORE.md | 1–686 | `0d07e0b104696fbc9a86aee0a768b19160869ef6` | Existing close irreversibility, exact failure, future and ownership rules; no new lifecycle. |
| spec/ui/WIDGETS.md | 1–482 | `6ee30a16d91d09c681dd1fdee79ed8e34a04f44e` | Existing modal widget contract is unaffected: the selected TUI uses Screen directly. |

This is the scoped whole-document review required for D292, not a claim that every unrelated transitive specification or repository file was audited.

## Invariant and authorized-delta reconciliation

- D120: keep existing noninteractive progress, output and exit policy unchanged. The explicit TUI-only presentation replaces ordinary live lines and publishes the selected summary after close. This is an approved scoped delta, not a general reporting change.
- D152/D153/D185: preserve authoritative planning, discovery, selection, Case identity, bounded jobs, logical order, private capture and existing execution routes. No second Case runner.
- D155: preserve PASS/FAIL/INFRA classification; known TUI presentation failure is independent of Case results and infrastructure exit 3 retains precedence. Unexpected failures and genuine cancellation retain existing treatment. Explicitly record primary and secondary errors in Tool code without rewriting Core ensure precedence.
- D174/D176: preserve the independent stderr watchdog, 30-second inactivity condition, at most eight references plus omitted count, one report per episode and rearm only upon terminal Case completion. Shared-terminal disturbance is explicitly permitted; only a subsequent complete publication recovers the display. No promise when no subsequent frame occurs; no new guest dependency, watchdog cancellation or automatic buffering.
- D259/D261 and PROCESS_IO: fixed existing native aliases are authorized for the explicit TUI Tool only. Preserve original Case host/provider and grant configuration exactly, including discovery, rematerialization and external project boundaries. Trusted native code is not an OS sandbox. No generic allow-library option for bundled Tools and no FFI or embedding contract change.
- D260/D283–D286: extend present only by the approved optional exact Boolean forceRedraw argument; omitted/false retains existing behavior. True requests complete physical publication of the existing pending logical image without changing its contents. Retain owner, validation, failure and irreversible close semantics, styles and Unicode.
- D269: Tool-only existing Timing capability; one timer and one cooperative presentation child, explicit cancellation/retirement of timer and observation of child before Screen ownership returns to main Task. No Task interleaving across synchronous Screen calls, no wait-any, no real-time guarantee.
- D282: existing external test Network and Resolver authorization rules, and all other Case grants, remain unchanged.
- D290: no change to widgets, modal event loop, borrowed-Screen contract or public widget APIs.

Existing source review supports the implementation route using the current RootTask path, existing independent RuntimeHost/Engine facilities, existing completion hooks, Screen and Timing. Native clearok(WINDOW*, bool) uses the already-supported pointer/Boolean argument shape and integer status; no new generic FFI type or ABI is selected. This is static feasibility evidence, not proof of actual symbol availability, terminal repaint or runtime behavior. The exact verifiable Truffle precedent for each proposed production Java change remains an implementation gate before that change is made; general API similarity is not blanket approval. No new PLAT decision is needed for the selected contract.

## Ratification and implementation boundary

```text
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
RATIFICATION_WHOLE_DOCUMENT_REVIEW=PASS
EXACT_CANDIDATE_CHANGED=NO
DESIGN_RATIFICATION=COMPLETE
PRODUCT_NORMATIVE_PUBLICATION=PENDING
PRODUCT_IMPLEMENTATION=PENDING
```

D292-C1-R1 is design-ratified on the owner's existing approval. No repeat owner decision is necessary for unchanged R1. A single I-family implementation issue owns product code, normative reconciliation (particularly TERMINAL.md and the applicable Tool-only grant scope in PROCESS_IO.md), both pending changelog fragments, tests, help, guide/API documentation, tutorials and examples. No separate normative or library issue, no product changes in this ratification, and no speculative extension. D292 remains open until the product reconciliation is merged and closure evidence is verified.

Implementation must establish exact per-change production Java precedent, exercise the native symbol and both JVM/Native PTY paths, negative Case authority isolation, watchdog independence, ordinary and failure cleanup, result precedence and noninteractive regressions, and meet the existing focal and final validation rules. No build, test, benchmark, local git diff --check or PTY exercise was executed in this documentary review. Connector-side readback and content checks are separate from local validation and Project routing.
