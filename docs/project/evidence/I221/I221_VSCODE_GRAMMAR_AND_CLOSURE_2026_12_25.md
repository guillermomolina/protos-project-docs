# I221 — VS Code grammar and closure (2026-12-25)

Formal owner: [I221 #1691](https://github.com/protoslang/protos/issues/1691).
This record resolves scope item 5, the last item left pending in the [publication record](I221_D309_B_PUBLICATION_AND_VALIDATION_2026_12_25.md) and the [Native check](I221_NATIVE_INTERPRETER_LINE_CHECK_2026_12_25.md). Both are kept unchanged as evidence of their date.

## Publication

- Repository: `protoslang/protos-vscode-extension`, which publishes directly to `main`; there is no Pull Request.
- Integrated revision: [`d581dea4d898eae793771e79ee55fccfbe634192`](https://github.com/protoslang/protos-vscode-extension/commit/d581dea4d898eae793771e79ee55fccfbe634192).

## Change

- `syntaxes/protos.tmLanguage.json`: the rule `\A#!.*$`, with scope `comment.line.shebang.protos`, is the first top-level pattern. `\A` limits it to the start of the source.
- `test/validate_grammar.py`: checks the rule, its position and its scope, that it matches an initial line, and that it does not match `#!` after a BOM, a space, a newline or a comment.

The locked Protos runtime, the fixtures and the extension version (0.2.7) did not change.

## Validation

[Extension CI 51835647611](https://github.com/protoslang/protos-vscode-extension/actions/runs/51835647611), attempt 1, on the integrated revision: success. Its log contains `I221_INITIAL_INTERPRETER_LINE: PASS` and `PROTOS_VSCODE_ACCEPTANCE_TEST=PASS`. The maintainer also ran `make test` locally before the commit and reported PASS.

## Limits

- The grammar test checks the pattern with Python regular expressions. Highlighting was not checked in a running editor.
- The change is in `main` but not in a published extension version.
- `module.protos` and embedded sources use the same lexer, but have no dedicated test for this line.

## Result

All five scope items of I221 are published, and the acceptance criteria are met within the limits above.

```text
WORK_ITEM=I221
PROTOS_REVISION=0473f36af530694dba0dbe338d1db6eb5d705fbc
EXTENSION_REVISION=d581dea4d898eae793771e79ee55fccfbe634192
EXTENSION_CI=PASS
```
