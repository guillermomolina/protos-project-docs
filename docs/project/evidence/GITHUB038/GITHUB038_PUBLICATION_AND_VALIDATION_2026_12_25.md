# GITHUB038 — Queued branches with merge commits: publication and closure

Historical, non-normative implementation evidence for [GITHUB038 #1764](https://github.com/protoslang/protos/issues/1764). All times are 2026-12-25 UTC.

## Publication

| PR | Merged | Integrated revision | Version |
|---|---|---|---|
| [#1765](https://github.com/protoslang/protos/pull/1765) | 17:19:01 | [`d245ce0b1654b64eae2d2e9e844395557f23fd4d`](https://github.com/protoslang/protos/commit/d245ce0b1654b64eae2d2e9e844395557f23fd4d) | 0.4.384-SNAPSHOT |

## Problem

The integration queue updated stale branches only by rebase. A branch whose conflicts had been resolved by merging `main` hit the same conflicts again, so GitHub rejected the rebase and the PR had to be updated by hand after every integration.

## Result

- A stale branch with merge commits that are not in `main` is updated with `updateMethod: MERGE`.
- Any other branch is rebased. If GitHub rejects the rebase as impossible and nothing has changed, the merge is attempted.
- A PR rejected by both methods is reported and skipped. A merge request that fails in transport or with an HTTP error still fails the run.
- The expected-head guard, the limit of one effective mutation per execution and the App permissions did not change.

The owner approved the matching extension of the GITHUB031 exception in `AGENTS.work/PUBLICATION.md`. `CONTRIBUTING.md` describes the behavior. The change has no effect on the language, Standard Library, guides or examples.

## Validation

- Maintainer run: `test_merge_coordination.py` 46 passed, `test_merge_evidence.py` 33 passed, `test_verify_toolchain.py` and `verify_toolchain.py` PASS, `make check-all` 1,632 passed and 0 failed.
- FULL validation: [51818719469](https://github.com/protoslang/protos/actions/runs/51818719469), success.
- Acceptance: [51820725676](https://github.com/protoslang/protos/actions/runs/51820725676), success.
- The integrated tree is identical to the accepted tree: `ef463516b99c17612ee6ad91c443947a4ab21211`.

## Live queue evidence

[#1732](https://github.com/protoslang/protos/pull/1732) (I224) contained merges of `main`, one of them with a change of its own.

| Time | Event |
|---|---|
| 16:50:05 | Before this change, the coordinator reports `PullRequest::RebaseConflictError` for #1732 and skips it ([51817184044](https://github.com/protoslang/protos/actions/runs/51817184044)) |
| 17:19:01 | #1765 is integrated |
| 17:19:28 | The coordinator requests a native `MERGE` update of #1732 from head `02a40f42a95fa6f4d3286f4e382d36df2cab60b9` ([51820808878](https://github.com/protoslang/protos/actions/runs/51820808878)) |
| 17:19:30 | FULL validation starts for the resulting merge commit `b1ab454d2026ca7248d6d609c3e5cbdf8a5e4a7a` and later succeeds ([51820869163](https://github.com/protoslang/protos/actions/runs/51820869163)) |
| 17:35:09 | The coordinator finalizes #1732 as 0.4.385 ([51822711578](https://github.com/protoslang/protos/actions/runs/51822711578)) |
| 17:35:51 | #1732 is integrated as `a0ad7f63e2911bcd88090ac540d8159923c27373` |

The parents of `b1ab454d2` are the previous head and `d245ce0b1`. The change made inside the earlier merge `6242cc6d54c5fbfe83f68bdcdc4735fbfbf1f01a` was kept: `ProtosI144FfmFixtureAbiTest.java` is blob `667b4e5f7106e9ba92e2bb1a0b668aa3a9091a4e` both there and in the integrated revision.

## Limits

- Not exercised live: the merge attempted after a rejected rebase, and a PR rejected by both methods. Regression tests cover them.
- A real conflict with `main` still needs the author. After #1732 was integrated, GitHub reports [#1727](https://github.com/protoslang/protos/pull/1727) as `CONFLICTING`.
