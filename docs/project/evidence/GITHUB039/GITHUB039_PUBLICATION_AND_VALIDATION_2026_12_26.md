# GITHUB039 — Opening a minor series from a Pull Request: publication and closure

Historical, non-normative implementation evidence for [GITHUB039 #1774](https://github.com/protoslang/protos/issues/1774). All times are 2026-12-26 UTC.

## Publication

| PR | Merged | Integrated revision | Version |
|---|---|---|---|
| [#1777](https://github.com/protoslang/protos/pull/1777) | 06:21:26 | [`e06f92ff7ba84398fe9916786b1a35dabbe983d6`](https://github.com/protoslang/protos/commit/e06f92ff7ba84398fe9916786b1a35dabbe983d6) | 0.4.389-SNAPSHOT |

## Problem

Every finalized Pull Request became the next PATCH version. No tool could open a new minor series; 0.4 was opened by hand, before per-integration versioning existed.

## Result

- A Pull Request requests the next series by adding `changelog/pending/NEXT_SERIES`, with its first version as the only line, next to its ordinary fragment.
- The owner approves a series in `tools/merge_metadata/approved_series.txt`. Finalization reads the approval from the PR base, so a Pull Request cannot approve itself.
- Finalization sets `X.(Y+1).0-SNAPSHOT`, moves the closed series byte for byte to `changelog/CHANGELOG-X.Y.md`, links that archive, starts the root `CHANGELOG.md` with the new section and deletes the request.
- A malformed, unapproved, mismatched or already satisfied request makes the Pull Request unfinalizable. So does an existing archive.
- Pull Requests without a request still increment PATCH.

The integrated approval is `0.5.0`, following the owner decision of 2026-12-26 recorded in #1774. The first intended user is [I190 #1249](https://github.com/protoslang/protos/issues/1249).

`AGENTS.work/VERSIONING.md`, `CONTRIBUTING.md` and `changelog/pending/README.md` describe the request. The change has no effect on the language, Standard Library, guides, tutorials or examples.

## Validation

- Maintainer run: `test_merge_metadata.py`, `test_merge_coordination.py`, `test_merge_evidence.py`, `test_validation_impact.py` and `make check-all`, all reported as passed.
- FULL validation of head `6aca7fac861b79081cd4b6ca40847c9a84cdd4b4`: [51905440922](https://github.com/protoslang/protos/actions/runs/51905440922), success.
- Acceptance of finalized head `ad019ff4c2c154d10c3dbc7d6d1fa1211527df64`: [51908452306](https://github.com/protoslang/protos/actions/runs/51908452306), success.
- The integrated tree is identical to the accepted tree: `12675d57e131cc21df2c84f1b6091bf47ded0833`.

## Limits

- The transition has not run on the real repository yet: #1777 requested no series and was finalized as an ordinary PATCH increment. Regression tests over temporary repositories cover the transition, its publication by the coordinator and its acceptance.
- Major transitions still have no tool.
