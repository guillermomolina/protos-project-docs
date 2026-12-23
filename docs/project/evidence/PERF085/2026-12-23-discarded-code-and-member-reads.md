# PERF085: discarded compilations and Closure binding in member reads — publication and measurements

**Date:** 2026-12-23

**Disposition:** two changes integrated into `main` through [PR #1620](https://github.com/protoslang/protos/pull/1620). This is a partial result: the acceptance of [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) is not met and the Issue stays open. This record is evidence, not approval. It follows the [slot creation and module member reads record](2026-12-23-slot-creation-and-module-reads.md).

## 1. Identity

| Item | Value |
|---|---|
| Integrated product | [`c6e6c3c03142ae9304e372128594ac7744e1bd15`](https://github.com/protoslang/protos/commit/c6e6c3c03142ae9304e372128594ac7744e1bd15), `0.4.330-SNAPSHOT` |
| Parent on `main` | `737025976d3955ed5724f87769e3e4ee2033785e` |
| Substantive head | `41a3a1297ccaf6c44214154f35aa5b0eccf2307b` |
| Finalized head | `cdd860752a35af040b92a808a011a891c39be350` |
| Validated prospective commit | `d825d62e217d30e4ea24221fb719116352e2c11e` |
| Common tree of the validated, finalized and integrated revisions | `bc48f17666d6d6700d96d656335a5e5670aeabf9` |
| FULL validation of the substantive head | [CI 51320048768](https://github.com/protoslang/protos/actions/runs/51320048768): 33 of 33 jobs successful |
| Acceptance of the finalized head | [CI 51324049093](https://github.com/protoslang/protos/actions/runs/51324049093): `protos-pr-exhaustive` successful, verdict `ACCEPTED` |

The other suite jobs of the acceptance run were skipped and are not new test executions.

## 2. Integrated changes

- **Non-null materialized activation.** `ProtosFrameArguments.activation(Object[])` returns the result of a `@TruffleBoundary` call. It is never null, but the compiler could not know that. The result now goes through `Objects.requireNonNull`.
- **Closure binding in member reads.** `GetAttribute.doObjectCached` compiled the method-binding path at every site. That path is now behind an `InlinedBranchProfile` and is compiled only at sites that have read a Closure.

Precedent, both from GraalJS `vm-ee-25.6.5.1` (`0d3eadf1b4d4`): `JSFrameUtil.castMaterializedFrame` for the first change, and the profiled rare cases of `PropertyGetNode` for the second.

Spec impact: none. No compiler limit, compilation policy or guest source was changed.

## 3. Cause of the discarded code

1. In the activation path of name-based lexical reads, `ProtosLexicalSelectionNode.capturedEnvironment` kept an impossible branch: a null state whose null check always fails.
2. Graal's `SpeculativeGuardMovement` phase moved that guard above the loop. Its condition is a constant failure, so almost all the code after it was removed as unreachable.
3. The compiled code deoptimized at once with reason `null_check`, and the root was compiled again.

Evidence, from the log of the phase and the graphs before and after it:

- Exactly two moved guards in the root had a constant condition. The source position of both is the path above.
- The discarded compilation and the useful one that follows start from identical graphs after partial evaluation. In the second, the speculation log prevents moving those two guards.

This corrects an [earlier reading](https://github.com/protoslang/protos/issues/1576#issuecomment-7987079584) that pointed to Graal. The [correction](https://github.com/protoslang/protos/issues/1576#issuecomment-7989487262) is on the Issue.

## 4. Measurements

GraalVM CE 25.6.5.1, JVM mode. The measured root is the `parse` Closure of `json/json/internal/TreeParser.protos` (source length 10996). All figures were taken on local commits based on `fd7b0f5ddea5735ee2c9d454fb3db9b3c9e42423`, before the branch was updated to its final parent. They were not repeated on the integrated revision.

### 4.1 Non-null activation, compilations of the root

One instrumented run per version, OSR off, synchronous compilation:

| | Before | After |
|---|---:|---:|
| Large compilations | 4 | 2 |
| Total time in them | 38.1 s | 17.4 s |
| First Tier 2 code | 38,075 B, discarded | 223,747 B, kept |

### 4.2 Non-null activation, one parse of a 10.2M-scalar document

Default configuration, five alternating pairs. "Before" already contains the member-read change.

| | Runs (ms) | Median (ms) |
|---|---|---:|
| Before | 11,408 / 11,222 / 11,444 / 11,267 / 10,773 | 11,267 |
| After | 8,841 / 8,427 / 12,280 / 8,538 / 11,748 | 8,841 |

The first OSR compilation was useless (248 B) in all five runs before the change and useful (about 198 KB) in all five runs after it. Three runs after the change are 22 to 25 % below the "before" median. The other two are 4 % and 9 % above it.

### 4.3 Member reads

One run per version:

| | Before | After |
|---|---:|---:|
| Partial-evaluation graph nodes for member reads in the root | 2,003 | 271 |
| Tier 2 code of the root | 255,847 B | 221,365 B |

The code-size row also includes [PERF086 PR #1613](https://github.com/protoslang/protos/pull/1613), so it must not be attributed to this change alone.

## 5. Local validation

| Check | Result |
|---|---|
| Focal classes, member reads | 92 tests, all passing |
| Focal classes, non-null activation | 58 tests, all passing |
| `make check-all` on the branch updated to `main` | PASS |

An earlier version of the member-read change lost the boxing-eliminated `long` variants. `make check-all` detected it, and `doLong` now declares the same cached parameters.

## 6. Unresolved

- **Some runs gain nothing.** In 5 of 18 ordinary runs after the change, the parse still took about 12 s although the first OSR code was useful. In the captured cases, Truffle rejected OSR entry because leftover operand-stack slots had changed their tag between the compilation request and the entry. No fix has been selected.
- **Compilation is still expensive.** A useful OSR compilation of this root takes about 5 s, and the parse runs in the interpreter meanwhile.
- **No regression test.** The discarded code shows only in generated code, not in behavior.

## 7. Limitations

- One root, one document and one machine. The raw logs are local and not published.
- Not measured with these changes: the Markdown and lexer roots, interpreter and steady-state throughput, startup, I115/bubble-sort, the desktop workload and Native Image performance.

## 8. Lifecycle

PERF085 stays OPEN / Ready. Remaining work: section 6, the combined measurement of PRs #1595, #1598, #1600 and #1620 on `main`, and the measurements listed in section 7. No new decision, dependency, priority or milestone.
