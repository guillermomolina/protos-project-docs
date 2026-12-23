# PLAT084 Phase 3 continuation: preparation of each message send

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1598](https://github.com/protoslang/protos/pull/1598). Bounded Phase 3 continuation; it does not close PLAT084 ([#1366](https://github.com/protoslang/protos/issues/1366)). This record is evidence, not approval. It follows the [caller materialization record](../2026-12-22-phase3/phase3-caller-materialization-publication.md), which it does not rewrite.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`8e3a30fbe6f47e3fa862b4553dbe939b5e8832ff`](https://github.com/protoslang/protos/commit/8e3a30fbe6f47e3fa862b4553dbe939b5e8832ff) (squash of PR #1598), `0.4.320-SNAPSHOT` |
| Substantive commit | `f6ae743ebdabcd42922704837ee11b25051fff5a` |
| Finalized head | `55f132778ab90817af2f8ac839043c53040407c5`; its tree `497af7383717fb446b669f2ced684c895ff234f6` equals the integrated tree |
| Remote validation | [FULL CI 51252863311](https://github.com/protoslang/protos/actions/runs/51252863311) on the substantive commit: success. [Acceptance CI 51255286880](https://github.com/protoslang/protos/actions/runs/51255286880) on the finalized head: `protos-pr-exhaustive` success |
| Measured commit | local `4dcf0237e98393593a941c54de04f7fe513df3c2`, whose patch is identical to the substantive commit (`git patch-id --stable`: `b81fc32afd70a04a11427ec001c723e11ae6fd87`) |
| Measurement base | `3ce82af2e61bcd59bc605363c0516e2c2c064b4c`, before PERF085 PR #1595 |

## 2. Problem

[PERF085 #1576](https://github.com/protoslang/protos/issues/1576) attributed about 24 % of the IR of `Blocks.protos` `2871+19156` and about 38 % of `Scanner.protos` `2553+9554` to message-send handlers. The cost was repeated at every call site, mainly in `prepareExecutionAuthorities`, `dynamicControlOwnerForRuntime`, `classifyReturnHome`, `effectivePrelude` and activation reads.

## 3. Integrated changes

- An activation keeps one dynamic-control owner field instead of four mutually exclusive ones.
- Header position 5 always carries the effective Prelude and is its only source.
- A call site reads its caller once for the Prelude, control owner and inherited Task.
- ReturnHome selection uses the constant callee root.
- CallTarget-keyed and template-keyed source calls compile one invocation route instead of three.
- Only builtin roots declared for Integer arithmetic test for a canonical arithmetic body.

Spec impact: none.

## 4. Local validation (maintainer-executed)

| Check | Result |
|---|---|
| Focal test classes | 561 run, 0 failures, 0 errors, 1 skipped |
| `make check-all` | PASS: PE and BCI guards, BCI compilation check, Native runtime compilation check, 40/40 Java smoke, 1628/1628 Protos tests |

## 5. Compiled size

Two workloads (lexer and Markdown), one run of each version, JVM. Sums cover the first compilation of every root compiled in both versions.

| Workload, tier (roots) | IR nodes after partial evaluation | Final IR nodes | Machine code (bytes) | Compile time |
|---|---:|---:|---:|---:|
| Lexer, Tier 1 (51) | 140,389 → 98,618 (−29.8 %) | 302,144 → 201,088 (−33.4 %) | 1,636,122 → 1,112,007 (−32.0 %) | −20.9 % |
| Lexer, Tier 2 (30) | 114,491 → 91,625 (−20.0 %) | 181,980 → 159,339 (−12.4 %) | 874,142 → 772,336 (−11.6 %) | −4.3 % |
| Markdown, Tier 1 (85) | 422,834 → 341,147 (−19.3 %) | 1,003,948 → 686,065 (−31.7 %) | 6,090,375 → 4,354,982 (−28.5 %) | −22.5 % |
| Markdown, Tier 2 (8) | 51,104 → 40,609 (−20.5 %) | 98,637 → 71,229 (−27.8 %) | 628,038 → 469,895 (−25.2 %) | −29.3 % |

The median root code size fell 21.8 % (lexer) and 24.8 % (Markdown) in Tier 1, and 16.2 % and 22.2 % in Tier 2. The base run recorded fewer compiled Markdown roots: 16 in Tier 1 and 13 in Tier 2 appear only in the new run and are excluded.

Some roots grew: 3 in lexer Tier 1, 3 in lexer Tier 2 and 2 in Markdown Tier 1. For example, `ArrayBuilder` in lexer Tier 2 went from 85,188 to 96,616 bytes, with more inlining.

Selected Tier 1 roots:

| Root | Base | New |
|---|---|---|
| `Scanner.protos` `2548+9554` | 423,030 bytes | 271,444 bytes |
| `Inlines.protos` `2914+4987` | `code is too large` | installed, 607,427 bytes |
| `Inlines.protos` `8118+12513` | `code is too large` | installed, 543,095 bytes |
| `Blocks.protos` `2866+19156` | no compilation recorded before the run ended | `code is too large` |

PERF085 had already recorded the `Blocks.protos` failure before this change, so it is not a regression.

## 6. Limitations

- One run per version. Compile times are indicative only.
- Execution speed was not measured; no speedup is claimed.
- The base predates PERF085 PR #1595. The combined effect of both changes on `main` was not measured, so the two sets of percentages must not be added.
- The raw traces are local and not published.

## 7. Lifecycle

PLAT084 stays OPEN / Ready. `Blocks.protos` still does not compile in Tier 1. The other contributors identified for that root are its materialized frame ([PLAT088 #1588](https://github.com/protoslang/protos/issues/1588)) and member reads and comparisons ([PERF085 #1576](https://github.com/protoslang/protos/issues/1576)). No new decision, dependency, priority or milestone.
