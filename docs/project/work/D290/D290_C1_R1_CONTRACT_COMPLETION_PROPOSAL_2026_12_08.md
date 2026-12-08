# D290-C1-R1 — Exact initial widget contract completion proposal

**Pending owner approval; not normative, not implementation authorization.**
[D290 #1399](https://github.com/guillermomolina/protos/issues/1399) owns this
work. The owner selected the bounded C1 architecture on 2026-12-08.
[Selected C1 proposal](../../decisions/language/D290_C1_MINIMAL_WIDGET_LIBRARY_SELECTED_2026_12_08.md)
and [approval evidence](../../evidence/D290/D290_C1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md)
remain unchanged. This record proposes only residual observable semantics;
it does not reopen the selected architecture or reinterpret its approval.

Product revision rechecked:
[4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
Prior project-record revision:
[5b3776972069a709179e71808e3ee5cf8f638454](https://github.com/guillermomolina/protos-project-docs/commit/5b3776972069a709179e71808e3ee5cf8f638454).
[I199 #1402](https://github.com/guillermomolina/protos/issues/1402) remains open
and ready; its D286-A1 Screen measurement contract is selected but not published
in the inspected product.

## 1. Common surface: complete, not a framework

Preserve the seven ordinary prototypes and two source-backed MODULEs selected
in C1. No common Widget superclass is required. Each standard prototype can
delegate directly to Object and initialize receiver-local state through
ordinary construct/init. No automatic init for object bodies. Constructor
independence is not a deep-copy guarantee or a restriction on ordinary
explicit aliasing. Inherited standard accessors require the appropriate
initialized receiver-local state; an uninitialized object body does not
magically become a usable field. Ordinary custom object behavior remains legal.

```text
std:ui
  Label(text)
  Button(label, action)
  TextBox(label, text: "")
  CheckBox(label, checked: false)
  Row(children, spacing: "normal", weights: null)
  Column(children, spacing: "normal", weights: null)
  Dialog(title, body, validate: null,
         acceptLabel: "OK", cancelLabel: "Cancel")
```

All seven expose the ordinary message role(), answering respectively
"label", "button", "textBox", "checkBox", "row", "column", "dialog".
This is a library protocol, not a Core recognizer or new type category.
A presentation may accept any ordinary object that fulfills the corresponding
role protocol and value domains; unsupported roles and missing or invalid
behavior signal ordinary Error. Dialog is the presentation root only; no
nested Dialog as a body/child. No general extension-registration system.
The declared role and structural composition must remain stable during a
presentation. Protocol queries must complete normally without changing
composition or suspending; no runtime interception or special enforcement
of arbitrary guest behavior is introduced.

| Role | Messages besides role() |
| --- | --- |
| label | text(), setText(value) |
| button | label(), activate() |
| textBox | label(), text(), setText(value) |
| checkBox | label(), checked(), setChecked(value), toggle() |
| row, column | children(), spacing(), weights() |
| dialog | title(), body(), validate(), acceptLabel(), cancelLabel() |

Text arguments require actual String, no C0/C1 controls or Unicode line and
paragraph separators U+2028/U+2029. Label text and TextBox value may be empty;
interactive labels, dialog title and footer captions must be nonempty.
No coercion, normalization, trimming or implicit localization. Setters
validate before their own state update and answer the receiver; toggle answers
the receiver after inverting exact canonical Boolean. Standard getters read
initialized receiver-local state. Common TextBox accepts Unicode irrespective
of any presentation-specific edit repertoire.

Children must be standard Arrays; spacing is "none" or "normal"; weights
are null or a standard Array of exact nonnegative Integers with one entry
per child. Constructors shallow-copy and freeze the Array structure, keeping
exact element identities; children()/weights() answer those stored frozen
snapshots (or null for absent weights). Empty containers are permitted.
No structural setter, attachment or detach operation in the initial slice.
Validation of the whole graph belongs to presentation: reject a repeated
identity, a cycle, an unknown role or a nested dialog before drawing.
IdentityMap supplies ordinary semantic identity, not user-defined equality.
Use normal Protos reflection and mutation rules; no new object privacy,
deep freeze, parent pointer or ownership registry.

Signatures retain the ordinary source Closure named-argument, default, rest,
missing-argument and excess-argument semantics of CALLABLES.md. No additional
arity checker is required. Object-body syntax and trailing Closures retain
their existing distinct meaning. All initial API names remain ordinary
messages and can be overridden under existing rules.

## 2. Callback clarification

Callbacks are ordinarily invokable values, typically Closures. The ordinary
structural callability rule of CALLABLES.md applies; no new Closure type
recognizer or invokability primitive. Button requires a non-null action;
Dialog permits null to mean no validator. Validate callable shape without
executing the user's callback during initialization. Existing standard
Array.each on an empty standard Array has exactly that read-only admission
and zero-callback behavior; this is one feasible source-only reuse, not a
new public API or mandated implementation trick. The validation is not a
promise that every later actual invocation succeeds; ordinary lookup,
parameter/default binding, override and Error rules remain in force.

Store the exact supplied callback object and invoke it as a local value
retrieved without receiver rebinding (e.g. slotValue of a receiver-local
callback slot). Do not invoke it as a method on the widget or extract the
callback through ordinary member lookup. activate() invokes the action with
zero supplied arguments and answers its exact normal result. The terminal
presentation ignores that result, including a Future; it does not interpret
it as a close command, await or adopt it.

Dialog.validate() invokes the non-null validator with zero arguments and
answers null (valid) or a nonempty single-line String (invalid). An absent
validator answers null. Any other normal result, including a Future, signals
ordinary Error. Acceptance invokes validation exactly once per attempt;
cancel invokes it zero times. User control transfers propagate normally.

## 3. Text boundary: retain the smallest first TUI slice

C1 deliberately proposed a temporary ASCII editing restriction. Select the
exact first TUI edit domain U+0020 through U+007E inclusive (empty value
allowed). All initial and subsequently observed TextBox values in a TUI
presentation must satisfy that domain. Reject incompatible programmatic
values before rendering or successful acceptance; do not silently replace
them. A non-ASCII text event in a focused TextBox leaves text and caret
unchanged and shows a fixed ASCII unsupported-input status. Common widgets
remain Unicode objects; static titles, labels and validation messages are
measured/admitted through Screen.textWidth and drawn through Screen.put.
No implicit ANSI/control interpretation.

Why not use String.size as width or caret for arbitrary Unicode? D157 makes
String indexing scalar-based. The current public regex dialect rejects
grapheme matching. Screen has private Unicode 17 segmentation, but D286-A1
only exposes total logical column width and intentionally defers fitting
and boundaries. A width sum cannot generally tell where to split a grapheme
or whether a substring can be drawn independently. UAX #29 Unicode 17
[revision 47](https://www.unicode.org/reports/tr29/tr29-47.html), section 3,
explains the distinction and editing consequences.

Three meaningful options: (A) ASCII first, no new prerequisite; (B) scalar
editing of arbitrary admitted Unicode with width probes, which may split
multi-scalar clusters, conflate rejection with backend failure and duplicate
semantics; (C) expose reusable exact grapheme segmentation/measurement in a
separate decision before full editing, preserving the existing private
implementation rather than copying it. B is rejected. A meets the two initial
probes and adds no Core/Java/FFI change; its strongest objection is that
accented editable values are excluded, including precomposed letters. C
would improve usability, but needs an exact separate public contract,
error/admission and partial scalar-input policy (including combining marks,
Hangul and future IME). It must not be smuggled into the approved width-only
I199. Recommend A now and C as a separately authorized extension when needed.
Static Unicode and common Unicode storage are not deferred.

## 4. Layout and keyboard policy

No universal coordinate unit. The common module describes order, semantic
spacing and expansion weights, not terminal geometry. Terminal presentation
uses one cell of separation for "normal" and zero for "none", ordinary
bottom-up natural/minimum measurements and top-down allocation. Fixed labels,
button captions, checkbox state/label and title/footer must fit intact; no
manual Unicode fitting or truncation inside child rectangles. A TextBox
has a shrinkable horizontal ASCII viewport, natural width independent of
current value length and minimum sufficient to display at least a character
and a visible insertion position. Its label and focus/caret indicator must
remain visible. Exact visual glyphs, decoration and natural viewport size
are backend choices, not common semantic units or portability guarantees.

For each Row or Column, after reserving gaps, if the available main-axis
extent is between the sum of child minima and the sum of natural extents,
distribute the remaining extent above minima in proportion to each child's
natural-minus-minimum capacity. If the available extent reaches natural
sum, allocate all natural extents first and distribute surplus only to
positive weights; absent or all-zero weights leave surplus unused.
For integer distribution of amount S and positive total W, use cumulative
quotients floor(S * cumulativeWeight / W) and differences of successive
quotients in child order. No floating conversion or host overflow. Each child
stays within its allocated rectangle; cross-axis alignment starts at the
leading edge, allowing containers to use available cross-axis space.
Reject layout below the combined minimum rather than conceal controls.

Reserve a status row across the physical Screen width for validation or
unsupported-input messages; Screen.put may safely clip that row at the
physical right edge, never at an invented grapheme boundary. No word wrap,
general Unicode interior clipping, or scroll container in this slice.
When a dialog cannot fit, use a fixed admitted warning (at least a visible
ASCII marker even on 1x1); only Escape and resize affect the modal state
until the dialog fits. No acceptance or custom action while undersized.
Physical dimensions change only through recognized Screen resize events.
This deliberately does not rely on LIB034.

Initial focus is first in depth-first, child-order traversal of interactive
body controls, then built-in accept and cancel buttons (in that order).
Message helper uses only acknowledgement. Label/layout containers are not
focus targets. Tab and Down move next; Up moves previous; traversal wraps.
Left/Right move a focused TextBox caret, clamped to valid positions; other
controls ignore them. Backspace removes the preceding ASCII scalar if any.
Text input inserts at the caret; Space inserts in TextBox, toggles CheckBox
or activates focused Button/footer. Enter activates focused Button/footer,
toggles CheckBox, or attempts acceptance from TextBox. Escape cancels (or
dismisses message); no Shift+Tab or extra input events presumed.
Caret initially at text end, local to the presentation, clamped to current
length after external replacement; viewport follows it, never edits hidden
data by approximation. Focus and caret remain visible without color (e.g.
separate marker/indicator row). Exact visual appearance is not standardized.

Render initially and after recognized events/normal action or validator
completion; re-read current state before processing an event, rendering and
successful acceptance. No observer or automatic redraw on idle timeout.
Use a structural snapshot of the presented identities/order/roles and reject
a changed structure if observed in a later refresh; no supported structural
mutation while active. Refresh detects external draft edits; no global lock,
no interception of arbitrary slot assignments. Validation messages persist
until another acceptance attempt or data-editing action; ordinary state
effects are not rolled back. No hidden event bus or per-widget Task.

## 5. Modal lifecycle and resource custody

```text
Terminal.confirm(text, title: "Confirm") -> Boolean
Terminal.message(text, title: "Message") -> null
Terminal.showModal(dialog) -> Boolean
Terminal.showOn(screen, dialog) -> Boolean
```

No Session object. Confirm uses the same modal engine with a Label body
and standard footer; message uses private acknowledgement-only mode,
returning null on either acknowledgement or Escape. No extra Dialog
parameter/role for that internal mode. showModal/confirm/message acquire
their own Screen and observe close().value() in ensure. showOn borrows
the supplied operational Screen, uses its existing public messages, and
does not acquire/close it or promise previous-image restoration. No new
Screen identity recognizer or alternative native backend. Callers must not
perform competing raw Screen operations during a borrowed modal.
Any direct interference retains existing Screen/ordinary Error consequences.

One Actor-local presentation guard shared by all four public operations
rejects nesting/reentry before acquisition or input; guard also covers
preflight, callback suspension and owned cleanup. Release via outer ensure,
including acquisition or close failure. Helpers use one private modal
routine, not recursive public guarded calls. Validate backend-independent
structure and argument domains before owned acquisition; backend-dependent
text admission after acquisition and before first presentation. Any failure
unwinds normally; a borrowed resource is never closed by the helper.
No duplicate exclusivity mechanism for actual Screen or cross-Actor registry.
No session may gain native authority by transfer. Widgets do not store live
Screen or session; ordinary Actor/P graph-transfer rules still apply to
their data and callbacks, including any independently captured resources.

Accept/cancel are modal decisions, not transactions. Only successful normal
acceptance returns true; Escape/Cancel returns false; errors, nonlocal
returns and delivered Task cancellation are not false results. Owned
presentation returns normally only after successful release. Close failure
supersedes prior transfer exactly under ensure/ERRORS.md, without new
suppressed-error policy. A failed close is not reopened or retried.
A task awaiting a committed close may unwind under existing rules;
that does not cancel the underlying close. No guarantee of same-Actor Task
progress or prompt cancellation while polling. Explicit suspension in
application callbacks keeps the presentation guard and resumes normally;
other Actor-local work can modify draft state. No atomic snapshot or rollback
is promised across suspension/cleanup; callers must coordinate their own
shared data and persist only after acceptance. No automatic wait for
callback-created Futures, and existing structured task ownership is unchanged.

## 6. Review and remaining gate

The exact residual choices above are a pending R1 proposal, not owner
selection. They preserve C1 and the INC001 incremental-growth invariants,
D260/PLAT078 Screen ownership, D157 scalar indexing, D286 width-only
contract, no new Core/Java, explicit updates, independent future backends.
No new issue or dependency edge has been allocated. I199 remains the only
concrete first-slice foundation publication dependency.

Read/review evidence: complete OBJECT_MODEL.md (1–851) and ERRORS.md
(1–538), CALLABLES.md across the combined evaluation and continuation
(1–1034), and EXECUTION_AND_CONTROL.md across both (1–1006).
The original complete TERMINAL.md review remains valid at unchanged main.
Additional targeted VALUES_AND_COLLECTIONS.md ranges 243–420, 621–907,
2740–3075 and 4512–4561 establish recognizers, Array snapshots,
String scalar semantics and IdentityMap; targeted MODULES.md, IO_CORE.md,
ACTORS.md and FUTURES_AND_TASKS.md establish module isolation, close,
non-transferability, reentry and cancellation. Inspected
protos/lib/collections/array/module.protos and
protos/lib/collections/internal/ArrayTraversal.protos for ordinary source
patterns; D283-B1 confirms the separate bounded Hangul extension.
Full whole-document coverage of the larger cross-domain owners is still
outstanding under DESIGN.md; no completion claim is made.

Primary-source comparative references from the previous packet were verified
in this continuation: [libYUI](https://doc.opensuse.org/projects/libyui/HEAD/index.html),
[Qt layout](https://doc.qt.io/qt-6/qml-qtquick-layouts-layout.html),
[Qt Dialog](https://doc.qt.io/qt-6/qml-qtquick-controls-dialog.html),
[Kirigami forms](https://develop.kde.org/docs/getting-started/kirigami/components-formlayouts/),
[NiceGUI foundations](https://nicegui.io/documentation/section_foundations),
[Vaadin Flow](https://vaadin.com/docs/latest/flow/what-is-flow) and
[Vaadin push](https://vaadin.com/docs/latest/flow/advanced/server-push).
These confirm the selected model/presentation seam without selecting a
web transport or framework. Turbo Vision source was pinned previously.

Future acceptance requires the existing C1 conformance and real JVM/Native
PTY probes plus callback-receiver preservation, explicit non-await,
invalid callable/result domains, frozen shallow children/weights,
duplicate/cycle and changed-tree rejection, weighted rounding/minimum layout,
ASCII edit and unsupported-input behavior, static wide/combining labels,
safe status clipping, no accidental acceptance undersized, same-Actor
reentry across explicit suspension, borrowed Screen custody and close-failure
precedence. Verify no unused authority or Java production changes.
No tests, builds, benchmarks or product edits were executed.
