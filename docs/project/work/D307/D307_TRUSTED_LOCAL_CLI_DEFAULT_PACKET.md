# D307 — Host permission defaults for local programs: decision packet

Durable non-normative decision packet for [D307 #1643](https://github.com/protoslang/protos/issues/1643), prepared 2026-12-24 under GITHUB010/GITHUB021. Product revision investigated: [`fbaeccccc`](https://github.com/protoslang/protos/commit/fbaeccccc70021028b81b55d45327f1f8375f8b8). Findings about Protos come from reading the specification and source; no build, test or program was run.

The project owner approved candidate C. See the [decision record](../../decisions/tooling/D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md).

## 1. Decision

Which host capabilities does the standalone `protos` launcher grant to a local program when the user gives no permission option?

Today it grants none. An ordinary script may need up to seven options, and the combination most repeated in the documentation is `--allow-network --allow-resolver`.

**Owner requirement, stated during the investigation:** as with Python, an ordinary local script must run without any permission argument.

## 2. Constraints

- Each capability is granted separately and only to the initial RootActor module. Without a grant, its slot is absent (`PROCESS_IO.md` §22).
- Imports, Actors, isolated parallel work and other Processes inherit nothing (D248, D249, D250).
- Project content must not create host authority (D247).
- Bundled Tools, services and embeddings have their own authority rules (D247, D282).
- Filesystem modes never fall back to one another (D280-P2).
- An external child process runs with the authority of the operating-system user. A default that includes `execution` is therefore not a sandbox (D229).

## 3. Prior art

External sources were consulted through search extracts, not read in full. The Python, Ruby and shell row is general knowledge.

| System | Model | What it contributes |
|---|---|---|
| Python, Ruby, shells | The program has the user's authority | Meets the no-argument requirement |
| [Node](https://nodejs.org/api/permissions.html) | Unrestricted by default; `--permission` restricts | Precedent for C, including the statement that it does not protect against malicious code |
| [Deno](https://docs.deno.com/runtime/fundamentals/security/) | Denied by default; `-A` allows everything | Precedent for A and B; `--allow-run` and `--allow-ffi` can escape its sandbox |
| [Deno configuration](https://docs.deno.com/runtime/reference/deno_json/) | Named permission sets in the project | Precedent for D |
| [WASI/Wasmtime](https://github.com/bytecodealliance/wasmtime/blob/main/docs/WASI-tutorial.md) | Capabilities and preopened directories | Closest to the current model; the host chooses the grants |
| [GraalVM](https://www.graalvm.org/dev/security-guide/sandboxing/) | The embedder chooses | Broad access is for fully trusted code, so embedding stays separate |
| [PowerShell](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies) | Persistent policy with scopes | Shows the cost of precedence rules in D |
| [Git](https://github.blog/2022-04-12-git-security-vulnerability-announced/) | Ownership checks on discovered configuration | Discovered files are a trust problem for D |
| [JEP 486](https://openjdk.org/jeps/486) | Java Security Manager permanently disabled | A restriction mechanism that few programs used |

## 4. Candidates

- **A.** Keep the current default, or defer.
- **B.** Add an explicit `--trusted` option; the default grants nothing.
- **C.** Grant a closed set by default. Any capability option restricts the program to what is listed, and `--restricted` starts from nothing.
- **D.** Named policies in project or user configuration.
- **E.** B plus an explicitly selected policy file.

A, B and E do not meet the owner's requirement. D meets it only after configuration, and project-controlled configuration would let a downloaded project take part in its own authorization.

## 5. Comparison

Scores run from 1 to 5, with high (H), medium (M) or low (L) confidence. They replace an earlier scoring that favored B and was made before the owner stated the no-argument requirement. They are an aid; the requirement decides.

| Axis | A | B | C | D | E | Justification |
|---|---|---|---|---|---|---|
| 1. Correctness and invariants | 5H | 5H | 4H | 2M | 4M | C changes only the defaults the owner reopened. D conflicts with D247 when the project controls the policy. |
| 2. Protos alignment | 4H | 4M | 4M | 2M | 3M | C keeps ordinary capability slots and no inheritance. D and E add a policy format. |
| 3. Present need | 1H | 2H | 5H | 2M | 2M | Only C runs an ordinary script with no argument and no setup. |
| 4. Incremental growth | 4M | 5M | 4M | 3M | 4M | C can add options or a policy file later. New default members need approval because they add slot names. |
| 5. Future options | 4M | 4M | 3M | 3M | 4M | Once scripts depend on C, returning to a restrictive default breaks them. |
| 6. Scalability | 3M | 3M | 3M | 4M | 4M | Services and embeddings are unchanged in C. Files help when many deployments share a policy. |
| 7. Simplicity | 4H | 4H | 4M | 1H | 2M | C has one rule: listing a capability replaces the default. D needs discovery and precedence. |
| 8. Portability | 4M | 4M | 4M | 3M | 3M | C uses existing providers. D and E add per-system file locations or path rules. |
| 9. Runtime cost | 5H | 4M | 3M | 3M | 3M | C provisions more in each run. Section 7 describes a thread that must not start when Network is unused. |
| 10. Failure and operability | 4H | 4M | 3M | 2M | 3M | C reports an unavailable implicit grant and continues, so a script may fail later on an absent slot. |
| 11. Deferral and migration | 2M | 3M | 3M | 2M | 3M | C is incompatible now, but the same change would affect more users after wider adoption. |
| 12. Evidence and risk | 5H | 4M | 4M | 3M | 3M | C has direct precedent in Python and Node, and existing grants already work separately. |

## 6. Incremental design and stress tests

- **Smallest sufficient solution:** a launcher rule that selects grants which already exist. It adds no guest API, configuration file or permission object.
- **Pay for what you need:** programs that name their capabilities keep their current cost. Other local programs pay for provisioning seven grants. This cost has not been measured.
- **Grow as you need:** a policy file, narrower grants or access outside the launch directory can be added without changing the rule.
- **Cost of deferral:** the default is a compatibility promise. Changing it later would silently give more authority to a larger number of existing commands.

| Scenario | Result under C |
|---|---|
| Local backup script | Works inside the launch directory; paths outside it belong to D310 |
| Executable script | Needs D309 for the interpreter line |
| Interactive session | Receives the grants once, for the session |
| CI command that lists its capabilities | Unchanged |
| Service | Receives nothing by default |
| Untrusted imported module | Receives nothing unless the program passes it a capability |
| Hostile project configuration | Has no effect because it is not read |
| Unknown script run without options | Can act with the user's authority, as in Python |

**What would make us regret C?** Protos becoming a common way to run untrusted code directly from the command line. **Escape path:** `--restricted` already expresses that use, and embeddings and services remain closed by default. Restoring a restrictive default would require another incompatible change.

**Red flags:** none for overengineering. The security red flag is that the default is broad and must never be described as a sandbox.

## 7. Implementation finding: unused Network starts a thread

`provisionHostNetwork` creates `ProtosNioNetworkHost`, whose constructor creates `ProtosNioHostIoPoller`. That constructor opens a selector and starts a daemon thread. A granted Network therefore uses both even if the program never uses it.

`PROCESS_IO.md` §22, in its embedding rules, says that an unused Network capability creates no poller, worker or network resource. Under C, nearly every local run would pay this cost. The implementation must create the poller on first use, and a test must check that an unused grant creates none.

Reading the source found no equivalent thread start when provisioning Resolver, Entropy or Timing. Execution provisioning was not traced to the same depth.

## 8. Affected specification text

| Document | Change |
|---|---|
| `PROCESS_IO.md` §22 | Add one section that owns the launcher default, the restriction rule, `--restricted` and the implicit-failure rule. |
| `PROCESS_IO.md` §22, Filesystem | Allow the invocation directory to be selected by default in portable mode. The assurance keeps requiring an explicit `--allow-filesystem`. |
| `PROCESS_IO.md` §22, Network, Resolver, Entropy, Clock, Timing and execution | Replace "only with its option" and "disabled by default" for the launcher. Keep the embedding rules. |
| `PROCESS_IO.md` §22, RootActor services | State that `--service` does not receive the default. |
| `EXTERNAL_PROCESS.md` §1 | Direct contradiction: it says the standalone CLI has no default grant and that its option is disabled by default. Limit that text to embedding. |
| `ENTROPY.md` §1, `CLOCK.md` §1, `TIMING.md` §1 | Replace opt-in wording with a grant made by host policy, and refer to `PROCESS_IO.md`. |
| `NETWORK.md` §14.2 | Clarify that the launcher default counts as an explicit host grant. §1 needs no change: no capability implies another. |
| `FILESYSTEM.md` §20.1 | Allow the default selection of the launch directory. Its preconditions on the host directory still apply. |

`--allow-library`, HTTP, Actor, module and embedding rules need no intended change. The specification edit must search again for "opt-in", "explicitly granted" and "disabled by default", because `NETWORK.md` and `FILESYSTEM.md` were not read in full.

Existing CLI tests and `docs/guide/tools/cli.md` also assume absent slots by default and need review.

## 9. Strongest argument against C

Running a file does not prove that its user trusts it; it may be a download or someone else's checkout. C gives that file the user's authority without a visible sign in the command, and it widens commands that deliberately omitted options. The owner accepted this because the alternative does not meet the purpose of the decision, and `--restricted` covers untrusted files.

## 10. Deferred

- Interpreter lines: [D309 #1659](https://github.com/protoslang/protos/issues/1659).
- Paths outside the launch directory: [D310 #1660](https://github.com/protoslang/protos/issues/1660).
- Policy files, and network or execution grants limited to particular targets. Each can be added later as another explicit restriction.
