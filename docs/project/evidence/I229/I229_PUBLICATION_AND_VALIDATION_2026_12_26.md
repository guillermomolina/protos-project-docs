# I229 — Java package root and Maven groupId renamed: publication and closure

Historical, non-normative implementation evidence for [I229 #1775](https://github.com/protoslang/protos/issues/1775). All times are 2026-12-26 UTC.

## Publication

| PR | Merged | Integrated revision | Version |
|---|---|---|---|
| [#1798](https://github.com/protoslang/protos/pull/1798) | 17:09:17 | [`9acd9099cecca5a637896c7c164912a7b8c7ee2e`](https://github.com/protoslang/protos/commit/9acd9099cecca5a637896c7c164912a7b8c7ee2e) | 0.5.3-SNAPSHOT |

It was integrated after I190 opened the 0.5.0 series and before any public 0.5 release, as the owner decided.

## Result

| | Before | Now |
|---|---|---|
| Java package root | `com.guillermomolina.protos` | `com.protoslang.protos` |
| Maven groupId | `com.guillermomolina` | `com.protoslang` |

- There are no aliases for the old names. Java applications that import Protos classes must update their imports and compile again.
- Foreign providers must also rename their service file to `META-INF/services/com.protoslang.protos.spi.foreign.ProtosForeignProviderPlugin`.
- The migration steps are in the [custom provider guide](https://github.com/protoslang/protos/blob/9acd9099cecca5a637896c7c164912a7b8c7ee2e/docs/guide/interop/custom-provider.md) and the [Java embedding guide](https://github.com/protoslang/protos/blob/9acd9099cecca5a637896c7c164912a7b8c7ee2e/docs/guide/embedding/java.md).
- Protos programs, tutorials and examples do not use these names and needed no change. `spec/` is unchanged.

## Mechanical check

1,436 files moved. Before the migration notes were added, a script compared every tracked file with its original: 1,492 had changed, only in the name, with the same line counts and file modes.

Git follows 1,434 of the moves as renames. The other two are provider service files whose only line is a class name, so their whole content changed.

On the integrated revision, no path contains the old name. In text, it remains only in:

- the changelogs and the two migration notes;
- the maintainer's GitHub login in automation, tests and governance files; and
- old `guillermomolina/protos` repository and image references, including the URLs the installer uses to recognize older releases.

Links to earlier revisions in this repository keep the old paths, which are correct for those revisions.

## Validation

- FULL validation of head `dc8b9ca8ea2ad6fc2b8d093021efad228a4671ae`: [51978238545](https://github.com/protoslang/protos/actions/runs/51978238545), 34 of 34 jobs successful.
- Acceptance of finalized head `c26ab689c606785765041faefbea0579990d0ae1`: [51980226935](https://github.com/protoslang/protos/actions/runs/51980226935), success.
- The integrated tree is identical to the accepted tree: `398e76790a88d74c6e16e24f30dea5be89a7f9e3`.

Local runs by the owner, on the change based on `60fcc47c2713dfa457c0e6bc68cb5852a1a37230`, before `main` was merged into the branch:

| Command | Result |
|---|---|
| Nine affected Python test files | passed |
| `make check-all`, after `make clean` | passed, including 1,633 Protos tests |
| `make test-protos-foreign` | passed; test providers built and loaded under the new service name |
| `make test-java` | 0 failures: 8,190 parallel (14 skipped), 51 serial, 1,656 in the confirmation rerun (2 skipped) |
| `make test-native` | passed, including 32 cases of the integrated `ffi:` provider and 38 Native TLS tests |

## Limits

- The issue asked that the JVM and Native distributions load an external provider. Native executables refuse external provider JARs by design. There, the check covered the integrated `ffi:` provider and that refusal.
- The advisory slow-test guard reports `FAIL` locally, as it did for I190. It does not fail the run.
