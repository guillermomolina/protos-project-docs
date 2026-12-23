# PLAT084 Phase 3 continuation: foreign call path

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1607](https://github.com/protoslang/protos/pull/1607). Bounded Phase 3 continuation; it does not close PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)). This record is evidence, not approval. It follows the [send preparation record](phase3-send-preparation-publication.md), which it does not rewrite.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`2957aafab600fafe3c5e4c77bf2e2f11981faf9b`](https://github.com/protoslang/protos/commit/2957aafab600fafe3c5e4c77bf2e2f11981faf9b) (squash of PR #1607), `0.4.323-SNAPSHOT` |
| Substantive commit | `4b26274d22075f6eaf468cc52ed92d2c46f5e69f` |
| Finalized head | `58cab2f37e605c149edeeac44d67977344c9727f`; its tree `fe60a0a1fb1f2af96c272a452045ea14cfe011ed` equals the integrated tree |
| Remote validation | [FULL CI 51269700130](https://github.com/protoslang/protos/actions/runs/51269700130) on the substantive commit: success. [Acceptance CI 51272691802](https://github.com/protoslang/protos/actions/runs/51272691802) on the finalized head: `protos-pr-exhaustive` success |
| Measured commit | local `b999f657c9d75be6b5743a0edc5e9d7279fb091a`, whose patch is identical to the substantive commit (`git patch-id --stable`: `6b5149a52af319aeffe94a4181c99de3ba12f800`) |
| Measurement base | `8e3a30fbe6f47e3fa862b4553dbe939b5e8832ff`, before PLAT088 PR #1600 |

## 2. Problem

Presenting a terminal screen makes several foreign calls for every cell. Each call materialized the invoking activation, even when no callback could observe it. The FFM provider validated the arguments three times and converted them through a stream. `Screen.present` also requested the address of the same reusable storage for every cell and rewrote the complete character array.

## 3. Integrated changes

- `std:interop` `invoke` and the indexed reads and writes of foreign values run as builtin kernels. They materialize the invoking activation only when a Closure crosses as a callback.
- The FFM provider validates the arguments of a native call twice instead of three times, and converts them without a stream.
- `Screen.present` obtains the addresses of its reusable cell storage once per presentation. It writes only the scalars of each cell and their terminator.

The shape of the invocation kernel follows the GraalPy 25.6.5.1 precedent `ForeignExecutableBuiltins.CallNode.doInteropCall`.

Spec impact: none.

## 4. Local validation (maintainer-executed)

| Check | Result |
|---|---|
| Focal test classes | 236 run, 0 failures |
| `make test-protos-foreign` | 175/175, before the stream was removed; not repeated locally afterwards |
| Foreign focal classes, after the stream was removed | 177 run, 0 failures |
| `make check-all`, final code | PASS, including 1628/1628 Protos tests |

## 5. Fixed desktop workload

GraalVM CE 25.6.5.1 on the JVM; 117x26 terminal with three windows; 240 key events alternating insertion and deletion, all accepted. Two runs per version, in the order base, new, new, base. Each run is averaged over its last 120 frames.

| Phase | Base | New | Change |
|---|---:|---:|---:|
| `desktop.handle` | 1.2 ms | 1.2 ms | none |
| `desktop.draw` | 157 ms | 155 ms | within noise |
| `screen.present` | 64 ms | 29 ms | −54 % |
| Total per key event | 222 ms | 185 ms | −17 % |

Averages in microseconds for the last three blocks of 40 frames (`handle` / `draw` / `present`):

| Run | Frames 121–160 | Frames 161–200 | Frames 201–240 |
|---|---|---|---|
| Base 1 | 1176 / 155269 / 64804 | 1157 / 154001 / 64537 | 1152 / 150138 / 63384 |
| New 1 | 1268 / 156701 / 29591 | 1140 / 151681 / 28522 | 1148 / 152158 / 28823 |
| New 2 | 1204 / 153150 / 29159 | 1242 / 162511 / 30412 | 1214 / 152505 / 29116 |
| Base 2 | 1167 / 157914 / 61473 | 1188 / 162567 / 64348 | 1289 / 164379 / 64744 |

## 6. Interactive profiles

One JFR recording per version of a manual session, 62 s each, excluding the first 10 s. The sessions were not identical workloads, and the new one was recorded before the stream was removed. The shares are indicative.

| Share of CPU samples | Base | New |
|---|---:|---:|
| All foreign calls | 17.4 % | 12.1 % |
| `Interop.invoke` | 11.0 % | 9.9 % |
| Foreign member reads | 3.3 % | 0.6 % |
| Foreign indexed writes | 2.9 % | 1.2 % |
| Activation materialization | 5.9 % | 4.6 % |

## 7. Limitations

- Two runs per version of the fixed workload, on one machine.
- Native Image performance was not measured.
- The base predates PLAT088 PR #1600. The combined effect of both changes on `main` was not measured.
- The raw logs, recordings and workload source are local and not published.

## 8. Lifecycle

PLAT084 stays OPEN / Ready. `desktop.draw` did not improve and is now about 84 % of each key event. It is tracked in [PERF086 #1606](https://github.com/protoslang/protos/issues/1606). No new decision, dependency, priority or milestone.
