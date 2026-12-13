# TOOL019 — ProtosEdit 0.1.0 implementation integration and Native validation

Date: 2026-12-13. Owning Issue: [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465).

## Publication identity

- Application: ProtosEdit; package `protosedit`; command `bin/pedit`.
- [Protos Tools PR #2](https://github.com/guillermomolina/protos-tools/pull/2): merged on 2026-12-13 at 12:33:30 UTC.
- Integrated main revision: [fe89f1612145f3472bedcb905f43e0e56ca2ee6c](https://github.com/guillermomolina/protos-tools/commit/fe89f1612145f3472bedcb905f43e0e56ca2ee6c).
- PR head: [6e1bf13b910e5b2ac41e66b4513d91d984f2d9d6](https://github.com/guillermomolina/protos-tools/commit/6e1bf13b910e5b2ac41e66b4513d91d984f2d9d6).
- [Manifest](https://github.com/guillermomolina/protos-tools/blob/fe89f1612145f3472bedcb905f43e0e56ca2ee6c/applications/editor/package.toml), matching [lock](https://github.com/guillermomolina/protos-tools/blob/fe89f1612145f3472bedcb905f43e0e56ca2ee6c/applications/editor/protos.lock), [application guide](https://github.com/guillermomolina/protos-tools/blob/fe89f1612145f3472bedcb905f43e0e56ca2ee6c/applications/editor/README.md), [changelog](https://github.com/guillermomolina/protos-tools/blob/fe89f1612145f3472bedcb905f43e0e56ca2ee6c/applications/editor/CHANGELOG.md) and [launcher](https://github.com/guillermomolina/protos-tools/blob/fe89f1612145f3472bedcb905f43e0e56ca2ee6c/bin/pedit).
- Version 0.1.0 is integrated as source. The tag `v0.1.0` was not resolvable at verification (GitHub contents lookup returned 404). A separately published GitHub Release is not claimed. The maintainer owns release tagging/publication.

## Validation

Maintainer-provided integrated Native output before the version bump reports:

| Gate | Result |
| --- | --- |
| Native Protos application suite | PASS through integrated make check-all; 138-test inventory in merged documentation; individual final count not reproduced in supplied log excerpt |
| Terminal observer | 38/38 PASS |
| Live Native PTY acceptance | 33/33 PASS; 0 failed, 0 not run, 0 skipped |
| KDE Plasma Wayland clipboard | PASS (scenario 26), ext_data_control_manager_v1 version 1, seat0 |
| Integrated validation | PROTOS_TOOLS_CHECK_ALL=PASS |
| Whitespace check after EOF cleanup | DIFF_CHECK_EXIT=0 |
| Launcher | bash -n, help output and manual opening of README.md; maintainer reported return to terminal |
| Remote repository hygiene/structure CI | [Run 49109992219](https://github.com/guillermomolina/protos-tools/actions/runs/49109992219), success |

Native runtime product revision: [a5e9e157f73d519949a0bbfe4d4f9139e90ce033](https://github.com/guillermomolina/protos/commit/a5e9e157f73d519949a0bbfe4d4f9139e90ce033), 0.4.287-SNAPSHOT, as recorded by the maintainer and integrated guide. Local final PTY evidence: `results/local/validation/editor-pty-native-20261213-131831`. Raw local logs were not copied to the documentation repository. The coordinating agent did not run application tests. Repository CI is static hygiene and structure, not functional acceptance. No JVM application validation is required under the owner-selected Native-only policy; upstream runtime compatibility remains owned by Protos.

The final version-only bump replaces the canonical resolution-input digest with `4943ca2aebfc13ad4adad93f2cbc5a8ba90765425dd4171c9884e50ce95e997f`, independently calculated from the exact LF-terminated resolution input for protosedit 0.1.0. No application tests after the bump are claimed.

## Boundaries and historical findings

Preserve [D294 launch clarification](../../decisions/tooling/D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md) and [maintained TOOL019 scope](../../work/TOOL019/TOOL019_STANDALONE_EDITOR_SCOPE.md). The application is ordinary Protos; the shell entry delegates to the public package runner with explicit grants and a documented host assertion. No production Java or private runtime path added. Upstream I207, I208, I210 and I211 delivery is unchanged. Earlier observer failures and resize ordering failures are preserved as historical evidence in the integrated guide and changelog, not treated as passing live runs. The final acceptance separates deterministic ignored-event dispatch tests from real resize/recovery tests.

The owner chose to finish the initial 0.1.0 implementation before expanding the interface or addressing reported slowness. Permanent menus, mouse interaction, windows, scrollbars and measured performance improvement remain future work; no performance claim, new design selection or formal identifier is allocated here.

## Closure boundary

The tracked application implementation and its Native acceptance are delivered by the merged source revision. Separate release tagging is a maintainer publication step; its completion is not inferred from the merge. The owning Issue retains live closure authority. Static whitespace/conflict-marker checks and post-publication readback are used for this bounded remote documentation change; literal local git diff --check was not executed by the coordinating agent.
