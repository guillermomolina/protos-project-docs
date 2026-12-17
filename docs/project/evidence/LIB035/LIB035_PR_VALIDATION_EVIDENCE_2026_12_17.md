# LIB035 — Pull request validation checkpoint (2026-12-17)

This immutable checkpoint records observed candidate evidence, not final product publication.

## Identity and status

- Owning issue: [LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551).
- Decision: [D304 #1552](https://github.com/guillermomolina/protos/issues/1552).
- Candidate: [PR #1553](https://github.com/guillermomolina/protos/pull/1553), head [`d000b564735ccdbb1961fa88f88817f7a8d4036c`](https://github.com/guillermomolina/protos/commit/d000b564735ccdbb1961fa88f88817f7a8d4036c).
- Observed main baseline: [`bb50d23b16c8313b03c461c99e380c202d4afda7`](https://github.com/guillermomolina/protos/commit/bb50d23b16c8313b03c461c99e380c202d4afda7), version 0.4.300 in the consolidated changelog.
- The owner reported integration into main. At this checkpoint both the GitHub connector and public PR page still returned Open, and the main changelog did not contain LIB035. No exact integrated revision or finalized candidate identity was independently established; the temporary merge SHA is not publication evidence.

## Candidate scope

- Single-line TextBox viewport backfills available display cells after deletion, replacement and widening, preserving grapheme boundaries and caret following.
- FileChooser overflow presents a leading truncation marker and the longest fitting suffix without changing the actual location.
- Desktop overlay default/cancel Button designations (D304-A), widget-owned Button and CheckBox enablement (D304-C), and Label error/warning/info severity with modern coloring and plain word prefixes (D304-B).
- Public specification changes are present in the candidate diff at `spec/ui/WIDGETS.md`; no production Java change is reported. TOOL022 owns application adoption.

## Decision evidence

Exact, already-published owner-approval provenance and invariant/delta audits:

- [D304-A](https://github.com/guillermomolina/protos-project-docs/blob/806b6a3974b705662add50d0b3801033bad5b5a5/docs/project/decisions/language/D304_A_OVERLAY_DEFAULT_AND_CANCEL_BUTTONS_RATIFIED_2026_12_17.md)
- [D304-B](https://github.com/guillermomolina/protos-project-docs/blob/5670255ce42d45570efff3b9d6e67042ed85675f/docs/project/decisions/language/D304_B_LABEL_DIAGNOSTIC_SEVERITY_RATIFIED_2026_12_17.md)
- [D304-C](https://github.com/guillermomolina/protos-project-docs/blob/2d4e47f3a50109291b668bfde1a13268886bccb9/docs/project/decisions/language/D304_C_WIDGET_OWNED_ENABLEMENT_RATIFIED_2026_12_17.md)

## Validation observed

| Evidence | Outcome |
|---|---|
| PR-reported focal `make test-protos-lib LIB=ui` | 797 passed, 0 failed |
| PR-reported `git diff --check` | Clean |
| [CI run 50082639850](https://github.com/guillermomolina/protos/actions/runs/50082639850), queried for the candidate head | Completed successfully; all 30 returned jobs succeeded, including native-image, compilerability, Protos suites and TUI foreign cases |
| Public PR check indicator | 33/33 checks OK |
| Local complete suites, final check-all, native PTY and physical Konsole | PR body retains placeholders; separate results not verified |
| Exact finalized/integrated revision and strict final acceptance identity | Not independently established |

This checkpoint does not replace final revision-bound closure evidence. LIB035 publication and TOOL022 dependency release require reconciliation against the integrated product revision.
