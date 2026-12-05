# GITHUB028 — Mandatory PR gate activation and first automatic integration

Date: 2026-12-05

## Exact publication and validation identities

- [GITHUB028 #1293](https://github.com/guillermomolina/protos/issues/1293), [PR #1295](https://github.com/guillermomolina/protos/pull/1295).
- [Release-cycle prerequisite](https://github.com/guillermomolina/protos/commit/8e0962968d9e7cb317cbed0db5b343bfda4eafc5); see [previous checkpoint](GITHUB028_RELEASE_CYCLE_CHANGELOG_PUBLICATION_2026_12_05.md).
- PR head: [`0c2130467b100a8d7543d6602e0a2ceb3d7fa920`](https://github.com/guillermomolina/protos/commit/0c2130467b100a8d7543d6602e0a2ceb3d7fa920), including the independently tracked BUG049 correction.
- Test merge revision: [`1fe2af9396258e91e233c1364fee7558659bd99d`](https://github.com/guillermomolina/protos/commit/1fe2af9396258e91e233c1364fee7558659bd99d), verified in prepare checkout logs and revision-bound artifact names.
- Integrated main revision: [`c647f157a158aaa7a18efff6b305d35e1e5184cc`](https://github.com/guillermomolina/protos/commit/c647f157a158aaa7a18efff6b305d35e1e5184cc).
- Test merge and integrated commit have the same two parents (base then head) and the identical tree `adefb38ca4eb3ea1ec36197c7b741b11e0b0ed82`. They are different commit identities, not interchangeable revision-bound artifacts.
- Maven development version remains `0.4.286-SNAPSHOT`; consolidated specification revision remains `0.1.525`.

## Implementation and local validation

Every pull_request selects FULL independent of impact. The aggregate independently requires FULL and rejects absence of scoped requirements for PRs. The existing job ID aggregate reports the stable PR check protos-pr-exhaustive. Existing lane, partition, artifact and revision checks, and read-only workflow permissions, are retained. Local focal validation and final make check-all remain distinct from exhaustive remote acceptance. Governance, contributor guide, PR template and audit instructions are reconciled. The new implementation changelog fragment is independent of the earlier release-cycle fragment.

The owner supplied the local transcript: selector 45/45, publication validation 40/40, aggregate 29/29, Java shards 14/14, Protos shards 14/14, total 142/142; toolchain verifier PASS. Owner subsequently confirmed final make check-all and clean diff, and reports all local tests pass. No local full-suite execution is inferred from this report.

## Verified GitHub protection

[Ruleset 28804841](https://github.com/guillermomolina/protos/rules/28804841) is active for the default branch main, with an empty bypass list, mandatory PR, zero required approving reviews, no mandatory last-push or code-owner approval, strict required status check protos-pr-exhaustive from integration ID 15368 (GitHub Actions), deletion restriction and non-fast-forward restriction. Merge, squash and rebase are permitted. Repository auto-merge is enabled; it is requested per PR (the human can use gh pr merge --auto --merge). No merge queue or additional privileged workflow was introduced.

The [earlier PR CI run 47482884615](https://github.com/guillermomolina/protos/actions/runs/47482884615) ended cancelled, with the libraries shard 3 cancelled and the aggregate failed. The PR remained open and its merge state was blocked after ruleset activation. The [successful PR CI run 47487261549](https://github.com/guillermomolina/protos/actions/runs/47487261549) ran from 06:07:12 to 06:28:54 UTC (21m42s), with all 20 jobs successful, including all four parallel Java shards, serial Java, Core and all-library planning and four shards each, foreign providers, compilerability, Native Image and [required aggregate](https://github.com/guillermomolina/protos/actions/runs/47487261549/job/145576232694).

Revision-bound evidence artifacts (GitHub metadata; archive contents not independently downloaded):

- requirements artifact 15918996357, SHA-256 `137987ee27ad4230e31f87547b6b99802227339e94709012db734cdcad41ccb6`;
- aggregate artifact 15919598396, SHA-256 `aa48b6040ccf4ed1a0f7d5c2fc87e5450f928e92e2cbe11628d07436a585996f`.

The PR was explicitly opted into auto-merge by the maintainer using merge commit mode. GitHub reports merge at 06:29:00 UTC, six seconds after successful CI completion. Main was independently observed at the integrated SHA with protection enabled. This establishes real successful integration, not merely a proposed setting. Missing, cancelled and non-FULL evidence are rejected by the existing aggregate and focal regressions.

## Remaining acceptance and safe recovery

The earlier failed/cancelled aggregate corresponded to a blocked PR; changed head was subsequently fully revalidated. Direct-push rejection and a deliberately stale previously-green PR rejection have not been independently demonstrated. Concurrent independent fragment tests were covered by the prerequisite, but a real concurrent-PR scenario has not been demonstrated. These are outstanding acceptance items, not reasons to disable protection. No test push or deliberate main breakage was performed.

When a candidate fails, repair its branch (or an independently integrable prerequisite PR once the gate is present on main), update against current main without force push, and require a new green aggregate. For a changed base, update and revalidate. Do not waive checks. Review modifications to the CI gate carefully: the required check source and static wiring tests do not make a mutable PR workflow immune to malicious changes.

[Post-merge push CI 47489149993](https://github.com/guillermomolina/protos/actions/runs/47489149993) was in progress at this checkpoint. The first merge proves equal tree identity but different commit identity; release consumers still bind evidence to exact revisions. Therefore retain push CI, scheduled and manual recovery; do not relabel or transfer PR artifacts. No claim is made that post-merge CI can already be removed.

GITHUB028 remains open for its remaining real enforcement demonstrations and final evidence. No review status or priority is inferred.
