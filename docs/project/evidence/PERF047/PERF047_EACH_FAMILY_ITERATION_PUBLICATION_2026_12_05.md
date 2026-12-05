# PERF047 — Specialized each-family iteration publication and acceptance

Date: 2026-12-05. Non-normative implementation evidence.

## Publication identity

- Owning issue: [PERF047 #1168](https://github.com/guillermomolina/protos/issues/1168).
- Product baseline: [379c6fa63685c39a5954cfbd577bfda3b4df8e75](https://github.com/guillermomolina/protos/commit/379c6fa63685c39a5954cfbd577bfda3b4df8e75).
- PR candidate: [a17940c3cbd0bc1e7806ed7deb3cee21154ec12a](https://github.com/guillermomolina/protos/commit/a17940c3cbd0bc1e7806ed7deb3cee21154ec12a).
- PROTOS_REVISION: [ea31c4ce604d65c57df383c75faeb7b989a3dc59](https://github.com/guillermomolina/protos/commit/ea31c4ce604d65c57df383c75faeb7b989a3dc59).
- [PR #1311](https://github.com/guillermomolina/protos/pull/1311) merged into main on 2026-12-05 at 14:27:00 UTC. GitHub reports 24 changed files, 1,930 additions and 74 deletions.
- Development version remains 0.4.286-SNAPSHOT. Independent [changelog fragment](https://github.com/guillermomolina/protos/blob/ea31c4ce604d65c57df383c75faeb7b989a3dc59/changelog/pending/PERF047.md); no normative specification changes or per-commit version bump.

## Bounded implementation and disposition

| Mechanism | Disposition | Published behavior and limitations |
| --- | --- | --- |
| Array primitive generations | IMPLEMENT | Specialized primitive advances into existing generated local accessors; homogeneous storage proves the carrier without inspecting each element. Mixed and large Integer references retain exact semantics. |
| Bytes | IMPLEMENT | Independent compact octet snapshot, unsigned guest long values, no eager per-element boxing. |
| Map and IdentityMap | IMPLEMENT | Reuse the published interleaved association generation, support single-binder key-only traversal, and retain exact ordering and identity. Inherited selection caches guard concrete receiver class, shape, parent and method/call selection. |
| Environment | IMPLEMENT | Share portable association preparation with the structured path; single-binder iteration receives names in canonical order. |
| Vector and Matrix | IMPLEMENT | Copy the existing storage once at entry; retain long, double or reference generation and row-major Matrix traversal. Eligible literal callbacks use the common internal loop. |
| Generic each/for lowering | IMPLEMENT | Reuse one internal iteration loop for admitted indexed, association and Range selections. Preserve ordinary argument-first dispatch when admission declines; no new general-purpose execution framework. |
| Set and IdentitySet | DEFER further specialization | Keep composition in Protos. The existing [Set](https://github.com/guillermomolina/protos/blob/ea31c4ce604d65c57df383c75faeb7b989a3dc59/protos/lib/collections/set/module.protos) and [IdentitySet](https://github.com/guillermomolina/protos/blob/ea31c4ce604d65c57df383c75faeb7b989a3dc59/protos/lib/collections/identity_set/module.protos) module methods forward an element/marker callback to the underlying map and invoke the supplied block with the element; both return the exact set. Regression cases cover missing second argument as null, empty noninvokable callback and result identity. Elimination of the remaining composed callback is not established; no new native mechanism is justified by the available evidence. |
| Range / eachStep | KEEP | Preserve the prior accepted PERF045 mechanism and existing other Range paths; no separate speedup or convergence claim for eachStep. |
| Projected foreign each | DEFER optimization; reject native snapshot substitution | [ProtosForeignEachCall](https://github.com/guillermomolina/protos/blob/ea31c4ce604d65c57df383c75faeb7b989a3dc59/src/main/java/com/guillermomolina/protos/execution/foreign/api/ProtosForeignEachCall.java) explicitly owns one-at-a-time provider pull, ordered admission, callback completion before later pulls, and exact receiver result. D188/D192 do not justify substituting a native snapshot or moving guest callbacks into the provider. No foreign production change. |
| String | Separate ownership | PERF060 #1291 owns String representation and traversal; no reopening or duplication here. |

Production changes are limited to six existing Java source files: ProtosBytecodeRootNode, ProtosStructuredEachCalls, CanonicalToBytecodeLowerer, ProtosIndexedSnapshot, ProtosVectorValue and ProtosMatrixValue. Reuse existing Bytecode DSL specialization, structural lookup, published generations and suspension machinery. No new public semantics. Guest primitives remain long, double and boolean; byte arrays are private octet storage.

The implementation review used existing Truffle precedents, including GraalPy SequenceStorageNodes.GetItemScalarNode typed storage reads and MemMoveNode.doArrayBasedMove / MemCopyNode.doArrayBasedCopy concrete-class cache guards (Specialization and Cached). This record does not claim a new independently pinned cross-language comparison or fresh compilation-graph acquisition. The exact product source and regression tests remain available in the merged PR.

## Local validation

Maintainer-supplied Maven transcripts:
- Initial focused run: 188 tests, zero failures, errors or skips; BUILD SUCCESS; 39.085 s.
- Final focused run: 199 tests, zero failures, errors or skips; BUILD SUCCESS; 60 s. ProtosPerf047IndexedSnapshotTest: 9/9 PASS. Runs overlap; do not sum them as unique tests.
- Maintainer reports all applicable local checks and tests pass, including the final check-all gate and clean git diff --check. PR records all five PE validators as PASS; individual complete PE transcripts are not retained here.

Coverage includes primitive and reference generation preservation, unsigned octets, exact Integer above Long.MAX_VALUE, snapshot independence across mutation and widening, polymorphic site reuse, shared Shape/different class and parent guards, canonical selection and redefinition, genuine callbacks and local call override, inline physical root topology, exact receiver identity, suspension without prefix replay, error/non-local return, and Protos conformance additions. Two PE baseline inventories were updated for the implementation; no guard bypass is claimed.

## Remote exhaustive validation

[CI run 47523167825](https://github.com/guillermomolina/protos/actions/runs/47523167825), mandatory FULL pull-request profile.

- Initial attempt: 18/20 jobs PASS. [Core shard 2](https://github.com/guillermomolina/protos/actions/runs/47523167825/job/145684372034) recorded 806 passing cases out of 807 listed, and infrastructure-aborted on the 10,000-deep recursive Closure regression. The aggregate failed as required. The exact test blob SHA 4229f3af7e05d23bb2abc5f479e4ff1332f8f29f is identical at baseline and candidate. The log does not expose the original exception; this is consistent with known intermittent BUG044, not proof of its exact cause or proof that PERF047 cannot influence reproducibility.
- Final attempt: 20/20 jobs PASS, including all Java partitions, compilerability, Native Image, foreign, both Core shards, all six library shards and the mandatory aggregate. [Core shard 2](https://github.com/guillermomolina/protos/actions/runs/47523167825/job/145705206467): 807 passed, 0 failed. [Required aggregate](https://github.com/guillermomolina/protos/actions/runs/47523167825/job/145706452107): success. No product or test changes between attempts; one candidate commit in the PR.
- The successful rerun permits ordinary integration but does not establish a BUG044 fix. [BUG044 #1225](https://github.com/guillermomolina/protos/issues/1225) remains separately blocked by [oracle/graal #15311](https://github.com/oracle/graal/issues/15311). The recursion test was not weakened or removed.

## Evidence limits and completion scope

The published bounded implementation and regression acceptance are complete. No new benchmark campaign was requested; no fresh timing comparison, code-size measurement, Tier-1/Tier-2 graph acquisition, universal parity or measured speedup is asserted. Historical PERF045 structural evidence (run T1 371 vs 378 and T2 261 vs 271 at its own measured revision) remains with [PERF045 #889](https://github.com/guillermomolina/protos/issues/889) and does not establish a result for these families. The original broad quantitative goal is explicitly unestablished and deferred, not checked off as measured. Residual Set/IdentitySet composition and projected foreign optimization likewise remain deferred without an invented production path or a new issue allocation. The completion record applies to the implemented slice and its validated integration; any future quantitative investigation needs its own justified scope.
