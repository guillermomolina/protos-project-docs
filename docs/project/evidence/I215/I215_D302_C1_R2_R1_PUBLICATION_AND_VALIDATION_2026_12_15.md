# I215 — Reusable terminal widgets: publication and validation

Date: 2026-12-15 (UTC). Non-normative, revision-bound implementation evidence.

## Authority and integration

- [I215 #1533](https://github.com/guillermomolina/protos/issues/1533), [D302 #1530](https://github.com/guillermomolina/protos/issues/1530), [ratified D302-C1-R2-R1](https://github.com/guillermomolina/protos-project-docs/blob/6836879d69da7b4d76f4d7fbaf729aefc9b5868e/docs/project/decisions/language/D302_C1_R2_R1_REUSABLE_TERMINAL_WIDGETS_RATIFIED_2026_12_15.md), and [decision-to-implementation handoff](https://github.com/guillermomolina/protos-project-docs/blob/b6f1d290d6ce76f79da0612ad22678a736fd95ec/docs/project/evidence/D302/D302_C1_R2_R1_CLOSURE_AND_I215_HANDOFF_2026_12_15.md).
- [PR #1535](https://github.com/guillermomolina/protos/pull/1535) merged 2026-12-15 16:56:39 UTC. PROTOS_REVISION: [cea1864f6fe074290f05809a879826ac1cd8c483](https://github.com/guillermomolina/protos/commit/cea1864f6fe074290f05809a879826ac1cd8c483). Implementation version `0.4.297-SNAPSHOT`; specification revision `0.1.531`. This is integration, not a release claim.
- Base: `aea615670e90a4367202c060276f34240d24eeee`; initial substantive commit: `f263359e38d0663b3d3e15e3300c482724a456c1`; corrected substantive head: `8cfd997b157c28ff81ec60ebc36527526be0fd7d`; finalized head: `596977f382cd77e293641a468c5b5838beca3196`; prospective validated commit: `e96ade85621bbebb4c4102c85651f45588072c7d`.
- Validated, finalized and integrated tree: `90e02b5e27984a705135a3cddc81acd690da6a95`. TREE_EQUALITY=PASS, verified against GitHub commit objects and the strict acceptance job's evidence output.

## Published scope and visual reconciliation

Ordinary ListBox, ComboBox, RadioGroup and Separator join the existing modal, regional and desktop presentations. Frozen item snapshots preserve exact values and separate selection from activation. ComboBox preview is presentation-local and does not commit on cancellation. TextBox preserves exact Strings and edits complete graphemes, with reversible display-only escaping of unsafe or unsupported text. FileChooser is a composed desktop-overlay root, retains its actual five ordinary controls, accepts explicit directory observations and emits snapshot-bound Path intents. It acquires no Filesystem or Screen authority, opens no file and grants no overwrite permission. Observation and Name limits, including the approved final-slash byte exception, remain those of the selected contract.

Modern rendering incorporates the accepted visual refinements: distinct editable and noneditable value faces, labels on the enclosing surface, no generated TextBox brackets, complete button faces, continuous overlay frame/content backgrounds, compact three-cell Up face, inset footer controls and a titled About overlay. Plain retains explicit textual state indicators; modern does not guarantee distinction when physical styles collapse. The shared EditorView bottom row contains adaptive exact position/status and horizontal track; eligible floating windows have a resize grip. Existing Screen, standalone editorOn, Core and authority contracts remain unchanged. The merged PR has 73 changed paths and no production Java changes.

The Log Viewer now adapts its visible page to terminal height, retains the same scroll range on resize and clamps the offset. Desktop and Log Viewer redraw after events rather than on idle polls. Tutorials 10-terminal-desktop, 11-scrollable-content, 12-selection-form and 13-file-chooser are autonomous SOURCE programs; they do not escape the direct-file import root. These example corrections do not change the importer's authority. The four lessons and corresponding examples are teaching implementations, not new public infrastructure.

Pinned product references: [WIDGETS specification](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/spec/ui/WIDGETS.md), [UI guide](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/docs/guide/library/ui.md), [terminal guide](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/docs/guide/library/terminal.md), [examples](https://github.com/guillermomolina/protos/tree/cea1864f6fe074290f05809a879826ac1cd8c483/protos/examples/ui), [tutorials](https://github.com/guillermomolina/protos/tree/cea1864f6fe074290f05809a879826ac1cd8c483/protos/tutorials/19-terminal-and-ui), [implementation changelog](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/CHANGELOG.md), [specification changelog](https://github.com/guillermomolina/protos/blob/cea1864f6fe074290f05809a879826ac1cd8c483/spec/PROTOS_SPEC_CHANGELOG.md).

## Maintainer-reported local acceptance

| Check | Result |
| --- | --- |
| UI conformance | 650/650 PASS; final 22 groups, each at most 50 cases |
| Interactive Test Tool Java | 12/12 PASS |
| Affected functional regressions | 301 PASS; two bind-mount admission cases skipped because required mounts were not permitted |
| Python PTY harness | 108/108 PASS |
| JVM physical terminal scenarios | 62/62 cumulatively PASS; six affected scenarios replayed after the last harness correction |
| Native physical terminal scenarios | 62/62 PASS; exact Native artifact identity retained for replay |
| Konsole manual execution | Desktop, adaptive Log Viewer, Selection Form, FileChooser and four standalone lessons accepted; observed termios restoration PASS |
| Initial local make check-all | PASS, maintainer summary |
| Corrective focal Java | 171/171 PASS (149 learning materials, 12 progress grouping, 10 repository corpus plans) |

Local evidence directories include `target/i215-validation/13D1/run-WjUfnQnD`, `13E`, `13E1` and `14B/run-V0PeOn2q` under the same validation root. Local logs are not attached to this record. The original physical harness exposed a race between stage markers and delayed PTY bytes; the correction waits for the controlled physical frame completion, preserving all assertions. The maintainer confirmed the corrected Log Viewer and four tutorial executions; the FileChooser reported an accepted relative Path without opening it. Plain and keyboard-only manual variants were not separately reported. No quantitative rendering performance improvement or universal terminal compatibility is claimed. The last corrective local check-all output was not separately supplied; the exact prospective corrected candidate subsequently passed FULL CI.

## CI failure and recovery

[Initial FULL run 49582508192](https://github.com/guillermomolina/protos/actions/runs/49582508192) failed in two Java partitions. Four explicitly interactive examples/tutorials were mistakenly discovered by the headless print-output harness; the correction classifies those exact paths and adds missing-authority negative checks. The progress grouping contract also rejected PresentationTest (77 cases); DesktopInteractionTest (73) exceeded the same maximum. The correction moves 27 and 33 cases respectively into registered regional/desktop control groups while retaining all 150 original cases and their assertions. The final groups contain 50, 27, 40 and 33 cases. Repository ownership was then validated through its actual JUnit harness, rather than the direct Test Tool file selector. No production correction was required for these CI failures.

## Remote exhaustive evidence and GITHUB034

- [Prospective FULL run 49591111347, attempt 1](https://github.com/guillermomolina/protos/actions/runs/49591111347): all 33 jobs successful, including [protos-pr-validation aggregate job 152717946038](https://github.com/guillermomolina/protos/actions/runs/49591111347/job/152717946038), compilerability, Java serial/parallel, Protos core/library shards, foreign Screen and Test Tool, Native Image/regressions and JVM/Native Wayland interoperability. Aggregate identity explicitly records `full:true`, prospective mode, validated commit/tree and `0.4.297-SNAPSHOT`.
- FULL artifact ID `16904734308`; digest `sha256:0031cb22b4f5ca0d5357ede56261bac3f52ed38c9ca4180f79d43018227a5c7e`.
- [Strict acceptance run 49595704836, attempt 1](https://github.com/guillermomolina/protos/actions/runs/49595704836/job/152725129778): `protos-pr-exhaustive` succeeded; evidence.py accept reported verdict ACCEPTED and bound the exact FULL run, artifact, base, substantive head, validated commit and finalized head to the same tree. Finalized acceptance did not rerun tests. The integrated revision is distinct from the validated commit; their trees are equal.

## Closure and downstream boundary

I215 was automatically closed as completed at 16:56:41 UTC. [Project status sync run 49595875176](https://github.com/guillermomolina/protos/actions/runs/49595875176) confirms closed-structure intake PASS and Project #1 status Done for #1533. Direct Work queue view verification was explicitly unavailable to the Project token. D302 remains closed; this implementation record records the published visual refinements and owner acceptance without manufacturing a new decision approval. TOOL020 #1514 retains its separate downstream application scope; I215 does not deliver ProtosEdit adoption or settle PERF081 performance work. No new dependency or issue is inferred.
