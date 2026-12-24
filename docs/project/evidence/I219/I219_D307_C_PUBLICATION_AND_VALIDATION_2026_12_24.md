# I219 — Default host capabilities for local programs: publication and validation

Historical, non-normative implementation evidence for [I219 #1662](https://github.com/protoslang/protos/issues/1662). It implements [D307-C](../../decisions/tooling/D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md).

## Publication

- [PR #1670](https://github.com/protoslang/protos/pull/1670): merged 2026-12-24 13:47:42 UTC.
- Baseline: [`dfb65865864e8205e278844dc944673a42585272`](https://github.com/protoslang/protos/commit/dfb65865864e8205e278844dc944673a42585272).
- Substantive head: [`7b32ae184016141b8c2359e746864546d9c10a75`](https://github.com/protoslang/protos/commit/7b32ae184016141b8c2359e746864546d9c10a75).
- Finalized head: [`881664be0d8e390c81ca3b5baf4fab94120bf8cd`](https://github.com/protoslang/protos/commit/881664be0d8e390c81ca3b5baf4fab94120bf8cd).
- Integrated revision: [`da0b27dd5fcf1f54041c48bbb65d8affd722e1a0`](https://github.com/protoslang/protos/commit/da0b27dd5fcf1f54041c48bbb65d8affd722e1a0), 0.4.357-SNAPSHOT.
- Validated revision: `fa5ddb22cd2e93fe04083078c584fdecfb437c90`, the prospective candidate that exists only in CI.
- The validated, finalized and integrated revisions have the same tree, `504a1be85679d058af193345649dd226bd47cee8`.

## Change

- **Default:** a SOURCE file, `-e`, the REPL, `run` and `debug` without a capability option receive `filesystem` over the invocation directory, `network`, `resolver`, `entropy`, `clock`, `timing` and `execution`. This is an incompatible security default.
- **Selection:** any `--allow-*` option of that set replaces the default. The new `--restricted` option grants nothing by itself.
- **No default:** `--service`, bundled Tools and embedding. `--restricted` with `--service` is accepted and has no effect, as [approved after ratification](https://github.com/protoslang/protos/issues/1662#issuecomment-8024030823).
- **Network cost:** the selector and poller thread are created on the first connection or listener.
- **Specification:** `PROCESS_IO.md` §22 owns the default. `EXTERNAL_PROCESS.md`, `ENTROPY.md`, `CLOCK.md`, `TIMING.md`, `NETWORK.md` and `FILESYSTEM.md` were reconciled.

The Truffle precedents are in the PR description.

## Validation

- Network on first use: 152 focal tests and `make check-all` passed.
- Default grants: the first focal run (374 tests in 17 classes) had 6 failures, all in tests. After the tests were corrected, the 5 affected classes passed (113 tests), and so did `make check-all`, including 1,629 Protos tests. The branch was later rebased without content changes to either commit.
- `scripts/i157-entropy-smoke.py` and `scripts/i163-clock-smoke.py`, JVM mode: PASS, with the default and `--restricted` cases.
- [FULL CI 51595550769](https://github.com/protoslang/protos/actions/runs/51595550769), attempt 1, on the substantive head: success, 33 of 33 jobs.
- [Exhaustive acceptance 51597807442](https://github.com/protoslang/protos/actions/runs/51597807442), attempt 1, on the finalized head: `ACCEPTED`.

Local builds and tests were run by the maintainer.

### Earlier CI failures

FULL CI failed three times before the last substantive commit, the last time in [run 51576358333](https://github.com/protoslang/protos/actions/runs/51576358333). `native-regressions` and `protos-foreign (ffi)` contained checks that expected absent capabilities without any option. `make check-all` does not run them. The checks now use `--restricted`, and new Native cases verify the default. Product code did not change.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Each entry receives the default; Filesystem is portable, on the invocation directory, without a migration warning | Met; JVM tests cover each entry |
| Any capability option replaces the default; `--allow-library`, `--foreign-provider-path` and `--inspect` do not | Met |
| `--restricted`, alone and combined | Met |
| An unavailable implicit grant is reported and execution continues | Implemented; verified by source reading only, with no automated test |
| An unavailable explicit grant fails before guest execution | Met |
| Services, Tools and embedding receive no default; imports and Actors inherit nothing | Met |
| Project files and environment variables do not change the result | Met by source reading |
| An unused Network grant creates no poller, selector or thread | Met; tests check that no poller exists before first use |
| Tests that assumed absent capabilities were reviewed, not weakened | Met; they now select `--restricted` |
| JVM and Native behave the same | Met for the cases run on Native: default `filesystem`, `network`, `resolver`, `execution` and `timing`, and their absence with `--restricted` |

## Limits

- The Native cases do not check default `entropy` and `clock`.
- `dist/validate_native.py` and `scripts/i185-source-lexer-native-smoke.py` were updated but not run directly for this work.
- Startup time was not measured.
- Neither the default nor `--restricted` is an operating-system sandbox.
- Interpreter lines ([D309 #1659](https://github.com/protoslang/protos/issues/1659)) and paths outside the launch directory ([D310 #1660](https://github.com/protoslang/protos/issues/1660)) are separate decisions.
