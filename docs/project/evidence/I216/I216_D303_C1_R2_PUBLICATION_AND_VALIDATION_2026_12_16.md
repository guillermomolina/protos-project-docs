# I216 / D303-C1-R2 — Publication and validation

Date: 2026-12-16. Historical, non-normative implementation evidence.

## Publication identity

- [I216 #1540](https://github.com/guillermomolina/protos/issues/1540); [D303 #1538](https://github.com/guillermomolina/protos/issues/1538).
- [Original ratification](https://github.com/guillermomolina/protos-project-docs/blob/2e877b2ca1c1c08aff6c7e8dd29dc0d946b225fd/docs/project/decisions/language/D303_C1_R2_REUSABLE_TERMINAL_EDITING_AND_FILE_CHOOSER_RATIFIED_2026_12_16.md).
- [PR #1542](https://github.com/guillermomolina/protos/pull/1542), merged 2026-12-16 11:45:37 UTC.
- PROTOS_REVISION: `34c32d5ae282bb260e7133294e4cbf2f2fa8cd76`.
- Implementation `0.4.299-SNAPSHOT`; specification `0.1.532`.
- Base: `e52bf22e64b44f675edc6598dfbf352822df9ee8`.
- Substantive head: `f5ead16d3c27bd79236ceb0a7772b2113ad50847`.
- Validated prospective commit: `88c48f142944e12d99e5256b3ba17313f5c81210`.
- Finalized PR head: `ee36827bf51a0c2056fa4d702b6dd6db28ea9bfd`.
- Validated/finalized/event-candidate tree: `dc6a9fe61806adfc84e63f56bd1fddd3f3a6dfff`.

## Delivered scope

Opt-in managed cursor with steady bar, optional underline, blinking bar and block, capability-aware reverse-cell fallback, native editing keys and declared restoration. Shared atomic grapheme-safe range editing, Insert/Overwrite, selection, bounded undo/redo, explicit committed input history, rich TextBox and EditorView admission. FileChooser location metadata and rich Name retain portable confinement and caller authority. Explicit timed ListBox activation, disabled-mnemonic accents and capture-owned resize feedback. Legacy defaults preserved. Normative specifications, changelogs, examples, tutorials, discovery manifests and public guides reconciled. No production Java changes in I216.

### Owner-approved visual refinement

During real Konsole acceptance the owner explicitly rejected the textual INS indicator in FileChooser Name and accepted cursor-only mode feedback. The implemented refinement removes both INS/OVR labels and their reserved cells from single-line fields, including Name; multiline editors retain their status indicators. Owner subsequently confirmed the corrected visual behavior ("si funciona ok"). This refines the original R2 packet only on that visual point; the published normative authority is [WIDGETS §17](https://github.com/guillermomolina/protos/blob/34c32d5ae282bb260e7133294e4cbf2f2fa8cd76/spec/ui/WIDGETS.md) and [specification changelog 0.1.532](https://github.com/guillermomolina/protos/blob/34c32d5ae282bb260e7133294e4cbf2f2fa8cd76/spec/PROTOS_SPEC_CHANGELOG.md). Historical ratification remains preserved.

## Validation

Maintainer local execution: eight managed-cursor JVM and eight Native PTY scenarios passed in earlier focal batches; strict Native build passed with no blocklist/neverPartOfCompilation violations. Final Batch 11 UI conformance 762/762 across 26 groups (maximum 50); JUnit progress grouping and repository discovery passed, five real JVM desktop PTY scenarios passed after harness correction, and final make check-all passed. Owner visual acceptance passed. Local archives remain local evidence, not uploaded repository artifacts.

- [Initial CI failure](https://github.com/guillermomolina/protos/actions/runs/49772075039): stale aggregate/interop expected counts after eight new cursor scenarios; fixed by including existing scenario inventory in six assertions.
- [Second CI failure](https://github.com/guillermomolina/protos/actions/runs/49776573184): 28/30 jobs passed; Java progress grouping exceeded the 50-case bound (60 and 54); split into 50+10 and 46+8 without losing cases. Screen PTY witnesses expected old grip and disabled-mnemonic renditions; fixed explicit pressed and per-grapheme expectations with regression tests. Eight new cursor scenarios passed even in that failed screen lane.
- [FULL CI 49786506671](https://github.com/guillermomolina/protos/actions/runs/49786506671), attempt 1: 30/30 jobs successful. Aggregate job [153390515603](https://github.com/guillermomolina/protos/actions/runs/49786506671/job/153390515603); artifact 16995406340, SHA-256 b4a813d8a4fb32f55b3db2a5084bf7d1fc7213cde89740ae9c2c35a306f5f493.
- [Exhaustive acceptance 49788881995](https://github.com/guillermomolina/protos/actions/runs/49788881995), attempt 1: [job 153391178643](https://github.com/guillermomolina/protos/actions/runs/49788881995/job/153391178643) verdict ACCEPTED, artifact 16995461489. The acceptance log explicitly binds the prospective, finalized and event-candidate trees, version and FULL evidence. The merged SHA is recorded separately from those identities.

## Deferred work and closure boundaries

Owner explicitly deferred real-terminal double-click latency to subsequent general performance work; observed release-to-release processing exceeded the 400 ms example threshold despite closely spaced injected input. Preserve the threshold and activation semantics. No latency fix or performance speedup claimed. Downstream ProtosEdit adoption, launcher/location, Save As recovery and application-specific acceptance are independent TOOL work; TOOL021 historical limitations remain unchanged. PERF081 remains independent. I216 and D303 are closed; no further review required for this bounded publication.

Reference: [product changelog](https://github.com/guillermomolina/protos/blob/34c32d5ae282bb260e7133294e4cbf2f2fa8cd76/CHANGELOG.md).
