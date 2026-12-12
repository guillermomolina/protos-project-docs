# I208 / D294-C1-R3 and R4 — Reusable editor: merge and validation

Date: 2026-12-12. Historical, non-normative implementation evidence.

## Publication identity

- Owning issue: [I208 #1464](https://github.com/guillermomolina/protos/issues/1464), closed as completed on merge of [PR #1482](https://github.com/guillermomolina/protos/pull/1482) at 19:31:07 UTC.
- Published revision: [506a12257ce8afa541cfd869ef08dd9080b3a2a2](https://github.com/guillermomolina/protos/commit/506a12257ce8afa541cfd869ef08dd9080b3a2a2); PR head: `a339a3f360cf54766fc04d4690b138fe273fd16e`.
- Selected scope: D294-C1-R3 clauses 1–2 and R4. D294's later application-specific reconsideration does not reopen these library contracts.
- Development version: 0.4.287-SNAPSHOT; implementation and specification pending fragments retain the release-cycle policy.
- Remote acceptance: [CI run 49015117533](https://github.com/guillermomolina/protos/actions/runs/49015117533), completed successfully; all 30 returned jobs successful. Exact root-tree equality was not independently established.

## Delivered contract

- `std:text/graphemes.boundaries(text)` provides Unicode 17 extended grapheme boundaries as scalar offsets, including both endpoints. Shared canonical segmentation and generated deduplicated class tables serve the editor and terminal.
- `std:ui/editor.Editor` provides exact text, grapheme-aligned selection, monotonic content revisions, replacement and bounded inverse undo/redo history. The 1 MiB UTF-8 payload limit is inclusive.
- Immutable incremental grapheme blocks retain exact text fragments and logical terminator ranks; unaffected blocks are reused after exact segmentation-state convergence. Indexed line lookup and lazy regional projection avoid whole-document line rebuilding on each edit.
- `std:ui/terminal.editorOn(screen, editor)` borrows the caller's Screen and implements regional drawing and editing input. Canonical source highlighting is used within its published limits. The R4 `screen.textWidth(text, allowUnsupported: true)` discriminator returns null only for actual representability refusal; strict default and operational errors remain unchanged. Editing keys are opt-in.
- Normative contracts, examples, tutorials, public guides and benchmarks accompany the implementation. No production Java changes; Java changes are tests only. No standalone application, filesystem integration or bundled editor command is claimed.

Pinned sources: [graphemes](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/protos/lib/text/graphemes/module.protos), [editor](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/protos/lib/ui/editor/module.protos), [block index](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/protos/lib/text/graphemes/internal/BoundaryIndex.protos), [Screen resources](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/protos/lib/terminal/screen/internal/Resources.protos), [UI specification](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/spec/ui/WIDGETS.md), [terminal specification](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/spec/io/TERMINAL.md), [editor benchmark](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/protos/benchmarks/ui/Editor.protos), [Unicode generator](https://github.com/guillermomolina/protos/blob/506a12257ce8afa541cfd869ef08dd9080b3a2a2/tools/unicode/generate_grapheme_unicode17_data.py).

## Validation

Local results are maintainer-reported from the development container; remote merge, issue state, R4 source and CI were verified through GitHub.

| Gate | Result |
|---|---|
| Focused JUnit | 9/9; includes 766 official Unicode 17 cases |
| Public Text / UI / Terminal conformance | 56/56, 202/202, 5/5 |
| Python PTY harness | 62/62 |
| Unicode generator | Reproducible, both generated file checksums matched after relocation |
| JVM and rebuilt Native distributions | PASS |
| JVM and Native latency and stress benchmarks | PASS |
| Real PTY Screen and editor, JVM and Native | PASS |
| Native runtime compilation analysis | PASS; blocklist 0, never-part-of-compilation 0 |
| Directory-file limit | PASS, zero violating directories after generator relocation |
| Final make check-all | Exit 0; 1,617/1,617 Protos core cases; I208_FINAL_ACCEPTANCE=PASS |
| PR exhaustive CI | [30/30 returned jobs successful](https://github.com/guillermomolina/protos/actions/runs/49015117533) |

Local evidence directories: `target/i208-diagnostics/indexed-lines-validation.g91BT7`, `target/i208-diagnostics/closure.tDkRtp`, `target/i208-diagnostics/final.c2bkfa`. These are maintainer-local logs, not repository attachments. The initial UI infrastructure failure (NonTransferableValue) was resolved by ending the case with an assertion; the subsequent full UI selection passed. The first final check-all failed solely on the 31 direct files in tools; moving the generator into tools/unicode and regenerating reproducibly resolved the gate.

## Performance evidence

Single reported latency samples (milliseconds, near-1 MiB documents, not medians or universal guarantees):

| Phase | JVM ASCII | Native ASCII | JVM Unicode | Native Unicode |
|---|---:|---:|---:|---:|
| Construction | 2888 | 2181 | 2327 | 1309 |
| First draw | 219 | 19 | 13 | 4 |
| Middle insertion | 88 | 19 | 7 | 19 |
| Revision draw, middle | 95 | 23 | 19 | 5 |
| Unchanged redraw, middle | 40 | 5 | 9 | 2 |

Earlier Native samples for the corresponding ASCII first draw and middle revision draw were 3565 ms and 3389 ms; Unicode 3419 ms and 3411 ms. The final index trades additional construction work for substantially faster revision rendering. No claim of constant-time whole-string editing or additional performance target is made.

## Coordination

- I208 is completed, without an outstanding review gate.
- [I209 #1471](https://github.com/guillermomolina/protos/issues/1471): the sole unfinished I208 implementation prerequisite is satisfied, including R4. D295 remains approved; I209 can be released without changing its selected contract.
- [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465): I207 and I208 library prerequisites are complete. Remains blocked by the open application-specific [D294 #1462](https://github.com/guillermomolina/protos/issues/1462) reconsideration; no bundled command, alternative launch path or application scope has been approved here.
- Native dependency and Project-field mutation are not exposed by the available connector; this evidence does not claim their verification or mutation. Live issue state remains authoritative.
