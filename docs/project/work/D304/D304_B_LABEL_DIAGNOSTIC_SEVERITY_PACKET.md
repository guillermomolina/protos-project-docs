# D304 Part B — Label diagnostic severity (decision packet)

Status: **proposed, awaiting exact owner approval; NOT ratified.** Part of
[D304 #1552](https://github.com/guillermomolina/protos/issues/1552), raised by
[LIB035 #1551](https://github.com/guillermomolina/protos/issues/1551). The owner
selected the direction in the active interaction: severity owned by `Label`; levels
`error`, `warning`, `info`; plain profile marks severity with a word prefix. This
packet fixes the exact contract. No normative or product change is made by this
document.

Baseline: guillermomolina/protos `bb50d23b1` plus the unpublished LIB035 branch
(D304-A and D304-C implemented); `spec/ui/WIDGETS.md` §§3.1, 6.1, 6.4, 7.1, 7.9,
14.9.

## 1. Decision and need

ProtosEdit (protos-tools, TOOL022) shows diagnostics with a leading `!` because
Protos offers applications no way to present a message by severity:

- `Label` has only text;
- the modal status is red only under extended colors; the FileChooser diagnostic
  and the desktop status have no severity;
- the private `success`/`warning`/`error` styles in `Appearance.protos` are not
  reachable by applications (a comment claiming a Test Tool consumer is stale).

The owner wants color to convey severity in modern profiles, without redundant
punctuation, and an accessible textual distinction where color is absent.
ProtosEdit source was not inspected in this session (repository not available);
the need is taken from the owner's report.

## 2. Constraints

- D290: widgets are semantic and presentation-free; severity is semantic message
  state, like D304-C enablement.
- D295/D302 §6.4: plain keeps textual distinctions independent of color; modern
  uses complete styles instead of redundant punctuation and may lose distinctions
  when colors collapse.
- §6.1: fixed application text is admitted whole with strict `textWidth`; no
  substitution.
- §7.9/§14.9: extended styles are declared in `colorPairs` before painting.
- §10.2 explicit regional styles replace the complete automatic style.
- Desktop passive status admits only Label, Row and Column: a severity Label is the
  natural status-message carrier.

## 3. Prior art (agent's knowledge of the documented APIs; no live fetch)

| System | Mechanism | Contribution |
| --- | --- | --- |
| syslog / log4j / Python `logging` | ordered levels (error, warning, info…) | conventional level set; level is data, rendering is the sink's job |
| ANSI log formatters (e.g. colorized console handlers) | color per level, plain fallback prints the level name | color replaces markers when available; words when not |
| GTK 4 | `GtkInfoBar` / CSS classes `error`, `warning` | severity as semantic class on a message widget, theme draws it |
| Qt | `QMessageBox::Icon`, `KMessageWidget` (KDE) message types | message type on the widget; style owns the look |
| HTML/ARIA | `role="alert"`/`status`, CSS classes | semantic state separate from color; text alternative for accessibility |
| WCAG 1.4.1 | “use of color” | color must not be the only means; justifies the plain word prefix |
| Turbo Vision | message boxes `mfError`, `mfWarning`, `mfInformation` | text-UI precedent: same three levels, title word conveys severity |

## 4. Candidates

- **B1 (selected direction)** — `Label(text, severity: null)` with `severity()` and
  `setSeverity(value)`; presenters style it; plain adds a word prefix.
- **B2** — color only built-in surfaces (FileChooser diagnostic, modal status,
  desktop status); no application API.
- **B3** — new `Message` widget role with severity.

## 5. Scoring (1–5)

| Criterion | B1 | B2 | B3 |
| --- | --- | --- | --- |
| Solves the application case (ProtosEdit) | 5 | 1 | 5 |
| Smallest sufficient change | 5 | 4 | 2 |
| Reuses existing roles and admission (desktop status) | 5 | 3 | 2 |
| Consistency with D304-C widget-owned state | 5 | 2 | 4 |
| Total | 20 | 10 | 13 |

## 6. Exact proposed contract (B1)

```text
Label(text, severity: null)
severity()          -> null, "error", "warning" or "info"
setSeverity(value)  -> receiver      value: null, "error", "warning" or "info"
```

1. The domain is exactly `null`, `"error"`, `"warning"`, `"info"`; anything else
   signals an ordinary Error before mutation. State lives in the receiver's local
   slots.
2. A structural Label substitute without a `severity` slot in its delegation
   chain has severity null; a present `severity()` must answer the domain,
   otherwise an ordinary Error at structural reading. Re-read at every refresh.
3. Plain: the drawable String is the prefix `"Error: "`, `"Warning: "` or
   `"Info: "` followed by the text; null adds nothing. The complete drawable String
   is measured and admitted whole with strict `textWidth` (§6.1), so changing
   severity may change the Label's measured width, as changing its text does.
4. Modern: the drawable String is the text alone; the automatic Label style is the
   severity style. Basic colors: error foreground `"red"`, warning `"yellow"`, info
   `"cyan"`, background `"default"`. Extended: the private palette's error, warning
   and accent foregrounds; on desktop surfaces the background follows the surface
   (§14.9) and the pairs are declared in `colorPairs`. Null severity keeps the
   current Label style.
5. Explicit regional styles (§10.2) still replace the complete automatic style.
6. Severity is presentation-only meaning: no focus, event, acceptance or status
   behavior changes.

## 7. Failure modes and falsification

- Text already starting with `Error:` in plain: duplicated word; application
  responsibility (it should drop its own prefix, as with `!`).
- Collapsed colors in modern: severity indistinguishable; accepted, same as
  D302/D304-C for disabled state.
- Localization: plain prefixes are fixed English, as the existing fixed ASCII
  warning and `Esc Cancel` affordance; localized prefixes are deferred.
- Width change on severity change: relayout like a text change; no hit regions
  are owned by Labels.

## 8. Future scenarios

Built-in surfaces (FileChooser diagnostic, modal status) can later adopt the same
styles and plain prefixes; `success` can be added as a fourth level; localized
prefixes through std:i18n.

## 9. Incremental design

One optional argument and two members on an existing role; styles already exist
privately. Deferral cost: applications keep ad-hoc punctuation.

## 10. Implementation consequences

Ordinary Protos: `Widgets.protos` (Label), `Structure.protos` reading, `Layout.protos`
measurement, `Rendering.protos` drawable text and implicit style, `Appearance.protos`
basic/extended styles and `colorPairs` declarations. Adjust the incidental
WidgetsTest assertion that a Label has exactly one local slot. No Java.

## 11. Compatibility and reversibility

Additive; null default keeps every existing Label, measurement and style.

## 12. Deferred

Built-in surfaces; `success`; localized prefixes; severity on other widgets.

## 13. Recommendation and strongest counterargument

Recommend B1 as specified. Against: built-in surfaces keep their current look, so
Protos-owned diagnostics (FileChooser) are not yet consistent with application
Labels until a follow-up adopts them.
