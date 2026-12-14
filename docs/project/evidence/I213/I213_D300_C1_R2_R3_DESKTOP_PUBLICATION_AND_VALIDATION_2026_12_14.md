# I213 — D300-C1-R2/R3 terminal desktop: publication and validation

Date: 2026-12-14 (UTC). Non-normative, revision-bound implementation evidence.

## Authority and integrated identity

- [I213 #1513](https://github.com/guillermomolina/protos/issues/1513), [D300 #1511](https://github.com/guillermomolina/protos/issues/1511), [R2 selected decision](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md), [R3 ratified splitter refinement](https://github.com/guillermomolina/protos-project-docs/blob/038c569dca32436ea16cdd98586afabe76dcb467/docs/project/decisions/language/D300_C1_R3_TERMINAL_DESKTOP_SPLITTER_RATIFIED_2026_12_14.md), [R3 explicit approval](https://github.com/guillermomolina/protos/issues/1511#issuecomment-7695481244).
- [PR #1527](https://github.com/guillermomolina/protos/pull/1527) merged 2026-12-14 16:56:32 UTC. PROTOS_REVISION: [1713ca1038cce5ae70138b6ab81d333f66cfc816](https://github.com/guillermomolina/protos/commit/1713ca1038cce5ae70138b6ab81d333f66cfc816); main identity verified by GitHub comparison at publication time.
- Implementation version 0.4.295-SNAPSHOT; consolidated specification revision 0.1.530. Base `cd35a245c3243d9a507d6b7316fe24e42deeb256`; substantive head `8f5d2ab3b883e61024c07b3c1bd0f7484ebad1bc`; finalized head `3ebc889c2b2c165829e518c62e7cf8f8be1a8e96`; prospective validated commit `be5e0f2923395944337b3296ee045bfdf8f6a2ed`. Validated, finalized and integrated tree `1e3cca166dfaa82a7f61630173904d829f219a95` (TREE_EQUALITY=PASS; acceptance log and Git commit objects).

## Published scope and boundaries

The reusable terminal desktop exposes public menus, windows, scrollbars, EditorView, and the borrowed desktopOn presentation. It supports horizontal and vertical tabs, resizing the vertical sidebar with mouse or keyboard, overlapping windows, tiling and cascade, maximize/restore, modal overlays and independently scrollable editor views. It retains explicit caller-owned Screen lifecycle, shared presentation guard, ordinary widget composition and the existing editor model. I214's bounded extended-color plan and explicit opt-in are integrated into shared rendering and semantic editor colors; basic/default and plain presentation remain compatible. No new production Java infrastructure is introduced by this work. The final CI repair is test-only Java source-ownership classification. No application-specific file/document policy is implemented here.

Pinned references:

- [UI specification](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/ui/WIDGETS.md), [Screen specification](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/io/TERMINAL.md), [public terminal UI module](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/protos/lib/ui/terminal/module.protos).
- [UI guide](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/docs/guide/library/ui.md), [terminal guide](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/docs/guide/library/terminal.md), [tutorials](https://github.com/guillermomolina/protos/tree/1713ca1038cce5ae70138b6ab81d333f66cfc816/protos/tutorials/19-terminal-and-ui), [desktop example](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/protos/examples/terminal/desktop.protos), [log viewer](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/protos/examples/ui/log-viewer.protos).
- [Implementation changelog](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/CHANGELOG.md), [specification changelog](https://github.com/guillermomolina/protos/blob/1713ca1038cce5ae70138b6ab81d333f66cfc816/spec/PROTOS_SPEC_CHANGELOG.md). The consolidated 0.1.530 entry retains stale wording “Pending owner ratification” for the R3 splitter bullet. The exact R3 approval and durable ratification above predate integration; the current normative WIDGETS.md contains the confirmed splitter contract. This is a historical changelog wording discrepancy, not an unresolved design selection. No product history is rewritten by this evidence record.

## Local validation reported by the maintainer

| Check | Result |
|---|---|
| UI conformance | 471/471 cumulative, including corrected wide-grapheme continuation assertion |
| Terminal conformance | 9/9 |
| Focused JUnit | 41/41 |
| Python harness | 110/110 cumulative; final seven-case rerun PASS |
| Real JVM desktop PTY | Five scenarios, 104 stages, PASS |
| Real Native desktop PTY | Five scenarios, 104 stages, PASS |
| Final make check-all | Exit 0; reported core corpus 1625/1625 |

The five desktop scenarios comprise the existing 52-stage desktop and four additional 13-stage controlled color profiles: xterm-256color, xterm-direct, xterm-limited and vt100. Observed rendition and terminal restoration are checked by the existing shared PTY harness. The maintainer also ran the Native desktop example interactively; the transcript records launch/return and earlier R3 splitter acceptance, not independent exhaustive visual measurements of all color states. Local results are reported at their respective tested candidates, not claimed to be the final metadata tree. No new performance or physical-emulator capability claim is made. I212's separately recorded explicit physical input observations are not settled by these matrices.

## Failed CI attempts and recovery

- [49331279179](https://github.com/guillermomolina/protos/actions/runs/49331279179): aggregate expectations omitted five new desktop cases.
- [49332730289](https://github.com/guillermomolina/protos/actions/runs/49332730289): interoperability plan expectations still counted 30 rather than 35 Screen cases; corrected both partition and total assertions. A local reproduction temporarily placed TMPDIR inside the checkout, conflicting with existing artifact-isolation tests; no isolation policy was relaxed.
- [49334241305](https://github.com/guillermomolina/protos/actions/runs/49334241305): 31/33 jobs succeeded; repository ownership audit identified the unclassified auxiliary DesktopScreenSupport.protos. The aggregate failed because its Java dependency failed. Registered the auxiliary alongside the existing editor Screen fixture; no production Java edit or test removal.

## Remote exhaustive evidence and GITHUB034

- [Prospective FULL run 49338027496, attempt 1](https://github.com/guillermomolina/protos/actions/runs/49338027496): all 33 jobs completed successfully, including [aggregate job 151835563104](https://github.com/guillermomolina/protos/actions/runs/49338027496/job/151835563104), Java and Protos shards, compilerability, Native Image/regressions, Screen and other foreign partitions, JVM/Native interoperability. FULL aggregate artifact ID 16784965803; digest `sha256:4063789e5033115bfe2df520c531641488c053cf78f274aa8b3320e627b25b63`.
- [Strict acceptance run 49341144945, attempt 1](https://github.com/guillermomolina/protos/actions/runs/49341144945), [protos-pr-exhaustive job 151836589951](https://github.com/guillermomolina/protos/actions/runs/49341144945/job/151836589951): verdict ACCEPTED, validated commit and tree, base, substantive and finalized heads, FULL run and artifact identities verified in log. Acceptance artifact ID 16784906182; digest `sha256:da1b67194de2e504412defdcd1bfa74b27af44c8d480b283ab122007ca2152e8`. Finalized candidate did not rerun FULL; integrated tree equals prospectively validated tree.
- PR merge and exact integrated main commit independently verified. The prospective commit, finalized branch head and integrated commit are distinct.

## Coordination

I213's upstream public desktop contract is delivered. [TOOL020 #1514](https://github.com/guillermomolina/protos/issues/1514) can proceed independently in guillermomolina/protos-tools using public desktopOn, EditorView, Screen colorPairs acquisition and extendedColors opt-in. No application delivery or new design decision is claimed. Preserve I212's separate evidence scope and I214's historical independent closure. No separate normative issue is needed.
