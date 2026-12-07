# PLAT083 — Self-hosted Protos execution and tooling frontend

> **2026-12-07 — ownership reconciliation:** [PLAT084-C](PLAT084_C_SHARED_EXECUTABLE_OWNERSHIP_RATIFIED_2026_12_07.md) explicitly supersedes only the mandatory Context-local executable restriction in PLAT083-C-R1. Prepared-code reconstruction and the remaining frontend/bootstrap obligations are unchanged; this is not evidence that I190-B is complete.

**Owner-approved and ratified, 2026-12-03. Selected candidate B: generated Surface AST seed and private, process-free compiler Context.** This is a non-normative platform integration decision; it does not assert that I190-B has been implemented or change normative guest semantics.

Live owners: [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) (architecture), [I190 #1249](https://github.com/guillermomolina/protos/issues/1249) (implementation, exactly A and B).

## Approval provenance and scope

Immediately following the integral proposal presented on 2026-12-03, the project owner explicitly answered: **“apruebo las 6 decisiones.”** The same message authorized issue updates and direct bounded commit/push in guillermomolina/protos-project-docs. The six approved decisions, in order, are:

1. Adopt the bootstrap architecture demonstrated in A.
2. Establish the standard root Object as part of the distribution; reject structurally incompatible Object modifications through CoreRoot.
3. Use the Protos frontend for every execution and tooling route.
4. Remove the Java lexer/parser completely, including the temporary test oracle at the end of migration.
5. Preserve the existing backend and its optimizations.
6. Implement in the single remaining I190-B slice, with no new issues or repeated A investigation.

The exact CoreRoot compatibility table and internal root-publication delta, ownership, tooling, seed lifecycle, Java precedent requirement and acceptance boundaries below are part of the presented proposal. Approval does not waive implementation gates or authorize a different design.

## Revision-bound evidence

- [I190-A publication](https://github.com/guillermomolina/protos/commit/1b60de7e2ad851ed512d89eb833f20ecf21c56d3), 0.4.267-SNAPSHOT; [publication and bootstrap acceptance](../../evidence/I190/2026-12-02-a-publication-and-bootstrap-acceptance.md).
- [D272-C1 ownership correction](../language/D272_C1_FRONTEND_STANDARD_LIBRARY_RATIFIED_2026_12_02.md), I191: Core and Libraries are the only first-party software placement; packages are for third parties.
- [Integrated bootstrap candidate](../../evidence/PLAT083/2026-12-02-integrated-generated-surface-bootstrap-candidate.md), [inventory and prior art](../../evidence/PLAT083/2026-12-02-bootstrap-inventory-and-graalpy-precedents.md), [process-free execution](../../evidence/PLAT083/2026-12-02-process-free-frontend-execution.md), [CoreRoot/tooling audit](../../evidence/PLAT083/2026-12-02-b-core-root-native-resource-and-tooling-audit.md).
- [Native resource diagnosis](../../evidence/PLAT083/2026-12-03-native-resource-cache-registration.md), [exact accepted experimental evidence](https://github.com/guillermomolina/protos-project-docs/blob/87c900d2cfcccfbe4894d939ce491996fef0b936/docs/project/evidence/PLAT083/2026-12-03-native-resource-cache-registration-acceptance.md). A09/A10 implicit Native PASS; JVM packaged Core 5/5 PASS; three known compatibility differences, overall PARTIAL because only Native phases selected. Prior A JVM/seed/self-parse/poison evidence remains applicable; no claim that all tests were rerun in one invocation. Native resource repair is local and uncommitted (pom.xml, ProtosCoreResource.java, ProtosLanguage.java). Current observed remote main at ratification: [11e7b764597fa7387bc9297fe96efaa2db419342](https://github.com/guillermomolina/protos/commit/11e7b764597fa7387bc9297fe96efaa2db419342); do not attribute unpublished changes to that revision.

## Selected architecture

Maintain a single authoritative ordinary Protos lexer and parser in std:source/lexer and std:source/parser, alongside the existing highlighter. The checked-in GeneratedFrontendSeed.java is deterministic constructor-only Surface AST data for the exact trusted source closure (68 sources demonstrated, not an immutable count). Its Protos-written generator, manifest identities, source text, content hashes and constructor contract must agree. Seed admission is private and exact, never a filename alone, public selector, cached runtime heap, second grammar or alternate backend. Missing/corrupt/stale/mismatched trusted inputs and unexpected seed imports fail closed. Use the existing canonicalizer, binding analysis, lowering and Bytecode DSL path for seed and normal source alike. No previous Protos installation/download or Java source parser in ordinary builds. Regeneration after a frontend change uses an identified trusted compatible Protos stage; the new frontend must regenerate identical seed data. Grammar transitions may use a compatible intermediate Protos stage, not resurrect Java recognition.

One lazy compiler-only inner Truffle Context per requesting Context, preserving demonstrated confinement, local Prelude, ordinary module lifecycle and synchronous execution. No application Process, RootActor, extra thread, Actor messaging, inherited application authority, global mutable parser, global lock, per-import Core or speculative pool. Keep owner-local exclusion for overlapping frontend entry, independent owners independent, no synchronization in application hot execution. Fail closed on initialization failure, cancellation or recursion; release guest references and close with owner, leave in finally. Only inert typed Surface values and diagnostics cross the Context boundary, not guest objects or textual/JSON AST transport. Do not select the seed after readiness, including ordinary application imports of frontend sources. Never share compiler module instances with applications.

Native: retain the tested provider-discovered resource registration, @InternalResource.Id(value = ProtosCoreResource.ID, componentId = ProtosLanguage.ID, optional = true), remove direct internalResources registration; strict class-based acquisition unchanged (Core remains mandatory). Included language resources, official Truffle extraction, no forced explicit Engine, private reset, fallback or new permission. Consolidate the three local changes into B, remove experiment-only diagnostic instrumentation and selectors. Final installed JVM/Native acceptance is still required.

## CoreRoot compatibility decision

The one standard Object root is distribution-defined and fully established/frozen before guest observation. Compiler bootstraps from its matching trusted distributed resources, not the application override. Preserve application CoreRoot precedence: explicit override, then language home, then packaged Core, with existing no-fallback failure rules. Other application Core sources and standard modules still use the chosen origin. Validate Object.protos for the selected application Core at first valid application bootstrap, even if the global root has already frozen. A matching trusted packaged identity/content may reuse admitted seed evidence instead of reparsing merely for comparison.

| Input | Approved result |
| --- | --- |
| Packaged Core, or Object identical to standard | Accept |
| Comments/format-only changes with equivalent written AST | Accept |
| Structurally different Object | Explicit incompatible-configuration error, never silently ignore |
| Missing CoreRoot | Existing configuration error, no application Process |
| Missing Object.protos | Explicit error |
| Malformed Object.protos | Syntax error |
| Other Core modules modified | Existing CoreRoot contract applies |
| Another Context with compatible CoreRoot | Accept |

Compare using the Protos parser, implement structural comparison in Protos, excluding only position metadata and preserving all syntactically significant fields and spellings; do not claim arbitrary semantic equivalence. No exact-byte-only narrowing without separately approved change. A different standard root requires a matching rebuilt distribution. No second root, reset, thaw or guest-visible provisional root. Internal shared standard root may already be frozen when application bootstrap subsequently fails: explicitly approved delta from baseline rootFrozen=false. Preserve lazy Context construction/binding queries, parse-only behavior and application catalog installation; no application Process or execution of overridden Core on parse-only. Invalid application source retains syntax-error precedence over application bootstrap. No change to standard Object guest semantics or its frozen publication rule. A newly discovered normative contradiction must be reported and routed through the relevant decision authority, not silently overridden by this PLAT.

## Execution and tooling cutover

ProtosSourceCompiler.compileSurface remains the sole common tail. Migrate ProtosLanguage, ProtosLanguageContext, ProtosSourceCompiler, ProtosCoreBootstrap, ProtosSourceFileLoader and ProtosModuleRuntime through existing ownership, resolution, activation, caches and backend. Remove nullable experiment recognizer and all handwritten Java language-recognition paths. Preserve literal admission, diagnostic families and EOF/incomplete behavior, scalar/UTF-16 mapping, source identity, instrumentation/debug sections; public parser default budgets must not narrow production language admission.

Migrate ProtosStaticAnalysisCore, ProtosSourceLayoutView, ProtosStaticCompletion, ProtosStaticMemberCompletion, ProtosStaticSignatureHelp, ProtosStaticAnalysisSession, ProtosWorkspaceSymbolIndex, ProtosWholeDocumentFormatter, ProtosLintCommand, ProtosReplSourceCompletion, ProtosCli, ProtosSourceDocumentation, ProtosStandardLibraryDocumentationExtractor and all actual callers discovered by exact checkout search, including build tools and LSP/DAP. Keep lexer recovery and intentional repaired-source queries; no second grammar. Execution requests AST/diagnostics without retained trivia/facts; tooling requests tokens/trivia and exact parser facts as an internal mode of the same frontend. Preserve the public std:source parser contract. Record missing facts in Protos during recognition: sequence separators, single-parameter closure form, trailing closure origin, contextual else and until origin. Facts reference the very same projected Surface nodes. No host syntax reconstruction. Reuse retained source/pieces and existing structural data; avoid duplicate tokenization on normal execution. LSP owner per analysis session, REPL per interactive session, independent command/documentation owner for the whole operation, close deterministically. No guest user code or app authorities for analysis. No per-cursor or per-file compiler initialization within an existing session.

Delete handwritten Java lexer/parser, exclusive cursor/recognition helpers and all build/runtime dependencies and packaged classes. Preserve inert token/AST/span/error representations where required and canonical/backend infrastructure. A temporary Java test oracle may be used for migration comparisons only, never shipped; remove it from repository by completion, retaining test cases and expectations. Unrelated JSON/TOML/Markdown parsers stay. No new public std protocol. No I115/bubble-sort path changes; guest primitives long, double, boolean only. No issue identifiers or upstream-language references in new production names/comments.

## GITHUB010 comparison and source evidence

The earlier broad survey and five-candidate comparison are retained at the linked integrated candidate, inventory and process-free records. GraalPy (pinned 8315e7d6ba8203d81e1c444400f2644b2793e406) provides AstModuleBuiltins.obj2sst, Obj2SstBase.lookupAndConvert and lookupAndConvertSequence, BuiltinFunctions.CompileNode.generic (relevant TruffleBoundary, Specialization, Bind), freeze_modules.py and PythonResource optional provider annotation. Espresso initializeContext at pinned oracle/graal db58d6521e3030e12eb3a26bfb1a92f0123c6de9 provides inner Context entry/leave/close precedent; GraalJS worker pattern rejected for extra threads/messages. SimpleLanguage, Sulong and Pkl provide bounded parsing/backend/diagnostic precedents, not a guest bootstrap. Go/Rust/OCaml/Smalltalk supply independent staged bootstrap/generated host artifact precedents. Exact source paths and revisions are in prior records; no complete TruffleRuby precedent established. Do not treat analogy or A test methods as blanket authorization of new Java production code.

Scores 1–5, qualitative, H/M/L confidence per cell; A=defer/dual frontend; B=selected Surface seed/private owner; C=serialized Bytecode DSL seed; D=build-only Java stage-zero; E=full Process compiler host. Scores retain the presented comparison, with explicit confidence for each cell.

| Dimension | A | B | C | D | E |
| --- | --- | --- | --- | --- | --- |
| Correctness/invariants | 4/H known route | 4/M same backend, approved Object delta | 3/L codec unresolved | 4/M same AST | 3/M extra Process |
| Protos alignment | 2/H dual grammar | 5/H Protos generator/frontend | 4/M guest frontend | 3/H Java build parser | 4/M guest frontend |
| Present proportionality | 3/H no migration | 5/M finite seed | 2/M new format | 3/M build stage | 2/H unnecessary Process |
| Incremental growth | 2/H duplicate changes | 5/M self-regeneration demonstrated | 3/M format migration | 4/M transition | 3/M later shrink |
| Future options | 3/M familiar | 5/M backend-independent seed | 2/M DSL encoding coupling | 4/M later removal | 4/M later shrink |
| Scalability | 3/M duplicate maintenance | 4/M independent owners; future load unmeasured | 4/L potential startup improvement | 4/L similar runtime | 2/M extra resources |
| Simplicity | 2/H dual grammar | 4/M one seed/frontend | 2/M codec | 3/M build dependency | 2/H extra lifecycle |
| Portability | 4/H current JVM/Native | 5/H both demonstrated in A | 3/L version-sensitive DSL | 4/M Java builds | 4/M existing infrastructure |
| Runtime/resources | 5/M existing fast Java parse | 3/L guest startup cost | 3/L guest parse | 3/L guest parse | 2/L Process cost |
| Failure/operability | 4/H known | 4/M fail-closed A, B pending | 2/L codec mismatch | 3/M stage failure | 3/M extra cleanup |
| Deferral/reversibility | 2/H accumulating duplicate work | 4/M explicit version rollback | 2/M format debt | 4/M transition | 3/M later shrink |
| Evidence/risk | 5/H production | 4/M A demonstrated, B pending | 2/L unproven | 4/M known technique | 3/M partial precedent |

Strongest counterargument: Java is already proven and faster; B adds startup/resource cost and a substantial tooling migration. Deferral duplicates every grammar change. A and D fail final single-grammar/build objective; C adds unneeded serialization and coupling; E adds unnecessary Process lifecycle. B is smallest demonstrated sufficient architecture. No speculative pool, format codec, MiniCore or full compiler rewrite. Future stress: many independent owners, cancellation during first root publication, malformed/custom Core, large sources, concurrent editor queries, offline build and grammar transition; preserve owner locality and stage transition, add no speculative mechanism now. Explicit previous artifact rollback only. No new benchmarks by default; prior results reused. This is not a measured cost comparison.

## GITHUB021 invariant/delta check and implementation gates

Preserve D272 Core/Libraries ownership, one frozen standard root (OBJECT_MODEL section 22), lazy application Process and authority (PROCESS_IO standard embedding), one backend and I115/PLAT067 specialized execution, long/double/boolean, no fallback, no compiler Process or extra Actor/thread, no ARM64 work, no new public API or guest semantic change. The only approved substantive compatibility delta is the distribution-defined Object and explicitly disclosed earlier internal root publication on application bootstrap failure. Owner expressly approved it in decision 2 above. No concealed re-opening of earlier invariants. Non-normative host CoreRoot policy only; normative owner remains spec.

The approved architecture does NOT dispense with the exact method/annotation/behavior precedent gate for each production Java change; persistent owner lifecycle and tooling projection details are not fully covered by the cited methods. Complete the concrete implementation input before authorizing those edits; if no equivalent is established, report the gap rather than invent infrastructure. No further A feasibility experiments are prerequisites. Do not claim a completed method-level audit or complete TruffleRuby research.

One remaining slice B in I190, including the local Native correction, whole cutover, tooling facts, deletion and tests. Claude handoff is checkout-only file editing, no other repo/internet/program/build/test execution. Human executes changed-precondition targeted checks and seed regeneration if necessary, then one final make check/make test and applicable exhaustive corpus/installed JVM and Linux x86_64 Native acceptance; prove no Java source recognizer classes in shipped artifacts and no retained second grammar. Verify ordinary builds without prior stage, CoreRoot matrix, diagnostics/instrumentation, isolation, cancellation, tooling, application execution and backend regression. No performance rerun by default. Version/changelog only after tests pass, immediately before human commit/push. No product implementation or final tests claimed by ratification. Downstream extension/devcontainer/website/benchmarks/realworld/adoption interfaces stay unchanged; later use published releases for affected checks, no downstream dependency for B.

DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS (selected architecture and disclosed compatibility delta only; exact Java implementation input remains gated)
