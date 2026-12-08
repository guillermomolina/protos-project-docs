# D285-B1 — Terminal mouse input: comparative evidence and owner selection

Date: 2026-12-08. Issue: [D285 #1392](https://github.com/guillermomolina/protos/issues/1392).
Inspected product baseline: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/tree/4f340f8d22278587e12f03e24e03367f367e692d).
The project owner explicitly stated "Apruebo D285-B1" in the active conversation after presentation of the exact candidate. This records actual owner selection, not a purported owner-authored GitHub comment. No other candidate is selected.

## Governing evidence and invariant review

- [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md), read in full: inert import, explicit acquisition, RootActor custody, single Screen per Process, non-transferable resources, frozen events, logical geometry, pending/present isolation, synchronous bounded nextEvent, ordinary errors and Closable restoration.
- [D260-B1](https://github.com/guillermomolina/protos-project-docs/blob/f2cdd479b4651a753487c0907ae9c124700ef2d5/docs/project/decisions/language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md) and [PLAT078-A1](https://github.com/guillermomolina/protos-project-docs/blob/3777832cee922dbebe0348d6fd02fd9934ecc8e2/docs/project/decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md) govern the published baseline; the latter supersedes earlier host-process exclusivity. [LIB032 closure](../LIB032/LIB032_D260_INITIAL_SCREEN_IMPLEMENTATION_AND_CLOSURE_2026_12_07.md) confirms publication.
- Inspected module.protos, internal/Abi.protos, internal/Resources.protos and terminal guide; the existing independent input pad, keypad, monotonic deadline, bounded poll, locale and cleanup are the integration route. No new event loop or decoder.
- AGENTS.md, DESIGN.md, REFERENCE.md, COORDINATION.md, spec/AGENTS.md and relevant sections/structure of FFI.md, IO_CORE.md, ACTORS.md, ERRORS.md and VALUES_AND_COLLECTIONS.md were consulted; some cross-domain documents were not read exhaustively. Do not mark the exhaustive normative read gate as passed.
- GITHUB021: selected delta adds an optional acquisition argument and one event variant. All prior ownership, authority, geometry, event ordering, timeout, isolation, restoration and error rules remain. No prior owner invariant is intentionally reopened. The earlier packet said seven slots once but enumerated eight and explicitly corrected the count; eight is the selected contract.

## Comparative research

| System and primary source | Model / contribution |
| --- | --- |
| [Python curses](https://docs.python.org/3/library/curses.html) | Explicit masks, getmouse; native bit representation is unnecessary publicly. |
| [Crossterm](https://docs.rs/crossterm/latest/crossterm/event/struct.MouseEvent.html) | Typed press/release/motion/scroll; some terminals cannot identify a released button. |
| [Tcell](https://pkg.go.dev/github.com/gdamore/tcell/v2) | Position, button mask, modifiers; gestures can be interpreted above the input boundary. |
| [Lanterna](https://mabe02.github.io/lanterna/apidocs/3.0/com/googlecode/lanterna/terminal/DefaultTerminalFactory.html) | Configurable capture modes, no need to require all motion. |
| [Notcurses](https://notcurses.com/notcurses_input.3.html) | Explicit mouse enablement, integrated keyboard/mouse input. |
| [Bubble Tea](https://pkg.go.dev/github.com/charmbracelet/bubbletea) | Application messages and optional capture; no application framework needed in Screen. |

[Upstream ncurses manual](https://www.man7.org/linux/man-pages/man3/getmouse.3x.html) documents KEY_MOUSE, screen-relative coordinates, separate native mouse queue, mousemask return and prior mask, mouseinterval(0), and limitations of terminfo detection. getmouse ERR can indicate absent/unmatched input, not necessarily a demonstrable terminal failure. [XTerm control sequences](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html) distinguish 1000 button reporting, 1002 button motion, 1003 all motion, and 1006 encoding. No full motion guarantee or separate parser is selected. Qt/GTK/DOM are higher-layer precedents; no Truffle production changes are proposed, so a Truffle implementation survey is not the appropriate basis for the public library contract. Any genuinely required Java change needs exact equivalent method, annotation and behavior in another Truffle language, preferably GraalPy.

## Candidate comparison

A exposes native masks and MEVENT; B uses optional elementary ordinary events; C synthesizes gestures and comprehensive tracking; D defers mouse support. Scores from the presented packet (1–5):

| Dimension | A | B | C | D | Rationale |
| --- | ---: | ---: | ---: | ---: | --- |
| Correctness | 3 | 5 | 3 | 5 | B preserves invariants; A/C risk native/gesture leakage. |
| Protos alignment | 2 | 5 | 2 | 4 | B is ordinary data and mechanism. |
| Proportionality | 3 | 5 | 1 | 2 | C speculative, D misses current need. |
| Incremental growth | 2 | 5 | 3 | 3 | B extends without replacing Screen. |
| Future options | 2 | 5 | 3 | 4 | A fixes ABI, C fixes gesture choices. |
| Scalability | 4 | 5 | 3 | 5 | No new queues or synchronization in B. |
| Simplicity | 3 | 5 | 1 | 5 | C requires temporal/gesture state. |
| Portability | 1 | 5 | 3 | 5 | A exposes ncurses; B stays backend-neutral. |
| Resources | 5 | 5 | 2 | 5 | B opt-in; C tracks unused state. |
| Failure/operability | 3 | 4 | 2 | 5 | B shares lifecycle, pending proof. |
| Reversibility | 2 | 5 | 2 | 3 | B can add modes; A/C constrain future semantics. |
| Evidence maturity | 4 | 4 | 2 | 5 | B has precedents, actual PTY proof pending. |

Semantic comparison confidence HIGH; native feasibility confidence MEDIUM pending host probes. A rejected for ABI coupling; C overengineering; D misses independent TUI use. Own escape decoder disallowed by scope. Strongest objection to B: continuous dragging cannot yet be guaranteed. Add future opt-in modes and actions without changing Screen ownership or the input channel. No foundational rewrite is anticipated; existing consumers must tolerate an additional discriminant when they opt into mouse. Non-mouse users pay no mouse-specific binding/allocation or reporting cost. Widgets own selection, focus, click recognition and hit-testing. Distributed consumers may transfer events, never Screen. Different hosts may implement the same contract with different backends; initial supported backend remains Linux x86-64 ABI 6.

## Native feasibility and acceptance boundaries

Candidate C declarations: mousemask(mmask_t, mmask_t *), getmouse(MEVENT *), mouseinterval(int). The 32-bit mmask_t / 20-byte MEVENT layout is a hypothesis for the target ABI, not a universal typedef; verify actual headers, size, offsets, alignment, constants and exported symbols. Existing metadata contains jint(jint, void*), jint(void*) and jint(jint); verify actual JVM and Native admission. No new Java or native adapter is authorized. mouseinterval(0) removes click resolution but does not prove bounded reads of fragmented reports, particularly after the escape prefix. Test with complete, fragmented and malformed reports, including zero and positive timeout, interleaved ordinary text/keys, unsupported masks, resize, release without identity, wheel/modifiers, out-of-bounds coordinates, failed acquisition after enabling, normal and failed close, disable/restore output and repeated close. Verify independent input pad reports screen-relative coordinates and never presents pending data. Preserve host signal ownership and existing LIB034 scope. No mouse-specific PTY/build/test run occurred. Report any actual incompatibility with selected semantics rather than introducing a bypass or changing the contract.

Owner selection is recorded; exhaustive cross-domain review, actual ABI and PTY evidence, product normative publication and integration remain pending. No benchmarks, tests or implementation success claimed.
