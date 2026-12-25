# I221 / D309-B — Initial interpreter line: publication and validation

Historical, non-normative evidence for [I221 #1691](https://github.com/protoslang/protos/issues/1691). It follows the [preparatory license-notice change](I221_LICENSE_NOTICE_ORDER_PUBLICATION_2026_12_24.md). **It does not close I221:** the VS Code grammar and a Native check of the new line are pending.

## Publication

- [PR #1725](https://github.com/protoslang/protos/pull/1725): merged 2026-12-25 10:40:15 UTC.
- Substantive head: [`a573b156c7a49eb0839351d9fdf0e92f73aa6b20`](https://github.com/protoslang/protos/commit/a573b156c7a49eb0839351d9fdf0e92f73aa6b20), on `main` at `28bd5a2b97fa237199cc0d3e58253bac66deb667`.
- Validated revision: `74b00c46bb18d7fc1d4ae3660b72555ccb66e226`, the prospective finalization commit, which is never published.
- Finalized head: [`4b3b2acc3d86d9dd5980108b4aae632c995094eb`](https://github.com/protoslang/protos/commit/4b3b2acc3d86d9dd5980108b4aae632c995094eb).
- Integrated revision: [`0473f36af530694dba0dbe338d1db6eb5d705fbc`](https://github.com/protoslang/protos/commit/0473f36af530694dba0dbe338d1db6eb5d705fbc), 0.4.370-SNAPSHOT, specification revision 0.1.541.
- The validated, finalized and integrated revisions have the same tree, `0fad305792bcb4f06efa5d42d91ecef1079ac87e`.

## Change

`#!` as the first two code points of a source text now starts a line comment. Everywhere else outside Strings and comments, `#` is still a lexical error.

- **Specification:** the text ratified in [D309-B](../../decisions/language/D309_B_INITIAL_INTERPRETER_LINE_RATIFIED_2026_12_24.md), in `PROTOS_GRAMMAR.md` §38 and the Lexer section of `SOURCE_ANALYSIS.md`.
- **Java lexer:** one check at position 0 that reuses the line-comment path. The line is not reported to the documentation observer.
- **Protos lexer:** the same rule in `Scanner.protos`, checked once before the scanning loop.
- **Generated frontend seed:** regenerated. All 68 recorded source hashes were already out of date before this change; they now match. Most of the generated diff comes from that backlog.
- **Documentation:** "Executable scripts" in the CLI guide, a note in the `std:source` guide, and the changelog.

The parser, the formatter and the CLI needed no change.

## Validation

- Focal Java classes: 158 tests run, 0 failures, 1 skipped (the opt-in exhaustive corpus comparison).
- `make test-protos-lib LIB=source`: 164 passed.
- `make check-all`: PASS.
- [FULL CI 51766250474](https://github.com/protoslang/protos/actions/runs/51766250474), attempt 1: success, 33 of 33 jobs.
- [Exhaustive acceptance 51771449638](https://github.com/protoslang/protos/actions/runs/51771449638), attempt 1: success.

Local programs and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Files, imported SOURCE files, `-e` and REPL input accept the line; an empty `#!` line and a file with only that line are valid | Met, tested |
| `module.protos` and embedded sources accept the line | Same lexer; no dedicated test |
| Anything before `#!`, or `#` elsewhere, is a lexical error | Met, tested in both lexers |
| `LF`, `CR` and `CRLF` end the line; later positions are correct | Met, tested |
| Both lexers agree and the pieces reproduce the source | Met, tested by the differential suite and the `source` corpus |
| `protos format` keeps the line first and unchanged, and is idempotent | Met, tested |
| The line is never documentation; a following `//!` block still is | Met, tested |
| A script without the `.protos` extension receives arguments and resolves `./` imports | Met, tested on the JVM through the CLI entry point. The maintainer also reported a direct run through `env` as PASS |
| JVM and Native behave the same | **Pending.** Native jobs passed in FULL CI, but none of them runs a source that begins with `#!` |
| VS Code grammar | **Pending**, in `protoslang/protos-vscode-extension` |

## Known failure outside this change

The opt-in `scripts/i190-a.py accept --phase focused` reported `I190_A_ACCEPTANCE=FAIL`: 10 of 11 tests passed. `a01SeedOnlyBootstrapInAFreshProcess` failed because the seed inventory `sources.txt` still lists `protos/lib/text/base64url/module.protos`. The frontend stopped importing it in PERF074 ([`c7bc85572`](https://github.com/protoslang/protos/commit/c7bc85572)). I221 did not modify that inventory. The finding is recorded in [I190 #1249](https://github.com/protoslang/protos/issues/1249).
