# Protos inclusion in the Truffle language implementations list

Recorded: 2026-12-15

Owning coordination item: [Protos issue #15](https://github.com/guillermomolina/protos/issues/15), an ordinary community/adoption issue without a formal work identifier.

## Verified upstream evidence

- [Original contribution, oracle/graal#14429](https://github.com/oracle/graal/pull/14429), opened 2026-09-11, proposed one documentation line under Experiments in `truffle/docs/Languages.md`.
- [OCA confirmation](https://github.com/oracle/graal/pull/14429#issuecomment-7385889573), 2026-12-03.
- [Integration PR oracle/graal#15356 (GR-82841)](https://github.com/oracle/graal/pull/15356), merged into `master` on 2026-12-12 at 00:48:32 UTC. Merge commit: [`5ff639592bdf1b3694361bf1a5adfd3e7f526212`](https://github.com/oracle/graal/commit/5ff639592bdf1b3694361bf1a5adfd3e7f526212). The patch changes one file and adds one line.
- [Maintainer closure comment](https://github.com/oracle/graal/pull/14429#issuecomment-7708008079), 2026-12-14: the original PR was closed because the contribution had been merged through #15356, not rejected.
- [Revision-pinned language list](https://github.com/oracle/graal/blob/5ff639592bdf1b3694361bf1a5adfd3e7f526212/truffle/docs/Languages.md#experiments), verified at the merge commit and again on upstream master. Blob SHA: `296b74210e8d606b19b5018b6dda54d7a74f541e`.

The exact accepted entry is:

```markdown
* [Protos](https://github.com/guillermomolina/protos), an experimental prototype-based object-oriented programming language implemented with Truffle.
```

## Closure interpretation

All six acceptance criteria in issue #15 are satisfied by the issue history, original contribution, OCA confirmation and merged upstream documentation. The contribution is documentation-only; no Protos product/specification change, version bump, build or runtime test is required. No Protos revision is implicated in the closure.

The upstream source contains the entry; publication in a versioned GraalVM website is a separate process. Retrieved snapshots of the JDK 21 and latest documentation pages did not contain the new entry; these snapshots predate the merge, so current website deployment is not independently established. Inclusion does not imply distribution bundling, certification or production readiness.

Issue #15 is a top-level community/adoption item, intentionally excluded from the main Work queue by the Community placement policy. No retrospective formal identifier or family label is allocated.

Outcome: completed, with no outstanding technical action in Protos.
