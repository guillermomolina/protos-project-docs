# BUG058 — Strict SYNC audit: diagnosis, correction and closure

Historical, non-normative implementation evidence for [BUG058 #1543](https://github.com/protoslang/protos/issues/1543). It also covers check D2 of the [PLAT084 #1366](https://github.com/protoslang/protos/issues/1366) closing plan.

## Publication

- [PR #1658](https://github.com/protoslang/protos/pull/1658): merged 2026-12-24 07:54:30 UTC.
- Baseline: [`faaf5d40e43423193effdbd1cbd6cf29f9beb9c3`](https://github.com/protoslang/protos/commit/faaf5d40e43423193effdbd1cbd6cf29f9beb9c3).
- Substantive head: [`987c94cc96807308d2d61cc2afcafbb1ffa7fdf3`](https://github.com/protoslang/protos/commit/987c94cc96807308d2d61cc2afcafbb1ffa7fdf3).
- Finalized head: [`1623f7b380c36fc978d425033222336426eb0e36`](https://github.com/protoslang/protos/commit/1623f7b380c36fc978d425033222336426eb0e36).
- Integrated revision: [`24774214ab4def158051d44e143748377f04d297`](https://github.com/protoslang/protos/commit/24774214ab4def158051d44e143748377f04d297), 0.4.352-SNAPSHOT. Its tree, `082583bffaf7853f4cec8a53c92e6676c88359b4`, is identical to the finalized head's tree.

## Diagnosis of the progressive recompilation

The recompilation of `RepositoryCorpusPlans.load` is bounded. The Test Tool calls it once for each of 21 library corpora, and each call enters a branch that has not run before. The first write to that branch's locals updates their tags and invalidates the compiled root.

The maintainer compiled only that root, with `CompileImmediately=true` and `BackgroundCompilation=false`, on the packaged 0.4.345-SNAPSHOT JAR. The run listed the test cases without executing them, and it finished:

| Measure | Result |
| --- | ---: |
| Completed compilations | 20 |
| `local tags updated` invalidations | 20 |
| Initial IR, first to last | 1,008 to 19,551 |
| Longest compilation | 9.6 s |
| Total compilation time | 84.0 s |
| Failures and performance warnings | 0 |

- The bound follows from the call order in the source and the equal counts. The invalidation inspected came from `StoreLocal`; exact local indices were not attributed.
- The selector is now `protos-root:3665fb7694943761`. A license URL change moved the source offset, and the root's code is the same as in the 2026-12-16 report.
- Compilation times are not compared with that report, because equal trace options and machine conditions could not be confirmed.
- No upstream defect was identified, and local tags, quickening, boxing elimination and splitting are unchanged.

## Defects corrected

Two calls that partial evaluation could not inline stopped the audit. The second was hidden by the first. Both entered after the original report.

| Call | Origin | Correction | Precedent |
| --- | --- | --- | --- |
| `ProtosObjectValue.localSlotCreated`, a virtual hook after slot creation | #1572, #1595 | Test for the final Closure class, then a direct call | GraalPy `WriteAttributeToObjectNode.deleteFromPythonObject` |
| `ProtosIoStepWait.State.stepWait`, an interface with four implementations in the buffered and text I/O drivers | #1566 | Abstract base class with the field and a final accessor | GraalJS `JSArrayBufferObject.getMaxByteLength` |

Spec impact: none.

## Strict audit

`tools/truffle_compilation_gate.py check`, with unchanged compiler options and `--jobs 1`:

| Selection | Mode | Result | Seconds | Compilations | Failures | Warnings |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| `uri/parse`, before | SYNC | FAIL | 18.9 | 36 | 2 | 20 |
| `uri/parse`, after | SYNC | PASS, 4/4 cases | 511.1 | 867 | 0 | 0 |
| 12 files, after | SYNC | PASS, 175/175 cases | 721.8 | 2,001 | 0 | 0 |
| 12 files, after | BACKGROUND | PASS, 175/175 cases | 9.0 | 158 | 0 | 0 |

**Selection.** The file list of the original 81-case selection was not available. On 2026-12-24 the owner accepted the following selection in its place. The original 81 cases were not run again.

- `protos/tests/library/uri/parse.protos`
- Under `protos/tests/conformance/`:
  - `matching/case-of.protos`
  - `control/loop-standard-polarities.protos`
  - `control/while-contextual-syntax.protos`
  - `text-reader/readtext.protos`
  - `text-reader/readline-framing.protos`
  - `text-writer/write-and-encoding.protos`
  - `integer/bitwise-messages.protos`
  - `integer/arithmetic-and-unary.protos`
  - `call/call-resolution-and-method-extraction.protos`
  - `library/collections/range-callbacks-and-control.protos`
  - `future/all.protos`

## Other validation

- Focal tests: 41 for slot creation, and 104 for I/O and Tasks, with no failures.
- `make check-all`: PASS, including 1,629 Protos tests and 40 Java smoke tests.
- [FULL CI 51537446895](https://github.com/protoslang/protos/actions/runs/51537446895), attempt 1, on the substantive head: 33/33 jobs.
- [Exhaustive acceptance 51539975217](https://github.com/protoslang/protos/actions/runs/51539975217), on the finalized head: success.

Local audits, builds and tests were run by the maintainer on the branch before it was rebased. The strict audit was not repeated on the integrated revision. Raw logs were not uploaded.

## Limits

- Synchronous audits remain slow for roots with many branches that each run once.
- The strict audit is not part of CI, so a similar regression can enter unnoticed.
- Throughput was not measured.
