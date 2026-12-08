# LIB034 — Physical terminal resize implementation and closure

Date: 2026-12-08. Historical, non-normative implementation and acceptance evidence.

## Publication and authority

- [LIB034 #1389](https://github.com/guillermomolina/protos/issues/1389) completes the explicitly deferred follow-up to [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152). D260 #1154 and PLAT078 #1155 remain governing; D281 #1377 / I195 #1380 provided the generic variadic FFM prerequisite.
- [PR #1405](https://github.com/guillermomolina/protos/pull/1405) merged on 2026-12-08 at 04:54:17 UTC. PROTOS_REVISION: [2465200bf0b31db07d5e94d893cb56f2de44ce17](https://github.com/guillermomolina/protos/commit/2465200bf0b31db07d5e94d893cb56f2de44ce17). Exact final PR head: `53343fe0a8f5bf9d3fa222a76915b19104dd8999`; base: `fe734dcfccf33d24d9782f9163dab65be399a61d` (I197). PR inventory: 20 changed files, 1,118 additions, 108 deletions.
- Development cycle remains 0.4.286-SNAPSHOT; no new public release is asserted.
- [LIB032 initial closure evidence](../LIB032/LIB032_D260_INITIAL_SCREEN_IMPLEMENTATION_AND_CLOSURE_2026_12_07.md) remains historical; its deferred resize limitation is superseded by this product publication, not retroactively rewritten.

## Published delta

[Abi.protos](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/protos/lib/terminal/screen/internal/Abi.protos) binds the genuine variadic ioctl with two fixed arguments (i32, u64) and a typed pointer tail to an eight-byte winsize layout (four u16 fields). Linux TIOCGWINSZ is 0x5413. Physical dimensions are read from the authorized controlling terminal, validated and reconciled with ncursesw resizeterm when required. [Resources.protos](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/protos/lib/terminal/screen/internal/Resources.protos) uses the existing bounded synchronous poll loop and a single monotonic deadline; native notifications trigger observation but are not the sole source of resize events. Unchanged geometry preserves pending cells; actual logical resize discards the pending image only on event delivery; no implicit presentation. Existing custody, authority, input ordering, lifecycle and restoration remain in scope. No new public API or platform envelope.

The product changes are ordinary Protos; Java and C additions are test-only host fixtures. No production Java/C changes, new FFM provider, signal handler, native thread, fallback, reachability metadata or custom terminal adapter. Native validation compiles the external C fixture outside the distribution, preloads it only into the installed Native payload, and requires readiness, at least three genuine SIGWINCH receptions, preservation at teardown and successful PTY execution. JVM uses a separate in-process host. Inherited SIG_IGN is independently exercised on both runtimes.

Normative [TERMINAL.md](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/spec/io/TERMINAL.md), [guide](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/docs/guide/library/terminal.md), [implementation fragment](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/changelog/pending/LIB034.md) and [specification fragment](https://github.com/guillermomolina/protos/blob/2465200bf0b31db07d5e94d893cb56f2de44ce17/spec/changelog/pending/LIB034.md) are integrated together. The public nextEvent timeout remains bounded; no unbounded wait API is introduced.

## Maintainer local validation

| Gate | Reported result |
| --- | --- |
| PTY harness unit tests | 12/12 PASS |
| Native FFM validator (final fixture) | 70/70 PASS |
| Focused Java/Protos tests | 69/69 PASS |
| JVM external provider validation | 102/102 PASS; normal, ignored and callable host handler PTY |
| Native JIT validator | 33/33 PASS |
| Complete installed Native suite | 7,927 passed, 0 failed; DIST005_NATIVE_COMPLETE_ADMISSION: PASS |
| Final Native terminal focal | normal, ignored and active handler PASS; NATIVE_DIST_TERMINAL_SCREEN_ACTIVE_HOST_HANDLER_CHECK: PASS; LIB034_NATIVE_ARCHIVE_UNCHANGED=PASS |
| Directory file limit and diff checks | PASS |
| Final make check-all | PASS, Java smoke 40/40 and Core 1,614/1,614 PASS |

These are maintainer-supplied pre-integration logs and PR reports, not locally rerun tests on the final merged SHA. Development distributions were built with a dirty marker. The final Native host focal reuses the already validated ZIP and verifies its outer checksum; the fixture relocation was subsequently checked by the directory guard, validator tests and final CI. No benchmark was requested or performed.

The initial Native packaging attempt reused an outdated executable that did not recognize the variadic operation. Rebuilding the executable resolved it. A legitimate Truffle compilation-invalidation diagnostic (opt inval.) was rejected by the external validator; the integrated Python correction admits that trace without counting it as successful compilation or masking failure counters.

## Exact-candidate remote validation

- Initial [CI run 47985899133](https://github.com/guillermomolina/protos/actions/runs/47985899133), [Java shard 2](https://github.com/guillermomolina/protos/actions/runs/47985899133/job/147207097490): 2,103 tests, two failures, zero errors, three skipped. Concurrent I197 integration increased the LogicalCells inventory from 14 to 17; the Java test expectation was reconciled without production changes. The independent I166 pending cleanup-observation assertion timed out; the test was not modified and its root cause is not established.
- Final [CI run 47988124578](https://github.com/guillermomolina/protos/actions/runs/47988124578), exact head `53343fe0a8f5bf9d3fa222a76915b19104dd8999`: completed successfully, 20/20 jobs green, including protos-pr-exhaustive, compilerability, native-image, protos-foreign, Java serial and all four parallel shards, both plans, two Core and six library shards. Independently verified via GitHub. Both previously failing Java tests passed in the final shard.

## Closure

LIB034 is integrated and its focused scope, specification and exhaustive remote acceptance are complete. No outstanding functional acceptance failure is identified. LIB032, D260, PLAT078, D281 and I195 remain completed; no new decision, broader terminal portability or widget framework is claimed. The independent I166 timing failure is recorded as an observation, not a proven fixed defect. Live Issue and Project coordination are separate; Project projection and native hierarchy were not independently verified by the available connector.
