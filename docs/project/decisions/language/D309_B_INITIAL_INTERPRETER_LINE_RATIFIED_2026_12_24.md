# D309-B — Initial interpreter line in Protos source text

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and both lexers were published on 2026-12-25 in [main `0473f36a`](https://github.com/protoslang/protos/commit/0473f36af530694dba0dbe338d1db6eb5d705fbc); see the [evidence record](../../evidence/I221/I221_D309_B_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D309 #1659](https://github.com/protoslang/protos/issues/1659).
- Comparison and evidence: [decision packet](../../work/D309/D309_INITIAL_INTERPRETER_LINE_PACKET.md), candidate B.
- Product baseline of the decision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7).
- Normative owners: `PROTOS_GRAMMAR.md` §38 and the Lexer section of `SOURCE_ANALYSIS.md`.

## Approval

The candidates, the scores and the exact text below were presented to the project owner in the active interaction. The owner was asked to approve option B with that text, including the reuse of `LINE_COMMENT`, provided that the remaining specification review found no contradiction. The owner answered "Apruebo opcion B". The review was then completed and found none. This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

In `PROTOS_GRAMMAR.md` §38, replacing the sentence "`#` is not a comment delimiter.":

```ebnf
interpreter-line =
    "#!", { any-character-except-newline } ;
```

> An `interpreter-line` is recognized only when its `#` is the first code point of the source text. It is a line comment: it ends immediately before the next logical source newline or at end of file, and that newline produces its ordinary `NEWLINE` token. Its content has no language meaning. The rule applies to every source text, regardless of how it is supplied. Nothing may precede it, including U+FEFF, whitespace, a newline or another comment. Everywhere else outside String literals and comments, `#` is a lexical error.

In the Lexer section of `SOURCE_ANALYSIS.md`:

> An `interpreter-line` is one `LINE_COMMENT` piece whose `rawText` begins with `#!`.

**Accepted cost:** this is the first lexical rule of Protos that depends on absolute position in the source text.

## GITHUB021 invariant and delta audit

D309 had no owner-approved invariant recorded before this approval. The candidate was checked against existing rules:

| Existing rule | Result |
| --- | --- |
| Comments produce no parser token and no language-level value | Preserved. |
| Closed whitespace set; U+FEFF is not whitespace | Preserved. |
| `LF`, `CR` and `CRLF` are each one logical newline | Preserved. |
| Fixed symbolic tokens and maximal munch | Unchanged. `#` is not an operator character. |
| Lossless source partition; `LINE_COMMENT` highlighted as `comment` | Preserved. |
| `#` is not a comment delimiter | Replaced by the selected text. `#` remains an error everywhere else. |
| D307-C default grants | Unchanged. The content of the line grants nothing. |

## Publication

[I221 #1691](https://github.com/protoslang/protos/issues/1691) published the normative text, both lexers, tests and documentation. The [Native check](../../evidence/I221/I221_NATIVE_INTERPRETER_LINE_CHECK_2026_12_25.md) and the [VS Code grammar](../../evidence/I221/I221_VSCODE_GRAMMAR_AND_CLOSURE_2026_12_25.md) followed on 2026-12-25.

## Deferred

- Metadata or options inside a script.
- Tolerance of a BOM before `#!`.
- File associations and installers.
