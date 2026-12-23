# GITHUB035 — Closure record

Date: 2026-12-23.

Owning work: [GITHUB035 #1577](https://github.com/protoslang/protos/issues/1577).
Previous checkpoints:
[organization transfer and product integration](GITHUB035_ORGANIZATION_TRANSFER_AND_INTEGRATION_2026_12_22.md)
and
[maintained links and integration-queue trust](GITHUB035_MAINTAINED_LINKS_AND_QUEUE_TRUST_2026_12_22.md).

## Scope at closure

During the work the owner made two scope decisions:

- The Java package and Maven namespace rename is not part of GITHUB035. Java
  root `com.guillermomolina.protos` and Maven groupId `com.guillermomolina` are
  unchanged.
- The APL-1.0 Designated Web Site and the Part 5 License Notices must move to
  `https://github.com/protoslang/protos`.

The website deployment, a new distribution, and new versions of the companion
repositories that point to the new coordinates are owner-scheduled follow-up
work. They start after this closure and are outside GITHUB035.

## Product publications after the previous checkpoints

| PR | Change | Substantive head | Finalization | Integrated revision | Integrated tree |
| --- | --- | --- | --- | --- | --- |
| [#1582](https://github.com/protoslang/protos/pull/1582) | Release identity and installer | `928ac2d3b0cb` | `8f0546c86dd6` (0.4.312) | `02ecda3edd39657c9fbdab4cc3eee9db149fd143` | `240f6c83c28b31e933fc9d7eaa096bbbb9714e0f` |
| [#1583](https://github.com/protoslang/protos/pull/1583) | GHCR namespace | `8f30555d41f9` | `abc529006b26` (0.4.313) | `7fcdc94a97911c94db2cb87c54a5a82a3ca6f2c9` | `6e6a5fbd2c45ce6aeaf4229c6d2009608c1f111f` |
| [#1584](https://github.com/protoslang/protos/pull/1584) | License URL | `4fd64a5db4f5` | `6854d2e4c686` (0.4.316) | `70527224b05001b6ae09dace7e21f10f0a76fb19` | `16bcae84d14e5071f75b96da0b9438607ce74024` |

Remote evidence:

| PR | `protos-pr-validation` | `protos-pr-exhaustive` |
| --- | --- | --- |
| #1582 | [51137053996](https://github.com/protoslang/protos/actions/runs/51137053996), attempt 1 | [51140637746](https://github.com/protoslang/protos/actions/runs/51140637746) |
| #1583 | [51143764738](https://github.com/protoslang/protos/actions/runs/51143764738), attempt 4 | [51156930898](https://github.com/protoslang/protos/actions/runs/51156930898) |
| #1584 | [51228954292](https://github.com/protoslang/protos/actions/runs/51228954292), attempt 1 | [51231364229](https://github.com/protoslang/protos/actions/runs/51231364229) |

`protos-auto-rebase[bot]` published all three finalization commits. Each
finalization tree equals its integrated tree, and no protection or acceptance
bypass was used.

Attempts 1 to 3 of #1583 failed in unrelated concurrent Java tests:

- Attempt 1 could not resolve the CI image. At that time
  `ghcr.io/protoslang/protos-ci` was still being copied and was private.
- Attempts 2 and 3 failed in intermittent Java tests. That defect was diagnosed
  and fixed as [BUG060 #1585](https://github.com/protoslang/protos/issues/1585)
  in PRs [#1586](https://github.com/protoslang/protos/pull/1586) and
  [#1587](https://github.com/protoslang/protos/pull/1587).

The validation of #1584 already included both BUG060 slices and passed on its
first attempt.

The #1584 branch carried an accidentally committed BUG060 commit and its revert.
That history made GitHub's rebase update fail with `base changed`, which stalled
coordinator runs 51227925973 and 51227933930. The human merged `main` into the
branch, after which the queue finalized the PR normally. Fail-open handling of an
un-updatable queue head is a separate follow-up.

### Release identity and installer (#1582)

- New distributions, artifact sets, interoperability artifacts and Standard
  Library documentation provenance record `https://github.com/protoslang/protos`.
  Release publication requires the `protoslang/protos` origin.
- The installer downloads from `protoslang/protos`. It accepts either the
  organization identity or the pre-transfer `guillermomolina/protos` identity
  that existing releases record (owner decision: accept both). It still rejects
  any other source repository. Four regressions cover both identities and a
  foreign repository, in the manifest and in `SOURCE.txt`.

### GHCR namespace (#1583)

The human copied the five public packages with
`skopeo sync --all --preserve-digests` into `ghcr.io/protoslang`. The originals
were kept. Every tagged version was copied:

| Package | Org/user versions | Anonymous pull after cutover |
| --- | --- | --- |
| `protos-ci` | 9/9 (lock digest `sha256:9b409221…` present) | 200 |
| `protos-devcontainer` | 1/7 (only `ci` is tagged) | 200 |
| `protos-website` | 100/100 | 200 |
| `protos-stdlib-documentation` | 1/1 (website-pinned manifest `sha256:19b27bb3…`) | 200 |
| `protos-benchmarks/igv-analyzer` | 6/6 | 200 |

Public package creation had to be enabled in the organization settings first.
`protos-ci-interop` stays private as before. The CI image lock, the CI jobs, CI
image publication, Standard Library documentation publication and the toolchain
verifier now use `ghcr.io/protoslang`. The image digests are unchanged.

### License URL (#1584)

The Designated Web Site in `LICENSE.TXT` and every Part 5 License Notice, 3,069
product files in total, now name `https://github.com/protoslang/protos`. The
license terms, Exhibit A selections and Initial Contributor are unchanged. The
byte-exact parser fidelity fixtures were edited byte-safely. The same change was
published here as `5fc785419af109b68013977483fe9acd84e9c07e` (`LICENSE.TXT`).

## Remaining legacy references, all intentional

At `70527224b05001b6ae09dace7e21f10f0a76fb19`, apart from `CHANGELOG.md`, only
these files mention `github.com/guillermomolina`:

- `dist/install.sh` and `dist/tests/release/test_install_release_selection.py`:
  the accepted pre-transfer release identity.
- `tools/ci_interop/Containerfile`: its exact digest is pinned by the
  interoperability image lock. Its notice changes when that image is next
  rebuilt.
- `protos/tests/conformance/library/xml/official/PROVENANCE.json`: the
  historical provenance of a fixture.

Historical evidence and decision records in this repository keep their original
links. Repository, pull request and release-download links redirect, but issue
links do not: see the correction below.

Companion repositories:

- `protos-website`, `protos-devcontainer`, `protos-vscode-extension`: no
  maintained legacy reference.
- `protos-tools`: legacy references only in tracked generated `target/`
  acceptance output.
- `protos-benchmarks`: legacy references only in historical results.
- `protos-realworld-example-app`: links and origin updated by the human.

## Verification at cutover

- **Redirects:** the old repository URL, its releases page and the latest-release
  page redirect to `protoslang/protos`. The `v0.4.287` `RELEASE_MANIFEST.txt`
  downloads from the old and the new URL alike.
- **Website and installer:** `protoslang.com` redirects to `www.protoslang.com`
  (200). The former domain `protos.guillermomolina.com` also reaches it. The raw
  `dist/install.sh` is served from both repository paths.
- **Repository settings:** Actions enabled, read-only default workflow
  permissions, auto-merge and branch deletion on merge enabled.
  `protos-auto-rebase` is installed with selected-repository access.
- **Project automation:** Issue intake and Project status synchronization runs
  succeed in the organization, for example runs 51229101200 and 51229100662.
  The cancelled runs beside them were superseded by concurrency.
- **Not verified:** the organization Actions policies and the Project views
  could not be read with the available token scopes (`admin:org`,
  `read:project`). Organization-wide 2FA enforcement is off. It was reported to
  the owner and left unchanged.
- **Deployed website:** it still links to the old repository. Redeployment is
  the owner's follow-up described above.

## Correction (2026-12-23, after closure)

Checked anonymously after closure:

- These old-namespace URLs redirect: the repository root, `/pull/<n>` and
  `/releases/download/...`.
- Old issue URLs such as `https://github.com/guillermomolina/protos/issues/15`
  and `/issues/1577` return **404**. The same issues return 200 under
  `protoslang/protos`.

Old issue links in historical records are therefore broken for anonymous
readers. They are not covered by a redirect, as the previous section implied.
The transfer redirects are managed by GitHub, cannot be configured, and would
end permanently if a repository named `protos` were ever created in the
personal account again.

## Closure evidence

```text
PROTOS_REVISION=70527224b05001b6ae09dace7e21f10f0a76fb19
PROJECT_RECORD_REVISION=<this record's publishing commit>
DURABLE_RECORD_DECISION=REQUIRED
```
