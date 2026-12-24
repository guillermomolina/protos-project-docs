# PERF085: conditional message operands on the stack — publication and measurements

**Date:** 2026-12-24

**Disposition:** integrated into `main` through [PR #1652](https://github.com/protoslang/protos/pull/1652). This is a partial result: the acceptance of [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) is not met and the Issue stays open. This record is evidence, not approval.

It was written after integration. The measurements and local validation are taken from the Pull Request description; the raw logs were not checked again. The next PERF085 change has its [own record](2026-12-24-stable-call-entries.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`fbaeccccc70021028b81b55d45327f1f8375f8b8`](https://github.com/protoslang/protos/commit/fbaeccccc70021028b81b55d45327f1f8375f8b8), `0.4.349-SNAPSHOT` |
| Parent on `main` | `5d5064b98d28e6b2aa2b3c14591cf96409acbb5e` |
| Substantive head | `9bb71cd9bf68e2922a8f895f4806ba79f91f3856` |
| Finalized head | `bcd367a97bdd1d1657f0ad5de97a0af874a739fe` |
| Validated prospective commit | `09267fb239a6f07338ad9c40a31fc7b30aab1005` |
| Common tree of the validated, finalized and integrated revisions | `19830b3d30ec95f71bad8bf8f70d4df6d7baeab0` |
| FULL validation of the substantive head | [CI 51524899118](https://github.com/protoslang/protos/actions/runs/51524899118): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51528265822](https://github.com/protoslang/protos/actions/runs/51528265822): `protos-pr-exhaustive` successful, verdict `ACCEPTED` |
| Measured "before" version | `3a6cea78f9cbdbb921ae9fc4aebcbe2ebf621d8c` |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Integrated change

A conditional or Boolean operator whose receiver may not be a Boolean has a second branch that sends the ordinary message. That branch kept the selected method and every argument in frame locals of its own, so a function with many conditionals had a very large frame.

These operands now stay on the operand stack until the call consumes them, as in ordinary message sends. Arguments are still evaluated first, in source order, and the method is selected after them.

Spec impact: none. No class or operation was added.

Precedent, from GraalPy: `RootNodeCompiler.emitCall` and `emitGetMethod` hold the receiver of a method call with `beginBindStackValue` and `endBindStackValue`, scoped to the block of the call. The arguments are stack operands of the call operation.

## 3. Measurements

GraalVM CE 25.6.5.1, JVM mode, default compiler options with compilation tracing. Three alternating pairs, one process at a time. The measured function is the JSON `parse` Closure. Compilation figures are medians of the first OSR compilation.

| Measure | Before | After |
|---|---:|---:|
| Frame locals | 313 | 196 |
| Bytecode instructions | 2,373 | 2,160 |
| Final graph nodes | 28,980 | 28,295 |
| Machine code | 200,214 B | 198,467 B |
| Compilation time | 4,740 ms | 4,177 ms |
| JSON parse time, each run | 10,108 / 8,022 / 8,124 ms | 10,511 / 7,479 / 7,426 ms |

- Every compilation after the change was faster than every one before it: 4,120 to 4,222 ms against 4,719 to 4,751 ms.
- No parse-time improvement is claimed. In each version one run was slower because Truffle rejected the first entry into the compiled loop, tracked in [UPSTREAM009 #1649](https://github.com/protoslang/protos/issues/1649).
- A small loop without this kind of conditional did not change.

## 4. Local validation

| Check | Result |
|---|---|
| Focal classes for conditionals, Boolean operators and inline callbacks | 220 tests, 0 failures; a comment was reworded afterwards |
| `make check-all` | PASS |

## 5. Limitations

- The receiver of these conditionals still uses a frame local, because both branches read it.
- Three runs per version, one input and one machine. The integrated revision was not measured.
- Not measured: Native Image, interpreter throughput, and the Markdown and lexer roots.

## 6. Lifecycle

PERF085 stays OPEN / Ready. No new decision, dependency, priority or milestone.
