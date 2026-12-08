# D284-B1 — Comparative research, native feasibility and owner approval

Date: 2026-12-08. Non-normative evidence. [D284 #1391](https://github.com/guillermomolina/protos/issues/1391).

## Approval and source identity

The owner explicitly stated in the active conversation: “Apruebo D284-B1.” This records conversational approval, not a purported owner-authored GitHub comment. The selected candidate is the complete B1 contract, including limited-color degradation, not merely the signature. Product baseline: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).

Inspected at the baseline: AGENTS.md; AGENTS.work/DESIGN.md, REFERENCE.md and COORDINATION.md; spec/AGENTS.md (long governance documents inspected in relevant segments); complete spec/io/TERMINAL.md; protos/lib/terminal/screen/module.protos; internal/Cells.protos, Abi.protos and relevant Resources.protos sections; protos/lib/text/style/module.protos; src/test/resources/lib032-terminal/LogicalCellsTest.protos; governing D190/D191/LIB020, D260/PLAT078/LIB032 records and LIB034 scope. The native adapter already binds setcchar with u32 attributes and i16 pair and init_pair with three i16 arguments; the pending leading cell already stores foreground. No new FFM shape is anticipated.

## GITHUB010 comparison

- [ncurses color pairs](https://invisible-island.net/ncurses/man/curs_color.3x.html): stable pair IDs, explicit default color extension; redefining a pair can affect existing cells.
- [Go tcell](https://pkg.go.dev/github.com/gdamore/tcell/v2#Style): reusable value with independent foreground, background and reverse.
- [Rust Crossterm](https://docs.rs/crossterm/latest/crossterm/style/struct.ContentStyle.html): style value with colors and attributes.
- [Java Lanterna](https://mabe02.github.io/lanterna/apidocs/3.0/com/googlecode/lanterna/graphics/TextGraphics.html): mutable drawing context and per-operation overrides.
- [Python prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/en/stable/pages/advanced_topics/styling.html): style rules and semantic classes with foreground/background/reverse.

Alternatives: A status quo; B independent optional arguments; C new reusable ScreenStyle; D expand LIB020 Style; E mutable Screen style context. Scores (1–5, judgment rather than benchmark):

| Criterion | A | B | C | D | E | Rationale |
|---|---:|---:|---:|---:|---:|---|
| Correctness | 2 | 5 | 5 | 2 | 3 | B/C complete style, A insufficient, D conflicts with existing scope, E implicit history |
| Protos alignment | 3 | 5 | 4 | 3 | 3 | ordinary existing call mechanism versus added abstractions |
| Present proportionality | 2 | 5 | 3 | 2 | 4 | B adds exactly requested properties |
| Incremental growth | 2 | 5 | 5 | 4 | 3 | B/C extend without changing cell model |
| Future resilience | 3 | 4 | 5 | 4 | 3 | C convenient for many future attributes |
| Scalability | 2 | 5 | 5 | 4 | 3 | independent per-cell style avoids shared state |
| Simplicity | 5 | 5 | 3 | 2 | 3 | B retains one writing operation |
| Portability | 5 | 5 | 5 | 4 | 4 | B/C backend neutral |
| Resource cost | 5 | 5 | 4 | 3 | 4 | B needs no public style allocation; actual cost unmeasured |
| Failure/operability | 4 | 5 | 4 | 3 | 2 | B avoids state restoration between draws |
| Reversibility | 3 | 5 | 4 | 2 | 3 | B permits future additive style API |
| Evidence maturity | 5 | 5 | 4 | 3 | 4 | existing ABI and native round trips |
| Total | 41 | 59 | 51 | 36 | 39 | scores are not approval or measured performance |

High confidence in API scope and basic native feasibility; medium for actual JVM/Native integration and resource cost. A does not solve selection/backgrounds; D would reopen opaque Style and ANSI rendering decisions; E causes component interference; C is strongest competitor but public constructors, recognition, identity/hash, precedence and composition would be premature. B's strongest drawback is parameter growth if many more attributes are later needed. An additive reusable value or convenience operation can later coexist with B, with no rewrite of cell storage, FFM, ownership or lifecycle. No theme engine or widget prerequisites. No incremental cost for applications not importing Screen; at most 72 additional native pair initializations for a color Screen. No unbounded pair growth, per-frame eviction, or global state.

## Native feasibility reproduction

A follow-up experiment in the agent's isolated Linux x86-64 environment, system libncursesw.so.6 (Debian libncursesw6 6.5+20250216-2), Python ctypes, locale C.UTF-8, used fresh PTYs and separate FILE streams for each TERM. This is native-library evidence, not execution of the Protos runtime or a product acceptance test.

Procedure: open a PTY; save termios; fdopen duplicate slave descriptors; newterm; on color profiles start_color and use_default_colors; initialize pairs 1–8 as (0..7,-1), 9–16 as (-1,0..7), 17–80 as the Cartesian product (0..7,0..7); retain pair 0. For every admitted pair and attributes 0 and 0x40000, call setcchar on a 28-byte buffer with each of A, ASCII space, U+4E2D and e+U+0301; getcchar must return matching text, pair and reverse bit. endwin, delscreen, fclose streams and compare slave termios. A_REVERSE=0x40000 for this ABI. Each profile was run in a separate Python process.

| TERM | Additional pairs admitted | Round trips | Restored termios |
|---|---:|---:|---|
| xterm-256color | 80/80 | 648/648 | yes |
| xterm | 80/80 | 648/648 | yes |
| linux | 80/80 | 648/648 | yes |
| ansi | 80/80 | 648/648 | yes |
| vt100 | monochrome, pair 0 | 8/8 | yes |
| Total | | 2600/2600 | 5/5 |

The default-color extension allows additional pairs even on profiles with smaller advertised pair limits; do not assume all installations admit 80. The approved bounded degradation policy handles rejection. The probe verifies native cell representation, not physical emulator fidelity, failure injection, real Protos FFM admission or Native Image behavior. No Protos tests, builds or benchmarks were run.

## GITHUB021 invariant/delta check

D190/D191 foreground-only opaque Style and pure ANSI rendering remain unchanged. D260-B1 and PLAT078-A1 RootActor custody, single active Screen per Protos Process, non-transferability, explicit controlling-terminal acquisition, authorized system ncursesw via existing generic FFM, separate rendering and input, pending/present isolation, Unicode admission and width, clipping and full wide-cell footprint replacement, resize discard, Error categories, deterministic close and terminal retirement all survive. Exact intentional deltas: optional background and reverse, independent per-grapheme style, styled spaces, default empty cells, stable color pair allocation and approved limited-color rendition. No earlier invariant reopened. LIB034 physical resize and D283/D285/D286/D290 remain independent.

```text
OWNER_APPROVAL=EXACT_D284_B1
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
NATIVE_CELL_ROUNDTRIP=2600/2600
NATIVE_TERMIOS_RESTORATION=5/5
PROTOS_INTEGRATION_VALIDATION=NOT_RUN
PRODUCT_NORMATIVE_PUBLICATION=PENDING
```
