# D310 — Host paths outside the launch directory: decision packet

Durable non-normative decision packet for [D310 #1660](https://github.com/protoslang/protos/issues/1660), prepared 2026-12-24 under GITHUB010/GITHUB021. **The owner approved candidate G on 2026-12-24**; see the [ratification record](../../decisions/language/D310_G_HOST_PATH_LOCATOR_RATIFIED_2026_12_24.md). The packet was presented in the active interaction before approval and is published here afterwards. Source revision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88). Findings about Protos come from reading; no Protos build, test or program was run.

## 1. Decision

How does a trusted local program use a file named by an ordinary host path outside its launch directory, such as `/etc/hosts`, `../data.txt` or `D:\backup`?

Today a script cannot use such a path from `process.args()`. [AUD027](../AUD027/AUD027_PYTHON_AUTOMATION_AND_CAPABILITY_AUDIT_2026_12_24.md) found nine VS Code validators that receive a fixed `/tmp` path and have no other hard blocker.

## 2. Constraints

- `Path` is a downward sequence of names and carries no authority (D037, D169; `FILESYSTEM.md` §20.2). D169 suggested a differently based Filesystem as an alternative to rooted Paths.
- `FILESYSTEM.md` §20.1 makes the host keep the root and mounts stable and exclude pseudo filesystems.
- `std:io/files` does not follow intermediate or final links (§20.5).
- The D307-C default set is closed and grows only with owner approval. It already includes `execution`, so a default local program can already start `cat` or `cp` with any host path. A host-path grant therefore adds convenience, not new operating-system authority.
- The portable provider retains only its provider and selected root, not a native handle for the root.

## 3. Prior art

| System | Model | Contribution |
|---|---|---|
| [cap-std (Rust)](https://docs.rs/cap-std/) | `open_ambient_dir` is explicit; `Dir` rejects paths that leave it | Closest precedent for G |
| [Go `os.Root`](https://golang.google.cn/blog/osroot) | Open a directory, then operate inside it | Same shape, but follows links that stay inside |
| [WASI](https://edadma.github.io/wasm/wasi/preopens/) | Directories granted at startup | Precedent for D |
| [Python](https://bugs.python.org/issue39090) | Full user access; `resolve()` follows links | Removing `..` as text can select another file |
| [Node.js](https://nodejs.org/download/release/v25.8.0/docs/api/permissions.html) | Full access, or restriction by path | Links are followed outside the granted paths |
| [Deno](https://docs.deno.com/runtime/fundamentals/security) | Permission by path | Needs special rules for `/proc` and `/dev` |
| Java NIO | `normalize` is textual; `toRealPath` observes the host | Confirms that these are two operations |

External sources were consulted through search extracts, not read in full. The Java row is general knowledge.

## 4. Candidates

- **A.** No change, or defer.
- **C1.** A second Filesystem over the whole host, with a pure path conversion.
- **C2.** As C1, but the conversion resolves links.
- **D.** Several directories named on the command line.
- **G.** A locator that turns host path text into an ordinary Filesystem over one directory and a Path inside it.

The Issue's leading candidate was C. Its other alternatives were not scored:

- **B** (one `filesystem` over `/`) breaks names relative to the launch directory.
- **E** (rooted or upward `Path`) reopens D169 without need.
- **F** (open one path) is covered by G, which also supports traversal.

**Why not C:**

- With a pure conversion, the portable provider rejects any link on the route. `/tmp` on macOS and `/bin`, `/lib` or `/var/run` on many Linux systems are links.
- Following links in the provider contradicts §20.5 and needs another authority model.
- A traversal from `/` enters `/proc` and `/dev`, against §20.1. Windows would need an invented root above its drives.
- Passing the capability to a library gives it the whole host.

## 5. Scores (1–5)

H and M are high and medium confidence.

| Axis | A | C1 | C2 | D | G | Main reason |
|---|---|---|---|---|---|---|
| Correctness / invariants | 5H | 2H | 3M | 5H | 4M | C conflicts with §20.1; G adds Filesystem derivation |
| Protos alignment | 4H | 2M | 3M | 4M | 5M | G reuses `Filesystem` and `Path` |
| Pay for what you need | 1H | 3M | 4M | 2H | 5H | A and D do not accept an arbitrary path without options |
| Grow as you need | 4M | 3M | 3M | 4M | 5M | G can gain operations later |
| Future options | 4M | 2M | 3M | 4M | 4M | C fixes one global root |
| Scalability | 3M | 3M | 3M | 3M | 4M | G lets a program delegate one directory |
| Conceptual simplicity | 5H | 3M | 3M | 3M | 4M | G returns two values instead of one |
| Portability | 4M | 2M | 2M | 4M | 4M | G needs no virtual root on Windows |
| Runtime cost | 5H | 4M | 4M | 4M | 4M | No native handle is kept per root |
| Failure / operability | 3M | 2M | 3M | 4M | 4M | With G, a bad location fails in `locate` |
| Deferral / migration | 3M | 2M | 2M | 4M | 4M | Withdrawing C would break more code |
| Evidence / risk | 5H | 2M | 3M | 4H | 4M | Windows and macOS are untested |

## 6. Incremental design

- **Smallest sufficient solution:** one operation, `locate`. Without it, a script needs options on each run or external commands.
- **Pay for what you need:** a program that does not call `locate` uses only one more slot.
- **Grow as you need:** more operations can be added to the same capability.
- **Cost of deferral:** the model would not change, but a new default slot breaks more existing scripts the later it arrives.
- **Red flags:** none for overengineering. The candidate adds one capability and one operation, and no type for the result.

## 7. Stress tests

| Scenario | Result under G |
|---|---|
| Backup between two unrelated places | Works: `copy` and `copyTree` accept two Filesystems |
| Copy of a tree into itself through two locations | Overlap is not detected, but `copyTree` plans before writing, so it ends |
| Atomic replacement | Only inside one located Filesystem. Two directories need a common ancestor |
| Library that needs one directory | Receives a Filesystem over that directory's parent, not over the host |
| Many `locate` calls | Need one shared custody. The runtime host currently admits one Filesystem per Process |
| Actors, isolated parallel work, other Processes | Inherit nothing |
| Untrusted program | `--restricted` removes the capability; it is still not a sandbox |

**What would make us regret G?** Many programs that move files atomically between directories. **Escape path:** a specific operation on the same capability.

## 8. Strongest argument against G

It is less direct than Python. A program handles two values, and reading a file that is itself a link fails unless it passes `followLink: true`. The default stays `false` because otherwise removing a link would remove its target.

## 9. Affected specification text

- `FILESYSTEM.md` §20: a host grant may derive Filesystems. §20.1: who selects the directory and answers for its preconditions. §20.2: `hostPaths` as the explicit host-specific boundary.
- `PROCESS_IO.md` §22: the new slot, its option, the default set and the service bootstrap list.
- `MODULES.md`: the list of bootstrap slots.
- `ACTORS.md` and `PARALLEL_EXECUTION.md`: review the transfer rules.

## 10. Limits

- `FILESYSTEM.md` §§18.4 and 18.5 were read only in part. `PROCESS_IO.md`, `IO_CORE.md`, `ACTORS.md`, `PARALLEL_EXECUTION.md` and `MODULES.md` were read or searched only for relevant sections. The implementation must finish that review.
- Behavior on Windows and macOS needs real tests.

## 11. Deferred

Conversion of a Path back to host text, creation of missing parents, read-only locations and embedding. Each can be added later without changing `locate`.
