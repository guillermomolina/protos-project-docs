# I212 — D300-C1-R2 terminal input publication and validation

Date: 2026-12-14 (UTC). This is non-normative publication evidence.

## Authority and immutable identities

- [I212 #1512](https://github.com/guillermomolina/protos/issues/1512), [D300 #1511](https://github.com/guillermomolina/protos/issues/1511), [selected D300-C1-R2](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/decisions/language/D300_C1_R2_TERMINAL_DESKTOP_SELECTED_2026_12_14.md), [final invariant audit](https://github.com/guillermomolina/protos-project-docs/blob/8339d0e9671078c24d92463d2a60ab1a39acb9c0/docs/project/evidence/D300/D300_C1_R2_FINAL_INVARIANT_AUDIT_2026_12_14.md).
- [PR #1516](https://github.com/guillermomolina/protos/pull/1516), merged 2026-12-14 05:01:11 UTC.
- Base: `792fc6f437647936f772c2f1690d9485f71de00c`; substantive commit: `28ec22137d225a49c2739197611192ee9d4c49b5`; finalized PR head: `957c16d63fe8cf3bf84595cf666d0dc15a12397d`.
- PROTOS_REVISION: [f40ebca19777d39e2c550cb4f530dd43437a98a3](https://github.com/guillermomolina/protos/commit/f40ebca19777d39e2c550cb4f530dd43437a98a3), implementation `0.4.290-SNAPSHOT`, global specification `0.1.528`.
- Validated synthetic merge: [cf1e503cf4e5063215d9096a68c3df6e8a62b76e](https://github.com/guillermomolina/protos/commit/cf1e503cf4e5063215d9096a68c3df6e8a62b76e). API re-read confirms its parents are the base and finalized PR head; its tree and the integrated tree are both `e1896c4722ef014209e01b8f633faf48856447a3` (TREE_EQUALITY=PASS).

## Published scope

The existing Screen owns explicit, independent opt-in `mouse: "drag"` and `keys: "desktop"` profiles. Desktop extends editing with native-recognized f1–f12 and backTab. Drag accepts identified left/middle/right SGR button motion in the existing frozen eight-slot mouse event; no hover, synthesized gestures, generic keyboard modifiers, raw key decoder or implicit downgrade. The implementation uses the existing Screen-owned controlling-terminal output and authorized FFI route to establish 1002 with SGR 1006 and retire it before remaining restoration. Defaults and existing custody remain unchanged. No production Java, provider, or Native Image reachability metadata change was reported or included in the substantive changed-path set.

Pinned [normative Screen owner](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/spec/io/TERMINAL.md), [public guide](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/docs/guide/library/terminal.md), [tutorial](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/protos/tutorials/19-terminal-and-ui/README.md), [desktop input example](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/protos/examples/terminal/desktop-input.protos), [implementation changelog](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/CHANGELOG.md), [specification changelog](https://github.com/guillermomolina/protos/blob/f40ebca19777d39e2c550cb4f530dd43437a98a3/spec/PROTOS_SPEC_CHANGELOG.md).

## Local evidence (maintainer-reported)

- Private JVM focal tests: 16/16; terminal public library corpus: 7/7.
- Real PTY JVM: Screen, ignored WINCH, unsupported mouse, cooperative drag interruption: 4/4 PASS after rerun. Initial interruption assertion failed although the final captured terminal output contained the expected explicit disable; no production fix was made, and five repeated JVM interruption runs passed. The initial assertion failure's exact cause is unproven.
- Native build and distribution PASS; identical four Native PTY scenarios 4/4 PASS.
- Konsole 26.12.0, KDE Wayland, TERM=xterm-256color, kmous=ESC[<, XM=ESC[?1006;1000%?%p1%{1}%=%th%el%;. Normal exit 0 and termios restoration PASS; direct SIGINT via timeout --foreground --preserve-status --signal=INT returned 130 and termios restoration PASS. An earlier Ctrl+C attempt returned 0 and was inconclusive.
- Physical button-motion, function-key/BackTab, modifier and resize observations in the real emulator were not explicitly reported; do not mark those manual checks PASS. No second emulator was installed (NOT_AVAILABLE). PTY tests establish injected event handling and emitted modes, not physical hardware delivery.
- Final `make check-all` in the devcontainer returned 0; Protos core corpus 1617/1617. Staged diff whitespace check reported clean. Earlier host check failed because Maven was absent; the devcontainer check superseded it.

## Remote exhaustive evidence and GITHUB034

[CI run 49212848910, attempt 2](https://github.com/guillermomolina/protos/actions/runs/49212848910/attempts/2) completed successfully, 31/31 jobs successful including [required aggregate 151407322179](https://github.com/guillermomolina/protos/actions/runs/49212848910/job/151407322179), completed at 05:01:08 UTC, before integration. Aggregate artifact ID 16718996258. The verified aggregate accepted the mandatory dependency and coverage inventory. The attempt-2 API includes reused successful jobs from attempt 1; do not claim a fresh execution of every job. Validation evidence is bound to the synthetic merge above, not relabeled as the integrated commit.

Historical infrastructure observations: initial unfinalized [CI 49211705210](https://github.com/guillermomolina/protos/actions/runs/49211705210) failed at metadata verification while [coordinator 49211712646](https://github.com/guillermomolina/protos/actions/runs/49211712646) failed at startup. [Manual coordinator 49212779365](https://github.com/guillermomolina/protos/actions/runs/49212779365) succeeded, producing the bot finalization commit; the subsequent automatic event also succeeded. Finalized CI attempt 1 had a single failed job, [151397366286](https://github.com/guillermomolina/protos/actions/runs/49212848910/job/151397366286), before tests at the signed artifact URL request (ECONNRESET). Attempt 2 recovered the required acceptance. No product regression or permanent artifact-transport fix is established by this recovery.

## Coordination boundary

The owner reports the PR merged and the product integration is independently verified. Real-emulator lifecycle evidence is present; explicit physical-event observations remain an unconfirmed manual acceptance detail. The second emulator is unavailable. I213 #1513 owns reusable desktop widgets and editor views; TOOL020 #1514 owns the downstream multi-document application. Neither is delivered by I212. No new design approval or application feature is inferred.
