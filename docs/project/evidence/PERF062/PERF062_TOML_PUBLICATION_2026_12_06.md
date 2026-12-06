# PERF062 — TOML optimization publication and acceptance

Date: 2026-12-06. Non-normative evidence for the TOML implementation slice of [PERF062 #1313](https://github.com/guillermomolina/protos/issues/1313), not closure of the cross-library investigation.

## Revision and publication

- [PR #1342](https://github.com/guillermomolina/protos/pull/1342), merged into main at 08:25:54 UTC. Final head `5c4ff7d93ab3cad17932c5a388b55c933c47cdd2`; recorded base `9fc31265745e69ed185732b937c6a1aa3307530f`.
- Integrated revision [`e9e6731537833a1e98a2e8f0e72982ea81b34b2a`](https://github.com/guillermomolina/protos/commit/e9e6731537833a1e98a2e8f0e72982ea81b34b2a), Maven `0.4.286-SNAPSHOT` as read at that revision.
- GitHub PR metadata: 25 changed files, 2,984 additions, 2,605 deletions. The changed-file inventory consists of 15 private TOML library modules (including new Builders and Utf8), nine TOML conformance files and the [pending changelog fragment](https://github.com/guillermomolina/protos/blob/e9e6731537833a1e98a2e8f0e72982ea81b34b2a/changelog/pending/PERF062-TOML.md). Zero Java files, no public API or runtime infrastructure changes.

## Implemented scope

- Recognize statements, keys and values over UTF-8 byte intervals; materialize transformed buffers only when needed. Unify key and string decoding; preserve semantic U+FEFF in content and consume a document BOM only at the document boundary.
- Replace redundant collection materialization and repeated lookups with private chunked builders, retaining table ordering/identity and iterative nested value recognition.
- Accumulate arbitrary-precision integers and decimal coefficients in radix blocks; bound exponent accumulation while retaining syntax validation, exact conversion, signed zero, infinities and NaN. Optimize temporal fraction validation and canonical scalar serialization.
- Reduce intermediate text allocations through direct byte emission and selected decimal spelling construction.
- Regression coverage includes both dialects, CRLF and comments, quoted keys and Unicode, array/table chunk boundaries, large integers, binary64 extremes, temporal compatibility, malformed inputs and independent mutable parse results.

## Validation

Maintainer-supplied local logs: `git diff --check HEAD` clean; all 24 library/test modules load; duplicate Test selectors resolved; TOML focal validation 1,013/1,013 PASS, including 129 library cases and 884 official corpus cases (442 invalid, 221 valid parser and 221 encoder cases); final `make check-all` PASS, including 1,614/1,614 Core and tool cases, zero failed, Protos tests total time 29 s. Local tests were not independently rerun. Two existing PE risks remain baselined; no new unbaselined risk was reported.

[Required PR CI 47626831657 (#2611)](https://github.com/guillermomolina/protos/actions/runs/47626831657) for the final PR head completed successfully; all 20 listed jobs passed, including Java parallel and serial, compilerability, Native Image, foreign providers, both Core shards, all six library shards and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47626831657/job/146013204000).

[Post-merge push CI 47627844333 (#2612)](https://github.com/guillermomolina/protos/actions/runs/47627844333) at the integrated revision completed successfully. [Automatic PR rebase run 47627844332](https://github.com/guillermomolina/protos/actions/runs/47627844332) also completed successfully; this does not assert which other PRs were rebased. Exact tested merge tree equality was not independently verified in this checkpoint.

## Disposition

TOML implementation and publication complete. PERF062 remains open/Ready for its wider cross-library inventory and synthesis, consistent with the earlier Markdown and XML slices. No Review transition needed. No controlled TOML benchmark, allocation profile, numeric speedup or deployed release improvement is claimed; no benchmark rerun requested.
