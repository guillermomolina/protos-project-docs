# PLAT084 closing plan: final acceptance review (D2, D4)

**Date:** 2026-12-24

**Disposition:** every step of the closing plan approved on 2026-12-23 is done or was discarded with a reason. Closing PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)) is the owner's decision and is recorded in the Issue, not here. This review follows the [plan](cleanup-measurement-and-named-calls.md), [method selection](method-selection.md) and [frame retention](frame-retention-and-closing-checks.md) records, which it does not rewrite.

## 1. Closing plan

| Step | Result | Integrated revision |
|---|---|---|
| A, cleanup | [PR #1635](https://github.com/protoslang/protos/pull/1635) | `30c3bd65838b8c3ea3463dd8111e4d437d6b03d6` |
| B, new measurements | Done at `34b978ee0`, JVM only | Not applicable |
| C1, named calls | [PR #1638](https://github.com/protoslang/protos/pull/1638) | `1222f14022052aa7096f233a5b0b3918b9a41cd6` |
| C2, rest and spread | Discarded with owner approval | Not applicable |
| C3, frame retention | [PR #1650](https://github.com/protoslang/protos/pull/1650) | `a742d4ea0f53d2e8c00ac71a0b106bbd3944df49` |
| C4, method selection | [PR #1646](https://github.com/protoslang/protos/pull/1646) | `9d4121fc8c4b6c02db233638e7d232f9a2d4d9da` |
| C5, construction with `init` | Below the threshold | Not applicable |
| D1, closed Contexts | [PR #1653](https://github.com/protoslang/protos/pull/1653) | `5d5064b98d28e6b2aa2b3c14591cf96409acbb5e` |
| D2, strict audit | BUG058 [#1543](https://github.com/protoslang/protos/issues/1543), [PR #1658](https://github.com/protoslang/protos/pull/1658) | `24774214ab4def158051d44e143748377f04d297` |
| D3, PERF079 | [#1443](https://github.com/protoslang/protos/issues/1443) closed as resolved by [PR #1572](https://github.com/protoslang/protos/pull/1572) | `053e51e88b8dae66403a7ff3f25799f989dfda9d` |

## 2. Original objective

| Requirement | State |
|---|---|
| Compatible Contexts share executable code | Met by PLAT084-C, [PR #1376](https://github.com/protoslang/protos/pull/1376), `dee986a1ab492a864aef7fa5c55f5e6bf5927b4e` |
| Guest state stays local to each Context | Checked by `ProtosSharedEngineExecutableOwnershipTest` |
| No retention after a Context closes | Checked by `ProtosClosedContextRetentionTest`, on the JVM |
| Distinct Engines and incompatible options do not share | Checked by `ProtosSharedEngineExecutableOwnershipTest` |
| Strict compilation audit in SYNC and BACKGROUND | Both pass, 175/175 cases, with the limits in section 3 |
| Complete remote validation | FULL CI 33/33 for the five product PRs of the plan and for PR #1658 |

The strict audit results are in the [BUG058 record](../../BUG058/BUG058_STRICT_SYNC_AUDIT_DIAGNOSIS_AND_CLOSURE_2026_12_24.md).

## 3. What was not done

- The original 81-case strict selection was not run again: its file list was not available. The owner accepted the 175-case selection in its place for BUG058 on 2026-12-24.
- The strict audit ran on the branch of PR #1658 before its final rebase, not on the integrated revision. It is not part of CI.
- C1, C3 and C4 were measured one by one on the JVM. Their combined effect, Native Image performance and memory use were not measured.
- Some small parser cases became slower with C3 and C4. The cause was not investigated.
- Removing Task and dynamic control from the invocation header was rejected in the closing plan because no benefit had been measured.

## 4. Work that continues elsewhere

- **PERF085 [#1576](https://github.com/protoslang/protos/issues/1576):** compiled code size and discarded compilations. This includes hot loops whose frame is still retained because their scope escapes, which PR #1650 does not change by design. [PR #1663](https://github.com/protoslang/protos/pull/1663) already corrects discarded compilations caused by callees that ask for their caller.
- **I190 [#1249](https://github.com/protoslang/protos/issues/1249) and PLAT083 [#1241](https://github.com/protoslang/protos/issues/1241):** keep their own contracts and lifecycle.
- **BUG044 [#1225](https://github.com/protoslang/protos/issues/1225):** stays open and independent.

Spec impact: none. No new decision, dependency, priority or milestone.
