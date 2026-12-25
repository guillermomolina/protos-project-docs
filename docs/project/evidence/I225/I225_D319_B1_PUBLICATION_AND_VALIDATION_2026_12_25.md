# I225 / D319-B1 — Imports of a linked entry: publication and validation

Historical, non-normative evidence for [I225 #1701](https://github.com/protoslang/protos/issues/1701), which implements [D319-B1](../../decisions/tooling/D319_B1_LINKED_ENTRY_IMPORT_ROOT_RATIFIED_2026_12_24.md).

## Publication

- [PR #1731](https://github.com/protoslang/protos/pull/1731): merged 2026-12-25 12:36:08 UTC.
- Substantive head: [`b6ed8e8b40b4cc31151ebc9eb1d8695885a362f5`](https://github.com/protoslang/protos/commit/b6ed8e8b40b4cc31151ebc9eb1d8695885a362f5), on `main` at `ec123c74f710971775eeab0556b99ea58f54c592`.
- Finalized head: [`e176d8669bdbe5ae8cabb38bb4312f2dc44b78a3`](https://github.com/protoslang/protos/commit/e176d8669bdbe5ae8cabb38bb4312f2dc44b78a3).
- Integrated revision: [`fc1449e8dd0685a00e954ee57120248ded196c7f`](https://github.com/protoslang/protos/commit/fc1449e8dd0685a00e954ee57120248ded196c7f), 0.4.372-SNAPSHOT, specification revision 0.1.542.
- The finalized and integrated revisions have the same tree, `9ebb73628cfdf5bb37f1f09b73b168eb75fcd9bb`.

## Change

When the last component of the entry path is a symbolic link, the whole chain is followed once. The source text, the import root and the module identity come from the real file. The entry keeps the path of the link in diagnostics and in the debugger.

- **Specification:** the exact text ratified in D319-B1, in `spec/semantics/MODULES.md`.
- **Implementation:** one method and one constructor in `ProtosDirectFileModuleResolver`, used by direct execution, `debug`, `--service` and the hosted Java session. No new production class.
- **Documentation:** the direct-file section of `docs/guide/06-modules-and-imports.md`, and the changelogs.

## Validation

- Focal Java classes: 38 tests run, 0 failures, 0 skipped.
- `make check-all`: PASS, including 1629 Protos tests. A first run stopped at the limit of 30 files per directory; the new test class was moved to `cli/selection/` and the full target was repeated.
- [FULL CI 51780238991](https://github.com/protoslang/protos/actions/runs/51780238991), attempt 1: success, 33 of 33 jobs.
- [Exhaustive acceptance 51785312445](https://github.com/protoslang/protos/actions/runs/51785312445), attempt 1: success.
- Native: a separate script against a locally built executable, on Linux. All five cases gave the expected output and exit status.

The local runs were made by the maintainer before the branch was updated to its final base. FULL CI validated the final base.

## Acceptance criteria

| Criterion | JVM | Native |
|---|---|---|
| A linked entry finds files next to its real file, through a chain of relative links | Tested | Tested |
| Importing the real file returns the initial instance, also with the link in the same directory | Tested | Not run separately |
| An entry below a linked directory behaves as before | Tested | Not run separately |
| Diagnostics and the debugger show the link for the entry; the debugger shows the real path for its imports | Tested | Not run separately |
| A broken or circular link is a read error before execution | Tested | Tested |
| An entry without a real location runs, and its relative imports fail | Tested with a deleted open file | Tested with `protos <(...)` |
| Links in imports and paths outside the root are rejected | Tested | Not run separately |
| The default Filesystem stays on the invocation directory | No dedicated test | Tested |
| `--service` agrees with direct execution | Tested | Tested |
| `debug` agrees with direct execution | Tested through DAP | Not run with a linked entry |
| A Java session agrees with direct execution | Tested | Not applicable |

JVM and Native use the same Java code for this rule.

## Accepted cost

A program that relied on files next to the link no longer finds them. If the real directory has a file with the same name, that file is loaded without a warning. D319-B1 accepts this cost.
