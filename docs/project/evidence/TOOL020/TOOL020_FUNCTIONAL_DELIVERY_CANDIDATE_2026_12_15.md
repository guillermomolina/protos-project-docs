# TOOL020 — Functional delivery candidate evidence (2026-12-15)

## Authority and publication identity

- [TOOL020 #1514](https://github.com/guillermomolina/protos/issues/1514) implements the application part of [D300-C1-R2](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md).
- Application baseline: `fe89f1612145f3472bedcb905f43e0e56ca2ee6c`.
- Application candidate: `af546bab9b86987ec632edf7b30a86304c2354c5`, [PR #3](https://github.com/guillermomolina/protos-tools/pull/3).
- Candidate [manifest](https://github.com/guillermomolina/protos-tools/blob/af546bab9b86987ec632edf7b30a86304c2354c5/applications/editor/package.toml), [lock](https://github.com/guillermomolina/protos-tools/blob/af546bab9b86987ec632edf7b30a86304c2354c5/applications/editor/protos.lock) and [changelog](https://github.com/guillermomolina/protos-tools/blob/af546bab9b86987ec632edf7b30a86304c2354c5/applications/editor/CHANGELOG.md) establish version 0.2.0 and resolution digest `b7d91ca3214fb12d5830ee5f8ca58df82a8ef7a169a6a245825e10e4cd2cf202`.
- The maintainer reports integration. At evidence capture, the direct PR endpoint still reports open, merged=false, and main is `3803423c5538478323d44de260aad0c8b6619354`, with manifest version 0.1.0. This is candidate evidence, not a verified publication or closure record.
- Native runtime reported during acceptance: 0.4.295-SNAPSHOT. Exact runtime commit not independently established for all runs. The application candidate includes metadata changes after testing; no tests after the version bump are claimed.

## Delivered scope

Public Standard Library desktop composition, independent document models and state, horizontal/vertical tabs, permanent menus, internal windows and arrangements, splitter resizing, mouse and keyboard interaction, extended colors, exact identity-bound close/reload/quit, shared clipboard and retained cleanup diagnostics. Documentation, tutorial and example guide updated. No application Java or private runtime access.

## Maintainer-reported validation before version finalization

| Check | Result |
| --- | --- |
| Focused logical checks | PASS, including corrected 108/108 collection/desktop/command/presentation cases |
| Observer | 49/49 PASS |
| Accumulated selected real Native PTY | 39/41 PASS |
| Batch 7A | 12/12 PASS |
| Batch 7B real KDE Wayland clipboard | 1/1 PASS |
| Manual KDE/Konsole visual acceptance | PASS |
| Documentation update | Nine files; applied successfully |
| git diff HEAD --check | No reported errors |
| Final integrated make check-all | Not passed; not claimed |

Local evidence identities (not uploaded): `results/local/tool020/batch-7a/editor-pty-native-20261215-052047`, `results/local/tool020/batch-7b/editor-pty-native-20261215-052249`, and `results/local/tool020/batch-6/projection-comparison/editor-pty-native-20261215-051540`.

## Independent performance follow-up

[PERF081 #1531](https://github.com/guillermomolina/protos/issues/1531) owns the upstream long-line performance regression. Scenarios 29 and 30 failed at the existing 60-second readiness deadline for a 1 MiB single-line document. Diagnostic SIGINT did not finish in the cleanup deadline; forced termination did not restore termios. A 1 MiB multiline control opened in 10.77 s and exited normally. At 64 KiB the legacy first draw took 1.130 s and the desktop frame 21.849 s (the latter includes publication). Neither timeout is a PASS.

The owner explicitly separated functional delivery from this upstream optimization; see the owner-selected delivery boundary in TOOL020. The native dependency was removed and verified empty. Both acceptance scenarios and the public limit remain unchanged. PERF081 must retain the correction and retest obligations. TOOL020 closure requires confirmation of actual application integration under the selected delivery boundary.

This record preserves the evidence and its limits; it does not assert release, full validation or design ratification.

## Final publication verification (2026-12-15)

- Application `main` was advanced by the maintainer using a fast-forward push to [`a44cc7aff2276d6aede7abdc44e2e33fa8fbd6fd`](https://github.com/guillermomolina/protos-tools/commit/a44cc7aff2276d6aede7abdc44e2e33fa8fbd6fd). The live branch and merged PR #3 were independently re-read.
- The reconciled tree is exactly `60c925c36dacf0bb0d0b4bb3f3a8a9c05fa28976`, identical to the finalized candidate. The sole merge conflict was in the PTY harness; the candidate blob was retained. The maintainer reported no staged differences against the candidate and a clean checkout after publication. No tests were rerun after finalization.
- Published ProtosEdit version: 0.2.0. The installed Protos 0.4.297-SNAPSHOT is the baseline for subsequent I215 adoption, not a retroactive acceptance runtime for TOOL020.
- The owner-selected functional delivery exception above remains controlling: 39/41 PTY, both long-line failures retained under PERF081, no full check-all PASS claimed. I215 adoption is a separate application follow-up, not part of this closure.
