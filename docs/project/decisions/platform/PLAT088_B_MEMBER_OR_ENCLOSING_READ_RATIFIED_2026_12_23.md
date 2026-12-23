# PLAT088 — Member-or-enclosing reads without a by-name lexical view (RATIFIED — candidate B, 2026-12-23)

Issue: [PLAT088 #1588](https://github.com/protoslang/protos/issues/1588). Base: `main` 3ce82af2e. Status: RATIFIED — candidate B, limited to reads, explicitly approved by the owner on 2026-12-23 ([approval record](https://github.com/protoslang/protos/issues/1588#issuecomment-7982231170)). Implemented by [PR #1600](https://github.com/protoslang/protos/pull/1600), integrated as [`73f01ec3`](https://github.com/protoslang/protos/commit/73f01ec3c16268fc47751c3a31bea4c031b0b12a); see the [publication evidence](../../evidence/PLAT088/2026-12-23-member-or-enclosing-read-publication.md).

## 1. Decision

In `{ x: x }`, the read of `x` selects the member of the object under construction while it is present, and otherwise the enclosing lexical binding. When the analyzer proves that the enclosing Closure binding is present and nearest, the lowerer emits one operation, `LoadMemberOrEnclosing(name, construction, enclosingValue)`. The operation tests the member and falls back to the value read directly from the binding's own storage.

Such a read no longer requests a by-name lexical view, so it no longer materializes the Closure root frame. Every other site keeps live lexical selection.

## 2. Constraints and invariant check (GITHUB021)

| Invariant | Result |
|---|---|
| PLAT087-C/A2: the root frame stays virtual, except on the redefinition-guard slow path and when `context` is observed | Preserved; one unintended materialization is removed |
| PLAT084 disposition 5: materialize only when observation requires it | Preserved |
| PLAT035: Bytecode DSL is the only backend | Preserved |
| Suspension is out of scope (PLAT086) | Unchanged |
| Normative lookup and `context` contracts in `spec/` | Unchanged; a present member holding `null` still wins |

No ratified decision is reopened.

## 3. Prior art

| System | Mechanism | Contribution |
|---|---|---|
| GraalPy `vm-ee-25.6.5.1` | `PBytecodeDSLRootNode.LoadFromDictOrCell`, emitted by `RootNodeCompiler.emitNameCellOperation` | Selected shape: same problem (`class A: x = x`), same DSL |
| GraalJS `vm-ee-25.6.5.1` | `Environment.findVar`, `WithVarWrapperNode`, `WithTargetNode` | Property test, then the resolved slot (measured alternative) |
| GraalJS `vm-ee-25.6.5.1` | `Scope.hasNestedEval` | Moves variables to a scope frame (basis of candidate C) |
| TruffleRuby 3fd2a83eed99 | `RubyBinding` holds the `MaterializedFrame` | Comparable to the retained `context` behavior |
| Pkl 7aa945e20a80 | `VariableResolution`, `ReadLexicalLocalPropertyNode` | Compile-time resolution, without the dynamic member test |
| CPython 3.13 | `LOAD_FROM_DICT_OR_DEREF` | Same mechanism outside Truffle |
| V8 81f2d3a8c493 | `LoadLookupContextSlot`, `Scope::MustAllocateInContext` | Resolved slot if not shadowed; context allocation under `eval` |

The sources of Espresso, Sulong and SimpleLanguage were not reviewed. Little was expected from them because their locals are resolved statically.

GraalPy passes the cell and reads it only when needed. Protos passes the value already read; the read has no effects because the binding is proven present.

## 4. Candidates and scoring (1–5)

- **A:** status quo or deferral.
- **B:** selected.
- **C:** B, plus moving the bindings of Closures that observe `context` to a scope frame.
- Rejected without scoring: copying locals to a dictionary (GraalPy `GetFrameLocalsNode`), because `context` must be a live view.

| Dimension | A | B | C | Reason |
|---|---|---|---|---|
| Correctness | 4 | 5 | 4 | A materializes without observation; C changes more cases |
| Protos alignment | 2 | 5 | 3 | B adds no language concept |
| Pay for what you need | 2 | 5 | 2 | A charges the whole root; C pays for unmeasured cases |
| Grow as you need | 3 | 5 | 4 | B can be extended to C |
| Future-option resilience | 3 | 4 | 4 | MEDIUM confidence |
| Scalability | 1 | 4 | 4 | Large roots fail to compile under A (MEDIUM) |
| Conceptual simplicity | 4 | 4 | 2 | C adds a second storage rule |
| Portability | 3 | 4 | 3 | Static resolution does not depend on Truffle |
| Runtime cost | 1 | 4 | 3 | B measured in code size only (MEDIUM); C unmeasured (LOW) |
| Failure/operability | 2 | 4 | 3 | A loses compilations; some roots grow under B |
| Reversibility | 4 | 5 | 3 | B is internal and local |
| Evidence maturity | 5 | 4 | 2 | B has a prototype; C has precedent only |

## 5. Evidence

Local diagnostics on the JVM, on base `3ce82af2e` (before PRs #1595 and #1598), with `engine.TraceCompilation`. They measure compiled code size, not speed, on one reduced input and one Markdown workload.

| | Base | B |
|---|---|---|
| Markdown roots failing with `code is too large` | 3 | 1 |
| Reduced 25-slot `x: x` input, Tier 1 | 334,598 B | 202,795 B |
| Same input with direct reads (control), Tier 1 | 181,293 B | 181,293 B |
| Common Markdown roots, Tier 1 (two runs) | — | −9.1 % / −9.2 % |

`Blocks.protos` `2866+19156`, the failing root of the issue, now compiles in both runs (about 548 KB). The 11 focal test classes (285 tests) and `make check-all` pass locally.

The alternative that branches in bytecode produced 0.6–0.7 % less Tier 1 code. The selected shape was preferred because it is a single operation with the closest precedent.

## 6. Known costs and strongest argument against

- `BlockMarkers.protos` `4678+1242` grows 17–18 % and `Source.protos` `5820+227` grows 31–34 % in Tier 1. `Parser.protos` `1408+2178` grew from 105 KB to 180 KB in Tier 2 in the one comparable pair. Their initial IR shrinks and their final IR grows. The cause is unknown; none of them fails to compile.
- There is no speed measurement.
- The enclosing binding is read even when the member wins.

## 7. Stress and escape path

- Contexts, Tasks and Actors: no new shared state.
- Unwind and cancellation: the enclosing read has no effects.
- Native Image: no reflection is added; not tested.
- Regret scenario: `context` observation becomes common in hot roots, or root growth becomes widespread.
- Escape path: add C, or remove the operation and return those reads to the existing view. Neither changes semantics or data formats.

## 8. Deferred

- Assignments `name = …` to a member that may be absent: they keep the existing view.
- Candidate C.
- `Inlines.protos` `2914+4987`, which still failed with `code is too large` on the measured base. PR #1598 made it install separately.
- The `TreeParser` OSR case reported in the issue. It has no lexical-view operation, so this decision does not address it; [PERF085 #1576](https://github.com/protoslang/protos/issues/1576) keeps it.
- The cause of the growth in section 6.

Deferral is safe: each item keeps its current behavior or does not depend on B.

## 9. Ratified extension: module bindings (2026-12-23)

The owner approved extending candidate B to module names read directly inside an object body ([approval record](https://github.com/protoslang/protos/issues/1588#issuecomment-7987702762)). [PR #1614](https://github.com/protoslang/protos/pull/1614) implements it, integrated as [`4785bf4b`](https://github.com/protoslang/protos/commit/4785bf4b6290ccec01d898b936e83f358b24dfae).

- **Rule:** `LoadMemberOrGlobal(name, lexicalDepth, construction)` selects the member while it is present, otherwise the module binding. When both are absent, live lexical selection completes the lookup.
- **Precedent:** GraalPy `vm-ee-25.6.5.1`, `PBytecodeDSLRootNode.LoadFromDictOrGlobals`.
- **Difference from section 1:** the module is read only when the member is absent. A module binding can be removed, so an earlier read could fail where the member answers.
- **Invariants:** the results of section 2 still hold. Reads that an observed `context` could shadow keep live lexical selection.
- **Still deferred:** the items of section 8. Prelude names read inside an object body were also deferred here; section 10 covers them.

Measurements: [PERF086 evidence](../../evidence/PERF086/2026-12-23-prelude-and-object-body-module-reads.md).

## 10. Ratified extension: bindings outside the module (2026-12-23)

The owner approved extending the read of section 9 to prelude names ([approval record](https://github.com/protoslang/protos/issues/1588#issuecomment-7999282024)). [PR #1628](https://github.com/protoslang/protos/pull/1628) implements it, integrated as [`4584dc90`](https://github.com/protoslang/protos/commit/4584dc90edaa413f898a3b713060f9108a151cff).

- **Rule:** `LoadMemberOrGlobal` selects the member while it is present, otherwise the module binding, otherwise the nearest binding in the scopes outside the module. When all are absent, or the module has no property storage, live lexical selection completes the lookup.
- **Precedent:** GraalPy `vm-ee-25.6.5.1`, `PBytecodeDSLRootNode.LoadFromDictOrGlobals` with `ReadGlobalOrBuiltinNode`, which continues from globals to builtins.
- **Invariants:** the results of section 2 still hold. Reads that an observed `context` could shadow keep live lexical selection.
- **Still deferred:** the items of section 8.

Measurements: [PERF086 evidence](../../evidence/PERF086/2026-12-23-object-body-prelude-reads.md).
