# TOOL022 — ProtosEdit 0.4.1 publication and validation (2026-12-23)

## Authority and publication identity

- [TOOL022 #1547](https://github.com/protoslang/protos/issues/1547): adoption in ProtosEdit of the reusable terminal contracts delivered by [I216 #1540](https://github.com/protoslang/protos/issues/1540), [LIB035 #1551](https://github.com/protoslang/protos/issues/1551) and [LIB036 #1555](https://github.com/protoslang/protos/issues/1555).
- Application baseline: `7698b4f321d1681c2bddf056ab34941b81ae5808` (0.3.0).
- Partial delivery: [f8dceb3c056a716a3a151a14c073a3166a497801](https://github.com/protoslang/protos-tools/commit/f8dceb3c056a716a3a151a14c073a3166a497801) (0.4.0, 2026-12-18).
- Final delivery: [44e85cdda689a393db971021c155a85f5d05897d](https://github.com/protoslang/protos-tools/commit/44e85cdda689a393db971021c155a85f5d05897d) (0.4.1), tree `f853ed3eb5d9920bf10489e23646ca6a1506c82d`, parent `81713bf4246faafce8271af1c9f8f00adc10476e`. Pushed by the maintainer directly to main: 13 files, 336 additions, 48 deletions.
- Lock resolution-input SHA-256: `b8c50816bf827507a67c967128ebd70e5bd90d84b6f8e3c55e1c5b44cfd5471b`, recomputed from the 0.4.1 manifest identity and equal to the published lock.
- Minimum runtime: Protos 0.4.329-SNAPSHOT at `737025976d3955ed5724f87769e3e4ee2033785e`.
- Validated runtime: Native Protos 0.4.333-SNAPSHOT at `9008e3af1dfd2ef2c46e8b5b6d0448a42ba8674a`, clean source.
- Source publication on main. No Git tag, GitHub Release or separate binary is claimed.

## Delivered scope

- **0.4.0:** I216 editing, caret, search history, chooser location, timed activation and recoverable Save As; LIB035 dialogs; single Replace dialog and Replace All, optionally limited to the selection.
- **0.4.1:** Shift+Up/Down and Shift+PageUp/PageDown selection, Ctrl+Z/Ctrl+Y for Undo/Redo, and the LIB036 overlay inset.
- **0.4.1 correction:** 0.4.0 was published with the 0.3.0 lock, and Protos refused to start it. The 0.4.1 lock matches its manifest.

All application functionality is ordinary Protos. No production Java and no normative specification change.

## Maintainer-reported validation

| Check | Result |
| --- | --- |
| Application tests | 290/290 PASS |
| Terminal observer | 67/67 PASS |
| Final complete Native PTY | 66/67 PASS, 1 FAIL (29), zero skipped/not run |
| TOOL022 scenarios 49–67 | 19/19 PASS |
| Real Wayland clipboard, scenario 26 | PASS |
| Timed double click, scenario 59 | PASS |
| Manual Konsole acceptance | PASS |
| `make check-all` | FAIL (scenario 29) |

Final local run, not uploaded: `results/local/validation/editor-pty-native-20261223-145646`. The automated checks ran before the version, lock and changelog were finalized and were not repeated afterwards. After those checks, only the version, lock, changelog and documentation changed.

## Accepted limitation

[PERF081 #1531](https://github.com/protoslang/protos/issues/1531) remains open. In the final run, scenario 29 did not reach initial readiness within 60 seconds on its single-line 1 MiB file. The process was killed and termios was not restored. Scenario 30 passed, reaching readiness in 52.4 seconds.

An earlier complete run the same day (`editor-pty-native-20261223-142431`) passed both, at 58.5 and 57.6 seconds. Those passes are close to the limit and do not show that PERF081 is resolved.

The owner explicitly approved publishing 0.4.1 with the scenario 29 failure. The approval covers this version only and does not waive PERF081. No timeout, assertion or scenario was relaxed or removed for it.
