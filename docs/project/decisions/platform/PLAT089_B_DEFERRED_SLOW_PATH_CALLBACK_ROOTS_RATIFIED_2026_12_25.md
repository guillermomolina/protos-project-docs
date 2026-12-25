# PLAT089 — Slow-path callback roots created on first use (RATIFIED — candidate B, 2026-12-25)

Issue: [PLAT089 #1726](https://github.com/protoslang/protos/issues/1726). Status: RATIFIED — candidate B, explicitly approved by the owner on 2026-12-25 ([approval record](https://github.com/protoslang/protos/issues/1726#issuecomment-8060706172)) after a bounded experiment. Implementation: [I228 #1730](https://github.com/protoslang/protos/issues/1730), integrated by [PR #1733](https://github.com/protoslang/protos/pull/1733) as [`4695bee2`](https://github.com/protoslang/protos/commit/4695bee2b5d05d98753f4ab158719824c3e97d10); see the [publication evidence](../../evidence/I228/I228_PLAT089_B_PUBLICATION_AND_VALIDATION_2026_12_25.md).

## 1. Decision

A literal callback of a standard construct runs as an inline region of its root ([PLAT087-C](PLAT087_C_ALWAYS_INLINE_DECLARATION_FRAME_RATIFIED_2026_12_21.md)). It also needs a root of its own, used only when the receiver selects another behavior.

Lowering no longer emits that root. It records the callback's definition, its binding analysis and the location of each outer local. The first slow-path use lowers the root once, under a lock, in a bytecode group of its own. Callbacks nested in that root follow the same rule.

The root reads and writes the locals of its declaring frames through the public `getLocalValue` and `setLocalValue` of the `BytecodeNode` that owns each frame, as the approved proposal described. When the kind recorded by that node disagrees with the frame, the read settles on the frame's own kind.

## 2. Problem

The separate root lowered its own nested callbacks both inline and as further separate roots, once per declaration context, so copies multiplied with nesting. `Scanner.protos` (12 KB, 68 Closure definitions) produced 7,131 roots. Lowering was 73.8 % of the samples when importing the Protos parser ([PERF089 #1722](https://github.com/protoslang/protos/issues/1722)).

## 3. Invariant check (GITHUB021)

| Invariant | Result |
|---|---|
| PLAT087-C: always inline, one simple mechanism, no admission analysis | Preserved |
| PLAT087-C section 4, point 2: Closures materialized on guard failure | Refined: the root is also created then |
| PLAT087-C section 4, point 3: `LoadLocalMaterialized`/`StoreLocalMaterialized` | Replaced for these callbacks; those instructions work only within one `BytecodeRootNodes` group |
| PLAT084-C: roots shared by compatible Contexts | Preserved: one root per plan cell, created under a lock |
| PLAT035: Bytecode DSL is the only backend | Preserved |
| PLAT083: prepared code keeps no canonical AST | Prepared code must keep emitting these roots eagerly. Replaced later on 2026-12-25: [they are created by compiling the source again](PLAT083_STAGED_PREPARED_CODE_RATIFIED_2026_12_25.md) |
| Normative semantics in `spec/` | Unchanged |

## 4. Prior art

| System | Mechanism | Contribution |
|---|---|---|
| TruffleRuby `3fd2a83eed99` | `ProcCallTargets.altCallTargetCompiler` | Compiles a block's alternative call target on first request |
| TruffleRuby `3fd2a83eed99` | `CachedLazyCallTargetSupplier` | Creates a call target once, under a lock |
| TruffleRuby `3fd2a83eed99` | `ReadDeclarationVariableNode` | Reads an outer variable by frame depth and slot |
| GraalJS `86e6ac752533` | `GraalJSTranslator` lazy translation | Translates a function on first use; its Bytecode DSL translator does not implement this |

## 5. Candidates

- **A.** Keep emitting every root in advance: the import cost remains.
- **B.** Create the root on first use: selected.
- **C.** One root per literal, reading outer bindings by name: slower for custom `each` implementations with hot callbacks.
- **D.** Do not inline callbacks nested in slow-path roots: contradicts PLAT087-C.

## 6. Experiment

| | Before | After |
|---|---:|---:|
| `Scanner.protos` roots | 7,131 | 13 |
| `Scanner.protos` instructions | 370,839 | 2,849 |
| Protos parser import, ms, median [min..max] of 5 processes | 711.40 [619.12..749.89] | 370.32 [323.13..377.96] |
| Hot custom `each`, warm mean of each of 3 processes, ms | 1.47, 1.51, 1.62 | 1.17, 0.94, 1.44 |
| Same `each`, first round of each process, ms | 335, 316, 313 | 361, 337, 359 |

The experiment read outer locals through `LocalAccessor`; the implementation (I228) replaced it, because the partial-evaluation guard could not prove that access and it could deoptimize repeatedly on mixed kinds. The "before" revision is the first PERF089 change. The machine was not idle, so the custom `each` numbers show no warm slowdown but do not show a speedup. Its first round was about 31 ms slower; the cause was not investigated. [Full results](https://github.com/protoslang/protos/issues/1726#issuecomment-8060669858).

## 7. Consequences and limits

- A program that uses a slow path pays for lowering that callback at its first use.
- Outer locals are read through a Protos operation instead of a built-in Bytecode DSL instruction.
- Prepared code (I190) does not get this reduction.
- First parses still run mostly in the interpreter; this decision does not address them.
