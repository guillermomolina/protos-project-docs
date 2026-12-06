# PERF062 — XML optimization publication and acceptance

Date: 2026-12-06. Non-normative evidence for the XML implementation slice of [PERF062 #1313](https://github.com/guillermomolina/protos/issues/1313), not closure of the cross-library investigation.

## Revision and publication

- [PR #1321](https://github.com/guillermomolina/protos/pull/1321), merged at 06:16:28 UTC. Final head `64f249e8a5c23ceac2018d8e32dfdc8b530ec69f`; base `d93d97e73a52efbc887bf14d7480d3f2f8509bc1`.
- Integrated revision [`df3fc855612ef5329235cdf281c14cd59e85c085`](https://github.com/guillermomolina/protos/commit/df3fc855612ef5329235cdf281c14cd59e85c085), Maven `0.4.286-SNAPSHOT`.
- CI tested merge `7b1ce7d1cc90417fa49d5a972b6e5407254336ee` and integrated commit have identical tree `41daac404cf5246a6aba66a5081de70ee686750a` and identical ordered parents, verified through GitHub Git metadata.
- 23 changed files, 1,030 additions, 203 deletions: 11 library modules, 11 conformance files and [pending changelog fragment](https://github.com/guillermomolina/protos/blob/df3fc855612ef5329235cdf281c14cd59e85c085/changelog/pending/PERF062.md). No Java production changes.

## Implemented scope

- Indexed UTF-8 scanning and scalar classification avoid redundant per-scalar encoding and repeated QName validation.
- Parser, namespace processing and references reduce intermediate representations; retain incremental boundaries, Unicode handling, namespace resolution and duplicate checks.
- Escaping and serialization use bounded accumulation, direct byte-range handling and aggregate String concatenation; preserve exact escaping, resource limits and error reporting.
- Tree construction, record schemas, queries and encoding reduce redundant intermediate collection and text materialization.
- Expanded conformance covers incremental input, callback lifecycle, namespace processing, malformed input, Unicode and normalization, identity/isolation, resource limits, round trips, writer behavior and streaming stress. Public XML contracts are unchanged. Implementation remains in Protos.

## Validation

Maintainer-supplied local evidence and PR description: clean diff, XML conformance 130/130 PASS, zero failed (157 seconds); final check-all PASS including 1,614/1,614 Core and tool cases, zero failed (29 seconds). Local tests were not independently rerun.

[Required exhaustive PR CI 47615761325](https://github.com/guillermomolina/protos/actions/runs/47615761325): attempt 1, 20/20 jobs PASS including four Java parallel shards, Java serial, compilerability, Native Image, foreign providers, both Core shards, all six library shards and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47615761325/job/145979330131). The gate completed before merge.

The earlier [run 47601636344, Java parallel shard 3](https://github.com/guillermomolina/protos/actions/runs/47601636344/job/145931543204) failed in unchanged HTTPS loopback fixture code, not XML. The final candidate includes the independent BUG050 HTTP/HTTPS fixture repairs. [Final Java shard 3](https://github.com/guillermomolina/protos/actions/runs/47615761325/job/145976135035) reports HTTP URL client integration 19/19 PASS (41.05 seconds for the class), shard 1,882 tests, zero failures/errors, 13 skipped, BUILD SUCCESS. See [BUG050 follow-up evidence](../BUG050/BUG050_HTTP_FOLLOWUP_PUBLICATION_2026_12_06.md).

[Post-merge push CI 47617089941](https://github.com/guillermomolina/protos/actions/runs/47617089941) was pending at the publication checkpoint; no final post-merge result is asserted.

## Disposition

XML implementation and publication complete. PERF062 remains open for its wider String/Bytes/collection representation investigation, inventory and remaining library work, consistent with the earlier Markdown slice and owner clarification separating PERF063. No controlled XML benchmark, allocation profile, numeric speedup or deployed release improvement is claimed.

## Post-publication verification — 2026-12-06

The post-merge push [CI 47617089941](https://github.com/guillermomolina/protos/actions/runs/47617089941) at the integrated XML revision ended cancelled (no job records returned), not failed and not a completed acceptance run. A subsequent main push [CI 47617321787](https://github.com/guillermomolina/protos/actions/runs/47617321787) at `f098fe0fdea659e42a43e02fd2018b356f79d234` completed successfully; GitHub comparison confirms that revision is a descendant of the XML integration (three commits ahead, zero behind). No cancellation cause is asserted. The exact XML candidate's mandatory pre-merge exhaustive gate remains 20/20 PASS, with the tested and integrated trees and ordered parents verified identical. The XML slice remains published and complete; the wider PERF062 issue remains open/Ready.
