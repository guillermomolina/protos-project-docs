# PERF084: numeric results on the operand stack — publication and measurements

**Date:** 2026-12-23

**Disposition:** one change integrated into `main` through [PR #1626](https://github.com/protoslang/protos/pull/1626). [PERF084 #1560](https://github.com/protoslang/protos/issues/1560) stays open: the compiled comparison is not conclusive for all five workloads. This record is evidence, not approval. It follows the [own-invocation return record](2026-12-23-own-invocation-return.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`d84640ec436f79d8846c2952e1101c01bbc7258c`](https://github.com/protoslang/protos/commit/d84640ec436f79d8846c2952e1101c01bbc7258c), `0.4.334-SNAPSHOT` |
| Parent on `main` | `9008e3af1dfd2ef2c46e8b5b6d0448a42ba8674a` |
| Substantive head | `08c0fc92564cab25acb341bc39e6dcc9ca8b99c5` |
| Finalized head | `0e412997c98fda99a68fde21f3f73ab38b63772b` |
| Common tree of the finalized and integrated revisions | `b7b548eed129b50f7089ffffc819d0822478091a` |
| FULL validation of the substantive head | [CI 51350529775](https://github.com/protoslang/protos/actions/runs/51350529775): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51353910662](https://github.com/protoslang/protos/actions/runs/51353910662): `protos-pr-exhaustive` successful |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Problem and change

Each numeric or comparison operation stored its result in a local and answered a status that was always false and was discarded. In most cases another instruction then reloaded the result. The protocol served suspended results, which Task threads (#1564) made impossible.

- **Results.** Arithmetic, bitwise, negation and comparison operations return their value on the operand stack. Primitive fast paths no longer look up the executing bytecode node or store the bytecode index.
- **`/`.** Exact integer quotients have a primitive `long` path. The first inexact quotient rewrites it to the general path.
- **`<`, `<=`, `>`, `>=`.** The operation itself requires a canonical Boolean from a redefined operator. A non-Boolean result still signals `Error`.
- **`div`, `mod`.** The bytecode index is stored only on the slow path.

Spec impact: none.

### Precedent

GraalPy `e70dd261b0bc3aef909009205929986415e9d925` and GraalJS `86e6ac75253305216b40b1b2664443447bd5e1fe`.

| Change | Precedent |
|---|---|
| `+`, `-`, `*` | GraalPy `PyNumberAddFastPathsBase`, `PyNumberSubtractFastPathsBase`, `PyNumberMultiplyFastPathsBase` |
| `/` | GraalJS `JSDivideNode.doInt1` |
| `div`, `mod` | GraalPy `PyNumberFloorDivideNode`, `PyNumberRemainderNode` |
| Orderings | GraalJS `JSLessThanNode.doOverloaded`; Protos validates the result instead of coercing it |
| `==` | GraalPy `PBytecodeDSLRootNode.Eq`; GraalJS `JSEqualNode.doBoolean` |
| Negation, bitwise and shifts | GraalPy `PyNumberNegativeNode`, `PyNumberAndFastPathsBase`, `PyNumberRshiftFastPathsBase` |

## 3. Measurements

GraalVM CE 25.6.5.1, JVM, one machine (AMD Ryzen 7 3700X), `protos-benchmarks` `a6fa7be5836af3dd392cb153820fd883eec2eeda`, correctness PASS in every run. "Before" is `c6e6c3c03142ae9304e372128594ac7744e1bd15` and "after" is its direct child `f9f8d50aa4da770f32caa2844149f9bd99aa1ff4`. The integrated revision, which also contains #1624, was not measured.

Values are ns per call, one per process.

### 3.1 Interpreter only

`-Dpolyglot.engine.Compilation=false`, three processes, host idle:

| Workload | Before | After | Medians |
|---|---|---|---:|
| `integer-loop` | 55,340 / 57,780 / 56,980 | 38,110 / 39,790 / 37,580 | −33 % |
| `integer-switch` | 218,930 / 246,990 / 206,000 | 154,430 / 158,330 / 177,160 | −28 % |
| `method-call` | 299,090 / 220,460 / 274,110 | 241,460 / 214,030 / 228,320 | −17 % |
| `bubble-sort` | 797,940 / 728,561 / 778,330 | 399,980 / 401,181 / 400,440 | −49 % |

The `method-call` ranges overlap; the other three do not.

`factorial` has no loop and shows no clear change. Over twelve processes each it ranges from 6,310 to 8,590 before and from 5,300 to 9,480 after. Three of the eight series were taken with the host busy.

### 3.2 Compiled, reference policy

10,000 warmup calls, three processes, host idle:

| Workload | Before | After |
|---|---|---|
| `integer-loop` | 720 / 730 / 870 | 810 / 910 / 780 |
| `integer-switch` | 1,400 / 1,410 / 1,370 | 1,470 / 1,880 / 1,400 |
| `method-call` | 970 / 1,030 / 1,680 | 750 / 720 / 740 |
| `bubble-sort` | 2,260 / 3,820 / 3,880 | 3,250 / 2,300 / 3,350 |
| `factorial` | 780 / 780 / 770 | 740 / 1,070 / 2,200 |

`factorial`, `integer-loop` and `bubble-sort` were repeated in three more rounds, some of them with the host busy. Counting all twelve processes, `factorial` exceeded 1,000 ns in one process before and in six after.

Compilation traces of 16 further `factorial` processes, eight per version, show two states. The five fast processes had compiled the host entry (`Value.execute`) before the samples were taken; the eleven slow ones had not. Three of the eleven were "before" processes.

### 3.3 Compiled, long warmup

100,000 warmup calls (local harness commit, not published), eight processes, **host busy** in all six series (1.4 to 2.7 foreign CPUs):

| Workload | Before: median (range) | After: median (range) |
|---|---:|---:|
| `factorial` | 190 (150–230) | 160 (130–250) |
| `integer-loop` | 310 (300–510) | 345 (300–510) |
| `bubble-sort` | 2,575 (1,810–2,720) | 2,090 (1,780–2,830) |

The ranges overlap for every workload, so no steady-state regression is visible. The busy host makes this a diagnostic result and not a reference timing.

### 3.4 Correction to the pull request

The description of #1626 says that the host was idle for all measurements. That holds for the interpreter table and the reference-policy table, but not for the traces, the long-warmup series and part of the repetitions.

## 4. Local validation

| Check | Result |
|---|---|
| 16 focal Java classes | 411 tests, 0 failures, 2 skipped by existing assumptions |
| `make check-local-accessor-pe`, `make check-bytecode-api-pe` | PASS |
| `make check-all` on the branch merged with `9008e3af1` | PASS |

## 5. Limitations

- Why `factorial` more often misses the compilation of the host entry under the reference warmup is not established.
- One `bubble-sort` process of twelve measured 16,590 ns after the change. It was not traced and did not recur with the long warmup.
- `integer-switch` and `method-call` were not repeated with the long warmup.
- Native Image timing, startup and cold calls were not measured.
- The full harness output is local. The samples above are its per-process results.

## 6. Lifecycle

PERF084 stays OPEN / Ready. Outstanding: a compiled comparison on an idle host that settles whether the reference-warmup difference in `factorial` is a regression. No new decision, dependency, priority or milestone.
