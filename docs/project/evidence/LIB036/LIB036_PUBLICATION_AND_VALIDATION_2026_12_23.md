# LIB036 — Publication and validation

Date: 2026-12-23. Historical, non-normative implementation evidence.

## Publication identity

- [LIB036 #1555](https://github.com/protoslang/protos/issues/1555), closed by the merge.
- [PR #1618](https://github.com/protoslang/protos/pull/1618), merged 2026-12-23 11:22:53 UTC.
- PROTOS_REVISION: `737025976d3955ed5724f87769e3e4ee2033785e`.
- Implementation `0.4.329-SNAPSHOT`; specification `0.1.535`.
- Base: `202fa69e77c2ac596faeab41053704d3f721600c`.
- Substantive head: `f85d5107f292c20553fae993ece066087d58e21b`.
- Finalized PR head: `c62bd47ca08da6f4d9f4fa6f6bf9ea94a268c751`. Its tree, `143d7293804992b5f985045ce9d89935d41c54cb`, equals the tree of the integrated revision.

## Owner decisions

The owner selected these on 2026-12-23, before implementation. They are recorded in the [decision comment](https://github.com/protoslang/protos/issues/1555#issuecomment-7988762618).

1. Ctrl+letter input is a separate opt-in, `Screen.openControlling(controlKeys: true)`. Folding it into `editingKeys` was rejected because existing programs would change.
2. `ctrlA` through `ctrlZ` are admitted except C, H, I, J and M. Suspension and output flow control are disabled while such a Screen is open.
3. Modern titled overlays get a top and right inset, omitted when space is short.

## Delivered scope

- `shiftUp`, `shiftDown`, `shiftPageUp` and `shiftPageDown` under `editingKeys: true`; they extend the selection of rich editors and keep the desired column. A rich TextBox does not consume them.
- `controlKeys: true` on `Screen.openControlling`, and the same names in `MenuItem(key:)`, shown as `Ctrl+Z`.
- One blank row below the title and one blank column before the right border in modern titled overlays, FileChooser included.

The public contract is in `spec/io/TERMINAL.md` §1, §2.2 and §7.2, and `spec/ui/WIDGETS.md` §3.9, §14.6, §14.8, §17.2 and §17.3. No production Java or Native Image metadata changed.

## Finding: Ctrl+Z never reached the program

The Screen uses the curses `cbreak` mode, which leaves terminal signals and flow control active. Ctrl+Z therefore suspended the process, and Ctrl+S and Ctrl+Q were taken by flow control, so admitting the names in `MenuItem` alone would not have worked.

With `controlKeys: true` the backend clears only the suspension character and the `IXON` flag, reads the mode back to confirm it, and records it as the curses program mode. `endwin` restores the original mode. Ctrl+C keeps interrupting. The change goes through the variadic `ioctl` signature already registered for Native Image; `tcsetattr` would have needed a new registration.

## Validation

| Check | Result |
|---|---|
| `ProtosTerminalPrivateSourcesTest` | 8 passed |
| `make test-protos-lib LIB=ui` | 800 passed, 0 failed |
| `make test-protos-lib LIB=terminal` | 10 passed, 0 failed |
| `make test-protos-foreign` | Passed. The pseudo-terminal scenario received the four shifted keys, Ctrl+Z, Ctrl+Y, Ctrl+S and Ctrl+Q, and checked that terminal attributes were restored |
| `make check-all` | Passed; Protos suite 1,628 passed, 0 failed |
| [FULL CI 51316200576](https://github.com/protoslang/protos/actions/runs/51316200576) | 33/33 jobs on the substantive head, attempt 1; [protos-pr-validation](https://github.com/protoslang/protos/actions/runs/51316200576/job/158539049909) |
| [Acceptance 51319807649](https://github.com/protoslang/protos/actions/runs/51319807649) | [protos-pr-exhaustive](https://github.com/protoslang/protos/actions/runs/51319807649/job/158540036078) successful on the finalized head |

The maintainer ran the local checks before the branch was rebased onto the final base; FULL CI covers the rebased head. The first local UI run was aborted because a new test returned a value the test tool cannot transfer. The test was corrected and the suite was run again; library code did not change.

## Limitations

- No physical Konsole acceptance is claimed. Real-terminal evidence comes from the pseudo-terminal harness.
- Some terminals keep Shift+PageUp and Shift+PageDown for their own scrollback, and a multiplexer may keep its prefix key.
- Ctrl+Shift+letter is not distinguishable from Ctrl+letter.

## Closure boundaries

LIB036 is complete. ProtosEdit adoption belongs to TOOL022 ([#1547](https://github.com/protoslang/protos/issues/1547)), which stays open and is no longer blocked by LIB036.
