# D301-C1-R1 — Comparative research and invariant/delta audit

Date: 2026-12-14. [D301 #1520](https://github.com/guillermomolina/protos/issues/1520). [Ratified selected contract](../../decisions/language/D301_C1_R1_EXTENDED_SCREEN_COLORS_RATIFIED_2026_12_14.md). Research revision [72c15ee12a68aafcd237cb15abd7de191305567b](https://github.com/guillermomolina/protos/commit/72c15ee12a68aafcd237cb15abd7de191305567b); previous baseline [1a4b4ce2773a3ac12cc239986fc08ced0339fe53](https://github.com/guillermomolina/protos/commit/1a4b4ce2773a3ac12cc239986fc08ced0339fe53). Intervening PLAT084 changed execution internals, not Screen/UI/FFI contracts. [C1 and R1 investigation](https://github.com/guillermomolina/protos/issues/1520#issuecomment-7693044069); [exact R1 approval](https://github.com/guillermomolina/protos/issues/1520#issuecomment-7693140854).

## Authority and source inspection

- [AGENTS.md](https://github.com/guillermomolina/protos/blob/72c15ee12a68aafcd237cb15abd7de191305567b/AGENTS.md), AGENTS.work/DESIGN.md, REFERENCE.md, COORDINATION.md, spec/AGENTS.md, protos/AGENTS.md: design approval, invariant/delta review, Protos-first, coordination and human-executor. IMPLEMENTATION.md searched for relevant blockers; FFI and TEXT_IO read selectively, not a complete audit of unrelated domains.
- [TERMINAL.md](https://github.com/guillermomolina/protos/blob/72c15ee12a68aafcd237cb15abd7de191305567b/spec/io/TERMINAL.md) (636 lines) and [WIDGETS.md](https://github.com/guillermomolina/protos/blob/72c15ee12a68aafcd237cb15abd7de191305567b/spec/ui/WIDGETS.md) (858 lines): governing Screen and UI sections reviewed, including whole-document segmented reads; no claim to audit the yet-unintegrated I213 branch.
- [D284-B1](https://github.com/guillermomolina/protos-project-docs/blob/1532ad4179afee435883d2d6c292ebbb3d8a76cf/docs/project/decisions/language/D284_B1_SCREEN_BACKGROUND_AND_REVERSE_RATIFIED_2026_12_08.md): acquisition-time 80 attempts, no recycling/redefinition, foreground-only fallback. [D300-C1-R2](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md): single desktop/Screen and color-independent state markers.
- Production paths under protos/lib/terminal/screen: module.protos, internal/Resources.protos, Abi.protos, Cells.protos and MouseAbi.protos. Current Resources.setupColors initializes 80 pairs, renditionPair allocates none, Cells stores full logical style, Abi uses short pair IDs. MouseAbi already checks terminfo strings through tgetstr/strcmp. UI paths: protos/lib/ui/internal/Domains.protos, terminal/module.protos, terminal/internal/Appearance.protos and EditorPresentation.protos; Test Tool protos/tools/test/interactive/InteractiveScreen.protos. Existing structural Screen needs no identity recognizer or new capability query.
- Test paths: src/test/resources/lib032-terminal/LogicalCellsTest.protos and LifecycleFailureTest.protos, protos/tests/conformance/library/text/style.protos, dist/terminal_screen_pty.py (currently observes basic/indexed SGR). Read relevant sections and excerpts, not every implementation/test file in full.

## Comparative research

Three families: physical pair allocation, independent logical color models and emulator/multiplexer capability boundaries.

| System | Evidence and consequence |
| --- | --- |
| ncursesw | [Color API](https://invisible-island.net/ncurses/man/curs_color.3x.html), [dynamic pairs](https://invisible-island.net/ncurses/man/new_pair.3x.html): stable pairs are compatible; dynamic recycling conflicts with D284. |
| notcurses | [Curses comparison](https://github.com/dankamongmen/notcurses/blob/master/doc/CURSES.md), [terminal profiles](https://github.com/dankamongmen/notcurses/blob/master/TERMINALS.md): independent channels useful as precedent, replacing backend would duplicate lifecycle and validation. |
| Rich | [Console](https://rich.readthedocs.io/en/latest/console.html), [color source](https://rich.readthedocs.io/en/stable/_modules/rich/color.html): logical request and physical downgrade distinct. |
| Textual | [Color reference](https://textual.textualize.io/css_types/color/): visual policy distinct from physical terminal, CSS infrastructure unnecessary. |
| Ratatui | [Color enum](https://docs.rs/ratatui/latest/ratatui/style/enum.Color.html): named, indexed and RGB representations are independently useful. |
| prompt_toolkit | [Color depth](https://python-prompt-toolkit.readthedocs.io/en/stable/pages/advanced_topics/rendering_flow.html): physical rendition has distinct capability layers. |
| tmux | [FAQ](https://github.com/tmux/tmux/wiki/FAQ), [conversion source](https://github.com/tmux/tmux/blob/master/colour.c): intermediary capabilities and deterministic quantization; neither terminal name nor declared capability proves observed output. |
| xterm | [Control sequences](https://invisible-island.net/xterm/ctlseqs/ctlseqs.html), [terminfo source](https://invisible-island.net/ncurses/terminfo.src.html): indexed/direct representation and reserved prefix. |
| Konsole | [Handbook](https://docs.kde.org/stable5/en/konsole/konsole/index.html), terminfo konsole/direct definitions: configurable physical palette; actual owner visual evidence still needed. |

No Truffle production changes are proposed; GraalPy/GraalJS/TruffleRuby/Espresso/Pkl are not comparable for the terminal palette decision. Reopen cross-Truffle investigation if a Java production change becomes necessary. Initial platform remains Linux x86-64 ABI 6; other backends not promised.

### Candidate matrix (C1 investigation)

Scores 1..5, high confidence in semantic invariants/combinatorial bounds, medium in native integration/portability, low for unmeasured visual acceptance. These are comparative judgments, not test results.

| Criterion | A status quo | B 16 | C full 256 | D bounded indexed | C1 bounded indexed/RGB | E dynamic | F new backend |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Correctness | 5 | 5 | 4 | 5 | 5 | 1 | 3 |
| Protos alignment | 4 | 5 | 3 | 5 | 5 | 2 | 2 |
| Present proportionality | 1 | 3 | 2 | 5 | 4 | 3 | 1 |
| Incremental growth | 2 | 3 | 3 | 5 | 5 | 3 | 3 |
| Future resilience | 2 | 3 | 3 | 4 | 5 | 3 | 4 |
| Scalability | 5 | 5 | 2 | 5 | 5 | 2 | 4 |
| Simplicity | 5 | 5 | 4 | 4 | 4 | 2 | 2 |
| Portability | 5 | 5 | 4 | 4 | 4 | 3 | 2 |
| Runtime/resource cost | 5 | 5 | 1 | 5 | 4 | 2 | 3 |
| Failure/operability | 5 | 5 | 3 | 5 | 4 | 2 | 3 |
| Deferral/reversibility | 3 | 4 | 3 | 5 | 5 | 2 | 2 |
| Evidence maturity | 5 | 5 | 4 | 4 | 4 | 3 | 3 |

A does not solve visual need, B remains too coarse. C costs 66,049 combinations before RGB and cannot guarantee all on ordinary 256 profiles. D is the smallest sufficient solution for many modern surfaces and scores slightly higher; C1 adds exact RGB intent without changing cell model, selected explicitly by owner. E violates hard no-recycle and draw-order constraints; arithmetic cannot compensate. F introduces disproportionate dependency/migration and retesting cost. C1's strongest counterargument is advance declarations and avoidable RGB complexity: D could grow into C1 additively without architectural rewrite. The owner selected the richer capability with explicit bound. Future gradients or unbounded image-like rendering could make advance declarations restrictive; a separately approved backend/contract is the escape path, not preinstalled infrastructure. Simple screens pay only original acquisition, non-screen programs pay no native cost; added work bounded by actual declarations, no shared global state or per-window buffer. Reverse does not multiply physical pair count.

## Native feasibility evidence (static, not execution)

[Native Image metadata](https://github.com/guillermomolina/protos/blob/72c15ee12a68aafcd237cb15abd7de191305567b/src/main/resources/META-INF/native-image/com.guillermomolina/protos/reachability-metadata.json) inspected: fixed jint(jint,jint,jint) for init_extended_pair; jint(void*) for tigetnum/tigetflag; void*(void*,void*) and jint(void*,void*) for existing tgetstr/strcmp; jint(void*,void*,jint,jshort,void*) for setcchar. Generic FFI i32/utf8z and existing typed nullable pointers suffice at declaration level; no new guest primitive or Java/provider/metadata shape expected. 592 maximum pair ID fits signed short; extended color values need native i32. Symbol availability, profile semantics and actual physical rendering remain unverified.

Primary ncurses [terminfo source](https://invisible-island.net/ncurses/terminfo.src.html) xterm+direct, xterm+direct16, xterm+direct256 show reserved index ranges; direct16/256 templates branch on 8/16/256 and encode later values as three RGB components. [user_caps RGB](https://invisible-island.net/ncurses/man/user_caps.5.html) supports Boolean, numeric or String depth descriptions, so RGB flag alone does not establish 8:8:8. [Termcap](https://invisible-island.net/ncurses/man/curs_termcap.3x.html) and [terminfo](https://invisible-island.net/ncurses/man/curs_terminfo.3x.html) distinguish null from invalid-type sentinel; existing MouseAbi pattern is a safe starting point. Do not add a terminfo interpreter or raw ANSI emitter. R1's nearest representable RGB rule handles reserved low blue values with squared-distance comparison, not numeric distance on packed color.

Earlier conversation described isolated native experiments, but reproducible run artifacts are unavailable. They are explicitly excluded from PASS evidence. No project tests, builds, native calls or actual emulator acceptance executed by this ratification. Require human feasibility witnesses before claiming implementation delivery. A failure to characterize a direct profile permits only the selected established safe representation, not a silent operational-error fallback. Return for explicit design review if native evidence requires a semantic change.

## GITHUB021 invariant and delta review

| Authority | Preservation / explicit delta |
| --- | --- |
| D260/PLAT078 | RootActor, exclusive nontransferable Screen, inert import, transactional acquisition and deterministic retirement unchanged. |
| D284 style | Independent foreground/background/default/reverse, complete style per grapheme including spaces, wide footprint, no partial admission, overwrite/clip/clear/resize/forceRedraw, no implicit publication, failure/poison unchanged. |
| D284 allocation | Preserve 80 attempts, pair zero, mandatory failures, optional rejection and old fallback, no redefinition/recycling, no drawing-order availability. Extended domain and acquisition plan are explicit C1/R1 deltas. |
| D190/D191/LIB020 | Style/StyledText foreground-only semantics and ANSI rendering unchanged. |
| D293/D294 | Borrowed Screen, exact model/selection/grapheme/measurement, one guard, error/callback identity unchanged. |
| D295 | Existing modern/plain and structural Screen calls remain compatible; exact exports/signatures expanded only by approved colorPairs and trailing extendedColors. Explicit setStyle expanded; no hidden capability probe. |
| D300 | One desktop, one membership/render path, same custody and input contracts, color-independent markers. No automatic I213 blocker. |
| Protos philosophy | Ordinary Strings/Arrays and private local state, no Core type, Java, native adapter or general theme API, no speculative machinery. |

Adversarial cases: draw windows in opposite orders; 100 documents or millions of successive undeclared RGB values; 256/257 raw declarations, duplicate aliases and mutated input arrays; rejected pair IDs not reused; quantization collisions; old structural screens refusing new colors; empty/clipped invalid writes; style on wide/combining glyph and overwritten continuation; clear/resize/forceRedraw retain acquisition table; mandatory failure vs optional status vs FFI Error; close and fresh acquisition; monochrome and custom palette; reserved RGB boundaries 7/8,15/16,255/256; unknown RGB encoding; mouse+keys+RGB independent; actual tmux/Konsole output; no cost to unrelated Actors or applications. No known contradiction to recorded C1 invariants. R1 introduces explicit opt-in to preserve previously conforming structural Screens, exact limit/validation/order and deterministic rendition policy. These were presented and explicitly approved, not inferred from generic continuation. No unapproved semantic relaxation.

```text
D301_CANDIDATE=D301-C1-R1
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
PROTOS_REVISION=72c15ee12a68aafcd237cb15abd7de191305567b
NATIVE_IMAGE_EXISTING_SIGNATURE_DECLARATIONS=VERIFIED
NATIVE_FEASIBILITY=NOT_VERIFIED
PROTOS_JVM_NATIVE_TESTS=NOT_RUN
KONSOLE_VISUAL_ACCEPTANCE=NOT_RUN
PRODUCTION_JAVA_CHANGES_EXPECTED=NO
PRODUCT_NORMATIVE_PUBLICATION=PENDING
IMPLEMENTATION_ALLOCATION=FOLLOWING_DURABLE_PUBLICATION
```

Publication of these records is non-normative; the implementation issue owns all product changes and acceptance. No claim of implementation or closure evidence beyond the selected design.
