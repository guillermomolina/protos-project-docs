# PERF048 — Implementation and local validation

Date: 2026-11-29. Live owner: [PERF048 #1227](https://github.com/guillermomolina/protos/issues/1227).

PROTOS_REVISION=ed4e0bd01bd8b10df34b4af6bca1b278d049a38a

[Published implementation](https://github.com/guillermomolina/protos/commit/ed4e0bd01bd8b10df34b4af6bca1b278d049a38a) follows BUG044 revision 0d108637668d7e8e4284970c996f98ec412dabe8. The commit contains 35 changed paths, including one deleted Java test class and one new Protos fixture. It changes no production Java, normative specification, CI workflow, timeout, slow-test admission baseline, or JVM compilation-mode configuration.

## Trigger and causal audit

The [initial trigger record](2026-11-28-ci-slow-test-trigger.md) documents the repository-scope listing timeout on the GraalVM 25.6.5.1 candidate. The successful retry still exposed substantial Java integration-test cost. Surefire class durations from the earlier successful [CI run](https://github.com/guillermomolina/protos/actions/runs/46112284172) are elapsed observations under concurrent runner load, not isolated CPU measurements. They do not establish a GraalVM regression.

Review covered 767 class rows across four parallel shards and the serial lane; 44 class durations exceeded 10 seconds. Causal inspection prioritized repeated full-corpus listings, duplicate public CLI probes, repeated immutable Core preparation, duplicate semantic matrices and exact-decimal arithmetic. Distinct TLS connections, HTTP sessions, FFI custody, external-process authority, numerical oracles and genuine workspace/application lifetimes were intentionally retained. The earlier PERF031 audit provides precedent for reusing immutable preparation while preserving fresh activations and host boundaries.

## Implemented slices

- A: Reuse the existing Protos ArrayAccumulator for test-tool planning and options; precompute ownership lookups; derive retained CaseRefs once; avoid execution-only metadata in listing mode. Preserve order, identity, selection, duplicate rejection and incremental stdout publication. Replace repeated complete repository CLI discovery with focused real CLI witnesses and Protos-level semantic matrices. Preserve large-output admission coverage in ProtosTestToolStdoutCompletionTest rather than the deleted ProtosTestToolLargeListingPublicIntegrationTest. Distributed shard validation compares ordered ref/display entries against the complete scoped listing and verifies exact partition coverage.
- B: Reuse immutable Core preparation with fresh activations and fixtures. Batch formatter preservation-policy probes and HTTP/TOML progress-group semantic checks; retain independent public witnesses and uncaught failure paths. Reuse an existing full-listing CaseRef for exact selection instead of rediscovering it.
- C: Optimize the ordinary Protos shortest-decimal implementation shared by Logging text and JSON: exact binary scaling in 32-bit exponent chunks, exact decimal order scaling in 16-digit chunks, incrementally maintained powers of ten, and elimination of identical candidate evaluation when the remainder is zero. Keep the independent BigDecimal oracle, 20,000 deterministic random input iterations, fixed edge cases, binary and decimal boundaries and neighboring binary64 values. No production Java.
- D: Avoid unused external-package template preparation in workspace-only tests. Consolidate equivalent driver executions while preserving exact identities, canonical cache, provider order, independent physical captures, host acquisition and closure, planning failure and reconciliation custody. Reuse the existing immutable Package fixture Prelude; check five malformed recorded identities in a single ordinary Protos fixture and keep the independent uncaught wrong-digest failure. Share the immutable Regex holder source and Prelude across eight tests but retain fresh hosted fixtures and Actor-local state, including the independent ordinary-transfer path that must not load Regex. Reuse only diagnostic Prelude preparation in two Workspace authority tests, retaining distinct provisioning attempts and hosts.

The changes deliberately do not introduce a blanket -Xbatch workaround, additional production execution paths, weaker assertions, larger timeouts, skips or new runtime infrastructure. BUG044 and any dedicated compilation-mode test admission remain separate work.

## Human-reported local validation

The following results were supplied by the maintainer during implementation; they are not newly executed by the documentation agent.

| Check | Result | Maven elapsed |
| --- | --- | ---: |
| Slice A Python shard tests | 14/14 PASS | n/a |
| Slice A final repository scope, CaseSelection and RepositoryCorpusPlans | 43/43 PASS | 1:29 |
| Slice B formatter, HTTP, TOML and Tool011 grouping | 81/81 PASS | 1:18 |
| Slice C LoggingFacility (original independent oracle and binary boundary coverage) | 4/4 PASS | 37.050 s |
| Slice C additional decimal-boundary method | 1/1 PASS | 28.138 s |
| Slice D initial four PackageRunDriver classes | 18/18 PASS | 51.771 s |
| Slice D final changed methods, ContentIdentity, Regex, repository completeness and Workspace probes | 33/33 PASS | 55.497 s |
| git diff --check | PASS (maintainer report) | n/a |
| make check | PASS (maintainer report) | n/a |
| make test | PASS (maintainer report) | n/a |

The focal totals are not disjoint suite totals. The final D run had zero failures, errors or skips. The additional decimal boundary method took 1.473 s. The final D class durations were 3.500 s (one failure-custody method), 2.878 s (one mixed-application method), 1.537 s (one planning-failure method), 1.559 s (nine ContentIdentity tests), 9.667 s (eight Regex tests), 8.940 s (eleven repository completeness tests), and 0.922 s (two Workspace methods).

## Historical CI versus local focal observations

| Class (short name) | Earlier CI elapsed (s) | Local elapsed (s) |
| --- | ---: | ---: |
| RepositoryScopePublicIntegration | 504.9 | 48.80 |
| FormatterToolBootstrap | 80.4 | 21.54 |
| Tool012TomlOfficialProgressGrouping | 78.74 | 12.20 |
| LoggingFacility | 67.74 | 10.11 |
| Tool011ProgressGrouping | 57.75 | 7.652 |
| Lib025HttpProgressGrouping | 54.98 | 10.09 |
| RegexSemanticTransfer | 32.12 | 9.667 |
| PackageToolContentIdentity | 13.36 | 1.559 |

The earlier CI large-listing integration class took 555.7 s; its large-output obligation has been moved to a focused existing stdout-completion class. Earlier CI timing sources: [shard with scope and logging](https://github.com/guillermomolina/protos/actions/runs/46112284172/job/140883695716), [shard with formatter, large listing and Regex](https://github.com/guillermomolina/protos/actions/runs/46112284172/job/140883696397), [shard with ContentIdentity](https://github.com/guillermomolina/protos/actions/runs/46112284172/job/140883696450). Local class times include changed test composition and differ from CI conditions. These figures are observations, not controlled speedup ratios or evidence of improved full CI wall time.

## Publication and remaining gates

- Implementation commit verified in GitHub; local checks and ordinary integrated tests reported green.
- The owner reported make check and make test, not make test-all or make check-all. Under AGENTS.work/IMPLEMENTATION.md, Test Tool discovery/selection impact requires FULL. Exhaustive library coverage is therefore not confirmed by the supplied local commands.
- No combined commit status was returned by the connector; its commit-workflow lookup is limited to pull-request runs. Full distributed CI and comparable post-change timings remain unverified. Do not equate absence of statuses with failure or success.
- The published revision still has Maven version 0.4.258-SNAPSHOT and no PERF048 implementation changelog entry. Since distributable logging source changed, this is a publication-metadata omission under AGENTS.work/IMPLEMENTATION.md. Record the omission explicitly; reconcile in a maintainer-owned follow-up without rewriting history or claiming the original commit was atomic.
- Keep PERF048 open for review until exhaustive validation, distributed CI evidence, publication metadata reconciliation and equivalent-condition performance review are recorded. No normative change, separate timing-admission policy change or BUG044 closure is implied.
