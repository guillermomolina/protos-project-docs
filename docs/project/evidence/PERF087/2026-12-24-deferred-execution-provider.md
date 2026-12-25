# PERF087: default process provider loaded on first use — publication and measurements

**Date:** 2026-12-24

**Disposition:** integrated into `main` through [PR #1712](https://github.com/protoslang/protos/pull/1712). The acceptance of [PERF087 #1706](https://github.com/protoslang/protos/issues/1706) is met. This record is evidence, not approval. The behavior was approved in [D320-A](../../decisions/tooling/D320_A_DEFERRED_DEFAULT_EXECUTION_PROVIDER_RATIFIED_2026_12_24.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`6ffd5106b22d19d5460541f73b43fbfd27c2e4a7`](https://github.com/protoslang/protos/commit/6ffd5106b22d19d5460541f73b43fbfd27c2e4a7), `0.4.364-SNAPSHOT` |
| Parent on `main` | `9e116659b941ee82227f5f94588a97e93be34b60` |
| Substantive head | `03184c677c4958b56de7d889bf3181cb3b7ecde5` |
| Finalized head | `1edcbf19284870b8c5e1e85164941bf72f4efa7e` |
| Common tree of the finalized and integrated revisions | `14f135d61f157830feb941073c3955cf0baedd03` |
| FULL validation of the substantive head | [CI 51651110660](https://github.com/protoslang/protos/actions/runs/51651110660): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51653264932](https://github.com/protoslang/protos/actions/runs/51653264932): `protos-pr-exhaustive` successful |
| Specification revision | 0.1.540 |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Integrated change

- A default `execution` loads its native process provider at the first `execution.start`. If the load fails, that `start` fails with `IOError` and the next one tries again.
- `--allow-execution` still loads it before the program starts.
- A system without the provider now omits a default `execution`, with a notice on standard error, and the program starts.

**Precedent:** GraalPy at `6ae52304c75be9f855c3fcc407458c161bbcd38a` loads its native POSIX library on the first native call (`ensureLibrary()` in `GenerateNativeDowncallsProcessor`).

## 3. Measurements

### 3.1 Method

Whole process, `print("hello")`, one process at a time in rotated order. GraalVM CE 25.6.5.1, Linux, AMD Ryzen 7 3700X. Tables come from separate sessions, so compare them only within a table.

### 3.2 Attribution before the change

0.4.358-SNAPSHOT, JVM, 15 processes per variant.

| Variant | Median | Against `--restricted` | Loaded classes |
|---|---:|---:|---:|
| `--restricted` | 894.3 ms | – | 4112 |
| Default | 947.1 ms | +52.8 ms | 4574 |
| Only `execution` | 935.3 ms | +41.0 ms | 4465 |
| Only `filesystem` | 900.7 ms | +6.3 ms | 4182 |
| Only `network`, `resolver`, `entropy`, `clock` or `timing` | 881.4 to 891.1 ms | −12.9 to −3.2 ms | 4110 to 4119 |
| Every default except `execution` | 900.7 ms | +6.4 ms | 4220 |

### 3.3 Same build, new default against loading at startup

"At startup" lists the same seven capabilities explicitly. That still loads the provider before the program, as the default did before the change. Differences are medians of the paired differences.

| | JVM median, 40 rounds | JVM against `--restricted` | Native median, 100 rounds | Native against `--restricted` |
|---|---:|---:|---:|---:|
| `--restricted` | 886.6 ms | – | 29.5 ms | – |
| Default | 898.1 ms | +11.2 ms | 29.7 ms | +0.3 ms |
| At startup | 954.6 ms | +66.4 ms | 31.0 ms | +1.7 ms |

The default grant also launched `/bin/true` on both the JVM and Native.

### 3.4 Remaining difference

The remaining 11 ms on the JVM were not attributed to one capability. In a third run, after the change, each of the others measured between 3 and 21 ms above `--restricted`, within noise. The default loads 118 more classes than `--restricted`, down from 462. `filesystem` alone loads 75.

## 4. Local validation

Run by the maintainer.

| Check | Result |
|---|---|
| Ten focal classes | 246 tests, 245 passed |
| `ProtosCliDefaultGrantsTest` after correcting the failing new test | 15 tests, 0 failures |
| `make check-all` | PASS, 1629 Protos tests, 0 failures |
| `make build-native` | PASS |

The failing test expected exit status 1 when `--allow-execution` cannot load the provider. The CLI exits with 70, which is a defect older than this change by source reading: [BUG071 #1713](https://github.com/protoslang/protos/issues/1713).

## 5. Limitations

- The local runs used the change on top of `a9af2c79c21f945f46827878bad854654184e16c`. The integrated revision also contains [PR #1689](https://github.com/protoslang/protos/pull/1689) and was not measured.
- "At startup" stands in for the previous default. The previous revision was not measured in the same session.
- One machine. The raw logs are not published.
- `make test-native` was not run locally.
