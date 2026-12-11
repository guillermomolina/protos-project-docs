# D295-C1-R1 — Concluding normative and invariant audit

Date: 2026-12-11. Non-normative, revision-bound evidence.
Product main: [b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d](https://github.com/guillermomolina/protos/commit/b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d).
Owner: [D295 #1466](https://github.com/guillermomolina/protos/issues/1466).
Decision: [D295-C1-R1](../../decisions/language/D295_C1_R1_MODERN_TERMINAL_APPEARANCE_SELECTED_2026_12_11.md).

## Approval and immutable contract

Owner stated “Apruebo D295-C1. Continúa con la investigación exhaustiva y el contrato residual exacto según AGENTS.md.” and subsequently “Apruebo D295-C1-R1. Continúa con la revisión normativa exhaustiva, ratificación y coordinación según AGENTS.md. No pares hasta que me necesites.” in the active conversation. Agent-recorded [proposal](https://github.com/guillermomolina/protos/issues/1466#issuecomment-7612663899) and [approval checkpoint](https://github.com/guillermomolina/protos/issues/1466#issuecomment-7612815248). Owner subsequently authorized direct commit/push in the project-docs repository for this task. The following exact clauses are copied from the approved proposal; pending-selection status alone is superseded.

1. Preserve all std:ui exports, role/query/state/identity/structure/interaction contracts, Screen custody and Actor-local guard. Append optional appearance: "modern" to confirm, message, showModal, showOn, presentationOn; exactly "modern" or "plain" Strings, validate under guard before structural preflight/acquisition. No global setting, new public theme objects, CLI option, editorOn signature change, Core/Java/FFI or backend. Plain retains former ASCII decorations, neutral initial styles and legacy modal three-argument put / strict one-argument textWidth compatibility (explicit regional setStyle retains existing protocol). Modern may use styled put and R4 textWidth(text, allowUnsupported: true); explicitly document this structural Screen delta, no missing-method probing or swallowed errors.
2. Modern decorative families independently select single-line box glyphs (┌ ┐ └ ┘ ─ │) or (+ + + + - |), and bar fill/empty (█ ░) or (= -). Probe only families actually needed, lazily on first measurement/draw after structural validation, in listed order, once per presentation family; use Unicode only if each probe answers exact Integer 1, use ASCII for canonical null or other valid nonnegative Integer width, stop at first refusal, propagate every operational/argument/foreign/lifecycle error, reject invalid structural width answer. Plain never probes. Cache only completed selections, not content measurement; no Screen calls on regional construction. App text remains strictly admitted, never projected/substituted; fixed drawable strings measured whole, independently placed panel title measured whole, known decorations generated only inside allocations. Panel dimensions and one-cell inset unchanged; bracketed bar retains min 8/natural 24/height 1, width-7 fill, four-cell right-aligned percentage, exact Integer arithmetic and zero maximum full. One parameterized renderer, no old backend or alternate execution path.
3. Plain uses existing button strings (" [ caption ] ", ">[ caption ]<", "![ caption ]!"); modern uses " [ caption ] ", " > caption < ", " ( caption ) " with literal spaces; measure all eligible variants and reserve maximum, never depend on focus/enablement for geometry. CheckBox and TextBox textual state/caret as before, ASCII editing unchanged; modal footer geometry unchanged, no automatic outer frame. Modern initial style: default/default/false except panel border/title, progress bar and modal title cyan/default/false, checked CheckBox green/default/false, focused interactive control/footer default/default/true (focused state takes precedence over checked); disabled Button neutral. Explicit regional setStyle is the complete winning triple, including default-argument neutral reset, never inherited or merged. No style changes to child/unused cells or raw output. All states distinguishable with neither color nor reverse; no guarantee of physical color contrast or exact glyph appearance.
4. Add regional measure() -> fresh frozen ordinary object exactly minimumWidth, minimumHeight, naturalWidth, naturalHeight (nonnegative exact Integers; zero allowed for empty composition). Guard, structural refresh, domain/complete admission, same measurement as draw, no region/Screen size requirement, allocation, writes, polling, present, close, action callbacks or interactive-state changes; structural queries necessarily invoked. No geometry establishment/invalidation even on failure; next handle independently rechecks original draw's compatibility/fit. No snapshot guarantee across calls, no implicit cache of app queries, no width-dependent wrapping or new layout role. Existing draw invalidates prior geometry before validation, false no writes, true records geometry; handle contract unchanged. No new method on editorOn.
5. Test Tool owns content/priority and finite explicit alternative compositions. Measure candidates against available both dimensions; use actual draw Boolean; wide header then compact then one-row minimal (trusted nonempty status prefix), reserve visible controls/confirmation before optional running/recent, use shared rows/columns/panels, no mandatory decorative outer panel. One row controls first, then explicit two-row Pause/Resume and Stop/Failures if fits, else none; depth-first order unchanged, same widget identities but independent presentation-local focus; only current published compatible controls route events. Stop prompt priority, full confirmation text/action visible or cancel, no hidden y/Stop; p/s/i retain existing visible-control gate, r always available incl minimal/inspection. Preserve existing q/Escape/back, final success/stop automatic exit, counts/classification/elapsed and admission/runner/Timing/watchdog/Ctrl+C/capture semantics. One clear and one forced present per frame, no additional timer/tasks or polling. Optional virtual lists use bounded viewport, no per-Case widget, never scan hidden entries for styling. Adjacent running/recent entries sharing exact retained sourceAssociation identity may omit repeated source/corpus after first entry in that visible region; first line includes selector then context, subsequent selectors retain marker/classification; never group on escaped/truncated names or reorder; reset at every frame/region, retain exact CaseRef and existing detail/capture behavior. Reuse retained association reference in existing private identity metadata (not new identity index or path copies); conservative repeat when identity not established. Empty region show short explicit empty message when space allows, no misleading all-passed on partial Stop. No change to Raw/Readable byte framing or noninteractive output. No new global focus manager.
6. Reconcile WIDGETS §§1,6,7,8,10 and relevant docs/examples/tutorials/changelog in one subsequent I-family issue; R4 belongs to existing I208 #1464, not a duplicate Screen implementation. D295 design independent of D294 formal closure, implementation requires integrated R4, not TOOL019 or whole editor. Keep I206 integrated and independent. Acceptance: both appearance profiles and mono/no-reverse; fake Screen width 1/2/null/errors and strict-only legacy plain modal; full application text admission and no writes on no-fit; exact geometry and large Integer arithmetic; style reset/independence and guard/Future/unwind; measure before/after draw including empty, mutation, errors, resize; scripted/real PTY JVM+Native wide/compact/minimal/resize, active controls and Stop safety, resume minimal/inspection, all D293 runner/capture/watchdog/exit/restoration regression, bounded visible prefix and identity collisions; independent dialog and regional probes. No builds/tests executed. Human focal exhaustive then make check-all, version bump only after tests pass.

## Whole-owner review

WIDGETS and TERMINAL read in full during D295, exact blobs reverified. Remaining governing owners covered by prior complete [D290 review](https://github.com/guillermomolina/protos-project-docs/blob/0aece4ab94c0bdc02b089d0e770b04002276b585/docs/project/evidence/D290/D290_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_08.md), [D292 review](https://github.com/guillermomolina/protos-project-docs/blob/de8ea6602f60aeabf4eb866805f0d73b9ad0bdc9/docs/project/evidence/D292/D292_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_09.md), and [D293 candidate §7](https://github.com/guillermomolina/protos-project-docs/blob/7699a77a9c6cf95f47569803cdb34b6993b2f76a/docs/project/evidence/D293/D293_C1_R1_EXACT_RESIDUAL_CANDIDATE_2026_12_10.md). Exact unchanged blobs establish equivalence, not a claim to have reread every line today. PROCESS_IO full comparison against D293 research baseline isolates its integrated pause-only timer/authority amendment; IO_CORE remains the previously reviewed blob.

| Owner under spec/ | Git blob | Consequence |
| --- | --- | --- |
| ui/WIDGETS.md | 05c36db6f942ea7bf7a11d1ff576e8294081d4d6 | Reconcile §§1,6,7,8,10; preserve role, structure, event, error and custody clauses. |
| io/TERMINAL.md | d688bd1363f4ce0f55c9a0c602a76801333bf967 | Existing logical image, exact width, styles, input, failure and lifecycle; R4 is I208-owned. |
| semantics/OBJECT_MODEL.md | 61c620d6eb26d543e2c91113c214df516e0790e2 | Ordinary identity, local slots, shallow freeze. |
| semantics/CALLABLES.md | f5fe08897eb7d81a4efac6c7a1e783d3ad61d481 | Existing optional arguments, structural queries and callbacks. |
| semantics/EXECUTION_AND_CONTROL.md | b83175f9118fedde39c3300fea20363c27fff247 | Existing ensure/unwind and explicit sequencing. |
| semantics/ERRORS.md | 99bc3c062f6f79ddf1f5828ab38ad786bd355d37 | Preserve Error identity; R4 normal null distinct from failures. |
| semantics/MODULES.md | dbdf066ba3ba01361d368be75be977ea2840bce5 | Actor-local inert import, no new authority or registry. |
| semantics/VALUES_AND_COLLECTIONS.md | 547de4111af23d08ed30e47b5bc71554a2b7e7bf | Exact Integers, scalar Strings, frozen dimensions and exact identity. |
| concurrency/ACTORS.md | 4f0093ca85b377cd844d382b41e8b46f5d6d8934 | RootActor Screen custody, no new transfer or Actor. |
| concurrency/FUTURES_AND_TASKS.md | c43b49ea2d58082127e11fcb3573da95704b1d7d | Ordinary suspension/cancellation, no new Task or implicit observation. |
| concurrency/PARALLEL_EXECUTION.md | d5e70f1f9d2b3a18a34bae2024aa1e243c2effdf | Existing isolation unchanged. |
| semantics/FFI.md | 2ecb21caf481ad9fd1f3c1f47fc80f645c67fc7f | Binding/invocation failures propagate; no raw terminal bypass. |
| io/TIMING.md | 57b88cc750510a887a804c65a9d96062de820bd7 | No new timer or scheduling guarantee. |
| io/IO_CORE.md | 8d90492425e1d75b42cb35bd52e6a3ffbcc7afdd | Existing lifecycle and cleanup. |
| io/PROCESS_IO.md | b695abba5fac734c45016b4313f591fe9fdacfbd | Existing explicit Tool grant, independent Case authority; only D293 amendment since research baseline. |

OBSERVABLES and INTERNATIONALIZATION remain independent; no claim to audit unrelated Core/filesystem/provider semantics. Existing language catalogue reference remains valid; reconcile actual normative wording if affected. [I206 publication](https://github.com/guillermomolina/protos-project-docs/blob/02a129e8fc7f09a6cd5d6fdda01b07ec575ef5d6/docs/project/evidence/D293/D293_I206_RICH_TEST_TOOL_TUI_PUBLICATION_AND_VALIDATION_2026_12_10.md) records 3f1cf091d9534c67edda5e8a92a9dcc01caf2241; comparison with product main shows GITHUB033 CI/artifact infrastructure changes, no widget/Screen or Tool presentation production change. I206 tests are baseline evidence, not D295 acceptance.

## GITHUB021 invariant/delta and falsification

| Invariant | Outcome |
| --- | --- |
| C1 ordinary widgets and no framework | Retained. |
| D290 structure, identity, exact callbacks | Retained; measure invokes structural queries but not actions, under same guard. |
| D293 ASCII-only borders/progress and neutral defaults | Explicit approved delta: modern default plus plain opt-in; geometry and Integer formulas unchanged. |
| D293 structural borrowed Screen | Explicit modern protocol expansion; plain modal retains strict one-argument textWidth and three-argument put. |
| D293 complete style and noninheritance | Retained; explicit neutral reset wins; visible textual focus remains. |
| Screen Unicode/width and R4 | Retained; generated decoration families only. Exact canonical null or valid non-unit width chooses ASCII; other failures propagate. Whole actual drawable strings admitted where text and decoration interact. No detached classifier. |
| Geometry and guard | measure neither establishes nor invalidates successful draw geometry, even on failure. Empty extent permitted; draw/handle revalidate independently. Existing wide-cell overwrite caveat. |
| Custody and failure | No implicit clear/present/close/poll in regional operations; no transactional guarantee on writes. |
| D293 controls/admission | Retain r even in minimal geometry/live inspection; successful published visible Stop prompt required; invalidate on resize; independent focus of alternatives. |
| Case identity, order, bounded work | Only consecutive exact sourceAssociation identity can share context; do not omit context after clipped first line; count actual visible references, no hidden scan or index, no truncated-name equality. |
| Capture, exit, watchdog and opt-in | Retained; no additional grants, timers, Tasks or output parsing. |
| D294 editor | editorOn unchanged; R4 reused, no reverse dependency. |

Counterexamples examined: width 2/null, operational failure after prior successful probe, explicit style suppresses reverse, monochrome, 1x1 terminal, resize hides confirmation, paused run without controls, identical escaped names of different sources, clipped first context, shared widget identities, empty composition, mutation between measure/draw, Error during draw, crossing wide glyph, huge exact progress maximum, millions of Cases, suspended callback and noninteractive mode. All resolved by R1 without new observable semantics. No new owner choice identified.

## Comparative research (GITHUB010)

Three approach families: immediate renderables (Rich/Lip Gloss), explicit rectangular composition (Ratatui/curses), stateful widgets/frameworks (Textual/Urwid/prompt_toolkit/Turbo Vision). Primary sources revisited:

- [Rich Panel](https://rich.readthedocs.io/en/stable/reference/panel.html) and [ProgressBar](https://rich.readthedocs.io/en/stable/reference/progress_bar.html): independent decoration and progress appearance, not Float progress/animation.
- [Textual design](https://textual.textualize.io/guide/design/): semantic colors without importing its CSS/app runtime.
- [Ratatui layout](https://ratatui.rs/concepts/layout/): rectangles and constraints; preserve Protos exact allocation, no new solver.
- [Lip Gloss](https://github.com/charmbracelet/lipgloss): styles/borders independent of model, no ANSI emission or external width computation.
- [Urwid attributes](https://urwid.org/manual/displayattributes.html): monochrome and independent appearance.
- [prompt_toolkit](https://python-prompt-toolkit.readthedocs.io/en/stable/pages/full_screen_apps.html): layout/control separation, caller dispatch retained.
- [Turbo Vision](https://github.com/magiblot/tvision): growth to complex applications without requiring its hierarchy now.
- [ncurses wide borders](https://invisible-island.net/ncurses/man/curs_border_set.3x.html): substrate capability, no Screen bypass.
- [Unicode 17 UAX11 rev44](https://www.unicode.org/reports/tr11/tr11-44.html): East Asian Width is not an off-the-shelf modern terminal width solution; use Screen's actual admission.

C1 matrix retained; 1–5 qualitative, not measurements. A=status quo, B=per-consumer renderer, C=internal improvement, D=selected bounded hybrid, E=full theme/layout framework. Confidence high for invariants/interfaces, medium for implementation/resource cost.

| Criterion | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Correctness | 5 stable | 3 drift | 5 shared | 5 explicit | 3 many rules |
| Protos alignment | 3 incomplete | 2 duplicate | 5 ordinary | 5 composition | 2 institution |
| Proportionality | 4 cheap but incomplete | 3 repeated | 5 small | 5 bounded | 1 speculative |
| Growth | 2 rigid | 2 fragmented | 3 private limits | 5 reusable | 3 prebuilt |
| Future resilience | 3 limited | 2 coupled | 4 open | 5 open | 3 premature |
| Scale | 2 weak composition | 2 duplication | 4 shared | 4 viewport | 4 complex |
| Simplicity | 5 known | 3 local | 5 small | 4 few APIs | 1 broad |
| Portability | 5 ASCII | 3 varies | 4 Screen | 5 Screen | 3 abstract |
| Runtime cost | 5 existing | 3 repeated | 5 minimal | 4 optional query | 2 machinery |
| Operability | 4 known | 2 divergent | 4 uniform | 5 explicit | 3 complex |
| Reversibility | 2 debt | 2 rewrites | 4 easy | 5 additive | 2 broad contracts |
| Evidence/risk | 5 existing | 3 precedents | 4 plausible | 4 plausible | 2 speculative |
| Total | 45 | 30 | 52 | 56 | 29 |

D avoids per-consumer duplication and delivers concrete shared measurement. C is strongest counteralternative, but regional consumers lack reusable pre-draw dimensions. E overengineered, B duplicated, A incomplete. Main drawback is duplicate measurement when measure precedes draw and two appearance Strings may be insufficient for richer themes; optional use and future additive local configuration bound this without speculative caching. Region work proportional to allocated cells and admitted fixed text; Tool reference conversion bounded by visible budgets. No new Actor/thread/timer, runtime type or authority. Future theme, width-dependent layout, mouse, WUI/GUI or docking require separate justified scope.

## Implementation and coordination

Source review: terminal module and internal Layout/Rendering/Presentation/Modal; InteractiveScreen, InteractiveProgress, InteractiveInspection; LogicalCasePlan, LogicalCaseDispatch, Main, Progress, CapturedOutput; LayoutTest, PresentationTest, Support, terminal-ui.protos, PresentationDoubles.protos, ProtosTestToolInteractivePresentationTest.java, terminal_screen_pty.py, Makefile and public Test Tool guide. Some source/test reads targeted, not exhaustive unrelated product source audit. Governing AGENTS, DESIGN, REFERENCE, COORDINATION, IMPLEMENTATION, spec/protos owners and project-docs AGENTS checked.

[I208 #1464](https://github.com/guillermomolina/protos/issues/1464) owns [D294-R4](https://github.com/guillermomolina/protos-project-docs/blob/493f947e89747c0d997ec0fdffbaca9b791d198b/docs/project/decisions/language/D294_C1_R3_EDITOR_CONTRACT_SELECTED_2026_12_10.md) and its [falsification evidence](https://github.com/guillermomolina/protos-project-docs/blob/493f947e89747c0d997ec0fdffbaca9b791d198b/docs/project/evidence/D294/D294_C1_R4_SCREEN_REPRESENTABILITY_FALSIFICATION_2026_12_10.md). I208 open/blocked. No duplicate Screen implementation, no dependency on I207/TOOL019. One I-family implementation per exact clause 6; WIDGETS, shared renderer, Test Tool visual composition only, docs/tutorials/examples and both pending changelog fragments. Focal UI/Tool tests and actual JVM/Native PTY assert cell geometry, style and input, not just raw escape bytes. Independent dialog and regional probes. No Java production identified; exact Truffle precedent needed for any later Java production change (prefer GraalPy); guest long/double/boolean, no legacy/bypass, issue identifiers in production identifiers or cross-language references in production comments. Human executes focal exhaustive and make check-all, version discipline as applicable, CI exact candidate.

DECISION_APPROVAL_PROVENANCE=PASS

DECISION_INVARIANT_CONSISTENCY=PASS

RATIFICATION_WHOLE_DOCUMENT_REVIEW=PASS (scoped; verified prior full-owner reviews)

EXACT_CANDIDATE_CHANGED=NO

REQUIRED_DURABLE_PUBLICATION requires exact published revision and readback.

PRODUCT_NORMATIVE_PUBLICATION=PENDING

PRODUCT_IMPLEMENTATION=PENDING

No product change, build, test, PTY, benchmark, local repository git diff --check or CI executed in this documentary review. No native dependency mutation or Project routing certified by this record. Formal Issue closure remains subject to coordination gates.
