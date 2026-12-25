# PLAT085-A: Regular-file acquisition of the reinforced Linux Filesystem grant (RATIFIED 2026-12-25)

- Issue: [PLAT085 #1373](https://github.com/protoslang/protos/issues/1373).
- Selection: **A. Retain the existing acquisition with no production Java change, and complete its regression tests.**
- Approval: 2026-12-25. The project owner answered "si lo apruebo" in the active interaction to the exact PLAT085-A question. That question named the retained acquisition, the accepted brief open of a FIFO or device already present in the granted directory, this record and the tests.
- Inspected product revision: [`2e0401f4`](https://github.com/protoslang/protos/tree/2e0401f4fe6bcc5eb5f6ea7a8c71249c1036bc17).
- Regression tests: published by [TEST014 #1736](https://github.com/protoslang/protos/issues/1736) in [main `a7b1b0f2`](https://github.com/protoslang/protos/commit/a7b1b0f2d0b3d0b35fd3e1b0b6731e859177251c); see the [evidence record](../../evidence/TEST014/TEST014_PLAT085_A_PUBLICATION_AND_VALIDATION_2026_12_25.md).
- Non-normative platform record. `spec/` is unchanged.

## 1. Decision

The grant selected by `--filesystem-mode=reinforced` keeps acquiring a File in this order:

1. One confined `openat2` with `O_NONBLOCK`, `O_NOCTTY`, `O_NOFOLLOW` and the four `RESOLVE_*` restrictions, on the grant's Landlock-restricted worker.
2. `fstat` of that same descriptor.
3. Publication of a `File` only when the descriptor is a regular file. Otherwise the descriptor is closed and the open fails.

A FIFO, socket or device never becomes a `File`. A FIFO or device already present under the granted root may nevertheless be opened natively for an instant before it is refused. That effect is accepted. The kernel floor does not change.

## 2. Guarantees and residual effect

| Risk | Result, from source inspection |
|---|---|
| Publishing a nonregular `File` | Excluded: the type check precedes publication |
| Substitution between check and use | No window: the acquired descriptor itself is checked |
| Truncating a nonregular resource | `truncateSelected` runs before the type check, but Linux `ftruncate` returns `EINVAL` for it, so no truncation occurs |
| `createNew` over a special entry | `O_EXCL` fails with `EEXIST` |
| Links, mount crossings, leaving the root | Excluded by `RESOLVE_*` and Landlock |
| Blocking the worker on a FIFO | Avoided by `O_NONBLOCK` |
| The guest creating special entries | The backend never calls `mknodat` |

Residual effect: opening a FIFO can release a peer blocked in its own open, which may then observe EOF or `SIGPIPE`. Opening a device runs its driver's open routine; a watchdog, for example, may be armed. The entry must already be in the granted directory or be placed there by another process.

Approved reading of the contract: `FILESYSTEM.md` §18.5 does not treat native handle acquisition as a portable effect by itself, and §20.1 confines resolution to the authorized namespace, which contains the entry. §20.1 does not mention driver effects, so this reading was put to the owner explicitly.

Operators who need to exclude device effects can mount the granted directory with `nodev`. That option does not cover FIFOs.

## 3. Prior art

| System | Behavior |
|---|---|
| GraalPy [`FileIOBuiltins`](https://github.com/oracle/graalpython/blob/5feac27b73ad18a91b1ac63e89a65b36bd73e42d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/io/FileIOBuiltins.java), `FileIOInit` | `openat`, then `fstat` of the descriptor; refuses directories. Same order as A |
| TruffleRuby, `IO.sysopen` | Direct `open`, no type filter |
| GraalWasm [`DirectoryFd.pathOpen`](https://github.com/oracle/graal/blob/62f86dec208fa93a3609e2c992f9dea9747cf1a5/wasm/src/org.graalvm.wasm/src/org/graalvm/wasm/predefined/wasi/fd/DirectoryFd.java) | Refuses directories by path, then opens |
| Espresso, `TruffleIO.open` | Opens through `TruffleFile` |
| Sulong, `LLVMNativeSyscallNode` | Generic system call, no policy |
| Graal.js Node, libuv `uv__fs_open` | Direct `open` |
| Pkl, `ResourceReaders` | `Files.newInputStream` with `NOFOLLOW_LINKS` |
| Go, `os.Root` | Documents that it does not prohibit access to Unix device files |
| Linux, `OPENAT2_REGULAR` | Refuses a nonregular entry before opening it; upstream since May 2026 |

SimpleLanguage has no comparable surface. No inspected Truffle language uses `OPENAT2_REGULAR` or classifies with `O_PATH` before opening. References without a pinned revision were read at their default branch on 2026-12-25.

## 4. Candidates

- **A (selected).** Retain the acquisition and complete the tests.
- **B.** Classify through `O_PATH`, open, then compare identity. Leaves a race.
- **C.** Use `OPENAT2_REGULAR` when present, otherwise A. The guarantee would vary with the kernel.
- **D.** Require `OPENAT2_REGULAR`. Removes the residual effect and refuses older kernels.
- **E.** Defer.

Reopening through `/proc/self/fd` was excluded by the Issue. `O_EMPTYPATH` also needs a new kernel.

| Criterion (1 to 5) | A | B | C | D | E |
|---|---|---|---|---|---|
| Correctness | 4 | 4 | 4 | 5 | 4 |
| Protos alignment | 5 | 3 | 2 | 3 | 3 |
| Pay for what you need | 5 | 3 | 3 | 2 | 4 |
| Grow as you need | 5 | 3 | 4 | 3 | 4 |
| Future options | 5 | 4 | 4 | 3 | 5 |
| Scalability | 5 | 4 | 5 | 5 | 5 |
| Simplicity | 5 | 2 | 2 | 4 | 4 |
| Portability | 4 | 4 | 3 | 1 | 4 |
| Runtime cost | 5 | 3 | 4 | 5 | 5 |
| Failure and operability | 4 | 3 | 2 | 4 | 3 |
| Reversibility | 5 | 4 | 3 | 2 | 5 |
| Maturity and risk | 5 | 2 | 2 | 2 | 3 |

Confidence is high, except medium for the correctness of A, B, C and E (it rests on the §20.1 reading) and for the maturity of B, C and D. B, C and D also lack the Truffle precedent that `src/AGENTS.md` requires for production Java.

## 5. Reopening condition

Reopen if a grant must cover directories where a hostile party can place entries whose native open has harmful effects. `OPENAT2_REGULAR` could then be added in `ProtosLinuxConfinedFilesystemNative.openBeneath` without changing guest API or semantics, after owner approval of the new kernel floor.

Strongest argument against A: a user choosing "reinforced" may expect that a device is never opened, and Linux now offers that guarantee.

## 6. Invariant check (GITHUB021)

| Invariant | Result |
|---|---|
| D280-P1/P2: explicit reinforced mode, no downgrade or fallback | Preserved |
| PLAT072-E: `openat2` and Landlock confinement on isolated workers | Preserved |
| PLAT073-C: FFM-only bridge | Preserved |
| Existing kernel floor and fail-closed refusal | Preserved |
| `FILESYSTEM.md` §§18.5, 20.1, 20.5 | Unchanged |

No ratified decision is reopened.

## 7. Limits of the evidence

The guarantees come from reading the product and Linux sources. No product build or test was run for this decision. The raw kernel probes recorded in the Issue on 2026-12-07 concern `OPENAT2_REGULAR`, not the product. Device entries are not tested because creating them needs privileges. macOS, BSD and Windows equivalents were not verified; this provider is Linux-only.

DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
PRODUCTION_CHANGE_REQUIRED=NO
