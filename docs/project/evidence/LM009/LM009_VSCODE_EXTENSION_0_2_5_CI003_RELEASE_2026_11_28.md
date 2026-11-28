# LM009 — VS Code extension 0.2.5: CI003 contextual match and REL002 release

**Evidence date:** 2026-11-28.
**Classification:** non-normative immutable cross-repository validation and distribution snapshot.
**Owners:** [CI003 #6](https://github.com/guillermomolina/protos-vscode-extension/issues/6) and [REL002 #7](https://github.com/guillermomolina/protos-vscode-extension/issues/7).
**Core context:** [I176 #1173](https://github.com/guillermomolina/protos/issues/1173), [D263-C #1172](https://github.com/guillermomolina/protos/issues/1172) and [DOC029 #1179](https://github.com/guillermomolina/protos/issues/1179). No change to core Protos or normative semantics.

## Exact coordinates

| Coordinate | Evidence |
| --- | --- |
| Extension baseline | `9216e0b06f19497de7c5030f4f36de500a020f64` |
| Implementation commit | [09f08547eaba742f41de8018351acf35f2b160a8](https://github.com/guillermomolina/protos-vscode-extension/commit/09f08547eaba742f41de8018351acf35f2b160a8) |
| Release source and tag | [a3771803c0a8ee0fd9635c7c2888038748abb7ee](https://github.com/guillermomolina/protos-vscode-extension/commit/a3771803c0a8ee0fd9635c7c2888038748abb7ee), `v0.2.5` |
| Extension identity | `guillermomolina.protos@0.2.5` (package and lock) |
| Acceptance editor | VS Code 1.140.0 |
| Runtime | [Protos v0.4.252](https://github.com/guillermomolina/protos/releases/tag/v0.4.252) |
| Runtime source | `328ca5a3ecde93ad61ed688ad6fa2790995a1ea7` |
| Native archive | `protos-0.4.252-native-linux-x86_64.zip` |
| Native archive SHA-256 | `499b8f1f3304db6e38fdf5f14183f1ddd87e05926ff852a755d36cbe2e81919f` |
| Runtime GraalVM | 25.5.5.0.3; Linux x86_64; glibc ABI minimum 2.39; external Java not required |

The lock and README runtime coordinates were updated together. The implementation and version-only commits contain 16 changed paths in total. The thin production client and TextMate grammar are unchanged. The final package and lock version is 0.2.5; the published README's informational `extension ver.` line still reads 0.2.4. This documentation discrepancy is explicitly retained as a limitation of the immutable release, not evidence that the manifest is 0.2.4.

## Maintainer-executed acceptance before version finalization

The complete local authority `make test && git diff --check` passed in the designated devcontainer with the candidate edits at version 0.2.4, before committing and incrementing the extension version. Runtime installation verified the official Native archive and metadata. The reported outcomes:

- 21/21 Node tests; grammar, contract, packaging, version guard, Run, Debug and LSP baseline checks PASS.
- 14/14 released formatter corpus cases; idempotence, reparse, preservation, fail-closed invalid cases and non-mutating file mode PASS.
- 15 prior CI002/D237 scenarios retained, plus four CI003 scenarios: 19/19 installed-VSIX scenarios PASS.
- CI003 LSP: three diagnostic/recovery cases, seven navigation checks, exact subject/capture definitions and references, exact hover content/ranges, UTF-16, action-local definitions and ordinary/grouped versus contextual match resolution.
- CI003 Run: actual locked runtime and fixture identity, Protos assertions for constant/fallback dispatch, structural captures, lazy selected action, eager subject/key order, ordinary caseOf equivalence, grouped actions/calls and nesting, exit code zero. The existing Run harness did not independently capture stdout bytes.
- CI003 Debug: real breakpoint/location/frames/locals, representative scalar value, next/continue and clean termination.
- CI003 Formatting: real Format Document, unsaved buffer, format-on-save and canonical disk content.
- Canonical VSIX reproducibility and timezone parity PASS. The baseline includes one intentionally isolated formatting-protocol scenario; the real feature scenarios use the official runtime.

An initial CI003 LSP hover failure was diagnosed using direct JSON-RPC requests against the exact locked runtime in both the scenario workspace and an isolated project. Definition, references and plaintext hover responses were correct. The acceptance harness was corrected to compare the exact VS Code MarkdownString.appendText representation of plaintext hover; no core or production client change and no timeout relaxation. The focal installed-VSIX scenario and subsequent full local suite passed.

Final transcript markers:

```text
CI003_CONTEXTUAL_MATCH_DIAGNOSTICS=PASS
CI003_CONTEXTUAL_MATCH_NAVIGATION=PASS
CI003_NAVIGATION_CHECKS=7
CI002_FEATURE_ACCEPTANCE=PASS
CI002_D237_ACCEPTANCE=PASS
CI003_MATCH_ACCEPTANCE=PASS
PROTOS_VSCODE_ACCEPTANCE_TEST=PASS
```

The pre-bump tested VSIX SHA-256 is `7e30e70c52dfcb0d5e961efaf6c64a915ba0272e59be5793edbdd604a3796dfa`. This was a candidate working-tree artifact with canonical timestamp from the previous HEAD, **not** the final 0.2.5 VSIX.

## Final public release identity

The maintainer selected local canonical packaging from the final commit instead of rebuilding through CI, and reported uploading the local 0.2.5 VSIX to Marketplace. The maintainer then reported `sha256sum -c protos-vscode.vsix.sha256` success and published the same local files to GitHub. GitHub API inspection independently verified:

- [Canonical GitHub Release v0.2.5](https://github.com/guillermomolina/protos-vscode-extension/releases/tag/v0.2.5), published 2026-11-28T18:04:41Z, non-draft.
- Tag resolves directly to `a3771803c0a8ee0fd9635c7c2888038748abb7ee`.
- [VSIX](https://github.com/guillermomolina/protos-vscode-extension/releases/download/v0.2.5/protos-vscode.vsix): asset 805495177, 1,366,990 bytes, SHA-256 `3eb030b037ff2bf7c2bf6a9c22220e311741a665e084cb75ff3833f36add4108`, identical to the maintainer's reported final local checksum.
- [Checksum sidecar](https://github.com/guillermomolina/protos-vscode-extension/releases/download/v0.2.5/protos-vscode.vsix.sha256): asset 805495176, 85 bytes, GitHub asset SHA-256 `0957075169be07da94e9c45e0c29e516f4f21283b5430419ed47065eee8675a3` (digest of the checksum file, not the VSIX).

Marketplace publication is maintainer-reported; independent registry byte parity is not established. The exact final release is not the pre-bump tested artifact. No post-bump full acceptance or CI-produced release artifact is claimed. The maintainer explicitly chose local generation; this record preserves that deviation from the CI sequence described in the [LM009-I4 distribution policy](https://github.com/guillermomolina/protos-project-docs/blob/76ee0603d09110430908dc5d229bf8dab836fc52/docs/project/work/LM009/LM009_I4_RELEASE_DISTRIBUTION_POLICY.md) without changing or ratifying a new general policy. The canonical GitHub tag, release and attached local artifact are verified. No claim is made that the final VSIX bytes were independently rebuilt or tested.

## Non-effects and follow-up

The extension remains an external-runtime client; no Java, core language, parser, formatter, TextMate or production extension client changes were needed. No Protos release was created. Historical records and prior runtime pins are not rewritten. Downstream devcontainer may now consume the published extension 0.2.5 and official Protos v0.4.252. The README version line should be reconciled in the next legitimate extension update, without replacing the existing v0.2.5 artifact or reusing its version for different release inputs.
