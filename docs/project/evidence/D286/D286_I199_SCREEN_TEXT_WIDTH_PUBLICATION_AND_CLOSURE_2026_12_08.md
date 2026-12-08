# D286-A1 / I199 — Exact terminal Screen text width publication and closure evidence

Date: 2026-12-08. Historical, non-normative implementation evidence.

## Publication and authority

- [D286 #1393](https://github.com/guillermomolina/protos/issues/1393), [I199 #1402](https://github.com/guillermomolina/protos/issues/1402).
- [PR #1414](https://github.com/guillermomolina/protos/pull/1414) merged into main on 2026-12-08 at 06:38:11 UTC (two commits, twelve changed files).
- PROTOS_REVISION: [aaa4457d389d965d313bb68bc58a4963f7741da6](https://github.com/guillermomolina/protos/commit/aaa4457d389d965d313bb68bc58a4963f7741da6). Verified reachable from main.
- Exact accepted PR head: `03ff766071d511cb701c5b20b9f2750873a00214`.
- Approval provenance and invariant consistency: [selected D286-A1 contract](https://github.com/guillermomolina/protos-project-docs/blob/43e69da64a32fcad0da4018a271339b548a5b1b6/docs/project/decisions/language/D286_A1_SCREEN_TEXT_WIDTH_SELECTED_2026_12_08.md) and [comparative research and owner approval](https://github.com/guillermomolina/protos-project-docs/blob/43e69da64a32fcad0da4018a271339b548a5b1b6/docs/project/evidence/D286/D286_A1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md). The published implementation does not select a new decision.

## Published result

- [Normative TERMINAL.md](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/spec/io/TERMINAL.md), especially section 4.4, publishes synchronous Screen-bound `textWidth(text)`: exact nonnegative semantic Integer total of the complete admitted String's logical columns before clipping; empty String answers zero. Unicode 17 admission, segmentation, representability and backend ambiguous-width policy are shared with put.
- [Resources.protos](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/protos/lib/terminal/screen/internal/Resources.protos) reuses the Screen-owned width cache, locale handling and cluster classification. No production Java, Core, FFI, C or new native entry point appears in the integrated change. No drawing probe, pending-image mutation, implicit presentation, input consumption or resize processing. Existing lifecycle, primary Error precedence, foreign error categories and RootActor custody are retained.
- [Terminal guide](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/docs/guide/library/terminal.md), [example](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/protos/examples/terminal/screen.protos), [implementation fragment](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/changelog/pending/I199.md), [normative fragment](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/spec/changelog/pending/D286.md). The development-cycle version and consolidated changelogs remain unchanged.
- [Private test harness](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/src/test/java/com/guillermomolina/protos/execution/protocols/modules/ProtosTerminalPrivateSourcesTest.java) covers 23 logical-cell, 14 Unicode, 17 lifecycle and 25 event cases. [Real PTY program](https://github.com/guillermomolina/protos/blob/aaa4457d389d965d313bb68bc58a4963f7741da6/protos/tests/foreign-provider/terminal/terminal-screen.protos) extends the existing JVM and installed Native acceptance.

## Validation and concurrent integration

The maintainer reported focused terminal private-source and Unicode conformance success, terminal library success, JVM and Native PTY success, and make check-all success (Java smoke 40/40 and Protos Core 1614/1614). These are local results reported in the PR and conversation, not tests rerun for this record.

[CI run 47998618930](https://github.com/guillermomolina/protos/actions/runs/47998618930), head `1b8cf449d0bbf020b7ff3f5bf4589eb57ec7dd16`, failed Java parallel shard 2: two private terminal test methods failed at cell-record equality assertions. Concurrent I200 publication changed the recording fixture from (text, pair) to (text, pair, reverse). The correction updated 34 expected tuples in the logical-cell and lifecycle fixtures to include reverse=false, with no production changes. The maintainer reported the two affected JUnit methods passing (zero failures, errors or skips). Earlier run 47997594754 also failed; its failure cause was not independently examined for this record.

[Final CI run 48002329270](https://github.com/guillermomolina/protos/actions/runs/48002329270) succeeded on the exact accepted PR head. All 20 returned jobs succeeded: prepare, both planning jobs, four Java parallel shards, java-serial, compilerability, eight Protos suite shards, protos-foreign, native-image and the [exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/48002329270/job/147265039096). The previously failing [Java shard 2](https://github.com/guillermomolina/protos/actions/runs/48002329270/job/147261096817) reported 2103 tests, zero failures/errors, three skipped; the four private terminal JUnit methods passed.

## Scope and downstream coordination

This is logical width for admitted text on an existing Screen, not universal physical terminal rendering, arbitrary grapheme-boundary additivity, detached width policy, fitting, truncation or wrapping. No benchmark or universal emulator claim is made. D286-A1 normative and implementation publication gates are satisfied; this record supports closure of D286 and I199. [I201 #1413](https://github.com/guillermomolina/protos/issues/1413) names I199 publication as its only implementation dependency; that publication is now satisfied. Live Issue transitions and native dependency/Project projection are separate operations; native dependency mutation and Project inspection are not available through the current connector. No unrelated decision or implementation is changed.
