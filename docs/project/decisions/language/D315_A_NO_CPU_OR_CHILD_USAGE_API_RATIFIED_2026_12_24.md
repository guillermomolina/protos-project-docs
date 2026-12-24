# D315-A — No API for allowed CPUs or child resource usage

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The decision changes no normative text and needs no implementation.

- Owning decision: [D315 #1676](https://github.com/protoslang/protos/issues/1676).
- Comparison and evidence: [decision packet](../../work/D315/D315_ALLOWED_CPUS_AND_CHILD_RESOURCE_USAGE_PACKET.md), candidate A.
- Product baseline of the decision: [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7).

## Approval

The candidates, the scores and the exact contract below were presented to the project owner in the active interaction of 2026-12-24. The owner answered "Apruebo D315-A". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

1. Protos adds no API for allowed CPUs, resource usage or affinity. `spec/` does not change.
2. Linux automation uses external commands through the existing `execution` capability:
   - allowed CPUs: `Cpus_allowed_list` in `/proc/self/status`, read by a direct child;
   - CPU time of reaped children: the change in `cutime` and `cstime` in `/proc/<pid>/stat` of the Protos process;
   - pinning: `taskset`.

   The measured program is not wrapped in GNU `time`.
3. If a value is missing, it is reported as unavailable. It is never invented.
4. The decision is reopened when a real consumer measures concurrent children separately or needs another operating system.

**Accepted cost:** the values are available on Linux only, to 10 ms, and the CPU time covers all reaped children of the process.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D229-B1: `ExitStatus` selectors, no PID exposed by a child | Preserved. Nothing is added. |
| D229-B1: launching needs an explicit grant | Preserved. The commands use the same grant. |
| D307-C: closed set of default grants | Unchanged. |
| D315 boundary: no scheduling or placement semantics for Tasks, Actors or parallel work | Preserved. |
| D315 boundary: no ambient host inspection | Preserved. No new access is added. |

## Deferred

- CPU time per child in `ExitStatus` (candidate B) and a host-information capability (candidate C). Both can be added later without changing the current model.
- Running these commands from a Protos program, which belongs to the first harness migration.
