# D300-C1-R2 — Concluding invariant and publication audit

Date: 2026-12-14 (Europe/Madrid). Non-normative evidence for [selected D300-C1-R2](../../decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md).

## Approval and immutable baselines

- [C1](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7681094219) / [owner selection](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7681177106); horizontal and vertical tabs required.
- [R1](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7681281477) / [owner selection](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7681364913).
- [R2](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7681406548) / [owner selection](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7686401791).
- Product 3e1625d67dbcdb026cc7032ab7e7833b794ff080; application fe89f1612145f3472bedcb905f43e0e56ca2ee6c; project-record baseline 3cc6c418811524e2f0f156ba223fed5ff3aa3c55. All three heads rechecked before publication; no changes relative to research.
- TOOL019 #1465 is completed, application PR #2 integrated, not reopened. Existing I197–I211 capabilities remain independent baseline evidence, not D300 acceptance.

## GITHUB021 invariant/delta review

| Applicable invariant | Selected final contract |
| --- | --- |
| C1 identity, two tab orientations, one desktop | Same membership and model across projections; no duplicate managers; explicit add/remove, deterministic active identity, adaptive geometry. |
| C1 terminal borrowing | Caller owns Screen, explicit clear/draw/present/poll; shared actor-local guard; no nested guarded calls, implicit task or authority. |
| D290 ordinary roles and callbacks | Existing constructors and exact old roles intact; new ordinary widgets, shallow fixed structures, local callbacks, no universal base or hidden await. |
| D293 composition | Existing regional presentation and modal API unchanged; new desktop only; no new native window. |
| D294 editing and Unicode | Same Editor selection, revision, bounded undo and exact scalar text, CRLF and grapheme semantics; editorOn unchanged; separate viewport. Screen null-only representability unchanged. |
| D295 visual policy | Existing appearance untouched; new bounded title/menu/tab projections; active/disabled markers independent of color. |
| D294/D296 safe file publication | App owns per-document path/baseline/dirty status, exact receipts and failure/cleanup, no rollback or grant expansion. |
| D297 interruption | Normal quit/close distinct from cooperative interrupt, preserve exact prior handler and cleanup authority; no Ctrl+C remapping. |
| R1 modal safety and scroll independence | R2 keeps modal custody through no-fit, no invisible acceptance, keyboard focus uses explicit part, no caret changes. |
| R1 window identity and preferred geometry | Empty workspace no division; add/remove in free arrangement preserve surviving preferred geometry; no implicit close or termination. |
| No speculative infrastructure | Protos-first, no production Java identified; no Core, registry, new Actor, scheduler, theme system, raw app terminal control or legacy fallback. |

No previously approved invariant is reopened. R2 is explicitly selected. DECISION_APPROVAL_PROVENANCE=PASS; DECISION_INVARIANT_CONSISTENCY=PASS for selected C1/R1/R2 at this revision. Native implementation feasibility is not a ratification of an untested ABI route.

## Normative and source coverage

Whole direct owners were read at unchanged immutable blobs: WIDGETS 858 lines 8bce161bc8c95d1b6ee16e1a09efdb697b5d8fec; TERMINAL 574 lines ed28a8256e28f1a1cde995d4607be9c9c650afa7. Prior D294 and D295 audits were consulted, complete section comparisons against their pinned baselines performed, and current relevant changed sections reviewed. Exact unchanged owners include OBJECT_MODEL, CALLABLES, ERRORS, EXECUTION_AND_CONTROL, FFI, IO_CORE, PARALLEL_EXECUTION, CLIPBOARD, SOURCE_ANALYSIS. VALUES_AND_COLLECTIONS adds shared grapheme boundaries; ACTORS/FUTURES/MODULES deltas concern D298 REPL; PROCESS_IO deltas include D296 assurance and D297 interruption, reviewed together with FILESYSTEM §20.5. No unrelated whole-Core re-audit is claimed. Read AGENTS, COORDINATION, DESIGN, IMPLEMENTATION, spec/protos local owners, tools and docs AGENTS and role-first project documentation. Source inspections include MouseAbi, Mouse, Resources, Abi, editor module, EditorProjection, EditorPresentation, Presentation, Interaction, Rendering, structural layout, exact import/geometry tests and application document/command/persistence/loop code. Detailed scope and source references appear in the approved proposal snapshots.

## Falsification and acceptance boundaries

C1 evaluated six alternatives across twelve criteria, with Turbo Vision, RHIDE/SETEdit, Free Pascal IDE, ncurses panel, Textual, Qt MDI, Emacs and XTerm evidence. R1 resolved axes, hit geometry, capture, range and window contracts; R2 specifically falsified invisible modal accept, no-native-key keyboard navigation, empty membership and free-layout add/remove. No separate dynamic registry, duplicate manager or approximate scroll range selected. RHIDE full historical source not available; no claim of pixel parity.

Native mousemask alone does not establish XTerm 1002, and existing ncurses XM may re-enable 1000 on refresh. Exact scoped activation/restoration, partial acquisition, malformed input, lifecycle and PTY JVM/Native plus real admitted SGR emulator are acceptance gates. Existing profiles preserved. Exact visible-line horizontal width may be costly on a 1 MiB line; require measured evidence before optimizing or changing selected semantics. No benchmarks, tests, builds, PTY or emulator runs performed by this investigation.

## Implementation handoff

Allocate independently useful general input and reusable desktop/editor composition as I-family items in the product repo. Reconcile TERMINAL and WIDGETS within their respective I work, including applicable changelog fragments, docs/guides, tutorials and runnable examples. Follow with a standalone TOOL application issue, dependent on actually integrated public desktop contract, not duplicate upstream widgets. Product owns no dependency on protos-tools. No normative-only issue. Human runs focal exhaustive then make check-all and appropriate CI per repository rules; final version/changelog bump after tests. No production Java absent pinned equivalent method, annotation and behavior in another Truffle language preferably GraalPy; guest primitives long/double/boolean, no legacy/bypass, production issue identifiers or cross-language comments.

This document is audit evidence, not live issue scheduling. GitHub Project and native dependency postconditions must be separately verified and reported; no claim of closure, implementation or native dependency mutation is made here.
