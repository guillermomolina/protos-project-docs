# PERF086 — Prelude reads and module reads in object bodies

**Date:** 2026-12-23

**Disposition:** two changes integrated into `main` through [PR #1613](https://github.com/protoslang/protos/pull/1613) and [PR #1614](https://github.com/protoslang/protos/pull/1614). [PERF086 #1606](https://github.com/protoslang/protos/issues/1606) stays open. This record is evidence, not approval.

## 1. Identity

| Item | PR #1613, prelude reads | PR #1614, module reads in object bodies |
|---|---|---|
| Integrated product | [`fd7b0f5d`](https://github.com/protoslang/protos/commit/fd7b0f5ddea5735ee2c9d454fb3db9b3c9e42423), `0.4.326-SNAPSHOT` | [`4785bf4b`](https://github.com/protoslang/protos/commit/4785bf4b6290ccec01d898b936e83f358b24dfae), `0.4.327-SNAPSHOT` |
| Parent on `main` | `8b8d889d531e4392ef49c16bd73b538231331e93` | `fd7b0f5ddea5735ee2c9d454fb3db9b3c9e42423` |
| Substantive head | `1aece71bcb0c0fb02d3b2166a554653fbf4f0c7e` | `cb1bdd5356b696804248f173e5c8dd765ac60ace` |
| Finalized head | `242ae3ea9562cc149bf7f6e96fc37b0d0f496b7a` | `a6dd5d3f54b8327b0ac062c840d6d257db777c64` |
| Finalized tree, equal to the integrated tree | `49ecaff2da7053f880b8f65df7b32f6ddc2d2c9f` | `c60594e3cdb0e967dcfdf92a3912229163b3164e` |
| FULL validation of the substantive head | [CI 51283805286](https://github.com/protoslang/protos/actions/runs/51283805286): 33 of 33 jobs successful | [CI 51296341452](https://github.com/protoslang/protos/actions/runs/51296341452): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51296022143](https://github.com/protoslang/protos/actions/runs/51296022143): `protos-pr-exhaustive` successful | [CI 51298982372](https://github.com/protoslang/protos/actions/runs/51298982372): `protos-pr-exhaustive` successful |

The other suite jobs of both acceptance runs were skipped and are not new test executions.

## 2. Integrated changes

- **Prelude reads.** On a shared Engine, as the CLI uses, a prelude name such as `Array` was looked up by name behind a `@TruffleBoundary` on every read. `ProtosLexicalSelectionNode` now reads any scope whose slots are its own properties through its existing cached property node. Nearer scopes are still checked on every read.
- **Module reads in object bodies.** In `{ kind: NAME }`, a module name always took the general lookup. The new operation `LoadMemberOrGlobal` reads the member of the object under construction while it is present, otherwise the module binding, and only when both are absent the general lookup. This extends the [PLAT088 decision](../../decisions/platform/PLAT088_B_MEMBER_OR_ENCLOSING_READ_RATIFIED_2026_12_23.md) with [owner approval](https://github.com/protoslang/protos/issues/1588#issuecomment-7987702762).

Precedent, both from GraalPy `vm-ee-25.6.5.1`: `ReadGlobalOrBuiltinNode.readBuiltinFromStorage` with `ReadBuiltinNode`, and `PBytecodeDSLRootNode.LoadFromDictOrGlobals`.

Spec impact: none.

## 3. Method

- GraalVM CE 25.6.5.1, JVM mode, FFM provider for the desktop.
- The baseline of every comparison is [`2957aafa`](https://github.com/protoslang/protos/commit/2957aafab), 0.4.323-SNAPSHOT. The commits between it and the parents of the two branches (#1608 and #1609) change no production Java.
- Each candidate was built from its own branch before commit, on `main` without the other change.
- Runs alternate versions. The order is shown by the run numbers.
- Desktop workload: three overlapping editor windows, 117x26 terminal, 240 alternating insert and backspace events, all accepted. Each event is followed by one `draw` and one `present`. The tables average the last 120 frames.

## 4. Reduced reads

Two runs per version. Each case repeats its operation 50 times per call, or 10 times in straight-line code. Values include the loop.

| Operation | Baseline | Candidate |
|---|---:|---:|
| Prelude name, in a loop (#1613) | 71.3 and 71.6 ns | 3.6 and 3.9 ns |
| Prelude name, straight-line code (#1613) | 74.6 and 74.0 ns | 3.1 and 3.1 ns |
| `{ held: MODULE_NAME }` (#1614) | 118.2 and 113.0 ns | 26.7 and 26.6 ns |
| `{ held: parameter }`, for reference (#1614) | 27.5 and 27.9 ns | 28.7 and 29.0 ns |

## 5. Desktop

Milliseconds per key press.

**PR #1613:**

| Run | Version | `handle` | `draw` | `present` | Total |
|---|---|---:|---:|---:|---:|
| 1 | baseline | 1.0 | 130.3 | 28.9 | 160.2 |
| 2 | candidate | 1.0 | 116.5 | 28.8 | 146.3 |
| 3 | candidate | 1.0 | 113.6 | 27.4 | 142.0 |
| 4 | baseline | 1.0 | 129.4 | 28.4 | 158.8 |

Average `draw`: 129.9 to 115.1 ms (−11 %). Average total: 159.5 to 144.1 ms (−10 %).

**PR #1614, accepted set:**

| Run | Version | `handle` | `draw` | `present` | Total |
|---|---|---:|---:|---:|---:|
| 1 | baseline | 1.0 | 129.3 | 28.4 | 158.7 |
| 2 | candidate | 1.0 | 114.1 | 29.3 | 144.4 |
| 3 | candidate | 1.0 | 116.4 | 28.9 | 146.3 |
| 4 | baseline | 1.0 | 130.0 | 28.8 | 159.8 |
| 5 | baseline | 1.0 | 125.9 | 28.7 | 155.6 |
| 6 | candidate | 1.0 | 112.6 | 28.8 | 142.4 |

Average `draw`: 128.4 to 114.3 ms (−11 %). Average total: 158.0 to 144.4 ms (−9 %).

**PR #1614, earlier set, discarded as inconclusive:**

| Run | Version | `handle` | `draw` | `present` | Total |
|---|---|---:|---:|---:|---:|
| 1 | baseline | 1.0 | 130.1 | 29.4 | 160.5 |
| 2 | candidate | 1.4 | 147.7 | 37.3 | 186.4 |
| 3 | candidate | 1.0 | 116.7 | 29.0 | 146.7 |
| 4 | baseline | 1.1 | 134.0 | 29.4 | 164.5 |

Run 2 was slower in every phase. Other load on the machine is suspected but was not established. It did not recur in the three candidate runs of the accepted set.

## 6. Validation

| Check | PR #1613 | PR #1614 |
|---|---|---|
| Focal tests | 117 run, 0 failures | 491 run, 0 failures |
| `make check-all` | PASS, including 1628/1628 Protos tests | PASS, including 1628/1628 Protos tests |

PR #1614 updates the generated BCI guard baseline. It gains two proven entries for the new operation. One entry leaves it because the generator moved `IS_STRUCTURED_ENSURE_` to its secondary dispatch method.

## 7. Limitations

- The combined effect of both changes was not measured. The two reductions must not be added.
- One workload and one machine. The raw logs are local and not published.
- Native Image performance, startup, compiled size and the bubble-sort reference were not measured.
- The profile taken before the changes attributed about 5 % of samples to each cause. The measured reductions are larger, and the difference is not explained.

## 8. Earlier finding

Named-argument calls, the first suspect of the issue, are not a material cause of `draw`: 2.1 % of samples directly, with 7.5 % as an upper bound. The [measurement](https://github.com/protoslang/protos/issues/1606#issuecomment-7984115059) used an 87x26 terminal and cannot be compared with the tables above.

## 9. Lifecycle

PERF086 stays open for the attribution of repeated library work in `protos/lib/ui/terminal/internal` and for the acceptance measurements listed in section 7. PLAT088 stays closed. No normative change, priority or milestone.
