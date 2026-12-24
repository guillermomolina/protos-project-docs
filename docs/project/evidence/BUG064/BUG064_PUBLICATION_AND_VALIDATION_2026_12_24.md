# BUG064 — Comments at the edges of Closure and Object bodies: publication and closure

Historical, non-normative implementation evidence for [BUG064 #1654](https://github.com/protoslang/protos/issues/1654).

## Publication

- [PR #1683](https://github.com/protoslang/protos/pull/1683): merged 2026-12-24 14:21:39 UTC.
- Baseline: [`da0b27dd5fcf1f54041c48bbb65d8affd722e1a0`](https://github.com/protoslang/protos/commit/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0).
- Substantive commit: [`f08ec1d49c43146bdb852789cfa3c23ea6a3c64f`](https://github.com/protoslang/protos/commit/f08ec1d49c43146bdb852789cfa3c23ea6a3c64f). Validated head, after merging `main`: [`9f618f8fed263aed8297cbd4989ef6581c96fbbd`](https://github.com/protoslang/protos/commit/9f618f8fed263aed8297cbd4989ef6581c96fbbd).
- Finalized head: [`4040c2d9e86b21b8cbdc303c2c0f956067eaffa2`](https://github.com/protoslang/protos/commit/4040c2d9e86b21b8cbdc303c2c0f956067eaffa2).
- Integrated revision: [`0eec12f0355c042f9e41501452efc30e04ae91d7`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7), 0.4.358-SNAPSHOT. Its tree, `282b164d52eb76a1b3985edbed099be309aca66b`, is identical to the finalized head's tree.

## Cause and repair

The source layout had no boundary for a comment next to the braces of a body. It reported `NONE`, which the formatting policy admits only for comments embedded between tokens, so the whole document was rejected.

- The layout view reports `BRACED_BODY_EMPTY`, `BRACED_BODY_BEFORE_FIRST` and `BRACED_BODY_AFTER_LAST`, decided from the code tokens on both sides of the comment.
- The bundled Protos policy renders Closure and Object bodies with one shared function. A comment that ends its line keeps the body on several lines. `Preservation.protos` accepts the new boundaries.
- When a single-line block comment is directly before `}` in a multiline body, the brace stays on that line; otherwise the comment would become an end-of-line comment.

No syntax, normative text or public API changed. The Truffle precedent (TruffleRuby) is in the PR description.

## Validation

- Focal, on the working tree later committed as the substantive commit: `ProtosSourceLayoutViewTest` and `ProtosFormatterToolBootstrapTest`, 111 tests passed. An earlier run failed only in a new test, which compared `else` positions without discounting newlines; the test was corrected.
- `make check-all`, on the same working tree: PASS, including 1,629 Protos tests.
- [CI 51600495301](https://github.com/protoslang/protos/actions/runs/51600495301), on the substantive commit: rejected at classification, before any test, because the branch did not contain current `main`.
- [FULL CI 51600886739](https://github.com/protoslang/protos/actions/runs/51600886739), attempt 1, on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51603492650](https://github.com/protoslang/protos/actions/runs/51603492650), attempt 1, on the finalized head: success.

Local builds and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The reproduction formats, keeps the comment once before the first expression, and is idempotent | Met |
| Several leading comments, block comments, blank lines, nested and trailing Closures | Met |
| Neighboring positions: after the last expression, only comments, opening-brace line, and the same positions in Object bodies | Met; all supported |
| `Preservation.protos` formats without removing its comments | Met |
| Unsupported positions still fail closed | Met for the positions covered by existing tests: edges of Map and `match` tables, and parameter comments |

## Limits

- Own-line and end-of-line comments at the edges of Map and `match` tables are still rejected. No Issue exists for them.
- By source reading, a block comment that shares its line with a following comment, or with the closing brace, can be joined to the preceding line when the body is laid out again. Its text, order and structural position are kept.
- The CLI and the LSP were not run by hand. The formatter was not exercised separately on Native Image.
- No performance measurement was made.
