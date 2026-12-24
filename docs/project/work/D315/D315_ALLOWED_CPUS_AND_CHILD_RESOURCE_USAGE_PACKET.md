# D315 — Allowed CPUs and child resource usage: decision packet

Durable non-normative decision packet for [D315 #1676](https://github.com/protoslang/protos/issues/1676), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate A on 2026-12-24**; see the [ratification record](../../decisions/language/D315_A_NO_CPU_OR_CHILD_USAGE_API_RATIFIED_2026_12_24.md) for the exact contract. The packet was presented in the active interaction in Spanish; this is its English record.

Source revisions: `protos` [`0eec12f03`](https://github.com/protoslang/protos/commit/0eec12f0355c042f9e41501452efc30e04ae91d7) and `protos-benchmarks` [`4bfff9bc`](https://github.com/protoslang/protos-benchmarks/commit/4bfff9bc3ca52b4d323e458f088dd615c776eeac). The command probes ran from Python and a shell on one Linux host. No build, test or Protos program was run.

## 1. Decision

Does Protos need to let a program read the CPUs it may run on and the CPU time used by a finished child, or do external commands meet the need?

| Consumer | Value needed | Use |
|---|---|---|
| [`measure_protos.py`](https://github.com/protoslang/protos-benchmarks/blob/4bfff9bc3ca52b4d323e458f088dd615c776eeac/harness/measure_protos.py#L440) | **Set** of allowed CPUs | Choose two different physical cores and pin to them with `taskset` |
| [`measure_protos.py`](https://github.com/protoslang/protos-benchmarks/blob/4bfff9bc3ca52b4d323e458f088dd615c776eeac/harness/measure_protos.py#L485) | User plus system CPU of its children | Subtract it from `/proc/stat`; the limit is 0.75 foreign CPUs |
| [`validate_native.py`](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/dist/validate_native.py#L2533) | **Count** of allowed CPUs | Value of `--jobs` |

- No consumer of peak memory was found.
- The other affected scripts inherit the need through imports. [AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) overstates one: `bytecode_size_runtime.py`, its only case with this gap as sole blocker, imports only `peer_classpath` from `measure_protos`.
- The harness also reads `/proc/stat` and the CPU topology in `/sys`, and pins with `taskset`. No candidate API removes those Linux dependencies.

## 2. Constraints

- **EXTERNAL_PROCESS §§1–2:** launching needs the `execution` grant; children expose no PID. **§5:** `ExitStatus` has exactly three selectors. **§7:** `terminate()` acts on the direct child only.
- **PROCESS_IO, D307-C:** the default grant set is closed.
- **Issue boundaries:** no placement semantics for Tasks, Actors or parallel work; no ambient host inspection; no invented values.

## 3. Evidence: external commands

| Value | Command | Result |
|---|---|---|
| Allowed set | `grep '^Cpus_allowed_list:' /proc/self/status` | Exact: the child inherits the mask |
| Allowed count | Count that set | Exact |
| CPU of reaped children | `cat /proc/<pid>/stat`, fields `cutime` and `cstime`, before and after | Same scope as `RUSAGE_CHILDREN` |

The Protos PID is the `PPid` that a direct child sees in `/proc/self/status`.

- **Precision:** 10 ms, the same as `/proc/stat`. For three children, `getrusage` gave 5.7002 / 1.6178 s and `/proc` gave 5.70 / 1.62 s.
- **Effect on the contract:** in 170 retained measurements of 3.1 to 145 s, an error of up to 0.06 s changes no `IDLE`/`BUSY` result.
- **Cost:** about 2 ms per reading (two commands), measured from Python.
- **Availability:** Linux only, like the current harness. The [Protos benchmark image](https://github.com/protoslang/protos-benchmarks/blob/4bfff9bc3ca52b4d323e458f088dd615c776eeac/harness/Containerfile.protos) installs `time` and checks for `taskset`.

Two commands to avoid:

- **GNU `time` as a wrapper.** When the wrapper was terminated, the measured program was orphaned and kept running. `taskset` does not have this problem, because it replaces itself with the program.
  [D313-C](../../decisions/language/D313_C_OWNED_PROCESS_GROUP_RATIFIED_2026_12_24.md), ratified the same day and still to be implemented, adds `endGroup()`, which would end both. `terminate()` still reaches only the wrapper, so the advice stands.
- **`nproc` for the exact set.** It gives only a count, obeys `OMP_NUM_THREADS`, and [since coreutils 9.8](https://github.com/coreutils/coreutils/blob/master/NEWS) applies cgroup v2 quotas.

## 4. Prior art

| System | Available CPUs | Usage of a finished child |
|---|---|---|
| [Python](https://github.com/python/cpython/blob/main/Doc/library/os.rst) | Set and count | `wait4`, `RUSAGE_CHILDREN` |
| [Go](https://github.com/golang/go/blob/master/src/os/exec.go) | Count; [affinity and quota](https://go.dev/blog/container-aware-gomaxprocs) | `ProcessState.UserTime` and `SystemTime`, including its children |
| [Rust](https://github.com/rust-lang/rust/blob/master/library/std/src/thread/functions.rs) | Estimate; affinity and quota | Not in `std::process` |
| [Node.js](https://github.com/nodejs/node/blob/main/doc/api/os.md) | Estimate | Not documented in `child_process` |
| [Java](https://github.com/openjdk/jdk/blob/master/src/java.base/share/classes/java/lang/ProcessHandle.java) | Count; quota handling not reviewed | `totalCpuDuration`, optional |
| [Linux](https://github.com/mkerrisk/man-pages/blob/master/man2/getrusage.2) | Affinity | Includes descendants only if they were waited for |
| [Windows](https://github.com/MicrosoftDocs/sdk-api/blob/docs/sdk-api-src/content/processthreadsapi/nf-processthreadsapi-getprocesstimes.md) | Mask per processor group | `GetProcessTimes` covers one process; a Job covers its group |
| [macOS](https://developer.apple.com/forums/thread/703361) | No real pinning on Apple silicon | Not checked |

"Available CPUs" can mean online, allowed or quota-limited, and "child usage" has a different scope on Windows and POSIX.

## 5. Candidates

- **A.** No change; use external commands.
- **B.** CPU time in `ExitStatus`.
- **C.** A read-only host-information capability.
- **E.** A Standard Library module that wraps the commands.
- **D, eliminated:** setting affinity at launch. `taskset` already does it and no consumer needs more.

Closing with A is also the deferral option: it adds nothing and can be reopened.

| Criterion | A | B | C | E |
|---|---|---|---|---|
| Correctness | 4: exact, to 10 ms | 4: scope varies | 4: three meanings | 3: looks portable |
| Protos alignment | 5: uses what exists | 4: ordinary value | 3: another capability | 3: institutionalizes one case |
| Pay for what you need | 5: nothing | 2: one consumer | 2: two consumers | 3: a module to maintain |
| Grow as you need | 5: B and C can be added | 4: more fields | 3: tends to grow | 4: extensible |
| Future options | 5: open | 3: fixes scope | 3: fixes meaning | 4: replaceable |
| Scalability | 3: mixes concurrent children | 5: per child | 4: local read | 3: as A |
| Simplicity | 4: a recipe | 3: absent values | 3: new grant | 3: another layer |
| Portability | 3: Linux only | 3: uneven | 3: uneven | 2: hidden Linux |
| Runtime cost | 4: about 2 ms | 5: almost none | 5: almost none | 4: as A |
| Failure / operability | 4: visible | 3: absent value | 3: absent value | 3: hidden parsing |
| Reversibility | 5: complete | 2: public API | 2: API and grant | 3: library API |
| Evidence | 4: not tried in Protos | 4: Go, Python | 4: several | 3: little |
| **Total** | **51** | **42** | **39** | **38** |

Confidence is medium for scalability, portability and evidence; high elsewhere. Totals do not decide. B, C and E carry an overengineering flag.

## 6. Incremental design and stress

- **Smallest sufficient solution:** A. No current requirement justifies more.
- **Cost of deferral:** low. B would be additive: `wait4` instead of `waitpid` in the [native provider](https://github.com/protoslang/protos/blob/0eec12f0355c042f9e41501452efc30e04ae91d7/src/main/native/process/protos_posix_process.c), plus `EXTERNAL_PROCESS.md` §§2 and 5. C would affect `PROCESS_IO.md` and need a decision about its grant.
- **What we would regret building now:** a public definition of "available CPUs" or "child usage" that a later consumer contradicts.
- **What would make us regret A:** measuring concurrent children separately, or needing the values outside Linux. The escape path is to reopen B or C with that consumer.
- **Many children, Actors or Processes:** the counter covers every reaped child of the operating-system process. It is sound for sequential measurement only.

## 7. Strongest argument against A

It depends on the format of `/proc` and on a process-wide counter, while B would give one clean value per child. This weighs little today: the harness measures in sequence and already depends on `/proc`.

## 8. Limits

- The commands were not run from a Protos program. The first migration must confirm them.
- The source of GNU `time` could not be downloaded; the statement about it comes from the probe.
- `protos-adoption` is private and was not reviewed.
