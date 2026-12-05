# PERF059 — JSON tree-parser implementation publication and validation

Date: 2026-12-05

## Publication identity

- Owning issue: [PERF059 #1290](https://github.com/guillermomolina/protos/issues/1290).
- [PR #1304](https://github.com/guillermomolina/protos/pull/1304), merged at 08:31:51 UTC.
- Integrated product revision: [bdc770dfd54acc1ceab8bbc670abff631f58697e](https://github.com/guillermomolina/protos/commit/bdc770dfd54acc1ceab8bbc670abff631f58697e).
- Implementation commit: 342e2676d666a48f15d40f1c84f50d38988bd362; updated PR head: cce9968d87f4414f43cbd1c7b3bcd2bacd0537fd; PR base: 8ac1aae557f69b32003522cb529788173345f700.
- Final CI checkout: 0d0cc4fdd4033a6e7ee82f96fd1db6cfe663bf87. GitHub comparisons from the updated PR head to both the CI checkout and the integrated revision returned zero changed files. Both descend from the updated head.
- Development cycle remains 0.4.286-SNAPSHOT. The [pending implementation changelog](https://github.com/guillermomolina/protos/blob/bdc770dfd54acc1ceab8bbc670abff631f58697e/changelog/pending/PERF059.md) is independent; no release or normative specification change is asserted.

## Integrated implementation

The nine-file PR changes three private JSON parser implementation files, five existing conformance files and the independent changelog fragment. All production changes are written in Protos.

- The complete-document parser uses one invocation-private result record for string and number scanning; literal scanning returns canonical values directly. Empty strings avoid buffer creation and decoding. Ordinary string runs use a dedicated byte loop; escapes retain their existing handling. The final integrated non-empty buffer initialization remains `Encoding.UTF8.encode("")`, not the initially proposed `Bytes()`.
- Number digit runs and whitespace classification retain the current octet locally. Exact coefficient/exponent arithmetic and structural delimiter validation remain.
- Fixed 32-element blocks replace per-element singleton arrays and binary-carry prefix merging. Completed blocks remain in document order; closing an array constructs an exact-size temporary array and copies elements in order before invoking the currently selected public array constructor once.
- Object construction, duplicate-name rejection, iterative linked container frames and incremental/event parser contracts are unchanged. Reentrant parses have independent scratch state. No public API or Java production changes, no new guest primitive or alternative dispatch mechanism.
- Added seven conformance cases cover empty and long strings, Unicode and malformed escapes, token-state reuse, dynamic constructor replacement during parsing and reentrancy, malformed number terminators and arbitrary-size numbers, array boundaries through 2049 elements, identity and failure recovery.

The implementation retains the existing PERF054 indexed Bytes approach; PERF060 is a separately integrated Core String change. The existing UTF-8 decoding behavior is retained. The possible loss of an initial U+FEFF within a decoded JSON string was identified during inspection but has not been independently reproduced or repaired here.

## Functional validation

Maintainer-reported local evidence: clean `git diff --check`, Maven packaging PASS, all local tests pass, and `make check-all` PASS. Recorded focal guest test outputs:

| Corpus | Passed | Failed |
| --- | ---: | ---: |
| JSON | 113 | 0 |
| Auth/JWT | 41 | 0 |
| Logging | 124 | 0 |
| TOML (including official corpus) | 978 | 0 |
| Focal subtotal | 1256 | 0 |
| Protos suite in check-all | 1572 | 0 |

Counts represent test executions, not a count of distinct tests across all runs. Local evidence is maintainer-reported; no additional local test runs were requested.

Final [PR CI run 47497937515](https://github.com/guillermomolina/protos/actions/runs/47497937515) completed successfully for the updated PR head: all 20 jobs succeeded, including compilerability, four parallel Java partitions, serial Java, two Protos plans, eight Core/library suite partitions, foreign providers, Native Image and the required [protos-pr-exhaustive job](https://github.com/guillermomolina/protos/actions/runs/47497937515/job/145610236122). Aggregate artifact 15923603889, named aggregate-0d0cc4fdd4033a6e7ee82f96fd1db6cfe663bf87. Earlier successful CI 47495869235 is not substituted for the final candidate.

## Performance evidence and disposition

The implementation removes specific intermediate allocations and repeated array-prefix merging by construction. The accumulated element-copy work for large arrays changes from binary-carry merging to bounded block accumulation plus linear final materialization; small arrays can incur fixed-block overhead. Neither this algorithmic observation nor test elapsed times establish an end-to-end speedup or allocation measurement.

The original intake recorded 10,153 ms JSON parse out of 15,721 ms direct processing on mafalda at Native 0.4.284, using the retained 1,714,553-byte catalog tree fixture, SHA-256 e46cfa72ea9c4d3a0a1c0e3d4a0fe1ef4e2478b3eca18c464d62fc3ce405cf49. See [WEB016 baseline](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7420939982) and [PERF054 evidence](https://github.com/guillermomolina/protos-project-docs/blob/ad52b3f290cda1f73764dcaf8bf961a0918d452e/docs/project/evidence/PERF054/PERF054_JSON_TREE_PARSER_THROUGHPUT_2026_12_04.md). Those are historical observations, not measurements of PERF059.

No post-change controlled same-host before/after timing, allocation or cold/warm Native attribution was supplied. The original issue's quantitative acceptance criterion is therefore unmeasured, not PASS. The delivered implementation and functional acceptance are complete; the maintainer's current instruction is to avoid unnecessary review retention after integration. Record implementation closure separately from the remaining empirical question; retain the latter for WEB016 performance evaluation rather than fabricate a result or repeat broad benchmarks. No production website cutover or public release is authorized by this record.

## Record checks

The documentation content was checked for trailing whitespace and a final newline before publication. Local repository `git diff --check` could not be executed through the connector; the product repository's clean diff check is independently maintainer-reported. No product files were changed by this documentation publication.
