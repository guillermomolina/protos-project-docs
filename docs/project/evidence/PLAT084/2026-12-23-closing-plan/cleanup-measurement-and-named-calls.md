# PLAT084 closing plan: cleanup, new measurements and named calls

**Date:** 2026-12-23

**Disposition:** two changes integrated into `main` through [PR #1635](https://github.com/protoslang/protos/pull/1635) and [PR #1638](https://github.com/protoslang/protos/pull/1638). PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)) stays open. This record is evidence and follows the [foreign call path record](../2026-12-23-phase3/phase3-foreign-call-path-publication.md), which it does not rewrite.

## 1. Closing plan

On 2026-12-23 the owner approved, in the active interaction, a shorter plan that replaces phases 4 to 10 of the [2026-12-15 plan](../../../decisions/platform/PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md). The architecture decisions of that record are not changed by it.

The original objective, sharing executable code between compatible Contexts, has been met since [PR #1376](https://github.com/protoslang/protos/pull/1376). Much of the remaining plan was done or made obsolete by I217, I218 and PLAT088.

| Step | Work | State |
|---|---|---|
| A | Remove invocation code that production does not use | Integrated, PR #1635 |
| B | Measure again | Done, section 4 |
| C | Optimize only what passes a threshold | C1 integrated, PR #1638; C4 and C3 pending |
| D | Retention check, BUG058 root repeated, final acceptance, closure | Pending |

**Threshold for C:** at least 5 % of a real workload, or at least 10 times slower than the equivalent operation in common use. Each step is measured before and after, and reverted if it does not deliver.

**Not done:** moving the Task and the control owner out of the invocation header. No measured benefit justifies it. It would be reconsidered if a profile attributes at least 5 % of the time to preparing the header.

## 2. Identity

| Item | Cleanup, PR #1635 | Named calls, PR #1638 |
|---|---|---|
| Integrated product | [`30c3bd65838b8c3ea3463dd8111e4d437d6b03d6`](https://github.com/protoslang/protos/commit/30c3bd65838b8c3ea3463dd8111e4d437d6b03d6), `0.4.338-SNAPSHOT` | [`1222f14022052aa7096f233a5b0b3918b9a41cd6`](https://github.com/protoslang/protos/commit/1222f14022052aa7096f233a5b0b3918b9a41cd6), `0.4.341-SNAPSHOT` |
| Validated head | `34b978ee0ec99f3f1409d5fb93aff2bb12a4b181` | `a0d69f6f88fdf9aa8abe512929b45557435d2882` |
| Finalized head | `00a22b3fbbcb60cbd501c80a7c2e7bc3c8779536` | `d4a521b5b84465795cda564bb1055297717dcb6f` |
| Tree, equal in the finalized head and in `main` | `2bca78190f37f195ff01ca1839973fbb73941053` | `5e5b7cedcbe5a737fe259859f4a1dc6aa9bdab00` |
| FULL CI | [51390984907](https://github.com/protoslang/protos/actions/runs/51390984907): 33/33 jobs | [51403127913](https://github.com/protoslang/protos/actions/runs/51403127913): 33/33 jobs |
| Acceptance CI | [51394584456](https://github.com/protoslang/protos/actions/runs/51394584456): success | [51406386813](https://github.com/protoslang/protos/actions/runs/51406386813): success |

Spec impact of both changes: none.

## 3. Cleanup (A)

Production Java: 35 lines added and 845 removed. No speed improvement was expected or measured.

- Header constructors and accessors that only tests used.
- Branches in the call nodes whose two outcomes were identical, and two send helpers without callers.
- The suspended-caller seal and the handling of resumed continuations when recovering a caller. Since I217 a suspended Task keeps its frames on its own thread.

One point comes from reading the code: the lifecycle release driver, the only root that still yields, passes its exact activation to every call. No test was confirmed to cover release in a Process without guest threads.

## 4. New measurements (B)

Commit `34b978ee0`, GraalVM CE 25.6.5.1, JVM. Nanoseconds per iteration including the loop, in forward / reverse case order:

| Case | ns | Equivalent | ns |
|---|---:|---|---:|
| Function call with names | 471 / 477 | Positional | 12.3 / 12.7 |
| Method call with names | 344 / 375 | Positional | 12.0 / 11.9 |
| Array from a rest parameter | 59.0 / 65.6 | Array from parameters | 20.6 / 18.3 |
| Spread arguments | 50.5 / 51.3 | Listed arguments | 27.5 / 28.4 |
| Construction with `init` | 880 / 863 | Object from a function | 109 / 103 |
| `Map.at` | 219 / 228 | Key computation only | 6.7 / 7.3 |

Share of JFR CPU samples, whole run / last 40 % of the time. One run per workload; categories overlap.

| Cost | Desktop | Parser | Verdict |
|---|---:|---:|---|
| C1, named calls | 3.4 / 6.3 % | 0.1 / 0.0 % | Passes: 38 times slower |
| C2, rest | 0.9 / 1.9 % | 0.0 / 0.0 % | Doubtful; review after C1 |
| C2, spread | 2.5 / 5.0 % | 1.2 / 1.4 % | Doubtful; review after C1 |
| C3, activations and frame view | 5.3 / 8.6 % | 13.9 / 16.8 % | Passes |
| C4, generic method selection | 4.9 / 6.7 % | 9.5 / 10.2 % | Passes |
| C5, construction, own cost | not separated / 0.2 % | not separated / 0.6 % | Does not pass |

The cause of the `Map.at` cost was not attributed. It is not part of this plan.

## 5. Named calls (C1)

Every named call used to associate names with parameters, create its activation and enter the callee through a compilation boundary.

- The `CallNamedMethod` operation caches where each argument goes, for up to three definitions per site, and then makes an ordinary direct call.
- An omitted parameter with a default travels as Java `null`, and the callee evaluates the default. An explicit Protos `null` still counts as supplied.
- Invalid associations, a custom `call`, constructions and native callables associate on every call. So do calls that combine names with a spread.
- The presence record in `ProtosActivation` was removed.

**Precedent:** GraalPy `vm-ee-25.6.5.1` (`8315e7d6ba82`), `CreateArgumentsNode`: `ApplyKeywordsNode.applyCached` and `FillDefaultsNode`. Here the callee evaluates its defaults, because they are Protos expressions. The TruffleRuby model, where the callee looks keywords up in a hash, was compared and fits less well: Protos names always map to declared positions.

### Results

JVM, two runs per version in the order before, after, after, before:

| Case, ns per iteration | Before | After |
|---|---:|---:|
| Function call with names | 460 / 444 | 11.5 / 11.6 |
| Method call with names | 422 / 351 | 10.9 / 11.8 |
| Construction with names | 1118 / 1045 | 908 / 818 |
| Function call, positional | 13.8 / 13.5 | 13.2 / 12.5 |
| Method call, positional | 10.9 / 11.1 | 11.7 / 10.9 |
| Object from a function | 104 / 101 | 110 / 109 |

Fixed desktop workload, 117x27 terminal, 240 key events, all accepted:

| Milliseconds per key event | Before | After |
|---|---:|---:|
| Last 80 events | 24.3 / 24.9 | 23.4 / 22.6 |
| All 240 events | 42.0 / 42.7 | 35.6 / 41.2 |

### Limitations

- Creating an object from a function measured about 7 % slower. The cause was not established.
- The measured build predates the final cleanup of this change, which removed the unused presence record. It also predates PERF085 PR #1632 and PR #1636. The integrated version was not measured.
- The machine was not idle: its one-minute load was between 4.3 and 8.6 before the desktop runs.
- Neither Native Image performance nor the parser workload was measured after the change.
- Raw logs, recordings and workload sources are local and not published.

## 6. Local validation (maintainer-executed)

| Check | Result |
|---|---|
| Cleanup, focal | 562 run, 0 failures, 4 skipped; follow-up 41 run, 0 failures |
| Cleanup of caller recovery, focal | 148 run, 0 failures |
| Named calls, focal, before and after merging `45895ea12` | 268 run, 0 failures, both times |
| `make check-all`, for each change, before merging the then-current `main` | PASS, 1629/1629 Protos tests and 40/40 Java smoke tests |

Five tests that only exercised removed code were deleted with owner approval: `fullHeaderProvenanceSplitMatchesGeneralDecision`, `suspensionSealReplacesOnlyPartialCallerProvenance`, `frameLessSuspensionSealKeepsExplicitCallerTaskAndHome`, `callerCannotMutateInstalledPresence` and `oversizedPresenceCannotBeInstalled`.

## 7. Lifecycle

PLAT084 stays OPEN / Ready, not Review. C4 is the next step, then C3; each needs owner approval to start. No new decision, dependency, priority or milestone.
