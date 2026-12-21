# I218 / PLAT087-C — Publication and validation

Date: 2026-12-21. Historical, non-normative implementation evidence.

## Publication identity

- [I218 #1570](https://github.com/guillermomolina/protos/issues/1570); decision [PLAT087 #1569](https://github.com/guillermomolina/protos/issues/1569), [PLAT087-C ratification](https://github.com/guillermomolina/protos-project-docs/blob/edff195e7a3cacc6a3b882b218ebff450db10b0d/docs/project/decisions/platform/PLAT087_C_ALWAYS_INLINE_DECLARATION_FRAME_RATIFIED_2026_12_21.md) with owner-approved amendments A1 and A2.
- [PR #1572](https://github.com/guillermomolina/protos/pull/1572), merged into main on 2026-12-21 at 18:10:55 UTC.
- PROTOS_REVISION: [053e51e88b8dae66403a7ff3f25799f989dfda9d](https://github.com/guillermomolina/protos/commit/053e51e88b8dae66403a7ff3f25799f989dfda9d), POM `0.4.307-SNAPSHOT`, implementation changelog 0.4.307.
- Base: [e028ec0b30431d8887256fbeab308681ceb8a579](https://github.com/guillermomolina/protos/commit/e028ec0b30431d8887256fbeab308681ceb8a579).
- Substantive head: [634e3ef5ce570f9bdeb041f9be625bbeacff2c4d](https://github.com/guillermomolina/protos/commit/634e3ef5ce570f9bdeb041f9be625bbeacff2c4d).
- Finalized head: [2eb62319a46a83f9a1924d639dde64174e95963b](https://github.com/guillermomolina/protos/commit/2eb62319a46a83f9a1924d639dde64174e95963b). The finalized head and the integrated revision have the same Git tree, `df1c3206073a6f3882836abeb4dc5b8d3499d974`.
- No normative specification change.

## Delivered scope

The PR was integrated as one squash commit. It contains six slices:

| Slice | Commit | Change |
|---|---|---|
| A | `6eb175ca0` | Captured bindings move to per-activation scope frames (A1/A2); captured callback bindings are inlined. The lexical cell machinery is removed. |
| B | `d591c9113` | Every standard-construct callback literal is lowered inline; slow-path callbacks are declared over the materialized root frame. |
| B2 | `3a3a6566d` | Standard loop regions are guarded by per-selector core method Assumptions. |
| B3 | `8bbc426a7` | Root Closure materialization is replaced by `CreateClosure`. |
| C | `b74ce749d` | String `each` runs literal callbacks inline over an independent scalar cursor. Lexical frame views reuse immutable local coordinates per layout. Object-body slot creation uses cached `DynamicObject` nodes, with the name canonicalized at bytecode build. The frozen prelude's String and Number prototypes are resolved once per prelude. |
| Fix | `634e3ef5c` | Module bindings read from a Closure created inside an inline region use the physical captured depth (see below). |

## Defect found by the first FULL run and its fix

The first FULL run, [CI 50824883649](https://github.com/guillermomolina/protos/actions/runs/50824883649) on `b74ce749d`, failed three Java tests in partition 2:

- `ProtosLib029SqliteLifecycleTest.borrowedColumnsCopyInOrderAndRejectUncertainNullAndOversizedResults` was a real regression from slice B.
  - `physicalModuleDepth` counted every scope between a Closure root and its module as an activation.
  - After slice B, an enclosing inline region runs in its declaring root's frame, and a Closure created there captures that root's activation. The computed depth was therefore one too high and resolved one level beyond the module, in the prelude.
  - A module binding that shadows a prelude name (`fail` in the SQLite model) was read from the prelude.
  - The fix counts the running root and every enclosing non-inline scope.
  - New regression test: `protos/tests/conformance/regression/inline-region-module-shadowing.protos`, registered in the conformance manifest.
- `ProtosPerf025StringProofPreservationTest` and `ProtosPerf084DirectSendProjectionTest` were obsolete source and shape assertions.
  - The first referenced the removed `CellLocalSubscriptNode`.
  - The second read the `cachedCallee_` field, which no longer exists because the callee is bound from the call node.

The cause was located with uncaught guest probes run by the maintainer. Two phase-C candidates (cached slot creation and the per-layout offset cache) were excluded first by reverting them one at a time; both reverts were undone.

## Validation

All local builds and tests were run by the maintainer:

- Phase C focal classes: 100 tests, 0 failures. Fix focal classes (SQLite lifecycle, String proof preservation, PERF084 projection): 9 tests, 0 failures. The new regression test passes 2 of 2.
- `make check-all`: 1,628 Protos tests passed, 0 failed, with every PE guard passing.
  - The local-accessor baseline added the two String iteration `setObject` sites. Both use constant-operand receivers on the bound bytecode node and are proven PE-reachable.
  - The generated-bytecode BCI baseline updated the handler widths of `CREATE_CURRENT_LOCAL_SLOT_` and `ITERATION_NEXT_`. All entries are proven handler returns, with zero transitions at risk or unknown.
- Substantive-head [CI 50862640001](https://github.com/guillermomolina/protos/actions/runs/50862640001): 33 of 33 jobs successful ([protos-pr-validation job 156999251542](https://github.com/guillermomolina/protos/actions/runs/50862640001/job/156999251542)).
- Finalized-head [CI 50866052709](https://github.com/guillermomolina/protos/actions/runs/50866052709): [protos-pr-exhaustive job 157000445060](https://github.com/guillermomolina/protos/actions/runs/50866052709/job/157000445060) successful. The ordinary suite jobs were skipped in this finalization run and are not reported as newly executed tests.

## Desktop measurement

These are owner-run interactive sessions of `protos/examples/terminal/desktop.protos` on the JVM checkout, profiled with JFR (about 2,100 and 1,300 samples). They are not a matched benchmark.

Phase C removed the costs it targeted. Share of samples whose stacks contain the path:

| Path | Before phase C | After phase C |
|---|---|---|
| Object-body slot creation | 10.3 % | 2.0 % |
| Generic `DynamicObject` puts | 7.4 % | 0.2 % |
| Interning in binding keys | 4.3 % | 1.5 % |
| Prelude prototype lookups | 2.5 % | 0.1 % |

No remaining cost was attributable to callbacks that are not inlined. The desktop remains slow for a reason outside I218: the compiled size of each ordinary send.

- The Truffle compilation trace, with stable root identities, recorded 432 compilations totalling about 122 s of compiler time.
- Three roots under `lib/ui/terminal/internal` (`Structure`, `EditorPresentation`, `DesktopMenu`) failed with `code is too large` and stayed interpreted.
- The largest roots reported no inlined calls.
- About 58 % of samples ran outside Truffle-compiled guest code.

That work is [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366) Phase 3, recorded in the [Phase 3 send-path inventory and plan](../PLAT084/2026-12-21-phase3/phase3-send-path-inventory-and-plan.md). The per-call FFI `construct` cost of the screen backend (about 8 % of samples) is a separate observation.

## Not claimed

- No speedup is claimed.
- The I218 acceptance items were delivered by slices A–B3 with their own focal tests:
  - zero compiled callback roots on the named applications;
  - the override, deoptimization, non-local return, `context` and capture semantics;
  - G1 and G2.
  This record did not re-measure them.
- No Native measurement.
- Raw JFR files and compilation logs are local to the measurement host and were not uploaded.
