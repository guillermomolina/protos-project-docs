# I231 — Per-user disk cache of prepared code: publication and closure

Historical, non-normative implementation evidence for [I231 #1801](https://github.com/protoslang/protos/issues/1801), which implements [PLAT090-C](../../decisions/platform/PLAT090_C_PER_USER_PREPARED_CODE_CACHE_RATIFIED_2026_12_26.md). All times are 2026-12-26 UTC.

## Publication

| PR | Merged | Integrated revision | Version |
|---|---|---|---|
| [#1804](https://github.com/protoslang/protos/pull/1804) | 18:25:58 | [`25c14494a7c15c3b44a69ad0aa59089d5bfb2e64`](https://github.com/protoslang/protos/commit/25c14494a7c15c3b44a69ad0aa59089d5bfb2e64) | 0.5.5-SNAPSHOT |

## Result

- `protos <file>`, `protos run` and `protos debug` keep the prepared code of the program and of the files it imports. A later launch of the same source skips the parser.
- `-e`, the REPL, `protos test` and embedded Protos do not use the cache. The approved scope names program files and their imports; `protos test` was left out by a strict reading of it.
- Linux only for now: the owner check uses `/proc/self`. On other systems every launch compiles as before.
- The [command line guide](https://github.com/protoslang/protos/blob/25c14494a7c15c3b44a69ad0aa59089d5bfb2e64/docs/guide/tools/cli.md#the-code-cache) says where the cache is, how to disable or delete it, and why it must stay private. No tutorial or example depends on it. `spec/` is unchanged.

## Difference from the approved text

PLAT090-C said that the build identity covers the Protos classes, the Truffle version and the format version. The parser is written in Protos, so a change only to the parser would have kept old code in use.

The identity is now the SHA-256 of the prepared code index of the build. That index holds the fingerprint of the classes, which include the format version, the Truffle version, and the digest of every library source, which include the parser.

## Measurements

Medians of 40 rounds per mode, in random order, on Native. The executable was built from this change on `9acd9099cecca5a637896c7c164912a7b8c7ee2e`, without #1800, which only affects `protos test`.

| Program | Mode | Time | Against cache off | Peak memory |
|---|---|---:|---:|---:|
| `hello-world` | Cache off | 49.8 ms | | 110.9 MB |
| | First launch, writes | 49.5 ms | −0.6% | 112.7 MB |
| | Cached | 18.5 ms | −31.3 ms | 45.8 MB |
| `bubble-sort` | Cache off | 68.8 ms | | 144.7 MB |
| | First launch, writes | 71.3 ms | +3.6% | 148.8 MB |
| | Cached | 19.2 ms | −49.6 ms | 48.5 MB |

The machine was not idle: the load average was 9.0 at the start and 26.4 over the previous 5 minutes. Compare the modes with each other; do not use the times as absolute references.

## Acceptance

| Criterion | Result |
|---|---|
| Cached `hello-world` at least 15 ms lower | Met: 31.3 ms |
| First launch at most 10% slower | Met: −0.6% and +3.6% |
| `bubble-sort` at most 3% slower | Met for the cached launch: 72% faster. Its first launch is 3.6% slower and was compared with the limit for first launches |
| Same output, errors, positions and debugger behavior | Met: 57 example programs with the same output, errors and exit code in every mode; one `protos debug` session per mode with the same 6 stops, stacks, positions and variables; a Java test compares the error and the positions of its stack |
| A bad cache never makes a program fail | Met in Java tests for damaged files, unsafe permissions, a symbolic link, a directory that cannot be created and simultaneous launches. See the limits |
| Two processes give identical bytes | Met: two separate caches, 57 files each, 209,247 bytes, identical |
| Memory reported | Yes, above |

## Validation

- FULL validation of head `e8d31fe7fcd8f91c61bd36971cb54f6cd6840504`: [51987515360](https://github.com/protoslang/protos/actions/runs/51987515360), 34 of 34 jobs successful.
- Acceptance of finalized head `46433790388e96b0cc006c999ac40a5b71b63d44`: [51989534255](https://github.com/protoslang/protos/actions/runs/51989534255), success.
- The integrated tree is identical to the accepted tree: `7c5b94753643bf948485092537a3f2cedc409495`.
- Local runs by the owner: 85 focal Java tests, 11 of them new; `make build-native`; and `make check-all`, with 1,633 Protos tests. All passed.

## Limits

- The first launch, and the first one after each edit, still run the parser.
- A file that really belongs to another user was not tested, because that needs a second account. The code treats it like a file with unsafe permissions, which was tested.
- The JVM was covered by the Java tests. The launch times, the examples and the debugger were checked on Native only.
- A file forged by the same user is not detected.
- No precedent for the size limit was found in a Truffle language. It is point 7 of the approved decision.
