# BUG062 — REPL continuation test: publication and validation

## Publication

- [BUG062 #1604](https://github.com/protoslang/protos/issues/1604): closed as completed by the merge.
- [PR #1609](https://github.com/protoslang/protos/pull/1609): merged 2026-12-23 07:29:34 UTC.
- Baseline: [`2957aafab600fafe3c5e4c77bf2e2f11981faf9b`](https://github.com/protoslang/protos/commit/2957aafab600fafe3c5e4c77bf2e2f11981faf9b).
- Substantive head: [`d57c6aaddeec877cf5539eb5895cbdab8b27890c`](https://github.com/protoslang/protos/commit/d57c6aaddeec877cf5539eb5895cbdab8b27890c).
- Finalized head: [`78a330431471db2ce9caa07cbe0cd96dff6eb45d`](https://github.com/protoslang/protos/commit/78a330431471db2ce9caa07cbe0cd96dff6eb45d).
- Integrated revision: [`2ab26cbf9544231d50f458f7a08442fb1de7b465`](https://github.com/protoslang/protos/commit/2ab26cbf9544231d50f458f7a08442fb1de7b465), 0.4.324-SNAPSHOT. Its tree, `b4bd78d8971a92785167d73d2cdb92319719c5cf`, is identical to the finalized head's tree.

## Diagnosis

`ProtosReplTest.rootScopeContinuationProgressesBetweenInputRequests` waited for `CONTINUATION` and `42` on adjacent lines. In [run 51259618937](https://github.com/protoslang/protos/actions/runs/51259618937), attempt 1, the continuation ran, but the REPL wrote its result and next prompt between the two lines:

```text
protos> CONTINUATION
<future>
protos> 42
```

`spec/concurrency/FUTURES_AND_TASKS.md` §29, "Persistent CLI REPL execution and suspension", allows this:

- Rule 10 requires the result to be observed before another segment runs. It does not order writing the resulting text against later output.
- Rule 3 introduces no ordering relative to input arrival.

The defect was in the test, not in the REPL.

## Repair

The test now requires `CONTINUATION` and then `42`, in that order but not necessarily adjacent. It still requires both lines, no further input request and an empty stderr. There is no production, specification or API change.

## Validation

| Gate | Source | Result |
|---|---|---|
| `mvn test -Dtest=ProtosReplTest` | Reported by the maintainer | PASS |
| `make check-all` | Reported by the maintainer | PASS |
| [FULL CI 51273053322](https://github.com/protoslang/protos/actions/runs/51273053322), substantive head | Queried from GitHub | 33/33 jobs PASS |
| `ProtosReplTest` in that run, `java-parallel (3)` | Queried from GitHub | 47/47 PASS |
| [Acceptance 51276301635](https://github.com/protoslang/protos/actions/runs/51276301635), finalized head | Queried from GitHub | `protos-pr-exhaustive` PASS; test lanes skipped by design |

## Limits

The interleaving was not reproduced on demand. The repair rests on the recorded output, which satisfies the new condition, and not on a measured failure rate.
