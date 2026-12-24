# D309 — Initial interpreter line in Protos source text: decision packet

Durable non-normative decision packet for [D309 #1659](https://github.com/protoslang/protos/issues/1659), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate B on 2026-12-24**; see the [ratification record](../../decisions/language/D309_B_INITIAL_INTERPRETER_LINE_RATIFIED_2026_12_24.md). The packet was presented in the active interaction before approval and is published here afterwards. Source revision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7). Findings about Protos come from reading; nothing was built or run.

## 1. Decision

Should Protos source text accept an initial interpreter line, and under what exact lexical rule?

```text
#!/usr/bin/env protos
print("hello")
```

Under D307-C an ordinary local script needs no permission options, so this line would be enough to run it directly.

## 2. Constraints

- [Grammar §38](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/spec/PROTOS_GRAMMAR.md#L3054) says that `#` is not a comment delimiter. [Grammar §4](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/spec/PROTOS_GRAMMAR.md#L400) makes any source code point outside a valid token, whitespace, newline, String or comment a lexical error.
- `#` belongs to no token and is not an operator character, so accepting `#!` creates no ambiguity.
- U+FEFF is never whitespace. `LF`, `CR` and `CRLF` are each one logical newline.
- [SOURCE_ANALYSIS.md](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/spec/semantics/SOURCE_ANALYSIS.md#L43) requires a lossless partition into pieces.
- An operating system recognizes `#!` only in the first two bytes of a file, so the rule has to be positional.

## 3. Prior art

| System | Approach | Contribution |
|---|---|---|
| [ECMAScript](https://github.com/tc39/proposal-hashbang) | Comment in the grammar, only at the start of a Script or Module, including `eval`; a preceding BOM prevents it | Hosts used to strip the line; the standard replaced those separate rules |
| [Rust](https://github.com/rust-lang/reference/blob/master/src/shebang.md) | Removed before tokenization, after an optional BOM | Needs an exception for inner attributes (`#![...]`); Protos has no such conflict |
| [Dart](https://github.com/dart-lang/language/blob/main/specification/dartLangSpec.tex) and [Kotlin](https://github.com/Kotlin/kotlin-spec/blob/release/grammar/src/main/antlr/KotlinParser.g4) | Optional first production of a file | Part of the language, not of the launcher |
| [C#](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-14.0/ignored-directives.md) | Ignored directive | The proposal asks compilers to warn when even a BOM precedes it |
| [Swift](https://github.com/swiftlang/swift/blob/main/test/Parse/hashbang_library.swift) | Allowed only in the main file | The same file is rejected when compiled as a library |
| [Java](https://openjdk.org/jeps/330) | The launcher ignores the line; the language and `javac` do not change | A script with the line is not valid Java source |
| [Lua](https://github.com/lua/lua/blob/master/lauxlib.c) | The file loader skips an optional BOM and a first line that starts with `#` | The rule belongs to file loading, not to the language |
| Python and Ruby | `#` already starts a comment | Natural only when `#` is the general comment |

The sources were read on 2026-12-24, except for Python and Ruby, whose comment syntax is common knowledge and was not looked up. The links follow moving branches.

## 4. Candidates

- **A.** No change. Scripts need a wrapper or an explicit `protos file`.
- **B.** An initial-position comment in the grammar, for every source text.
- **C.** The launcher removes the line. The grammar does not change.
- **D.** `#` becomes a general line comment.
- **E.** As B, but only for the entry file.

Tolerating a BOM was not kept as a variant: the operating system would still not recognize the line, and U+FEFF would need an exception.

## 5. Scores (1–5)

Confidence is high, except medium for D in failure and operability.

| | A | B | C | D | E | Main reason |
|---|---|---|---|---|---|---|
| Correctness / invariants | 3 | 5 | 2 | 4 | 3 | Under C and E, validity depends on how the text is loaded |
| Protos alignment | 4 | 4 | 2 | 2 | 2 | B adds one positional rule; D duplicates `//` |
| Pay for what you need | 3 | 5 | 3 | 2 | 3 | B covers exactly the need |
| Grow as you need | 4 | 5 | 2 | 3 | 4 | B can be extended compatibly |
| Future options | 5 | 5 | 4 | 1 | 5 | D spends `#` |
| Scalability | 5 | 5 | 5 | 5 | 5 | Not a differentiator |
| Conceptual simplicity | 5 | 4 | 2 | 3 | 2 | C and E create two notions of valid source |
| Portability | 3 | 5 | 2 | 5 | 3 | C must be repeated by every host |
| Runtime cost | 5 | 5 | 5 | 5 | 5 | B costs one check per source text |
| Failure / operability | 3 | 4 | 2 | 4 | 3 | C allows files that run but cannot be formatted |
| Deferral / reversibility | 5 | 4 | 3 | 1 | 4 | Removing D would break much source |
| Evidence maturity | 5 | 5 | 4 | 5 | 4 | B has several direct precedents |

Totals are omitted because they do not decide.

**Eliminated:** A keeps the wrapper. C makes `format`, `lint`, the language server, imports and embedding reject a script that runs. D exceeds the need. E makes one file valid or invalid depending on who loads it.

## 6. Recommendation: B

In `PROTOS_GRAMMAR.md` §38, this replaces the sentence "`#` is not a comment delimiter.":

```ebnf
interpreter-line =
    "#!", { any-character-except-newline } ;
```

> An `interpreter-line` is recognized only when its `#` is the first code point of the source text. It is a line comment: it ends immediately before the next logical source newline or at end of file, and that newline produces its ordinary `NEWLINE` token. Its content has no language meaning. The rule applies to every source text, regardless of how it is supplied. Nothing may precede it, including U+FEFF, whitespace, a newline or another comment. Everywhere else outside String literals and comments, `#` is a lexical error.

In the Lexer section of `SOURCE_ANALYSIS.md`:

> An `interpreter-line` is one `LINE_COMMENT` piece whose `rawText` begins with `#!`.

The existing `comment` highlighting role and the lossless partition then apply without another rule. `MODULES.md` does not change.

## 7. Consequences for the points in the Issue

| Point | Result |
|---|---|
| Direct files, `module.protos`, imports, `-e`, REPL input, embedded sources | All accept the line |
| BOM, space or newline before `#!` | Still an error |
| Source positions | Unchanged, because the line is not removed |
| `protos format` | Expected to keep the line first, as a document-prefix comment. Needs a test |
| Script without the `.protos` extension | The CLI [reads any path](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java#L844), and `./` imports resolve from the directory of that path. Needs a test |
| `CRLF` script on a POSIX system | Protos accepts it, but the system looks for a program named `protos` followed by `CR`. The file must use `LF` |
| Windows | Does not use `#!` by itself; `protos file` works |
| macOS | Use `/usr/bin/env`: `bin/protos` is a shell script, and macOS is [reported](https://en.wikipedia.org/wiki/Shebang_(Unix)) to require a binary interpreter |
| Options in the line | [Linux documentation](https://man7.org/linux/man-pages/man2/execve.2.html) recommends at most one word for portable use; more need `env -S` |

**Implementation risk.** The Java lexer passes each line comment to the documentation extractor [without its first two characters](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/src/main/java/com/guillermomolina/protos/lexer/ProtosLexer.java#L648). `#!/usr/bin/env protos` would arrive as `/usr/bin/env protos`, and the extractor treats text that starts with `/` [as a `///` block](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/src/main/java/com/guillermomolina/protos/documentation/ProtosSourceDocumentation.java#L142). The interpreter line must not enter that path.

## 8. Incremental design and stress test

- **Smallest sufficient solution:** B. It includes no script metadata, options or BOM tolerance.
- **Can more be added later?** Yes. Each of those would be a compatible extension.
- **Cost of deferring B:** low, because it only accepts source that is invalid today. Until then every script needs a wrapper.
- **What we would regret building now:** metadata or options inside the line, with no current user.
- **Future requirement that would make us regret B:** another meaning for an initial `#!`. `#` in any other position, and any other initial `#` form, stay available.
- **Tasks, Actors, distribution, persistence and other runtimes:** no effect. The line produces no token and no AST node.

**Strongest argument against B.** It would be the first lexical rule of Protos that depends on absolute position, and it comes from a Unix convention. It is accepted because it is narrow, and because C moves the same exception into every tool.

## 9. Findings outside D309

- `AGENTS.work/REFERENCE.md` [asks for the APL notice before the shebang](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/AGENTS.work/REFERENCE.md#L327). A shebang that is not first does not work, so the two requirements conflict for executable scripts.
- The CLI does not resolve symbolic links in the entry path. A script installed as a symbolic link would therefore resolve `./` imports from the directory of the link. This comes from reading and was not reproduced.

## 10. Coverage

Read in full: `PROTOS_GRAMMAR.md`, `SOURCE_ANALYSIS.md` and `MODULES.md`. The first and last were completed after approval, which had been requested subject to that review; no contradiction was found. The other specification documents were searched for lexical and comment rules. `PROTOS_LANGUAGE_SPEC.md` delegates them to the grammar.
