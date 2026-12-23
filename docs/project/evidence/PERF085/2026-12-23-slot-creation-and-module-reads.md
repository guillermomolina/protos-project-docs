# PERF085: slot creation and module member reads — publication and measurements

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1595](https://github.com/protoslang/protos/pull/1595). This is a partial result: the acceptance of PERF085 ([#1576](https://github.com/protoslang/protos/issues/1576)) is not met and the Issue stays open. This record is evidence, not approval.

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`d94bca780554a955fb3afe3208f25daf7b047fcd`](https://github.com/protoslang/protos/commit/d94bca780554a955fb3afe3208f25daf7b047fcd) (squash of PR #1595), `0.4.318-SNAPSHOT` |
| Finalized PR head | `67b7c063535364d2ffe6af25ca07d27d299eb20f` |
| Validated prospective commit | `dcef40ccffa49f3711b76639571a36ccf5e55b17` |
| Common tree of the three revisions | `3ff6d9308e72fd3ae5b7795e61989f2878135e00` |
| Measured base | `02ecda3ed` |
| Remote validation | [FULL CI 51242451033](https://github.com/protoslang/protos/actions/runs/51242451033) on `068ba249965aeec620365b84473be119781056ee`: `protos-pr-validation` success. [Acceptance CI 51247040745](https://github.com/protoslang/protos/actions/runs/51247040745) on the finalized head: `protos-pr-exhaustive` success |
| Runtime | GraalVM CE 25.6.5.1 (`25.0.5.1+2-jvmci-25.6-b29`), JVM mode |
| Website workload | `protos-website` at `c221a515bdc4fe071b2d003823dbd30cc1cb7f9f` (revision recorded at the start of the investigation) |

## 2. Integrated changes

- **Slot creation in object bodies and modules.** One specialization per binding storage state (deferred frame authority, own storage, first slot), with a general one behind a `@TruffleBoundary`. The binding name is a constant operand. Multiple creation has its own `CreateCurrentLocalSlots` operation.
- **Member reads of imported modules.** `GetAttribute` reads the module's current binding storage through a cached property node. An absent binding still takes the general lookup.

Spec impact: none. No compiler limit, compilation policy or guest source was changed. The upstream precedent for each change is listed in the Pull Request.

## 3. Measurements

### 3.1 Method

- `engine.TraceCompilation` on the website performance suite (24/24 cases before and after).
- Sizes are Tier 1 machine code of non-OSR compilations. Roots are matched by file and source length, because a license-notice change shifted the offsets.
- The base trace holds two complete runs, so the base column gives both. The branch column is one run.
- The branch trace was recorded at 03:42 UTC, after the bound-slot copy profile was dropped (`ff7d4784c`) and before the String equality selection entry was dropped (`068ba2499`). The suite was not traced again on the integrated tree.

### 3.2 Large roots

The last Tier 1 compilation of each run is shown.

| Root (source length) | Base, run 1 | Base, run 2 | Branch |
|---|---|---|---|
| `source/internal/Scanner.protos` (9554) | 431,024 B | 426,352 B | 300,824 B |
| `source/internal/Unicode.protos` (9359) | 404,121 B | 430,501 B | 178,783 B |
| `json/json/internal/TreeParser.protos` (10996) | 428,787 B | 429,395 B | 373,867 B |
| `markdown/internal/Parser.protos` (2178) | 418,384 B | 419,472 B | 350,987 B |
| `markdown/internal/Blocks.protos` (481) | 319,373 B | 319,373 B | 78,095 B |

Four installed roots exceeded 400 KB in each base run; none did in the branch run. Over all matched source roots, Tier 1 code fell by about 12 % against either base run. A recount from the raw traces for this record gave −12.2 % (264 roots, run 1) and −11.8 % (273 roots, run 2). The Pull Request reports −12.2 % over 276 roots.

### 3.3 Reduced input

A Closure returning a 25-slot object literal, Tier 1:

| Variant | Before | After |
|---|---|---|
| Slot names differ from the captured name | 182,283 B | 27,577 B |
| Four slots `kind: kind`, which request a name-addressed lexical view | 172,606 B (first commit only) | 81,699 B (constant name operand added) |

The second variant remains about three times larger because its root frame is materialized ([PLAT088 #1588](https://github.com/protoslang/protos/issues/1588)).

## 4. Unresolved

### 4.1 Roots that still fail Tier 1 installation

All three fail with `code is too large`, in both base runs and in the branch run. Offsets are those of the base.

| Root | Compile time, base | Compile time, branch |
|---|---|---|
| `markdown/internal/Blocks.protos` `2871+19156` | 16.9 s and 13.3 s | 13.2 s |
| `markdown/internal/Inlines.protos` `8123+12513` | 7.8 s and 8.5 s | 6.8 s |
| `markdown/internal/Inlines.protos` `2919+4987` | 4.3 s and 4.3 s | 3.4 s |

`Site/Markdown.protos` `11457+3484` (website source) also failed in the second base run only. It does not appear in the first base run or in the branch run, so no improvement is claimed for it.

### 4.2 Attribution of `Blocks.protos` `2871+19156`

Method-expansion attribution of the Tier 1 graph (87,863 nodes after `truffleTier`), taken before the String equality experiment:

| Responsibility | Approximate share | Owner |
|---|---|---|
| Accesses to the materialized root frame | 24 % | [PLAT088 #1588](https://github.com/protoslang/protos/issues/1588) |
| Message-send handlers | 24 % | [PLAT084 #1366](https://github.com/protoslang/protos/issues/1366) |
| Ordinary operations: member reads, `===`, `==` | 17 % | PERF085 |

The per-method tables are in the [PLAT088](https://github.com/protoslang/protos/issues/1588) and [PLAT084](https://github.com/protoslang/protos/issues/1366#issuecomment-7976194152) Issues.

### 4.3 OSR compilation of the JSON parser

A Tier 2 OSR compilation of `TreeParser.protos` can also fail with `code is too large`. Its graph carries a materialized frame that the normal compilation does not have. The cause is not established; the evidence is [recorded on PLAT088](https://github.com/protoslang/protos/issues/1588#issuecomment-7977552537).

## 5. Candidates measured and dropped

| Candidate | Reason |
|---|---|
| Reference-identity specializations for `===` | −0.1 % code size |
| Assumption-guarded String `==` selection entry | No measurable benefit once isolated |
| Profiled slot copy in `bindMethod` | Broke member extraction; the reason was not established |

## 6. Local validation

| Check | Result |
|---|---|
| `make check-all` on the rebased branch, before the last commit | Protos conformance 1628/1628 |
| `make test-protos-suite` after the last commit | 9074 passed, 0 failed |
| Generated BCI partial-evaluation guard | PASS, `RISK=0`, `UNKNOWN=0` |
| Website performance suite | 24/24 |

## 7. Limitations

- Machine-code size is not execution speed. No elapsed-time, startup or throughput improvement is claimed.
- Not measured: interpreter and steady-state throughput, I115/bubble-sort, Native Image performance and the desktop workload.
- Raw traces are local diagnostics and are not published.

## 8. Lifecycle

PERF085 stays OPEN / Ready. Remaining work: the three failing roots, the ordinary-operation share in section 4.2 and the measurements listed in section 7. No new decision, dependency, priority or milestone.
