# BUG047 — Contextual return member lookahead correction

Date: 2026-12-02. Non-normative, revision-bound closure evidence.

- Owning issue: [BUG047 #1246](https://github.com/guillermomolina/protos/issues/1246).
- Dependent implementation: [I189 #1236](https://github.com/guillermomolina/protos/issues/1236); separate contract ratification: [D271 #1238](https://github.com/guillermomolina/protos/issues/1238).
- Diagnosed baseline: [94f4ef7dfef29445c1023bb4806e8af8410beef0](https://github.com/guillermomolina/protos/commit/94f4ef7dfef29445c1023bb4806e8af8410beef0).
- Published product revision: [1ca66d47c685efb4db8f2c107f078adcf0e902d4](https://github.com/guillermomolina/protos/commit/1ca66d47c685efb4db8f2c107f078adcf0e902d4), `BUG047: Align contextual return lookahead with member parsing`, implementation version 0.4.263-SNAPSHOT (verified POM and changelog).

## Published delta

The incumbent Java frontend's non-consuming postfix mutation lookahead recognized only an immediate identifier after DOT, although ordinary member parsing admitted six reserved spellings and continuation newlines. Eleven VALID fixtures (63–73) in the I189 bounded differential exposed incorrect NonLocalReturn roots instead of Assignment or SlotCreation rooted at the ordinary name `return`.

The published five-file commit changes TokenCursor.java, ProtosParser.java, ProtosParserContextualReturnTest.java, pom.xml and CHANGELOG.md only. The existing lookahead now skips logical continuation newlines after DOT and shares the member-name predicate with ordinary parsing. Balanced delimiter handling, cursor non-consumption, genuine contextual return and ordinary parsing diagnostics retain their existing mechanisms. No changes to normative syntax, lexer, Protos-written parser, canonicalizer, runtime, Bytecode DSL, guest primitives or hot paths; no new Java class or fallback. Existing source license headers are retained.

The four new regression methods cover all six reserved spellings and an ordinary identifier, both mutation operators, continuation layout, balanced postfix chains, genuine non-local returns and malformed/EOF candidates, including source spans and target receiver assertions.

## Implementation precedent

During the repair handoff the agent inspected the following upstream source methods on the development branches:

- [GraalPy AbstractParser.java](https://github.com/oracle/graalpython/blob/master/graalpython/com.oracle.graal.python.pegparser/src/com/oracle/graal/python/pegparser/AbstractParser.java): `lookahead(boolean, int)` reuses `expect` with mark/reset.
- [GraalPy Parser.java](https://github.com/oracle/graalpython/blob/master/graalpython/com.oracle.graal.python.pegparser/src/com/oracle/graal/python/pegparser/Parser.java): `genLookahead_expect_SOFT_KEYWORD` and `t_primary_rule` demonstrate shared token recognition and postfix target structure.
- [GraalJS Parser.java](https://github.com/oracle/graaljs/blob/master/graal-js/src/com.oracle.js.parser/src/com/oracle/js/parser/Parser.java): `lookaheadOfUsingDeclaration` and `lookaheadIsAsyncMethod` reuse admission predicates with local lookahead offsets.

These are unannotated frontend operations, not execution-node changes. Protos retains its own existing cursor and grammar; the references support the shared recognition pattern, not identical language syntax. Upstream commit identities were not captured during the original handoff; the links are navigation references, not revision-pinned external evidence.

## Human-executed validation

| Gate | Result | Context |
| --- | --- | --- |
| git diff --check | PASS | Maintainer report; initial three-file delta also checked |
| ProtosParserContextualReturnTest | 27/27 PASS | 0.097 s |
| ProtosParserNonLocalReturnTest | 7/7 PASS | 0.008 s |
| CanonicalizerReturnTest | 3/3 PASS | 0.018 s |
| I189 boundedGrammarCorpusMatchesTheJavaOracleInOnePackageRun | 1/1 PASS | 8.789 s; combined unpublished I189 + BUG047 checkout |
| make check | PASS | Maintainer reported green on combined checkout |
| make test | PASS | Maintainer reported green on combined checkout |

Focal Maven run: 37 tests, zero failures, errors or skips; BUILD SUCCESS; total 28.149 s. The differential ran unchanged on the combined checkout and reported zero failures, errors or skips. The eleven previously reported structural mismatches no longer reproduce. An earlier attempt to select the I189 test in the standalone BUG047 checkout could not find the unpublished test; this was not a parser failure and is superseded by the combined-checkout result.

The combined checkout was based on 94f4ef7df; the maintainer separated the three BUG047 files plus version/changelog into the independently published commit after validation. The exact combined pre-publication tree hash and integrated gate counts/logs were not supplied. No post-version-change rerun, independent CI result, exhaustive I189 corpus, Native parity or performance claim is made. I185 measurements were not repeated.

## Closure boundary

The published repair and maintainer evidence satisfy the bounded BUG047 acceptance. I189 remains independently open: the bounded differential blocker is resolved, not its full acceptance or D271 ratification. No new design approval or production parser cutover is implied.

Evidence provenance: maintainer-supplied local Maven output and final green/push reports, independently verified product commit and metadata through GitHub. No raw CI artifacts or additional test execution are asserted.
