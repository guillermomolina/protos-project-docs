# PLAT084 Phase 3 (invocation, ABI and dispatch): publication, results and desktop profile

**Date:** 2026-12-22

**Disposition:** Phase 3 work integrated into `main` through [PR #1574](https://github.com/guillermomolina/protos/pull/1574).
- Only one change has a measurable effect on the terminal desktop: the monitor-free dynamic-control owner read (§5).
- The other changes simplify the send path without a measurable size or speed change on the measured root.
- This record is evidence, not approval. It follows the [Phase 3 inventory and plan](../2026-12-21-phase3/phase3-send-path-inventory-and-plan.md), which it does not rewrite.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`c9999d20d981dcc367fd087388035595f258d47a`](https://github.com/guillermomolina/protos/commit/c9999d20d981dcc367fd087388035595f258d47a) (squash of PR #1574), `0.4.308-SNAPSHOT` |
| PR commits | `ef5dc9487`, `76162f450`, `7c63a4955`, `267a08bd5`; finalization `1424862af` |
| Remote validation | [FULL CI 50972005201](https://github.com/guillermomolina/protos/actions/runs/50972005201) on `267a08bd5`: success. [Acceptance 50974723783](https://github.com/guillermomolina/protos/actions/runs/50974723783) on `1424862af`: success. `protos-pr-exhaustive`: success |
| Runtime | GraalVM CE 25.6.5.1, JVM mode |
| Workload | `protos/examples/terminal/desktop.protos` with the FFM provider, interactive use |

## 2. Integrated changes

| Change | Precedent |
|---|---|
| Separate builtin and source direct invocation shapes | GraalPy `CallDispatchers.SimpleDirectInvokeNode` / `FunctionDirectInvokeNode` (graal-25.6.5.1, `8315e7d6`) |
| Bound methods dispatch straight to the cache of their callable's kind. A raw source Closure in method role goes straight to `FunctionCachedCallNode` | GraalPy `CallNode.builtinMethodCall` |
| `Call*Method` operations keep their identity cache and delegate everything else to `CallNode`. Only source overflow evicts the identity entries | GraalPy Bytecode DSL `CallNilaryMethod` / `CallVarargsMethod`; GraalJS `JSFunctionCallNode` cache chain (graal-25.6.5.1, `0d3eadf1`) |
| Structured classification decided once per builtin root from its declaration | GraalJS builtin cache-node selection per `JSFunctionData` |
| No repeated publication-phase guard in the target-keyed function cache | GraalPy `FunctionCachedInvokeNode.callFunctionCachedCt` |
| Builtin roots complete the return home they own. Source Closures keep call-site completion because PLAT070 unwinds the non-local return out of the Bytecode DSL root | TruffleRuby completes returns in the callee root |
| `std:interop` `readMember` kernel reading its operands and owning Core from the frame | Existing Protos builtin kernels |
| Monitor-free, boundary-free read of the caller's dynamic-control owner | TruffleRuby `RubyThread.getCurrentFiber()` (`3fd2a83e`) |

Spec impact: none.

## 3. Results per batch

Root `ffi/module.protos` `4224+63`, compiled alone with `CompileOnly=ffi/module.protos`.

| State | Tier 1 code | Tier 2 code | Tier 2 IR |
|---|---|---|---|
| Before (I218) | 30,596 B | 107,842 B | 9,835 / 21,986 |
| After batch A | 30,823 B | 107,698 B | 9,812 / 22,004 |

Batches A and C did not change compiled size or the desktop experience.

A `TraceMethodExpansion` attribution with `TrackNodeSourcePosition` (8,061 attributed Tier 2 nodes) breaks the root down as follows:

| Area | Share of nodes |
|---|---|
| Call preparation (`ProtosFrameArguments`, Task, ReturnHome) | 29.1 % |
| Numerics inlined from callees | 29.1 % |
| Indexing / Array | 8.6 % |
| Object model / lookup | 7.3 % |

### Steps not done

| Step | Reason |
|---|---|
| Spread copied once | GraalPy `CallVarargsMethod` makes the same two copies |
| `GetMethod` without `ProtosBoundMethod` | Changes every `Call*Method` operand and the lowerer; partial escape analysis already removes the allocation |
| Effective Prelude from the Context | Implemented, failed `ProtosStandardValueEachIterationTest`, and reverted. One Truffle Context can host several independently bootstrapped Cores; 434 test files do so. The realm is the Core, not the Context |
| Task and dynamic-control owner in thread state | About 25 explicit owner entry points, with cancellation and `ensure` risk |
| Smaller header | Depends on the Task step |
| `invoke` kernel | `invoke` exports guest callbacks that need the invoking activation |
| Call-entry cost | Not attributed |

**Approval provenance.** The owner approved the Context-Prelude rule on 2026-12-22. That approval was given on the agent's false premise of one Prelude per Context. The rule was therefore not applied, and builtins keep the caller's effective Prelude.

## 4. Desktop profile (baseline, `76162f450`)

JFR `settings=profile`, 117 s, 3,580 samples on the guest thread. Each sample is classified by its first `JIT compiled` or `Interpreted` frame.

### 4.1 Startup and steady state

| Phase | Breakdown |
|---|---|
| Startup (first 10 s) | 31 % parsing/lowering, 33 % interpreter |
| Steady state (3,040 samples) | 46.6 % compiled guest code, 51.1 % runtime outside compiled code, 2.3 % interpreter |

Compilation over the session:
- 540 completed compilations (404 Tier 1, 136 Tier 2).
- 164,635 ms of compiler time, longest single compilation 6,006 ms.
- Five Tier 1 roots fail with `code is too large`. All are large UI closures of 3,434 to 10,743 source characters:
  - `Structure.protos` 3645+10743
  - `DesktopMenu.protos` 16222+7745
  - `DesktopComposition.protos` 5165+5650 and 11231+3434
  - `EditorPresentation.protos` 26929+3529

### 4.2 Steady-state inclusive shares

| Cause | Share |
|---|---|
| `ProtosForeignInteropFacility.invoke` (only 2.9 % is the native downcall) | 11.2 % |
| Activation materialization | 6.6 % |
| Lexical selection reads | 5.3 % |
| Generic `GetMethod` selection (`doOtherGeneral`) | 4.3 % |
| `activationControlOwner` (monitor + boundary) | 3.6 % |
| `LoadRestArguments` | 3.4 % |
| `ProtosForeignProjectedOperations.atPut` | 2.5 % |

### 4.3 Who triggers the main costs

**Activation materialization (193 samples):**

| Caller | Samples |
|---|---|
| Builtin roots without a kernel (mostly `Interop.invoke`) | 105 |
| `prepareCallerForBuiltin` | 31 |
| `prepareInvocationTask` | 29 |
| `prepareCallerForCallee` | 23 |

**Builtin bodies through `executeNative` (507 samples):**

| Body | Samples |
|---|---|
| `Interop.invoke` | 362 |
| `ProjectedOperations.atPut` | 76 |
| `Object.freeze` | 25 |

## 5. Follow-up measurement: monitor-free owner read (`267a08bd5`)

Same command as the baseline, 101 s session, 1,295 steady-state samples.

| Steady state | Baseline | Follow-up |
|---|---|---|
| Compiled guest code | 46.6 % | 49.2 % |
| Runtime outside compiled code | 51.1 % | 46.3 % |
| `activationControlOwner` | 3.6 % (110) | 0.0 % (0) |
| `prepareExecutionAuthorities` | 6.9 % (209) | 0.5 % (6) |
| `Interop.invoke` | 11.2 % | 13.6 % |
| Activation materialization | 6.6 % | 5.2 % |
| Lexical selection reads | 5.3 % | 5.1 % |
| Generic `GetMethod` | 4.3 % | 3.2 % |
| `LoadRestArguments` | 3.4 % | 3.0 % |

- **Target removed.** The owner read disappears from the profile.
- **Effect wider than the target.** Without the boundary, the whole of `prepareExecutionAuthorities` compiles into call preparation.
- **Other causes are unchanged within sampling margin.**
- **Caveats:** the interactive workloads differ, and the follow-up session had less activity. This supports "cost removed", not an elapsed-time speedup figure.

## 6. Validation

| Change | Local validation |
|---|---|
| Batch A | Focal 497 tests after reported fixes; BCI/PE baseline updated for renamed quickened handlers (risk 0, unknown 0); `make check-all` with all guards, 40/40 Java smoke and 1,628/1,628 Protos |
| Return home and `readMember` | Focal dispatch, ReturnHome and `each` classes; 120 foreign interop/provider/boundary tests; `make test-protos-lib LIB=ffi` 11/11 |
| Owner read | Focal Task, actor, cancellation, `ensure` and header classes; `make check-all` |

PR CI run [50968618651](https://github.com/guillermomolina/protos/actions/runs/50968618651) failed in three tests before the final head:
- **Kernel count:** 18 → 19 after the new kernel. Test updated.
- **Specialization bits:** generated bit positions shifted. Test updated.
- **Filesystem bounded-read timeout in a parallel lane:** passed in isolation (110/110) and did not recur in FULL CI 50972005201.

## 7. Raw evidence

Kept on the measurement host, not published:
- Compilation trace and expansion logs: `/tmp/i115-logs/i218-c4-send-ast.log`, `plat084-p3a-send-ast.log`, `plat084-p3a-expansion.log`.
- JFR recordings: `desktop-diag.jfr`, `desktop-diag-long.jfr`, `desktop-diag-owner.jfr`, with their compile logs.
- Local report: `tmp/AUDITORIA/PLAT084-phase3-desktop-profile.md`.

## 8. Next candidates (proposals, none approved)

Each candidate is to be measured with the same JFR method before and after.

1. The FFI call path: `Interop.invoke`, argument export, admission, and the activation it requires.
2. Generic `GetMethod` selection: identify the receiver family reaching `doOtherGeneral`.
3. `LoadRestArguments`.
4. Lexical selection reads.
5. Startup parsing/lowering and the five large UI roots that never install.
