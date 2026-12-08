# PERF076 — Markdown ordinary text scanning and source-range traversal

Publication evidence, 2026-12-08. Non-normative; live coordination remains in the product repository.

## Published implementation

- Issue: [PERF076 #1412](https://github.com/guillermomolina/protos/issues/1412).
- Product PR: [#1417](https://github.com/guillermomolina/protos/pull/1417), merged into main on 2026-12-08 at 06:58:57 UTC.
- PROTOS_REVISION: [a89b91f949b9712993f9babf95b9418302be489e](https://github.com/guillermomolina/protos/commit/a89b91f949b9712993f9babf95b9418302be489e).
- Validated PR head: 8629047160e37d86f17869b17abfcf84302a677b.
- [Published pending changelog fragment](https://github.com/guillermomolina/protos/blob/a89b91f949b9712993f9babf95b9418302be489e/changelog/pending/PERF076.md).

The merged delta comprises 26 files, 1378 insertions and 558 deletions (PR metadata): 15 Markdown internals, nine conformance files, workload definitions and the pending changelog fragment. No production Java, public API, normative specification or runtime infrastructure changes. No per-PR version bump.

## Engineering changes

- Scan maximal ordinary inline intervals, including safe interior horizontal whitespace, and traverse existing dense, explicit and composite source ranges by leaf.
- Prepare physical lines during the shared UTF-8 decode; reuse unchanged dense LF intervals and complete immutable source Strings; build flat descriptors directly.
- Combine conservative GFM admission with ordinary scanning, preserve no-match token groups and use direct projection for contiguous raw text. Transformed text continues through the existing origin-preserving projection.
- Defer text buffers, small Array chunks, frame builders and reference destination/title commitment; reduce redundant block and final-tree traversal.
- Bound speculative short-destination scanning and retain indexed handling for larger destinations. Reduce repeated marker, entity, code-span, table, autolink, delimiter, HTML and Unicode-classification work.
- Preserve fresh AST construction, original Unicode scalar positions, CommonMark 0.31.2 and selectable GFM behavior, deterministic resource limits and independent final verification.
- Add 29 named regression cases (including the ATX boundary regression) and eight deterministic workload families. The initial new GFM image-description test was corrected to respect the established URL-prefix boundary rather than changing parser semantics.

## Correctness and integration evidence

| Check | Result | Provenance |
| --- | --- | --- |
| Local diff whitespace check | PASS | Maintainer's terminal output |
| Markdown focal conformance | 3105/3105 passed | Maintainer's terminal output and PR description |
| Own Markdown suite | 301/301 passed | Same focal run |
| Named entity cases | 2125/2125 passed | Same focal suite |
| Local Java smoke | 40/40 passed | PR description |
| Local Protos Core | 1614/1614 passed | Maintainer's terminal output |
| Local make check-all | PASS | Maintainer's terminal output and PR description |
| Remote exact PR head CI | PASS | [CI #2671](https://github.com/guillermomolina/protos/actions/runs/48003955851) |
| Required protos-pr-exhaustive job | PASS | Same CI run, job conclusion inspected |
| Native-image and compilerability jobs | PASS | Same CI run, job conclusions inspected |
| Integration into main | PASS | PR #1417 merge metadata |

The local focal suite reported 114 seconds for the passing test execution; this is validation timing, not a controlled performance measurement. The initial focal attempt reported one newly added test failure; the corrected run passed all 3105 cases. No tests or benchmarks were rerun for this record.

## Performance evidence boundary

The source changes remove or defer redundant work; their realized speedup has not been measured on the published revision. Preserve [PERF063 historical publication evidence](../PERF063/PERF063_MARKDOWN_PUBLICATION_2026_12_06.md), including the earlier 113032-byte editorial fixture observations (36292, 32498 and 12575 ms). The separate approximately 130 KB website Native observation of 8649 ms in issue #1412 is not a controlled comparison with those measurements. Neither is evidence of PERF076 speedup.

Targeted measurements may be collected when the owner authorizes them or in the next planned website measurement round, using identical workloads, runtime conditions and output-equivalence checks. No numeric speedup, deployment or new release claim is made.

## Disposition

PERF076 implementation and integration are complete. Keep PERF063 and PERF062 historical evidence and the independent [WEB016 consumer work](https://github.com/guillermomolina/protos-website/issues/12) distinct. No new semantic decision, additional runtime infrastructure or repeat benchmark is implied.
