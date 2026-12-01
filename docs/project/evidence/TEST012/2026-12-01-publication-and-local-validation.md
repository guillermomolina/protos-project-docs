# TEST012 — Scoped Java validation and local smoke gate

Date: 2026-12-01. Live owner: [TEST012 #1234](https://github.com/guillermomolina/protos/issues/1234).

PROTOS_REVISION=473d7b59f395bb19becedbd633eda7e12f60616e

[Published implementation](https://github.com/guillermomolina/protos/commit/473d7b59f395bb19becedbd633eda7e12f60616e) follows PERF048 revision ed4e0bd01bd8b10df34b4af6bca1b278d049a38a. The maintainer committed and pushed the four-file delta (222 insertions, one deletion): Makefile, CONTRIBUTING.md, docs/guide/tools/test-tool.md and AGENTS.work/IMPLEMENTATION.md. No Java or Protos source, test body, normative specification, Maven configuration, implementation version, changelog, CI workflow or existing shard/slow-test tooling changed.

## Implemented scope

| Entry point | Published contract |
| --- | --- |
| make test-java-core | Ordinary Java discovery minus the exact library and serial exclusions, followed by the existing six serial classes |
| make test-java-libs | All methods in the 65 explicitly selected Standard Library classes |
| make test-java-smoke | 40 existing methods across 22 Core classes, one Maven invocation |
| make test-smoke | Java smoke followed by the complete unsharded Core/non-library Protos corpus |

Static inspection of the published Makefile confirms 65 distinct library class selectors, 22 smoke class selectors and 40 requested smoke method selectors. The same library list generates inclusion and exclusion patterns. TLS, HTTP and library-specific host integration are selected as libraries; Core remains the complement of the ordinary Java suite. Physical directories and declared Java packages are unchanged. Existing serial-only classes, stress exclusion, class-parallel JUnit settings and inherited JVM environment are retained. The local targets have separate report directories and do not invoke the full-suite slow-test confirmation. Existing integrated targets and distributed CI remain unchanged.

The selected gates reuse existing JUnit and Protos Test Tool coverage; they introduce no new Java or guest testing framework. Selective JUnit gates in [GraalPy](https://github.com/oracle/graalpython/blob/master/docs/contributor/CONTRIBUTING.md) and [GraalJS](https://github.com/oracle/graaljs/blob/master/graal-js/mx.graal-js/mx_graal_js.py) informed the design, without introducing external build-tool dependencies.

## Validation and evidence boundaries

- Product commit and changed paths verified through GitHub.
- git diff --check: PASS, maintainer report.
- Local tests: PASS, maintainer report ("todos los tests pasan en local"). Individual commands, Surefire XML, per-scope actual discovered identities, counts, skip totals and elapsed timings were not supplied. No tests were rerun by the coordinating agent.
- Exact requested selector counts: verified by static inspection, not a runtime discovery result. The actual disjoint union of Core and library test identities and exact 40-method execution remain unverified from retained reports.
- [Distributed CI for the exact revision](https://github.com/guillermomolina/protos/actions/runs/46705571599): in progress at evidence capture. Its existing full Java coverage is not a substitute for inspecting local partition results.
- Smoke and scoped gates provide early feedback only. Existing CORE, SELECTIVE and FULL integrated publication requirements remain unchanged. No elapsed-time improvement is claimed.

The record is a publication and maintainer-validation snapshot, not an assertion of formal closure. Keep TEST012 in review pending reconciliation of the explicit actual-discovery acceptance criterion and the applicable integrated/CI evidence. Existing local Surefire results can be inspected without repeating measurements or test execution.
