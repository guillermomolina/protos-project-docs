# PLAT078-A1 — Native feasibility, comparative decision and owner approval

Date: 2026-12-07. [Decision record](../../decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md). [PLAT078 #1155](https://github.com/guillermomolina/protos/issues/1155), [D260 #1154](https://github.com/guillermomolina/protos/issues/1154), [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152).

Product source baseline: [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3). Inspected AGENTS.md, AGENTS.work/DESIGN.md, AGENTS.work/REFERENCE.md, spec/AGENTS.md, protos/AGENTS.md, spec/semantics/FFI.md, protos/lib/ffi/module.protos, protos/lib/sqlite/abi.protos, providers/ffm/src/main/java/com/guillermomolina/protos/ffm/FfmBinding.java, src/main/java/com/guillermomolina/protos/execution/facilities/ProtosUnicodeGraphemeSegmentation.java; D260-B1 and D261/I174 records. The private Unicode segmentation helper is not a public grapheme API. The entire normative dependency closure was not independently reread for this bounded publication.

## Maintainer-executed native probes

All results below are transcribed from the owner-supplied terminal outputs in the active conversation, not independently rerun. Disposable PTYs and native/ctypes probes, no product modifications. C ncurses probe could not compile because ncurses.h was absent; the runtime shared object was present and the subsequent ctypes probe succeeded. Termbox source fixed at [3a955d360f13f53a6c549d3a3ca3109fc9e8ae7f](https://github.com/termbox/termbox2/blob/3a955d360f13f53a6c549d3a3ca3109fc9e8ae7f/termbox2.h), compiled with TB_OPT_EGC and 16-bit attributes.

| Evidence | ncursesw | termbox2 |
| --- | --- | --- |
| Dynamic/native availability | libncursesw.so.6, 6.4.20240127, all 16 probed symbols present | disposable shared build successful, libc dependency |
| No controlling TTY | /dev/tty fopen rejected, signal preserved; not a newterm failure test | tb_init=-4, active handler lost |
| Combining e + U+0301 / wide U+754C | width-compatible output bytes observed | widths 1,0,2 and output bytes observed |
| Last cell | append ERR but readback X; wins_nwstr returned 0 and readback X | native set returned 0 |
| Resize 40x12 -> 50x16 | KEY_RESIZE (256,410); manual resizeterm=0, size 50x16 | initial -14 EINTR, bounded retry delivered event type 2, 50x16 |
| Normal terminal attributes | restored | restored |
| Signal dispositions | SIG_IGN replaced; actual active Python handler preserved during session and after close in separate probes | actual prior handler lost on both failed and successful acquisition |
| Present boundary | same window input emitted pending marker; independent input pad did not, explicit refresh did | no corresponding marker test |

Termbox event size 24, alignment 4, offsets 0,1,2,4,8,12,16,20. Upstream source inspection shows unconditional SIGWINCH reset to SIG_DFL in deinit and ignored restoration return values. This is stronger adverse evidence than normal termios restoration success. The initial resize failure was a probe omission, not a backend defect.

The third probe stopped at a harness buffering timeout (select plus buffered readline); its early observations remain valid, but no final cleanup or presentation claim is made from that run. The corrected probe supplied the following output:

```text
INITIAL_PRESENT= 0
PENDING_WRITE= 0
PAD_INPUT_POLL= -1
BEFORE_PRESENT
PENDING_LEAK_BEFORE_PRESENT= False
EXPLICIT_PRESENT= 0
AFTER_PRESENT
PENDING_VISIBLE_AFTER_PRESENT= True
PHYSICAL_SIZE= 50 16
MANUAL_RESIZE= 0
WINDOW_SIZE= 50 16
ENDWIN= 0
CLOSED_SIGNAL_HANDLER_PRESERVED= True
RETURN_CODE= 0
TERMINAL_RESTORED= True
PLAT078_FINAL_ISOLATION_PROBE_FINISHED
```

The previous focal probe additionally reported NO_STDSCR_ACCESS=PASS, ACTIVE_SIGNAL_HANDLER_PRESERVED=True, BOTTOM_RIGHT_INSERT=0 and BOTTOM_RIGHT_VALUE='X'. These are isolated native observations, not end-to-end LIB032 tests. Unicode byte presence does not prove complete terminal-cell correctness. The input pad no-publication observation covers one nonblocking poll, not all input paths. Manual resize used Python ioctl; no direct FFM variadic admission is inferred.

## ABI evidence

At the pinned product revision FfmBinding.NATIVE_SHAPES admits I(P,P) for wget_wch, I() for endwin and V(P) for delscreen; newterm P(P,P,P), wmove I(P,I,I), wtimeout V(P,I) and tb_set_cell_ex I(I,I,P,L,S,S) are not registered. This is a partial inventory, not the complete required integration catalog. R2 typed pointers are library-neutral within the authorized RootActor session, allowing compatible libc and ncurses pointer declarations. R2 is Linux x86-64 LP64 initially, and registration is demand-driven. Direct FFM feasibility is not yet demonstrated by actual product execution.

## GITHUB010 comparative review

A1 direct ncurses; A2 ncurses with C adapter; B termbox2 with unresolved restoration issues; C terminfo plus Protos renderer. Scores are qualitative estimates (1–5), not measurements or mathematical authority. Confidence in demonstrated isolated native behavior is high; integration predictions are medium, and new renderer estimates low. Reasons per criterion:

| Criterion | A1 | A2 | B | C |
| --- | --- | --- | --- | --- |
| Correctness | 4 separate pad/explicit present demonstrated | 4 could normalize ABI but unproven | 3 signal/restore defects | 2 new correctness burden |
| Protos alignment | 5 generic FFM, ordinary library | 4 thin adapter possible | 4 generic FFM but repairs needed | 5 Protos source-first |
| Present proportionality | 5 system library | 3 own build/distribution | 4 small library but optional build | 2 unnecessary renderer |
| Incremental growth | 5 existing screen machinery | 4 adapter maintenance | 4 small event API | 4 flexible but costly |
| Future resilience | 4 private backend | 4 private adapter | 4 replaceable | 4 flexible |
| Scalability | 4 RootActor custody | 4 same custody | 3 singleton global state | 3 new buffer/event machinery |
| Simplicity | 5 direct mechanism | 3 extra ABI layer | 4 simple functions | 2 many terminal rules |
| Portability | 4 established curses family | 3 adapter build per ABI | 3 native targets/packaging | 3 terminfo and OS variation |
| Resource cost | 5 existing differential renderer | 5 small adapter overhead assumed | 5 native differential renderer | 3 unmeasured guest renderer |
| Failure/operability | 4 normal close and active handler observed | 4 potential error normalization | 2 lost handlers and ignored errors | 2 new restoration logic |
| Deferral/reversibility | 5 private replaceable backend | 4 extra packaging to unwind | 4 replaceable | 3 larger implementation investment |
| Evidence/risk | 4 native probes pass with gaps | 3 adapter not necessary yet | 3 native proof with defects | 1 no proof |

A2 is not justified by demonstrated requirements; use it only after a concrete, separately assessed impossibility of direct access, not as selected fallback. B has simpler event structs and optional extended graphemes but loses native signal dispositions and does not reliably surface restoration failures; repairing or maintaining a fork is not proportional. C duplicates mature renderers. S-Lang is another native screen family with global state; notcurses offers more than initial B1 requires; PDCurses is a future Windows precedent rather than proof of Linux ABI; deferral would leave the initial TUI capability unavailable. None merits preimplementing a second backend. Strongest objection to A1: process-global ncurses state and signal behavior combined with Unicode width/timeout/FFM admission risks; resolve concrete integration gaps rather than promising unsupported guarantees.

Prior-art survey discussed CPython curses, GraalPy native extension mechanisms (no claim of curses parity), TruffleRuby FFI, Espresso JNI, GraalJS host interop, Sulong native interop, Ratatui backend separation and tcell screen abstraction. These are architectural precedents, not a complete independently pinned comparative source audit for every runtime. SimpleLanguage/Pkl do not supply a comparable native terminal integration in the evidence available. Linux is the demonstrated target; BSD/macOS curses and Windows PDCurses/console have distinct ABI, TTY and signal contracts and are not claimed supported. No new Truffle compilation/Bytecode DSL machinery is selected. Synchronous RootActor calls occupy its segment, with no implicit suspension; unused terminal capability remains lazy. Host coordinates independent Contexts. Full cross-platform and VM validation is not part of this bounded native selection.

## GITHUB021 invariant and delta review

- Protos-first, no terminal-specific Java, no alternative FFM provider: preserved.
- ncursesw first candidate and termbox2 comparison with real ABI/Unicode/lifecycle evidence before selection: preserved within the bounded probe scope. Complete product conformance remains open.
- Explicit controlling TTY and host native authorization: preserved; no TextWriter fallback.
- B1 logical cells, explicit present and synchronous bounded events: preserved as requirements, not yet fully verified.
- D261 RootActor-only direct native authority: preserved. The B1 OS-process exclusivity and general Actor-local acquisition rule are explicitly amended to one active Screen per Protos Process, RootActor-only, host coordination across independent Contexts; no global Java registry or extra concurrency infrastructure. Owner said “lo de la exclusividad acuerdate delrootactor, no empieces con sobreingenieria ni overkill” and subsequently “apruebo PLAT078-A1” after the table exposing this exact delta. Normative publication remains D260 work.
- No new widget system, background callback loop, additional sessions or alternate renderer: preserved.
- Signal/cleanup behavior: tested only in specified native scenarios; never claim all signal dispositions or fatal termination restoration.

Owner selected A1 on 2026-12-07 and explicitly authorized this bounded docs publication. The selected architecture and exact exclusivity delta are recorded here. No product commit, build, JVM/Native Image acceptance, benchmark, or release was performed.

```text
NATIVE_PTY_FEASIBILITY=OWNER_REPORTED_PASS_FOR_BOUNDED_SCENARIOS
NCURSESW_DIRECT_BACKEND=OWNER_SELECTED
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS_FOR_PRESENTED_DELTA
D260_NORMATIVE_PUBLICATION=PENDING
LIB032_IMPLEMENTATION=PENDING
JVM_FFM_INTEGRATION=NOT_RUN
NATIVE_IMAGE_INTEGRATION=NOT_RUN
FULL_UNICODE_SIGNAL_TIMEOUT_CONFORMANCE=NOT_RUN
PERFORMANCE=NOT_MEASURED
```
