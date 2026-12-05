# GITHUB029 — Static CI shard redistribution

## Publication and validation

- Issue: [#1305](https://github.com/guillermomolina/protos/issues/1305).
- Integrated PR: [#1307](https://github.com/guillermomolina/protos/pull/1307), merged 2026-12-05 at 09:21:31 UTC.
- PROTOS_REVISION: `3c90223c1e7bd138cc1f4c6bd688d841dd4246e5`.
- PR head: `1a3612d2f011457d8cdbb004e52e7d4f9652ddbf`; validated merge candidate: `dac068bf4304fbaa40a464ed7912844ded147da7` (revision-bound aggregate artifact).
- Local reported evidence: `git diff --check`, 157 Python unit tests, toolchain verifier, `make check-all` (1,572 Protos Cases, zero failures).
- FULL PR CI: [47502414126](https://github.com/guillermomolina/protos/actions/runs/47502414126), all jobs successful, including [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47502414126/job/145623478478). Core: 1,572 Cases; libraries: 6,017 Cases; total: 7,589, zero failures.

## Observed performance

Baseline: [47497695005](https://github.com/guillermomolina/protos/actions/runs/47497695005), revision `8ac1aae557f69b32003522cb529788173345f700`. Earlier comparison: [47494977008](https://github.com/guillermomolina/protos/actions/runs/47494977008).

| Scope and shard | Cases | Complete listing (s) | Shard listing (s) | Execution (s) | Approx. job log span (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| Core 1 | 786 | 33 | 32 | 64 | 221 |
| Core 2 | 786 | 28 | 25 | 52 | 185 |
| Libraries 1 | 1003 | 81 | 77 | 537 | 779 |
| Libraries 2 | 1003 | 46 | 42 | 241 | 391 |
| Libraries 3 | 1003 | 62 | 58 | 308 | 501 |
| Libraries 4 | 1003 | 83 | 76 | 419 | 658 |
| Libraries 5 | 1003 | 83 | 77 | 453 | 706 |
| Libraries 6 | 1002 | 61 | 58 | 342 | 538 |

Against the latest baseline, the slowest library job fell from approximately 867 to 779 seconds (-10.1%); maximum library execution fell from 616 to 537 seconds (-12.8%). Mean library execution fell from 496.25 to 383.33 seconds (-22.8%), while summed library execution rose from 1,985 to 2,300 seconds (+15.9%). Summed eight suite job log spans rose from approximately 3,616 to 3,979 seconds (+10.0%). These are elapsed job-log spans, not billed runner minutes or whole-workflow durations. The earlier baseline's maximum library execution was 489 seconds; seven additional library Cases appear in the PR corpus. The comparison is observational, not a controlled benchmark.

Identical-scope complete listings varied between 46 and 83 seconds; the slowest and fastest library jobs had Maven times of 52.343 and 29.911 seconds. Runner variability is therefore a material confounder; individual Case costs are not established. The post-merge [main CI 47503840148](https://github.com/guillermomolina/protos/actions/runs/47503840148) was still running when inspected for this record; seven suite jobs had passed, and library shard 1 remained in progress. No final main result is claimed.

## Closure rationale

The integrated configuration is static: two Core shards, six complete-library shards, four shards per individually selected library, two workers per invocation; FULL still uses eight suite runners. Java allocation is unchanged. Ordered round-robin membership (D264-B-prime / I178), independent authoritative listings, local packaging, raw revision-bound evidence and FULL PR acceptance remain intact. Timings are diagnostics only. Artifact transfer and load-based assignment are not introduced. The observed critical-path improvement and passing exhaustive PR satisfy the bounded implementation and comparison criteria; further ordinary CI observations may refine the performance conclusion without reopening completed implementation work. This record retains the timing comparison and limitations, not a new normative contract.
