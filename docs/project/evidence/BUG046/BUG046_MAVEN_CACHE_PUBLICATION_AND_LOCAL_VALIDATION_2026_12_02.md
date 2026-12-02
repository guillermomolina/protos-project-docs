# BUG046 — Maven dependency cache repair: publication and local validation

Date: 2026-12-02.

## Revision and scope

- Issue: [BUG046 #1244](https://github.com/guillermomolina/protos/issues/1244).
- PROTOS_REVISION: [819e1da7cbceb4db1057156d3fbd12d9dacc4b6c](https://github.com/guillermomolina/protos/commit/819e1da7cbceb4db1057156d3fbd12d9dacc4b6c).
- Prior baseline: [c9c78f68882bc73c4b9920957ba9556f4133eaf2](https://github.com/guillermomolina/protos/commit/c9c78f68882bc73c4b9920957ba9556f4133eaf2).
- Implementation version: 0.4.265-SNAPSHOT; no version bump for CI-only work.
- Related: [TOOL015 #1216](https://github.com/guillermomolina/protos/issues/1216), [GITHUB026 #1176](https://github.com/guillermomolina/protos/issues/1176); independent acceptance.

## Root cause and evidence

The old prepare job compiled tests and packaged with tests skipped. It did not
exercise Surefire's runtime provider selection. An immutable exact cache hit
therefore did not prove the provider or its transitive dependencies were present.

| Historical CI evidence | Result |
| --- | --- |
| [27 Nov, parallel 3](https://github.com/guillermomolina/protos/actions/runs/46036812621/job/140635079039) | Exact hit; Surefire provider resolution HTTP 429 before tests |
| [28 Nov, parallel 1](https://github.com/guillermomolina/protos/actions/runs/46131866581/job/140942781284) | Exact hit; same failure |
| [29 Nov, serial](https://github.com/guillermomolina/protos/actions/runs/46258419512/job/141332713192) | Exact hit; provider resolution failure and Gson metadata 429 |
| [29 Nov, parallel 3](https://github.com/guillermomolina/protos/actions/runs/46258419512/job/141332713227) | Exact hit; successful only after resolving provider and launcher artifacts |

Maintainer reproduction on 2 December used an initially empty isolated Maven
repository, `/tmp/protos-maven-repro.FwYoAR`. Both old preparation targets
succeeded; the offline test then failed because the provider was absent.
Running the existing lexer test directly through Surefire downloaded
`surefire-junit-platform:3.5.6`, `common-java5:3.5.6`, JUnit Platform
1.12.2 dependencies and the 1.10.2 launcher. The full Maven test lifecycle
then succeeded offline in that same repository.

## Published correction

- `Makefile`: run a real, existing fast lexer test through Surefire with
  fail-on-no-tests and isolated probe reports.
- `.github/actions/maven-cache-restore/action.yml`: v3 key schema, explicit
  `/root/.m2/repository`, prefer v3 partial restoration and permit older
  partial seeds; select offline mode only for a successful exact hit.
- `.github/workflows/tests.yml`: resolve missing dynamic dependencies in
  prepare, require an offline probe before cache save, and pass prepared flags
  to Java parallel/serial and Protos package consumers. A missing/unavailable
  cache retains the existing online path. Independent compilerability, native
  and foreign gates retain their existing commands.
- `tools/verify_toolchain.py` and `tools/tests/test_verify_toolchain.py`:
  enforce the updated command/cache contract and reject negative mutations.

No product Java, normative semantics, dependency versions, shard membership,
aggregation policy, or release metadata changed.

## Maintainer-executed validation

| Check | Result |
| --- | --- |
| Original cold repository preparation and offline negative control | Expected failure reproduced |
| Online Surefire probe | 1/1 PASS, 1.640 s total |
| Full Maven test lifecycle offline | 1/1 PASS, 28.623 s total |
| New Makefile probe offline | 1/1 PASS, 0.989 s total |
| Offline package with tests skipped | PASS, 33.345 s total |
| Java shard regression fixtures | 14/14 PASS |
| Protos shard regression fixtures | 14/14 PASS |
| CI aggregate regression fixtures | 27/27 PASS |
| Toolchain verifier regression suite | TOOLCHAIN_VERIFIER_TESTS: PASS |
| Toolchain bindings | PASS, TOOLCHAIN_DRIFT_COUNT: 0 |
| Final integrated local tests and git diff --check | PASS, maintainer attestation after push |

Focal logs were supplied in the conversation; the final integrated transcript
was not independently supplied or rerun by the coordinator. Timings are
observed command wall times, not comparative performance measurements.

## Remote acceptance boundary

The corrected [CI run 46912949855](https://github.com/guillermomolina/protos/actions/runs/46912949855)
was in progress when inspected, with prepare job
[143573051383](https://github.com/guillermomolina/protos/actions/runs/46912949855/job/143573051383)
still executing Java partition preparation. The new dependency probe and cache
save had not yet completed. No remote success is claimed.

Before formal BUG046 closure, retain representative corrected-revision CI
evidence of v3 cache creation, successful exact restoration, the mandatory
offline probe, and actual Java consumer execution without Central dependency
resolution. Distinguish genuine cache-service unavailability from a prepared
exact hit. The issue's explicit remote acceptance remains outstanding;
local green tests alone do not satisfy it. This record is a publication and
local-validation checkpoint, not closure evidence.
