# PERF053 — Captured control inlining and numeric negation

Date: 2026-12-04.

- Owning issue: [PERF053 #1270](https://github.com/guillermomolina/protos/issues/1270).
- Product publication: [d8314be256e0cc667239ef166c595e4e02fcbc9d](https://github.com/guillermomolina/protos/commit/d8314be256e0cc667239ef166c595e4e02fcbc9d), main, 0.4.274-SNAPSHOT; parent 898b4a8e2b7de0381083d27dca1eea2544ec6588.
- Independent from [I190 #1249](https://github.com/guillermomolina/protos/issues/1249); preserves the accepted I115 internal execution model. No normative specification or parser changes.

## Motivating diagnostic and implementation

The initial local I190-B development diagnostic (unpublished 0.4.271-SNAPSHOT, not the published parent) identified the ordinary Protos Cursor.peek method:

```protos
peek: () => {
    result: -1
    if(bytePosition < byteLimit) {
        lead: sourceBytes[bytePosition]
        result = lead
        if(lead >= 128) {
            result = Utf8.scalarAt(sourceBytes, bytePosition)
        }
    }
    result
}
```

The original method, the indexed-only variant and the nested-only variant each emitted 83 physical-root instructions excluding auxiliaries; the variant with neither construct emitted 53. All returned 72 for Hello. Only the last initially removed the materialized callback, capture transport and result cell. The diagnostic JFR observations are recorded in the issue; neither instruction counts nor compilation/deoptimization counts establish a wall-clock speedup.

The published change reuses the existing indexed-read lowering and shared contextual-control inline policy. Mixed callback creation admits a non-contextual one-argument at read, and nested literal contextual callbacks only where the existing policy proves their same-root execution. The binding proof checks exact owner identity and DIRECT access for descendant reads of owned bindings, and requires bare destinations for writes. Global and carried-cell depth checks count intervening Closure scopes from the actual whole-tree lookup/assignment site, rather than the outer callback's depth. Proven canonical Boolean conditionals do not require a separate custom callback transport branch. Escaping, unproven and context-observing shapes retain genuine activation/cell semantics.

Prefix minus and explicit zero-argument negated use NumberNegative, a specialized Bytecode DSL operation. Certified source-backed Integer and Float selections and frozen arithmetic/call provenance permit direct long and double negation. Long.MIN_VALUE and large Integers use the existing exact numeric construction/subtraction path with the admitted Prelude; other selected behavior uses existing method selection, nilary dispatch and continuation composition. The source-backed methods remain overridable. No new guest primitive type, execution backend, or cursor-specific rewrite.

## Upstream and structural evidence

Inspected [GraalPy revision 8ee905fc498226c439f5668d37a7e3e7b8369335](https://github.com/oracle/graalpython/tree/8ee905fc498226c439f5668d37a7e3e7b8369335): compiler/bytecode_dsl/RootNodeCompiler.java visit(StmtTy.If), visit(ExprTy.Subscript) and visit(ExprTy.UnaryOp) use the same structured builder and evaluate operands in order; nodes/bytecode_dsl/PBytecodeDSLRootNode.java registers PyNumberNegativeNode and implements BinarySubscript; lib/PyNumberNegativeNode.java uses GenerateUncached, GenerateInline(false), OperationProxy.Proxyable, typed Specialization for long/double, and a slot-selecting generic path; builtins/objects/ints/IntBuiltins.java NegNode uses exact negation and BigInteger overflow with the bound language; builtins/objects/floats/FloatBuiltins.java NegNode implements direct double negation. ScopeEnvironment.java analyzeBlock/analyzeName and visit(StmtTy.If) are scope-analysis/structured-control precedents, not a claim that Python has Protos's contextual Closure semantics. Protos reuses its own canonical lexical identity, presence and capture analysis rather than introducing a second runtime representation.

The two new regression classes verify the four source shapes, ASCII/non-ASCII/EOF, scalar widths, physical roots and instructions, inline RootTags, nested and captured bindings, shadowing, escaping, observable contexts, custom indexing and once-only evaluation, errors, non-local return and suspension. They verify primitive and exact numeric results, signed zero, selected custom/changed arithmetic behavior, independent sessions, physical standard-negation root elimination and terminal/non-terminal suspension.

## Maintainer-executed validation

The agent reviewed the supplied logs and published diff; it did not execute product tests.

| Gate | Recorded outcome |
| --- | --- |
| New numeric negation tests | 11 passed |
| New captured-control tests after lexical-depth correction | 14 passed |
| Broad affected Java regression selection, before final test-only correction | 1,483 selected; 1,478 passed, 1 failure, 0 errors, 4 skipped |
| Compact Task invocation assertion | Published test now requires the compact Closure header to remain unpublished during the standard numeric call, then checks the exact projected Activation, Task, deferred state and completed ReturnHome. The initial result was 9 as expected. The separate final class rerun output was not supplied. |
| LocalAccessor PE guard before baseline reconciliation | 136 sinks; 83 proven PE-reachable; 0 risks, unresolved, unknown or drift; 2 new sites |
| Final make check-all | Maintainer supplied successful final Protos phase: 1,564 passed, 0 failed; no failure reported. |

The initial stale JUnit service descriptor and fixture syntax errors were resolved without changing the product parser or disabling JUnit extensions. The last broad Java failure was the pre-optimization expectation that negated publishes a Task invocation Activation; the corrected assertion explicitly requires no premature publication. The 1,483-test selection was not rerun wholesale after that test-only change. Existing cancellation/debugger-scope and I115 bubble-sort regressions were included; no dedicated PERF053 cancellation or debugger-scope test is claimed.

The published guard baseline delta adds exactly two LocalAccessor sites (setLong and setDouble), one BytecodeNode.get site, and six generated BCI entries replacing three sequential deltas and adding three NumberNegative handlers (generic, long, double). All additions are specific to the changed operation/topology; guard implementations are unchanged. Static NOT_PE_REACHABLE classification alone is not a dynamic PE-safety proof.

## Closure boundary

The owner reported the product commit pushed and explicitly requested closure without unnecessary review. [Push CI](https://github.com/guillermomolina/protos/actions/runs/47260995050) was in progress when checked. No completed CI, native artifact release, fresh benchmark, quantified speedup, or I190/website consumer acceptance is claimed. The accepted result is structural and semantic; the original cursor implementation is unchanged.
