# DIST026 — Explicit Portable JVM installation

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1629](https://github.com/protoslang/protos/pull/1629). [DIST026 #1156](https://github.com/protoslang/protos/issues/1156) stays open until the website text is updated in [WEB019](https://github.com/protoslang/protos-website/issues/15). This record is evidence, not approval.

## 1. Identity

| Item | PR #1629 |
|---|---|
| Integrated product | [`be588f38`](https://github.com/protoslang/protos/commit/be588f382e0eb23560b37f84ccc8418ae817507e), `0.4.336-SNAPSHOT` |
| Parent on `main` | `4584dc90edaa413f898a3b713060f9108a151cff` |
| Implementation commit | `35a7193396a7c8c2115a3172385f9f7c8bcaae6a` |
| Finalized head | `a4370e5c2044ca9cd785bec09408439161c8c1e7` |
| Finalized tree, equal to the integrated tree | `ac189b359b1eb8d33bfbe716df27728cc1e5688d` |
| FULL validation of the implementation commit | [CI 51375782101](https://github.com/protoslang/protos/actions/runs/51375782101): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51378853966](https://github.com/protoslang/protos/actions/runs/51378853966): 2 jobs successful, 12 skipped |

Skipped jobs are not new test executions. No GitHub release was created: the installer is downloaded from `main` and works with releases already published.

## 2. Approved contract

The project owner approved the exact contract before implementation; it is recorded in the [DIST026 decision comment](https://github.com/protoslang/protos/issues/1156#issuecomment-7998919906).

- `--portable` selects Portable JVM and `--native` selects Native. Native remains the default, and there is no automatic JVM fallback.
- Portable versions are managed as `vX.Y.Z-jvm` beside Native `vX.Y.Z`. Existing Native installations are not migrated.
- An installation without either option is refused while Portable is active. Downgrades are refused across flavors.
- The manifest, checksum, archive layout and source/runtime identity are verified. Every Portable file is audited against `SHA256SUMS` before activation, reuse or rollback.
- The distribution's launcher checks the exact Java runtime before activation. The installer never installs Java and ignores `PROTOS_ALLOW_UNSUPPORTED_RUNTIME`.

Spec impact: none. The release envelope and release scripts are unchanged.

## 3. Local validation

Run by the maintainer on `d84640ec436f79d8846c2952e1101c01bbc7258c` plus the change, before updating to `4584dc90`, which touches none of the changed files.

| Check | Result |
|---|---|
| Installer tests: Portable, Native, fallback and SNAPSHOT | 133 run, 0 failures |
| `make check-all` | PASS, 1629/1629 Protos tests |
| Real installation of `v0.4.317` in a temporary prefix | PASS |

The real installation used Linux x86_64 with glibc 2.39 and, in order:

1. installed and activated `v0.4.317-jvm`, after its launcher accepted the external Java runtime;
2. ran a program through the managed command;
3. refused an installation without a flavor option;
4. installed Native with `--native` and switched to it;
5. listed `v0.4.317` as active and `v0.4.317-jvm` as inactive.

The Portable archive had SHA-256 `8fd03c169288829945404de2991d003a2b294eda72093356fd87daaa4b06b902`, equal to its published manifest.

## 4. Limitations

- Portable installation skips the Native glibc and architecture checks. Hosts other than the one above are covered only by simulated tests.
- A real rollback and removal of a Portable version were not run; the automated tests cover them with synthetic archives.
- An unsupported Java runtime is reported only after the download. `--inspect --portable` shows the requirement first.
- Local Portable SNAPSHOT archives cannot be installed.
- The raw logs are local and not published.
