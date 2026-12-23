# PERF081 — Long editor lines measured in batches

**Date:** 2026-12-23

**Disposition:** integrated into `main` through [PR #1631](https://github.com/protoslang/protos/pull/1631). The owner accepted this evidence, including the measurements not run (section 6), in [PERF081 #1531](https://github.com/protoslang/protos/issues/1531#issuecomment-8000398959).

## 1. Identity

| Item | PR #1631 |
|---|---|
| Integrated product | [`906351f7`](https://github.com/protoslang/protos/commit/906351f7ac887fd7b1176767ed8c51b5a78fed9b), `0.4.337-SNAPSHOT` |
| Parent on `main` | `be588f382e0eb23560b37f84ccc8418ae817507e` |
| Implementation commit | `e8dd286c9c4236eb5c7fbd52e25e7c6cc11a5cb1`, on `4584dc90edaa413f898a3b713060f9108a151cff` |
| Substantive head, after merging `main` | `fc1730168bed9a1b0d7f8b864a8216a71e3f1af3` |
| Finalized head | `eae28b5faf98c966f4041e655ef2ff2e4b167486` |
| Finalized tree, equal to the integrated tree | `7a855c52f12ac1b232e1fee4198bec12b28d436e` |
| FULL validation of the substantive head | [CI 51381722338](https://github.com/protoslang/protos/actions/runs/51381722338): 33 of 33 jobs successful |
| CI of the finalized head | [CI 51385031642](https://github.com/protoslang/protos/actions/runs/51385031642): 2 jobs successful, 12 skipped |

Skipped jobs are not new test executions. The changed library, test and benchmark sources are byte-identical in the implementation commit and in the integrated product.

## 2. Integrated change

To size the horizontal scroll bar, the terminal desktop needs the exact width of every visible line. It called `Screen.textWidth` once per grapheme of each line.

`EditorProjection.completeWidth` now measures up to 512 complete graphemes per call. Tabs are computed separately, because their width depends on the column. When the Screen refuses a batch, the batch is divided into eighths until each unsupported grapheme is isolated.

Widths stay exact. Batches start and end at established grapheme boundaries, and `spec/io/TERMINAL.md` §4.4 defines `textWidth` as the exact sum over the graphemes of the text. Spec impact: none. No Java or public API change.

## 3. Real-terminal acceptance

ProtosEdit scenarios 29 and 30 open one 1 MiB ASCII line in a 24x80 Native PTY. On 2026-12-15 and 2026-12-16 both timed out before the editor was ready, with a 60-second limit. They now pass in three of three rounds.

| Step | Round 1 | Round 2 | Round 3 |
|---|---:|---:|---:|
| 29, open | 7.53 s | 7.42 s | 7.36 s |
| 30, open | 7.55 s | 7.64 s | 7.23 s |
| 30, redraw after Delete and typing X | 2.18 s | 2.19 s | 2.44 s |
| 30, File menu after that edit | 1.15 s | 1.17 s | 1.06 s |

All six runs ended with `status=0`, `killed=false` and `termios_equal=true`.

- **ProtosEdit:** 0.4.1, [`44e85cdd`](https://github.com/protoslang/protos-tools/commit/44e85cdda689a393db971021c155a85f5d05897d).
- **Protos binary:** `v0.4.335-SNAPSHOT+69c28b11901a`, `source_dirty=false`. That commit is not on GitHub. The maintainer confirmed that its diff against the implementation commit is empty.
- **Runs:** `editor-pty-native-20261223-171641`, `editor-pty-native-20261223-171704` and `editor-pty-native-20261223-171728`. Results are maintainer-reported.

The improvement is not due to this change alone. Other changes were integrated between the failing runs and these.

## 4. Synthetic benchmark

`protos/benchmarks/ui/LongLine.protos` draws one long line on a Screen that segments graphemes but has no locale or ncurses cost. Native, GraalVM CE 25.6.5.1, Linux x86_64, AMD Ryzen 7 3700X, on base `d84640ec436f79d8846c2952e1101c01bbc7258c`. Before: one run. After: two runs.

First draw, in milliseconds:

| Content | 16 KiB before | 16 KiB after | 64 KiB before | 64 KiB after |
|---|---:|---:|---:|---:|
| ASCII | 796 | 84, 79 | 652 | 57, 68 |
| Mixed Unicode | 596 | 286, 304 | 962 | 524, 486 |
| Tab every 8 graphemes | 257 | 484, 456 | 774 | 594, 621 |
| Unsupported grapheme every 8 | 353 | 594, 577 | 931 | 1128, 1132 |
| Short lines | 51 | 47, 43 | 63 | 55, 58 |

At 64 KiB of ASCII, Screen measurements fall from 65,615 to 208 per first draw.

Near 1 MiB, after the change only, the first draw took 1.48 s for ASCII, 1.62 s for mixed Unicode, 4.11 s with tabs and 11.26 s with unsupported graphemes. This size was not measured before the change.

**Some cases are slower:**

- Dense unsupported graphemes at both sizes. At 64 KiB a draw after an edit went from 647 ms to 1071 and 1162 ms.
- Dense tabs at 16 KiB. At 64 KiB they are faster.

## 5. Local validation

| Check | Base | Result |
|---|---|---|
| `make test-protos-lib LIB=ui` | `4584dc90` | 805 passed, 0 failed |
| `make check-all` | `d84640ec` | PASS: 40 Java tests, 1629 Protos tests |

Three focal tests are new. They cover the exact extent for eight kinds of content, the number of measurements, and the identity and retry of an operational Error. The shared desktop test Screen now refuses a whole String that contains an unsupported grapheme, as the real Screen does.

## 6. Limitations

- The matched before and after measurements on a real Screen at 16 KiB, 64 KiB and 1 MiB were not run.
- The real-terminal results cover ASCII only. The effect of the slower cases on a real terminal is unknown.
- Each edit still measures the whole line again.
- The raw logs are local and not published.
