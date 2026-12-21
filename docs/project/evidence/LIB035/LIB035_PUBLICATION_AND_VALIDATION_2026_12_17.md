# LIB035 — Publication and validation

Date: 2026-12-17 (integration); recorded 2026-12-21. Historical, non-normative implementation evidence.

This record completes the [pull request validation checkpoint](LIB035_PR_VALIDATION_EVIDENCE_2026_12_17.md), which left the integrated identity unestablished. The checkpoint is preserved unchanged.

## Publication identity

- [LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551); decision [D304 #1552](https://github.com/guillermomolina/protos/issues/1552) (closed).
- [PR #1553](https://github.com/guillermomolina/protos/pull/1553), merged 2026-12-17 17:26:16 UTC.
- PROTOS_REVISION: `dc881e95338279f186119f1c5d4f6ae5b853416c`, an ancestor of current main.
- Implementation `0.4.301-SNAPSHOT`; specification `0.1.533`. LIB035 appears in the consolidated product changelog at that revision.
- Base: `bb50d23b16c8313b03c461c99e380c202d4afda7`.
- Substantive head: `d000b564735ccdbb1961fa88f88817f7a8d4036c`.
- Finalized PR head: `ceb32db11299da05ec9cfa2e9725326a1b6a5696` (metadata finalization for 0.4.301).

## Delivered scope

As recorded in the checkpoint:

- Explicit default and cancel Buttons for desktop overlays (D304-A).
- Label diagnostic severity (D304-B).
- Widget-owned Button and CheckBox enablement (D304-C).
- Grapheme-aware FileChooser location overflow with a leading truncation marker.
- Single-line TextBox viewport backfill.

The public contract is in `spec/ui/WIDGETS.md`. No production Java change. Ratifications: [D304-A](https://github.com/guillermomolina/protos-project-docs/blob/806b6a3974b705662add50d0b3801033bad5b5a5/docs/project/decisions/language/D304_A_OVERLAY_DEFAULT_AND_CANCEL_BUTTONS_RATIFIED_2026_12_17.md), [D304-B](https://github.com/guillermomolina/protos-project-docs/blob/5670255ce42d45570efff3b9d6e67042ed85675f/docs/project/decisions/language/D304_B_LABEL_DIAGNOSTIC_SEVERITY_RATIFIED_2026_12_17.md), [D304-C](https://github.com/guillermomolina/protos-project-docs/blob/2d4e47f3a50109291b668bfde1a13268886bccb9/docs/project/decisions/language/D304_C_WIDGET_OWNED_ENABLEMENT_RATIFIED_2026_12_17.md).

## Validation

| Acceptance criterion (issue body) | Evidence |
|---|---|
| Widget, terminal appearance, Unicode and focus/history tests | PR-reported `make test-protos-lib LIB=ui`: 797 passed, 0 failed |
| JVM/native PTY | [FULL CI 50082639850](https://github.com/guillermomolina/protos/actions/runs/50082639850), attempt 1, on the substantive head: 33/33 jobs successful, including native-image, the Protos suites and the TUI foreign cases; [protos-pr-validation job 154420551375](https://github.com/guillermomolina/protos/actions/runs/50082639850/job/154420551375) |
| Required PR gates | [Exhaustive acceptance 50113537551](https://github.com/guillermomolina/protos/actions/runs/50113537551) on the finalized head: [protos-pr-exhaustive job 154516732338](https://github.com/guillermomolina/protos/actions/runs/50113537551/job/154516732338) successful |
| Physical Konsole acceptance and local check-all | Owner confirmation in the coordination interaction of 2026-12-21: "si ya está todo probado ok". Recorded as owner-reported; no separate log is attached |

## Closure boundaries

LIB035 is closed with this record. TOOL022 ([#1547](https://github.com/guillermomolina/protos/issues/1547)) owns application adoption and stays independent. No further review is required for this bounded publication.

Reference: [product changelog](https://github.com/guillermomolina/protos/blob/dc881e95338279f186119f1c5d4f6ae5b853416c/CHANGELOG.md).
