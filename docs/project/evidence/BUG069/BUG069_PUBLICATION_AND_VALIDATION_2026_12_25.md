# BUG069 — Descendants left running by an interrupted publication validation: publication and closure

Historical, non-normative implementation evidence for [BUG069 #1698](https://github.com/protoslang/protos/issues/1698).

## Publication

- [PR #1715](https://github.com/protoslang/protos/pull/1715): merged 2026-12-25 07:13:11 UTC.
- Substantive commit and validated head: [`e29dc03eace01bf781c1da020d0378ad9110876e`](https://github.com/protoslang/protos/commit/e29dc03eace01bf781c1da020d0378ad9110876e), on `main` at `6ffd5106b22d19d5460541f73b43fbfd27c2e4a7`.
- Finalized head: [`44c47d48dd08c96acf6f64606861b836d4f0d3c5`](https://github.com/protoslang/protos/commit/44c47d48dd08c96acf6f64606861b836d4f0d3c5). It changes only the changelog, its fragment and the version.
- Integrated revision: [`f3ba3b2f5fb56ac85f22e6712c3ad1a9b86606b6`](https://github.com/protoslang/protos/commit/f3ba3b2f5fb56ac85f22e6712c3ad1a9b86606b6), 0.4.365-SNAPSHOT. Its tree, `5565281126ad2e3ee5324af83943a2d95e738e5b`, is identical to the finalized head's tree.

## Cause and repair

After an interruption, `_terminate_group` in `scripts/publication_validation.py` sent SIGTERM to the process group and waited only for the direct child. When that child exited, the function returned, and a descendant that ignored SIGTERM never received SIGKILL.

The maintainer ran the Issue's reproduction on Linux before any change. It confirmed the defect: `pgrep` still listed `sleep` and exited with 0.

- The script now waits up to 10 seconds for the whole group after SIGTERM, then sends SIGKILL to whatever remains.
- The direct child is reaped last. Its PID is also the group identifier and cannot be reused before then.
- A second interruption during the grace period brings SIGKILL forward.

No specification, language or public API change.

## Validation

- Focal: the five new tests passed.
- Complete `scripts/test_publication_validation.py`: PASS, 45 tests.
- `make check-all`: PASS.
- [FULL CI 51743485243](https://github.com/protoslang/protos/actions/runs/51743485243) on the validated head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51745418880](https://github.com/protoslang/protos/actions/runs/51745418880) on the finalized head: success.

Local programs and tests were run by the maintainer.

## Acceptance criteria

| Criterion | Result |
|---|---|
| The reproduction is confirmed or refuted before any change | Met: confirmed |
| No process that remains in the group is still running, including when the direct child exits first | Met, tested |
| Processes can still end after SIGTERM before SIGKILL | Met, tested with a descendant that needs time to clean up |
| A group that has already ended is not an error, and no unrelated group can be signalled | Met: the first part is tested; the second follows from reaping the child last, with a test that an already reaped child is never signalled |
| A regression test covers a descendant that ignores SIGTERM | Met |
| The original interruption is still reported to the caller | Met, tested |

## Limits

- The Issue's reproduction script was not run again after the repair. The regression test covers the same case.
- The second interruption during the grace period has no dedicated test.
- Group membership is read from `/proc`. Without it, the full grace period always elapses before SIGKILL. That path was not tested.
- SIGTERM sent to the script itself still ends Python without this cleanup. This comes from reading the source, was not reproduced and is outside the Issue.
