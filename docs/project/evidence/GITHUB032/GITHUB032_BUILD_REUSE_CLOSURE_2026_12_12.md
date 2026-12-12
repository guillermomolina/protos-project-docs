# GITHUB032 — Maven build reuse closure

Date: 2026-12-12.

## Publication identity

- [GITHUB032 #1418](https://github.com/guillermomolina/protos/issues/1418); [PR #1481](https://github.com/guillermomolina/protos/pull/1481), merged into main at 18:47:42 UTC.
- PROTOS_REVISION: [`a8a683239da2c89f7142a66e81d07804c0635929`](https://github.com/guillermomolina/protos/commit/a8a683239da2c89f7142a66e81d07804c0635929).
- PR head: `02a9829cb75ea9cef114bd693924d2b579af6423`. Nine files changed, 784 additions and 42 deletions.
- Development cycle remains 0.4.287-SNAPSHOT; [pending changelog](https://github.com/guillermomolina/protos/blob/a8a683239da2c89f7142a66e81d07804c0635929/changelog/pending/GITHUB032.md).

## Diagnosis and delivered scope

The [December 8 reproduction](https://github.com/guillermomolina/protos/issues/1418#issuecomment-7508626840) identified 376/558 main and 627/829 test physical/package path mismatches under Maven Compiler Plugin 3.13.0. No primary class was missing. Source mapping and cascading dependency invalidation were both observed; the no-source-edit build took 2:05. Later counts were 376/560 and 627/825 respectively. The original prepared-bootstrap regeneration observation belonged to the I190 branch, not the integrated main change.

The integrated local check now performs one JVM package preparation and consumes its outputs for Native Image analysis, direct Surefire smoke execution and Core validation. Standalone targets retain preparation. The Core Ant packaging uses content comparison and checks file/directory inventory, missing/changed/residual entries and metadata; unchanged content is reused. Existing compiler controls and exhaustive PR CI remain in force. No production Java or Protos source or normative contract changed.

## Validation

Maintainer-reported local evidence (not agent-executed):

| Check | Result |
| --- | --- |
| git diff --check | PASS |
| Build reuse tests | 12/12 PASS |
| Core resource packaging tests | 8/8 PASS |
| Native runtime compilation | PASS |
| Java exhaustive suite | 7,858 reported, 25 skipped, 0 failures/errors; 11:04 |
| Core suite | 1,617/1,617 PASS |
| make check-all | PASS |

[PR CI run 49010803722](https://github.com/guillermomolina/protos/actions/runs/49010803722) (CI #2727) was independently retrieved for the PR head and is completed with conclusion success. The connector returned the first 30 jobs, all successful, including JVM/Native Wayland interoperability, Native Image, compilerability, Java serial/parallel and Core/Library/foreign partitions. Aggregate job details and tested/merged tree identity are not independently available in this record; do not infer exact CI test totals from the local totals.

## Accepted residual and rejected alternatives

Physical source relocation conflicts with the directory-size policy and package-private/DSL organization. Maven 4 migration was not selected. The Apache Maven Build Cache Extension 1.3.0 isolated probe passed seven scenarios (including content edits with preserved size/time and missing/corrupt class restoration). Extended probe passed 10 of 11 checks: Truffle DSL outputs and test execution, deliberate test failure, direct Surefire, resource and source deletion invalidation passed; a cache hit left an injected residual class in the output tree while reporting success. Whole-target clean is unsuitable for normal reuse because it removes unrelated artifacts and diagnostics. The diagnostic files were subsequently deleted by a main-project clean; results are retained here from maintainer-supplied output, not raw durable logs.

The owner accepted closure with independent Maven invocations still potentially recompiling misaligned sources. No cache extension, custom compiler invalidation, package migration or toolchain change was integrated. Prepared-bootstrap regeneration on the separate I190 branch is not claimed solved by this PR. No additional issue is allocated solely for these residuals. Build optimization is independent of intrinsic parser performance and I190/PLAT083 acceptance.
