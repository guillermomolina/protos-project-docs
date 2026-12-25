# GITHUB037 — Serialized FULL validation queue: publication and closure

Historical, non-normative implementation evidence for [GITHUB037 #1743](https://github.com/protoslang/protos/issues/1743). All times are 2026-12-25 UTC.

## Publication

| PR | Change | Merged | Integrated revision | Version |
|---|---|---|---|---|
| [#1744](https://github.com/protoslang/protos/pull/1744) | One FULL validation at a time, with an admission check | 12:57:32 | [`53eead1c7720f539a6fd4bd5c15fc01a97c19fc6`](https://github.com/protoslang/protos/commit/53eead1c7720f539a6fd4bd5c15fc01a97c19fc6) | 0.4.373-SNAPSHOT |
| [#1750](https://github.com/protoslang/protos/pull/1750) | Rebase one queued PR at a time | 13:30:06 | [`4b5610b048a61b7e9075b9a42866d5ef7962e9cb`](https://github.com/protoslang/protos/commit/4b5610b048a61b7e9075b9a42866d5ef7962e9cb) | 0.4.374-SNAPSHOT |
| [#1752](https://github.com/protoslang/protos/pull/1752) | Check the candidate again before the other lanes start | 16:24:09 | [`fd44c2151c6a8eff5cead26c78cbe3d384c716af`](https://github.com/protoslang/protos/commit/fd44c2151c6a8eff5cead26c78cbe3d384c716af) | 0.4.382-SNAPSHOT |

## Problem

When the Issue was opened, ten open PRs had 20 active and 113 queued GitHub-hosted jobs. Their FULL runs competed for the same runners.

## Result

- The `validation` job of `CI` holds the native concurrency group `protos-full-validation` with `queue: max`. PR, manual and weekly FULL runs share it. The lanes inside a run are still parallel.
- `classify`, the final acceptance and the coordinator never enter the group, and a run that holds it waits only for its own jobs.
- `admission` stops a candidate whose PR is closed or whose head or base has moved. `prepare` repeats that check as its last step.
- The coordinator rebases only the next PR in its queue. A PR that cannot be rebased is skipped, and one whose tests failed goes last.

The dependency graph, bounds and recovery are maintained in [`CONTRIBUTING.md`](https://github.com/protoslang/protos/blob/fd44c2151c6a8eff5cead26c78cbe3d384c716af/CONTRIBUTING.md), "Serialized FULL validation". The change has no effect on the language, Standard Library, guides or examples.

## Validation

The maintainer ran the focal checks and `make check-all` for each PR: PASS, including 1,629 Protos tests.

| PR | FULL validation | Acceptance |
|---|---|---|
| #1744 | [51786420958](https://github.com/protoslang/protos/actions/runs/51786420958), success | [51788517569](https://github.com/protoslang/protos/actions/runs/51788517569), success |
| #1750 | [51790373017](https://github.com/protoslang/protos/actions/runs/51790373017), success | [51792514234](https://github.com/protoslang/protos/actions/runs/51792514234), success |
| #1752 | [51812042434](https://github.com/protoslang/protos/actions/runs/51812042434), success | [51813973459](https://github.com/protoslang/protos/actions/runs/51813973459), success |

The integrated tree of each PR is identical to its accepted tree:

- #1744: `a965a3650eb8f1ee3b3eeea18aa46ef6134aab23`
- #1750: `701416697885583a672ae6b6a86a3660e92e773f`
- #1752: `1955e9462fa2245705c8b5f1e491503466ba33fd`

## Live queue evidence

| Scenario | Observation |
|---|---|
| Progress | After #1750, eight PRs were validated, finalized, accepted and merged through the queue: #1729, #1733, #1735, #1738, #1739, #1742, #1749 and #1752 |
| One at a time | Sampling every 30 to 45 seconds, with short gaps between sessions, never found two validations holding the slot |
| Test failure | #1729 failed in [51792814287](https://github.com/protoslang/protos/actions/runs/51792814287) and #1732 in [51795784505](https://github.com/protoslang/protos/actions/runs/51795784505). The next candidate advanced each time |
| Cancellation | [51788776978](https://github.com/protoslang/protos/actions/runs/51788776978) (#1727) was cancelled at 13:12:18; #1750 was admitted 7 seconds later |
| Superseded candidate | [51798410984](https://github.com/protoslang/protos/actions/runs/51798410984) (#1752) got the slot at 14:24:05. `main` moved at 14:25:26, and the run stopped at the end of `prepare`. No other lane started |
| Acceptance outside the slot | #1750 was accepted and merged while #1727 held the slot |

After #1750, a successful FULL run took about 14 to 15 minutes. Earlier the same day, three consecutive runs of #1727 took 44 to 54 minutes, but they also failed tests, so this is not a controlled comparison.

## Limits

- Not exercised live: a lane timeout, a PR closed while it waits, and a manual or weekly FULL run competing with PRs.
- If `main` moves after `prepare`, the run continues to its end and the PR must be validated again.
- GitHub holds at most 100 waiting entries and does not guarantee arrival order.
- A PR whose rebase conflicts needs its author. It does not block the others.
