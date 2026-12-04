# PERF057 — Generated lexical ranges: publication and validation

Date: 2026-12-04.

## Publication and scope

- Owning issue: [PERF057 #1286](https://github.com/guillermomolina/protos/issues/1286).
- PROTOS_REVISION: [df0cf5867b85804b9e163e6ecaa9e435042541cf](https://github.com/guillermomolina/protos/commit/df0cf5867b85804b9e163e6ecaa9e435042541cf).
- Source version: 0.4.285-SNAPSHOT; not a distributed release claim.
- Commit: PERF057: replace manual lexical accessors with generated Truffle ranges.

The published delta modifies four production Java files (CanonicalToBytecodeLowerer, ProtosBytecodeRootNode, ProtosBytecodeLexicalFrameView and ProtosBytecodeTagTreeNodeExports), eight existing regression/diagnostic test files, five PE topology inventories, pom.xml and CHANGELOG.md. No specification changes or new production classes. Immutable lexical metadata no longer constructs physical accessors in builder emission. The generated LocalRangeAccessor is published once per nonempty Closure root; inline Context publication receives separate generated parameter and own-local ranges. A single metadata scan resolves offsets for each reflective frame view. Reads, writes and native clearing retain the original frame authority, capture identity, dynamic overflow, guest null versus absence, and early read-only tooling visibility. Existing selected-callback plan reuse is preserved.

## Precedents and architectural evidence

The [PLAT083 replay audit](https://github.com/guillermomolina/protos-project-docs/blob/4be003e350d2109f1db113fadcdf6bbcf2331/docs/project/evidence/PLAT083/2026-12-04-c-bytecode-replay-and-lexical-layout-audit.md) established a concrete replay incompatibility: symbolic SerializationLocal does not expose physical offsets. The generated-only LocalAccessor.constantOf was used manually before this change. Relevant exact-version precedents are [GraalPy RootNodeCompiler.compileRootNode](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/compiler/bytecode_dsl/RootNodeCompiler.java#L531-L595) (post-create metadata), [CopyArguments/CreateCells/InitFreeVars and DeleteLocal](https://github.com/oracle/graalpython/blob/8315e7d6ba8203d81e1c444400f2644b2793e406/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/nodes/bytecode_dsl/PBytecodeDSLRootNode.java) (generated constant accessor operands and native clearing), and [TrufflePascal BindScopeLocals](https://github.com/d45h71/TrufflePascal/blob/fcae9007500369dd194c7e09c932fd4807d64fa8/language/src/main/java/org/trufflepascal/bytecode/PascalBytecodeRoot.java#L137-L144) (generated range publication). The latter uses different tagging and does not establish Protos early-root or replay semantics by itself. Retain the prior PLAT036/D179 frame-backed semantics. No new bootstrap architecture is approved here.

Maintainer-executed isolated range probe, Truffle 25.6.5.1: serialization before execution, 417 bytes; original and restored operation ranges, reparse, native presence, disjoint ranges, invocation isolation, one publication each, early RootTag before publication and early public local access all PASS. This is a bounded DSL probe, not an integrated Protos bootstrap roundtrip.

## Validation

Maintainer-supplied focal logs: 221 tests cumulatively green after correcting targeted failures and the inline Map.each fixture; not a single 221-test all-green invocation. Coverage includes ordinary and inline lexical scopes, native presence, removal/recreation, captures, preexisting Context identity, reparse, independent invocations, compact calls and first RootTag observation. The final inline fixture explicitly entered the intended inline path. Owner subsequently confirmed clean diff check, all local tests passing and product push after selecting make check-all as the final local gate. Full final transcript was not supplied; make test and make test-all were explicitly not requested locally. [Remote CI run 47411925106](https://github.com/guillermomolina/protos/actions/runs/47411925106) was in progress at inspection; no exhaustive CI or new native acceptance result is claimed.

All four source guards passed; 111/111 guard self-tests (40+18+21+32). The new removeBinding range.clear index is BOUNDARY_CUT by the existing Truffle boundary; two historical loop-index risks remain registered and are not structurally proven PE-safe. No new unbaselined sites, reachability drift, unknown PE reachability or new PE risks. LocalAccessor: 133 sinks, 84 PE-reachable proven, zero risks. Bytecode API: 44 sinks, zero PE-reachable risks. Generated BCI: 551 transitions, 549 proven, 2 dynamic exception-table transitions, zero risky/unknown. Dynamic BCI check: 51 compilations (43 generated Protos roots), zero permanent or PE-constant failures.

### Partial evaluation acceptance

The owner accepted one entry operation per nonempty Closure root as a candidate conditional on elimination by partial evaluation. The pre-publication working tree corresponding to the published production delta was captured on JVM in separate Tier 1 and Tier 2 processes using the opt-in ProtosPerf038ICompilationGraphTest identity target. Selector: protos-root:d18824cf552fb092; source primitive-method-call.protos, start 39 length 5. Both captures warmed once, reached cached bytecode, published the range before compilation, compiled at the requested tier, returned 1 and remained valid. Identity bytecode: EnterRoot, BindLexicalFrameRange, CopySuppliedArguments, load.local$Long, EpilogForReturn, return.

The earlier diagnostic inspection of the supplied BIGV 7.0 files (compilations 4171 and 4172) reported the following graph results. The reader was a diagnostic Python implementation based on Graal's binary format, not the official IGV executable. BGV acquisition by itself is not proof of elimination.

| Graph/check | Tier 1 | Tier 2 |
| --- | ---: | ---: |
| After TruffleTier nodes | 107 | 50 |
| After low tier nodes | 125 | 61 |
| Residual publication calls | 0 | 0 |
| Dynamic lexicalFrameRange reads/writes | 0 | 0 |
| Publication synchronization monitors | 0 | 0 |

The initial PEGraphDecode graphs contained the field load; it was absent in the selected After TruffleTier graphs and remained absent after low tier. The Tier 1 residual invocation was OptimizedCallTarget.lastTierCompile, unrelated to publication. This establishes elimination in the examined identity root, not every possible guest root, interpreter cost, or general throughput. The opt-in historical run target was reconciled with the already-published GetMethod/CallBinaryMethod path; its separate graph acquisition was not rerun.

## Disposition and residual scope

Published implementation accepted by owner with local checks green. No new comparative compilation-time, heap, Native Image or throughput measurements were acquired; no speedup is asserted. Do not repeat benchmarks solely for closure. Record the implementation-alignment result, the bounded PE elimination witness and remaining limitations without treating this as completed bootstrap serialization. [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) retains exact candidate C technical ratification, and [I190 #1249](https://github.com/guillermomolina/protos/issues/1249) retains integrated metadata/constant-codec reconstruction, serialization replay, Native and cutover acceptance. Reuse the published change and probe evidence; do not overwrite active i190-b work, invent a new codec, or infer that either issue is unblocked. CI remains a separate publication-validation obligation.
