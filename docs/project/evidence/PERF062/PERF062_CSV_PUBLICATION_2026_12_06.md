# PERF062 — CSV optimization publication and acceptance

Date: 2026-12-06. Non-normative evidence for the CSV implementation slice of [PERF062 #1313](https://github.com/guillermomolina/protos/issues/1313), not closure of the cross-library investigation.

## Revision and publication

- [PR #1349](https://github.com/guillermomolina/protos/pull/1349) merged into main at 15:49:19 UTC. Final head `15d934728f113e3469bf30007eff817d23542d18`; integrated revision [`1abcaa5ce92947cc47d1f3478115147afc23896a`](https://github.com/guillermomolina/protos/commit/1abcaa5ce92947cc47d1f3478115147afc23896a), parent `2723a55555e7beecee0816bf99d16e3c8c1ae635`.
- Final PR head and integrated commit have the identical Git tree `afa84cf64dbad1700de8d78f796621d802459c85`. Maven version at integration: `0.4.286-SNAPSHOT`. This is source integration, not release publication.
- Nine changed files: three CSV production modules (including private Builders and ByteRanges), five CSV test files and [the uniquely named changelog fragment](https://github.com/guillermomolina/protos/blob/1abcaa5ce92947cc47d1f3478115147afc23896a/changelog/pending/PERF062-CSV.md). Zero Java files. GitHub reports 1,470 additions and 263 deletions.
- The add/add conflict with the XML fragment was resolved by giving CSV its own pending fragment; XML history was retained.

## Implemented scope

- Indexed UTF-8 byte-range scanning and integer parser states replace repeated scalar-level field accumulation. Encode each feed once; defer field decoding and materialize spanning or escaped fields when required.
- Private reusable chunked accumulators reduce repeated array reconstruction, preserving fresh independent emitted rows and clearing retained references on reuse.
- Encoder uses early quoting detection and indexed byte-run emission; preserve quoting, row ordering and incremental parser grammar, CR/LF boundaries, Unicode, callback failure lifecycle and text adapter contracts.
- Regression tests cover arbitrary feed partitions, empty feeds, doubled quotes, Unicode, large fields, wide rows, mutable row independence and asynchronous adapters. Implementation remains in Protos without public API or runtime infrastructure changes.

## Validation

Maintainer-supplied local evidence: Maven build successful; CSV focal suite completed 33 ordinary passing cases and one infrastructure-aborted case (NonTransferableValue). The partition-equivalence test was corrected to return explicit null after its final for loop instead of the mutable iteration receiver; its assertions and coverage were preserved. Exact single-case rerun passed, giving 34/34 across the two executions. Clean git diff check and final make check-all passed, including 1,614/1,614 Core/tool cases in 30 s. No new PE risks reported; two historical baselined risks remain. Local tests were not independently rerun.

[Required PR CI 47666111341 (#2626), attempt 1](https://github.com/guillermomolina/protos/actions/runs/47666111341) completed successfully for final head `15d934728f113e3469bf30007eff817d23542d18`. All 20 listed checks passed, including four Java parallel shards, Java serial, compilerability, Native Image, foreign providers, two Core and six library shards, discovery plans, prepare and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47666111341/job/146144147718). The final head and integrated tree are identical; no independent synthetic merge tree check is asserted.

At the publication checkpoint [post-merge CI 47669246238](https://github.com/guillermomolina/protos/actions/runs/47669246238) was in progress; [automatic PR rebase run 47669246209](https://github.com/guillermomolina/protos/actions/runs/47669246209) completed successfully. No post-merge CI result inferred.

## Disposition

CSV implementation and publication complete. PERF062 remains open/Ready for the wider cross-library inventory and synthesis; no Review transition. No controlled CSV benchmark, measured speedup, allocation count or deployed-release improvement is claimed.
