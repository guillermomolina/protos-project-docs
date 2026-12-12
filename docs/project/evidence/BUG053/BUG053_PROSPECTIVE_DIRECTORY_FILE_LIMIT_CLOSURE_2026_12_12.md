# BUG053 — Prospective directory-file limit validation: publication and closure

## Publication identity

- Owning issue: [BUG053 #1386](https://github.com/guillermomolina/protos/issues/1386).
- Integrated PR: [#1483](https://github.com/guillermomolina/protos/pull/1483), squash-merged on 2026-12-12 at 19:14:06 UTC.
- PROTOS_REVISION: [89d85a86ce81355f3b6098fa2ff00f1470f92f0d](https://github.com/guillermomolina/protos/commit/89d85a86ce81355f3b6098fa2ff00f1470f92f0d), verified on main.
- Validated PR head: [ebf5fbdbc3f2fe6ce6c1c81e0a20a2ddd001546f](https://github.com/guillermomolina/protos/commit/ebf5fbdbc3f2fe6ce6c1c81e0a20a2ddd001546f).
- Exact-head remote validation: [CI run 49012988882](https://github.com/guillermomolina/protos/actions/runs/49012988882); [required exhaustive aggregate](https://github.com/guillermomolina/protos/actions/runs/49012988882/job/150762269786).

## Defect and implemented correction

The canonical Git-index inventory correctly enforced the [I103 #897](https://github.com/guillermomolina/protos/issues/897) limit of 30 directly contained maintained regular files per directory, but pre-staging local validation could miss new untracked source files. During I195, three new test programs caused a remote count of 33 after a locally successful check. The original occurrence is documented in [I195 closure evidence](https://github.com/guillermomolina/protos-project-docs/blob/138ddd573e15789bcd571c1b98d397f91d42bcad/docs/project/evidence/I195/I195_D281_C_IMPLEMENTATION_AND_CLOSURE_2026_12_07.md).

The prospective local inventory uses the validated index, applies Git-reported working-tree deletions and type changes, then admits non-ignored untracked regular files without following symlinks. Both inventories share the counting policy and retain the existing limit, direct/nonrecursive counts, exact exemptions, deterministic reports and fail-closed error handling. The guard does not stage files or modify the index.

Local `make check` and `make check-all` now select prospective validation. The CI compilerability lane retains canonical index validation through `make check-static`. Contributors must also check the explicitly staged candidate with `make directory-file-check` before committing: the prospective inventory cannot predict which subset of changes will be staged.

## Published artifacts

- [Inventory implementation](https://github.com/guillermomolina/protos/blob/89d85a86ce81355f3b6098fa2ff00f1470f92f0d/scripts/directory_file_limit.py).
- [Synthetic Git and Make integration regressions](https://github.com/guillermomolina/protos/blob/89d85a86ce81355f3b6098fa2ff00f1470f92f0d/scripts/test_directory_file_limit.py).
- [Makefile](https://github.com/guillermomolina/protos/blob/89d85a86ce81355f3b6098fa2ff00f1470f92f0d/Makefile).
- [Contributor guidance](https://github.com/guillermomolina/protos/blob/89d85a86ce81355f3b6098fa2ff00f1470f92f0d/CONTRIBUTING.md).
- [Pending changelog fragment](https://github.com/guillermomolina/protos/blob/89d85a86ce81355f3b6098fa2ff00f1470f92f0d/changelog/pending/BUG053.md).

The merged delta comprises five files, 829 insertions and 29 deletions. No Java, Protos language, Truffle, normative specification, version metadata or CI workflow changes were made. Existing APL source notices were preserved in the reviewed patch. I103 and I195 remain completed.

## Validation

| Check | Result | Provenance |
| --- | --- | --- |
| Focused directory-file regression suite | 69/69 PASS, 1.380 s | Maintainer terminal output |
| Canonical report/check | PASS; 705 directories, 3579 files, 0 violations | Maintainer terminal output |
| Prospective report/check | PASS; 705 directories, 3579 files, 0 violations | Maintainer terminal output |
| Final local `make check-all` | PASS | Maintainer confirmation |
| Staged diff whitespace check and canonical guard | PASS; 0 violations | Maintainer terminal output |
| Exact-head CI | 31/31 jobs successful | GitHub Actions API |
| `protos-pr-exhaustive` | PASS | GitHub Actions API |
| Integration into main | PASS | GitHub PR and commit/compare API |

The focused suite covers the pre-staging 30+1 failure, staged/unstaged changes, ignore rules, file types, path handling, exemptions, malformed inventories, index immutability and actual Make guard selection. The post-staging canonical check remains mandatory for partial staging.

The maintainer executed the local checks and product publication; the documenting agent verified the remote results and published this record. No additional agent-executed product tests are claimed.

## Disposition

Implementation, local validation, exhaustive remote acceptance and product integration are complete. BUG053 was automatically closed as completed by GitHub at 19:14:07 UTC on 2026-12-12. This record supplies the durable evidence for final coordination; its exact documentation revision is recorded in the owning issue closure comment after publication.
