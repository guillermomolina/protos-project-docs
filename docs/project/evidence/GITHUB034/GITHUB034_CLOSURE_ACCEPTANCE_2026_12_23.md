# GITHUB034 — Closure acceptance of per-integration metadata

Date: 2026-12-23.

This record closes [GITHUB034 #1510](https://github.com/protoslang/protos/issues/1510). It discharges the outstanding acceptance listed in the [bootstrap publication record](GITHUB034_BOOTSTRAP_PUBLICATION_2026_12_14.md). All observations are read-only GitHub API and Git object inspections; no test, build, settings change or release was initiated by this record.

## Integrated GITHUB034 work

| PR | Merged (UTC) | Integrated revision |
|---|---|---|
| [#1515](https://github.com/protoslang/protos/pull/1515) bootstrap | 2026-12-14 04:16:02 | `792fc6f437647936f772c2f1690d9485f71de00c` |
| [#1519](https://github.com/protoslang/protos/pull/1519) validation before finalization, bounded artifact download retry | 2026-12-14 07:00:41 | `1a4b4ce2773a3ac12cc239986fc08ced0339fe53` |
| [#1597](https://github.com/protoslang/protos/pull/1597) fetch hint for a merged PR's own commits | 2026-12-23 04:49:23 | `c42bbd7fc03bd55531ca947d871a7d4ac990af52` |

PROTOS_REVISION (closure baseline): [`c42bbd7fc03bd55531ca947d871a7d4ac990af52`](https://github.com/protoslang/protos/commit/c42bbd7fc03bd55531ca947d871a7d4ac990af52), root version `0.4.319-SNAPSHOT`.

## Automatic consecutive integrations

Two independently prepared consecutive PRs were each finalized by one automatic `Finalize integration metadata` commit and merged without a further metadata commit on main:

- [PR #1595](https://github.com/protoslang/protos/pull/1595) (PERF085, seven substantive commits): finalized head `67b7c063535364d2ffe6af25ca07d27d299eb20f`, one finalization for `0.4.318`; integrated `d94bca780554a955fb3afe3208f25daf7b047fcd`. Required [`protos-pr-exhaustive` job 158297220873](https://github.com/protoslang/protos/actions/runs/51247040745/job/158297220873): success. A multi-commit PR therefore consumed exactly one version.
- [PR #1597](https://github.com/protoslang/protos/pull/1597) (GITHUB034, tooling message and documentation): substantive head `3a35598fa`, finalized head `ac059bc90bf9fe2d16eb742ab12eda7d76f8ccbb` for `0.4.319`. Prospective [`protos-pr-validation` job 158307196670](https://github.com/protoslang/protos/actions/runs/51247258659/job/158307196670) (FULL): success. Lightweight acceptance [`protos-pr-exhaustive` job 158307959781](https://github.com/protoslang/protos/actions/runs/51250304524/job/158307959781): success; the FULL aggregate of that acceptance run was skipped, so no second exhaustive execution occurred.
- Non-executable-only integration: [PR #1584](https://github.com/protoslang/protos/pull/1584) (GITHUB035, license notices) was finalized for `0.4.316` (integrated `70527224b05001b6ae09dace7e21f10f0a76fb19`).

On main at the closure baseline, [`CHANGELOG.md`](https://github.com/protoslang/protos/blob/c42bbd7fc03bd55531ca947d871a7d4ac990af52/CHANGELOG.md) has consecutive sections `0.4.319`, `0.4.318`, `0.4.317`. Both `changelog/pending/` and `spec/changelog/pending/` contain only `README.md`, so no fragments were lost or left behind.

## No ordinary push CI

Runs for the integrated revisions `d94bca78…` and `c42bbd7f…` contain only `Automatic PR rebase` (push: cancelled by its concurrency group; workflow_run: success or skipped). No `CI` push run exists for either revision.

## Protected main

[Ruleset 28804841](https://github.com/protoslang/protos/rules/28804841) is `active`, with deletion, non-fast-forward, mandatory pull request and required status check `protos-pr-exhaustive` (integration ID 15368). `bypass_actors` is now empty: the RepositoryRole pull-request bypass recorded at bootstrap has been removed.

## Release evidence handoff

[Protos 0.4.317](https://github.com/protoslang/protos/releases/tag/v0.4.317) (pre-release, published 2026-12-23) selected candidate `3febf9314865d5dc308990b9e91606af9ea8c171` from development baseline `3ce82af2e61bcd59bc605363c0516e2c2c064b4c` (`0.4.317-SNAPSHOT`), with no extra cycle-opening bump. It depends on no removed post-merge run. Its verification is recorded separately under DIST032 in this repository.

## Bounded artifact download retry

Since #1519, every CI and interoperability artifact download uses `.github/actions/download-artifact-retry`. This means up to three official-action attempts with the identical selection and private staging per attempt. The read-only evidence verifier retries only transient transport failures of its aggregate ZIP transfer. The FULL runs listed above succeeded under that mechanism.

## Closure

All #1510 acceptance obligations are evidenced above. Historical runs lacking the integration identity are not retroactively upgraded. Remaining GITHUB034 follow-ups, if any, require a new tracked Issue.
