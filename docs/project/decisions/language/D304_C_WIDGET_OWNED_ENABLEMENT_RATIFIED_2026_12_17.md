# D304-C — Widget-owned enablement for Button and CheckBox

Owner-selected and ratified design, 2026-12-17. Durable non-normative decision record. The normative reconciliation and implementation remain to be delivered in Protos under LIB035; this document does not itself change the specifications.

- Owning decision: [D304 #1552](https://github.com/guillermomolina/protos/issues/1552) (Part C; Part A ratified separately; Part B, color-coded diagnostic severity, remains undecided).
- Triggering work: [LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551).
- Exact selection target: [Part C packet at 806b6a39](https://github.com/guillermomolina/protos-project-docs/blob/806b6a3974b705662add50d0b3801033bad5b5a5/docs/project/work/D304/D304_C_WIDGET_OWNED_ENABLEMENT_PACKET.md), section 6, candidate C1.
- Related ratification: [D304-A at 806b6a39](https://github.com/guillermomolina/protos-project-docs/blob/806b6a3974b705662add50d0b3801033bad5b5a5/docs/project/decisions/language/D304_A_OVERLAY_DEFAULT_AND_CANCEL_BUTTONS_RATIFIED_2026_12_17.md).

## Approval and precedence

The project owner selected the direction in the active interaction (enablement owned by the widget; first scope Button and CheckBox) and, after reviewing the exact packet, stated: “Apruebo D304 parte C”. This is agent-recorded approval provenance, not an owner-authored GitHub comment. The entire candidate C1 is selected, including its deferrals.

## Selected contract

```text
Button(label, action, enabled: true)      enabled() setEnabled(value)
    activate() answers null without invoking the action when disabled
CheckBox(label, checked: false, enabled: true)   enabled() setEnabled(value)
    toggle() and setChecked(value) unchanged
```

1. Canonical Boolean, validated at construction and in `setEnabled`; state in the receiver's local slots, as MenuItem.
2. Effective enablement = `widget.enabled()` AND the §10.2 regional presentation-local value; a structural substitute without an `enabled` slot is enabled; a present `enabled()` must answer a canonical Boolean; re-read at every refresh.
3. A disabled Button or CheckBox is not a focus target; Space, Enter and mouse never activate or toggle it; a focused target that becomes disabled moves focus to the next eligible target with wrap or removes it.
4. Plain disabled CheckBox face between the plain disabled `!` markers with reserved width; modern uses the existing disabled style with precedence over checked and focus styles. Button faces unchanged.
5. Modal Dialog footer unaffected. D304-A designated Buttons require effective enablement.

Deferred: other widgets, ancestor-propagated enablement, disabled reasons.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Selected result |
| --- | --- |
| D290 widgets retain no presentation state | Preserved; enablement is semantic widget state (MenuItem precedent). |
| D302 §6.4 Button faces and precedence, plain textual distinction | Preserved; CheckBox gains the analogous disabled distinction. |
| §10.2 regional presentation-local Button enablement | Preserved and combined by AND. |
| D304-A designated Button eligibility | Preserved; now publicly exercisable. |
| Structural substitutes | Preserved; absence of `enabled` means enabled. Delta: disabled `Button.activate()` answers null. |

DECISION_APPROVAL_PROVENANCE=PASS; DECISION_INVARIANT_CONSISTENCY=PASS for the recorded constraints and the expressly selected delta. This is a design audit, not a product test result.
