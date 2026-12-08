# I198 / D285-B1-R1 — Deadline-preserving terminal mouse input: implementation and closure

Date: 2026-12-08. Historical, non-normative implementation and acceptance evidence.

## Authority and publication

- [D285 #1392](https://github.com/guillermomolina/protos/issues/1392): exact owner selection of B1-R1, recorded in the [selected contract](../../decisions/language/D285_B1_R1_SGR_MOUSE_PAYLOAD_SELECTED_2026_12_08.md) and [approval/invariant-delta and native feasibility evidence](../D285/D285_B1_R1_NATIVE_MOUSE_DEADLINE_AND_OWNER_APPROVAL_2026_12_08.md). Original B1 remains historical; its internal native decoding strategy is superseded.
- [I198 #1401](https://github.com/guillermomolina/protos/issues/1401), [PR #1421](https://github.com/guillermomolina/protos/pull/1421), merged into main on 2026-12-08 at 07:23:11 UTC.
- PROTOS_REVISION: [a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29](https://github.com/guillermomolina/protos/commit/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29). Final PR head: `669c7f5caab0b06563b6dc75c0e0348bed4cc56c`. Published and final PR head Git trees are identical: `60328734753d5b222e3a9e2bbd045c332f5fd6f7` (GitHub commit metadata); the published revision is on main. The separately tested synthetic merge SHA was not independently established here.
- The merged delta comprises 20 files, 1,301 insertions and 42 deletions; no production Java or C changes. Development cycle remains 0.4.286-SNAPSHOT; no public release claimed.

## Published contract and implementation

The exact-revision [normative TERMINAL.md](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/spec/io/TERMINAL.md), [guide](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/docs/guide/library/terminal.md), [specification fragment](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/spec/changelog/pending/D285-B1-R1.md) and [implementation fragment](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/changelog/pending/I198.md) publish the additive approved behavior together.

`Screen.openControlling(mouse: "buttons")` requests elementary mouse input. Default `"none"` preserves existing input. Fresh frozen transferable eight-slot events report press/release, vertical scrolling, zero-based cell coordinates and event modifiers; unknown release identity and scrolling use null button. Invalid coordinates are discarded; unsupported explicit capture fails, not silently downgraded. Existing keyboard, resize, presentation, ownership, error and close semantics remain.

[Mouse.protos](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/protos/lib/terminal/screen/internal/Mouse.protos), [MouseAbi.protos](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/protos/lib/terminal/screen/internal/MouseAbi.protos) and [Resources.protos](https://github.com/guillermomolina/protos/blob/a3dcef59c70ba7433fbdda4ec884ab90c5a3fe29/protos/lib/terminal/screen/internal/Resources.protos) retain ncurses input/rendering and activation/deactivation through existing generic FFM. Route the recognized SGR prefix as an unused private key and decode only its payload incrementally in Protos, preserving bounded partial state across calls and the single monotonic deadline. Before complete prefix recognition, existing escape disambiguation is unchanged. No general escape decoder, X10 fallback, native mouse payload read, new provider, thread or event loop. Restore owned mouse configuration with existing cleanup rules.

The published specification matches the selected event vocabulary, admission, deadline, geometry, and restoration delta; no identified change to the previously approved invariants. The prior comparative native probe is narrow feasibility evidence, not product acceptance. Earlier incomplete cross-domain reading remains disclosed; no new exhaustive cross-domain audit is claimed.

## Local validation (maintainer-reported logs)

- Initial private JUnit run: five of six methods passed; mouse case 13 failed. Corrected contextual else syntax only in tests; the mouse method then passed all 41 private cases. Existing private Screen methods and Unicode conformance passed.
- Initial public terminal suite: two new cases infrastructure-aborted with NonTransferableValue. Explicit null results in those test bodies corrected the transfer issue; final 5/5 PASS. No production changes for either test correction.
- Extracted portable JVM distribution: build PASS, denied, no TTY, real PTY, incompatible mouse mode, ignored SIGWINCH and active host handler all 6/6 PASS. All eight fragmented-report stages (zero/100 ms) passed in the three real PTY runs; suffix withheld until return, recovery, rendering, resize, mouse activation/deactivation and default reopen exercised. No harness problems.
- Extracted Native development distribution: build and ELF admission PASS; six terminal acceptance checks PASS (denied, no TTY, PTY, unsupported, ignored WINCH, active host handler). No bundled ncurses or ncurses DT_NEEDED. Local archive SHA-256 `a1f03c965f83af83c4aee7fb0464dd66da0b27ccf155a06dd9c6da5d85635761`. Native focal marker I198_TERMINAL_NATIVE_FOCAL=PASS.
- Final `git diff --check` and `make check-all JAVA_TEST_JOBS=6 PROTOS_TEST_JOBS=8`: PASS, 1,614/1,614 Core Protos cases, exit 0, elapsed 4:28.74. Local evidence precedes final PR head; not asserted as independently repeated on that SHA. No benchmark performed.

## Exact-candidate remote evidence

[CI run 48006894521](https://github.com/guillermomolina/protos/actions/runs/48006894521), pull_request event associated with the final head above: completed successfully, all 20 jobs green, including protos-pr-exhaustive, compilerability, native-image, protos-foreign, Java serial and all four Java parallel shards, both plans, two Core and six library shards. The required aggregate and all 19 other checks are independently confirmed successful by GitHub job and check-run metadata. The published tree matches the final PR head tree. No remote individual test-count claim is made from job status alone.

## Closure

D285-B1-R1 is normatively published; I198 is implemented and merged with exhaustive remote acceptance. No remaining in-scope defect identified. Motion/hover/drag, horizontal wheel, click synthesis, dynamic capture, device identity and asynchronous input remain deferred. No broader terminal portability or public release claimed. LIB032, LIB034 and other previously completed work remain independent. Project dashboard projection not independently verified. Bounded direct project-docs publication explicitly authorized by the owner; live Issue closure is separate.
