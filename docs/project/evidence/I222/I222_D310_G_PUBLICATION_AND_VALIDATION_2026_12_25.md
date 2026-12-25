# I222 / D310-G — Host path locator: publication and validation

Historical, non-normative evidence for [I222 #1693](https://github.com/protoslang/protos/issues/1693), which implements [D310-G](../../decisions/language/D310_G_HOST_PATH_LOCATOR_RATIFIED_2026_12_24.md).

## Publication

- [PR #1729](https://github.com/protoslang/protos/pull/1729): merged 2026-12-25 14:25:27 UTC.
- Substantive head: [`c296daa82e530bf7fa6ba9e27ca67f53ec94f324`](https://github.com/protoslang/protos/commit/c296daa82e530bf7fa6ba9e27ca67f53ec94f324), on `main` at `4b5610b048a61b7e9075b9a42866d5ef7962e9cb`.
- Finalized head: [`b56a5384850c21c556c9525d371693ebe03de019`](https://github.com/protoslang/protos/commit/b56a5384850c21c556c9525d371693ebe03de019).
- Integrated revision: [`bff0bc9a165eb41620c27578376b0a7d8ce2dbf4`](https://github.com/protoslang/protos/commit/bff0bc9a165eb41620c27578376b0a7d8ce2dbf4), 0.4.375-SNAPSHOT, specification revision 0.1.543.
- The finalized and integrated revisions have the same tree, `7c9edfa07db27db25cca62f17bc6d6289abe3736`.

## Change

`hostPaths.locate(text, followLink: false)` turns host path text into a portable writable Filesystem over the real containing directory and a Path in it.

- **Specification:** new `FILESYSTEM.md` §20.6, with changes in §§20, 20.1 and 20.2, `PROCESS_IO.md`, `MODULES.md`, `ACTORS.md` and `PARALLEL_EXECUTION.md`. It includes the two owner clarifications on trailing separators and empty text.
- **Runtime:** the operation is written in Protos (`protos/lib/core/filesystem/HostPaths.protos`). A private Java bridge authenticates the capability and asks the host to resolve the text. Located directories share one custody per Process.
- **Launcher:** `hostPaths` is the eighth default grant, and `--allow-host-paths` selects it alone.
- **Documentation:** command help, the CLI, Filesystem and I/O library guides, the example `protos/examples/filesystem/host-paths.protos` and both changelogs.

The review left open in section 10 of the [decision packet](../../work/D310/D310_HOST_PATH_ACCESS_PACKET.md) is finished. `FILESYSTEM.md` §§18.4 and 18.5 need no change, because `locate` opens no File. `IO_CORE.md` needs none either.

## Validation

All local runs were made by the maintainer on Linux.

- **Focal Java classes:** 243 tests run, 1 failure, 1 skipped. The failure was an outdated help-text assertion. After the correction, the four help-related classes passed: 101 tests, 0 failures.
- **`make check-all`:** PASS, including 1629 Protos tests. A first run stopped at the limit of 30 files per directory; one new class was moved to its own directory.
- **`make test-native`:** PASS, including two `hostPaths` cases.
- **CI failures:** four FULL runs on earlier heads failed on the same test, `ProtosTestToolProjectArchitectureTest`, for example [51792814287](https://github.com/protoslang/protos/actions/runs/51792814287). It compared a literal constructor call that had gained a parameter. The assertion was updated; the read-only provisioning that it protects did not change.
- [FULL CI 51797255916](https://github.com/protoslang/protos/actions/runs/51797255916), attempt 1: success, 34 of 34 jobs, on the substantive head.
- [Exhaustive acceptance 51799267031](https://github.com/protoslang/protos/actions/runs/51799267031), attempt 1: success.

The local runs preceded the final base and the last test correction. FULL CI validated both.

## Acceptance criteria

| Criterion | JVM | Native |
|---|---|---|
| Absolute and relative paths, with `..` and links in the parent | Tested, including `..` after a link | Tested with `..` in an absolute path |
| A root, `..`, `.` or a trailing separator gives that directory and an empty Path | Tested | Tested with `/` |
| A final link is followed only with `followLink: true`; a missing target fails | Tested | Not run separately |
| An absent final entry can be located and then created | Tested | Location only |
| A missing parent fails with `IOError`, and nothing is created | Tested | Not run separately |
| Invalid arguments and unrepresentable text fail with `InvalidIOArgument` | Tested | Not run separately |
| `copyTree` works between two located directories | Tested | Not run separately |
| Default grant, `--restricted` and explicit selection | Tested | Explicit selection only |
| Services receive it only with the option | Tested | Not run separately |
| Bundled Tools reject the option | Tested | Not run separately |
| Actors and isolated parallel work cannot receive it | Tested | Not run separately |
| Embedding does not receive it | No dedicated test | No dedicated test |
| Closing the custody revokes located Filesystems and their open Files | Unit test of the custody; no test through a whole Process | Not run separately |

JVM and Native use the same Protos and Java code for this capability.

## Not verified

**Windows and macOS were not tested, and no support is claimed there.** The Windows forms that D310-G accepts and rejects are implemented but have never run on that system.

## Accepted cost

A program run without capability options that creates a top-level slot named `hostPaths` now fails, because the slot already exists. D310-G accepts this cost.
