# BUG072 — Mouse reporting kept enabled across drag presentations: publication and closure

Historical, non-normative implementation evidence for [BUG072 #1753](https://github.com/protoslang/protos/issues/1753).

## Publication

- [PR #1762](https://github.com/protoslang/protos/pull/1762): merged 2026-12-25 16:46:15 UTC.
- Baseline: [`fd44c2151c6a8eff5cead26c78cbe3d384c716af`](https://github.com/protoslang/protos/commit/fd44c2151c6a8eff5cead26c78cbe3d384c716af).
- Substantive commit and validated head: [`8518eeed04678ae399d9e2f6b5cb342c264ca23b`](https://github.com/protoslang/protos/commit/8518eeed04678ae399d9e2f6b5cb342c264ca23b).
- Finalized head: [`69cdc21aac8f51cc4dcaee27861a254573e20421`](https://github.com/protoslang/protos/commit/69cdc21aac8f51cc4dcaee27861a254573e20421).
- Integrated revision: [`289c4e5aef8d339bbe9f9929c593e8f0c5b9a161`](https://github.com/protoslang/protos/commit/289c4e5aef8d339bbe9f9929c593e8f0c5b9a161), 0.4.383-SNAPSHOT. Its tree, `62c4068ee813b8a43886d1deabc4c18d97069553`, is identical to the finalized head's tree.

## Cause and repair

With `mouse: "drag"`, every `present()` sent `ESC[?1000l ESC[?1002h`. The first sequence disables mouse reporting, even while a button is held.

By reading the xterm.js source shipped with the VS Code server, `?1000l` selects the protocol `NONE` and clears the pending `mouseup` listener. `?1002h` alone keeps it. A program that repaints between press and release therefore lost the release.

- Acquisition and `present()` now send only `ESC[?1002h`, which replaces the previous tracking mode. The change is one constant in `protos/lib/terminal/screen/internal/Abi.protos`.
- The close sequence did not change.
- No normative text, public API or production Java changed: `spec/io/TERMINAL.md` §9 already required reporting to stay established across presentations. The terminal guide already described that behavior.

## Regression coverage

The pseudoterminal harness writes button releases itself, so it cannot observe a terminal that forgets one. It now inspects the emitted sequences instead, and fails if a mouse mode is disabled:

- in the Screen scenario, from acquisition until just before close, including a forced redraw and a resize; and
- in the desktop scenarios, at each check of the drag profile.

Two unit tests cover this check. Existing expected sequences were updated.

## Validation

- `dist/test_external_foreign_providers.py`, run by the maintainer: all terminal and desktop cases passed, including `LIB032_SCREEN_PTY`, `I213_DESKTOP_PTY` and `I211_STANDALONE_DRAG_SIGNAL`. `I205_CLIPBOARD_COMPOSITOR` was unsupported because `sway`, `wl-copy` and `wl-paste` were not installed.
- `make check-all`, run by the maintainer: PASS, including 1,632 Protos tests.
- [FULL CI 51814630507](https://github.com/protoslang/protos/actions/runs/51814630507), attempt 1, on the validated head: success, 34 of 34 jobs.
- [Exhaustive acceptance 51816697190](https://github.com/protoslang/protos/actions/runs/51816697190), attempt 1, on the finalized head: success.

## Acceptance criteria

| Criterion | Result |
|---|---|
| No presentation disables mouse reporting between acquisition and close | Met |
| A regression test fails if reporting is disabled between a press and its release | Met |
| Drag, press, release and wheel events, and restoration on close, still work after a refresh, a forced redraw and a resize | Met on a pseudoterminal |
| Manual check of `bin/pedit` in the VS Code terminal and in Konsole | Met: the maintainer reported that it works, without separate results per terminal |
| Focal tests and `make check-all` pass | Met |

## Limits

- The lost release was inferred from the xterm.js source and from the reported difference between `--mouse=drag` and `--mouse=buttons`; it was not captured.
- The manual check has no recorded log, terminal versions or executable version.
