# TOOL021 — ProtosEdit 0.3.0 publication and validation (2026-12-16)

## Authority and publication identity

- [TOOL021 #1537](https://github.com/guillermomolina/protos/issues/1537): adoption of the reusable terminal widgets delivered by [I215 #1533](https://github.com/guillermomolina/protos/issues/1533), integrated Protos revision [cea1864f6fe074290f05809a879826ac1cd8c483](https://github.com/guillermomolina/protos/commit/cea1864f6fe074290f05809a879826ac1cd8c483).
- Application baseline: `a44cc7aff2276d6aede7abdc44e2e33fa8fbd6fd` (0.2.0).
- Published application: [7698b4f321d1681c2bddf056ab34941b81ae5808](https://github.com/guillermomolina/protos-tools/commit/7698b4f321d1681c2bddf056ab34941b81ae5808), tree `52c8e96bbc9f3798add60234feae8bab32cc2cf3`. Maintainer direct fast-forward push to main; remote commit, parent, tree and file statistics independently verified. Maintainer reports clean checkout.
- 24 changed files, 3039 additions, 306 deletions. [Manifest](https://github.com/guillermomolina/protos-tools/blob/7698b4f321d1681c2bddf056ab34941b81ae5808/applications/editor/package.toml), [lock](https://github.com/guillermomolina/protos-tools/blob/7698b4f321d1681c2bddf056ab34941b81ae5808/applications/editor/protos.lock) and [changelog](https://github.com/guillermomolina/protos-tools/blob/7698b4f321d1681c2bddf056ab34941b81ae5808/applications/editor/CHANGELOG.md) independently re-read: version 0.3.0, language compatibility 0.1, resolution-input SHA-256 `b1a2ffb48ecce9b8835b0974aa75e7de2426843d403796d1650d20167b268d73`.
- Runtime reported during acceptance: Native 0.4.297-SNAPSHOT. Exact installed binary provenance was not independently established. The integrated I215 revision is the contract/delivery reference, not a verified binary identity for the local executable.
- Source/package publication on main, not a claim of a Git tag, GitHub Release or separately distributed binary.

## Delivered scope

Public FileChooser overlays for Open and Save As, actual ListBox and Unicode TextBox composition, explicit bounded directory observation and exact Path intents, retained directory on failed navigation, exclusive publication and document identity preservation. Menu separators, shared modern desktop appearance, titled overlays and shared editor/status/scrollbar geometry. No production Java or application-private replacement renderer. Updated README files, [FileChooser tutorial](https://github.com/guillermomolina/protos-tools/blob/7698b4f321d1681c2bddf056ab34941b81ae5808/applications/editor/tutorials/06-file-chooser.md), runnable example and acceptance documentation. New and modified source files retain the license notice (headers inspected at the published revision). No normative specification change in this application delivery.

## Maintainer-reported validation before version finalization

| Check | Result |
| --- | --- |
| Focused Native application checks | 133/133 PASS |
| Final logical test stage | PASS (make proceeded to observer; exact total not supplied) |
| Terminal observer | 61/61 PASS |
| Accumulated unique focal Native PTY | 26/26 PASS |
| Final complete Native PTY | 46/48 PASS, 2 FAIL, zero skipped/not run |
| Seven new FileChooser scenarios 42–48 | 7/7 PASS |
| Real KDE Wayland clipboard scenario 26 | PASS |
| Manual Konsole acceptance | Existing scope accepted with deferred UX findings |
| Controlled existing-destination reproduction | 3/3 SHA-256 matches (source, root destination, nested destination) |
| Application git diff --check and staged diff --check | PASS |
| make check-all | FAIL (acceptance exit failure, make error 2) |

Final local run identity (logs not uploaded): `results/local/tool021/final-validation/editor-pty-native-20261216-054007`. Observer and logical stages ran before acceptance; no tests after metadata finalization. Validation is maintainer-reported, not independently rerun. The version finalization also consolidated documentation and added a copied, previously existing example source fixture; no application/harness code changes were made after the reported integrated validation.

## Explicitly accepted limitation and follow-up

[PERF081 #1531](https://github.com/guillermomolina/protos/issues/1531) remains open. Scenarios 29 and 30 both failed with initial editor readiness timeouts on the single-line 1 MiB fixtures. The reported failure excerpt includes `termios_equal=false`; per-case restoration and termination fields were not independently provided for both cases. Neither failure is counted as a pass. No timeout, assertion, scenario or document size limit was relaxed. No performance correction is claimed. [Owner exception record](https://github.com/guillermomolina/protos/issues/1537#issuecomment-7759851819) documents the explicit approval of independent 0.3.0 functional publication despite these two failures; it does not waive PERF081 correction/retest or extend to future versions.

[D303 #1538](https://github.com/guillermomolina/protos/issues/1538) owns the follow-up design checkpoint: actual Location path presentation within authority, coherent initial directory and basename, collision feedback, disabled mnemonics, double-click activation, consistent caret and Insert/overwrite semantics, grip feedback and richer single-line editing with optional entry history. Controlled collision reproduction preserved all three files; no overwrite was established. No D303 design is selected by this publication; cursor shape and mode rendition require explicit owner approval after visual comparison.

TOOL021's independently accepted application scope is published. PERF081 and D303 retain their own acceptance/decision gates.
