# D283-B1 — Comparative research and exact owner approval

Date: 2026-12-08. Non-normative snapshot; [D283 #1390](https://github.com/guillermomolina/protos/issues/1390).
PROTOS_REVISION: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).

## Approval and invariant review

In the active conversation the owner explicitly answered "apruebo **D283-B1**" following presentation of the exact B1 repertoire, width conditions, unchanged API, error and clipping behavior, and mandatory native validation before integration. This is agent-recorded conversational provenance, not a purported owner-authored GitHub comment. The owner separately authorized direct publication to this documentation repository.

DECISION_APPROVAL_PROVENANCE=PASS. DECISION_INVARIANT_CONSISTENCY=PASS for the presented exact delta. The only reopened rule is the rejection of the three bounded modern Hangul forms specified in the selected decision. D157 scalar String semantics, D260-B1, PLAT078-A1, initial LIB032 publication, RootActor custody and per-Process exclusivity, explicit authority, exact text, atomic admission, pending/present isolation, clipping, overwrite, input, resize, failure and restoration remain intact. No other repertoire expansion or platform change approved.

## Source evidence

At the product revision above, inspected AGENTS.md, AGENTS.work/DESIGN.md, REFERENCE.md, COORDINATION.md, spec/AGENTS.md, spec/io/TERMINAL.md, the String section of spec/semantics/VALUES_AND_COLLECTIONS.md, and protos/lib/terminal/screen/internal/Unicode.protos, Cells.protos, Abi.protos and relevant Resources.protos sections. Also inspected ProtosUnicodeGraphemeSegmentation.java, UnicodeCellsTest.protos, relevant LogicalCellsTest.protos and dist/terminal_screen_pty.py sections. This was targeted static investigation, not exhaustive inspection of unrelated normative domains.

- Unicode.protos segments default Unicode 17 extended grapheme clusters; its cellWidth admits one base and zero-width nonspacing/enclosing marks under a five-scalar ceiling. Hangul L/V/T segmentation exists, but Jamo tails fail the current admission test.
- Cells.protos stores exact text, scalars and width with a continuation marker; no cell redesign needed.
- Abi.protos passes up to five scalars plus NUL through setcchar and wadd_wchnstr. The native complex-cell storage is finite; simply relaxing admission can silently lose text.
- Resources.protos uses a per-Screen scalar width cache under the rendering locale and explicit present. The existing PTY harness captures bytes but cannot independently establish emulator cell interpretation.
- [D260-B1 selected contract](https://github.com/guillermomolina/protos-project-docs/blob/f2cdd479b4651a753487c0907ae9c124700ef2d5/docs/project/decisions/language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md), [PLAT078-A1](https://github.com/guillermomolina/protos-project-docs/blob/3777832cee922dbebe0348d6fd02fd9934ecc8e2/docs/project/decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md), [LIB032 closure](https://github.com/guillermomolina/protos/pull/1385) are prior evidence, not D283 validation.

## Comparative precedents

- [Unicode 17](https://unicode.org/versions/Unicode17.0.0/), [UAX 29](https://www.unicode.org/reports/tr29/tr29-47.html), [UAX 11](https://www.unicode.org/reports/tr11/tr11-44.html), [UTS 51](https://www.unicode.org/reports/tr51/tr51-29.html): segmentation, width and emoji presentation are distinct; East Asian Width is not a universal terminal-width oracle.
- [ncurses setcchar manual](https://man7.org/linux/man-pages/man3/getcchar.3x.html) and [implementation](https://android.googlesource.com/platform/external/ncurses/%2B/34428ddf7f4f6a0af2285038ea1c9d9fcb108de9/ncurses/widechar/lib_cchar.c): bounded complex-cell representation; additional spacing characters stop copying and excess nonspacing characters can be ignored. Source evidence, not proof of installed backend behavior.
- [glibc width change, BZ 31370](https://sourceware.org/pipermail/glibc-cvs/2024q2/085281.html): medial and final Jamo assigned zero width, enabling total width two for composed syllables. Actual locale/library versions must be verified.
- Python [wcwidth](https://wcwidth.readthedocs.io/) and [Blessed](https://blessed.readthedocs.io/): sequence measurement and terminal-specific correction are useful for layout but do not change curses storage.
- Go [Tcell](https://github.com/gdamore/tcell) and Rust [Ratatui](https://ratatui.rs/): cell buffers with grapheme/symbol representations, useful future references; existing Protos logical cells already separate storage from presentation.
- [Notcurses](https://github.com/dankamongmen/notcurses) and [Termbox2](https://github.com/termbox/termbox2): richer grapheme storage alternatives would require renewed platform/authority/lifecycle feasibility; PLAT078 previously compared termbox2.
- [Kitty text sizing protocol](https://sw.kovidgoyal.net/kitty/text-sizing-protocol/): explicit column allocation can address emulator mismatch but is not universal; no protocol-specific renderer selected.

## Candidate comparison

Scores (1–5) as presented to the owner. These are qualitative estimates; totals are corrected to match the row arithmetic. Confidence high in architectural constraints, medium for B1 native feasibility, low for unvalidated replacement backend.

| Criterion | A unchanged | B1 bounded Hangul | C general zero-width tails | D replacement backend | E hybrid renderer |
| --- | ---: | ---: | ---: | ---: | ---: |
| Correctness | 5 | 5 | 2 | 4 | 1 |
| Protos alignment | 4 | 5 | 4 | 3 | 1 |
| Present proportionality | 5 | 5 | 4 | 2 | 1 |
| Incremental growth | 3 | 5 | 4 | 4 | 2 |
| Future options | 4 | 5 | 4 | 4 | 2 |
| Scalability | 5 | 5 | 5 | 4 | 3 |
| Simplicity | 5 | 4 | 4 | 3 | 1 |
| Portability | 3 | 3 | 2 | 3 | 2 |
| Resource cost | 5 | 5 | 5 | 3 | 2 |
| Failure/operability | 5 | 5 | 2 | 3 | 2 |
| Reversibility | 5 | 5 | 4 | 2 | 2 |
| Evidence maturity | 5 | 4 | 4 | 1 | 2 |
| Total | 54 | 56 | 44 | 36 | 21 |

A is a valid deferral but excludes potentially representable text. B1 expands only one bounded repertoire with no Core or backend changes and preserves the option of later expansion. C is disqualified by width-changing selectors and other zero-width tails that may change presentation. D has disproportionate dependency, signal/restoration, distribution and integration cost for current needs. E splits physical-screen authority and is incompatible with the selected architecture. B1's strongest objection is that it does not solve complex emoji or Indic rendering, and native/emulator compatibility remains to be demonstrated. Deferring a more powerful backend preserves the current API and exact logical scalar storage; a future greater-than-two-column model would require separate approval. No current benefit justifies prebuilding it.

## Falsification and acceptance

399 modern L+V and 10,773 L+V+T combinations, plus LV+T cases, range boundaries, nonmodern/filler/extra-mark exclusions, mismatched native widths, exact scalar preservation, complete validation even beyond clipping, overlap and right-edge/bottom-right behavior. Preserve all prior admitted inputs and lifecycle/error/input/resize tests. Test real JVM and installed Native Image PTYs, exact UTF-8 output and representative real emulator cursor/column behavior (xterm and a modern emulator such as Kitty); PTY byte success alone is insufficient. If native storage truncates or representative emulator width contradicts the contract, stop and return the evidence to the owner before integration. A possible keycap sequence U+0031 U+20E3 is a separate unconfirmed width-consistency concern, not an authorized rejection or a confirmed BUG.

No product edits, builds, tests, new native probes, or benchmark reruns were performed during decision research. Historical LIB032 evidence is not D283 acceptance. D286 and LIB034 remain independent; INC001 is not ratified by this decision. Full product acceptance remains pending.
