# GITHUB035 — Organization transfer and product integration checkpoint

Date: 2026-12-22.

Owning work: [GITHUB035 #1577](https://github.com/protoslang/protos/issues/1577).
Product integration: [PR #1578](https://github.com/protoslang/protos/pull/1578).

## Owner-selected scope

The owner restricted this interaction to transferring the existing GitHub
repositories to `protoslang` and restoring their affected GitHub integrations.
The owner explicitly excluded the Java/Maven namespace migration from this
interaction. Java root `com.guillermomolina.protos`, Maven groupId
`com.guillermomolina`, language semantics, artifact names, CLI identity,
authorship and APL configuration were preserved.

This checkpoint does not close the broader original GITHUB035 issue. Its wider
acceptance checklist has not been exhaustively completed, and its Java/Maven
proposal is not approved by this work.

## Repository ownership transfer

The human transferred existing repositories through GitHub's transfer API,
retaining their names. No replacement repositories or mirrors were created and
no Git history was rewritten. Each destination was read after its transfer;
repository ID, public/private visibility and the remote main commit matched
the corresponding pre-transfer baseline.

The eight public repositories have these preserved identities:

| Repository under `protoslang` | Repository ID | Main SHA verified at transfer |
| --- | --- | --- |
| protos | 1351989938 | c9999d20d981dcc367fd087388035595f258d47a |
| protos-project-docs | 1372397061 | c63f85d96d9a107a505cb3c14d37c2ebea90dad3 |
| protos-website | 1363649511 | 4048c129823f309009a23537d4efff5e26533619 |
| protos-benchmarks | 1358708744 | a6fa7be5836af3dd392cb153820fd883eec2eeda |
| protos-tools | 1494279238 | f8dceb3c056a716a3a151a14c073a3166a497801 |
| protos-devcontainer | 1371057628 | c883771804aa9c7f4801813bf1e0cedf065c6888 |
| protos-vscode-extension | 1370779779 | a3771803c0a8ee0fd9635c7c2888038748abb7ee |
| protos-realworld-example-app | 1448159436 | af3a646ae0c74ab51a45368ca72720fac194941b |

One additional private companion was transferred and verified to retain its
identity, main commit and private visibility. Its identity details and private
content are omitted from this public checkpoint.

The maintained local checkout origins were updated by the human, including the
three product checkouts and both benchmark checkouts. The performance baseline
checkout's existing local-filesystem origin was intentionally preserved.
Uncommitted PLAT084 work in the other product checkout was left intact.

Product observations after transfer included 17 retained prereleases. The latest
listed prerelease remained `v0.4.287`, release ID `480319643`, with asset IDs
`874224977`, `874224976`, `874224974`, `874224978` and `874224979` unchanged.
GITHUB035 retained issue ID `7179581130` at its new repository location.

## Product integration changes

The product integration updates the repository guards in Issue intake, Project
synchronization and autorebase, their operational repository constants and
queries, and the canonical repository recorded in prospective CI evidence.
Current GitHub coordinates, Issue form links, contribution guidance and affected
test fixtures were updated together.

GitHub reports `guillermomolina` as `MEMBER` after the organization transfer.
The coordinator now uses that association while retaining the exact maintainer
login for both PR author and Auto-merge enabler. Same-repository, non-fork,
expected-head, current-base and successful prospective FULL requirements remain
in force. The new regression rejects other members, collaborators, the former
repository namespace and Auto-merge enabled by a different member.

The personal Protos Development Project remains under its existing owner and
number. This interaction did not transfer it or change its user-query shape.
Only its workflow guard and canonical repository filter were repaired.

## GitHub App and private interoperability image

The human transferred and installed `Protos Auto Rebase` in `protoslang`.
The installation API reported App ID `6080423`, slug `protos-auto-rebase`,
installation ID `196022373`, selected-repository access, Contents write,
Pull requests write and Metadata read. The existing private-key secret remained
in the `auto-rebase` environment; only its name was inspected.

The original private interoperability image remained owned by the personal
account after repository transfer. The human reported that its Actions access
selector could not find `protoslang/protos` and that the repository was not
already listed. The image was therefore copied to the organization using
`skopeo copy --all --preserve-digests` and the existing authenticated CLI session.
The host's GHCR remapping initially returned HTTP 503; a per-command direct
route resolved that failure without changing global registry configuration or
disabling TLS verification.

Destination API reads confirmed:

- Package: `ghcr.io/protoslang/protos-ci-interop`, private.
- Version ID: `1820116883`; discovery tag: `github035-migration`.
- Preserved manifest digest:
  `sha256:995be9b248317b685f7447a8d4a7f78f799617ff9cdd332ed5f14ae8c9fbad39`.
- Preserved image/configuration identity:
  `sha256:33d1ef730382c0f0bcc859876d2e65f9f91524af4c5715be830853ad39f1cf64`.

The human reported granting `protoslang/protos` package Write access, since the
repository both publishes and consumes the image. Consumer workflow jobs retain
their narrower `packages: read` permission. The integrated lock, strict lock
validator and future interoperability image publisher now use the organization
namespace. Manifest digest, Containerfile digest and GraalVM base are unchanged.
Both JVM and Native interoperability CI lanes passed using the copied image.
Future image publishing has not been exercised by this checkpoint.

## Exact validation and integration evidence

| Identity | Value |
| --- | --- |
| Base | c9999d20d981dcc367fd087388035595f258d47a |
| Substantive head | 714054f76b09901b409de8697278fcd18684a5fb |
| Prospective validated commit | b78c1379ca828d4a91461eaee29eae003115c08b |
| Validated and integrated tree | 1c83841fd042080468bd22d29237ef3e6ab3715f |
| Published metadata finalization | 095423bda1f16e03dc60fa15781687bcef222754 |
| Integrated product revision | 9fc89dfcb7448c453757dac8529e020e76b250ff |
| Implementation version | 0.4.309-SNAPSHOT |
| Merge time | 2026-12-22T11:56:38Z |

The maintainer reported PASS for `git diff --check`, Issue intake and Project
synchronization self-tests, all `test_merge_*.py` tests, complete CI aggregate
and offline interoperability tests, and final local `make check-all`. These are
maintainer-reported local results; the agent did not execute those tests.

The [prospective FULL run 51037505171](https://github.com/protoslang/protos/actions/runs/51037505171),
attempt 2, passed `protos-pr-validation` and all mandatory lanes. The maintainer
ran the updated `evidence.py prospective` verifier successfully for the exact
base/head above. Its returned evidence identifies aggregate artifact
`17538954842`, aggregate job `157599677631`, and aggregate artifact digest
`sha256:a283e14d8c954180cbd5f4baaafad8b42632be2b88fdcda2145c98f6f57c29ee`.

The trusted coordinator on the old main still had the personal-repository
guard, so its runs were skipped during bootstrap. The human applied the
deterministic metadata transformation after FULL verification and published
the separate metadata commit. Only `pom.xml`, `CHANGELOG.md` and consumption of
the GITHUB035 implementation fragment changed in that transformation.

The [lightweight acceptance run 51051122492](https://github.com/protoslang/protos/actions/runs/51051122492),
attempt 1, passed the required `protos-pr-exhaustive` check. Its skipped
functional lanes are the intended GITHUB034 acceptance behavior, not fresh
functional PASS claims. GitHub then reports PR #1578 merged. A read of the
integrated commit's tree confirms exact equality with the validated tree above.

The post-integration [coordinator run 51051282215](https://github.com/protoslang/protos/actions/runs/51051282215)
passed checkout of trusted main, installation-token creation and queue
coordination. Its job ID is `157623761244`. This verifies that the repaired
coordinator executes under the new organization; it does not substitute for a
future PR's own finalization evidence.

Main ruleset `28804841` remained active after transfer, requiring a PR and strict
current-base `protos-pr-exhaustive`. No protection or acceptance bypass was used.

## Remaining work and limits

- Publish this checkpoint in the canonical project-record repository and record
  its exact revision before claiming durable completion of this phase.
- Reconcile broader maintained companion references and publication consumers.
  Other existing public GHCR packages still retain their previous namespace;
  this checkpoint migrates the private interoperability image only.
- Verify live Project projection, external Actions policies and the broader
  issue hierarchy/dependency, access and application inventory as required by
  the owning issue. They were not exhaustively audited here.
- Old installer/download compatibility, all release bytes, website deployment
  and every external integration were not independently exercised here. No
  production website deployment was performed.
- License terms, Part 5 notices and personal attribution were preserved. No
  license URL change or Java/Maven migration is authorized by this checkpoint.
- Keep GITHUB035 open; repository transfer and this product PR do not establish
  completion of its entire original acceptance checklist.
