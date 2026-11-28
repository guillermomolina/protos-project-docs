# Devcontainer — Protos 0.4.252, VS Code 0.2.5 and GraalVM 25.6 refresh

Date: 2026-11-28.

This is non-normative downstream consumer-product evidence, following the historical DIST014 / [Protos #810](https://github.com/guillermomolina/protos/issues/810) workflow. It does not reopen DIST014 or allocate a new formal work identifier. Related completed work: [DIST027 #1219](https://github.com/guillermomolina/protos/issues/1219), [DIST028 #1226](https://github.com/guillermomolina/protos/issues/1226), and [extension REL002 #7](https://github.com/guillermomolina/protos-vscode-extension/issues/7).

## Verified published coordinates

| Item | Identity |
| --- | --- |
| Devcontainer source | [c883771804aa9c7f4801813bf1e0cedf065c6888](https://github.com/guillermomolina/protos-devcontainer/commit/c883771804aa9c7f4801813bf1e0cedf065c6888) |
| Previous revision | df2018df35babfaeed5d6be298e88d6904c1986e |
| Protos release | [v0.4.252](https://github.com/guillermomolina/protos/releases/tag/v0.4.252) |
| Release source | 328ca5a3ecde93ad61ed688ad6fa2790995a1ea7 |
| Native archive | protos-0.4.252-native-linux-x86_64.zip |
| Native archive SHA-256 | 499b8f1f3304db6e38fdf5f14183f1ddd87e05926ff852a755d36cbe2e81919f |
| Native archive build GraalVM | 25.5.5.0.3 |
| VS Code extension | guillermomolina.protos@0.2.5 |
| Extension release source | a3771803c0a8ee0fd9635c7c2888038748abb7ee |
| Canonical GitHub VSIX SHA-256 | 3eb030b037ff2bf7c2bf6a9c22220e311741a665e084cb75ff3833f36add4108 |
| Container base | ghcr.io/graalvm/jdk-community:25i6-25.0.5.1-ol10@sha256:5016769f3f06c9f19fb96b46cd7cae7a401c9d8661a22dcc4400b84cc3906fcd |

The published Native runtime remains self-contained and does not require the separate JDK installed in the container. No Protos source build, new core release or change to runtime semantics is involved. The container base digest is the same one already selected in the [benchmark runner refresh](https://github.com/guillermomolina/protos-benchmarks/commit/9095a63a512404eec137ec5e0d8195a084f6423b).

## Exact product delta

GitHub inspection confirmed the eight changed paths (178 insertions, 12 deletions): `.devcontainer/Dockerfile`, `.devcontainer/devcontainer.json`, `versions.json`, `README.md`, `examples/README.md` and three new files under `examples/control-flow/`. Runtime and editor pins agree across configuration and README. The existing Native archive checksum, extraction, version and smoke gates are preserved.

The three new examples were downloaded from the exact published Protos source revision and verified against their Git blob identities before writing. GitHub independently confirms these same blob identities in the published devcontainer:

| File | Git blob SHA-1 |
| --- | --- |
| status-dispatch.protos | 8783b806286387cf30ca17c3cae448b16f9b587a |
| structural-dispatch.protos | 67b0109cf22b1a1d89e5ff07d84cb1b0947c583e |
| custom-case-selection.protos | 3e81505b9f2f8e9525e2f69a8a7e45662c656878 |

The upstream license notices remain intact because the examples are byte-identical copies.

## Maintainer-executed validation

After rebuilding the actual devcontainer, the maintainer supplied terminal output proving:

- `java -version`: OpenJDK 25.0.5.1, GraalVM CE 25.6.5.1+2.1 (25.0.5.1+2-jvmci-25.6-b29).
- `protos --version`: Protos 0.4.252.
- `getconf GNU_LIBC_VERSION`: glibc 2.39.
- Native CLI smoke: exact output `devcontainer smoke`.
- All three new contextual-match examples exited successfully in a chained command, with the expected dispatch, capture, fallback and custom caseOf results; all printed Boolean checks were true.
- The `code` command was not available on the container PATH. The VS Code Server extension registry was queried directly with jq and returned exactly one matching entry: `guillermomolina.protos`, version `0.2.5`, relative location `guillermomolina.protos-0.2.5`, followed by `VSCODE_EXTENSION_VERSION: PASS`. This is installation identity evidence, not independent registry-to-VSIX byte parity or a new editor behavior test.
- Before publication, `git fetch origin main` and `git rev-list --left-right --count HEAD...origin/main` returned 0 0. Both working-tree and staged diff whitespace checks passed. The maintainer staged exactly the eight intended paths, committed, pushed main and reported clean status. The exact resulting main revision was independently verified via GitHub.

The prior [CI003/REL002 installed-editor acceptance](https://github.com/guillermomolina/protos-project-docs/blob/5dd38961ce164bb5e8fbac2e574bb3e336af7b54/docs/project/evidence/LM009/LM009_VSCODE_EXTENSION_0_2_5_CI003_RELEASE_2026_11_28.md) passed 19 installed-VSIX scenarios against the same official Protos runtime before the extension version increment. It remains separate evidence. No repeat of real editor Run/Debug/LSP/formatting scenarios in this newly rebuilt devcontainer, full Protos suite, all-example sweep, benchmark measurement or independent Marketplace byte comparison is claimed.

## Outcome

The selected companion-product update is published and the requested container, CLI, example and installed-extension identity checks passed. No change to normative language semantics, formal issue lifecycle or release identities is needed. Historical DIST014 evidence is preserved without rewriting its old version coordinates.
