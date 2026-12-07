# INC001 — Widget model exploration and clipboard intake (2026-12-07)

## Status and provenance

This is a non-normative snapshot of the owner's incubation discussion on
2026-12-07, retained at the owner's explicit request. It is not a selected
architecture, API, implementation authorization, backend choice, schedule,
or GITHUB010 decision packet. The live owner is
[INC001 #994](https://github.com/guillermomolina/protos/issues/994).

Product baseline inspected: [Protos main ed35345de97e308a085029d3834eec6c3c82e524](https://github.com/guillermomolina/protos/commit/ed35345de97e308a085029d3834eec6c3c82e524),
including [TERMINAL.md](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/spec/io/TERMINAL.md).
The initial Screen library is integrated under LIB032. The following
observations are coordination and exploration, not product validation.

## Owner direction and exploration constraints

- Keep simple applications genuinely simple and lightweight: a program that
  only displays a dialog must not require a large application framework,
  explicit controller, custom event loop, or unused widget/backend machinery.
  Preserve a path to complex applications with trees, multiple open documents,
  multiple views and advanced composition. Pay for what is used.
- Explore common semantic widgets with a bounded hybrid presentation model.
  The owner agreed with this direction in the discussion, not with an exact
  contract. Native controls or backend-specific presentations remain possible.
- Include terminal, browser, native desktop and web-based desktop applications
  (in the spirit of Atom). A desktop WebView can potentially reuse the browser
  presentation without requiring a distinct renderer. No shell, toolkit,
  runtime, transport or platform support is selected.
- Avoid exposing CSS as a required application-level programming model.
  HTML, CSS and JavaScript may remain private implementation details of a
  web backend. Prefer explicit semantic layout, appearance and theme properties.
- Treat copy and paste as an essential application capability. Explore
  reusable cut/copy/paste/select-all/delete and undo/redo actions dispatched
  to an appropriate focused target. Separate these commands from actual
  host/client clipboard authority. Drag and drop is a possible later
  extension, not current work.

## Candidate ideas (not selected)

Use ordinary Protos objects, delegation, closures and modules. Investigate
hybrid declarative construction and imperative updates of widget trees,
simple automatic layout and backend-specific intrinsic sizing, explicit
actions and focus, optional property bindings implemented in libraries,
and adaptive presentation. Do not introduce reactive Core slots, a second
language, a CSS clone, a mandatory application architecture, a global bus,
or new Java UI infrastructure merely to support widgets.

Explore minimal Label, Button, TextBox, CheckBox and Dialog facilities,
with Row, Column, Grid, flexible space and a small set of structural
containers. Larger applications may eventually need trees, tables, tabs,
split panes, menus, toolbars, status bars, scrolling, navigation, document
views and optional docking. These are use-case probes, not a feature
commitment. Prefer composition and demand-driven data models: a document
can have multiple views with independent selection/cursor/scroll state,
and a tree can obtain children on demand. Do not force identical appearance,
measurements or navigation on different backends.

Use a tiny confirmation/dialog, a configuration form, a dual-pane file
manager and a multidocument editor with project tree as progressively more
demanding conceptual probes. A small TUI experiment followed by a materially
different web presentation is a possible exploration order, not an approved
implementation plan or dependency.

## Reference points

- [Turbo Vision TView](https://github.com/guillermomolina/tvision/blob/master/include/tv/view.h),
  [TGroup](https://github.com/guillermomolina/tvision/blob/master/include/tv/group.h)
  and [group event dispatch](https://github.com/guillermomolina/tvision/blob/master/classes/tgroup.cc)
  were inspected in the discussion for view composition, focus, layout
  bounds and event dispatch. These are source references, not adopted code.
- [libYUI](https://github.com/libyui/libyui), Qt Quick/QML, KDE Kirigami,
  and web desktop shells such as Electron/Tauri are comparative leads for
  semantic widgets, declarative composition, property bindings, actions,
  adaptive pages and presentation independence. This note does not claim
  exhaustive comparative research, provider feasibility or benchmark results.
- [RHIDE](https://github.com/guillermomolina/rhide) is a complex-use-case
  reference, not a mandatory initial deliverable.

## Independently tracked foundation questions

| Work | Scope |
| --- | --- |
| [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152) | Initial Screen, integrated |
| [LIB034 #1389](https://github.com/guillermomolina/protos/issues/1389) | Physical terminal resize observation |
| [D283 #1390](https://github.com/guillermomolina/protos/issues/1390) | Extended Unicode grapheme support; basic two-column cells are already specified |
| [D284 #1391](https://github.com/guillermomolina/protos/issues/1391) | Background colors and reverse video |
| [D285 #1392](https://github.com/guillermomolina/protos/issues/1392) | Mouse events |
| [D286 #1393](https://github.com/guillermomolina/protos/issues/1393) | Public terminal visual-width measurement |
| [D287 #1395](https://github.com/guillermomolina/protos/issues/1395) | Explicit clipboard authority and initial plain-text exchange |

Clipboard is useful independently of any widget toolkit. D287 investigates
a minimal explicit authority boundary, distinctions between host desktop,
terminal client and browser-session clipboard, backend support, read/write
permissions, Unicode, errors and lifecycle. Future representations such as
files, images and application-specific data remain deferred; no MIME
contract, API spelling, provider, or implicit permission is selected.
D287 is an unresolved design intake, not a library implementation issue.

These are cross-references, not native parent/sub-issue or blocking edges.
Do not reopen completed Screen or FFM decisions. No issue priority,
assignee, or implementation schedule is established by this note.

## Next exploration

Continue the lightweight INC001 discussion on composition and layout,
then action/focus routing, state/bindings, data models and presentation
boundaries. Promote only bounded substantive questions through separate
D/PLAT work and exact owner approval, and authorize implementation
separately. No product files, tests, builds or benchmarks were changed or
executed in this checkpoint.
