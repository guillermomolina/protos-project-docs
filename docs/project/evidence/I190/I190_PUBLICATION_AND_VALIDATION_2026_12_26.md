# I190 — Protos runs with its own lexer and parser: publication and closure

Historical, non-normative implementation evidence for [I190 #1249](https://github.com/protoslang/protos/issues/1249), under [PLAT083 #1241](https://github.com/protoslang/protos/issues/1241). All times are 2026-12-26 UTC.

## Publication

| PR | Merged | Integrated revision | Version |
|---|---|---|---|
| [#1788](https://github.com/protoslang/protos/pull/1788) | 14:34:39 | [`60fcc47c2713dfa457c0e6bc68cb5852a1a37230`](https://github.com/protoslang/protos/commit/60fcc47c2713dfa457c0e6bc68cb5852a1a37230) | 0.5.0-SNAPSHOT |

Both stages of the [staged delivery](../../decisions/platform/PLAT083_STAGED_PREPARED_CODE_RATIFIED_2026_12_25.md) were integrated together. This was also the first minor series opened through [GITHUB039](../GITHUB039/GITHUB039_PUBLICATION_AND_VALIDATION_2026_12_26.md).

## Result

- Programs, modules, host evaluations, the language server, the REPL, `protos format`, `protos lint`, the documentation extractor and the build recognize source only with the lexer and parser written in Protos.
- The Java lexer and parser, the generated Java seed, `SeedEmitter` and the I190-A experiment are removed. There is no switch or fallback. Java keeps the syntax tree and token data types.
- The build writes prepared code for Core, the Standard Library and the bundled tools. A source whose exact content was prepared is not parsed or lowered at run time.
- The build starts from `scripts/build/frontend-seed.bin`, as [ratified](../../decisions/platform/PLAT083_FRONTEND_SEED_FORMAT_RATIFIED_2026_12_26.md). It needs no earlier Protos executable.
- Some syntax errors use different words. A Core selected with `protos.CoreRoot` must carry the standard `Object.protos`, apart from comments and layout.
- `spec/` is unchanged.

## Validation

- FULL validation of head `49ed0c291f85ce40285317152a02504fac5110d9`: [51960038613](https://github.com/protoslang/protos/actions/runs/51960038613), 34 of 34 jobs successful.
- Acceptance of finalized head `c7d77313f311246be0ac5b107483d41275bae99e`: [51961867791](https://github.com/protoslang/protos/actions/runs/51961867791), success.
- The integrated tree is identical to the accepted tree: `b819ecb9189b3beafd23828fd76eb1d9750bcb6b`.
- Local runs at `f57ca08cb12d5080034af231a70e89acb2218718`: `make check-all`; `make test-protos-libs`, 7,514 passed; `make test-java`, 0 failures in 8,190 parallel and 51 serial tests.
- Local runs before `main` was merged into the branch: `make test-native-tls`, 38 passed; exhaustive lexer and parser comparison, 0 failures, with 1,629 files compared by the parser part.

The first FULL run, [51957678986](https://github.com/protoslang/protos/actions/runs/51957678986), failed only in `I202_TEST_TOOL_TUI_LIVE_EVIDENCE`. The test could press `q` before the final failure view was open. The race was already in `main`; the failure was reproduced locally and the test corrected in `49ed0c29`.

## Measurements

Native `hello-world`, whole process, median of 12 processes on an idle machine, before the final merge of `main`: 28 ms with the Java parser and 54 ms with the Protos parser. The owner's limit was +50 ms.

Java suite, parallel phase, on the development machine:

| State | Time |
|---|---:|
| Java parser | 6:03 |
| Protos parser, before the two changes below | 17:25 |
| Protos parser, published | about 6:25 |

Two changes recovered the time. The bundled tools now have prepared code; before, every `protos test`, `format` or `package` parsed its own sources. The tests also run with `-XX:-UseJVMCICompiler`, because new Engines kept invalidating Graal's compilation of the bytecode interpreter. That option affects tests only.

## Limits

- `ProtosParallelPolyglotContextRoutingTest` failed once during development and never again. Its cause is unknown. It now reports the exact error.
- Tests that create many Engines and parse unprepared sources remain slower: `ProtosI115IndexedOperationTest` went from 12 to 49 s in the parallel phase.
- CI takes as long from start to end as before (14:57, against a median of 15:17 in the six previous FULL runs) but uses about 17% more machine time. The library shards written in Protos took 46% longer in total, and the Core shards 64%. The cause is not confirmed; [PERF093 #1789](https://github.com/protoslang/protos/issues/1789) owns that work.
- The advisory slow-test guard reports `FAIL` locally. It does not fail the run.
