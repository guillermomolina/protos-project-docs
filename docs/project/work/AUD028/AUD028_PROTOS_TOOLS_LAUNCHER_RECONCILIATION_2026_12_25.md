# AUD028 — protos-tools launcher reconciliation (2026-12-25)

- **Work item:** [AUD028 #1751](https://github.com/protoslang/protos/issues/1751). This record covers `protoslang/protos-tools` only; the other repositories remain open there.
- **Contract:** [D307-C](../../decisions/tooling/D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md), available since Protos 0.4.357.
- **Audited baseline:** `bc668c8` on `main`.
- **Migration commit:** [`8fe128c26ec941c2999f5c308929d65ccf67f36b`](https://github.com/protoslang/protos-tools/commit/8fe128c26ec941c2999f5c308929d65ccf67f36b), five files, 36 insertions, 6 deletions.
- **Authority:** non-normative. No permission policy, API or production Java change.

## Result

`bin/pedit` needed no change: its explicit grants already replace the defaults. The PTY acceptance harness and the documented in-memory commands relied on capabilities being absent, so they now pass `--restricted`. No existing grant or negative assertion was weakened.

## Launch sites changed

"Before" is the effective authority of the unmodified command on Protos 0.4.357 or later.

| Launch site | Intended authority | Before | Action |
|---|---|---|---|
| `acceptance/editor_pty.py`, `Harness.host()` without a Filesystem or Timing grant (scenarios 02, 04, 05, 21–23, 25) | Libraries and interruption at most | All seven defaults | `--restricted` |
| `Harness.host()` with Filesystem, Entropy or Timing (other direct scenarios) | Exactly the listed grants | Exactly the listed grants | `--restricted`, for uniformity; no change in authority |
| Scenario 01, help | None | All seven defaults | `--restricted` |
| Editor README and tutorials 01 and 04, in-memory sessions | Libraries and interruption | All seven defaults | `--restricted` |
| Tutorial 01, `notes.txt` negative case | Libraries only; must fail without Filesystem | All seven defaults | `--restricted` |

The Editor README now also describes the defaults, what suppresses them, and that earlier releases reject `--restricted`. Paths are relative to `applications/editor`.

## Launch sites unchanged

| Launch site | Classification | Reason |
|---|---|---|
| `bin/pedit`; scenario 55, which runs it | Explicit least privilege | Selects reinforced Filesystem, Entropy and Timing. Adding `--restricted` would break its documented minimum runtime, 0.4.329. |
| `make test` (`protos test`) | Bundled Tool | Receives no defaults. |
| Scenario 03 | Launcher usage error | Expected to be rejected, with status 2, before provisioning or guest execution. |
| Scenario 24 | Package rejection | Expected to be rejected before guest execution. |
| Tutorials 02 and 03 | Explicit least privilege | Select Filesystem explicitly. |
| Tutorial 05, `hello.protos` and `unicode.protos` | Trusted default | Local programs that only print. |
| Editor README and tutorial 01, `Main --help` and invalid-argument commands; bare `protos run Main` | Trusted default | Expected outcomes do not depend on absent capabilities. |
| `.github/workflows/repository-check.yml` | Not a launch site | Runs no Protos program. |

`Main/module.protos` and the examples declare no top-level slot with one of the seven capability names. `Main` tests for `filesystem`, `entropy` and `timing` with `hasSlot`, so an implicit grant that is unavailable is handled as an absent capability.

The other remote branches are ancestors of the baseline and need no separate migration: `d294-standalone-editor-policy` (`9490d32e`), `tool019-protosedit` (`6e1bf13b`) and `tool020-multidocument-editor` (`a44cc7af`).

## Runtime requirement

The acceptance harness now requires Protos 0.4.357 or later. The Editor's own minimum is unchanged. Application sources, package version, lock and changelog were not modified, and no release is claimed.

## Maintainer-run validation

**Runtime:** Native Protos 0.4.373-SNAPSHOT, source revision [`53eead1c7720f539a6fd4bd5c15fc01a97c19fc6`](https://github.com/protoslang/protos/commit/53eead1c7720f539a6fd4bd5c15fc01a97c19fc6), clean source, Linux x86_64. The installed name `v0.4.373-SNAPSHOT+8b691c26e684` carries a distribution content hash, not a commit.

| Check | Result |
|---|---|
| Focal PTY scenarios 01, 03–05, 18, 21–25, 31, 55, 59 | 13/13 PASS |
| Application tests | 290/290 PASS |
| Terminal observer tests | 67/67 PASS |
| Complete Native PTY, including the real Wayland clipboard | 67/67 PASS, none skipped or not run |

These checks ran on the working tree that was then committed without further edits. In the complete run, scenario 05 ran with `--restricted` and failed as expected with `opening a file requires a host --allow-filesystem grant`.

Local logs, not uploaded: `results/local/validation/editor-pty-native-20261225-150335` (focal) and `editor-pty-native-20261225-150639` (complete). An earlier focal attempt, `editor-pty-native-20261225-150234`, used a nonexistent launcher path and is not evidence.

**Not run:** the documentation commands by hand; the Editor with the default grants; JVM, which has no acceptance path in this repository.

Scenario 29 passed in this run. One pass does not show that [PERF081 #1531](https://github.com/protoslang/protos/issues/1531) is resolved.
