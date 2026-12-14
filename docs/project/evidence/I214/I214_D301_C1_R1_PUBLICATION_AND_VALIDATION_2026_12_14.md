# I214 — D301-C1-R1 extended Screen colors: publication and validation

Date: 2026-12-14 (UTC). Non-normative, revision-bound implementation evidence.

## Authority and integrated identity

- [I214 #1523](https://github.com/guillermomolina/protos/issues/1523), [D301 #1520](https://github.com/guillermomolina/protos/issues/1520), [ratified D301-C1-R1](https://github.com/guillermomolina/protos-project-docs/blob/264001506571138f5a796c02be96a05a92d2a21d/docs/project/decisions/language/D301_C1_R1_EXTENDED_SCREEN_COLORS_RATIFIED_2026_12_14.md), [owner approval](https://github.com/guillermomolina/protos/issues/1520#issuecomment-7693140854).
- [PR #1525](https://github.com/guillermomolina/protos/pull/1525) merged 2026-12-14 12:46:54 UTC. PROTOS_REVISION: [7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9](https://github.com/guillermomolina/protos/commit/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9).
- Implementation version 0.4.293-SNAPSHOT; consolidated specification revision 0.1.529. GITHUB034 generated the separate metadata commit after successful prospective FULL validation.
- Base: `72c15ee12a68aafcd237cb15abd7de191305567b`; substantive head: `1eb5bc67f1af3fc18c7ed6a3d9dda6c4c2d31756`; finalized head: `6d26203c941793d2ad3ae04d78f15a0c6ff77f95`; prospectively validated commit: `1b58607540483e28cd25be47ca8c3f4fb022423e`. Validated, finalized and integrated tree: `8257c327274fe653500338e8839eb7dd580865a0` (TREE_EQUALITY=PASS, verified against GitHub acceptance and Git commit objects).

## Published scope and boundaries

Screen admits canonical indexed and lowercase RGB color Strings in addition to the prior basic domain. A bounded acquisition-time plan prepares foreground/default and declared pairs, with stable physical reuse and deterministic degradation. Existing calls, reverse video, grapheme footprint and lifecycle remain supported. Color rendering does not allocate new pairs during drawing. Unknown or insufficiently established native profiles degrade conservatively; the system terminal palette is not assumed to be the nominal palette in every emulator.

The shared private Colors policy, existing Screen ABI and generic FFM route support the implementation. UI presenters expose explicit extendedColors opt-in and the reusable Terminal.colorPairs query. The editor example and interactive Test Tool consume the extended palette; old structural Screens and default automatic styles remain compatible. The merged PR's 52 changed paths contain no production Java changes, new native adapter or provider, or native reachability metadata change. Existing Style/StyledText contracts remain separate.

Pinned product references:

- [Screen specification](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/spec/io/TERMINAL.md) and [UI specification](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/spec/ui/WIDGETS.md).
- [Terminal guide](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/docs/guide/library/terminal.md), [Test Tool guide](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/docs/guide/tools/test-tool.md), [runnable extended colors example](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/protos/examples/terminal/extended-colors.protos) and [tutorial](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/protos/tutorials/19-terminal-and-ui/10-extended-colors.protos).
- [Implementation changelog](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/CHANGELOG.md) and [specification changelog](https://github.com/guillermomolina/protos/blob/7bb50feb9d0c1494f3f642ad8b092cbdaa63f9e9/spec/PROTOS_SPEC_CHANGELOG.md).

## Local validation reported by the maintainer

| Check | Result |
|---|---|
| Initial focused Python regressions | 163/163 PASS |
| Focused JVM JUnit | 19/19 PASS |
| Screen import contract | 9/9 PASS |
| UI conformance | 258/258 PASS |
| Isolated terminfo compilation and native capability query | 10/10 each |
| JVM physical color PTY matrix | 10/10 PASS |
| JVM PTY regression matrix | 31/31 PASS |
| Native physical color PTY matrix | 10/10 PASS |
| Native PTY regression matrix | 31/31 PASS |
| Final local make check-all | Exit 0; reported core corpus 1617/1617 |

The ten controlled physical profiles are vt100, xterm, xterm-limited, xterm-16color, xterm-256color, xterm-direct, xterm-direct16, xterm-direct256, xterm-88color and xterm-256color-colon. Actual SGR rendition was observed by the shared harness, not inferred only from terminfo or successful initialization. Regression matrices include Screen, ignored WINCH, missing TTY, unsupported mouse, UI and 25 Test Tool scenarios, plus the no-TTY Test Tool route. Both planes report pause/resume, inspection, interruption and drain PASS. The exact local output and capture directories were reported under target/i214-diagnostics; these local logs are not attached to this durable record.

After the real-emulator example/editor/Test Tool commands were provided, the maintainer summarized the results as "todos los tests pasan". This is an overall human acceptance report, not a separately recorded Konsole/tmux environment or an individual physical mouse/key/visual observation. Do not equate the controlled PTY matrix with a pixel-level visual comparison, or claim a verified direct-RGB system profile from the summary. No new performance claim is made.

## CI failure and recovery

[Initial failed run 49284471603](https://github.com/guillermomolina/protos/actions/runs/49284471603/job/151635527343) stopped before compilation: aggregate test expectations still counted 153 cases instead of 163. Local orchestration reproduction also revealed a temporary-directory isolation violation when TMPDIR was inside the checkout; removing that override recovered the isolation tests. Two remaining plan tests exposed an inventory order mismatch: the ten I214 Screen scenarios were registered before the historical unsupported-mouse case. The substantive correction reconciles the aggregate/interoperability cardinalities and runner registration order, preserving strict inventory equality, every scenario and all acceptance requirements. No product implementation correction was needed for these CI failures.

## Remote exhaustive evidence and GITHUB034

- [Prospective FULL run 49287309212, attempt 1](https://github.com/guillermomolina/protos/actions/runs/49287309212): successful [protos-pr-validation aggregate job 151651954295](https://github.com/guillermomolina/protos/actions/runs/49287309212/job/151651954295), bound to prospective validated commit and tree above. All 30 returned check runs for the substantive head concluded success, including Screen foreign partition, JVM/Native interoperability, Native regressions, compilerability and Protos/Java test shards.
- FULL aggregate artifact ID 16753051395; digest `sha256:472d98b875224b496aa71c2f2311132806ae40cdb74b9f9b8e8b6fd53389cff4`.
- [Strict protos-pr-exhaustive job 151652817095](https://github.com/guillermomolina/protos/actions/runs/49289422129/job/151652817095) succeeded on finalized head. Its evidence.py accept output recorded verdict ACCEPTED, FULL run and artifact identities, exact base, substantive and finalized heads, validated commit and identical tree. Acceptance run 49289422129, attempt 1; acceptance artifact 16752866810. The finalized candidate did not rerun the full suite.
- Integration is independently confirmed by the PR merge state and main ref. The integrated revision is not the prospectively validated commit; their trees are equal.

## Coordination and remaining integration

I214 delivers the independently ratified Screen and existing-UI capability. The maintainer reports all tests passing and the PR merged, and requests prompt issue reconciliation. I213 #1513 owns the actual reusable desktop integration (including horizontal/vertical tabs, mosaic/cascade, modal, scrollbars and splitter); its desktopOn is not present at this integrated revision. TOOL020 #1514 owns the downstream ProtosEdit application. Carry the explicit extended-color plan and opt-in into those existing work items and their visual acceptance; do not create a new prerequisite for I213 or claim that I214 delivers the desktop application. I212's separately recorded physical input acceptance detail is not settled by the I214 color matrices. No new design selection is inferred.
