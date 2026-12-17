# D304-A — Explicit default and cancel Buttons for desktop overlays

Owner-selected and ratified design, 2026-12-17. Durable non-normative decision record. The normative reconciliation and implementation remain to be delivered in Protos under LIB035; this document does not itself change the specifications.

- Owning decision: [D304 #1552](https://github.com/guillermomolina/protos/issues/1552) (Part A; Part B, color-coded diagnostic severity, remains undecided).
- Triggering work: [LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551), natively blocked by D304.
- Exact selection target: [D304 decision packet at 4a4ea4ce](https://github.com/guillermomolina/protos-project-docs/blob/4a4ea4ce/docs/project/work/D304/D304_EXPLICIT_OVERLAY_DEFAULT_AND_CANCEL_BUTTONS_PACKET.md), section 6, candidate A.
- Product baseline: guillermomolina/protos `bb50d23b1` (0.4.300).

## Approval and precedence

The project owner first accepted the direction in the active interaction (“con respecto al Default/Cancel acepto tu propuesta”) and, after the exact packet was published, stated: “apruebo parte A”. This is agent-recorded approval provenance, not an owner-authored GitHub comment. The entire candidate A of the packet is selected, including its deferrals. Part B of D304 is not selected by this record.

## Selected contract

```protos
desktop.setOverlay(content, accept: null, cancel: null, title: null,
    defaultButton: null, cancelButton: null)
```

1. Each designation is null or an exact Button identity that is a focus target of the candidate content; both may not name the same Button; `defaultButton` with non-null `accept`, or `cancelButton` with non-null `cancel`, signals an ordinary Error; a FileChooser overlay rejects both. Admission happens with the whole candidate before replacement; failure changes nothing.
2. A designation replaces the corresponding callback: the accept action activates `defaultButton`, the cancel action activates `cancelButton`, exactly as Button activation (exact action once, result ignored and never awaited), and only when the Button is enabled and was drawn in the last committed frame; otherwise the key is consumed without a callback.
3. Enter: popups keep priority; a focused Button activates itself; CheckBox and selection widgets keep their own Enter; a focused fitting TextBox or EditorView prompt invokes the accept action. No other target gains acceptance.
4. Escape: popup closes first; an EditorView scroll part returns to content first; otherwise the cancel action. Title close invokes the cancel action.
5. With `cancelButton` no `Esc Cancel` text is drawn while the overlay fits. No-fit keeps §14.8 exactly: Escape cancels only through the drawn ASCII affordance, then activates `cancelButton` when enabled.
6. Mouse activation, traversal and focus order are unchanged; no callback result clears the overlay.

Deferred: visual default emphasis; the same designation for `showModal`/regional presenters.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Selected result |
| --- | --- |
| D290/D302 Button semantics (activate once, result ignored, never accepts/closes) | Preserved; designation reuses activation unchanged. |
| D300 §14.8 overlay custody, no implicit clear, no hidden acceptance, no-fit ASCII affordance | Preserved; designation requires enabled and drawn Button; no-fit rule unchanged. |
| D302 §16.4 FileChooser own submit/cancel | Preserved; designations rejected for FileChooser overlays. |
| D303 §17.2 history popup recall priority, Tab traversal | Preserved. |
| Existing `accept`/`cancel` callers | Preserved; additive null defaults. Delta: a disabled designated default Button makes Enter a consumed no-op. |

DECISION_APPROVAL_PROVENANCE=PASS; DECISION_INVARIANT_CONSISTENCY=PASS for the recorded constraints and the expressly selected delta. This is a design audit, not a product test result.
