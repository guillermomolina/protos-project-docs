# LIB032 / D260 — Initial interactive terminal Screen publication and closure evidence

Date: 2026-12-07. Historical, non-normative implementation evidence.

## Publication and authority

- [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152), [D260 #1154](https://github.com/guillermomolina/protos/issues/1154), [PLAT078 #1155](https://github.com/guillermomolina/protos/issues/1155).
- [PR #1385](https://github.com/guillermomolina/protos/pull/1385) merged into main at 17:38 UTC, 2026-12-07 (4 commits, 49 changed files).
- PROTOS_REVISION: [ed35345de97e308a085029d3834eec6c3c82e524](https://github.com/guillermomolina/protos/commit/ed35345de97e308a085029d3834eec6c3c82e524).
- Exact validated PR head: `ee36de8baeb941425eb31e2e36c817c9940ac410`.
- Approval provenance: [D260-B1 selected contract](https://github.com/guillermomolina/protos-project-docs/blob/f2cdd479b4651a753487c0907ae9c124700ef2d5/docs/project/decisions/language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md) and [PLAT078-A1 owner-selected amendment](https://github.com/guillermomolina/protos-project-docs/blob/3777832cee922dbebe0348d6fd02fd9934ecc8e2/docs/project/decisions/platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md). This publication does not create another design decision.

## Published implementation and specification

- [Normative TERMINAL.md](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/spec/io/TERMINAL.md) publishes D260-B1 with PLAT078-A1: inert import, explicit controlling-terminal acquisition, RootActor custody, one active Screen per Protos Process, non-transferability, positive logical geometry, validated pending cells, Unicode 17 grapheme admission, clipping and wide-cell replacement, nine foreground choices, explicit presentation, synchronous text/key/resize events, ScreenError and deterministic Closable close. Host coordinates independent Contexts sharing native state.
- [Implementation](https://github.com/guillermomolina/protos/tree/ed35345de97e308a085029d3834eec6c3c82e524/protos/lib/terminal/screen) uses ordinary Protos and the existing generic FFM provider with explicitly host-authorized system ncursesw and libc. No terminal-specific Java implementation, custom C adapter or bundled ncurses. Generic FFM shapes, runtime registration and test-tool corpus integration are included.
- Specification cross-references: PROTOS_LANGUAGE_SPEC.md, IO_CORE.md, ACTORS.md, ERRORS.md. [D260 specification fragment](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/spec/changelog/pending/D260.md) and [LIB032 implementation fragment](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/changelog/pending/LIB032.md) published without a consolidated version bump.
- [User guide](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/docs/guide/library/terminal.md), [interactive example](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/protos/examples/terminal/screen.protos), [real PTY harness](https://github.com/guillermomolina/protos/blob/ed35345de97e308a085029d3834eec6c3c82e524/dist/terminal_screen_pty.py).

## Validation

Maintainer local validation recorded in the PR: focused Java tests PASS; Unicode differential PASS; terminal library corpus 3/3 PASS; external JVM provider integration PASS across the original and corrected focused execution; real JVM PTY PASS; Native distribution and real PTY PASS; Python validator regressions 69/69 PASS; directory file limit PASS; native runtime compilation blocklist 0; Java smoke 40/40 PASS; Core Protos tests 1614/1614 PASS; make check-all PASS. These are reported results, not tests rerun for this record.

Initial [CI run 47862610070](https://github.com/guillermomolina/protos/actions/runs/47862610070) failed java-parallel (3) and the exhaustive aggregate. The reported progress-group inventory regression came from adding the terminal library corpus (34 to 35 groups); the correction was incorporated into the PR. The merged changed-file inventory includes ProtosTestToolTool011ProgressGroupingTest.java.

Final [CI run 47874207324](https://github.com/guillermomolina/protos/actions/runs/47874207324): success, associated with the exact PR head above; all 20 returned jobs succeeded, including protos-pr-exhaustive, prepare, compilerability, four Java parallel shards, java-serial, native-image, protos-foreign, two core and six library shards, and both planning jobs. No repeat benchmarks or local tests were requested.

## Scope and remaining work

Initial backend documented for Linux x86-64. Resize notifications depend on the backend receiving SIGWINCH; an embedding host's own handler is preserved and may prevent delivery. No universal resize or concurrent independent native screen guarantee, general widget toolkit, or support for arbitrary grapheme sequences is claimed.

[D281 #1377](https://github.com/guillermomolina/protos/issues/1377) and [I195 #1380](https://github.com/guillermomolina/protos/issues/1380) are independent generic variadic FFM work; I195 was already published at [33e5220d0efc3bde2d2b91f2db7db52b58b8a73b](https://github.com/guillermomolina/protos/commit/33e5220d0efc3bde2d2b91f2db7db52b58b8a73b). Direct physical geometry observation independent of the host signal handler is a separate terminal follow-up, not implemented or validated by this PR and not a blocker of the initial approved delivery.

LIB032 initial implementation and D260 normative publication have met their integration gates. PLAT078 remains completed. This record supplies durable publication evidence for LIB032 and D260; actual Issue closure and Project projection are separate live coordination operations. Native hierarchy and Project routing were not independently inspected by the available connector during this reconciliation.
