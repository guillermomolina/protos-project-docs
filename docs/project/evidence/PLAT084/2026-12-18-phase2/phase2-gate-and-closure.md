# PLAT084 — Phase 2 (Prelude and execution state): gate and closure

**Date:** 2026-12-18

**Disposition:** Phase 2 closed by the project owner on 2026-12-18. The implementation is integrated into `main`, and the performance gate was evaluated against the plan's §13 criteria. One regression was accepted explicitly by the owner (§4). This record is evidence, not approval: the approvals cited below were given by the owner in the working session.

## 1. Identity

| Component | Revision / version |
|---|---|
| Integrated product (`main`, squash of PR #1541) | `d62f0227aea35da02f9977baab22d87f98d4b100`, `0.4.302-SNAPSHOT` |
| Measured candidate | `8a1f5c7cd7bb213ec7ec44be4caa24fcb2c29f0e`, tree `1c40f069d99ce244a547301333260cb950cd59cd`; its `src/` is identical to the integrated commit |
| Gate baseline (`main` before integration) | `dc881e95338279f186119f1c5d4f6ae5b853416c`, `0.4.301-SNAPSHOT` |
| Benchmark harness | `b2fe3a05502613cf9bf524ebcd472fb2e8c1b1fb`; `6cc83dcc5697f5e00e84a5966438319742f21b30` (local, unpublished) adds `--jvm-option` forwarding to `measure`, used only in §4 |
| GraalVM / JDK | CE 25.6.5.1+2.1 / `25.0.5.1+2-jvmci-25.6-b29` |
| Hardware | AMD Ryzen 7 3700X, 31 GiB, Arch Linux 7.3.8-zen1, `taskset -c 6` |

The integrated commit's title, "Converge invocation authority and suspended caller provenance", comes from the first commit of the branch. The integrated content is the Phase 2 implementation described in §2, not that earlier design.

## 2. Implemented scope

| Plan item | Result |
|---|---|
| 2A — provenance inventory | Done (§3). |
| 2B — effective Prelude | Done. The Prelude travels in its own invocation header position, written before the callee is entered: from the invoked Closure, otherwise from the caller. Removed: `callingFramePreludeOrNull`, `inheritsUntransportedCallerPrelude`, the stack-walk Prelude recovery, `NEEDS_CALLER_PRELUDE` and its lowering analysis. Precedent: GraalPy `PArguments` globals and `CallDispatchers` `setGlobals` from the callee. |
| 2C — Error construction and signaling | Done. Construction (Prelude), signaling and handler selection (dynamic-control state) are separated on `ProtosCoreErrors`. Control-condition, loop-Closure, Boolean-result and unsupported-numeric failures, and caller-side selection failures, no longer demand the exact caller activation. Handler selection on root crossing does not materialize the crossed activation. Precedent: GraalPy `PRaiseNode.raiseStatic`; TruffleRuby `CoreExceptions`. |
| 2D — dynamic state | Done as specified by the plan. The dynamic-control owner (Task, deferred I/O operation, deferred release or direct state) travels in its own header position, without reconstructing ancestral activations. Precedent: GraalPy `ExecutionContext.PassExceptionStateNode` and `PArguments` current-exception position. |

**Header layout (owner decision, 2026-12-18):** 7 positions, the 5 of the previous `main` plus the effective Prelude and the dynamic-control owner. An earlier 13-position layout on the same branch was audited and withdrawn: its Task, ModuleKey, ActorModuleState and ExecutionDomain positions, its three control positions, its custom yield seal and its lexical module origin change had no verified Truffle precedent or were outside the phase. Those mechanisms keep the previous `main` behavior.

No specification change.

## 3. Provenance inventory (2A)

| Information | Owner | Source in the integrated runtime |
|---|---|---|
| Prelude | Effective installation | Invoked Closure, otherwise the caller's effective Prelude, in the header Prelude position |
| ActorModuleState | Actor | Materialized activation, from the exact caller (unchanged) |
| ModuleKey | Lexical provenance | Closure defining key or caller's current key (unchanged) |
| ExecutionDomain | Domain | Materialized activation, from the exact caller (unchanged) |
| Task | Current execution | Explicit function-call Task in slot 2, otherwise the caller (unchanged); also recorded as the control owner |
| DynamicControlState | Task, I/O operation or direct execution | Header control-owner position |
| Receiver | Invocation | Header slot 1 |
| MethodHome | Selected method | Header slot 2 (method calls) |
| ReturnHome | Owning invocation | Header slot 4 |

## 4. Performance and compilation gate

Same-session ABBA hot measurement (6 runs per revision, 60 warmup + 10 steady samples) and cold Tier 1/Tier 2 captures with the existing harness. The machine was not idle during hot sessions, so the minimum is used as the robust indicator.

| Benchmark | Verdict |
|---|---|
| bubble-sort | Equivalent |
| integer-mixing-loop | Equivalent |
| integer-mixing-loop-staged | Equivalent (minimum +0.3%) |
| array-iteration-callback / -for | Within noise; compiled graphs identical to the baseline |
| integer-mixing-closure | Hot equivalent. The Tier 2 IR/code increase (×1.7–2.1) is justified: both inlined call sites target root `a074d09a43f74814`, which fails partial evaluation in the baseline in every run (Tier 1, `OutOfMemoryError: Required array length 1275068416 + 1275068416 is too large`) and compiles with the candidate. |
| method-call | **Accepted regression:** minimum +4.5% (about +1 µs). The Tier 2 graph is equivalent to the baseline (434 vs 430 final nodes). |

**method-call diagnosis:**

| Configuration | Root tier during timing | Call inlined | Minimum, BASE → candidate | Δ minimum |
|---|---|---|---|---|
| A — default | Tier 1 (all steady samples) | No | 24.20 → 25.30 µs | +4.5%, ranges disjoint |
| B — `MultiTier=false` | Single compilation | Yes | 13.16 → 13.29 µs | +1.0%, ranges overlap |

- **Where the cost is:** only on the Tier 1 path where the call is not inlined and the callee's frame-argument array is created. The experiment does not separate the two extra header positions from the other Prelude work on that path.
- **Ruled out:** the moment at which the callee reaches Tier 2 does not explain the gap (+0.95 µs before, +1.12 µs after).
- **Owner decision (2026-12-18):** accepted as the cost of the Prelude and dynamic-control positions, with the same trade-off GraalPy makes with fixed `PArguments` positions.

**Corrections made during the gate**, each re-measured:
- Header validation (`hasCompactHeader`) on the hot preparation path. It produced two `ShortCircuitOrNode` in `method-call` Tier 2.
- A per-call Task type test in the same preparation. It produced an `InstanceOfNode`.
- After both corrections, no node class absent from the baseline remains in that root.

The harness does not expose runtime activation materialization, publication or frame-recovery counters. The plan's "demonstrated reduction" criterion is supported by structural evidence: in the integrated code, the caller-Prelude transport, its stack-walk recovery and the Error-path caller demand no longer exist.

**Validation:**
- Local: focal tests (407, 0 failures, 0 errors) and `make check-all`, PASS.
- Remote: `protos-pr-validation` FULL for the integrated candidate, PASS.

## 5. Deferred work and open owner decisions

Deferred work:
- Materializing an invocation's own activation still recovers its caller.
  - Task, ActorModuleState, ExecutionDomain and ModuleKey outside the header: Phase 3B, after a per-thread state study (GraalPy `PythonThreadState` via `ContextThreadLocal`).
  - Residual caller demand: Phase 7A.
- `sendOne`/`sendOneComposable` and `selectSuper` still use the exact caller, because they need it for the call and the method home, not for Error construction.
- `AppendSpreadSuppliedArgument` Error construction: optional review.
- Harness, outside PLAT084: commit `6cc83dc` is unpublished, and 3 harness tests expect 26 workloads where the catalog has 29.

Open owner decisions (not resolved by this phase; behavior equals the previous `main`):
1. Lexical module origin of Closures created during an execution versus the effective module.
2. Whether the caller of a published Context is observable.
3. Whether the effective Prelude must always come from the Closure.

## 6. Raw evidence

The following are kept on the measurement host and are not published here:
- Gate report: `tmp/AUDITORIA/PLAT084-phase2-gate.md` (§§1–11).
- Logs and results: `protos-benchmarks/results/local/plat084-gate/`, including BGVs `graphs-{base,cand4}-t{1,2}`, the hot folders `same*` and `s11-*`, and the per-section logs.
- Branch audit: `tmp/AUDITORIA/PLAT084_FASE_2_AUDITORIA_DE_RAMA_2026_12_17.md`.
