# I227 / D318-E — Standard Library text operations: publication and validation

Historical, non-normative evidence for [I227 #1703](https://github.com/protoslang/protos/issues/1703), which implements [D318-E](../../decisions/language/D318_E_STANDARD_TEXT_OPERATIONS_RATIFIED_2026_12_24.md).

## Publication

- [PR #1735](https://github.com/protoslang/protos/pull/1735): merged 2026-12-25 15:00:09 UTC.
- Substantive head: [`e0b7030f5bc9cf456eafa6b5d09178b867304496`](https://github.com/protoslang/protos/commit/e0b7030f5bc9cf456eafa6b5d09178b867304496), on `main` at `4695bee2b5d05d98753f4ab158719824c3e97d10`.
- Finalized head: [`f7597809e43abb4f31bd2a372779c3094194cb17`](https://github.com/protoslang/protos/commit/f7597809e43abb4f31bd2a372779c3094194cb17).
- Integrated revision: [`a2e0575589a1e40a713bcb8f71a5708f608f4220`](https://github.com/protoslang/protos/commit/a2e0575589a1e40a713bcb8f71a5708f608f4220), 0.4.377-SNAPSHOT, specification revision 0.1.544.
- The finalized and integrated revisions have the same tree, `7a4c204e8cda9ce0ccf4624ea911cac9154f52a5`.

## Change

- **Specification:** the section "Standard Library text operations" in `spec/semantics/VALUES_AND_COLLECTIONS.md`. `TEXT_IO.md` keeps ownership of line framing.
- **Module:** `protos/lib/text/module.protos`, one Protos file that exports the nine ratified functions. There is no production Java change and Core `String` does not change.
- **Private helpers:** `hasPrefix`, `substringFrom`, `containsNewline`, `joinComponents`, `joinNames`, `splitFields` and `documentLines` were removed. `splitPath` and `headerLines` keep their validation and use the module to split.
- **Documentation:** the text operations section of `docs/guide/library/text.md`, the guide indexes, the `csv-summary` example and the changelogs. No tutorial was added.

## U+FEFF finding

D318 had concluded, from reading only, that four private helpers lost a U+FEFF at the start of a field. Before acceptance, the maintainer ran the operation that those helpers applied to each field:

```text
bin/protos -e 'print(Encoding.UTF8.decode(Encoding.UTF8.encode("\u{feff}a")).size())'
1
```

The text has two scalars, so the first was lost. Lock-file lines, path components and Test Tool manifest fields now keep it. Regression tests cover lock-file lines and path components. Manifest fields have no dedicated regression; `split` itself is tested with U+FEFF.

## Validation

- `TextTest.protos`: 15 cases.
- Package Tool: 16 cases in `header-core-and-fields.protos` and 2 in `root-only.protos`.
- Focal Java classes for the formatter, the Package Tool and the Test Tool: PASS.
- `make check-all`: PASS, as stated in the PR.
- [FULL CI 51801615109](https://github.com/protoslang/protos/actions/runs/51801615109), attempt 1: success, 34 of 34 jobs. Its native regressions job reports `NATIVE_TEXT_STATUS=0`, the result of `TextTest.protos` on the Native executable.
- [Exhaustive acceptance 51803481903](https://github.com/protoslang/protos/actions/runs/51803481903), attempt 1: success.

The maintainer made the local runs and reported their results. In the first run of the Protos tests, six cases stopped with `NonTransferableValue`, because the test bodies ended in a loop that answered an Array. Only the tests were corrected, and they were repeated.

## Acceptance criteria

| Criterion | Evidence |
|---|---|
| The module exports exactly the nine functions, and every edge case in the ratification record has a test | `TextTest.protos`, JVM and Native |
| `lines` agrees with successive `readLine()` calls | 14 texts compared with a real `TextReader`, including LF, CR, CRLF, empty text and no final terminator |
| Supplementary-plane scalars, initial U+FEFF and U+00A0 in `trim` | `TextTest.protos`; the 25 `White_Space` scalars are also compared with `\s` in `std:regex/regex` |
| Invalid types and ranges signal `Error` | `TextTest.protos` |
| `split`, `lines` and `join` do not accumulate quadratically | By construction: buffers double in size. A round trip of 3,072 fields is tested, but time was not measured |
| Focal tests and `make check-all` pass | See Validation |

## Not measured

The performance of the module was not measured on the JVM or on Native. D318-E requires that measurement before any Java implementation is considered.
