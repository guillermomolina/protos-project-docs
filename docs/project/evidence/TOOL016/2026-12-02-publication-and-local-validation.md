# TOOL016 — Publication and local validation

Date: 2026-12-02. Non-normative implementation and closure evidence.

## Publication identity

- Owning issue: [TOOL016 #1237](https://github.com/guillermomolina/protos/issues/1237).
- PROTOS_REVISION: [ea056158166b9c281855697a3d44661689fe1de9](https://github.com/guillermomolina/protos/commit/ea056158166b9c281855697a3d44661689fe1de9).
- Commit: `TOOL016: Derive Standard Library progress groups from canonical library ownership`.
- Implementation version: `0.4.261-SNAPSHOT`, matching the published root changelog.
- Related historical work: TOOL011 #803, TOOL012 #814, TOOL015 #1216, TEST012 #1234, I179 #1198. These are context, not additional closure targets.

## Implemented scope

The published delta replaces the independent ordinary library directory-to-progress taxonomy in `protos/tools/test/RepositorySuite.protos` with the existing authoritative `RepositoryTestOwnership.classify` result. Mixed conformance labels derive from the complete canonical owner, including qualified owners such as `text/base64url`. HTML, JSON, Text, Test, Runtime and Inspect no longer share the former `data-text-test` label. Future ordinary owner registrations need no separate progress registry.

The published code retains explicit TOML, Markdown and XML official-corpus admission and subdivisions, the dedicated HTTP per-source presentation, Core group names, and consistent dedicated library labels. Contradictory dedicated ownership fails closed. Group order is explicit and deterministic; source classification is reused within each assignment and ordered accumulation uses the existing Protos accumulator. Only groups with retained Cases are displayed. The suite graph, ownership classifier, Main orchestration, execution selection, scheduler, CaseRef identity and specification are unchanged. No production Java files or new production modules were added or modified.

Regression coverage includes canonical and hierarchical owners, exact per-position assignment, deterministic order, selected and sharded Case sets, negative ownership cases, HTML scope output, official TOML and HTTP regressions, and the published Protos progress fixture combining owner-derived assignment with existing reporter observers. The latter checks that a synthetic HTML failure names the correct group and exact display reference while JSON passes; this is a projection/reporter witness, not a new end-to-end injected failure through Main.

## Local validation

The maintainer supplied the focused Maven transcript for the substantive candidate on 2026-12-02 (version 0.4.260-SNAPSHOT before late metadata finalization):

| Test class | Tests | Failures | Errors |
| --- | ---: | ---: | ---: |
| ProtosTestToolRepositoryScopePublicIntegrationTest | 8 | 0 | 0 |
| ProtosTestToolRepositoryCorpusPlansTest | 10 | 0 | 0 |
| ProtosTestToolLib025HttpProgressGroupingTest | 8 | 0 | 0 |
| ProtosTestToolTool004CProgressPresentationTest | 1 | 0 | 0 |
| ProtosTestToolTool011ProgressGroupingTest | 10 | 0 | 0 |
| ProtosTestToolTool012TomlOfficialProgressGroupingTest | 5 | 0 | 0 |
| Total | 42 | 0 | 0 |

Maven reported BUILD SUCCESS, zero skipped tests, total elapsed time 2 min 24 s. This transcript predates the final failure-attribution fixture addition. After the final validation handoff and publication, the maintainer explicitly reported a clean git diff --check and all local tests passing. The final per-command transcript and exhaustive test count were not supplied; local acceptance is maintainer-reported rather than independently executed by the agent. No remote CI success is claimed: the combined commit-status endpoint returned no statuses.

## Additional published change

The same commit changes `make check-all` to run `make check` followed by `make test-smoke`, with corresponding Makefile help, CONTRIBUTING, implementation-policy and changelog updates. This is separate from the progress projection. `make test-all` remains the explicit exhaustive gate; a check-all result alone must not be interpreted as exhaustive coverage.

## Closure reconciliation

- Canonical ordinary owner-derived labels and nested-owner identity: implemented and focal regression passed.
- Official subdivision, dedicated HTTP and Core contracts: preserved; focal regression passed.
- Case membership, assignment order, scoped and sharded presentation: focal regression passed.
- Failure attribution: published assignment/reporter witness plus retained Main integration guards; final local tests reported passing.
- Version/changelog and product publication: verified at the exact revision above.
- Normative specification and production Java changes: none.
- Final local acceptance: maintainer-reported PASS; no separate final command transcript or remote CI result claimed.

No additional implementation slice is identified for TOOL016.
