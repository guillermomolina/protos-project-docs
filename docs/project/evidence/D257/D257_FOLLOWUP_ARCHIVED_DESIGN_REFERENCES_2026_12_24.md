# D257 follow-up — References to the archived concurrency design

Historical, non-normative publication evidence. The stale references were found during the research for [D257 #1121](https://github.com/protoslang/protos/issues/1121). Their correction is a separate documentation change and does not alter the [D257-E1 decision](../../decisions/language/D257_E1_NO_COMMON_DATABASE_LIBRARY_RATIFIED_2026_12_24.md).

## Publication

- [PR #1657](https://github.com/protoslang/protos/pull/1657): merged 2026-12-24 08:12:03 UTC.
- Substantive head: [`aaadf5c8a14b19e6f9536d54ce601321a6a842f2`](https://github.com/protoslang/protos/commit/aaadf5c8a14b19e6f9536d54ce601321a6a842f2).
- Finalized head: [`c31bd1305a23ad3ffe28b0cc1f49a51d89b3eb5b`](https://github.com/protoslang/protos/commit/c31bd1305a23ad3ffe28b0cc1f49a51d89b3eb5b).
- Integrated revision: [`d74a8217bc7f2685e19ef115b849c817a9050157`](https://github.com/protoslang/protos/commit/d74a8217bc7f2685e19ef115b849c817a9050157), 0.4.353-SNAPSHOT. Its tree, `28a6e4d34a2e6992a48ebf95b0a091a1ffd29e7c`, is identical to the finalized head's tree.

## Problem

Agent instructions, the documentation index and several specification files referred to `docs/design/CONCURRENCY_DESIGN.md` in the product repository. That document is now archived in this repository, so the references led nowhere. `AGENTS.work/DESIGN.md` also told agents to update or annotate it.

## Change

- The references now lead to the [archived concurrency design](../../history/protos-docs-2026-11-15/docs/design/CONCURRENCY_DESIGN.md).
- The instruction to update or annotate the archived note was removed.
- One reference in `spec/runtime/ABSTRACT_RUNTIME.md` now leads to the normative `spec/concurrency/ACTORS.md`.

Files changed, apart from the version and changelog finalization:

- `AGENTS.work/DESIGN.md` and `AGENTS.work/SPEC_MAP.md`
- `docs/README.md`
- `spec/PROTOS_LANGUAGE_SPEC.md`
- `spec/concurrency/`: `ACTORS.md`, `DISTRIBUTED_RUNTIME.md`, `FUTURES_AND_TASKS.md` and `PARALLEL_EXECUTION.md`
- `spec/runtime/ABSTRACT_RUNTIME.md`

Spec impact: references only, with no normative change.

## Validation

- `git diff --check`: clean.
- A text search of `AGENTS.work/`, `docs/` and `spec/` found no remaining references to the old path, changelogs excluded.
- [FULL CI 51540302917](https://github.com/protoslang/protos/actions/runs/51540302917), on the substantive head: 33/33 jobs.
- [Exhaustive acceptance 51542894073](https://github.com/protoslang/protos/actions/runs/51542894073), on the finalized head: success.

No local builds or tests were run for this change.
