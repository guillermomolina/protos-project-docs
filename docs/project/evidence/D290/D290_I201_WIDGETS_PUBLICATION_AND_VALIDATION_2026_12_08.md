# D290 / I201 — Semantic widgets publication and validation (2026-12-08)

## Publication

PROTOS_REVISION: `b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368`.

- [Merged PR #1425](https://github.com/guillermomolina/protos/pull/1425), merged 2026-12-08 10:15:01 UTC; PR head `e5d6fd9b744b5ff8163c2cf9466a94186b147f41`.
- [Product commit](https://github.com/guillermomolina/protos/commit/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368) verified on main; 37 changed files, none under src/main/java.
- [Normative owner](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/spec/ui/WIDGETS.md), blob `6ee30a16d91d09c681dd1fdee79ed8e34a04f44e`; navigation and [D290 pending specification changelog](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/spec/changelog/pending/D290.md) published together with [I201 implementation changelog](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/changelog/pending/I201.md).
- [Guide](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/docs/guide/library/ui.md), [confirmation](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/protos/examples/ui/confirmation.protos) and [server configuration](https://github.com/guillermomolina/protos/blob/b79ab8c1baa5c0e5724c09ed6a7b0bdd7c8c3368/protos/examples/ui/server-configuration.protos).
- [I201 #1413](https://github.com/guillermomolina/protos/issues/1413), [D290 #1399](https://github.com/guillermomolina/protos/issues/1399), [INC001 #994](https://github.com/guillermomolina/protos/issues/994). Exact owner-approved design and prior invariant review: [selected R1](../../decisions/language/D290_C1_R1_WIDGET_CONTRACT_SELECTED_2026_12_08.md) and [ratification evidence](D290_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_08.md).

## Scope

Seven ordinary semantic widgets in std:ui and four modal helpers in std:ui/terminal. Explicit application commit after acceptance; no rollback of widget edits on cancellation. Deterministic cell layout, Screen measurement, printable-ASCII terminal editing with admitted Unicode static labels, focus, validation, resize, an Actor-local guard and distinct owned/borrowed Screen custody. No new Core surface, native authority or production Java. Browser and GUI presentation, mouse interaction in widgets and full grapheme editing are outside this slice. Published spec explicitly rechecks geometry after a successful validator and remains undersized if necessary; this implementation detail was tested in the local acceptance work, not a separately recorded owner approval of a new candidate.

## Validation evidence

Maintainer-provided local logs and confirmation before the commit:

| Check | Result |
| --- | --- |
| UI conformance | 106/106 PASS (maintainer confirmation) |
| Java Test Tool completeness / progress grouping | 13/13 + 10/10 PASS |
| Python PTY / Native FFM harness | 32/32 + 72/72 PASS |
| Existing external JVM provider cases | 103/103 PASS in initial run; new UI case then rerun separately |
| Corrected real JVM and local Native UI PTY | both PASS; exit 0, problems empty, 19 stages, nine intermediate restorations, final restoration |
| make check-all JAVA_TEST_JOBS=6 PROTOS_TEST_JOBS=8 | PASS; 4m12.295s; Protos core 1614/1614 |
| git diff --check HEAD | PASS |

Harness fixes retained full physical evidence: distinct marker on an unused row avoids ncurses differential output; stdin acknowledgement holds the next acquisition until all restored attributes have been compared. Static marker inventory recognizes dynamically generated mouse stages. No production Java changes. Local Native executable acceptance is distinct from installed distribution acceptance.

Independent GitHub evidence: [CI run 48035369039](https://github.com/guillermomolina/protos/actions/runs/48035369039), exact PR head above, completed success; all 20 jobs success, including protos-pr-exhaustive, native-image, protos-foreign, compilerability, Java and Core/library shards. No benchmark or new tests executed by the coordinating agent.

## Coordination boundaries

I199 #1402 publication prerequisite is satisfied by PR #1414; historical I201 blocked-by edge still reads empty. No current blocker remains; do not fabricate historical dependency state. I201 was already closed by merge. INC001 remains an independent exploratory item, not an implemented universal UI framework. Direct Project read unavailable (HTTP 404); do not certify PROJECT_ROUTING or complete D290 closure while that gate is unverified. Product normative publication is verified. Required durable publication is established only after reread at the resulting project-record revision, which is identified in Issue summaries rather than self-referenced in this file.
