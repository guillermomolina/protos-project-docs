## FINAL DISPOSITION — hardware acceleration rejected, PLAT068 complete (owner-approved, 2026-12-25)

**Decision.** Protos adds no explicit hardware acceleration for the D214 `Vector` and `Matrix`:

- no explicit SIMD, including the incubating Java Vector API, and no direct use of CPU matrix instructions;
- no BLAS or other native numeric library;
- no GPU backend.

This replaces the SIMD deferral C of 2026-10-25 and answers the CPU matrix ISA, native and GPU questions that the sections below describe as open. Everything else stays as ratified: R3 private storage (`long[]`/`double[]`/`Object[]`), the lazy R2-Float packing and the strict Float `matmul`. [PLAT080](PLAT080_D_SELECTIVE_PROTOS_FIRST_LINEAR_ALGEBRA.md) also stays in force: the fundamental operations remain native, without Array intermediates.

**Approval provenance.** In the active interaction on 2026-12-25 the owner answered «mantén PLAT080 y cierra PLAT068 rechazando SIMD, BLAS y GPU». An earlier approval that day to move the algebra to Protos was not acted on: the proposal had not disclosed that it contradicted PLAT080. Once the conflict was shown, the owner chose to keep PLAT080.

**Reasons.**

| Option | Why it is rejected |
| --- | --- |
| Explicit SIMD | No current workload requires it and no guest speedup has been shown. On the JVM the Vector API needs `--add-modules=jdk.incubator.vector` and prints an incubator warning. Vectorizing the inner reduction would break D214-F1; only independent result cells are eligible. |
| BLAS | Generic kernels may reassociate or fuse sums, which D214-F1 forbids. They also add a native dependency per platform. |
| GPU | A strict D214-F1 kernel is unproven. Drivers, transfers, cancellation and isolation would add cost that no current requirement justifies. |

**Precedent.** GraalWasm uses the Vector API to implement the SIMD instructions that WebAssembly itself defines ([`oracle/graal@0cad82b8`](https://github.com/oracle/graal/tree/0cad82b8e40663ff80f958936ab4dc569b28dd03/wasm)); Protos has no such instructions. TruffleRuby ships matrix arithmetic without a hardware kernel, as the plain Ruby `matrix` 0.4.3 gem ([`truffleruby@3fd2a83e`](https://github.com/truffleruby/truffleruby/tree/3fd2a83eed9932bbf8a187950c7160260f754016/lib/gems/gems/matrix-0.4.3)). The [2026-10-24 research](../../evidence/PLAT068/PLAT068_PREDECISION_CPU_SIMD_GPU_RESEARCH_2026_10_24.md) holds the wider survey and the twelve-dimension comparison.

**What this does not restrict.** The Graal compiler may still vectorize ordinary loops by itself; whether it does so for `matmul` remains unproven. The rejection rests on missing need and on the numerical contract, not on a measurement showing that hardware would not help.

**Reopening.** A real workload limited by `Vector` or `Matrix` arithmetic would justify a new decision. Nothing public would need to change, because any such path would be internal and must still satisfy D214-F1.

**Invariant check (GITHUB021): PASS.** D214, PLAT068-R2-Float, PLAT068-R3 and PLAT080 are unchanged. Only the SIMD deferral is replaced, by explicit owner choice. No product code, specification or test changes. Inspected product revision: [`protos@2e0401f4`](https://github.com/protoslang/protos/commit/2e0401f4fe6bcc5eb5f6ea7a8c71249c1036bc17).

[I123 #960](https://github.com/protoslang/protos/issues/960) is a separate diagnostic item and is not closed by this decision.

---

## EARLIER AMENDMENT — PLAT068-R3: private numeric storage alignment (owner-approved, 2026-11-23)

**Owner-selected architecture extension:** [exact source comparison, GITHUB010 alternatives, GITHUB021 invariant reconciliation and approval record](../../evidence/PLAT068/PLAT068_R3_OWNER_APPROVED_NUMERIC_STORAGE_INVARIANTS_2026_11_23.md). The owner directed the standard Array/Vector/Matrix numeric storage specializations and, after the agent stated the precise PLAT068 replacement, explicitly replied **«ok actualiza PLAT068»**. This is a bounded ratification of the *private storage scope extension*, not authorization of any new semantics, numeric kernel, performance target or hardware backend.

**Revised scope (new choice):** `Array` already has `long[]`, `double[]`, `boolean[]`, `Object[]` and remains unchanged. `Vector` will use private `long[]`, `double[]`, `Object[]`; `Matrix` will add private `long[]`, retaining the earlier lazy persistent `double[]` Float R2 and generic `Object[]`. Protos genuine Number-only admission requires `boolean[]` to remain **Array-only**; BigInteger, Fraction, Complex and mixtures use Object fallback. No coercion, guest dtype, new selector or reordering of existing method dispatch. `Bytes: byte[]` is owned independently by I171, not this PLAT.

**Previously approved safeguards remain operative:** C1 ordinary object/identity/slots, D214 frozen → bounds → Number check, exact dimensions and row-major values, typed read/snapshot reification, fresh outputs and Actor/P transfer, D214-F1 strict scalar reductions, Hermitian `dot` / bilinear `matvec`/`matmul`, and no global or external host machinery. The old R2-Float Matrix representation and the separately approved SIMD deferral C are **unchanged**. Only the earlier *exclusion* of Vector R2 and Integer `long[]` is superseded by this later owner choice; the dated 2026-10-25 text below remains preserved as historical ratification.

**Implementation coordination:** [I172 #1161](https://github.com/protoslang/protos/issues/1161) is now **READY** to implement exactly this semantics-preserving private representation, independently of but potentially in the same edit slice as [I171 #1160](https://github.com/protoslang/protos/issues/1160). [AUD024 #1159](https://github.com/protoslang/protos/issues/1159) is owner-approved and closed. No product code or tests have been run in this platform update; correctness tests, not benchmarks, are the implementation acceptance gate.

**Still open:** CPU SIMD/matrix ISA, native acceleration, BLAS/GPU and numeric-result-changing alternatives. **PLAT068 Issue remains OPEN/READY** for those independent questions. This amendment doesn't close the broader PLAT068 workstream.

---

# PLAT068 — R2-Float adaptive Matrix storage (owner-ratified partial platform decision)

**Selected component:** PLAT068 R2-Float, 2026-10-25. **Parent platform issue:** [PLAT068/#959](https://github.com/protoslang/protos/issues/959), which remains OPEN for SIMD, CPU matrix ISA, native-library and GPU admission. **Implementing issue:** [I124/#963](https://github.com/protoslang/protos/issues/963), published at [Protos `c9843f0f` / 0.3.402](https://github.com/guillermomolina/protos/commit/c9843f0f82dbec6d0c626f35ec22f8f496ffe110). **Prior diagnostic:** [I123/#960](https://github.com/protoslang/protos/issues/960), separately open.

**Approval provenance:** after the comparison with the current FastR representation and strict canonical Protos Float semantics, the project owner expressly responded **“ok apruebo la decision”** on 2026-10-25 to the R2-Float recommendation. This is an exact, bounded approval of the private Matrix representation and Float-matmul admission below. It does not approve GPU, SIMD, native BLAS, public casts, Vector storage conversion, a changed numerical contract, or measured speedups.

**Reference revisions:**
- [Protos § D214 implementation and spec at `9dc4e50875252508e2afecf91541fb50f756d450`](https://github.com/guillermomolina/protos/commit/9dc4e50875252508e2afecf91541fb50f756d450), inspected 2026-10-25.
- [FastR `f9d9199e51b371f076b19456933ee395d28360bf`](https://github.com/oracle/fastr/commit/f9d9199e51b371f076b19456933ee395d28360bf), repository `master` inspected 2026-10-25.
- [Source-level FastR/Protos evidence](../../evidence/PLAT068/PLAT068_FASTR_R2_FLOAT_SOURCE_COMPARISON_2026_10_25.md); [earlier GITHUB010 CPU/GPU screen](../../evidence/PLAT068/PLAT068_PREDECISION_CPU_SIMD_GPU_RESEARCH_2026_10_24.md); [A1/T checkpoint](../../evidence/PLAT068/PLAT068_CPU_TRUFFLE_JIT_A1_T_APPROVED_EXPERIMENT_2026_10_24.md).

## Ratified, intentionally narrow mechanism

1. **One ordinary Matrix; two invisible storage states.** An ordinary `ProtosMatrixValue` retains its identity, delegation, slots, exact semantic Integer dimensions and row-major coordinate contract. R1 is the initially allocated private `Object[]` of genuine Number values. An exclusively-Float Matrix may transition **lazily**, at first eligible computation, to a private **persistent `double[]`** (IEEE 754 binary64); it is not re-packed for every eligible matrix operation. No eager packing on ordinary construction/import, no global cache, no hardware probes, no public dtype, no mandatory extra mechanism for non-users.
2. **Precise admission.** The eligible domain consists only of elements that are actual Protos Float values (`ProtosFloatValue`, whose private numeric member is Java `double`), with compatible Matrix shapes and nonempty contraction as required. Numeric Integer (including Small/Big), Fraction and Complex values are never silently converted to Float; any heterogeneous Matrix is handled by R1 canonical arithmetic. A rejected R2 attempt may cache a private negative result until a mutation invalidates it.
3. **Persistent backing and mutation.** Repeated eligible calculations reuse R2 without repacking. Valid `atPut` of a Float to R2 updates only its lane. Valid `atPut` of a genuine non-Float Number materializes the old Float lanes into a fresh independent R1 payload, inserts the supplied Number and transitions that same Matrix instance to R1, all without an observable half-written state. Frozen validation, bounds and numeric-admission precedence happen before mutation. Subsequent eligibility is re-evaluated when necessary. No observable dtype promotion/demotion or public forced conversion.
4. **The Float-specific strict matmul path.** Preserve ordinary guest method lookup/dispatch. Within the existing admitted `Matrix.matmul` native operation, after existing argument, dimension, volume and domain gates, route **Float × Float** to primitive row-major arrays and an independent primitive result buffer. For each output cell, multiply at `k=0` to seed the accumulator; for `k=1..inner-1` evaluate a separate product followed by a separate sum in ascending k. Create the fresh result Matrix **directly in private R2** from the newly owned primitive output buffer: do not allocate one Float wrapper per output cell and then repack that result on a chained matmul. Reify genuine Float Number objects only when an indexed element/snapshot/transfer requires their semantic values; the result Matrix is fresh and independent. If the contraction is empty, each result cell is exact Protos Integer `0`, never Float `0.0`. No `Math.fma`, reassociation, tree reduction, blocked partial reduction, BLAS/GPU substitution, or changes to subnormal/NaN/Inf/signed-zero behavior. No promise of automatic CPU vectorization.
5. **Fallback and transfer.** Retain a single canonical heterogenous Number implementation path for all existing Vector/Matrix operations outside the eligible Float-matmul kernel. `indexedAt` and snapshot/transfer materialization must reify genuine Float Number values when backed by R2 without exposing the mutable array. `copy`, `transpose`, mutable/frozen behavior, Actor/P transfer, graph identity and isolation remain equivalent to R1. C1 object slots and delegation remain ordinary.
6. **Scope discipline.** Only Matrix internal representation and admitted `matmul` are covered. Vector R2, Integer `long[]`, SIMD lane scheduling, Native Image compiler graph optimization, GPU/BLAS, floating exception policy amendments and a guest `Matrix.toFloat()` method remain separate, **unapproved** decisions/work. An explicit conversion would create observable library semantics and requires a D-family decision, not this private optimization.

## FastR mechanism and explicit non-transferable details

At pinned FastR `f9d9199e`:
- `RDoubleVector` delegates to data representations (including array, sequence and closure forms); `RDoubleArrayVectorData` owns `double[]` and exports both a direct read-only-access method and a copying method. `VectorDataLibrary` provides representation-polymorphic cached access and a copy fallback.
- `MatMult.MatMultAsDouble` has a typed Truffle `@Specialization` with `@CachedLibrary` data access; `doubleMatrixMultiply` reads `double[]` and writes a `double[]` result. Its block loop explicitly initializes a partial sum with `0.0` and accumulates block contributions. That arithmetic is **not equivalent** to D214-F1's first-product seed and strictly ascending single-cell reduction.
- FastR is a representation/typed-dispatch precedent **only**; it does **not** implement or prove Protos heterogeneous `atPut` generalization or its Actor/P transfer semantics. Those remain Protos-specific obligations.
- A Truffle specialization is not evidence that Protos native Closure calls inline or vectorize. Compiler IR, tier-specific machine instructions and end-to-end guest workload timings must be independently demonstrated later.

## GITHUB021 — exact D214 reconciliation

| Owner-approved invariant | R2-Float effect / required implementation invariant |
| --- | --- |
| C1 ordinary Matrix identity, prototype, slots | Preserved; backing is private, neither a new guest Number family nor a new prototype |
| All genuine Number values, heterogeneous containers | Preserved; only actual Float values qualify; mixed values stay on R1 |
| Exact shape, row-major indexing and mutation/error order | Preserved; validate before storage transition, retain exact semantic dimensions |
| Ordinary library-method message dispatch | Preserved; specialization occurs only after ordinary selected method and existing argument gates |
| Strict D214-F1 reduction | Preserved; first product, ascending k, no FMA/reassociation; empty exact Integer 0 |
| Hermitian dot and bilinear matvec/matmul; Complex rounding | Preserved; optimize only Float matrix matmul, leave other operations and Complex canonical |
| Fresh outputs, freeze, copy, Context/Actor/P identity/isolation | Preserved; snapshots materialize independent values, no shared mutable array |
| Pay-as-you-grow, portable JVM/Native fallback | Preserved by lazy local R2, no new external dependencies, hardware requirements or global initialization |

**Result:** `INVARIANT_CONSISTENCY=PASS` for the bounded selection, conditional on faithful implementation and human validation. This is an architectural permission, not an assertion that source has already changed.

## GITHUB010 decision delta: R1, temporary T and persistent R2

The earlier PLAT068 research compares A/R1, transient T, CPU SIMD, native and GPU across all twelve mandated axes. After source-level FastR comparison and human I123 timing reports, the owner selected only persistent R2-Float for the narrow Float matrix hot path. Scores here are qualitative selection-time estimates, **not measured claims**.

| Dimension (1–5; confidence) | Existing R1 | Transient T | Approved R2-Float |
| --- | --- | --- | --- |
| Correctness/invariants | 5 H | 4 M | 4 M |
| Protos alignment | 5 H | 4 M | 5 M |
| Pay for present need | 5 H | 3 M | 4 M |
| Incremental growth | 3 M | 4 M | 5 M |
| Future-option resilience | 4 H | 4 M | 5 M |
| Scalability | 2 M | 3 M | 4 M |
| Conceptual simplicity | 5 H | 4 M | 3 M |
| Portability | 5 H | 5 H | 5 M |
| Runtime/resource cost | 2 M | 3 L | 4 L |
| Failure/operability | 5 H | 4 M | 3 M |
| Deferral/migration cost | 4 H | 4 M | 4 M |
| Evidence maturity/implementation risk | 5 H | 3 M | 3 M |

`H` = HIGH, `M` = MEDIUM, `L` = LOW confidence. R2's low runtime-cost confidence reflects missing stable guest end-to-end JIT measurement. It is selected for the precise amortizable representation boundary, **not** because it has already proven faster. Strongest counterargument: a persistent dual representation adds mutation, snapshot and transfer complexity and may not amortize for short-lived/small matrices; its lazy admission and generic fallback are essential.

**Growth versus preimplementation:** only one Float Matrix representation and one direct matmul path now; no general multi-type storage framework, SIMD/GPU service, new guest control, native library or forced-cast API. Later specialized backends must establish exact equivalence and separate owner authorization. Deferral of SIMD, GPU and dtype API carries no current semantic migration obligation.

## Delivery and measurable acceptance

- [I124/#963](https://github.com/protoslang/protos/issues/963) owns the published R2-Float Java implementation and tests. The human-published product commit also includes the previously staged I123 diagnostics; [I123/#960](https://github.com/protoslang/protos/issues/960) retains independent diagnostic ownership and closure gates.
- Human executes targeted static checks/tests and the final impacted full-suite gate. `pom.xml`/`CHANGELOG.md` changes, if required, follow only green tests and precede human commit/push; no tests afterward.
- Use byte-exact Float witnesses (including first-product signed zero, FMA difference, non-associativity, NaN/Infinity/subnormal), heterogeneous transitions, error precedence, copying, freeze and Actor/P tests.
- Do **not** claim a guest speedup, SIMD emission or Native Image parity until measured against the exact product commit. I123 retains distinct diagnostic responsibility.
- I124 source is published at exact Protos [commit `c9843f0f82dbec6d0c626f35ec22f8f496ffe110`](https://github.com/guillermomolina/protos/commit/c9843f0f82dbec6d0c626f35ec22f8f496ffe110) (0.3.402); [revision-bound implementation/closure evidence](../../evidence/I124/I124_402_R2_FLOAT_MATRIX_MATMUL_CLOSURE_2026_10_25.md) records source scope and maintainer-reported green validation. PLAT068 remains open for unselected accelerators.

## Post-I124 SIMD deferral checkpoint (owner-approved C, 2026-10-25)

After the published I124 R2-Float kernel and published I123 diagnostic sources, a bounded read-only I123 audit found a **possible** D214-F1-conforming column-independent loop organization, but no verified packed machine instructions in production `floatMatmul` and no stable full Protos guest end-to-end speedup. The owner explicitly approved **recommendation C: keep I124 and defer SIMD implementation**. The two proposed focused GraalVM on/off runs were not executed; this checkpoint claims neither A (already vectorized) nor B (justified new production kernel).

[Revision-bound I123 investigation and owner-approval evidence](../../evidence/I123/I123_POST_I124_SIMD_DEFERRAL_C_2026_10_25.md) records code paths, measurement-domain limitations, compiler inspection blockers and gates to revisit. D214-F1, all eight GITHUB021 invariants and the previously ratified R2-Float design remain unchanged. I123 stays open/paused because its diagnostic acceptance is incomplete; PLAT068 stays open, with SIMD deferred and other hardware paths unratified.
