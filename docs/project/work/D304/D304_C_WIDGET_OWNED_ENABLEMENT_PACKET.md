# D304 Part C — Widget-owned enablement for Button and CheckBox (decision packet)

Status: **proposed, awaiting exact owner approval; NOT ratified.** Part of
[D304 #1552](https://github.com/guillermomolina/protos/issues/1552), raised by
[LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551). The owner
selected the direction in the active interaction: enablement owned by the widget
(not by each presenter), first scope Button and CheckBox. This packet fixes the
exact contract. No normative or product change is made by this document.

Baseline: guillermomolina/protos `bb50d23b1` (0.4.300) plus the unpublished LIB035
branch; `spec/ui/WIDGETS.md` §§3.2, 3.4, 3.9, 6.4, 7.1–7.3, 10.2, 14.

## 1. Decision and need

A Find/Replace overlay must grey out “Find in selection” when there is no
selection, and its OK Button when the input is invalid. Today:

- MenuItem owns `enabled:`/`enabled()`/`setEnabled()`; selection items carry an
  `enabled` field (D300/D302);
- only the regional presenter has `setEnabled(widget, enabled)`, admitting Buttons
  only, presentation-local (§10.2);
- the desktop and the modal presenters have no enablement for Buttons or
  CheckBoxes, so an overlay cannot disable either, and D304-A's “designated Button
  activates only while enabled” has no public way to be exercised.

## 2. Constraints

- D290: widgets are ordinary semantic objects; they retain no Screen, focus or
  viewport state. Enablement is semantic state (MenuItem precedent), not
  presentation state.
- D295/D302 §6.4: plain disabled Button face `"![ caption ]!"`; modern disabled
  Button style; precedence disabled > armed > focused > normal; plain keeps a
  textual distinction independent of color.
- §10.2 regional `setEnabled` remains (compatibility).
- D304-A: designated Buttons activate only while enabled.
- Structural substitutes are admitted today without an `enabled()` query.

## 3. Prior art (agent's knowledge of the documented APIs; no live fetch)

| System | Mechanism | Contribution |
| --- | --- | --- |
| Qt | `QWidget::setEnabled`, `isEnabled` (effective includes ancestors) | widget-owned; disabled widgets are skipped by focus and ignore input |
| GTK 4 | `gtk_widget_set_sensitive`, `is_sensitive` | widget-owned sensitivity; insensitive is not focusable |
| Swing | `JComponent.setEnabled` | widget-owned; renderer greys text |
| Win32 | `EnableWindow` | widget-owned; disabled controls skip Tab |
| HTML | `disabled` attribute on `button`/`input` | element-owned; not focusable, no activation, form controls greyed |
| Turbo Vision | `sfDisabled` state flag, `setState` | text-UI precedent: disabled views are skipped and drawn dim |
| Protos MenuItem | `enabled:`/`setEnabled` | in-repo precedent; `activate()` answers null when disabled |

All surveyed systems own enablement on the widget; per-presenter enablement has no
mainstream precedent outside Protos §10.2.

## 4. Candidates

- **C1 (selected direction)** — widget-owned enablement on Button and CheckBox,
  effective enablement = widget AND regional presentation-local value.
- **C2** — presenter-owned: extend §10.2 roles and add `desktop.setEnabled`.
- **C3** — C1 for every interactive widget at once.

## 5. Scoring (1–5)

| Criterion | C1 | C2 | C3 |
| --- | --- | --- | --- |
| Matches in-repo MenuItem precedent and prior art | 5 | 2 | 5 |
| One switch for every presenter | 5 | 2 | 5 |
| Smallest sufficient change | 5 | 3 | 2 |
| Compatibility | 5 | 5 | 4 |
| Total | 20 | 12 | 16 |

## 6. Exact proposed contract (C1)

```text
Button(label, action, enabled: true)
enabled()          -> Boolean
setEnabled(value)  -> receiver          value: canonical Boolean
activate()         -> null when disabled, without invoking the action;
                      otherwise exactly as today

CheckBox(label, checked: false, enabled: true)
enabled()          -> Boolean
setEnabled(value)  -> receiver
toggle(), setChecked(value) -> unchanged programmatic semantics
```

1. `enabled` is a canonical Boolean validated at construction and in
   `setEnabled`; state lives in the receiver's own local slots, like MenuItem.
2. Effective enablement of a Button or CheckBox in a presentation is
   `widget.enabled()` AND the regional presentation-local value of §10.2 (which
   still admits only Buttons). A structural substitute without an `enabled` slot
   is enabled; a present `enabled()` must answer a canonical Boolean, otherwise
   an ordinary Error at structural reading. The value is re-read at every refresh
   (§7.6).
3. A disabled Button or CheckBox is not a focus target; Space, Enter and mouse
   never activate or toggle it; if the focused target becomes disabled, focus
   moves to the next eligible target with wrap or is removed, exactly as §10.2.
   Programmatic `toggle`/`setChecked` remain ordinary state changes.
4. Appearance (canonical appearance owner): plain disabled CheckBox draws its
   complete face between the same `!` markers as the plain disabled Button
   (`"![x] label!"` / `"![ ] label!"`), reserving the maximum width so hits do not
   move; modern draws the whole CheckBox, check mark included, with the existing
   `disabled` style (basic and extended), which takes precedence over checked and
   focus styling. Button faces are unchanged.
5. Modal Dialog acceptance (§7.5) is unaffected; the built-in Accept/Cancel
   footer has no widget enablement.
6. D304-A: a designated Button activates only when effectively enabled.

## 7. Failure modes and falsification

- Disabling the focused CheckBox while focused: focus moves; no toggle on the
  pending Space.
- Same CheckBox in two presentations: disabled in both (intended; contrast C2).
- Structural substitute returning a non-Boolean: rejected before drawing.
- Widths: plain disabled face differs; reservation keeps geometry stable when
  toggling enablement.
- Monochrome: plain markers carry the distinction; modern under collapsed colors
  may lose it, as already accepted for Buttons by D302.

## 8. Future scenarios

TextBox, ListBox, ComboBox and RadioGroup can adopt the same three members later
without changing this contract; desktop needs no `setEnabled`.

## 9. Incremental design

Two widgets, three members each, one shared eligibility rule. Deferral cost:
applications cannot express disabled options in overlays (TOOL022).

## 10. Implementation consequences

Ordinary Protos: `Widgets.protos` (Button, CheckBox), structural reading
(`Structure.protos`), shared eligibility (`Interaction.eligible`,
`Rendering.buttonEnabled`), CheckBox faces/styles in `Rendering.protos` and
`Layout.protos` measurement. No Java.

## 11. Compatibility and reversibility

Additive defaults; existing calls and structural substitutes unchanged.

## 12. Deferred

Other widgets; ancestor-propagated enablement (Qt/GTK effective sensitivity);
disabled tooltips/reasons.

## 13. Recommendation and strongest counterargument

Recommend C1 as specified. Against: two enablement sources (widget and regional
§10.2) coexist; a later revision may want to deprecate §10.2's presentation-local
enablement to keep one owner.
