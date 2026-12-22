# GITHUB035 — Maintained links and integration-queue trust checkpoint

Date: 2026-12-22.

Owning work: [GITHUB035 #1577](https://github.com/protoslang/protos/issues/1577).
Product integration: [PR #1580](https://github.com/protoslang/protos/pull/1580).
Previous checkpoint:
[organization transfer and product integration](GITHUB035_ORGANIZATION_TRANSFER_AND_INTEGRATION_2026_12_22.md).

## Scope

This checkpoint follows the organization transfer. It updates the product's
maintained GitHub links to `protoslang` and fixes a stall in the automatic
integration queue that appeared after the transfer. The Java/Maven namespace
migration remains excluded. Language semantics, public APIs, artifact names,
the CLI identity, authorship and the APL configuration are unchanged.

## Maintained links

Current navigation, installation-guide, support, roadmap and agent authority
links in the product repository now point to the `protoslang` repositories.
Historical references whose original spelling is factual were kept.

## Integration-queue stall

Diagnosis:

- PR #1579 and PR #1580 had every check green and Auto-merge enabled, but stayed
  `BLOCKED`. Main ruleset `28804841` requires only the strict
  `protos-pr-exhaustive` check, and that check exists only after the queue
  publishes the finalization commit.
- [Coordinator run 51064154481](https://github.com/protoslang/protos/actions/runs/51064154481)
  logged `No eligible Auto-merge PR; nothing to do.` after both PRs had
  Auto-merge enabled.
- With the maintainer's token, both PRs met every eligibility condition,
  including `authorAssociation == MEMBER`. The maintainer's `protoslang`
  membership was private (the organization had no public members). The queue
  queries GitHub with the `Protos Auto Rebase` App installation token. That
  token cannot see private memberships, so it does not get `MEMBER`. The
  previous checkpoint's association condition therefore excluded the
  maintainer's own PRs.

The agent could not read the App token's view directly. This diagnosis rests on
the one eligibility condition that differs between the two viewers. It is
corroborated below: the queue resumed once the membership became public.

Resolution:

- The coordinator no longer checks `authorAssociation`. Eligibility still
  requires the exact maintainer login as both PR author and Auto-merge enabler,
  a non-fork head in `protoslang/protos`, a non-draft PR against `main`, a full
  head SHA and an Auto-merge activation time. The regression now accepts every
  association for the maintainer and still rejects other authors, the former
  repository namespace and Auto-merge enabled by someone else.
- Issue intake has the same blind spot. It now trusts the named maintainer by
  login, in addition to the `OWNER`, `MEMBER` and `COLLABORATOR` associations and
  an applied `family:*` label. A new self-test covers a maintainer issue
  reported as `CONTRIBUTOR`. The intake paragraph of `AGENTS.work/COORDINATION.md`
  documents the rule.
- To unblock the queue before this change reached main, the maintainer made
  their `protoslang` membership public. The next coordinator run on the old main
  finalized PR #1580 automatically.

## Exact validation and integration evidence

| Identity | Value |
| --- | --- |
| Base | d37851fd08b6631025d413c41fdb22bb2d09972b |
| Substantive head | 8ef836e55998b105efa5c7e147278f1943993f48 |
| Published metadata finalization | 52704409d363ffc5caed58841e4ba282dcea2f9e |
| Finalization author | `protos-auto-rebase[bot]` |
| Integrated product revision | 62f65890c5d5cc06b74216818a319c9cc8d5b038 |
| Integrated tree | 523ae3f69ffd2dc62bea35e276edb14cbd9f2da9 |
| Implementation version | 0.4.311-SNAPSHOT |
| Merge time | 2026-12-22T18:06:31Z |

Substantive commits:

- `937f4845ba181088fc4afbe9f298740f5279ce3a`: update maintained GitHub links.
- `9d59760a4d4c429a2bbd2ac702c7e85925b4688f`: do not gate the integration
  queue on author association.
- `8ef836e55998b105efa5c7e147278f1943993f48`: trust the maintainer by login in
  issue intake.

Remote evidence:

- [Prospective FULL run 51125805574](https://github.com/protoslang/protos/actions/runs/51125805574)
  passed `protos-pr-validation` for the substantive head (job `157901567023`).
- [Coordinator run 51131158592](https://github.com/protoslang/protos/actions/runs/51131158592)
  logged `Finalized PR #1580 as 0.4.311-SNAPSHOT with commit
  52704409d363ffc5caed58841e4ba282dcea2f9e`. No human published the
  finalization commit.
- [Acceptance run 51131363680](https://github.com/protoslang/protos/actions/runs/51131363680)
  passed the required `protos-pr-exhaustive` check (job `157902877051`). As
  designed by GITHUB034, its functional lanes were skipped; that skip is not a
  new functional PASS.
- The finalization commit's tree equals the integrated revision's tree above.
  No protection or acceptance bypass was used.

The agent did not run any local checks. Before publication, the agent asked the
maintainer to run the coordination unit tests and the issue-intake self-test.

## Remaining work and limits

- The live App-token view was not read directly. With the eligibility fix on
  main, the queue no longer depends on public membership. No later PR has
  exercised that state yet.
- The Java/Maven namespace migration, broader companion references, other GHCR
  packages, live Project projection, external Actions policies, old installer
  and download compatibility, and website deployment remain as listed in the
  previous checkpoint.
- Keep GITHUB035 open. Its original acceptance checklist is not complete.
