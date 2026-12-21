# PLAT087 — Always-inline lowering of standard-construct literal callbacks with declaration-frame capture (RATIFIED — candidate C, 2026-12-21)

Issue: [PLAT087 #1569](https://github.com/guillermomolina/protos/issues/1569). Base: `origin/main` e028ec0b3. Status: RATIFIED — candidate C, explicitly approved by the owner on 2026-12-21 ([owner decision record](https://github.com/guillermomolina/protos/issues/1569#issuecomment-7904104574)). Implementation: [I218 #1570](https://github.com/guillermomolina/protos/issues/1570), single issue by owner direction.

## 1. Decision
Replace the analysis-based admission of inline callbacks in
`CanonicalToBytecodeLowerer` (whitelists `admits*`, `scalarLocalNamesForRoot`,
inline storage plan) and its Closure fallback machinery with one precedent-backed
mechanism: every literal Closure argument of a standard control/iteration selector
is lowered inline by construction, and Closures capture their declaration frame
instead of per-binding cells.

## 2. Constraints and owner-approved invariants (2026-12-21)
- O1 Work against `main`. O2 No measurement baseline required.
- O3 Remove all admission whitelists; one simple mechanism; "semantics is not an
  excuse" — every Protos semantic has a Truffle precedent.
- O4 Suspension is owned by PLAT086/I217 and is out of scope; unchanged.
- O5 Approved: replace GraalPy-style cells with TruffleRuby/TruffleSOM-style
  declaration-frame capture (explicit owner exception to src/AGENTS.md rule 5
  for this scope).
- Spec: PROTOS_GRAMMAR.md (contextual `if`/`while` desugar to ordinary sends,
  overrides honoured); EXECUTION_AND_CONTROL.md (implementations may inline when
  lookup/reflection/shadowing, activation count/order, results, control transfer,
  suspension and cancellation stay identical). No normative change.
- PLAT084 hybrid lexical storage (2026-12-15): dispositions 1–3 and 12 reopened and superseded (see below).
- PLAT035 (Bytecode DSL only backend); src/AGENTS.md rules 1–4, 6, 7.

## Reopened decision: PLAT084 hybrid lexical storage (owner-approved 2026-12-21)

PLAT087-C contradicts the ratified [PLAT084 hybrid lexical storage decision](PLAT084_HYBRID_LEXICAL_STORAGE_RATIFIED_2026_12_15.md), which rejected general declaration-frame capture as a replacement for capture cells. Per GITHUB021, the conflict was surfaced after the first approval of C, and the owner then explicitly approved reopening PLAT084 (option 1).

Superseded PLAT084 dispositions:
- **1** (preserve LOCAL/CELL/NAME): the CELL classification is removed. Captured bindings are slots of the declaring frame.
- **2** (shared reference cells for lexical captures): replaced by declaration-frame capture.
- **3** (do not retain the owner's frame for ordinary captures): replaced. A Closure retains its declaring frame.
- **12** (no new assumptions): narrowed. One per-selector "standard behaviour not overridden" Assumption is authorized, with precedent in TruffleRuby `CoreMethodAssumptions`.

All other PLAT084 dispositions, PLAT084-C and PLAT083-C+ remain in force.

The two risks behind the PLAT084 rejection become mandatory I218 acceptance gates:
- **G1 cross-split profile contamination:** split copies of a root that share declaring frames must not degrade each other's specialization. This needs a focal test plus a compilation-log check.
- **G2 retention:** frame retention by escaping Closures must be bounded and documented, using a focal test of long-lived Closure memory.

## 3. Prior art (verified in sources, master)
| System | Capture | Inline/guard | Contribution |
|---|---|---|---|
| TruffleRuby | `RubyProc.declarationFrame` (MaterializedFrame); `ReadDeclarationVariableNode`/`WriteDeclarationVariableNode` with parse-time `frameDepth`, `RubyArguments.getDeclarationFrame(frame, level)` (exploded when compiled) | `CoreMethodAssumptions` (`Assumption` "core method is not overridden" per class/selector); `InlinedAddNode` `@Specialization(assumptions=...)` + `fallback` → `rewriteAndCall` → `transferToInterpreterAndInvalidate` + `rewriteToCallNode()` | Capture model; redefinition guard; slow path = genuine send |
| TruffleRuby | — | `DynamicReturnException(ReturnID)` vs `LocalReturnException` | Non-local return from block vs local |
| TruffleSOM | Blocks capture outer context frame | Parse-time inlining (`ParserAst` → `inlinableNodes.inline(...)`; `IfInlinedLiteralNode`, `WhileInlinedLiteralsNode`, `IntToDo` inlined); `MethodGenerationContext.mergeIntoScope` appends inlined block locals to the method's locals | Syntactic always-inline of literal blocks; locals become enclosing frame slots |
| GraalJS | Enclosing `MaterializedFrame` held by the function object (`JSFrameUtil.getParentFrame`, `JSArguments.getEnclosingFrame`); `isClosedOver` slot flag | n/a (control is syntax) | Frame capture without cells |
| GraalPy | `PCell` per captured variable | n/a | Status quo model; required by Python scoping, not by Protos |
| Truffle Bytecode DSL | `enableMaterializedLocalAccesses` → `LoadLocalMaterialized`/`StoreLocalMaterialized`, `MaterializedLocalAccessor`; Javadoc: "can be used to implement closures and nested functions with lexical scoping"; available in truffle-api 25.6.5.1 | — | Native realisation of declaration-frame capture |
| SimpleLanguage, Espresso, Sulong, Pkl | No comparable block/closure-control surface | — | Not materially comparable |

Not yet verified (to close before ratification): TruffleSOM `IfInlinedLiteralNode`
behaviour on non-Boolean receiver; TruffleRuby `InlinedReplaceableNode.rewriteToCallNode`.

## 4. Mechanism (candidate C, recommended)
1. **Inline by syntax.** A send whose selector is a standard control/iteration
   selector (`ifTrue`, `ifTrueIfFalse`, `whileTrue`, `each`, `for`, `caseOf`, `&&`/`||`
   closures, …) and whose callback arguments are literal Closures is lowered as
   an inline region in the enclosing root. Callback locals are frame locals of
   that root (TruffleSOM `mergeIntoScope`). No shape analysis.
2. **Redefinition guard.** Inline region guarded by receiver kind (Boolean,
   Closure, Array, …) + per-selector "standard behaviour not overridden"
   Assumption (TruffleRuby `CoreMethodAssumptions`). On guard failure:
   transfer-to-interpreter, materialize the literal Closure(s) over the current
   frame and perform the ordinary send (TruffleRuby `rewriteAndCall`). This is
   the only non-inline path; it is semantic, not an admission fallback.
3. **Declaration-frame capture.** `enableMaterializedLocalAccesses = true`; a
   Closure holds the materialized frame of its declaring root; outer bindings
   are read/written with `LoadLocalMaterialized`/`StoreLocalMaterialized` at a
   lowering-time depth (TruffleRuby `frameDepth`). Inline regions and slow-path
   Closures therefore share the same slots. Cells are removed.
4. **Return.** `return` inside an inline region is a return of the enclosing
   root; inside a materialized Closure it keeps the existing return-home
   protocol (TruffleRuby DynamicReturn/LocalReturn split).
5. **Context / by-name lookup.** Observing `context` materializes the frame and
   resolves names through the root's frame layout including inline regions.
6. **Lowering error.** A literal callback of a standard selector that the
   lowerer cannot inline is an internal lowering error, never a silent Closure.

Deleted: all control/callback `admits*`, `scalarLocalNamesForRoot` and scalar
read/assign paths, `CanonicalInlineStoragePlan`, `ProtosSelectedCallbackPlan`,
`MaterializeCurrentClosure`, `CallSelectedClosureBody`, `invokeSharedTarget`,
compact-closure argument decoding, `CreateCell`/`LoadCell`/`StoreCell`/
`CaptureClosureCells`/lexical-cell operations, `ProtosLexicalCell`,
`ProtosClosureExecutionPlanCell`, and tests pinned to admission shapes.

## 5. Candidates and scoring (1–5)
A status quo (keep extending whitelists) · B remove whitelists, keep cells ·
C recommended · D C + GraalJS-style separate scope frame for captured vars only ·
E defer.

| Criterion | A | B | C | D | E |
|---|---|---|---|---|---|
| Correctness/invariants | 3 cascading fallbacks; O3 violated | 3 slow-path Closures need cells → partial cascade | 5 | 5 | 2 |
| Protos alignment | 1 | 3 | 5 | 3 | 1 |
| Pay for what you need | 2 | 3 | 4 | 2 (capture analysis) | 3 |
| Grow as you need | 1 | 3 | 4 | 4 | 1 |
| Future-option resilience | 2 | 3 | 4 | 4 | 2 |
| Scalability | 2 | 3 | 4 frame materialization only on slow path / escaping Closures (MEDIUM) | 4 | 2 |
| Conceptual simplicity | 1 | 3 | 5 | 3 | 1 |
| Portability | 3 | 3 | 4 | 4 | 3 |
| Runtime cost | 2 | 3 | 4 escaping Closures retain whole frame (MEDIUM) | 5 | 2 |
| Failure/operability | 2 | 3 | 4 lowering error instead of silent slow Closure | 4 | 2 |
| Deferral/migration | 2 | 2 (cells redone later) | 4 one migration | 3 | 1 |
| Evidence maturity | 3 | 3 | 4 (Ruby/SOM/BDSL verified) | 3 | — |

Eliminated: A (contradicts O3, root cause), B (keeps the cascade on slow paths),
E (owner scope). D survives but adds the capture analysis O3 asks to remove.

## 6. Failure modes / counterexamples
- User override of `ifTrue` on a non-Boolean receiver → guard fails → genuine send with materialized Closure (test).
- Redefinition of standard Boolean/Closure/Array behaviour after compilation → Assumption invalidation + deopt (test).
- Non-local `return` from nested inline regions and from slow-path Closures (test).
- `context`/by-name selection inside inline regions (test).
- Long-lived escaping Closure retains entire declaring frame (memory; accepted, TruffleRuby/GraalJS do the same).
- Megamorphic receiver at a control site → permanent slow path at that site only.

## 7. Stress / future scenarios
Many Actors/Contexts: frames are per-activation, no shared state; Assumptions are
language-instance scoped like existing caches. Suspension: unchanged (O4).
Regret scenario: a future reflection feature needing per-binding identity
(cells). Escape path: re-introduce per-binding boxing only for that feature.

## 8. Incremental design
Smallest sufficient: C without D. Capabilities beyond it: none. Deferral of
frame capture (B) would require redoing every capture site later.

## 9–11. Consequences, migration, deferred
No spec change. Implementation in one I115-style phase per semantic family
(control; iteration; capture migration). Deferred: GraalJS-style captured-only
scope frame (D) unless memory retention is shown to matter.

## 12. Recommendation (approved)
C. It is the TruffleRuby/TruffleSOM model end-to-end, uses the native Bytecode
DSL materialized-local facility, and deletes the admission machinery instead of
replacing it with another analysis.

## 13. Strongest argument against
The cell→frame migration touches every capture site and many tests at once;
closure-heavy code that escapes Closures keeps whole frames alive, and the
change removes GraalPy-precedent infrastructure (requires O5).

## Acceptance
Zero compiled CLOSURE roots that are standard-construct callback bodies on TUI
desktop, ProtosEdit, lexer/parser, web; semantic tests for redefinition,
non-local return, by-name lexical selection, nested captures.
