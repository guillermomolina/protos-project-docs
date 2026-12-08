# D290-C1 — Bounded semantic widget library and specialized presentation

**Status: owner-selected on 2026-12-08; exact contract completion, normative publication and implementation pending.**

This is a non-normative record of the selected proposal, not product specification,
implementation authorization or executable evidence. [D290 #1399](https://github.com/guillermomolina/protos/issues/1399)
owns the bounded decision; [INC001 #994](https://github.com/guillermomolina/protos/issues/994)
retains its broader exploratory identity. Product baseline:
[4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
[Comparative evidence and approval provenance](../../evidence/D290/D290_C1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md).

Owner approval in the active conversation: “Apruebo D290-C1”. The owner also
explicitly authorized Issue updates and commit/push of this bounded documentation
record. This is agent-recorded conversation provenance, not an owner-authored
GitHub comment. The presented recommendation explicitly retained a final normative
review and consolidation of the editing boundary before ratification or
implementation; approval of C1 does not erase those outstanding gates.

## Selected architecture and bounded API proposal

Two source-backed Standard Library MODULEs: `std:ui` (ordinary semantic widgets
and composition) and `std:ui/terminal` (specialized presentation using public
Screen operations). The common module knows no backend. Import and widget
construction are inert with respect to native resources, network, Tasks and Actors.
No Core or production Java additions, new Truffle machinery, alternate terminal
renderer, native authority bypass, mandatory Model/controller/event bus,
observables or declarative language.

The presented public surface, to be reconciled in the final exact contract:

```text
Label(text)
Button(label, action)
TextBox(label, text: "")
CheckBox(label, checked: false)
Row(children, spacing: "normal", weights: null)
Column(children, spacing: "normal", weights: null)
Dialog(title, body, validate: null,
       acceptLabel: "OK", cancelLabel: "Cancel")
```

| Widget | Proposed messages |
| --- | --- |
| Label | text(), setText(value) |
| Button | label(), activate() |
| TextBox | label(), text(), setText(value) |
| CheckBox | label(), checked(), setChecked(value), toggle() |
| Row, Column | children(), spacing(), weights() |
| Dialog | title(), body(), validate(), acceptLabel(), cancelLabel() |

Ordinary construction and initialization create independent local state; object
bodies do not silently acquire constructor semantics. Visual containment is
independent of immutable delegation. Containers retain a structural copy of the
child collection without cloning identities. The presented tree must reject
cycles and repeated widget identity, with no structural mutation while presented.
No universal visual parent selector or model superclass. Preserve ordinary
aliasing, Closure receiver/capture/return behavior and Error propagation; avoid
accidental rebinding of stored callbacks. Setters answer the receiver; toggle
changes only local Boolean state; activate invokes a zero-argument ordinary
Closure and its normal result is not an implicit modal-close command. Text
arguments are Strings, with single-line domain and no C0/C1 controls or line
separators; no implicit textual conversion.

```text
Terminal.confirm(text, title: "Confirm") -> Boolean
Terminal.message(text, title: "Message") -> null
Terminal.showModal(dialog) -> Boolean
Terminal.showOn(screen, dialog) -> Boolean
```

The first three acquire and deterministically release their own Screen; showOn
borrows a caller-owned Screen, never closes it implicitly, and promises no
automatic restoration of its previous image. Confirmation and ordinary modal
accept/cancel return true/false respectively; message has an acknowledgement
button and Escape dismissal. Validation is an ordinary Closure: null means
valid, nonempty String means show the error and keep the dialog open; other
results signal Error. Cancel does not invoke validation. Callback Errors
propagate with ordinary cleanup. Application persistence happens explicitly
after acceptance; cancel is not automatic rollback of draft widget state or
arbitrary application effects.

## Presentation, layout and lifecycle

Natural and minimum sizes and relative expansion are presentation intentions;
there is no universal coordinate unit. Spacing is none or normal; optional
weights are nonnegative Integers, one per child; zero requests no expansion,
positive values divide surplus proportionally. Without weights preserve natural
sizes when feasible. Reduce shrinkable controls before declaring insufficient
space. When a dialog cannot fit its minimum, indicate that condition, disable
acceptance, allow Escape and recompose on recognized resize. TextBox uses a
horizontal viewport independent of value length. Exact role selector and
remaining geometry/rounding details were not settled in the presented packet.

Focus belongs to the presentation, initially the first interactive element in
visual traversal order, not a prototype or global widget. Tab cycles; up/down
navigate, left/right move the TextBox caret, Backspace deletes, Space toggles a
checkbox/activates a button or inserts in a TextBox; Enter activates the focused
control or accepts from TextBox; Escape cancels. Label and layout containers
are not focus targets. Show focus/caret without depending on color; no invented
Shift+Tab, mouse or physical-cursor API. Static text can use Screen-admitted
text. The proposed initial TUI edit scope was printable ASCII only; the
common TextBox stores Unicode Strings. Reject incompatible initial/presented
values explicitly and visibly reject unsupported input; no silent substitution.
The final decision must consolidate this provisional boundary, including
handling of changes made by callbacks. No claim of full grapheme editing.

Use ordinary ensure with `screen.close().value()` for owned Screen, preserving
cleanup error precedence, nonlocal return and cooperative cancellation unwind.
Acceptance is returned normally only after successful cleanup of owned
resources. Consecutive dialogs are supported; nested or simultaneous modal
presentation is rejected rather than silently acquiring another Screen or
creating an event loop. Guard presentation reentry, including callback
suspension; no shared Java registry. RootActor custody, exclusive active Screen,
non-transferability and existing host authorization are unchanged. Polling is
bounded synchronous input, not a suspension point: same-Actor Task progress and
prompt Future.cancel observation are not promised. Other Actors may progress
independently. Escape is UI cancellation, not Task cancellation.

## Dependencies and deferrals

[D286-A1 #1393](https://github.com/guillermomolina/protos/issues/1393) /
[I199 #1402](https://github.com/guillermomolina/protos/issues/1402) is the
concrete prerequisite for the proposed TUI layout. It adds public
screen.textWidth(text), not a grapheme-boundary API. At the inspected revision
it is selected but not implemented/published. Existing LIB032 Screen remains
complete. LIB034, D283, D284, D285, D287, D288 and D289 are not initial
prerequisites. D157 retains scalar String indexing and a separate grapheme
capability whose public topology is unresolved. Full grapheme editing must
reuse approved existing capabilities or be routed to a separate decision;
no copying private Screen segmentation into widgets.

Defer Form/Field convenience objects, command objects, observability, localization,
clipboard, mouse, advanced styling, tree/table virtualization, editors, docking,
multi-document shells, WebView and WUI/GUI. Preserve the option of specialized
widgets and presentations. Later browser reuse of the same two application bodies
is a falsification probe, not a guarantee of identical layout, synchronous
modality, transport, input or accessibility. No web framework or transport selected.

## Remaining gate

Complete the outstanding whole-document normative reads required by DESIGN.md,
resolve the exact residual public semantics (including the TUI edit admission
boundary, role/protocol, layout allocation and reentry/mutation rules), and
return any materially new decision to the owner rather than inventing it.
Only then reconcile the product normative owner and allocate authorized
implementation. Verify I199 publication before TUI layout consumes it.
D290 remains open; no implementation issue or dependency edge is allocated by
this approval record. No builds, tests, benchmarks, product changes or
portability proof are claimed.
