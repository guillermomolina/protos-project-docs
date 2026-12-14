# D300-C1-R3 — Invariant delta and I213 acceptance evidence

Date: 2026-12-14 (Europe/Madrid). Durable non-normative evidence. [D300 #1511](https://github.com/guillermomolina/protos/issues/1511), [I213 #1513](https://github.com/guillermomolina/protos/issues/1513), [owner approval provenance](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7695481244).

## Authority and revision

- Prior selected [R2](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md) and [invariant audit](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/evidence/D300/D300_C1_R2_FINAL_INVARIANT_AUDIT_2026_12_14.md).
- Reviewed remote I213 branch snapshot [05554ee94f4660c61d012effab2ba1f0acb38fc7](https://github.com/guillermomolina/protos/commit/05554ee94f4660c61d012effab2ba1f0acb38fc7), not integrated main. Its specification, 28 appearance cases, 39 splitter cases, measured-bound cancellation and 52-stage PTY script were checked directly. Local executions preceded this verification; no cryptographic identity of the tested checkout and remote commit is asserted.
- Owner rejected the first monochromatic presentation, accepted the improved appearance subject to the independent extended-color work, requested a continuous adjustable separator, reported “funciona perfecto” after the real interactive check, then explicitly said “apruebo la ratificación” in response to the R3 proposal. The approval is recorded in the Issue comment above.

## GITHUB021 invariant and delta audit

| Previously selected boundary | R3 disposition |
| --- | --- |
| R2 fixed automatic vertical list width | Explicitly extended only after confirmed manual adjustment. Automatic formula and 30-column admission remain unchanged. |
| R2 window-only beginResize | Explicitly reopened: contextual keyboard adjustment of visible vertical list separator; otherwise existing window behavior. No public method added. |
| R2 tab hit regions | Last existing vertical band column is reserved exclusively for the separator; title, close and overflow positions otherwise retained. Horizontal tabs unchanged. |
| D295 modern appearance and plain compatibility | Fixed private surfaces over current named/default Screen colors; complete styles and independent textual markers. Existing decoration admission retained. Plain has the continuous ASCII separator and the same new resize interaction; legacy editorOn, modal and presentationOn unaffected. |
| Single membership, active identity, stack and layout | Unchanged; one confirmed width per Desktop, no per-document width, no new widget or layout tree. |
| Shared capture and preflight/paint/commit | One capture record holds provisional width; incompatible bounds cancel before painting, recomposition uses fresh measured structures. No independent input path or nested public guard. |
| Modal/menu custody, no click-through, resize safety | Preserved; no adjustment while blocked by open menu/overlay/warning. Deferred menu action can start after menu closes if the last visible workspace and holder are compatible. |
| Editor model and viewport independence | No edit, history, selection or revision change as part of separator adjustment; normal layout-dependent viewport clamping remains. |
| Screen borrowing, FFI and Truffle boundaries | Unchanged. No implicit terminal acquisition, publication or raw control. No production Java, new runtime infrastructure or extended palette in this delta. |

DECISION_APPROVAL_PROVENANCE=PASS for the explicitly presented R3 delta. DECISION_INVARIANT_CONSISTENCY=PASS for the bounded reopened clauses and preserved invariants above. This is a targeted R2 delta audit, not a fresh whole-language comparative study. Earlier R2 research remains applicable; the existing shared layout/capture option was selected rather than a new splitter widget, separate manager or application-private resizing mechanism. No unrelated decision or implementation prerequisite is ratified here.

## Observed acceptance and remaining gates

| Evidence | Result / limits |
| --- | --- |
| Manual desktop in a real terminal | Owner reports the separator works perfectly; visual and interactive acceptance of the splitter. No claim of RGB fidelity or comprehensive physical input matrix. |
| Appearance JVM focal | 28/28, exit 0, after correcting test fixture event/draw ordering and initial arrangement. |
| Splitter JVM focal | 39/39, exit 0. |
| Native UI library | 433/433, exit 0, including both focal groups. |
| Earlier JVM/Native PTY failure | Both stopped at splitter press. Terminal output showed inherited 20x70 geometry, separator column 23 (SGR one-based), while the test clicked column 26 assuming 24x80; editor caret moved to line 11. |
| PTY correction | Harness/fixture only: restore 24x80 and verify resize before splitter input. Script grows from 51 to 52 stages. No production change. |
| Native desktop PTY after correction | Owner reported I213_NATIVE_DESKTOP_PTY_EXIT=0. Full final transcript not supplied. |
| Final JVM PTY, full JVM UI and Test Tool regression | Final results not supplied in this exchange; do not infer PASS. |
| Final make check-all, FULL CI, finalized metadata and integration | Pending evidence; no I213 closure. |

The initial seven appearance failures arose from test fixture ordering: press/release require redraw between consumed events, and arrange requires prior compatible draw. The corrected 28/28 result establishes the focal regression. The preceding 366-case and 30-stage results belonged to the earlier slice, not the final candidate.

I212 #1512 is integrated via [PR #1516](https://github.com/guillermomolina/protos/pull/1516) at f40ebca19777d39e2c550cb4f530dd43437a98a3. The successful manual splitter supplies additional real interaction evidence, but does not verify physical middle/right drag, all modifier observations, native function keys/BackTab or post-resize physical drag individually. Keep the existing explicit acceptance gap and declared prerequisite until reconciled; do not invent a dependency mutation.

## Handoff

Reconcile the ratified R3 wording and pending changelog marker within I213, preserve the existing documentation/tutorial/examples and run the remaining applicable focal checks before the integrated gate. Do not edit product sources via project-record publication. D301 extended Screen color work is independent. No performance threshold or new Java implementation is approved. The product specification remains the normative owner.

