# BUG070 — Integration queue stopped by a rebase conflict: publication and closure

Historical, non-normative implementation evidence for [BUG070 #1708](https://github.com/protoslang/protos/issues/1708).

## Publication

- [PR #1718](https://github.com/protoslang/protos/pull/1718): merged 2026-12-25 08:43:42 UTC.
- Substantive commit and validated head: [`a3af92388d79a0cdd36073cce24a048225473783`](https://github.com/protoslang/protos/commit/a3af92388d79a0cdd36073cce24a048225473783), on `main` at `d1c9470b0109d162017ddb2284619a536ccb9c5b`.
- Finalized head: [`812d87083709081c60d42c9b114bcda6a07fd865`](https://github.com/protoslang/protos/commit/812d87083709081c60d42c9b114bcda6a07fd865). It changes only the changelog, the consumed fragments and the version.
- Integrated revision: [`2e0401f4fe6bcc5eb5f6ea7a8c71249c1036bc17`](https://github.com/protoslang/protos/commit/2e0401f4fe6bcc5eb5f6ea7a8c71249c1036bc17), 0.4.368-SNAPSHOT. Its tree, `48b2bdf2cf10d4cf6f19ef204eb00b3749474db7`, is identical to the finalized head's tree.

The same PR also contains a separate `DOC` commit that changes `AGENTS.work/PUBLICATION.md`: ordinary maintainer Pull Requests are created with Auto-merge enabled. It is not part of the BUG070 repair.

## Cause and repair

`tools/merge_metadata/coordinate.py` recognized only `base changed` as a rejection specific to one PR. When GitHub answered `PullRequest::RebaseConflictError`, the whole run failed and later candidates were not processed.

- That exact text is now in `UNREBASABLE_REASONS`, so the skip established by BUG061 applies: the PR is reported with a warning and the next candidate is processed.
- The PR is skipped only after a new read confirms that `main` and the effective selection have not changed.
- `CONTRIBUTING.md` names the new rejection and its recovery.

No specification, language or public API change.

## Validation

- Complete `tools/tests/test_merge_coordination.py`: PASS.
- `make check-all`: PASS.
- [FULL CI 51751956306](https://github.com/protoslang/protos/actions/runs/51751956306) on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51757043815](https://github.com/protoslang/protos/actions/runs/51757043815) on the finalized head: success.

Local programs and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The exact rejection skips only that PR head, after confirming that `main` and the selection have not changed | Met, tested, including concurrent changes of `main` and of the head |
| Head mismatch, permission, rate limit and transport failures remain fatal | Met: only the exact text was added. Head mismatch, rate limit and the same text with an HTTP 502 suffix are tested; permission failures have no dedicated case |
| The expected-head guard, the limit of one branch mutation per execution and the finalization contract stay unchanged | Met: that code was not modified |
| Regressions cover the new rejection, and `CONTRIBUTING.md` names it | Met |

## Limits

- The regressions simulate GitHub's rejection. The new skip had not been observed against live GitHub when this record was written.
- The cause of GitHub's rejection of #1689 was not confirmed. The Issue describes the likely one.
- An affected branch still needs an ordinary merge of `main`.
