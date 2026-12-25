# I228 / PLAT089-B — Slow-path callback roots created on first use: publication and validation

Historical, non-normative evidence for [I228 #1730](https://github.com/protoslang/protos/issues/1730), which implements the [PLAT089-B decision](../../decisions/platform/PLAT089_B_DEFERRED_SLOW_PATH_CALLBACK_ROOTS_RATIFIED_2026_12_25.md). It also covers the first change of [PERF089 #1722](https://github.com/protoslang/protos/issues/1722), integrated in the same Pull Request.

## 1. Identity

| Item | Value |
|---|---|
| Pull Request | [#1733](https://github.com/protoslang/protos/pull/1733), merged 2026-12-25 14:43:05 UTC |
| Integrated revision | [`4695bee2b5d05d98753f4ab158719824c3e97d10`](https://github.com/protoslang/protos/commit/4695bee2b5d05d98753f4ab158719824c3e97d10), 0.4.376-SNAPSHOT |
| Parent on `main` | `bff0bc9a165eb41620c27578376b0a7d8ce2dbf4` |
| Substantive head | `3919f6eeee0d1f60163c2c4be675ec79b9782c6c` |
| Finalized head | `84ab1688068296a9f0c21c08baaa5b70bc1102e8` |
| Common tree of the finalized and integrated revisions | `82f7513f9c53663293e6fc1f1cc795a4bc2f63d1` |
| FULL validation of the substantive head | [CI 51799461113](https://github.com/protoslang/protos/actions/runs/51799461113): 34 of 34 jobs successful |
| Acceptance of the finalized head | [CI 51801446847](https://github.com/protoslang/protos/actions/runs/51801446847): `protos-pr-exhaustive` successful |

## 2. Integrated change

- Lowering no longer emits a separate root for each inline callback literal. The first slow-path use lowers it once, under a lock.
- That root reads and writes outer locals through `BytecodeNode.getLocalValue` and `setLocalValue`. When the recorded kind does not match the frame, the read settles on the frame's own kind.
- The unused `LoadDeclarationFrame` operation is removed.
- PERF089, first change: declaration contexts are compared by their distinguishing locals first, and argument forms are checked without streams.

No change to `spec/`, documentation, tutorials or examples: the behavior of programs does not change.

## 3. Measurements

Run by the maintainer on 2026-12-25 on the JVM, on an AMD Ryzen 7 3700X, with the branch based on `218632e036e11443e81c277013142b64a62d664f`. "Before" is that base plus the first PERF089 change.

| | Before | After |
|---|---:|---:|
| Roots for `Scanner.protos` | 7,131 | 13 |
| Instructions for `Scanner.protos` | 370,839 | 2,849 |
| Protos parser import, median [min..max] of 5 processes | 711 ms [619..750] | 352 ms [343..381] |
| Custom `each` on the slow path, warm, mean of 5 processes | 1.53 ms | 1.50 ms |
| Same `each`, first round, mean of 5 processes | 321 ms | 347 ms |

- The two import runs were made at different times. The `each` runs alternated both versions.
- The machine was not idle: the load average was 17 on 16 threads when the final session started. The warm `each` difference is within noise.
- The first round of the custom `each` is about 27 ms slower. The cause was not investigated.

## 4. Local validation

Run by the maintainer.

| Check | Result |
|---|---|
| Focal classes on the final code | 256 tests, 0 failures |
| I115, PERF013 and PERF032 classes, earlier revision | 745 tests, 1 failure, 1 skipped; the failing expectation was corrected and passed |
| I101 and I107 classes and the corrected class, earlier revision | 64 tests, 0 failures, 1 skipped |
| Custom `each` with `CompilationFailureAction=ExitVM` | Completed |
| `make check-all` | PASS, 1629 Protos tests, 0 failures |

The earlier revision read outer locals through `LocalAccessor`. The partial-evaluation guard rejected that access, and it was replaced before publication. Twelve existing assertions expected the slow-path roots to exist in advance; they now expect none.

## 5. Acceptance of I228

| Criterion | Result |
|---|---|
| Lowering `Scanner.protos` emits no slow-path root | Met: 13 roots, one for the module and one for each of 12 ordinary Closures |
| Overrides, non-local return, by-name selection, nested captures and suspension keep their behavior | Met by the existing tests in the FULL validation |
| New tests for nested outer writes, mixed kinds, a Closure that outlives its creator, and concurrent first use | Met |
| Focal tests and `make check-all` | Met |

## 6. Limitations

- The integrated revision contains later changes from `main` and was not measured.
- Reads by a split copy whose recorded kinds differ have no dedicated test.
- Prepared code (I190) must keep emitting these roots in advance.
- PERF089 stays open: a new profile must show whether lowering is still a main import cost.
