# D278 — External project test discovery and execution

Status: **Owner-selected and ratified tooling contract — Candidate C1**.

Owning Issue: [D278 / #1350](https://github.com/guillermomolina/protos/issues/1350).

Approval provenance: on 2026-12-06 the project owner explicitly stated "Apruebo **D278-C1**" in the active design interaction, following presentation of the candidate's exact contract, alternatives, capability boundary, compatibility consequences and deferrals. The owner also explicitly authorized bounded direct publication of this record in this repository. This selection is not evidence that implementation or validation has occurred.

Investigation baselines: [Protos revision `f7999e2502044eeda1904219599f72e67eef59f0`](https://github.com/guillermomolina/protos/commit/f7999e2502044eeda1904219599f72e67eef59f0); [website revision `f60c37d990de2a7cd2bf6060b3155b362be66d0e`](https://github.com/guillermomolina/protos-website/commit/f60c37d990de2a7cd2bf6060b3155b362be66d0e). Motivating consumer: [WEB016](https://github.com/guillermomolina/protos-website/issues/12).

## Selected contract

Extend the existing bundled Test Tool to ordinary external local projects. Retain one logical Case planning, discovery, selection, admission, execution and reporting pipeline. The selected project supplies a different authoritative corpus and execution binding, not another runner. No new Core language semantics, parser syntax, VM primitive, scheduler, benchmark framework or package resolver is selected.

### Project and registration

- `protos test --project PATH` selects exactly one project root. `--project .` is the normal project-root invocation; an explicit absolute path is also supported. No ancestor search, implicit project detection, recursive nested-project discovery or fallback to repository tests on invalid project input.
- Without `--project`, preserve the existing official repository/distribution corpus behavior, arguments, CaseRefs and results. The existing internal repository scope and progress policies remain repository-only.
- Require the selected root's valid `package.toml`, consistent `protos.lock` and direct child `tests.toml`. Reuse Package Tool preflight and existing lock/verified local dependency materialization. No resolution updates, automatic installation or network acquisition.
- `tests.toml` is separate from the package manifest and uses TOML 1.0, with mandatory integer `test-manifest-version = 1` and mandatory `[groups]` containing `default`. Other group names begin with a lowercase ASCII letter and contain lowercase ASCII letters, digits or hyphens. Each group declares an ordered list of exact relative test SOURCE paths rooted in the package. A source belongs to one group in generation 1. Reject invalid descriptors, unknown/ambiguous inputs, duplicate sources, absolute paths, escapes and symlink aliases. Validate the entire descriptor and source existence before execution, without evaluating unselected group declarations.
- No recursive/glob naming-convention authority, executable registration callbacks, plugin or test-specific package exports. Only the root package's tests are registered; dependencies and workspace members are not auto-registered.

Example:

```toml
test-manifest-version = 1

[groups]
default = ["tests/MathTest.protos"]
performance = ["tests/MarkdownPerformance.protos"]
```

### Plan, identity, selection

Use the existing explicit SuiteGraph, CorpusBinding and ExecutionRequirement separation. A project corpus identity derives from the validated package ID in the separate `project/corpus/` namespace (example: `project/corpus/protos-website`), not an absolute checkout path or version. Keep logical source path plus local Test name and the current opaque CaseRef V1 codec. Group membership, jobs, physical placement, checkout relocation, declaration reorder and body changes do not enter identity. Renaming a logical source, package identity or Test name changes identity. Identically named independent packages are not promised globally distinct CaseRefs; exactly one project is authorized per invocation and refs never create authority.

The pipeline is project preflight and complete registration validation, group selection (one optional `--group NAME`, default `default`), existing file/directory union selection, discovery of selected sources, exact CaseRef selection, global D264 sharding, listing or execution. Preserve descriptor source order and declaration order, not argument or completion order. Preserve existing file/directory selection semantics: they never register a source; exact selection is against the active authorized plan. Unknown group, invalid/out-of-scope selector, unintentional empty selection, malformed declaration and duplicate identity fail closed. Valid empty shards succeed. Preserve `protos.test.cases/v1`, existing `--list-cases`, repeatable `--case`, `--file`, `--directory`, `--jobs`, and paired shard options. Listing never invokes selected bodies or provisions their execution grants.

### Declaration and resolver

Use ordinary `std:test/test` named frozen Test values in the explicit ordered `tests` declaration and `std:test/assertions`. No new annotations, test grammar, global registration or special concurrency model. Discovery evaluates ordinary module initialization in an isolated module-cache domain, without Case execution authority; the tool does not invoke bodies at discovery. Preserve D153 inert ordered selector signatures and duplicate-name rejection. Discovery and execution use the same validated package-resolution authority: `std:`, `self:`, confined relative SOURCE imports and locked `dep:` exported MODULE imports. No arbitrary host file access, private dependency SOURCE route, or access to internal bundled-tool sources merely because a file is registered. No separate Package Resolver.

For every retained Case use a fresh semantic Process/RootActor, reconstruct the declaration, validate the entire relevant signature, select exactly one body, then provision the selected environment and invoke that body. No live Closure is transported across Processes. No source snapshot guarantee: an unchanged declaration signature does not establish immutable code or fixture contents. Reproducible runs require stable inputs.

### Explicit Case environment and reporting

The selected C1 extension to the existing public library Test callable forwards ordinary arguments to its body (rather than always calling the body without arguments):

```protos
call: (...arguments) => {
    body(...arguments)
}
```

Existing zero-argument `test()` and existing repository Test Tool invocation retain their behavior. The external-project mode invokes the selected Test with one ordinary environment object; bodies that declare no parameters remain valid under ordinary surplus-argument semantics. This is an explicitly selected observable Standard Library behavior delta; reconcile the owning library contract and guide as applicable in implementation, not by treating this record as normative language specification.

The environment contains private captured `stdout` and `stderr`, and only the explicitly authorized additional capabilities. It is not a service locator and exposes no Test Tool Process. No environment during declaration evaluation or signature validation. Imported helper modules acquire authority only through ordinary explicit passing. The selected environment is provided after validation and before body execution:

- `--allow-timing`: supply genuine Core Timing as `environment.timing`, using its existing monotonic nanoseconds protocol and owning Process/Actor lifecycle.
- `--fixtures PATH`: authorize a confined, read-only fixture directory within the selected project. Each Case receives its own Filesystem capability representation in `environment.filesystem`; no shared handles or mutable state. Physical read-only fixture data need not be copied per Case. No default project filesystem grant. No write permission, escape or general resource provider activation.
- No implicit Network, Resolver, Entropy, Clock, external execution or general filesystem authority. No global capability, new timer, resource registry, resource scheduler or provider API.
- `--show-output`: explicitly present captured output including successful Cases, attributed unambiguously to each Case, in logical order, without interleaving or terminal-control interpretation. Reuse existing frozen captured stdout/stderr Bytes and existing result/progress model. Keep listing JSON uncontaminated and normal output behavior unchanged without the option. Capture-memory limitations remain; no streaming/telemetry subsystem selected.
- Functional and performance groups are ordinary Cases with ordinary assertions. Timings are observations, not automatic thresholds or failure classifications. Use serial execution for comparable measurements when desired; parallel execution remains legal.

Example invocation:

```sh
protos test --project . --group performance --allow-timing --fixtures tests/fixtures --show-output --jobs 1
```

## Invariant and delta reconciliation

| Existing authority | C1 treatment |
| --- | --- |
| [D122](D122_TEST_TOOL_COMPOSABLE_SUITE_GRAPH.md) | Explicit composition, deterministic plan before scheduling; no recursive discovery authority. |
| [D125](D125_TEST_TOOL_EXECUTION_REQUIREMENT.md) | Separate execution requirement from source/corpus identity; host binds existing mechanisms, external project cannot mint repository requirement IDs. |
| [D126](D126_TEST_TOOL_CORPUS_IDENTITY.md) | Invocation-scoped binding and separate logical corpus identity; no physical location in refs. |
| [D129](D129_TEST_TOOL_PER_CASE_PROJECT_TREE.md) | Retain existing project-tree fixture route; external read-only fixtures have private Case capability representations, not a new resource-provider model. |
| [D151](D151_TEST_TOOL_FILE_SELECTION.md) | File selection projects registered membership only. |
| [D152](D152_TEST_TOOL_LOCAL_FIRST_ARCHITECTURE.md) | One fresh Process per Case, bounded existing admission, no execution waves or parallel runner. |
| [D153](D153_TEST_TOOL_LOGICAL_CASE_DISCOVERY_REMATERIALIZATION.md) | Authority-free declaration, inert signature, rematerialization and signature check before grant and body. C1 selects the previously deferred explicit environment representation for this mode. |
| [D185](D185_TEST_TOOL_LOGICAL_CASE_IDENTITY_DISCOVERY_EXACT_SELECTION.md) | Opaque existing CaseRef, exact discovered-plan selection, stable listing. |
| [D264](D264_TEST_TOOL_DISTRIBUTED_CASE_SHARDING.md) | Global partition after exact selection; valid empty shards remain successful. |

TOOL002/TOOL005 establish the existing pipeline and repository ownership. TOOL009 removes migration paths and retains one logical-only production route. TOOL009-G supplies exact listing and selection. TOOL015/TOOL016 repository scope and progress presentation remain unchanged for repository mode and must not become external project authority.

The observable additions explicitly selected are project mode, descriptor, group selector, project identity namespace, project-local resolver binding, environment argument/forwarding, explicit Timing and fixture grants, and successful captured-output presentation. No earlier owner-approved invariant is intentionally reopened. The existing D133 fixture route is not permission to expose authority during discovery. Existing resource-backed logical cases still fail closed; C1 does not reactivate that path.

## Comparative investigation and falsification

| Candidate | Result |
| --- | --- |
| A — retain application runners | Rejected: does not solve duplicate discovery, scheduling, reporting and isolation. |
| B — recursive conventional discovery | Rejected for generation 1: naming/existence would confer registration, requiring exclusion, nesting, fixture and alias rules. |
| C1 — explicit project descriptor | Selected: explicit authority, no Package Manifest extension, reuse of logical pipeline. |
| D — tests section in package.toml | Rejected: current strict package schema would change and unnecessarily couple packaging and test policy. |
| File selector as registration, executable plugins, independent benchmark runner | Disqualified by D151 or duplicate policy. |

The presented scores (1–5, total out of 60; architectural confidence high, integration-cost confidence medium) were:

| Criterion | A | B | C1 | D |
| --- | ---: | ---: | ---: | ---: |
| Correctness/invariants | 2 | 4 | 5 | 5 |
| Protos alignment | 3 | 3 | 5 | 4 |
| Present-need proportionality | 2 | 4 | 5 | 3 |
| Incremental growth | 1 | 4 | 4 | 4 |
| Future options | 2 | 4 | 5 | 4 |
| Scalability | 2 | 3 | 4 | 4 |
| Conceptual simplicity | 2 | 4 | 4 | 4 |
| Portability | 3 | 4 | 5 | 5 |
| Runtime/resource cost | 3 | 3 | 4 | 4 |
| Failure/operability | 2 | 3 | 5 | 4 |
| Reversibility/migration | 2 | 3 | 4 | 3 |
| Evidence maturity | 5 | 4 | 3 | 3 |
| Total | 29 | 43 | 53 | 47 |

A avoids immediate implementation but exports repeated costs to every project. B is convenient yet introduces hidden membership and traversal rules. C1 makes registration exact, avoids tree scanning, keeps packaging independent, preserves stable identity and bounds runtime cost to selected work. D is explicit but couples manifest evolution, validation and package identity policy. C1/D integration cost remains unmeasured. Scores are not performance results or a substitute for invariants.

Prior-art pointers: [pytest discovery/imports](https://docs.pytest.org/en/stable/explanation/goodpractices.html), [Go test](https://pkg.go.dev/cmd/go), [Cargo targets](https://doc.rust-lang.org/stable/cargo/reference/cargo-targets.html), [Cargo test and output](https://doc.rust-lang.org/cargo/commands/cargo-test.html), [Node test isolation](https://nodejs.org/api/test.html), [Mix test source](https://github.com/elixir-lang/elixir/blob/main/lib/mix/lib/mix/tasks/test.ex), [JUnit Platform](https://junit.org/), [Bazel](https://bazel.build/), [GraalVM language compatibility](https://www.graalvm.org/compatibility/), [GraalJS](https://www.graalvm.org/javascript/docs/), [GraalPy](https://www.graalvm.org/python/docs/). Conventions, explicit targets and language-level declarations illustrate different membership models; package resolution, identity and isolation must remain orthogonal. These are tooling precedents, not proof of any Java implementation equivalence. Espresso/JUnit and TruffleRuby provide ecosystem analogies; Sulong, SimpleLanguage and Pkl do not supply a directly comparable project Case contract.

Falsification cases: unregistered source never runs; invalid lock fails preflight; out-of-root/alias paths fail; duplicate local names fail; equal names in distinct sources are valid; mismatched signature fails rematerialization; no Case authority during discovery; independent mutable module state across Cases; out-of-scope refs fail; valid empty shards succeed; no output cross-contamination; cancellation/termination and current exit classification remain intact. Very large declarations retain existing rematerialization costs; large captured output retains existing memory limits. The strongest objections are explicit file registration burden and observable forwarding change. Future conventions can construct the same plan without redefining Case identity; later resourceful fixtures or multiple-project composition can reuse the existing authority boundaries. Deferral avoids speculative provider, plugin, snapshot, telemetry and distributed coordination layers.

## Implementation and evidence boundary

Relevant revision-bound sources:
- [Test Tool](https://github.com/guillermomolina/protos/tree/f7999e2502044eeda1904219599f72e67eef59f0/protos/tools/test): Main, Options, RepositorySuite, Manifest, Discovery, LogicalCasePlan, LogicalCaseRunner, LogicalCaseDispatch, LogicalCaseResult, CaseRef, CaseSelection, FileSelection, ResourceRequirements and ResourceBinding.
- [Test library](https://github.com/guillermomolina/protos/tree/f7999e2502044eeda1904219599f72e67eef59f0/protos/lib/test), [Package Tool](https://github.com/guillermomolina/protos/tree/f7999e2502044eeda1904219599f72e67eef59f0/protos/tools/package): ManifestSchemaV1 and ExecutionPlan; [CLI](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/src/main/java/com/guillermomolina/protos/cli/ProtosCli.java) and existing corpus/execution registries.
- [Logical Case facilities](https://github.com/guillermomolina/protos/tree/f7999e2502044eeda1904219599f72e67eef59f0/src/main/java/com/guillermomolina/protos/execution/tools/test/cases), [direct-file resolver](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/src/main/java/com/guillermomolina/protos/execution/modules/ProtosDirectFileModuleResolver.java), workspace/package execution resolvers, captured observation and Timing host facility.
- [MODULES](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/spec/semantics/MODULES.md), [FILESYSTEM](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/spec/io/FILESYSTEM.md), [PROCESS_IO](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/spec/io/PROCESS_IO.md), [TIMING](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/spec/io/TIMING.md), [Test Tool guide](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/docs/guide/tools/test-tool.md), [Package Tool guide](https://github.com/guillermomolina/protos/blob/f7999e2502044eeda1904219599f72e67eef59f0/docs/guide/tools/package-tool.md).
- Website [package.toml](https://github.com/guillermomolina/protos-website/blob/f60c37d990de2a7cd2bf6060b3155b362be66d0e/package.toml), [private runner](https://github.com/guillermomolina/protos-website/blob/f60c37d990de2a7cd2bf6060b3155b362be66d0e/tests/native/RunAll.protos), [Markdown tests](https://github.com/guillermomolina/protos-website/blob/f60c37d990de2a7cd2bf6060b3155b362be66d0e/tests/native/MarkdownTest.protos), [Makefile](https://github.com/guillermomolina/protos-website/blob/f60c37d990de2a7cd2bf6060b3155b362be66d0e/Makefile).

Static findings: current Main starts at RepositorySuite.root; CLI binds installed distribution corpora; direct-file resolver confines imports to the selected source's parent, insufficient for the website's relative imports to Site; package resolvers already implement project imports and locked dependency authority. Existing logical execution captures output as Bytes; successful output presentation is missing. The existing Test constructor calls body with no arguments. Existing resource-catalog parsing does not enable resource-backed logical execution.

Investigation limitations disclosed before approval: some long documents were inspected by relevant ranges rather than full-document reads; precise production Java/Truffle equivalence and installed JVM/Native execution have not been demonstrated. The owner selected the exact public candidate notwithstanding these explicitly reported limitations. Do not claim exhaustive completed implementation evidence or treat this record as approval of any concrete Java adaptation. Before dependent editing recheck current sources and complete the applicable normative reads, resolve any genuinely new semantic choice through the owner gate, and establish exact equivalent methods/annotations/behavior in an established Truffle language (prefer GraalPy) for every proposed production Java change. Prefer zero Java changes; reuse host boundaries, preserve guest long/double/boolean and established specialized hot paths. No new Java primitive, node, scheduler, resolver, or infrastructure is authorized.

Acceptance: installed JVM and Native external-project execution without a Protos source checkout; root package sources and locked dependency imports; authority-free listing; default/group/file/directory/exact selection; deterministic global sharding; bounded jobs and fresh Process isolation; failure/exit behavior; path and grant confinement; monotonic Timing; read-only fixtures; attributed captured output including passing cases; unchanged official repository behavior; representative offline Markdown/rendering consumer. Website migration and performance suite remain separate downstream work. No tests, builds, source edits, or new measurements were performed in this decision interaction.

Deferred: implicit project discovery, workspace-wide/multiple-project aggregation, overlapping groups, glob discovery, general resource providers, writable/private fixture trees, network integration grants, automatic dependency installation, benchmark statistics/thresholds/history, streaming results, remote scheduler, timeout/kill redesign, source snapshots and website-specific suites.
