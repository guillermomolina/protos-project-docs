# PERF090 — Guest work of the Protos lexer and parser: publication and measurements

Historical, non-normative evidence for [PERF090 #1734](https://github.com/protoslang/protos/issues/1734).

Four changes were measured. One was integrated.

## 1. Identity

| Item | Value |
|---|---|
| Pull Request | [#1767](https://github.com/protoslang/protos/pull/1767), merged 2026-12-25 17:52:10 UTC |
| Integrated revision | [`859fb3bc8984bd6454123894d99d6ea4da65ac6a`](https://github.com/protoslang/protos/commit/859fb3bc8984bd6454123894d99d6ea4da65ac6a), 0.4.386-SNAPSHOT |
| Parent on `main` | `a0ad7f63e2911bcd88090ac540d8159923c27373` |
| Substantive head | `2c574311de6f13d4300578427a01a46009f306e2` |
| Finalized head | `24f71f49d98328628994e24d5b0916e92167a30b` |
| Common tree of the finalized and integrated revisions | `3b16f707f19a468466507ecdf1bb2e4c8a1e2f16` |
| FULL validation of the substantive head | [CI 51822987330](https://github.com/protoslang/protos/actions/runs/51822987330): 34 of 34 jobs successful |
| Acceptance of the finalized head | [CI 51824754760](https://github.com/protoslang/protos/actions/runs/51824754760): `protos-pr-exhaustive` successful |

An earlier run, [51819461863](https://github.com/protoslang/protos/actions/runs/51819461863), failed while classifying the candidate, before any test ran.

## 2. Integrated change

`protos/lib/source/internal/ArrayBuilder.protos` keeps its values in one Array that doubles when full. Before, every non-empty builder allocated a Map and a 64-slot chunk, even for one element. The builder is private to the bundled libraries. The source library, `std:text/graphemes` and the terminal UI library use it.

Its interface and results are unchanged. There is no change to `spec/`, Java code, guides, tutorials or examples. The source library guide mentions `ArrayBuilder` and remains correct.

## 3. Method

- Run by the maintainer on 2026-12-25 on the JVM, on an AMD Ryzen 7 3700X, with `perf088_compare.py` from the local branch of [PERF088 #1716](https://github.com/protoslang/protos/issues/1716).
- Each process parses the same four files 20 times. The files are fixed copies from `d1c9470b0`.
- "First" is the first parse of a file in its process. "Warm" is the median of rounds 10 to 19. The tables show medians over processes, in milliseconds.
- The order of the revisions was reversed or alternated between passes. The machine was not isolated.

## 4. Measurements of the integrated change

Base `9caed8bd83f22995110239322411eab35cd28759`, which includes I228, against `3bb29ff4e`, the same change before its rebase. Eight passes, 24 processes per revision. Quartiles are in brackets.

| Measurement | Before | After | Reading |
|---|---:|---:|---|
| Parser import | 350 [336–369] | 360 [337–385] | Inconclusive |
| First, `maps.protos` (753 scalars) | 113 [108–123] | 107 [104–111] | -6% |
| First, `parser/module.protos` (4,016) | 160 [151–183] | 155 [149–161] | Inconclusive |
| First, `ParserEngine.protos` (27,634) | 320 [309–387] | 295 [290–318] | -8% |
| First, `DesktopComposition.protos` (58,492) | 233 [222–244] | 229 [222–245] | Inconclusive |
| Warm, `maps.protos` | 21.6 [21.0–22.8] | 21.1 [19.9–21.8] | -2% |
| Warm, `parser/module.protos` | 26.8 [24.9–32.8] | 30.4 [27.9–35.0] | **+14%, slower in 7 of 8 passes** |
| Warm, `ParserEngine.protos` | 68 [64–74] | 67 [63–76] | Inconclusive |
| Warm, `DesktopComposition.protos` | 142 [122–146] | 112 [110–116] | -21%, faster in all 8 passes |

### Decision

The rule written before this measurement was to keep the change only if a parse time clearly improved and none clearly got worse. `parser/module.protos` got worse, so the rule pointed to withdrawal.

The rounds were then examined after seeing the result. That file is slower between rounds 4 and 15, and both versions reach about 24 ms by round 20. This suggests a longer warm-up, but the cause was not investigated. The project owner accepted the trade-off, because the issue targets the first parse and no first parse got measurably slower.

## 5. Changes not integrated

Measured on base `d1c9470b0`, without I228.

| Change | Processes per revision | Result |
|---|---:|---|
| Ready-made text for runs of up to 32 spaces | 10 | No demonstrable gain; warm `ParserEngine.protos` was slower |
| Most frequent parser cases first | 10 | No difference beyond noise |
| Prototype: no pieces for spaces and comments | 18 | First parse of `maps.protos` from 109 to 94 ms; everything else inconclusive |

About 81% of `maps.protos` is its license header, so it is a favorable case for the prototype. In the larger files, spaces and comments are about 40% of the text, but skipping their pieces did not measurably change the parse time.

The prototype contradicts `spec/semantics/SOURCE_ANALYSIS.md`, which says that the parser calls the existing lexer once and that disabling retention does not remove the materialization cost. No design decision was opened, because the measured gain did not justify one.

## 6. Local validation

Run by the maintainer on `3bb29ff4e`.

| Check | Result |
|---|---|
| Lexer, parser, source module and terminal Java tests | 21 tests, 0 failures, 2 skipped |
| `make test-protos-lib LIB=text` | 71 passed, 0 failed |
| `make test-protos-lib LIB=source` | 164 passed, 0 failed |
| `make check-all` | PASS: 40 Java and 1,632 Protos tests, 0 failures |

## 7. Limits

- Native was not measured.
- The effect on grapheme segmentation and the terminal UI was tested for correctness, not for speed.
- Identifier text is still copied byte by byte, because Core has no operation to extract part of a String or Bytes.
