# GITHUB036 — Project migration to the protoslang organization

Date: 2026-12-23. Closure record.

Owning work: [GITHUB036 #1602](https://github.com/protoslang/protos/issues/1602).
Follows [GITHUB035 #1577](https://github.com/protoslang/protos/issues/1577),
which closed with the Project views unverified.

## Migration

GitHub cannot transfer a Project between owners. The `Protos Development`
Project was copied and its items were loaded again.

| | Project | ID |
| --- | --- | --- |
| Source | [guillermomolina #1](https://github.com/users/guillermomolina/projects/1) | `PVT_kwHOAP1wbs4Bi6h0` |
| Target | [protoslang #1](https://github.com/orgs/protoslang/projects/1) | `PVT_kwDOFi9rOc4Bw2aj` |

- `gh project copy` carried over the fields, options, views and workflows, but
  not the items, README or description.
- The view filters, README and description were updated from
  `guillermomolina/protos` to `protoslang/protos`.
- All 1,059 source items were loaded: 1,027 closed and 32 open Issues, with
  their 1,511 single-select values.
- The target Project is public, like the source.

Comparing exports of both Projects after the load showed no difference in
Status, Priority, Area, Roadmap or views, apart from the renamed filters. The
only missing item was #1602, created after the source was exported.

## Product publications

| PR | Change | Substantive head | Finalization | Integrated revision |
| --- | --- | --- | --- | --- |
| [#1603](https://github.com/protoslang/protos/pull/1603) | Sync workflow, script and links target the organization Project | `1d7d84ee2b21` | `5bc863dc9dc2` (0.4.321) | `f733105caf73c3a7881afc6b6aad8cfbc97e19d0` |
| [#1608](https://github.com/protoslang/protos/pull/1608) | Skip closed Issues that are already `Done` | `e73c07676a8b` | `f35974d8a637` (0.4.325) | `8b8d889d531e4392ef49c16bd73b538231331e93` |

| PR | `protos-pr-validation` | `protos-pr-exhaustive` |
| --- | --- | --- |
| #1603 | [51258928187](https://github.com/protoslang/protos/actions/runs/51258928187) PASS | [51262926820](https://github.com/protoslang/protos/actions/runs/51262926820) PASS |
| #1608 | [51276497330](https://github.com/protoslang/protos/actions/runs/51276497330) PASS | [51279349385](https://github.com/protoslang/protos/actions/runs/51279349385) PASS |

## Synchronization against the organization Project

The existing `PROTOS_PROJECT_TOKEN` can write to the organization Project:
after #1603, run
[51263471441](https://github.com/protoslang/protos/actions/runs/51263471441)
added #1604 to it. The secret was not replaced.

The first two full reconciliations did not complete:

1. [51263473938](https://github.com/protoslang/protos/actions/runs/51263473938)
   stopped at Issue intake, before the Project step, on older identifier
   collisions.
2. [51267281018](https://github.com/protoslang/protos/actions/runs/51267281018)
   passed intake and was cancelled at the 10-minute job limit. It was
   rewriting `Done` on more than 1,000 closed items. #1608 fixes this.

## Issue repairs

A read-only simulation of the intake found every remaining obstacle. The owner
approved these repairs, and the simulation then reported none:

| Issue | Repair |
| --- | --- |
| [#692](https://github.com/protoslang/protos/issues/692) | `TOOL009` duplicated #600; now `TOOL009-H`, child of #600 |
| [#690](https://github.com/protoslang/protos/issues/690) | `PLAT026` duplicated #375; now `PLAT026-A`, child of #375 |
| [#930](https://github.com/protoslang/protos/issues/930) | `PLAT066-C` had no parent; now a child of #924 |
| [#1563](https://github.com/protoslang/protos/issues/1563) | `status:in-progress` without a priority; now `priority:p2` |

Older records may still cite #690 and #692 by their previous titles.

## Final state

- Full reconciliation
  [51281557027](https://github.com/protoslang/protos/actions/runs/51281557027)
  passed at `8b8d889d531e4392ef49c16bd73b538231331e93` in about four minutes.
  It processed 33 open Issues, added #1602 and needed no closed-item writes.
- The final comparison found every source item in the organization Project,
  every closed item in `Done`, and every open Issue matching its status label.
  The only differences are updates made after the cutover: #1604 and #1606
  were added, and #1563 changed status and priority.
- The personal Project is closed, not deleted.

## Work queue view

The synchronization script looks for a view named `Work queue`, but the view was
named `Work Queue`, so the script could not verify its filter. This predated the
migration. After closure the owner renamed the view, and full reconciliation
[51284669538](https://github.com/protoslang/protos/actions/runs/51284669538)
passed and reported `PROJECT_VIEW_FILTER: Work queue -> canonical`.
