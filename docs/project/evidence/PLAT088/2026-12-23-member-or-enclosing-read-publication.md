# PLAT088 — Member-or-enclosing read publication

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1600](https://github.com/protoslang/protos/pull/1600). This record is evidence for the ratified [decision](../../decisions/platform/PLAT088_B_MEMBER_OR_ENCLOSING_READ_RATIFIED_2026_12_23.md); it is not approval.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`73f01ec3c16268fc47751c3a31bea4c031b0b12a`](https://github.com/protoslang/protos/commit/73f01ec3c16268fc47751c3a31bea4c031b0b12a) (squash of PR #1600), `0.4.322-SNAPSHOT` |
| Parent on `main` | `f733105caf73c3a7881afc6b6aad8cfbc97e19d0` |
| Substantive head | `a80b553c580570ba7fd11c9d716cca131f6bed38` |
| Finalized head | `1896302682316578ff9ce627eb3ec5b4df9d508c`; its tree `29d41e6c188c3ec5a52c69c882a3c19c6d174e8e` equals the integrated tree |
| FULL validation | [CI 51263201537](https://github.com/protoslang/protos/actions/runs/51263201537) on the substantive head: 33 of 33 jobs successful |
| Acceptance | [CI 51265563157](https://github.com/protoslang/protos/actions/runs/51265563157) on the finalized head: `protos-pr-exhaustive` successful. Its other suite jobs were skipped and are not new test executions |

## 2. Integrated change

- A read such as `{ x: x }` uses one bytecode operation, `LoadMemberOrEnclosing`, when the enclosing Closure binding is proven present and nearest. It selects the member while it is present and otherwise the enclosing value.
- Such a read no longer requests a by-name lexical view, which materialized the root frame.
- Assignments and Closures that observe `context` are unchanged.

Spec impact: none.

## 3. Validation

| Check | Result |
|---|---|
| 11 focal test classes, on base `3ce82af2e` | 285 run, 0 failures |
| `make check-all`, on base `8e3a30fbe` | PASS, including the generated BCI compilation check, the Native runtime compilation check and 1628/1628 Protos tests |
| Website performance suite, JVM, one run on base `8e3a30fbe` | 24/24 cases passed. There was no reference run, so it supports no performance claim |

Two CI runs failed before the successful one:

- [CI 51255484437](https://github.com/protoslang/protos/actions/runs/51255484437): the generated BCI baseline was stale after `main` advanced. One entry was removed because the generator had moved `PREPARE_STRUCTURED_ENSURE_` to its secondary switch.
- [CI 51259618937](https://github.com/protoslang/protos/actions/runs/51259618937): one intermittent REPL test, tracked as [BUG062 #1604](https://github.com/protoslang/protos/issues/1604).

## 4. Compiled size

Measured on base `3ce82af2e`, before PRs #1595 and #1598, on the JVM with `engine.TraceCompilation`.

| Tier 1 | Base | New |
|---|---:|---:|
| Reduced input, 25 slots `x: x` | 334,598 bytes | 202,795 bytes |
| Same input with direct reads (control) | 181,293 bytes | 181,293 bytes |
| 109 common Markdown roots, run 1 | 6,898,251 bytes | 6,268,112 bytes (−9.1 %) |
| 109 common Markdown roots, run 2 | 6,895,332 bytes | 6,263,787 bytes (−9.2 %) |

Selected Markdown roots:

| Root | Base | New |
|---|---|---|
| `Blocks.protos` `2866+19156` | `code is too large` | installed, 548,038 and 547,166 bytes |
| `Inlines.protos` `8118+12513` | `code is too large` | installed, 482,505 and 482,641 bytes |
| `Inlines.protos` `2914+4987` | `code is too large` | `code is too large` |
| `BlockMarkers.protos` `4678+1242` | 298,697 and 297,521 bytes | 352,268 and 347,324 bytes |
| `Source.protos` `5820+227` | 66,279 and 66,335 bytes | 88,495 and 87,183 bytes |

In Tier 2, `Parser.protos` `1408+2178` grew from 105,416 to 180,081 bytes in the one comparable pair. The cause of the growth in these three roots is unknown.

## 5. Limitations

- One reduced input and one Markdown workload. The Markdown workload was run twice per version.
- Execution speed was not compared; no speedup is claimed.
- The combined effect with PRs #1595 and #1598 was not measured. Percentages from the separate records must not be added.
- The raw traces are local and not published.

## 6. Lifecycle

PLAT088 is ratified, implemented and closed. [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) keeps the remaining code-growth work, including the `TreeParser.protos` OSR case. No normative change, new decision, priority or milestone.
