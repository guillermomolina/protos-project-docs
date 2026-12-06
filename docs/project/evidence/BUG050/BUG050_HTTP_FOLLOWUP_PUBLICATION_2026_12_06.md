# BUG050 — Plain HTTP response-close follow-up and acceptance

Date: 2026-12-06. Follow-up to the [initial HTTPS publication](BUG050_HTTPS_LOOPBACK_CLOSE_PUBLICATION_2026_12_06.md), which remains historical evidence.

## Recurrence and correction

[BUG050 #1329](https://github.com/guillermomolina/protos/issues/1329) was reopened after [PERF069 PR #1338, run 47611500118, attempt 1 Java shard 3](https://github.com/guillermomolina/protos/actions/runs/47611500118/job/145965994860) failed in plain HTTP: `largeBinaryHttpBodyIsBufferedExactlyAndTheTransportCloses:708`, `Origin.afterResponse:862`, `Origin.readToEnd:939`, `SocketTimeoutException`. The tested candidate `3baa15cf598c2b017f51b08299aca3a6f26afb06` contained the initial TLS correction; HTTPS passed. The plain HTTP branch still used the request-read budget for post-response closure and verified payload before closure observation.

[PR #1343](https://github.com/guillermomolina/protos/pull/1343) applies the existing response-close socket budget to plain HTTP and checks closure immediately after guest invocation, before Java payload traversal. No further deadline increase beyond the existing TLS budget, no production changes and no removed assertions. One test file, three additions and one deletion. Five-second request/accept and Future-observation budgets, 30-second response-close socket inactivity and JUnit bounds remain.

## Publication and validation

- Head `aed691a546631620bee82d1207bcd34fbd3a3b56`; base `f51d60689206874800135424820c17f39b57cfd4`.
- [Integrated revision `d93d97e73a52efbc887bf14d7480d3f2f8509bc1`](https://github.com/guillermomolina/protos/commit/d93d97e73a52efbc887bf14d7480d3f2f8509bc1), merged 05:56:24 UTC.
- Maintainer reports local HTTP/HTTPS class 19/19 PASS, clean diff, check-all PASS and 1,614/1,614 Core/tool cases.
- [FULL PR CI 47615248846](https://github.com/guillermomolina/protos/actions/runs/47615248846), first attempt, 20/20 jobs PASS. [Java parallel shard 3](https://github.com/guillermomolina/protos/actions/runs/47615248846/job/145974327360): HTTP/HTTPS class 19/19 PASS (37.72 seconds class duration), 1,882 tests, zero failures/errors, 13 skipped. Tested merge `250b305f75ee098c013ccb4ac1c0cc6b04afc21d` and integrated commit have identical tree `69817344f9bda54f818133c5aeb27b37446e5080`.
- Timing exception: the PR was merged before the exhaustive check completed at 06:14:18 UTC. The exact-tree successful result is retrospective acceptance, not evidence that the pre-merge gate was enforced for this PR. No claim is made about the mechanism used to merge.
- Independent downstream [XML PR #1321 CI 47615761325](https://github.com/guillermomolina/protos/actions/runs/47615761325) based on the integrated follow-up: first attempt 20/20 jobs PASS, including [Java shard 3](https://github.com/guillermomolina/protos/actions/runs/47615761325/job/145976135035) with HTTP/HTTPS 19/19 PASS and the same full-shard counts. Its tested and integrated trees are identical. See [XML publication evidence](../PERF062/PERF062_XML_PUBLICATION_2026_12_06.md).
- [Post-merge push CI 47615439935](https://github.com/guillermomolina/protos/actions/runs/47615439935) was still in progress at checkpoint.

## Disposition

Both fixture paths are now corrected, exact-tree exhaustive validation is successful and a subsequent independent PR passed the formerly failing lane. Close the correction as completed. This is not a deterministic proof that every historical timeout has the same cause or that future transport failures are impossible. Investigate actual transport cleanup if the error recurs; do not extend deadlines again as a substitute for diagnosis.
