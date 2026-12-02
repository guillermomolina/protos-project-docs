# I191 — Standard Library source analysis publication and acceptance

Date: 2026-12-02. Historical implementation evidence, not a normative specification or a public release announcement.

## Publication and authority

- PROTOS_REVISION: [e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8](https://github.com/guillermomolina/protos/commit/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8), verified on main, `I191: Promote source analysis to the Standard Library under std:source`. Implementation version 0.4.266-SNAPSHOT; normative specification revision 0.1.523. No tagged release is claimed.
- [I191 #1252](https://github.com/guillermomolina/protos/issues/1252) implements [D272 #1251](https://github.com/guillermomolina/protos/issues/1251). [Owner-ratified D272-C1 placement decision](https://github.com/guillermomolina/protos-project-docs/blob/241ceaf07a9d03483f40739f6bcbf8774d94285c/docs/project/decisions/language/D272_C1_FRONTEND_STANDARD_LIBRARY_RATIFIED_2026_12_02.md).
- Public modules: [lexer](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/protos/lib/source/lexer/module.protos), [highlight](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/protos/lib/source/highlight/module.protos), [parser](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/protos/lib/source/parser/module.protos). [Normative contract](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/spec/semantics/SOURCE_ANALYSIS.md), [user guide](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/docs/guide/library/source.md), [changelog](https://github.com/guillermomolina/protos/blob/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8/CHANGELOG.md).

## Implemented delta

The three public modules and fifteen private implementation/data files are under protos/lib/source. Ordinary lowercase std:source/lexer, std:source/highlight and std:source/parser replace the separately managed first-party package. Manifest and lock are removed. Core and Libraries are the only first-party production categories; the package system serves third-party software. No aggregate module, new resolver or production Java changes appear in the published delta. Existing lossless Unicode 17 source, strict/recovering recognition, written Surface AST, error occurrence identity, budgets, source retention, Actor-local ownership and authority-free analysis remain the contract. The source library does not execute analyzed code. Tests, private Unicode whitebox, fidelity fixtures, benchmarks, scripts, generator path, notices and documentation were relocated or reconciled. The normative source-analysis owner and Error registry are published.

## Acceptance

Provenance: maintainer-supplied local transcripts and explicit final confirmation. The coordination agent did not run product builds or tests.

| Gate | Actual result |
|---|---|
| Static and test compilation | PASS after whitespace correction; Python script compilation, validation-impact tests and directory limit checks reported successful. |
| Initial canonical source conformance | 149 completed, 6 infrastructure failures (NonTransferableValue). Six assertion-only Test bodies ending in for expressions were corrected to return null. No Actor transport or runtime change. |
| Canonical source conformance rerun | PASS, 149/149, 132 s. Seven progress groups: LexerContract 12, LexerRecognition 23, LexerRecovery 11, HighlightContract 10, ParserContract 22, ParserGrammar 44, ParserLimits 27. |
| Ownership and exact manifest/group classification | PASS, 2/2 (157.0 s and 9.437 s). The initially attempted public CLI class was interrupted after about 15 minutes; redundant new multi-invocation source scope test removed, coverage retained in existing hosted policy/manifest tests and public library execution. |
| Bounded differential and public module lifecycle | PASS, 7 executed / 0 failures / 0 errors; 2 exhaustive differential tests intentionally skipped. SourceAnalysisModuleTest 2, LexerDifferentialTest 2, ParserDifferentialTest 3. |
| Module runtime, packaged Core, resolver, corpus completeness | PASS, 61/61 (28 + 5 + 16 + 12), 0 skipped. |
| Strengthened ordinary packaged-resource test | PASS, 1/1, 31.89 s. Existing option-free Context checks all three source modules and asserts Core origin is the Truffle packaged resource cache, not the checkout. |
| Final make check / make test and whitespace | Owner reports all local tests pass, git diff check clean, and product commit pushed. No full-suite counts invented. |

The focused evidence above was collected on the pre-bump 0.4.265-SNAPSHOT candidate; the published version is 0.4.266-SNAPSHOT. Owner explicitly rejected repeated manual extraction of distributions as an ordinary library acceptance step and requested a normal automated test instead. The existing packaged-resource integration test was strengthened and passed; the distributed-JAR probe was also updated. No fresh installed ZIP or Native acceptance execution for I191 is claimed; final distribution verification belongs to the existing distribution/release pipeline. This record does not claim that such pipeline runs passed. Historical I185/I189 acceptance remains historical, not I191 executable evidence. No benchmarks or exhaustive differential/Unicode measurements repeated.

## Coordination boundaries

I191's placement implementation is published and locally accepted. D272-C1 is the approved placement correction, not production bootstrap completion. [I190 #1249](https://github.com/guillermomolina/protos/issues/1249) and [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) remain independent: reconcile actual bootstrap generator, canonical MODULE/SOURCE identities, manifests and trusted seed with this exact revision, preserving feasibility and cutover gates. No I190 changes are present in this commit and no seed regeneration or bootstrap PASS is claimed. WEB016 may consume the ordinary std modules once a suitable release exists; no downstream checkout or release validation is inferred.

Publication authorized explicitly by the owner for this documentation record. Product AGENTS.md, COORDINATION.md, CHANGELOG, exact commit file inventory, source-analysis normative owner, I191/D272/I190 issue records and docs AGENTS.md, docs/project/README.md and prior I189 evidence inspected. Text checked for trailing whitespace and final newline before publication; the connector has no local docs Git checkout, so no separately executed docs git diff --check or Project routing verification is claimed.
