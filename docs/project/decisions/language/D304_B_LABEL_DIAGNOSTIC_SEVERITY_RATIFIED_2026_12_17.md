# D304-B — Label diagnostic severity

Owner-selected and ratified design, 2026-12-17. Durable non-normative decision record. The normative reconciliation and implementation remain to be delivered in Protos under LIB035; this document does not itself change the specifications.

- Owning decision: [D304 #1552](https://github.com/guillermomolina/protos/issues/1552) (Part B; Parts A and C ratified separately).
- Triggering work: [LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551).
- Exact selection target: [Part B packet at e02cee6c](https://github.com/guillermomolina/protos-project-docs/blob/e02cee6cf2b6f46e74f5f70dfa79b7b5114657d8/docs/project/work/D304/D304_B_LABEL_DIAGNOSTIC_SEVERITY_PACKET.md), section 6, candidate B1.

## Approval and precedence

The project owner selected the direction in the active interaction (severity owned by `Label`; levels `error`, `warning`, `info`; plain word prefix) and, after reviewing the exact packet, stated: “Apruebo D304 parte B”. This is agent-recorded approval provenance, not an owner-authored GitHub comment. The entire candidate B1 is selected, including its deferrals.

## Selected contract

```text
Label(text, severity: null)
severity()          -> null, "error", "warning" or "info"
setSeverity(value)  -> receiver
```

1. Exact domain `null`, `"error"`, `"warning"`, `"info"`; anything else signals an ordinary Error before mutation; receiver-local state.
2. A structural substitute without a `severity` slot in its delegation chain has severity null; a present `severity()` must answer the domain; re-read at every refresh.
3. Plain draws `"Error: "`, `"Warning: "` or `"Info: "` before the text, measured and admitted whole; null adds nothing.
4. Modern draws the text alone with the severity style: basic foreground red, yellow, cyan on default background; extended palette error, warning and accent foregrounds, surface background on desktop, declared in `colorPairs`. Null keeps the current Label style.
5. Explicit regional styles still replace the complete automatic style. No focus, event, acceptance or status behavior changes.

Deferred: built-in surfaces (FileChooser diagnostic, modal status), `success`, localized prefixes, severity on other widgets.

## GITHUB021 invariant and delta audit

| Invariant or earlier decision | Selected result |
| --- | --- |
| D290 widgets semantic, presentation-free | Preserved; severity is semantic message state. |
| D295/D302 §6.4 plain textual distinction, modern color-first | Preserved; plain word prefix, modern color only. |
| §6.1 strict whole admission of fixed application text | Preserved; prefix plus text admitted whole. |
| §7.9/§14.9 declared color pairs | Preserved; new pairs declared before painting. |
| Existing Labels | Preserved; null default unchanged. Delta: a Label gains one local slot. |

DECISION_APPROVAL_PROVENANCE=PASS; DECISION_INVARIANT_CONSISTENCY=PASS for the recorded constraints and the expressly selected delta. This is a design audit, not a product test result.
