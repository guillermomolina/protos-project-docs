# D302-C1 — Owner-approved look and feel; remaining contract gates

Date: 2026-12-15 (Europe/Madrid). Non-normative, revision-bound approval evidence. Owning work item: [D302 #1530](https://github.com/guillermomolina/protos/issues/1530).

## Approval provenance and scope

In the active conversation, after seeing the corrected upper-right window-control mockups, the project owner expressly stated: "ok, mejor, apruebo el nuevo look and feel." The owner also explicitly authorized bounded direct commit and push to guillermomolina/protos-project-docs for this task, and requested ordinary I-family implementation routing where necessary, with normative reconciliation, documentation, tutorials and examples included in the owning implementation issue.

This is agent-recorded provenance of the owner's actual statement, not an owner-authored GitHub comment. It approves the presented visual direction, including the preceding explicit owner corrections; it is not blanket approval of an unpresented exact FileChooser protocol, an unspecified geometry formula, or a full D302 ratification.

Prior investigation and corrections:

- [GITHUB010 comparative investigation and proposed D302-C1 direction](https://github.com/guillermomolina/protos/issues/1530#issuecomment-7723591352).
- [Owner correction: shared bottom row and visibly separate file-list widget](https://github.com/guillermomolina/protos/issues/1530#issuecomment-7723775581).
- [Owner correction: group window controls at upper right](https://github.com/guillermomolina/protos/issues/1530#issuecomment-7723845004).

Research baselines (unchanged product main at this checkpoint):

- [PROTOS_REVISION 1713ca1038cce5ae70138b6ab81d333f66cfc816](https://github.com/guillermomolina/protos/commit/1713ca1038cce5ae70138b6ab81d333f66cfc816).
- [TOOLS_REVISION 3803423c5538478323d44de260aad0c8b6619354](https://github.com/guillermomolina/protos-tools/commit/3803423c5538478323d44de260aad0c8b6619354) (research baseline, not a claim about the owner's installed binary).
- [Prior project-record revision 8d4d3bf22279f0215c4eb468d7dbd05e7172c0e5](https://github.com/guillermomolina/protos-project-docs/commit/8d4d3bf22279f0215c4eb468d7dbd05e7172c0e5).

## Selected visual direction

The approved look and feel is the contemporary high-contrast, Turbo Vision/RHIDE-inspired direction presented in the conversation (visual palette B). It is not a pixel-for-pixel DOS clone. Retain the following constraints in the exact R1 candidate:

| Surface | Approved visual direction |
| --- | --- |
| Menu headings and entries | Selection through a coherent surface and contrast, not literal selection brackets or a prefixed arrow. |
| Disabled commands | Distinct appearance, not an exclamation-mark prefix in the modern appearance; no activation. |
| Mnemonics and shortcuts | Visually distinguish the actual existing mnemonic letter; align shortcuts independently. No new key binding inferred from appearance. |
| Buttons | Solid padded faces with focus/disabled/actual press treatment rather than decorative angle brackets. |
| Window controls | All controls in the upper-right corner, integrated into the title band. Maximize/restore precedes the rightmost close control. A close-only dialog uses the same rightmost placement. No invented minimize operation. |
| Frames and dialogs | Coherent borders and contrasting opaque surfaces; one effective dialog frame/title, restrained depth/shadow where appropriate. |
| Editor | Line and column indicators share one physical row with the horizontal scrollbar, in disjoint cell regions. Position on the left; track uses the remaining eligible region. |
| File chooser | Location, name, actions and a separately recognizable, focusable Files list with its own boundary, viewport, selection and scrollbar. The chooser supports Open and Save As. |

Illustrative logical colors from the comparative mockups: editor text #e6eef7 on #14212d, menu text #172c3c on #dce6ef, selection #ffffff on #17567b, disabled #526474 on #dce6ef, mnemonic #8c241b on #dce6ef, selected mnemonic #ffe29a on #17567b. These are illustrative presentation-policy values, not a new public palette or a physical contrast measurement. Exact glyph admission, cell geometry and physical acceptance remain to be established. In particular, close, maximize and restore glyphs shown in the final mockup are proposed graphical shapes, not a newly ratified Unicode contract.

Corrected layout sketches (ASCII notation for evidence only; not literal modern decoration or native rendering):

```text
+------------------------------------------------------------+
| main.protos                                      [max][x]  |
| 1  source text                                            |
| 2                                                         |
| Ln 4 Col 12 |<==========------------------------------>|  |
+------------------------------------------------------------+

+------------------------------------------------------------+
| Open file                                             [x]  |
| Location  project/src                               Up    |
| + Files ------------------------------------------------+ |
| | examples/                                            ^ | |
| | library/                                             # | |
| | main.protos                                          # | |
| | utils.protos                                         v | |
| +--------------------------------------------------------+ |
| Name      main.protos                                     |
|                                         Open     Cancel  |
+------------------------------------------------------------+
```

The previous separate status/scrollbar rows and split left/right window-control layout are superseded, not alternative accepted defaults. The original conversation mockups were illustrative, not runtime screenshots; no claim is made that the original image attachments or HTML are committed here.

## GITHUB021 invariant and delta checkpoint

Current normative owners: [WIDGETS.md](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/ui/WIDGETS.md), [TERMINAL.md](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/io/TERMINAL.md), [FILESYSTEM.md](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/io/FILESYSTEM.md), [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/io/PROCESS_IO.md).

- D290 and D293: preserve ordinary structural widget protocols, local state, shared presentation guard, bounded composition and explicit Screen custody. No new framework.
- D295 and D300/D301: the modern visual direction changes literal decorations. WIDGETS §§6.4, 7.9 and 14.9 currently require non-color distinctions even without reverse. Removing all such indicators from modern changes an existing guarantee if physical styles collapse. The prior investigation explicitly raised this consequence and proposed explicit plain appearance as the non-color contract. The present approval is scoped to the look and feel; record the exact compatibility/monochrome clause for explicit R1 approval, rather than treating visual approval as unrestricted authorization to weaken the guarantee. No hidden compatibility path, implicit profile fallback, or new Screen capability is selected.
- D300 §14.7: shared-row placement is an explicit owner correction to the prior geometry. The actual current EditorPresentation uses distinct rows; a new formula and hit-map are required. Preserve exact scrollbar range and integer mapping, disjoint hit regions, truthful caret position, keyboard access, narrow adaptation and membership/capture rules. Independent editorOn behavior must not be changed without justification and exact scope.
- D300 overlay: preserve exclusivity, stale-target retirement, no-fit cancellation, one event/one consumer and borrowed Screen lifetime. Exact title/close protocol and geometry remain to be selected. Visual separation of the list does not itself approve a public generic ListBox API.
- D294, D296 and D297: preserve exact Path and document identities, explicit authority, strict bounded reads, exclusive Save As, publication receipts, cleanup and interruption. File selection never grants access or performs publication. Listing results are not reservations or stable resource identities.
- D301: retain stable acquisition-time color plans and bounded rendition, no drawing-time pair mutation, no new Java/Truffle/FFM/Screen infrastructure.

## Remaining exact R1 decisions and delivery

D302-C1 visual direction is approved. D302-C1-R1 is not yet selected or ratified. Resolve and present the exact shared-row geometry, mnemonic/grapheme admission, control/overlay geometry, monochrome consequence, reusable FileChooser role and public protocol, exact name representation and listing bounds, navigation/focus/cancellation and request ownership. The previously proposed 4096 entries/1 MiB retained-name bound is not yet selected; Filesystem.entries remains a full observation, not a bounded provider iterator. Do not silently introduce overwriting for Save As or remove the current new-file-on-Open behavior.

After exact owner approval, GITHUB021 consistency review and durable ratification, allocate an I-family issue for reusable library implementation and the normative reconciliation in that same I issue, not a separate specification-only issue. Include product/specification changelog fragments, public documentation, tutorials, runnable examples, focal logical tests, JVM/Native PTY evidence and manual owner terminal acceptance. Application integration belongs to a TOOL-family owner in the existing coordination structure; verify TOOL020's actual delivery state and dependencies before selecting follow-up routing. No blanket blocker on ongoing TOOL020 work. Include application README, tutorials, examples, help, changelog and native acceptance as appropriate. Do not reopen completed D295, D300, D301, I213 or I214 solely for this additive follow-up.

Use ordinary Protos mechanisms, no invented production Java infrastructure, legacy bypasses or unnecessary framework. Any unavoidable production Java requires a verifiable equivalent method, annotation and behavior in another Truffle language, preferably GraalPy, before it enters implementation scope; guest primitives remain long/double/boolean. Preserve production naming and comment constraints.

## Publication boundary

This record is evidence of a scoped visual approval, not a final decision record or implementation authorization. D302 remains open with status:needs-decision. No I-family allocation is justified by unapproved exact contract details yet. No product edits, executable tests, PTY runs, physical appearance acceptance, or full GITHUB021 ratification are claimed. Local git diff --check was not executed in the connector workflow; perform static whitespace, fence, naming and mention checks and exact committed-content readback. GitHub Project projection is not certified by this record.
