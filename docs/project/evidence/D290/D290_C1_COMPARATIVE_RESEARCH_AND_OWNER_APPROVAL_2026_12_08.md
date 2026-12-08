# D290-C1 — Comparative research and owner approval evidence

Date: 2026-12-08. Non-normative evidence. [Selected proposal](../../decisions/language/D290_C1_MINIMAL_WIDGET_LIBRARY_SELECTED_2026_12_08.md).
[D290 #1399](https://github.com/guillermomolina/protos/issues/1399), [INC001 #994](https://github.com/guillermomolina/protos/issues/994).
PROTOS_REVISION: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
Owner's exact active-conversation approval: “Apruebo D290-C1”; documentation
publication separately authorized in the same request. The decision record
preserves the candidate as presented, including its limitations; this is not
a claim that the owner independently answered every outstanding subquestion.

## Comparative evidence (GITHUB010)

Primary-source references independently confirmed during evaluation or this
approval reconciliation on 2026-12-08. The web documentation is a dated
observation of moving upstream documentation, not a pinned source revision.

| System and design family | Evidence and consequence |
| --- | --- |
| Turbo Vision — specialized TUI | [TGroup at af3a4295](https://github.com/magiblot/tvision/blob/af3a4295a88502aef39fc7e2b238c7d078d34688/source/tvision/tgroup.cpp), [TDialog](https://github.com/magiblot/tvision/blob/af3a4295a88502aef39fc7e2b238c7d078d34688/source/tvision/tdialog.cpp): execute/execView, focused dispatch, validation and modal state. Reuse the idea of local composition and focus, not global command infrastructure or C++ hierarchy. |
| libYUI — abstract multi-backend widgets | [Primary documentation and HelloWorld](https://doc.opensuse.org/projects/libyui/HEAD/index.html): backend factory creates popup/layout/controls, then waits for event and destroys dialog. Supports portability but factory-per-control and backend-wide contract cost more than today's needs. |
| Qt Quick — declarative layout and controls | [Layout](https://doc.qt.io/qt-6/qml-qtquick-layouts-layout.html), [Dialog](https://doc.qt.io/qt-6/qml-qtquick-controls-dialog.html): intrinsic/minimum/preferred sizing, growth and accept/reject. Borrow intentions, not QML, automatic bindings or toolkit-wide geometry. |
| KDE Kirigami — adaptive presentation | [Layout and navigation](https://develop.kde.org/hig/layout_and_nav/), [FormLayout](https://develop.kde.org/es/docs/getting-started/kirigami/components-formlayouts/): semantic units, labels and constrained responsive layout; no full application shell needed for first probe. |
| NiceGUI — server-side web presentation | [Technological foundations](https://nicegui.io/documentation/section_foundations): Python elements, Vue/Quasar browser rendering, Socket.IO and client outbox. Separation is viable but transport, reconnect and synchronization belong to a future web backend. |
| Vaadin Flow — server-side component model | [Flow runtime](https://vaadin.com/docs/latest/flow/what-is-flow), [server push](https://vaadin.com/docs/latest/flow/advanced/server-push): server component events, browser DOM instructions and session-lock constraints. Do not impose remote coordination on local widgets. |

Other web toolkits, e.g. Flet, are not separately compared here because
the web family is represented by two materially different production
frameworks and transport selection is expressly deferred. No dependency or
upstream framework is selected.

### Candidate scores as presented (1–5, design judgments, not measurements)

A = TUI-specific; B = full abstract multi-backend architecture; C = bounded
hybrid; D = defer library and build directly on Screen.

| Dimension | A | B | C | D | Rationale |
| --- | ---: | ---: | ---: | ---: | --- |
| Correctness | 5 | 4 | 5 | 5 | A/C/D directly preserve Screen; B adds coordination contracts. |
| Protos alignment | 4 | 3 | 5 | 4 | C ordinary object composition; B premature abstraction. |
| Present proportionality | 5 | 2 | 5 | 3 | B pays for unused backends; D duplicates consumer logic. |
| Incremental growth | 3 | 4 | 5 | 2 | C preserves application bodies; D requires extraction. |
| Future resilience | 2 | 5 | 5 | 4 | A exposes terminal coupling; B/C preserve alternatives. |
| Scalability | 3 | 4 | 4 | 2 | B/C separate presentation; virtualized views remain future work. |
| Conceptual simplicity | 5 | 2 | 5 | 4 | B adds abstractions; C keeps initial vocabulary small. |
| Portability | 2 | 5 | 4 | 2 | B targets multiple backends now; C reserves seam, not proof. |
| Resource cost | 5 | 3 | 5 | 5 | No remote/reactive machinery for A/C/D. |
| Failure/operability | 4 | 3 | 5 | 3 | C separates local state and resource lifecycle. |
| Reversibility/migration | 3 | 2 | 5 | 4 | C avoids terminal coupling and premature universal API. |
| Evidence maturity | 5 | 3 | 4 | 5 | A/D build on published Screen; C requires browser falsification. |
| Total / 60 | 46 | 40 | 57 | 43 | Qualitative gates dominate totals. |

Confidence HIGH for the observed Screen contract; MEDIUM for C portability,
growth and scalability pending a second presentation. Scores express relative
design merits, not proven conformance. B overengineering: every user would pay
for unneeded abstractions; A underengineering for the stated reuse objective:
future application bodies would need replacement. D remains reversible but
repeats event/focus/validation work. C keeps the current application API and
backend boundary; strongest objection is abstraction before two actual backends.
Escape path: backend-specific widgets and adaptive composition, revising the
common contract if the second probe falsifies it, rather than pretending success.

## GITHUB021 invariant and delta review

| Applicable invariant | Candidate treatment |
| --- | --- |
| INC001 progressive complexity, dialog-to-form first | Preserved; seven widgets and two modules, not a universal framework. |
| Ordinary constructors and object bodies distinct; containment independent of delegation | Preserved; no implicit init or visual parent as delegation. |
| D260/PLAT078 explicit authority, RootActor, exclusive non-transferable Screen | Preserved; acquire vs borrow explicit; no native bypass or global registry. |
| D260 synchronous polling and Closable close | Preserved; no same-Actor scheduling or cancellation promise; ensure observes close Future. |
| D157 scalar String semantics | Preserved; do not equate scalar count, graphemes and visual columns. |
| D286-A1 exact width only | Preserved; no new width engine, fitting or segmentation API inferred. |
| Optional observation, backend-specific geometry, accessibility intent | Preserved; no mandatory reactivity, CSS or claim of identical accessibility. |
| Production Java/Truffle restrictions | Preserved at proposal level: zero Java/Core changes; no new primitive. |

No conflicting owner invariant is identified in the selected architectural
direction; residual exact-contract completion is still pending. New proposed
observable consequences (Boolean modal result, draft-state cancellation, no
nested modal, explicit validation, initial ASCII TUI editing) were exposed
in the presentation, not hidden inside implementation. The evaluation expressly
left the ASCII boundary for consolidation and final review, so do not mark
the entire GITHUB021/ratification gate complete or assume approval of any
subsequent change.

## Adversarial probes and outstanding validation

- Fresh independent fields; deliberate aliasing remains ordinary; reject cycles
  and duplicate view identity, without cloning or reparenting prototypes.
- Invalid text and wide/combining text: Screen admission differs from scalar
  size. D286 width cannot locate boundaries. The ASCII edit restriction is a
  proposed temporary TUI restriction, not a common String contract.
- Resize below minimum: no accidental acceptance; allow Escape. Monochrome
  focus markers; do not assume unavailable Shift+Tab or mouse.
- Validation rejection vs Error, cancel vs persistence, callback rebinding,
  handled/unhandled failure, close failure, nested/repeated presentation and
  callback suspension must be tested separately. Borrowed Screen is not closed.
- Independent Actors retain progress; same-Actor polling does not provide Task
  scheduling. Remote disconnect and session isolation remain future web work.
- Large models: future indexed/lazy hierarchical view and virtualization;
  no per-record Actor or mandatory parent/model superclass. No speculative
  editor, docking, observable, clipboard, theme or transport machinery now.
- Future tests: independent instances, public surface, keyboard activation and
  editing, viewport/weighted layout, size limits and resize, validation/cancel,
  no implicit persistence, inert imports, authority, restoration, JVM and
  installed Native PTY parity. Later same-application browser probe. No actual
  tests or benchmarks were executed for this decision.

## Source coverage and evidence limitations

Pinned product files inspected in the evaluation: AGENTS.md,
AGENTS.work/DESIGN.md, REFERENCE.md, INCUBATOR.md, COORDINATION.md,
spec/AGENTS.md and protos/AGENTS.md; spec/io/TERMINAL.md (complete),
spec/io/IO_CORE.md, spec/semantics/OBJECT_MODEL.md, CALLABLES.md, MODULES.md,
VALUES_AND_COLLECTIONS.md, EXECUTION_AND_CONTROL.md, ERRORS.md,
spec/concurrency/ACTORS.md and FUTURES_AND_TASKS.md (targeted sections/excerpts,
not complete whole-document coverage of the large cross-cutting specifications).
Implementation evidence: protos/lib/terminal/screen/module.protos,
internal/Unicode.protos, protos/examples/terminal/screen.protos,
protos/tests/library/terminal/ImportContractTest.protos,
src/test/resources/lib032-terminal/LifecycleFailureTest.protos,
docs/guide/library/regex.md and private Java Unicode segmentation helper
(existence only, not a proposed Java change). Existing regex rejects grapheme
matching; D157 does not settle a public segmentation topology.
Durable records: [D260-B1](../../decisions/language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md),
[PLAT078-A1](../../decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md),
[LIB032 closure](../LIB032/LIB032_D260_INITIAL_SCREEN_IMPLEMENTATION_AND_CLOSURE_2026_12_07.md),
[D286-A1 selected contract at exact revision](https://github.com/guillermomolina/protos-project-docs/blob/43e69da64a32fcad0da4018a271339b548a5b1b6/docs/project/decisions/language/D286_A1_SCREEN_TEXT_WIDTH_SELECTED_2026_12_08.md),
and live D290/INC001/related foundation Issues.

DESIGN.md requires exhaustive whole-document normative reads. The presented
evaluation disclosed that this gate has not been fully met; this record
does not claim it has been met. Complete that review and exact residual
contract before releasing implementation. I199 remains the concrete
TUI layout prerequisite, not all other foundation Issues. No normative
product change, implementation allocation, executable API proof, tests,
benchmarks, native Project verification or portability success is claimed.
