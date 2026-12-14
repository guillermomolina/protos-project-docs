# GITHUB034 — Per-integration metadata and CI bootstrap publication

Date: 2026-12-14.

## Publication identity

- [GITHUB034 #1510](https://github.com/guillermomolina/protos/issues/1510); [PR #1515](https://github.com/guillermomolina/protos/pull/1515), merged 2026-12-14 04:16:02 UTC.
- PROTOS_REVISION: [`792fc6f437647936f772c2f1690d9485f71de00c`](https://github.com/guillermomolina/protos/commit/792fc6f437647936f772c2f1690d9485f71de00c).
- Base: `3e1625d67dbcdb026cc7032ab7e7833b794ff080`; substantive head: `81bef298172d504fac9078239259ccb3c55f62f7`; finalized PR head: `848de35ad7307555f284cac9a94c05fae66488c1`; validated synthetic candidate: `654c12b9c25058a55dfef46a6bd868840953a1ff`.
- GitHub Git commit API independently confirms the synthetic candidate parents are the stated base and finalized head. Synthetic candidate, finalized head and integrated revision share tree `fba109d07c507d9162dd1c11fbbc3d7ca25d9cd0`. Integrated commit has the stated base as its sole parent. Distinct revision identities are preserved.

## Integrated result

- [Root POM](https://github.com/guillermomolina/protos/blob/792fc6f437647936f772c2f1690d9485f71de00c/pom.xml): `0.4.288-SNAPSHOT` to `0.4.289-SNAPSHOT`.
- [Implementation changelog](https://github.com/guillermomolina/protos/blob/792fc6f437647936f772c2f1690d9485f71de00c/CHANGELOG.md): exactly one new `0.4.289` section with seven GITHUB034 entries. Both pending directories contain only README.md. Historical gap at 0.4.288 reflects prior release-cycle policy.
- [Specification changelog](https://github.com/guillermomolina/protos/blob/792fc6f437647936f772c2f1690d9485f71de00c/spec/PROTOS_SPEC_CHANGELOG.md): revision remains 0.1.527, with 28 consecutive live entries (500–527). [New archive](https://github.com/guillermomolina/protos/blob/792fc6f437647936f772c2f1690d9485f71de00c/spec/changelog/PROTOS_SPEC_CHANGELOG-0.1.400-0.1.499.md) contains 100 consecutive revisions (400–499) and is linked from the live index. No normative change or public release claimed.
- [CI trigger contract](https://github.com/guillermomolina/protos/blob/792fc6f437647936f772c2f1690d9485f71de00c/.github/workflows/tests.yml): pull_request, manual dispatch (exhaustive by default), weekly schedule only. Required FULL acceptance retained. Trusted coordinator is extended with guarded branch finalization, not direct main writes.

## Validation and custody

Maintainer reported 412 counted focal regression tests plus toolchain verifier PASS, make check-all PASS and git diff --check PASS, before finalization. Bootstrap finalization was executed by the maintainer after the substantive commit.

[CI run 49209410487](https://github.com/guillermomolina/protos/actions/runs/49209410487), attempt 1, pull_request, workflow tests.yml (ID 349095051), success. Required [aggregate job 151390371347](https://github.com/guillermomolina/protos/actions/runs/49209410487/job/151390371347) succeeded at 04:15:45 UTC, before merge. Jobs endpoint reports 31 jobs; first 30 and required aggregate independently observed successful.

[Aggregate artifact 16715829978](https://github.com/guillermomolina/protos/actions/runs/49209410487/artifacts/16715829978), `aggregate-654c12b9c25058a55dfef46a6bd868840953a1ff-1`, downloaded ZIP SHA-256 independently computed and matched API digest `86f61ec56ff5e5aefb8337e3c72a831f58734a5c33ae604e483de18ad41b75e5`. Inspected result.json: schema protos.ci.validation-result/v2, integration schema protos.ci.integration-identity/v1, FULL, exhaustive=true, pass, 11/11 dependencies success, matching repository, PR/base/head, synthetic SHA/tree/parents, version, run ID and attempt. Assigned Java candidates 799, observed 796, unresolved 0; testCount 7987, skippedCount 29, failures/errors 0. Protos core 1617/1617 and libraries 6890/6890; foreign 151/152 PASS with one optional ordinary-compositor UNSUPPORTED, not counted as PASS. The mandatory JVM and Native interoperability jobs succeeded. Independent checks of artifact and Git objects are recorded here; the new evidence.py CLI was not executed in this session.

Push-event run lookup for the exact integrated SHA returned only [Automatic PR rebase run 49211066042](https://github.com/guillermomolina/protos/actions/runs/49211066042), success; [job 151390647642](https://github.com/guillermomolina/protos/actions/runs/49211066042/job/151390647642) logged "No eligible Auto-merge PR; nothing to do." No ordinary CI push run was observed for this integration. This verifies bootstrap idle coordination, not live automatic finalization.

## Remaining acceptance — not a closure record

- Two independently prepared subsequent PRs (including a non-executable-only PR) must demonstrate automatic consecutive PATCH increments, correct changelog consolidation, exact FULL evidence, and no redundant push CI. Bootstrap was manual and does not establish these cases.
- [Protect main ruleset 28804841](https://github.com/guillermomolina/protos/rules/28804841) is active with mandatory PR, strict required protos-pr-exhaustive (integration ID 15368), deletion and non-fast-forward restrictions. Read-only inspection still returns RepositoryRole actor 5 with pull_request bypass. Owner must remove the ordinary acceptance bypass and verify effective protection before final acceptance; no settings mutation performed.
- Exercise remaining live queue/recovery and release-evidence handoff as required by #1510; historical runs lacking the new identity are not retroactively upgraded. No release or extra test run was initiated by this record.

The implementation is integrated and bootstrap acceptance is evidenced. GITHUB034 must remain open until outstanding acceptance is demonstrated; do not retain a review status merely to represent these explicit remaining obligations.
