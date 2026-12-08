# D286-A1 — Comparative research and exact owner approval evidence

Date: 2026-12-08. Historical evidence, not normative specification.

## Approval and source baseline

- [D286 #1393](https://github.com/guillermomolina/protos/issues/1393), [exact selected contract](../../decisions/language/D286_A1_SCREEN_TEXT_WIDTH_SELECTED_2026_12_08.md).
- Owner response in the active conversation: “Apruebo D286-A1”, to the exact Screen-bound textWidth contract and expressly stated deferrals. Separate bounded authorization to commit/push this documentation repository was also given. No owner-authored GitHub comment is asserted.
- PROTOS_REVISION: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d). Main was identified during the investigation; source paths below pin that baseline. This is design/source evidence, not product acceptance.
- [LIB032 published closure evidence](../LIB032/LIB032_D260_INITIAL_SCREEN_IMPLEMENTATION_AND_CLOSURE_2026_12_07.md), [D260-B1](../../decisions/language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md), [PLAT078-A1](../../decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md). Initial Screen is integrated; prior validation is historical, not rerun.

## Repository audit

- [AGENTS.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/AGENTS.md): human executor, explicit owner authority, no unapproved semantic changes, existing infrastructure.
- [DESIGN.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/AGENTS.work/DESIGN.md): exact approval, 12 criteria, comparison, falsification and incremental-design gates.
- [REFERENCE.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/AGENTS.work/REFERENCE.md): small universe, pay/grow as needed, ordinary objects, explicit platform boundary.
- [COORDINATION.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/AGENTS.work/COORDINATION.md): durable publication, live Issue verification and closure gates.
- [spec/AGENTS.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/AGENTS.md): normative authority and adversarial research.
- [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md), whole document: exact public API, logical cell placement, full validation, Unicode 17, clipping, render failure, explicit publication and lifecycle.
- [VALUES_AND_COLLECTIONS.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/semantics/VALUES_AND_COLLECTIONS.md): exact Integer and scalar String sections. [IO_CORE.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/IO_CORE.md) §8: close cutover. [ACTORS.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/concurrency/ACTORS.md) §§24J,24L: synchronous calls and non-transferable resources. [ERRORS.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/semantics/ERRORS.md): taxonomy and cleanup. [FFI.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/semantics/FFI.md): RootActor native authority.
- [module.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/protos/lib/terminal/screen/module.protos): inert import and active Screen ownership. [Unicode.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/protos/lib/terminal/screen/internal/Unicode.protos): scalar conversion, segmentation, property and cell admission, frozen cluster records. [Resources.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/protos/lib/terminal/screen/internal/Resources.protos): per-Screen width cache, owned locale, requireOpen/requireDrawable, put classification and failure handling. [Cells.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/protos/lib/terminal/screen/internal/Cells.protos): clip whole clusters and clear wide footprints. [Abi.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/protos/lib/terminal/screen/internal/Abi.protos): existing wcwidth and locale bindings; no new native mechanism required by the proposal.
- [UnicodeCellsTest.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/src/test/resources/lib032-terminal/UnicodeCellsTest.protos), [LifecycleFailureTest.protos](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/src/test/resources/lib032-terminal/LifecycleFailureTest.protos), [guide](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/docs/guide/library/terminal.md): existing representation and failure regression examples. Reuse existing doubles and PTY harness for future conformance.

The terminal domain owner was read in full; large cross-cutting specifications and some instruction/source files were inspected by relevant ranges or excerpts, not exhaustively audited end-to-end. This limitation was disclosed at approval. No current whole-repository conformance or executed test is asserted.

## Primary-source comparative evidence

Sources verified/reconciled at publication on 2026-12-08 (Unicode references pinned to the approved version):

| System / family | Evidence and consequence |
| --- | --- |
| [Unicode 17 UAX #29](https://www.unicode.org/reports/tr29/tr29-47.html), [UAX #11](https://www.unicode.org/reports/tr11/tr11-44.html) | Boundaries and East Asian width are distinct; modern terminal tailoring is necessary. Neither alone establishes Screen representability. |
| POSIX/libc, [wcwidth](https://man7.org/linux/man-pages/man3/wcwidth.3.html), [wcswidth](https://man7.org/linux/man-pages/man3/wcswidth.3.html) | Locale-sensitive columns and negative status for unprintable input; these APIs alone cannot validate all Protos grapheme restrictions. The Open Group primary pages were inaccessible during verification; Linux man-pages document the POSIX libc interface instead. |
| [ncurses setcchar/getcchar](https://invisible-island.net/ncurses/man/curs_getcchar.3x.html) | One spacing character and bounded nonspacing members; extra marks may be ignored. Protos must retain strict prevalidation and must not measure by drawing. |
| [Python wcwidth API](https://wcwidth.readthedocs.io/en/stable/api.html) | Independent grapheme-aware width and terminal correction variants: useful headless policy, but separate from actual Screen admission. |
| [Rust unicode-width](https://docs.rs/unicode-width/latest/unicode_width/trait.UnicodeWidthStr.html) | Explicit normal/CJK choices for ambiguous widths, without Screen authority; valuable pure-library comparator. |
| [Go uniseg](https://pkg.go.dev/github.com/rivo/uniseg) | Width and grapheme iteration can compose; useful when editors need boundary data. |
| [Ratatui Line](https://docs.rs/ratatui/latest/ratatui/text/struct.Line.html), [Span](https://docs.rs/ratatui/latest/ratatui/text/struct.Span.html) | Text-domain widths and styled grapheme iteration support layout; no need to make terminal width a Core String metric. |
| [Notcurses cells](https://notcurses.com/notcurses_cell.3.html) | Cell and string width operations within terminal-domain API; distinct from physical emulator guarantees. |

Seven systems across host-dependent measurement, independent library policies and terminal-integrated text/cell APIs, plus Unicode standards. Qt/GTK pixel/family font metrics are outside the comparable cell-width domain. No production Java/Truffle change is proposed, so method-level cross-Truffle comparison is not triggered; do not infer authorization for such changes.

## GITHUB010 candidate comparison

A: one Screen-bound exact Integer operation. B: independent pure terminal-width library with explicit policy. C: hybrid public library and Screen operations. D: Screen measurement returning total plus cluster/boundary records. E: keep measurement private / defer. Scores 1–5, higher is better; qualitative judgments, not benchmarks. HIGH confidence for correctness, contract and scope; MEDIUM for workload scaling and resource costs; no runtime experiments were performed.

| Criterion | A | B | C | D | E | Justification (A/B/C/D/E respectively) |
| --- | ---: | ---: | ---: | ---: | ---: | --- |
| Correctness/invariants | 5 | 2 | 5 | 5 | 2 | Shared admission / independent divergence / shared policy possible / exact structured data / callers duplicate. |
| Protos alignment | 5 | 4 | 4 | 4 | 2 | One ordinary message / ordinary module / extra policy abstraction / ordinary records / hidden consumer duplication. |
| Present proportionality | 5 | 3 | 2 | 3 | 3 | Required operation only / extra headless policy / two surfaces / premature boundary structure / no direct cost but consumer work. |
| Incremental growth | 5 | 4 | 4 | 5 | 2 | Additive extensions / can add adapters / can grow policy / can grow editor model / duplicated consumer code. |
| Future options | 4 | 4 | 5 | 5 | 3 | Detached API possible / backend linkage later / both now / boundaries exposed / future catch-up. |
| Scalability | 4 | 5 | 4 | 4 | 3 | RootActor scope / independent workers / multiple scopes / more data / per-consumer repetition. |
| Conceptual simplicity | 5 | 4 | 2 | 3 | 3 | One Integer / policy choice / policy relation / result schema / hidden complexity. |
| Portability | 4 | 5 | 4 | 4 | 3 | Backend boundary / no host / two contracts / backend boundary / inconsistent callers. |
| Runtime/resource cost | 4 | 4 | 3 | 3 | 5 | Reuse caches / independent data / multiple facilities / records / no new library cost. |
| Failure/operability | 5 | 3 | 3 | 4 | 2 | Same domain and lifecycle / mismatch / multiple failure models / exact but more validation / no shared contract. |
| Deferral/reversibility | 5 | 4 | 3 | 4 | 4 | Additive later / adapter later / public policy commitments / schema commitments / still add API after duplication. |
| Evidence/risk | 5 | 4 | 4 | 4 | 5 | Existing code path / mature prior art / policy integration unproven / existing records but public schema / no direct implementation. |
| Total | 56 | 46 | 43 | 48 | 37 | Arithmetic correction: the original presentation also displayed 36 for E in a graphic; row sum is 37. |

A selected by owner; not simply by totals. B cannot promise equivalence to actual backend admission using Unicode policy alone. C is overengineering for the present widget probes; no independent headless consumer justifies two public surfaces. D has legitimate editor use, but currently imposes boundary schema and allocation commitments; ordinary prefix measurement is possible at valid grapheme boundaries, with a separate segmentation facility needed for correct full-Unicode editing. E is underengineering because layouts would duplicate width/admission rules or probe by drawing.

## Falsification, future stress and proportionality

- Empty String 0; ASCII 1 per admitted graphic; wide 2, base+combining one when admitted, ambiguous width from the same Screen. Reject standalone mark, controls, unsupported sequences and invalid suffix beyond available geometry. No normalization. A base plus a mark can be valid together even when the mark is invalid alone: arbitrary substring additivity is false.
- Measure full text beyond terminal size; resize does not change policy; first wide cluster that cannot fit is not placed, so total width does not determine the fitting prefix. Existing wide-cell overwrite can clear additional cells; logical width is not net change. No physical emulator equivalence promised.
- Close cutover before validation, broken render state before validation, preserve primary error and uncertain locale custody; no new failure category, implicit presentation, event consumption, resizing, cursor movement, or authority. Measurement error does not itself mark presentation failed.
- Large tables can retain ordinary Integer results locally. Large editors may require incremental segmentation/measurement; do not impose its cost on labels. Current classification materializes records; later allocation optimization can preserve semantics. No complexity promise, benchmark or new cache policy.
- Many Actors/Contexts retain RootActor native boundary and host coordination; transferable Integer data only, no hidden proxy, offload, reentry, scheduler, distributed service or global shared state. Other backends may implement the same logical contract. GUI/WUI use independent native presentation metrics.
- Strongest counterargument: cannot measure without an active Screen, including headless layout or preparing UI before acquisition. Escape path: additive detached width policy module; exact Screen query remains intact. No foundational rewrite, identity/lifecycle/authority migration, Core change or serialization change is needed. Boundary records, fitting, truncation and wrapping can likewise be added if actual consumer warrants them. Deferral avoids paying policy and schema design/maintenance prematurely; no mandatory dependency on D283, LIB034 or D290.

## GITHUB021 invariant/delta audit

| Existing approved invariant | A1 effect |
| --- | --- |
| D157 scalar immutable exact String, exact Integer arithmetic | Preserved; no Core extension, normalization or coercion. |
| D260-B1 complete admission, Unicode 17, logical cell widths and whole-grapheme clipping | Preserved; shared classification, full-text pre-clipping sum, no drawing side effect. |
| D260 explicit pending/present isolation, input/resize semantics, lifecycle and errors | Preserved; new query follows existing drawable availability and error taxonomy; no change to other operations. |
| PLAT078-A1 RootActor-only custody, one active Screen per Process, no transfer/proxy, host coordinates Contexts | Preserved; no new authority or coordination; result is ordinary Integer. |
| Protos-first existing FFM/ncursesw, no adapter or production Java infrastructure | Preserved; reuse existing mechanisms only. |
| D283 future repertoire and LIB034 resize independent | Preserved; no reopening or implied blocking edge. |

New observable delta is exactly the one selected operation and its result, domain, effects and lifecycle/error semantics; no earlier invariant reopened. Exact selection recorded, GITHUB021 consistency PASS for presented delta. Normative publication, product implementation, source preflight and JVM/Native conformance remain pending. No new builds, tests, PTY experiments, benchmarks, releases or project routing verification were performed.

## Implementation acceptance to be tracked separately

Complete focal corpus for all admitted/rejected cases, exact Integer including empty text, same per-Screen width and admission versus logical placement, clipping and wide replacement, valid/invalid suffix, geometry independence, unchanged pending/physical image and event ordering, closed/broken receiver, locale installation/restoration and foreign failure precedence; JVM and installed Native Image PTY parity on same supported backend. Existing corpus and harness, make check-all and full exact-candidate PR CI. Update normative TERMINAL.md and guide plus applicable pending changelog fragments in same product PR. No production code change is authorized by the documentation publication itself.
