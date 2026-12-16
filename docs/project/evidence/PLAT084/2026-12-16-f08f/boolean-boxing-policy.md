# PLAT084 F08F — Boolean boxing policy investigation and ratification evidence

Date: 2026-12-16. Owner: [PLAT084 #1366](https://github.com/guillermomolina/protos/issues/1366). Tested PROTOS_REVISION=[`e52bf22e64b44f675edc6598dfbf352822df9ee8`](https://github.com/guillermomolina/protos/commit/e52bf22e64b44f675edc6598dfbf352822df9ee8), 0.4.298-SNAPSHOT, GraalVM CE 25.6.5.1+2.1. This is a fixed research baseline, not a new product publication. [Ratified F08F-R1](../../../decisions/platform/PLAT084_F08F_R1_BOOLEAN_BOXING_POLICY_RATIFIED_2026_12_16.md).

## Evidence identity

The four owner-supplied archives were re-read and their SHA-256 digests independently recalculated in the active interaction. Raw archives are retained by the owner, not uploaded to this repository.

| Archive | Bytes | SHA-256 |
| --- | ---: | --- |
| `batch1a-20261216T111149Z.tar.gz` | 55,107 | `cc7f2ad57e0a2a82cc2decf74d2ff8dd74a4f49a8a18c0158ec8a1fe164d5e2e` |
| `batch1b-20261216T111641Z.tar.gz` | 6,600,993 | `f1c10f54dd9998d38df6b63c7c50427380b3352620f88aa704a63ade07868cfa` |
| `batch1c-20261216T113041Z.tar.gz` | 23,393 | `ae4641ba6e7642b6a6aeab2043a4cc2eb5384038393df52084bab412c9600970` |
| `batch2b-20261216T114500Z.tar.gz` | 43,494 | `a5801f0b601386ba318d6f4c9e187b494b7d768235e56ef0149be4733f2cd799` |

All four result.json records report zero production edits, unchanged original checkout and successful batch acceptance. Generated root SHA-256 `f2136a581921bc4629525495dba8a6fbfac444ca19deaec02abd1d7ee7c0ded5`, 11,566,747 bytes, 196,174 lines. The generated source is reproducible between isolated builds; textual occurrence counts are not dynamic execution counts.

## Observations

- Batch 0 and 1A: I110 enabled boolean boxing elimination in [30b5c617f](https://github.com/guillermomolina/protos/commit/30b5c617f); I115 deliberately removed it in [bd52355bb46607ed1dd6ef842c4d450c5269ad48](https://github.com/guillermomolina/protos/commit/bd52355bb46607ed1dd6ef842c4d450c5269ad48), reconciled by [3a73e2d4a](https://github.com/guillermomolina/protos/commit/3a73e2d4a). Isolated Maven focal tests: 147/147 in nine classes, zero failures/errors/skips; no missing classes.
- Batch 1B: BCI guard PASS; 558 transitions, 556 proven, two dynamic, zero risk/unknown. Separate BCI compilation report: 18 completed, ten generated-root compilations, zero permanent/BCI/PE failures. Other builtin roots in that separate report do show deoptimizations; this is not a universal zero-invalidation claim. Selected bubble-sort root `protos-root:c3a2b916f4bbd373`, checksum 53,664,000 in catalog, directed and natural runs. Natural Tier 1/2 complete; Tier 2 IR 1972/1992, machine code 12,009 bytes. Directed Tier 2 BGV captured, not exhaustively semantically analyzed.
- Batch 1C: ten timing runs plus three stability traces, all checksums correct. Five processes each at 600 and 6,000 sorts: medians 1.619648 s and 2.019248 s, MAD 0.102359 s and 0.153561 s, paired delta median 0.399035 s. Process elapsed time includes JVM startup/warmup; not a pure throughput or matched A/B claim. Three traced processes each show one Tier 1 and one Tier 2 completion for the selected root, no recorded invalidation, deoptimization or split events. Identical reported IR sizes 2124/3063 (Tier 1), 1972/1991 (Tier 2); code sizes 15,706 and 12,009 bytes. Identical sizes do not prove identical machine-code bytes.
- Batch 2B: seven checks exit zero (two guards plus five javap classes). LocalAccessor guard 157 sites, 106 PE-reachable proven, 51 not reachable; Bytecode API guard 44 sites, nine boundary-cut, 35 not reachable. Both report 372 PE roots and zero risks, unknowns, ambiguities or topology drift. Structural guards are not proofs of compiled allocation behavior.

## Mechanism and comparison

The pinned [Protos root annotation](https://github.com/guillermomolina/protos/blob/e52bf22e64b44f675edc6598dfbf352822df9ee8/src/main/java/com/guillermomolina/protos/execution/bytecode/activation/ProtosBytecodeRootNode.java#L163-L175) retains long and double. `ProtosRichCompareLtNode.doLL/doDD` compute a primitive boolean, write it via `LocalAccessor.setBoolean` and return a separate continuation-status boolean. `LocalAccessor.setBoolean` delegates to `BytecodeNode.setLocalValueInternalBoolean`; its default implementation calls `Boolean.valueOf` and `setLocalValueInternal`. Generated `specializeSlotTag` specializes Long and Double, otherwise OBJECT. `RequireCanonicalBooleanResultFromLocal` binds the object result, clears the temporary and consumes the canonical boolean via `booleanValue`. Canonical Boolean references do not require a fresh Boolean allocation per comparison. `getBoolean` delegates to a typed accessor that still retrieves an object and unboxes it under this policy, and transfers/invalidate-throws `UnexpectedResultException` on a type mismatch. The API evidence is from the installed `org.graalvm.truffle.truffle-api-25.6.5.1.jar`, SHA-256 `2f4a0b4f619ba365a224c1188b9eed6337d53a50e6ed2a8d011b8a54a2f94478`.

- [GraalJS Bytecode DSL V2 root](https://github.com/oracle/graaljs/blob/9d3df3bf885faf268185587bb6c1de268c46fa91/graal-js/src/com.oracle.truffle.js/src/com/oracle/truffle/js/nodes/bytecode/JSBytecodeRootNode.java#L275-L288): `enableYield = true`, boxing elimination int and double, no boolean. Exact DSL development commit, not main; remote branch name not independently established.
- [GraalPy DSL root](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/PBytecodeDSLRootNode.java#L351-L365): yield enabled, boxing elimination int, no boolean. Host int is not a guest representation precedent for Protos.
- [TruffleRuby WriteFrameSlotNode.writeBoolean](https://github.com/truffleruby/truffleruby/blob/9c129173b0a6ee918ad60952f9216df99af4634b/src/main/java/org/truffleruby/language/locals/WriteFrameSlotNode.java#L48-L51): guarded Specialization with Frame.setBoolean, a typed frame precedent, not a global DSL boxing policy. SimpleLanguage is an informative DSL demonstration, not production justification for a Protos change. The comparison is bounded to this DSL policy, not a new whole-runtime survey.

## Disposition and limitations

Retain the existing I115 policy. No alternative production Java is justified by these data; no candidate was built and no matched boolean-enabled A/B test was run. No claim of absolute absence of boxing in the final compiled graph, general performance superiority, Native Image acceptance, current-main revalidation, or integrated Phase 10 acceptance. No product tests were rerun during documentation publication. Preserve separate [BUG058 #1543](https://github.com/guillermomolina/protos/issues/1543) and Phase 2/4 work; both unchanged strict audit modes remain mandatory for final PLAT084 acceptance.
