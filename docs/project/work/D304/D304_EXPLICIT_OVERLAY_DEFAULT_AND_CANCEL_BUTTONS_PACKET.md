# D304 — Explicit default and cancel Buttons for desktop overlays (decision packet)

Status: **proposed, awaiting exact owner approval; NOT ratified.** Raised by
LIB035 (owner feedback during TOOL022 visual acceptance). The owner approved the
direction (“con respecto al Default/Cancel acepto tu propuesta”); this packet fixes
the exact contract that the approval would select. No normative or product change
is made by this document.

Baseline: guillermomolina/protos `main` at bb50d23b1 (0.4.300), `spec/ui/WIDGETS.md`
§§7.3, 14.8, 16.4, 17.2.

## 1. Decision and need

Applications compose desktop overlays (Find, Replace, Go To, confirmations) from
ordinary Buttons. Today `setOverlay(content, accept:, cancel:, title:)` takes two
anonymous callbacks:

- Enter invokes `accept` only from a focused fitting TextBox or EditorView prompt;
- Escape and the title close invoke `cancel`;
- a bottom `Esc Cancel` text is drawn whenever `cancel` exists, except for modern
  titled overlays.

An application that shows `[ OK ]` and `[ Cancel ]` Buttons must pass their
actions again as callbacks, has no Button-level link (disabled OK is still
accepted by Enter in a TextBox), and gets a redundant `Esc Cancel` instruction
next to its own Cancel Button. Decision: how an overlay designates its default
and cancel actions through the canonical Button mechanism.

## 2. Current constraints and ratified decisions

- D290/D302: Button is an ordinary semantic widget; `activate()` invokes its exact
  action once, ignores its normal result including a Future, never accepts or
  closes; enablement is the existing Button eligibility.
- D300/§14.8: overlay owns all input; ComboBox popup and rich history popup have
  transient priority; Escape from an EditorView scroll part first returns to
  content; no callback implicitly clears the overlay; no-fit admits Escape only
  through the exact drawn ASCII `Esc Cancel` affordance.
- D302/§16.4: a FileChooser overlay requires null accept/cancel and supplies its
  own `submit`/`cancel` (its accept/Cancel Buttons are its own parts).
- D303/§17.2: history popup Enter recalls and never accepts; Tab closes and
  traverses.
- Modal `showModal` keeps its built-in Accept/Cancel footer (§7); out of scope.
- No new widget role, theme, timer or Java infrastructure.

## 3. Prior-art survey (from the agent's knowledge of the documented APIs; no live fetch in this session)

| System | Mechanism | Contribution |
| --- | --- | --- |
| Win32 dialogs | `BS_DEFPUSHBUTTON`/`DM_SETDEFID`; Esc sends `IDCANCEL` to the dialog | default and cancel are distinct designated controls; Enter on a focused push button activates that button |
| Qt | `QPushButton::setDefault`, `QDialog` Esc → `reject()`, `QDialogButtonBox` roles | per-button role; focused button wins over default |
| GTK 4 | `gtk_window_set_default_widget`; Esc via `GtkDialog` response `CANCEL` / key binding | default as exact widget reference on the window |
| Swing | `JRootPane.setDefaultButton`; no cancel designation (manual key binding) | exact widget reference; shows the cost of leaving cancel undesignated |
| Cocoa | `keyEquivalent` `"\r"` and `"\e"` on `NSButton` | designation by key equivalence on the button itself |
| HTML | first submit button is implicit default; `<dialog>` `cancel` event on Esc | implicit inference is fragile (order-dependent) |
| Turbo Vision | `bfDefault` flag; `cmCancel` command | text-UI precedent: flag on the button, Esc maps to a command |

Approaches: (a) widget reference on the container (GTK, Swing, Win32 DM_SETDEFID);
(b) flag/role on the button (Qt, Turbo Vision, Cocoa); (c) implicit inference (HTML).

## 4. Candidates

- **A (recommended)** — `setOverlay(..., defaultButton: null, cancelButton: null)`,
  exact Button identities of the candidate content.
- **B** — Button construction option `Button(caption, action, role: "default"|"cancel")`.
- **C** — infer: a content Button whose action is identical to `accept`/`cancel`.
- **D** — status quo plus only hiding `Esc Cancel` when any Button exists.

## 5. Scoring (1–5, higher is better)

| Criterion | A | B | C | D |
| --- | --- | --- | --- | --- |
| Uses canonical Button mechanism | 5 | 5 | 3 | 1 |
| Explicitness / no inference | 5 | 5 | 1 | 2 |
| Scope locality (overlay-only, no widget model change) | 5 | 2 | 4 | 5 |
| Reuse of the same Button across contexts | 5 | 2 | 3 | 5 |
| Compatibility with existing callers | 5 | 4 | 3 | 4 |
| Smallest sufficient change | 4 | 3 | 4 | 5 |
| Total | 29 | 21 | 18 | 22 |

B changes the semantic widget for a presentation-context concern and a role on a
Button reused in two overlays is ambiguous. C depends on closure identity. D does
not connect Enter/Escape to Buttons.

## 6. Exact proposed contract (A)

```protos
desktop.setOverlay(content, accept: null, cancel: null, title: null,
    defaultButton: null, cancelButton: null)
```

1. Admission (before replacement, with the whole composition): each of
   `defaultButton`/`cancelButton` is null or an exact Button identity that is a
   focus target of `content`; they may not be the same Button;
   `defaultButton` with non-null `accept`, or `cancelButton` with non-null
   `cancel`, signals an ordinary Error; a FileChooser overlay rejects both.
   Failure leaves the previous overlay and state unchanged.
2. A designated Button replaces the corresponding callback: the overlay's
   accept action is “activate `defaultButton`”, its cancel action is “activate
   `cancelButton`”, each exactly as Button activation (exact action once, normal
   result ignored and not awaited). Activation happens only when that Button is
   enabled and was drawn in the last committed frame; otherwise the key is
   consumed without any callback.
3. Enter: an open popup keeps priority (ComboBox, history recall); a focused
   Button activates itself; CheckBox and selection widgets keep their own Enter;
   a focused fitting TextBox or EditorView prompt invokes the accept action. No
   other target gains Enter acceptance.
4. Escape: popup closes first; EditorView scroll part returns to content first;
   otherwise the cancel action. Title close invokes the cancel action.
5. Presentation: with `cancelButton`, no `Esc Cancel` text is drawn in any
   fitting form (the Button expresses it). No-fit keeps §14.8 exactly: Escape
   cancels only through the drawn ASCII `Esc Cancel` affordance, and then
   activates `cancelButton` if enabled, otherwise nothing. No new visual marking
   of the default Button.
6. Mouse activation, Tab/BackTab traversal and focus order are unchanged.
   No callback result clears the overlay.

## 7. Failure modes and falsification

- Disabled OK + Enter in TextBox: consumed, no action (today it would accept). Intended.
- Designated Button removed by a content change: structure revalidation rejects
  the frame as incompatible; the designation is validated at every read like
  other overlay identities; a missing Button disables the action, never another target.
- Same Button in another window: identity must be a target of the overlay content.
- Reentrant `setOverlay` from the Button action: existing guard rules apply.
- Hidden/occluded/no-fit Button: not drawn → no activation (no hidden acceptance).

## 8. Future-scenario stress

A `Dialog` modal or regional presentation could later adopt the same arguments
without changing Buttons. Visual default emphasis can be added later as pure
presentation. Severity styling (separate decision) is independent.

## 9. Incremental design

Pay-as-you-go: two optional arguments, null default keeps every existing frame
and key path. Cost of deferral: applications keep duplicated callbacks and the
redundant hint (owner-visible in TOOL022).

## 10. Implementation consequences

Ordinary Protos only: `Desktop.setOverlay` admission, `DesktopInput` routing via
existing Button activation and eligibility, `DesktopComposition` hint
suppression. No Java, no new state beyond two holder slots.

## 11. Compatibility and reversibility

Purely additive; existing calls unchanged. Reversible by removing the arguments.

## 12. Deferred

- Visual emphasis of the default Button.
- Same designation for `showModal`/`presentationOn` (no current need).
- Diagnostic severity styling (separate decision, owner agreed in principle).

## 13. Recommendation and strongest counterargument

Recommend A: exact designation on the presentation that owns Enter/Escape,
matching GTK/Swing/Win32 and keeping Button semantics unchanged.

Against: B (role on the Button) is more discoverable and composes when the same
content is shown by several presenters; A requires every presenter to grow its
own arguments if that need appears.
