# I203 — Observable values: implementation and publication evidence

Date: 2026-12-09. Historical, non-normative evidence.

## Publication identity

- Product work: [I203 #1435](https://github.com/guillermomolina/protos/issues/1435).
- Design: [D288 #1396](https://github.com/guillermomolina/protos/issues/1396), [C1 owner selection](https://github.com/guillermomolina/protos-project-docs/blob/e7665bb98286eb8352a9d92ca52512278ebc8a1b/docs/project/decisions/language/D288_C1_EXPLICIT_OBSERVABLES_SELECTED_2026_12_09.md).
- [PR #1450](https://github.com/guillermomolina/protos/pull/1450), merged into main on 2026-12-09 at 15:23:26 UTC.
- Exact published product revision: [dbdb0c39d520a867c7404cdffee909933b34ccef](https://github.com/guillermomolina/protos/commit/dbdb0c39d520a867c7404cdffee909933b34ccef).
- Accepted PR head: `b1b75517834c3b31837460c4e9a389d122c88b62`.
- Changed-path inventory: 32 files, no Java source, Core or Prelude changes; no Maven version bump or consolidated changelog edit.

## Published behavior

The optional `std:observable` module exports exactly Observable and Computed.
Observable retains the exact value, detects changes by semantic identity,
commits before synchronous ordered notification, and provides independent
subscription handles with explicit idempotent removal. Each active emission
has a source-local guard, including during callback suspension. Ordinary
Error, non-local return and cancellation propagate without rollback.

Computed captures an ordered explicit list of distinct admitted source
states, calculates on demand without caching, and supports grouped source
invalidation without eager calculation or guaranteed delivery. Source
admission uses ordinary overridable reflection; evaluation reads retained
library state, not the public source's value method. Callback invocation
uses ordinary flexible Closure argument binding. Array storage is fixed
length. Grouped registration cleanup owns the complete fixed Array of
source states before association insertion.

The implementation uses only ordinary Protos objects, Closures, Arrays,
IdentityMap and existing ensure semantics. No hidden scheduler, dynamic
dependency graph, implicit cross-Actor propagation or automatic UI binding.

Normative authority is the [published specification](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/spec/semantics/OBSERVABLES.md), not this record.
See the [implementation](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/protos/lib/observable/internal/Observables.protos),
[guide](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/docs/guide/library/observable.md),
[tutorials](https://github.com/guillermomolina/protos/tree/dbdb0c39d520a867c7404cdffee909933b34ccef/protos/tutorials/21-observables),
[examples](https://github.com/guillermomolina/protos/tree/dbdb0c39d520a867c7404cdffee909933b34ccef/protos/examples/observable),
and [pending implementation changelog](https://github.com/guillermomolina/protos/blob/dbdb0c39d520a867c7404cdffee909933b34ccef/changelog/pending/I203.md).

## Validation

Human-executed local evidence supplied in the active interaction:

| Check | Result |
| --- | --- |
| Package build | PASS |
| Validation-impact tests | 51/51 |
| Repository corpus plans | 10/10 |
| Observable conformance | 84/84 |
| Actor transfer focal | 3/3 |
| Tutorials | 4/4 |
| Examples | 3/3 |
| make check-all | PASS |
| Core smoke | 1617/1617 |
| git diff --check HEAD | PASS |

The tutorial directory was moved from 20-observables to 21-observables before
publication; the maintainer confirmed there were no stale 20-observables
references. Local evidence is maintainer-reported, not an independent rerun.

Remote evidence was independently read from GitHub Actions:
[CI run 48332699988](https://github.com/guillermomolina/protos/actions/runs/48332699988)
for the exact accepted PR head, completed successfully. All 20 returned jobs
succeeded, including compilerability, native-image, four parallel Java
shards, serial Java, core and library plans and shards, foreign tests, and
the mandatory [protos-pr-exhaustive job](https://github.com/guillermomolina/protos/actions/runs/48332699988/job/148415574758).
No new local or remote execution was launched during this evidence review.

## Decision and coordination reconciliation

The exact C1 proposal was explicitly selected on 2026-12-09. The published
implementation makes shallow exterior freezing explicit: set, subscribe and
unsubscribe continue to mutate contained state records, including cleanup
after a callback freezes an exterior object. This is consistent with the
ordinary shallow-freeze principle in OBJECT_MODEL and PARALLEL_EXECUTION.
It does not redefine Core freezing. The maintainer subsequently requested
continuation and reported the merged PR; these facts are recorded as such,
not as invented explicit approval of a residual semantic choice.

The earlier D288 selection record explicitly left the whole-document review
incomplete. The implementation and normative product text were integrated
before that separate final ratification record was published. This is a
coordination sequencing deviation; successful merge/CI is not by itself
formal design ratification. D288 remains open for its final review and
explicit confirmation of the residual choice. No new issue or separate
normative implementation is allocated here.

A bounded read of the published implementation and specification also found
an editorial representation discrepancy: the specification's section 2 and
implementation opening comment say every instance owns one local state slot,
whereas Computed initializes three own slots. The grouped-registration text
describes recording each source before insertion; the actual code records
the full source-state Array before any insertion. These do not negate the
verified executable tests, but should be reconciled in the existing design
review rather than falsely claiming exhaustive normative consistency.

I203 was automatically closed as completed by PR #1450, while its label
still said blocked. This record supplies publication and validation evidence
for that integrated work; it does not assert that the pre-implementation
design gate was satisfied retroactively. No separate decision ratification
or product edit is performed by this record.
