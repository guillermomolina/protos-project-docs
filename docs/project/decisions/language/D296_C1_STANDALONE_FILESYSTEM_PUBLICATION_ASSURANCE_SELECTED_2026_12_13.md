# D296-C1 — Explicit standalone Filesystem publication assurance

**Owner-selected: 2026-12-13.** Non-normative decision record; final bounded design consistency review passes. Durable ratification is established only by accepted publication of this record and the required live coordination verification. No current product change or implementation authorization for unverified production Java is claimed.

- [D296 #1487](https://github.com/guillermomolina/protos/issues/1487), [I207 #1463](https://github.com/guillermomolina/protos/issues/1463), [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465).
- [Research scope](../../work/D296/D296_RESEARCH_SCOPE.md).
- [D280-P2 portable default](D280_P2_PORTABLE_FILESYSTEM_DEFAULT_RATIFIED_2026_12_12.md) and [D294-C1-R5/R5-R1 independent editor distribution](../tooling/D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md).
- Product research baseline: [506a12257ce8afa541cfd869ef08dd9080b3a2a2](https://github.com/guillermomolina/protos/commit/506a12257ce8afa541cfd869ef08dd9080b3a2a2). Concluding review: [8516a4c508730336caf23ace2ef52a5a73dd11af](https://github.com/guillermomolina/protos/commit/8516a4c508730336caf23ace2ef52a5a73dd11af). The comparison reports one intervening commit and no change to the affected product/specification surfaces; current governance was re-read.
- Approval provenance: after presentation of the exact option, conditions, implementation boundary and comparison, the owner replied “si la apruebo pero no estamos complicando el ejecutable? los otros ejecutables gestionan estos permisos igual que nosotros?”. Following explicit discussion of Deno, Node.js, Wasmtime, Pkl and GraalPy, CLI ergonomics, and the proposed restrictions, the owner confirmed “ok pues apruebo **Mantener D296-C1**, con las restricciones”. This is exact candidate approval and explicit acceptance of the additional CLI option, not approval of a general permissions subsystem. The owner subsequently requested continuing the investigation without further interruption until human involvement is necessary.

## Motivation and exact selected contract

I207 already supports safe byte publication through a genuine writable Filesystem using the actual supported reinforced provider with an immutable host ordinary-access-profile assurance bound to that exact grant and separately supplied Entropy. The ordinary executable cannot express the assurance today; Java embedding can. D294 requires ordinary standalone application execution, without an editor-specific launcher, private guest API or special distribution. D296 closes this narrow host-interface gap, not the underlying provider or guest publication algorithm.

1. Add exactly one valueless application host option, `--assure-filesystem-ordinary-access-profile`. It is absent by default and may appear at most once per invocation. It is an explicit host assertion, not a runtime certification or a request to discover the profile.
2. The option is valid only with one explicit `--allow-filesystem=<directory>` and explicit `--filesystem-mode=reinforced`. It neither grants a directory nor selects a provider by itself. Portable remains the default. Entropy is independent: an assured Filesystem grant without `--allow-entropy` is valid, but the publication operation still requires genuine separately granted Entropy.
3. The immutable assertion attaches to the exact selected Filesystem grant, not the path, user, UID, provider type, package, Process globally or another grant to the same directory. It cannot be toggled, synthesized or amplified by guest code. The host must actually establish the complete existing ordinary POSIX access profile and protected bindings throughout publication and cleanup. No inference from path, ownership, POSIX modes, provider type, security metadata, package declaration or guest arguments; no implicit verification guarantee.
4. Apply to the existing ordinary standalone application routes: direct source, `-e`, REPL, workspace `run`, source `debug`, and the existing direct-source/workspace-module service routes where service is already permitted. For `run` and `debug`, both existing pre-entry host-option regions form one option domain, in any valid order, with duplicate detection across the boundary. Preserve existing route-specific restrictions. The option is unavailable to bundled Package/Test/Format/Lint Tools, language-server and executable help/version.
5. After the application entry or `-e` source argument, the same spelling is ordinary guest argument data, exactly as with existing application options. It must not be reinterpreted as a host assertion, including when a guest displays its help.
6. Reject duplicate assertions, attached values (including `=true`, `=false`, and `=`), missing root, missing explicit reinforced mode, explicit portable mode, and ineligible commands as usage errors (status 2), before application execution and preflight. Use the existing diagnostic stream and error conventions; do not corrupt guest stdout or the debug control stream. Retain the existing status-1 provisioning refusal before guest execution if the selected provider/root cannot be provisioned; debug must not publish readiness after refusal. No fallback, automatic provider selection, extra warning or new error category. The existing D280-P2 unqualified-grant migration warning is unchanged. When several options are invalid, no new cross-error precedence guarantee is introduced.
7. Deliver the assertion only through the final application grant. No authority for Package Tool preflight, resolution, planning, materialization, package metadata, lockfiles, Actor inheritance or isolated parallel work. Existing explicit delegation, Process lifetime and revocation rules are unchanged.
8. Preserve `std:io/files.publishBytes` and FILESYSTEM §20.5 in full, including synchronous semantic admission failures, byte snapshots, receipt identity/shape, asynchronous completion, cancellation, commitment, staging identity and cleanup. Unsupported provider/assurance with otherwise valid arguments still fails completion with the existing IOError before entropy consumption or publication effects. No public `canPublish`, `isAssured`, `assure`, profile inspection or configuration API; no new filesystem operations.
9. Preserve existing supported reinforced host/platform requirements and refusal. No new provider, portable substitution, standard Polyglot Context configuration, standalone embedding contract change, runtime mechanism, builtin, node, worker, lock, FFI operation or hot-path check is required. No new policies, permission profiles, managers, configuration files or launcher abstraction. Keep the public semantic model independent of future CLI ergonomic improvements.

Illustration only; this command must be used only by a host that has actually established the conditions in FILESYSTEM §20.5:

```sh
protos run \
  --allow-filesystem=./data \
  --filesystem-mode=reinforced \
  --assure-filesystem-ordinary-access-profile \
  --allow-entropy \
  Main
```

This does not certify ordinary POSIX access metadata, prove absence of relevant ACL/default ACL/security restrictions, protect staging bindings by itself, guarantee compare-and-swap, rollback or crash namespace durability, or make a hostile same-UID environment safe. An incorrect host assertion is not repaired by the option.

## Governing product contracts and GITHUB021 concluding invariant review

| Authority / owner-approved invariant | Disposition |
| --- | --- |
| D280-P2 portable default, explicit reinforced selection, no fallback, one explicit root, existing migration warning | Preserved. Assertion does not change mode selection; unqualified portable grant and explicit reinforced without assurance retain their current meanings. |
| D294-C1-R5/R5-R1 ordinary standalone application architecture, public API only | Preserved. General application option; no editor-specific launcher, guest/runtime dependency or privileged application. |
| I207 / FILESYSTEM §20.5 exact provider plus exact-grant immutable assertion | Preserved. Existing profile obligations, admission, operation and failure contract unchanged. |
| FILESYSTEM §§18, 20.1–20.5, IO_CORE and PROCESS_IO §§22–28 | Preserved. Path has no authority; host provisioning, independent resources, Actor/P boundaries, commitment, ownership, lifecycle and custody unchanged. |
| ENTROPY independent capability | Preserved; no paired-grant requirement or implicit entropy consumption. |
| Owner's explicit CLI complexity constraints | Preserved. One new option, existing factory and grant, no generalized policy or runtime state. |
| Protos-first, KISS, pay for what you need / grow as you need; no invented production Java | Preserved as implementation gates. No code change is authorized by analogies alone; no additional hot-path mechanism is part of the design. |

No earlier invariant is reopened, narrowed or contradicted. No materially new semantic or architectural consequence was identified after exact candidate approval. The additive host option was explicitly disclosed and approved. `DECISION_INVARIANT_CONSISTENCY=PASS` for this bounded design. The existing guest language and library remain unchanged until the future I-family product reconciliation. This is not a claim that every unrelated normative owner or all backend internals have been audited.

Normative evidence at the concluding product revision:

- [FILESYSTEM.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/spec/io/FILESYSTEM.md), particularly §§20.1 and 20.5.
- [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/spec/io/PROCESS_IO.md), §§22–28 and independent Entropy grant.
- [IO_CORE.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/spec/io/IO_CORE.md), §§2, 4, 8, 9, 13, 27, 29; no change to cross-cutting capability, commitment or custody.
- [ENTROPY.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/spec/io/ENTROPY.md).
- [AGENTS.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/AGENTS.md), [DESIGN.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/AGENTS.work/DESIGN.md), [COORDINATION.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/AGENTS.work/COORDINATION.md), [spec/AGENTS.md](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/spec/AGENTS.md).

## GITHUB010 comparative research

The systems below illustrate distinct authority boundaries, not implementations of the exact Protos publication assurance. Retrieved/rechecked 2026-12-13. Ordinary Python/Ruby launchers use process/OS authority rather than Protos-style initial explicit capabilities, so their smaller permission-option surface cannot be copied without changing the model.

| System / approach | Relevant semantics and limits |
| --- | --- |
| [Deno security and permissions](https://docs.deno.com/runtime/fundamentals/security/), [run](https://docs.deno.com/runtime/run/), [configuration](https://docs.deno.com/runtime/reference/deno_json/) | Independent explicit scoped launcher permissions, restricted-by-default application I/O, host options versus guest arguments. Named permission sets show a possible later ergonomics route, not a reason to install one now; no equivalent exact-grant POSIX assurance is established. |
| [Node.js permission model](https://nodejs.org/api/permissions.html) | Optional permission mode with scoped read/write allowances and runtime permission queries. Different default and process-wide policy; cannot infer an immutable grant-specific access profile from it. |
| [Wasmtime WASI context builder](https://docs.wasmtime.dev/api/wasmtime_wasi/struct.WasiCtxBuilder.html) | Host preopened directories carry configured rights; operations are relative to handles. Grant-specific authority is preferable to ambient path inference, but directory access does not prove publication metadata or staging conditions. |
| [Rust cap-std Dir](https://docs.rs/cap-std/latest/cap_std/fs/struct.Dir.html) | Explicit ambient-authority acquisition and directory capability. Reinforces the distinction between acquisition and subsequent confined use, not proof of POSIX access metadata. |
| [Go os.Root](https://go.dev/blog/osroot) | Traversal-resistant root-relative operations; confinement and a higher-level safe publication contract remain different requirements. Useful for portability and avoiding pathname-based authority inference. |
| [Pkl CLI](https://pkl-lang.org/main/current/pkl-cli/) | Separate module/resource allowlists and root restriction. Shows independent launcher policy dimensions, not a general writable Filesystem publication assertion. |
| [GraalPy embedding permissions](https://graalpy.org/jvm-developers/docs/) and pinned launcher sources below | Host configuration before guest execution; explicit permission and backend dimensions. Default standalone authority and exact permissions differ. No exact ordinary-access-profile assertion verified. |

### Candidates

A. Preserve embedding-only assertion and defer CLI support. Safe, but leaves ordinary standalone delivery blocked.

B. Introduce a third provider mode `--filesystem-mode=reinforced-assured`. Compact, but conflates provider policy and host assertion, encourages a misleading third provider identity, and makes independent future profile evolution harder.

C1. Independent valueless explicit assertion; select existing grant factory. One narrowly scoped additive option, preserves the existing dimensions and failure boundaries.

D. Add a combined `--allow-filesystem-assured=<directory>` root-grant form. Duplicates grant selection syntax, introduces mutual exclusion/precedence with existing grant and mode options, and encourages capability-specific variants.

E. Generic host permission policy/profile configuration. Potential later ergonomic value but no present requirement for configuration format, loading, precedence, inheritance or schema evolution. Disqualified by the owner's explicit restriction and present-need overengineering gate.

Hard exclusions: automatic inference from reinforced mode, user/path/POSIX mode or package metadata; guest assertion; fallback to portable; editor-specific wrapper. These violate approved authority or distribution invariants and are not compensated by arithmetic scores.

### Comparative matrix (1–5, each with rationale)

| Dimension | A | B | C1 | D | E |
| --- | --- | --- | --- | --- | --- |
| Correctness | 5 existing safe contract | 5 explicit combined meaning | 5 independent exact grant | 5 possible explicit grant | 4 extra policy interactions |
| Protos alignment | 3 ordinary app blocked | 3 conflates dimensions | 5 orthogonal capability | 3 duplicate grant syntax | 2 speculative institution |
| Present need | 1 no CLI delivery | 4 narrow but coupled | 5 one necessary option | 4 duplicate root form | 1 needless subsystem |
| Incremental growth | 3 later CLI addition | 3 mode variants multiply | 5 independent extensions | 3 grant forms multiply | 4 extensible but premature |
| Future resilience | 4 existing model retained | 3 provider/assurance coupling | 5 preserves both axes | 3 coupled grant forms | 4 policy can evolve |
| Scalability | 4 no additional state | 4 startup-only | 5 per invocation/grant | 4 startup-only | 4 possible but policy costs |
| Conceptual simplicity | 5 no change | 4 shorter, ambiguous category | 5 one explicit dimension | 3 competing root forms | 1 loading/merging/precedence |
| Portability | 5 no new platform promise | 4 coupling to provider mode | 4 supported provider required | 4 supported provider required | 3 format/host complexity |
| Runtime cost | 5 no change | 5 startup only | 5 startup only | 5 startup only | 2 parsing/loading burden |
| Failure/operability | 3 ordinary delivery unavailable | 4 explicit but conflated | 5 clear independent invalid cases | 4 conflict diagnostics | 3 additional policy failures |
| Deferral/reversibility | 2 blocks TOOL019 | 4 additive but future split | 5 additive, no rewrite | 3 later consolidation | 2 premature public config |
| Evidence maturity | 5 already implemented | 4 existing factory, CLI pending | 4 existing factory, CLI pending | 4 existing factory, CLI pending | 2 policy not demonstrated |
| Total | 45 | 47 | **58** | 45 | 32 |

Confidence HIGH for existing semantic constraints, state preservation and current need; MEDIUM for unimplemented CLI variants' implementation effort, portability beyond the currently supported provider, and any claim of measured runtime/startup cost. E's future feasibility is LOW-to-MEDIUM and does not justify its installation. Numbers compare design choices, not measured performance or security certification. The explicit hard constraints and proportionality gate, rather than the score alone, select C1.

### Incremental design and adversarial review

The smallest sufficient change is an additional host choice selecting an already-existing factory at the already-existing selection boundary. A has no complexity but blocks the required ordinary launch; B and D trade shorter spelling for conflated dimensions or duplicated syntax. E imposes policy design, configuration parsing, precedence and maintenance on all future use for a single current assertion. No current requirement justifies any extra subsystem. Deferring a general profile mechanism entails only later host-interface work: the existing grant/provider/assurance model can remain intact. Deferring D296 itself leaves TOOL019 without its ordinary full safe-save path.

The strongest objection to C1 is the long option and cumulative complexity of an executable with many grants. Accepted by the owner after explicit comparison. A short spelling or combining dimensions does not justify semantic ambiguity. A future host-controlled ergonomic layer could select the same existing grants, but no such layer, alias or profile is approved now. The escape path requires no guest API, permission model or backend rewrite.

Multiple Actors/Tasks, large workloads and long-lived services acquire no new per-operation state or coordination. The assertion follows existing grant custody, independent Contexts/Processes and explicit delegation; a grant to the same path does not inherit it. No serialization or distribution authority follows from the flag. Existing cancellation, commitment, cleanup and Process revocation remain unchanged; no new cancellation frontier. New platforms/providers must prove their own contract and must never silently select portable. No compiler, Bytecode DSL, partial evaluation, FFI or scheduler changes are implied. The cost is limited by design to existing host-option parsing, validation and grant selection at launch; the implementation must prove the boundary, rather than assert measured zero cost.

Adversarial cases: a false host statement is not verified by D296; malformed/duplicate or incompatible statements fail as usage; a valid statement with unavailable provider refuses before guest; a token after entry is data; preflight and materialization do not inherit it; a different or unassured grant cannot acquire it by sharing a root; missing Entropy cannot become a hidden grant; neither provider mode implies assurance. Existing operation-level safeguards still apply to staging binding changes, concurrent mutation, failure/cancellation, cleanup and non-CAS replacement.

## Revision-bound feasibility audit and production-Java gate

The existing [ProtosCli.java](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java) has both pre-entry parsing regions (252–368 and 549–673), existing option exclusion paths (200–215 and 475–515), a shared final grant factory selection (819–830) and existing status-1 provisioning failure handling (750–753). Direct-source services (850–873), debug (1020–1041, 3258–3295), workspace application/service (1081–1140), direct source (2570–2594), REPL and ordinary session (2597–2603, 2802–2821), and application bootstrap (2958–2985) pass the existing grant. Debug readiness follows successful bootstrap. Existing service restrictions remain.

[ProtosStandaloneHostedExecution.java](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java#L387-L441) already defines the immutable `FilesystemGrant` record, rejects rootless/portable assurance and provides `directoryWithOrdinaryAccessProfile(Path)`. Its `FilesystemProvisioning.provision` ([493–519](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/src/main/java/com/guillermomolina/protos/execution/host/embedding/ProtosStandaloneHostedExecution.java#L493-L519)) passes the assurance to the existing reinforced provider once, with refusal and no fallback. No new grant field is required.

[ProtosWorkspaceRunDriver.java](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/src/main/java/com/guillermomolina/protos/execution/workspace/ProtosWorkspaceRunDriver.java) documents and routes the existing grant only to the application (39–44, 456, 613). [ProtosPackageRunDriver.java](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/src/main/java/com/guillermomolina/protos/execution/packages/ProtosPackageRunDriver.java) documents the same isolation (55) and uses the existing grant on application routes (781, 862). Implementation must verify those boundaries through tests; no grant propagation redesign is warranted.

Pinned Truffle precedents (structural launcher analogues, not an assertion of exact D296 behavior):

- GraalPy commit [4651ab9b7869bbcdc590ec55a7ada57acc678f8d](https://github.com/oracle/graalpython/commit/4651ab9b7869bbcdc590ec55a7ada57acc678f8d), `GraalPythonMain.preprocessArguments`, [`@Override`, lines 225–266, 310–369](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/com.oracle.graal.python.shell/src/com/oracle/graal/python/shell/GraalPythonMain.java#L225-L369): local per-launch selection, long-option matching, existing boolean flag handling, explicit backend option detection. The existing GraalPy flag accepts some attached values; this is not evidence for D296's valueless-only/duplicate-reject contract.
- Same method [382–496](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/com.oracle.graal.python.shell/src/com/oracle/graal/python/shell/GraalPythonMain.java#L382-L496): separate launcher parsing, source/command boundary, remainder forwarded to `programArgs`, existing usage abort. `GraalPythonMain.launch`, [`@Override`, 781–782, 886–918](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/com.oracle.graal.python.shell/src/com/oracle/graal/python/shell/GraalPythonMain.java#L886-L918): host-selected configuration and guest arguments passed to Context builder before application execution.
- Graal commit [4e55be90199ebba8b89234fba35cb9005a61b196](https://github.com/oracle/graal/commit/4e55be90199ebba8b89234fba35cb9005a61b196), [`AbstractLanguageLauncher.launch` 281–304](https://github.com/oracle/graal/blob/4e55be90199ebba8b89234fba35cb9005a61b196/sdk/src/org.graalvm.launcher/src/org/graalvm/launcher/AbstractLanguageLauncher.java#L281-L304): preprocess before builder creation and launch. The launcher actually chooses `allowAllAccess(true)`; do not copy this permission policy into Protos. [`Launcher.parseCommonOption` 726 onward](https://github.com/oracle/graal/blob/4e55be90199ebba8b89234fba35cb9005a61b196/sdk/src/org.graalvm.launcher/src/org/graalvm/launcher/Launcher.java#L726): separate option recognition and application. The D296 host assurance itself is a Protos semantic invariant already implemented, not an inferred equivalent upstream feature.

These demonstrate the existing launcher pattern but do not discharge the owner's per-production-Java-edit equivalence gate. Before any production Java edit is included in an implementation prompt, pin its equivalent method, applicable annotation and behavior in another Truffle language (preferably GraalPy), including any proposed validation/duplicate handling and grant selection behavior. Where equivalence is not verified, do not invent a solution or write that edit. Reuse existing Protos machinery; no guest `int`, legacy path, bypass, issue-tagged production identifiers, or cross-language references in production comments. No new production Java is authorized by this decision record alone.

## Implementation acceptance and coordination boundary

After durable ratification allocate a minimal general I-family item, with the primary normative addition in PROCESS_IO's host-grant contract, any genuinely necessary FILESYSTEM cross-reference, specification fragment, CLI help and affected guide/embedding/tutorial/example reconciliation and normal changelog in that same item. No separate normative Issue. Keep the public publication operation and existing provider implementation unchanged unless evidence establishes a different already-approved requirement; any materially new decision requires its own gate. No production code, tests, builds, benchmarks, product release or repository validation were executed during this design review.

Acceptance to cover:

- absent grant, ordinary default and explicit portable unchanged; explicit reinforced without assertion remains unassured;
- valid assured grant with and without independent Entropy; exact once-only option across both regions, all orderings, malformed values, missing root/mode, incompatible portable, all ineligible routes and executable help/version;
- exact guest arguments after source/entry and `-e` input, no state leak across invocations of the same CLI object;
- direct source, evaluation, REPL, run, debug and already-supported source/module service; preserve route-specific service eligibility, stdout/control-stream boundaries and debug readiness on refusal;
- unavailable provider/root refusal, no fallback, no guest execution or preflight for invalid syntax, no preflight/materialization inheritance, exact grant identity even with identical root;
- actual supported provider positive new-file and replacement publication using genuine independent Entropy, unsupported provider/assurance with valid publication arguments fails before entropy/effects; existing cleanup, cancellation, failure and receipt contracts remain covered;
- JVM and Native applicable focused acceptance, then human-executed `make check-all` and the required full PR CI gate. No performance benchmark required solely for a proven startup-only change; investigate any actual execution-path delta.

`DECISION_APPROVAL_PROVENANCE=PASS` in the active interaction; `DECISION_INVARIANT_CONSISTENCY=PASS` for the selected design. `REQUIRED_DURABLE_PUBLICATION` is pending until integration and exact revision reread; formal Project/Issue/native dependency postconditions must also be verified. No priority/assignee inferred. D296 remains open pending this transaction. TOOL019 must remain blocked until the derived implementation is delivered; D297 and other independent work remain unchanged. No Issue or repository mutation is claimed by this record prior to its publication.
