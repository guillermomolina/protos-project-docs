# PERF062 — Markdown optimization publication and acceptance

Date: 2026-12-05. Non-normative evidence for the Markdown slice of [PERF062 #1313](https://github.com/guillermomolina/protos/issues/1313), not closure of the cross-library investigation.

## Revision and publication

- Baseline: [ea31c4ce604d65c57df383c75faeb7b989a3dc59](https://github.com/guillermomolina/protos/commit/ea31c4ce604d65c57df383c75faeb7b989a3dc59).
- PR: [#1314](https://github.com/guillermomolina/protos/pull/1314), head `8aedf8907b9d41b97b3aeb1fb5cd6815b2800118`; merged 2026-12-05 17:54:41 UTC.
- Integrated main revision: [423d8b3e8f942fce867727ac8f75f526a04a2e49](https://github.com/guillermomolina/protos/commit/423d8b3e8f942fce867727ac8f75f526a04a2e49).
- CI tested merge candidate: `a234253a66d9940cc2e8ea499511a67ad0bde497`. GitHub commit metadata verifies identical tested and integrated tree SHA `45bb2b544c8fa48a52325539cac1aa9b45a58275`.
- 27 changed files, 1075 additions, 212 deletions: 17 library modules, nine conformance files and one [pending changelog fragment](https://github.com/guillermomolina/protos/blob/423d8b3e8f942fce867727ac8f75f526a04a2e49/changelog/pending/PERF062-markdown.md). No production Java or public API changes. Development version remains 0.4.286-SNAPSHOT under release-cycle versioning.

## Implemented scope

- Source storage: dense Integer Arrays for original scalars, columns and line starts; explicit origins for synthetic characters; flat composite range descriptors; bounds-preserving direct range append.
- Builders: fixed-size chunks with a direct first value and lazily allocated Map, exact-length final Arrays, reduced intermediate text construction.
- Inlines: retain raw source intervals until materialization; lazy UTF-8 output buffers; preserve transformed-text provenance, delimiter handling and GFM projection.
- References, entities and HTML/autolinks: normalized UTF-8 reference keys, indexed ASCII candidate comparisons and prepared fixed prefixes; direct scalar scanning.
- Parser: reuse child-frame Arrays across visits and materialize final children once; preserve independent public AST identities, source positions and resource budgets.
- Conformance: expanded source positions, block and inline grammar, GFM, references, Unicode, resource limits, adversarial inputs and identity/isolation coverage.

## Validation

Maintainer-supplied local logs: `git diff HEAD --check` clean; `make test-protos-lib LIB=markdown` BUILD SUCCESS (32.113 s packaging), 2,988/2,988 tests passed, zero failed (222 s test invocation). Breakdown: 184 library tests, 652 CommonMark 0.31.2, 27 GFM extension cases, 2,125 named entity cases. Final `make check-all` PASS, including 1,614/1,614 Core cases, zero failed. Owner confirms all local tests pass. No local exhaustive suite duplication requested.

[Required FULL CI 47548222525](https://github.com/guillermomolina/protos/actions/runs/47548222525): final attempt 2 completed successfully; 20/20 jobs PASS including `protos-pr-exhaustive`, four Java parallel shards, Java serial, compilerability, native-image, foreign providers and all eight Protos suite shards.

Attempt 1 [Core shard 2 job 145762508197](https://github.com/guillermomolina/protos/actions/runs/47548222525/job/145762508197) reported 806/807 passing and infrastructure-aborted on the unchanged 10,000-deep recursive Closure regression. The test blob is identical at baseline and integrated revision (`4229f3af7e05d23bb2abc5f479e4ff1332f8f29f`). This is consistent with [BUG044 #1225](https://github.com/guillermomolina/protos/issues/1225), blocked by [upstream #15311](https://github.com/oracle/graal/issues/15311); the job log does not reveal the original exception. Successful retry is not a BUG044 fix or proof that the underlying problem is resolved.

## Limits and disposition

The pre-change website attribution recorded in #1313 remains historical evidence (113,032-byte source, 41,857 ms instrumented Markdown parse; inline parsing/materialization 27,719 ms). No after-change benchmark, throughput comparison, allocation profile or deployed website improvement was measured in this slice. No quantitative speedup is claimed.

Markdown implementation and integration are complete. PERF062 remains open for its wider cross-library investigation and independently scheduled follow-up work. Other libraries, website deployment and quantitative comparison are outside this publication.
