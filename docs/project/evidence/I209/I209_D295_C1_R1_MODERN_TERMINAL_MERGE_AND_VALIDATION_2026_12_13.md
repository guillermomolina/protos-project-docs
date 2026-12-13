# I209 / D295-C1-R1 — Modern terminal appearance and adaptive composition: merge and validation

Date: 2026-12-13. Historical, non-normative implementation evidence.

## Publication identity

- Owning issue: [I209 #1471](https://github.com/guillermomolina/protos/issues/1471), closed as completed.
- [PR #1491](https://github.com/guillermomolina/protos/pull/1491) merged into main at 05:21:53 UTC.
- PROTOS_REVISION: [f64a5f6fb6a88cf1fee80888cd194b27a5e25d04](https://github.com/guillermomolina/protos/commit/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04).
- PR head: `79b3ac45bd63f8e1be61ae959a0909c481185db8`; parent of integrated commit: `65a7fcc7dd31defb4fc3b313390c55080b484107`.
- Candidate and integrated commit have the identical Git root tree `84639f5afea9d837638449790e948e655bfa97f0`.
- Development version remains 0.4.287-SNAPSHOT under release-cycle versioning. The implementation and normative pending fragments are present.
- [D295 #1466](https://github.com/guillermomolina/protos/issues/1466) is already closed; its selected R1 contract is unchanged. The [approved decision](../../decisions/language/D295_C1_R1_MODERN_TERMINAL_APPEARANCE_SELECTED_2026_12_11.md) and [normative audit](../D295/D295_C1_R1_FINAL_NORMATIVE_AND_INVARIANT_AUDIT_2026_12_11.md) remain the historical design authority. [I208 #1464](https://github.com/guillermomolina/protos/issues/1464) supplied the R4 prerequisite.

## Delivered scope

- Modern default and explicit plain appearance for modal and regional presentations; independent lazy box and progress decoration selection using exact one-cell representability. Plain keeps the structural protocol; operational failures and strict application-text admission remain intact.
- Semantic initial accents, reverse focus, disabled precedence, textual state markers and explicit regional style replacement.
- Regional measure() returns fresh frozen minimum and natural extents without drawing, publishing or changing interaction geometry.
- Test Tool uses measured wide, compact and minimal headers, one-row or two-row controls, and a fully visible Stop confirmation before bounded Running and Recent failures regions. Adjacent references group by exact source-association identity; omission counts and empty states remain truthful.
- Runner, admission, Timing, capture, editorOn, and Screen ownership remain unchanged. No production Java changes; Java changes are confined to tests. The merged commit includes two Python CI-test-only inventory corrections.

Revision-bound sources: [implementation fragment](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/changelog/pending/I209.md), [normative fragment](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/spec/changelog/pending/D295-C1-R1.md), [widget specification](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/spec/ui/WIDGETS.md), [appearance](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/protos/lib/ui/terminal/internal/Appearance.protos), [regional presentation](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/protos/lib/ui/terminal/internal/Presentation.protos), [interactive dashboard](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/protos/tools/test/interactive/InteractiveScreen.protos), [Test Tool guide](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/docs/guide/tools/test-tool.md), [interactive example](https://github.com/guillermomolina/protos/blob/f64a5f6fb6a88cf1fee80888cd194b27a5e25d04/protos/examples/test-tool-tui/README.md).

## Validation

Local results are maintainer-reported from the development checkout; merge, candidate tree equality and remote CI are independently verified through GitHub.

| Gate | Result |
|---|---|
| Python PTY harness | 71/71 |
| UI and text conformance | PASS; text 56/56 |
| Interactive Test Tool JUnit | 12/12 |
| Terminal JUnit | 9/9 |
| Real JVM acceptance | 34/34 (Screen 7, TUI results 7, controls 19, repository 1) |
| Native build and runtime compilation | PASS; blocklist 0, call tree complete |
| Native UI and text conformance | PASS |
| Native distribution build | PASS |
| Focal real Native acceptance | 32/32 |
| Local make check-all | Exit 0; 1,617/1,617 core cases |
| Manual visual acceptance | Explicitly approved by maintainer before PR |
| Final PR exhaustive CI | [Run 49070223875](https://github.com/guillermomolina/protos/actions/runs/49070223875), 30/30 jobs successful; [required aggregate](https://github.com/guillermomolina/protos/actions/runs/49070223875/job/150944972188) PASS |

The 32 Native focal scenarios do not represent the entire distribution validator. The final remote gate supplies exhaustive candidate acceptance. The local logs remain under target/i209-validation and target/i209-ci-correction-r2 in the maintainer checkout; they are not attached to this record. The local UI count is not asserted here independently of its successful verdict.

### Corrections and unsuccessful attempts

- Focal scripted fixtures were corrected for constructor binding, assertion transfer, control focus and trailing spaces; the real UI acceptance program was corrected to reuse existing constructor bindings. Subsequent JVM and Native acceptance passed.
- [CI run 49069524462](https://github.com/guillermomolina/protos/actions/runs/49069524462) failed in prepare because aggregate tests still expected 133 planned foreign cases instead of 136 after the three new TUI control scenarios. Expectations were corrected without weakening the aggregate.
- [CI run 49069873025](https://github.com/guillermomolina/protos/actions/runs/49069873025) exposed the same stale counts in the interoperability plan tests (16 versus 19 controls, 133/132 versus 136/135 total with/without optional compositor). The second test-only correction is part of the integrated commit.
- Local interoperability fixture isolation also failed while TMPDIR was inside the checkout; the diagnosis was environmental. No isolation guard was weakened. The final remote CI passed all lanes.

## Coordination and limitations

I209 and D295 are closed as completed, with no pending review or design decision. I209 has no native parent and no current native blocked-by or blocking edges returned by GitHub. No new work, priority, assignee, milestone or dependency is inferred. The Project Status synchronization code projects closed tracked Issues to Done; direct Project-field readback is not exposed by the available connector. Do not equate historical status labels on closed Issues with an open review queue.

The record is documentation-only. Its revision-bound cross-references identify the actual integrated product; literal local git diff --check for the documentation repository is unavailable through the connector. Whitespace and conflict-marker checks on the complete authored record were performed before publication; exact committed content and commit ancestry are to be read back after publication.
