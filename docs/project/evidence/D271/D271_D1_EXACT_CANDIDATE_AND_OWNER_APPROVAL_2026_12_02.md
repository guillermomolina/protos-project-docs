# D271-D1 — Exact parser/source model candidate and owner approval

Date: 2026-12-02. Evidence, not a normative specification or a ratification record.
Live authority: [D271 #1238](https://github.com/guillermomolina/protos/issues/1238); implementation consumer [I189 #1236](https://github.com/guillermomolina/protos/issues/1236). Research baseline [6ab5e5626779674d4598fc644297993b9630162e](https://github.com/guillermomolina/protos/tree/6ab5e5626779674d4598fc644297993b9630162e). Prior [research checkpoint](https://github.com/guillermomolina/protos/issues/1238#issuecomment-7322106944) at 473d7b59f395bb19becedbd633eda7e12f60616e; the intervening product commits did not change the production Java parser or normative grammar. Lexer authority [PLAT079-C1](../../decisions/platform/PLAT079_C1_LOSSLESS_PROTOS_NATIVE_LEXER_RATIFIED_2026_11_27.md), [I185 publication evidence](../I185/2026-12-01-publication-and-lexer-conformance.md), exact I185 product commit [257ba17193a27f256466de1a661eac88c1f7adc5](https://github.com/guillermomolina/protos/commit/257ba17193a27f256466de1a661eac88c1f7adc5).

## Approval and limits of evidence

The owner explicitly wrote in the active conversation on 2026-12-02: **"acetpto la proposición D271-D1."** This follows the exact candidate (including API, schema, error and limit policies, comparison and acceptance gates) presented in the preceding response, rather than a generic continuation request. The earlier preliminary approval of D (ordinary Protos Surface AST, optional source retention, reuse I185) is preserved. The owner also stated **"todos los tests pasan en local."** Record that as a maintainer-reported local PASS, with no supplied command transcript, exact tested tree, timing or test counts in this interaction. This is not a test of the unimplemented I189 parser. I185 already has a separate local test PASS record; no rerun is requested.

Approval provenance is established; do not manufacture a GitHub owner-authored approval comment. GITHUB021 candidate consistency: PASS, no changed owner-approved invariant. GITHUB010 whole-document normative audit was expressly not certified in the preceding research response: the secondary normative authorities were reviewed for directly applicable clauses, with segmented reads, but complete coverage was not established. This is an incomplete audit, not a claim that the files are inaccessible. Do not equate exact owner acceptance or the local test PASS with completion of this research gate. Formal ratification and release of I189 remain pending that gate and GITHUB015 reconciliation. No product implementation or spec changes in this coordination step.

## Exact selected candidate (owner accepted, ratification pending)

An ordinary first-party package MODULE Parser in protos/packages/source/Parser, exported by the existing protos-source package. Ordinary pinned dep:source/Parser (or self:Parser). Preserve Lexer and Highlight exports. No std: API, Core types, prelude additions, Java production changes, new host authority, parser generator, incremental system, canonicalizer, compiler, lowering, or production frontend cutover. [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) is separate; its current allocation is not the historical PLAT083 name of I189.

```protos
Parser.parse(source, retainSource: false, maxScalars: 262144,
    maxPieces: 262145, maxRecords: 524290, maxDepth: 1024)
```

Source genuine semantic String; retainSource exactly true or false; genuine Integers with maxScalars >= 0 and other limits >= 1. Invalid arguments signal fresh ordinary Error, no coercion. Invoke Lexer.lex once in strict mode with both lexer bounds. Omit only HORIZONTAL_WHITESPACE, LINE_COMMENT and BLOCK_COMMENT from the parser's view; keep NEWLINE and EOF. No second lexer, numeric conversion, Highlight dependency, tokenization of source substrings, or execution of the analyzed source. Preserve actual lexical error and limit object identity, and ordinary runtime errors/cancellation.

Result is an ordinary object with exactly root, source, pieces own slots. root is Program; source and pieces are null unless retainSource is true, in which case return exact input String and original fresh lexer piece Array. Concatenated rawText reconstructs source exactly. Without retention no reference from the result to the original source or piece Array is required; temporary lexer allocations remain. Node, auxiliary record, span, and structural Array identities are fresh across calls, ordinary mutable state, independent, no parser/cursor/context capture, no parent links/cycles, no privileged equality or transfer. Ordered children, absent optional slots null, empty collections fresh empty Arrays. Every node and labeled auxiliary record has kind:String, start:Integer, end:Integer; zero-based half-open Unicode scalar coordinates. Program covers [0, source.size()), including trivia; others cover written syntax, excluding outside trivia and including own delimiters. Span object has exactly start, end. Java UTF-16 offsets are converted only in test projection.

### Schema (additional own slots; kind/start/end implicit)

| Kind | Slots |
| --- | --- |
| Program | expressions |
| Literal | literalKind, value |
| Name | name |
| Intrinsic | name |
| Group | expression |
| Member | receiver, name, nameSpan |
| Call | receiver, arguments, argumentSpan, trailingBody |
| SuperSend | name, nameSpan, arguments, argumentSpan |
| Index | receiver, index, bracketSpan |
| ArrayConstruction | arguments |
| MapConstruction | table |
| Object | parentExpression, items, bodySpan |
| Closure | parameters, parameterForm, parameterSpan, arrowSpan, body |
| Unary | operator, operatorSpan, operand |
| Binary | operator, operatorSpan, left, right |
| SlotCreation | target, operatorSpan, value |
| MultipleSlotCreation | targets, targetSpan, operatorSpan, value |
| Assignment | target, operatorSpan, value |
| NonLocalReturn | spelling, keywordSpan, expression |
| ContextualIf | condition, headerSpan, trueBody, elseSpan, falseBody |
| ContextualWhile | condition, headerSpan, body |
| ContextualUntil | body, keywordSpan, condition, headerSpan |
| ContextualFor | form, binder, binderSpan, headerSpan, iterable, initial, terminal, step, body |
| ContextualMatch | subject, headerSpan, table |
| BracedBody | expressions |
| Argument | form, name, nameSpan, expression |
| Parameter | form, name, nameSpan, defaultValue |
| ObjectItem | form, expression |
| MapTable | entries |
| MapEntry | key, value |

Literal kinds NUMBER (exact spelling String), STRING (I185 decoded String), TRUE (true), FALSE (false), NULL (null). Intrinsic name this or context. Closure parameterForm BARE or PARENTHESIZED; body is the written expression or BracedBody, no synthetic sequence. Argument form POSITIONAL/NAMED/SPREAD; name/nameSpan non-null only for NAMED. Parameter form PLAIN/DEFAULT/REST; defaultValue non-null only for DEFAULT. ObjectItem form EXPRESSION/COMPOSITION. NonLocalReturn spelling ^ or return. ContextualFor form GENERIC/NUMERIC; binder String; iterable only generic, initial/terminal and optional step only numeric. Object parentExpression absent for parentless object. Call.trailingBody null or BracedBody separate from explicitly written arguments. If elseSpan/falseBody both absent or both present. MapTable spans actual braces; MapConstruction spans percent through closing brace; match spans keyword through closing brace. Name/binder/operator exact Strings. headerSpan, argumentSpan, bracketSpan, bodySpan and targetSpan include their written delimiters; nameSpan, binderSpan, arrowSpan, operatorSpan, keywordSpan and elseSpan identify written tokens; a bare parameter's parameterSpan is its written identifier. Preserve groups and syntactic control forms, no synthetic names/closures/arguments. Map entries retain raw syntactic RHS, not implicit action closures.

### Failure and budgets

Strict complete program only, no partial success, synthetic tokens or recovery. Lexer completes before syntax recognition. Parser module exports ordinary Error-derived ParseError and ParserLimitError prototypes. Each syntax occurrence is fresh with code/start/end; exactly UNEXPECTED_TOKEN, UNEXPECTED_EOF, INVALID_SLOT_TARGET, INVALID_ASSIGNMENT_TARGET, DUPLICATE_PARAMETER, DUPLICATE_ARGUMENT_LABEL. Span actual unexpected token, EOF [N,N), invalid write operator or second duplicated identifier. First failure of committed recognition; lookahead alone never signals syntax failure. No promise of Java message text. No indiscriminate Error handling.

ParserLimitError has limit (maxRecords or maxDepth) and maximum. Inclusive defaults above, resource policy not grammar restriction. maxRecords counts all labeled nodes and auxiliary records of admitted tree, including root, excluding spans/Arrays/result/lexer pieces. maxDepth is structural depth, Program at 1, child-bearing auxiliary records participate; flat sequences not deep. Check before admitting excess; no host StackOverflowError as limit mechanism. Invalid and over-budget inputs may encounter limit before later syntax failure. No implicit I/O, Task, Actor or scheduler mechanism. All state local to one invocation; no shared mutable cache or new isolation/transfer contract.

## Research and rationale

Eight principal precedents, three approaches: [CPython AST](https://docs.python.org/3.13/library/ast.html) and [PEG](https://peps.python.org/pep-0617/), [GraalPy SST baseline](https://github.com/oracle/graalpython/tree/f178a703e7ead3e54b2b1b45a8e630625b25dc6f) (syntax/compilation separation); [Go parser](https://pkg.go.dev/go/parser) and [ast](https://pkg.go.dev/go/ast), [Acorn](https://github.com/acornjs/acorn), [Ruby Prism](https://docs.ruby-lang.org/en/3.4/Prism/ParseResult.html) (source AST, separate positions/comments/tokens); [Roslyn](https://github.com/dotnet/roslyn/tree/89cb26c2c9068a93662182f37ba763b4593bc222), [SwiftSyntax](https://github.com/swiftlang/swift-syntax/tree/02830b3027a7c5ea488cc8bfb77ef8f34a9ff9bc), [rust-analyzer](https://github.com/rust-lang/rust-analyzer/tree/45c8e523e1cfeedf293a3d87af4dce1368a96cd6) / [rowan](https://github.com/rust-analyzer/rowan) (full fidelity/incremental tooling). Smalltalk/Self conceptual self-hosting precedent, not a source-model contract. No host production mechanism selected; no claim that another language has the identical API. No new external access needed by implementation agent.

Candidates A defer, B canonical AST directly, C Surface AST only, D Surface AST with opt-in original source and pieces, E full CST. GITHUB010 scores 1–5, H high/M medium confidence; architectural assessment, not measured performance.

| Dimension | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Correctness | 2/H no native parser | 3/H loses written forms | 5/H syntax | 5/H syntax and source | 5/H full fidelity |
| Protos alignment | 2/H host dependency | 4/H ordinary data | 5/H small model | 5/H reuse | 3/M extra structure |
| Present proportionality | 2/H unmet need | 4/H reduced output | 5/H minimum | 5/H opt-in | 2/H speculation |
| Incremental growth | 1/H absent parser | 2/H rebuild syntax | 4/H retention possible | 5/H composition | 4/M extensible complex |
| Future resilience | 2/H host dependency | 2/H information loss | 4/H syntax | 5/H syntax and fidelity | 5/H broad options |
| Scalability | 3/M existing frontend | 4/M smaller result | 4/M local tree | 4/M controlled lifetime | 3/M extra storage |
| Simplicity | 5/H no additions | 3/H merges layers | 5/H direct | 5/H same tree plus data | 2/H full CST |
| Portability | 2/H host frontend | 5/H guest | 5/H guest | 5/H guest | 5/H guest |
| Resource cost | 5/M no additional cost | 4/M reduced output | 4/M no retention | 4/M optional retention | 2/M extra structure |
| Failure/operability | 3/H existing errors | 3/M fewer source facts | 4/H spans | 5/H tracing | 4/M complex recovery |
| Deferral/migration | 1/H postpones parser | 2/H source rewrite | 4/H moderate extension | 5/H additive | 3/M larger commitment |
| Evidence/risk | 5/H existing | 4/M precedent | 4/M established | 4/M lexer proven, parser pending | 3/M more implementation |

D is selected qualitatively, not by total. A fails actual need; B underengineers syntactic boundary; C is strongest counterargument and sufficient if consumer re-lexes, but I185 already materializes pieces so D avoids redundant work and coordination at almost no incremental mechanism cost. E overengineers editing requirements. Opt-out reduces retained memory, not lexer materialization peak. Ordinary private recursive descent/precedence recognition, existing ArrayBuilder and private cursor; avoid quadratic delimiter scans, repeated prefix copies and host recursion failure; measured evidence may justify a private delimiter index or bounded explicit pending-work stack, not a generic parser framework. Target near-linear ordinary syntax work in pieces/records, not a claimed benchmark.

Stress: large files use adjustable limits; independent calls/Tasks/Actors/Processes/Contexts have local state; ordinary graph transfer if needed; no implicit distribution or synchronization; cancellation follows existing cooperative semantics; persistence and incremental IDE editing may later need distinct versioned formats/document layer, not a present obligation. Alternative runtime and Bytecode DSL evolution do not change source data. Biggest regret would be many continuously edited incomplete documents; add recovery/document layer independently, potentially adapt private recognizer, retain strict API. Deferred canonicalization is a later syntax transformation, not re-lexing; formatter can consume retained pieces; no global caches, green/red trees, parent pointers, visitor institution, interning or speculative bridge.

## Normative reconciliation and invariant check

Grammar detailed sections and later clauses govern over incomplete compact EBNF. Preserve six reserved words, Unicode 17 NFC, exact logical NEWLINE/layout, separators, all primary/postfix/target/Closure/argument/object/map/operator/contextual forms; no trailing commas; reserved member names valid. Contextual recognition precedes D237 named reinterpretation. D143 duplicate targets and equal Map keys syntactically valid; duplicate explicit named labels and parameters rejected. Preserve ^ vs return spelling and exact contextual exclusion for mutation rooted at return. Match commits to table grammar and retains RHS as written. If eager condition, while/ until reevaluated closures, for ordinary Range/each/eachStep and match caseOf are later canonicalization, not execution here. Source import is data, no lookup. The Java parser and source facts are differential implementation evidence, not normative authority. Preserve all earlier D271 and PLAT079-C1 invariants, ordinary error/object/Actor semantics, no new Java production, only long/double/boolean guest primitives, ordinary message semantics and specialized hot paths, no workaround through obsolete infrastructure. Explicit deltas approved: one package MODULE and parse operation; three-slot result; opt-in retention; mutable ordinary records; exact schema/spans; strict only; package errors; resource limits; no synthetic closure/argument/lowering. No invariant reopened. Applicable full normative audit not certified; do not silently repair spec or mark it complete.

## I189 acceptance (one integrated slice when gate released)

1. Protos-only production parser, one existing strict Lexer call, no Highlight/new lexer/host bridge or changes to runtime.
2. Exact schema, identities, independence, optional retention, spans, order, empty source.
3. Full normative syntax positive/negative matrix including all contextual shape boundaries, comments/newlines, D237 priority, D143 duplicates, Map keys, reserved members and invalid super-as-value.
4. Differential Java ProtosParser.forTooling and ProtosParserSourceFacts projection: compare fields, child order, groups and exact spans; explicit scalar conversion; normalize Java root Sequence, expression-body synthetic Sequence, trailing Closure and contextual for binder/ body, match table, literal true/false/null. Compare source facts (separators, bare/parenthesized, trailing, else, until), not Java class identity. No broad normalization or production adapter. Normative mismatch must be surfaced, not silently allowlisted.
5. Exact repository corpus, including own parser and lexer source, core/library/tools/examples/tests/tutorials and actual Markdown Protos fences, plus existing Java syntax fixture inputs; distinguish valid/negative/incomplete cases; explicit counts and exclusions; use larger explicit budgets as needed, never presentation caps. Default bounded hosted package run; expensive full corpus opt-in and fail closed, batches rather than processes per case.
6. Lossless fidelity including Unicode supplementary, BOM/NUL admission, CR/LF/CRLF, trivia, escapes, exact raw text; no repeating Unicode-table conformance absent relevant changes.
7. Deterministic errors, inclusive limits, nested/flat/chain stress, malformed EOF, fresh errors and no residual state; avoid quadratic growth and stack overflow, validate no source effects or implicit capabilities, ordinary isolation and cancellation.
8. JVM and installed Linux x86_64 Native functional parity, measured cold/warm, allocation/throughput/retained memory and guest Tier-2 evidence where meaningful. Native Image host compilation is not guest Tier-2 evidence. No invented measurements or performance thresholds.
9. Existing test discovery/impact, package staging/locks and documentation preserved; human runs focused checks then final applicable integrated gate, updates Maven version/CHANGELOG only after tests and immediately before commit/push. No production tests, builds or benchmarks executed by coordination agent. I189 remains blocked until D271 ratification; no additional issue or publication slices.

The final audit and exact-ratification postconditions remain outstanding; no new approval request for the unchanged candidate is required merely to record the existing approval. Any substantive conflicting delta must be surfaced separately.
