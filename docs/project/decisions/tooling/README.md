# Tooling decision records

This role contains durable **non-normative** decision records whose primary
domain is implementation-independent tooling or package-system policy, including
Package Tool, Test Tool and similar project-tool contracts.

A tooling decision belongs here when it:

- does not define observable Protos language or Standard Library semantics;
- does not select a concrete host/runtime/VM/OS architecture; and
- is durable enough to outlive the implementation slice that consumes it.

The identifier family is orthogonal to this role. Existing `Dxxx` identifiers
are retained when already allocated; moving such a record here does not rename
the decision or change its outcome.

DOC002-F2 migrated the initial ratified tooling-domain set into this role:

- [`D053_PACKAGE_EXECUTION_PLAN_ABI_EVOLUTION.md`](D053_PACKAGE_EXECUTION_PLAN_ABI_EVOLUTION.md)
- [`D055_ASYNCHRONOUS_EXACT_EXECUTION_BOUNDARY.md`](D055_ASYNCHRONOUS_EXACT_EXECUTION_BOUNDARY.md)
- [`D056_EXTERNAL_PACKAGE_PATH_DEPENDENCY_SEMANTICS.md`](D056_EXTERNAL_PACKAGE_PATH_DEPENDENCY_SEMANTICS.md)
- [`D057_WORKSPACE_SEMANTICS_FOR_IMMUTABLE_EXTERNAL_PACKAGES.md`](D057_WORKSPACE_SEMANTICS_FOR_IMMUTABLE_EXTERNAL_PACKAGES.md)
- [`D060_PUBLIC_DEBUGGER_LAUNCHER_READINESS.md`](D060_PUBLIC_DEBUGGER_LAUNCHER_READINESS.md)
- [`D061_STANDARD_LIBRARY_API_REFERENCE_AUTHORITY.md`](D061_STANDARD_LIBRARY_API_REFERENCE_AUTHORITY.md)
- [`D062_CANONICAL_API_DOCUMENTATION_AUTHORING_CONVENTION.md`](D062_CANONICAL_API_DOCUMENTATION_AUTHORING_CONVENTION.md)
- [`D064_NEUTRAL_DOCUMENTATION_MODEL_SCHEMA_AND_STABLE_SYMBOL_IDENTITY.md`](D064_NEUTRAL_DOCUMENTATION_MODEL_SCHEMA_AND_STABLE_SYMBOL_IDENTITY.md)
- [`D063_CLI_DIAGNOSTIC_INSPECTION_GUEST_STACK.md`](D063_CLI_DIAGNOSTIC_INSPECTION_GUEST_STACK.md)
- [`D065_FILE_BACKED_TOOLING_SOURCE_PATH_IDENTITY.md`](D065_FILE_BACKED_TOOLING_SOURCE_PATH_IDENTITY.md)

Their existing identifiers and decision outcomes are unchanged. This list is
not a closed manifest for future tooling decisions.

Subsequent ratified tooling decisions include:

- [`D087_SHARED_BUNDLED_TOOL_TOML_BOOTSTRAP_AUTHORITY.md`](D087_SHARED_BUNDLED_TOOL_TOML_BOOTSTRAP_AUTHORITY.md) — amended 2026-10-06 after AUD017: one canonical public `std:toml/TOML` implementation serves bundled tools and users; project package-resolution bootstrap independence and explicit persisted TOML dialect pinning remain required, while the private `tool-shared:Toml10` engine is retired after migration.
- [`D122_TEST_TOOL_COMPOSABLE_SUITE_GRAPH.md`](D122_TEST_TOOL_COMPOSABLE_SUITE_GRAPH.md)
- [`D123_TEST_TOOL_SUITE_IDENTITY.md`](D123_TEST_TOOL_SUITE_IDENTITY.md)
- [`D124_STATIC_REFERENCES_IDENTITY_AMBIGUITY_COMPLETENESS.md`](D124_STATIC_REFERENCES_IDENTITY_AMBIGUITY_COMPLETENESS.md)
- [`D125_TEST_TOOL_EXECUTION_REQUIREMENT.md`](D125_TEST_TOOL_EXECUTION_REQUIREMENT.md)
- [`D126_TEST_TOOL_CORPUS_IDENTITY.md`](D126_TEST_TOOL_CORPUS_IDENTITY.md)
- [`D127_VSCODE_EXTENSION_DEPENDENCY_BUNDLING_RUNTIME_BOUNDARY.md`](D127_VSCODE_EXTENSION_DEPENDENCY_BUNDLING_RUNTIME_BOUNDARY.md)
- [`D128_VSIX_REPRODUCIBILITY_IDENTITY_CANONICAL_ARTIFACT.md`](D128_VSIX_REPRODUCIBILITY_IDENTITY_CANONICAL_ARTIFACT.md)

Observable Protos semantics remain authoritative under `spec/`. Concrete
runtime/host architecture belongs under [`../platform/`](../platform/README.md).
Language/specification decision rationale belongs under
[`../language/`](../language/README.md).

DOC002-F0 ratified this role by explicit project-owner approval on 2026-09-10.\n- [`D129_TEST_TOOL_PER_CASE_PROJECT_TREE.md`](D129_TEST_TOOL_PER_CASE_PROJECT_TREE.md)\n


- [`D132_PLAIN_TWO_COLUMN_MANIFEST_SEMANTICS.md`](D132_PLAIN_TWO_COLUMN_MANIFEST_SEMANTICS.md)
- [`D133_TEST_TOOL_PER_CASE_CASE_AUTHORITY_SCHEDULING.md`](D133_TEST_TOOL_PER_CASE_CASE_AUTHORITY_SCHEDULING.md)

- [`D137_DIRECT_ENTRY_LOCAL_SOURCE_RESOLUTION.md`](D137_DIRECT_ENTRY_LOCAL_SOURCE_RESOLUTION.md)

- [`D138_SOURCE_DOCUMENTATION_MODEL.md`](D138_SOURCE_DOCUMENTATION_MODEL.md)

- [`D151_TEST_TOOL_FILE_SELECTION.md`](D151_TEST_TOOL_FILE_SELECTION.md)
- [`D152_TEST_TOOL_LOCAL_FIRST_ARCHITECTURE.md`](D152_TEST_TOOL_LOCAL_FIRST_ARCHITECTURE.md)
- [`D153_TEST_TOOL_LOGICAL_CASE_DISCOVERY_REMATERIALIZATION.md`](D153_TEST_TOOL_LOGICAL_CASE_DISCOVERY_REMATERIALIZATION.md)
- [`D155_TEST_TOOL_CASE_RESULT_AND_CLI_OUTCOME_POLICY.md`](D155_TEST_TOOL_CASE_RESULT_AND_CLI_OUTCOME_POLICY.md)
- [`D174_TEST_TOOL_CASE_LIFECYCLE_OBSERVABILITY.md`](D174_TEST_TOOL_CASE_LIFECYCLE_OBSERVABILITY.md)
- [`D176_TEST_TOOL_STALLED_IN_FLIGHT_CASE_PRESENTATION.md`](D176_TEST_TOOL_STALLED_IN_FLIGHT_CASE_PRESENTATION.md)
- [`D181_EXACT_REVISION_D064_PUBLICATION_AND_DISTRIBUTION_BUILD_BOUNDARY.md`](D181_EXACT_REVISION_D064_PUBLICATION_AND_DISTRIBUTION_BUILD_BOUNDARY.md) — producer-side exact-revision D064 publication, unified JVM/Native/D064 artifact construction, and explicit separation between artifact build and public release publication.
- [`D182_EXACT_REVISION_D064_GHCR_OCI_PUBLICATION_RETENTION_AND_DISCOVERY_BOUNDARY.md`](D182_EXACT_REVISION_D064_GHCR_OCI_PUBLICATION_RETENTION_AND_DISCOVERY_BOUNDARY.md) — public GHCR/OCI exact-revision D064 publication using source revision `X`, D064 content SHA-256 `H`, immutable OCI manifest digest `M`, revision-derived discovery only, indefinite project retention, and release-independent consumption.
- [`D183_CANONICAL_SOURCE_FORMATTING_POLICY_AND_PRESERVATION_CONTRACT.md`](D183_CANONICAL_SOURCE_FORMATTING_POLICY_AND_PRESERVATION_CONTRACT.md) — fixed canonical Protos structural formatting with conservative lexical/source-form preservation, fail-closed invalid-source behavior, deterministic/idempotent output, and editor-independent style authority.

- [`D185_TEST_TOOL_LOGICAL_CASE_IDENTITY_DISCOVERY_EXACT_SELECTION.md`](D185_TEST_TOOL_LOGICAL_CASE_IDENTITY_DISCOVERY_EXACT_SELECTION.md) — versioned structured logical Case identity with opaque canonical CaseRef transport, machine-readable discovery, repeatable exact selection, and shard-policy separation.
- [`D194_CANONICAL_LINT_DIAGNOSTICS_RULE_AND_FIX_POLICY.md`](D194_CANONICAL_LINT_DIAGNOSTICS_RULE_AND_FIX_POLICY.md) — owner-ratified modified B: proof-first source-local lint, default correctness rules only after individual soundness/utility admission, opt-in nonduplicative style, stable versioned diagnostics, explicit proven fixes, zero unused-runtime overhead, and deferred first-rule/CLI/CI selection.
- [`D195_SINGLE_SOURCE_LINT_PUBLIC_CLI_CI_CONTRACT.md`](D195_SINGLE_SOURCE_LINT_PUBLIC_CLI_CI_CONTRACT.md) — owner-ratified single-source `protos lint` text/JSON v1 CLI/CI, static parser + two D194 warning rules, opt-in warning failure, explicit 0/1/2/3/70 exits, no guest runtime, no new rules or project discovery.

- [`D227_REPL_TAB_COMPLETION_CANDIDATE_AUTHORITY_AND_LIVE_SESSION_VISIBILITY.md`](D227_REPL_TAB_COMPLETION_CANDIDATE_AUTHORITY_AND_LIVE_SESSION_VISIBILITY.md) — owner-ratified revised A1, 2026-10-31: read-only live Actor-owned lexical names plus parser-proven candidates for interactive TAB, without guest evaluation, context materialization, or LSP dependency; CLI011 owns implementation.

- [`D228_REPL_RECEIVER_SELECTOR_TAB_COMPLETION_AUTHORITY_AND_DELEGATION.md`](D228_REPL_RECEIVER_SELECTOR_TAB_COMPLETION_AUTHORITY_AND_DELEGATION.md) — owner-ratified D228-A1, 2026-10-31: parser-proven receiver selector names, own and delegated Protos slots, bounded Actor-owned read-only observation without guest execution; I134 owns one implementation slice.
- [`D247_EXPLICIT_NETWORK_ROOTACTOR_SERVICE_CLI_RATIFIED.md`](D247_EXPLICIT_NETWORK_ROOTACTOR_SERVICE_CLI_RATIFIED.md) — owner-ratified Candidate C (2026-11-07): independent `--allow-network` and `--service=<binding>` application CLI options; D248 Filesystem and D249 Resolver are separate open investigations.

- [`D258_UNBOUND_DOCUMENT_LOCAL_GO_TO_DEFINITION_AUTHORITY.md`](D258_UNBOUND_DOCUMENT_LOCAL_GO_TO_DEFINITION_AUTHORITY.md) — 2026-11-18 owner-ratified Candidate B: only complete same-URI/current-snapshot D110 definitions for open unbound Protos buffers; express D209-C Definition-only and D110-B′ clauses 11–12 scoped amendments, with D085/D089/D124 and cross-file authority unchanged. Implementation: [I168 #1135](https://github.com/protoslang/protos/issues/1135).

- [D282-B1 — Explicit external project Case Network and Resolver grants](D282_B1_EXPLICIT_EXTERNAL_PROJECT_TEST_NETWORK_RESOLVER.md) — owner-selected 2026-12-07; independent ordinary opt-in grants, no new fixture infrastructure; implementation pending.

- [D297-C1-R1 — Standalone cooperative interruption](D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md) — owner-selected 2026-12-13; default-off executable-only host policy, existing RootTask cooperative cancellation, no new guest API. Implementation: [I211 #1493](https://github.com/protoslang/protos/issues/1493).

- [D307-C — Common host capabilities by default for local programs](D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md) — owner-ratified 2026-12-24; `--restricted` or any capability option replaces the default; services, Tools and embedding are unchanged. [Decision packet](../../work/D307/D307_TRUSTED_LOCAL_CLI_DEFAULT_PACKET.md); [D307 #1643](https://github.com/protoslang/protos/issues/1643). Specification and implementation pending.

- [D319-B1 — Import root of a linked direct entry file](D319_B1_LINKED_ENTRY_IMPORT_ROOT_RATIFIED_2026_12_24.md) — owner-ratified 2026-12-24; a linked entry imports from the directory of its real file, while tools keep showing the link. [Decision packet](../../work/D319/D319_LINKED_ENTRY_IMPORT_ROOT_PACKET.md); [D319 #1696](https://github.com/protoslang/protos/issues/1696). Implemented by [I225 #1701](https://github.com/protoslang/protos/issues/1701) in [main `fc1449e8`](https://github.com/protoslang/protos/commit/fc1449e8dd0685a00e954ee57120248ded196c7f).

- [D320-A — Deferred native provider of the default execution capability](D320_A_DEFERRED_DEFAULT_EXECUTION_PROVIDER_RATIFIED_2026_12_24.md) — owner-ratified 2026-12-24; a default `execution` loads its native provider at the first `start`, while `--allow-execution` still loads it at startup. [Decision packet](../../work/D320/D320_DEFAULT_EXECUTION_PROVIDER_PACKET.md); [D320 #1709](https://github.com/protoslang/protos/issues/1709). Implementation: [PERF087 #1706](https://github.com/protoslang/protos/issues/1706).
