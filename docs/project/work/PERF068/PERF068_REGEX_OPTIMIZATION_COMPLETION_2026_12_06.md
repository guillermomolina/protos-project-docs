# PERF068 — Regex compilation, matching and text materialization

## Publication and scope

- [PERF068 #1333](https://github.com/guillermomolina/protos/issues/1333)
- [Merged PR #1334](https://github.com/guillermomolina/protos/pull/1334), 2026-12-06 07:58:43 UTC.
- PROTOS_REVISION: [94450516494fa911808898687c4c71f9740be781](https://github.com/guillermomolina/protos/commit/94450516494fa911808898687c4c71f9740be781).
- Initial submitted commit: `b81aba7c551a1615618327bc7eac095e24efdbca`; final PR head: `39960018e9699625cc6a1dfa4b2c58689293c5ea`.
- 24 paths: 11 production Protos files, 12 Regex test files and one independent [pending changelog fragment](https://github.com/guillermomolina/protos/blob/94450516494fa911808898687c4c71f9740be781/changelog/pending/PERF068.md).
- Related investigation: [PERF062 #1313](https://github.com/guillermomolina/protos/issues/1313). This publication does not close its broader scope.

## Implementation

- Compiler: indexed chunk accumulators for dense storage, balanced character-class unions and lazy property caching.
- Matcher: numeric operation and assertion codes, reusable operation-local workspaces and generation-marked dense deduplication, with sparse identities retained where needed; capture arrays copied only when a value changes.
- Ranges and text: scalar-set normalization excludes surrogate code points, direct set subtraction and UTF-8 byte-range copying reduce intermediate work; leading U+FEFF is preserved.
- Replacement and split consume internal spans directly rather than constructing public Match values and unused capture Strings.
- Preserve prioritized Thompson matching, leftmost-first semantics, nullable and arbitrary-precision counted repetition, absent versus empty captures, Unicode scalar coordinates, zero-width traversal, public API and Actor isolation. No Java, Core or normative specification changes. No manual version bump.

## Validation and limitations

| Evidence | Result |
| --- | --- |
| Maintainer-reported focal Regex suite | 141/141 passed |
| Maintainer-reported local `make check-all` | PASS; general Protos suite 1614/1614, 29 s |
| Maintainer-reported diff check | PASS |
| [Final candidate CI run 47623807826](https://github.com/guillermomolina/protos/actions/runs/47623807826) | completed, success |
| [Required exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/47623807826/job/146005777861) | success |

The initial three focal infrastructure failures were caused by test bodies returning non-transferable Arrays through terminal iteration expressions. Adding a final transferable `true` after existing assertions resolved all three without changing production or weakening assertions. The maintainer reported the subsequent clean focal run. The remote run includes successful Java serial/parallel, Protos core/library shards, foreign tests, compilerability and native-image jobs.

No new performance benchmark was executed. Reduced allocation, traversal and materialization are source-backed optimization mechanisms, not measured throughput or latency improvements. The recorded 29 seconds is general suite execution time, not a Regex benchmark.

This is non-normative implementation and closure evidence. Live status remains in the owning GitHub Issue.
