# BUG073 — `print` in direct SOURCE services: publication and closure

Historical, non-normative implementation evidence for [BUG073 #1771](https://github.com/protoslang/protos/issues/1771).

## Publication

- [PR #1776](https://github.com/protoslang/protos/pull/1776): merged 2026-12-26 05:51:26 UTC.
- Baseline: [`96350d44403d9f85c53fb77cb7f4a2470bee68ec`](https://github.com/protoslang/protos/commit/96350d44403d9f85c53fb77cb7f4a2470bee68ec).
- Substantive commit and validated head: [`27f1ad4aad2b5f792184509abb3d36d4754b0199`](https://github.com/protoslang/protos/commit/27f1ad4aad2b5f792184509abb3d36d4754b0199).
- Finalized head: [`559af209f1beafdbc5196e9165f68058fe21d1de`](https://github.com/protoslang/protos/commit/559af209f1beafdbc5196e9165f68058fe21d1de).
- Integrated revision: [`3c4bbec1bbe5fd2480ab55bde4b653e8173190f9`](https://github.com/protoslang/protos/commit/3c4bbec1bbe5fd2480ab55bde4b653e8173190f9), 0.4.388-SNAPSHOT. Its tree, `874ef1e1177fbaa1e7586587be0ccc73b8033014`, is identical to the finalized head's tree.

## Reproduction

Before the change, the maintainer ran the program from the Issue with existing 0.4.383-SNAPSHOT builds. The JVM and the Native executable gave the same result: status 1 and `Error: RootActor service bootstrap 'service' did not reach READY`.

## Cause and repair

The launcher's bootstrap hook installed `print` in the initial activation of the Process. A service does not run in that activation: its module is loaded in a new context that received only the RootActor bootstrap slots.

- The local slots that the hook adds are now provided to the RootActor's initial module together with those bootstrap slots.
- No normative text or public signature changed. `spec/runtime/ABSTRACT_RUNTIME.md` already placed `print` in the initial CLI entry context. The CLI guide now names services explicitly.
- Truffle precedent: GraalJS installs `print` in the global scope the program runs in (`JSRealm.addPrintGlobals`), and GraalPy sets host-provided attributes on `__main__` (`PythonContext`).

## Validation

- Focal Java tests, run by the maintainer: 111 run, 0 failures.
- `make check-all`, run by the maintainer: PASS, including 1,633 Protos tests.
- `make build-native` and `scripts/native-test.sh`, run by the maintainer: PASS, including the new `SERVICE_PRINT` case.
- [FULL CI 51903722427](https://github.com/protoslang/protos/actions/runs/51903722427), attempt 1, on the validated head: success, 34 of 34 jobs.
- [Exhaustive acceptance 51905331963](https://github.com/protoslang/protos/actions/runs/51905331963), attempt 1, on the finalized head: success.

## Acceptance criteria

| Criterion | Result |
|---|---|
| Reproduction confirmed or refuted on JVM and Native before any change | Met: confirmed on both |
| `print` works in the initial module, including from its behavior after READY | Met on JVM and Native |
| Imported SOURCEs, MODULE initializers and other Actors still do not receive it | Met: new tests cover an imported SOURCE and a spawned Actor; MODULE initializers follow from the unchanged code path |
| A regression test covers it, and the CLI guide matches the result | Met |
| Production Java follows verified Truffle precedent | Met |
| Focal tests and `make check-all` pass | Met |

## Limits

- From reading the code, a service that defines its own top-level `print` slot now conflicts with the launcher's, as in a directly executed file. This case was not tested. No such service was found in `protos/` or `docs/` of the product repository.
- No new test covers a MODULE service started with `protos run --service`.
