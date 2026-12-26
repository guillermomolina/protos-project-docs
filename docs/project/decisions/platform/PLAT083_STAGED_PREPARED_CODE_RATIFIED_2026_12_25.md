# PLAT083 — Staged delivery and slow-path roots of prepared code (RATIFIED, 2026-12-25)

Issue: [PLAT083 #1241](https://github.com/protoslang/protos/issues/1241). Implementation: [I190 #1249](https://github.com/protoslang/protos/issues/1249). Status: both points were explicitly approved by the project owner on 2026-12-25. Implemented in [`60fcc47c`](https://github.com/protoslang/protos/commit/60fcc47c2713dfa457c0e6bc68cb5852a1a37230) ([evidence](../../evidence/I190/I190_PUBLICATION_AND_VALIDATION_2026_12_26.md)).

## 1. Decisions

**Two stages** ([record](https://github.com/protoslang/protos/issues/1241#issuecomment-8074100039)). I190 continues on a new branch from `main`:

1. Prepared code, while the Java lexer and parser remain the production frontend. The Java frontend also produces the prepared code at build time.
2. Switch to the Protos parser and remove the Java one, only if stage 1 confirms the criterion of [PERF088 #1716](https://github.com/protoslang/protos/issues/1716): at most 50 ms on Native for the import and first parse of a short program.

**Slow-path callback roots** ([record](https://github.com/protoslang/protos/issues/1241#issuecomment-8074140324)). Prepared code does not contain the separate roots of inline callbacks. When a slow path first needs one, the module's source is compiled again and the root is created from that compilation, over the original declaring root.

## 2. What changes in earlier decisions

| Decision | Change |
|---|---|
| [PLAT083-B](PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md) | Order only: the Java frontend stays during stage 1. The final architecture is unchanged |
| PLAT083-C-R1, item 4: prepared code is never lowered again | Exception for these callback roots only |
| [PLAT089-B](PLAT089_B_DEFERRED_SLOW_PATH_CALLBACK_ROOTS_RATIFIED_2026_12_25.md), section 3: prepared code must emit these roots eagerly | Replaced |

Prepared code still keeps no canonical tree, and there is no new public format. `spec/` is unchanged.

## 3. Alternatives

- **Emit the roots eagerly.** Before PLAT089-B this produced 7,131 roots and 370,839 instructions for `Scanner.protos`, instead of 13 and 2,849.
- **Store the canonical definition in prepared code.** Contradicts PLAT083 and adds a second format.
- **Merge the existing `i190` branch.** A simulated merge into `main` gave 32 conflicts and would join both stages.

## 4. Prototype

A test, `ProtosRecompiledCallbackRootTest`, compiles each source twice and identifies a callback by the position of its plan cell in the declaring bytecode group. Run by the maintainer on 2026-12-25, uncommitted, on the local branch `i190-prepared-code`:

- All 765 callbacks of the Core and frontend sources listed in `sources.txt` matched. Both compilations gave the same instructions, declaring root and source position. The roots lowered from each compilation over the original declaring root had the same instructions.
- A program with non-standard receivers gave the same result using only roots from the second compilation. It covers captures, nesting and a caret return.
- 27 tests, 0 failures, including the two existing classes for closure roots and guarded regions.

## 5. Limits and pending work

- The prototype compiles both versions in one process. It does not restore serialized code.
- Each production Java change still needs its verified precedent in another Truffle language.
- Stage 2 must show that the private frontend never needs this path to compile its own sources, because it would need itself.
- The first slow-path use pays for compiling the module again. That cost has not been measured.
