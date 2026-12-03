# D274-C1 — Comparative research and owner selection evidence (2026-12-03)

Non-normative snapshot. [Selected recommendation](../../decisions/language/D274_C1_EXTERNAL_COMMANDS_AND_BYTE_PIPELINES_SELECTED_2026_12_03.md). PROTOS_REVISION=6c4f3070b1f5ff17867de276f534bf032d51a221 (inspection, not publication); specification baseline 0.1.524. D274 #1265; LIB027 #1009. Exact owner approval: “ok apruebo la recomendación.” The preceding explanation explicitly retained the incomplete normative audit. No final ratification or implementation authority claimed.

## GITHUB010 comparison retained from the presented packet

Primary-source precedents: [Python subprocess](https://docs.python.org/3/library/subprocess.html) and [asyncio subprocess](https://docs.python.org/3/library/asyncio-subprocess.html) separate process lifecycle and communication (capture can be unbounded; pipes require concurrent draining); [Rust Command](https://doc.rust-lang.org/stable/std/process/struct.Command.html), [Stdio](https://doc.rust-lang.org/stable/std/process/struct.Stdio.html) and Child separate descriptors, child identity and native endpoint connections; [Go os/exec](https://pkg.go.dev/os/exec) composes reader/writer pumps and has distinct wait/pipe lifetime constraints; [Java ProcessBuilder](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/ProcessBuilder.html) supplies direct native pipeline creation and forcibly destroys started children on construction failure (not a D229 guarantee); [Deno subprocess](https://docs.deno.com/api/deno/subprocess/) separates reusable builders and spawned children with web streams and explicit run permission; [Bash pipelines](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html) use native pipes and last-command or pipefail status. Approaches span native links, live process handles, and source-level stream composition. The approval-turn primary source retrieval reconfirmed Java, Deno, Go, Rust Stdio and Bash; Python and Rust Command links remain follow-up verification targets for full audit.

GraalPy source inspection found EmulatedPosixSupport.forkExec, waitpid and kill (@Override/@TruffleBoundary), exec (Env.newProcessBuilder), PosixSubprocessModuleBuiltins.forkExec (@Specialization), PosixModuleBuiltins.WaitpidNode and KillNode (@Specialization). Source paths under graalpython/com.oracle.graal.python/src/com/oracle/graal/python/ (runtime/EmulatedPosixSupport.java, builtins/modules/PosixSubprocessModuleBuiltins.java, builtins/modules/PosixModuleBuiltins.java). Blob identities respectively 15a6db1e672228933e2570d1c27e249fb4cfd1b4, b3f45dee0fa3b2b6a0b152366e09b6a1e65d035d, 980e38149427d3eca4e6bc918212b5a12031f085. These support the existing host boundary; no Java production changes proposed.

A native direct pipes; B live-child composition; C reusable immutable descriptions with Protos pumps; D hybrid native/guest; E whole-stream capture; F defer. Scores 1–5 as presented (qualitative, not measured):

| Dimension | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|
| Correctness/invariants | 3 | 3 | 5 | 3 | 1 | 5 |
| Protos alignment | 2 | 4 | 5 | 2 | 3 | 3 |
| Present proportionality | 2 | 4 | 5 | 1 | 3 | 2 |
| Incremental growth | 3 | 3 | 5 | 4 | 2 | 2 |
| Future options | 3 | 4 | 5 | 4 | 2 | 4 |
| Scalability | 5 | 4 | 4 | 5 | 1 | 1 |
| Conceptual simplicity | 4 | 3 | 4 | 1 | 4 | 5 |
| Portability | 2 | 4 | 5 | 2 | 5 | 5 |
| Runtime/resource cost | 5 | 4 | 3 | 4 | 1 | 5 |
| Failure/operability | 3 | 2 | 4 | 2 | 2 | 1 |
| Deferral/reversibility | 2 | 4 | 5 | 2 | 3 | 4 |
| Evidence/risk | 3 | 4 | 4 | 2 | 4 | 5 |
| Total (recomputed) | 37 | 43 | 54 | 32 | 31 | 42 |

A/D require new host authority/lifecycle contracts; B has ambiguous caller/child ownership and partial launch; E violates streaming and scales with total volume; F duplicates coordination in consumers; C pays O(N) coordination and O(N*B) payload retention only on use, preserves existing Core and incremental growth. Confidence high for existing authority/invariants, medium for unproven coordination feasibility and medium-low for comparative performance. Strongest objection: native direct pipes avoid guest copies and scheduling, and handle early downstream exit naturally. Preserve native links as later separately evaluated extension; not an assumed invisible optimization. No benchmark was run. No other user pays for unused commands.

## GITHUB021 invariant/delta review (selection-stage, not final certification)

D229-B1 explicit grant, complete environment, native argv/cwd, same-Actor child/endpoints, wait/EOF distinction, commitment and Process custody preserved by design intent. D269 non-owning deadline observation and D270 TCP-only abort unchanged. Core Future.all ordered failure frontier, structured ownership, no detach, no generic race/select unchanged. Ordinary data and library ownership, specialized hot paths, long/double/boolean guest primitives, no legacy/bypass paths or Java infrastructure additions preserved. New library-level deltas are expressly selected in the linked record; none reopens an earlier decision. Final invariant check pending exact normative reconciliation, especially stop/cleanup and committed operations.

## Current implementation evidence and inspection scope

Read relevant material in AGENTS.md, AGENTS.work/{DESIGN,REFERENCE,COORDINATION,LIBRARY,IMPLEMENTATION}.md, spec/AGENTS.md, protos/AGENTS.md and src/AGENTS.md. Inspected EXTERNAL_PROCESS.md, BYTE_IO.md, IO_CORE.md, FUTURES_AND_TASKS.md, ERRORS.md, MODULES.md, ACTORS.md, PARALLEL_EXECUTION.md, PROCESS_IO.md, VALUES_AND_COLLECTIONS.md, OBJECT_MODEL.md, TIMING.md, NETWORK.md and PROTOS_SPEC_CHANGELOG.md, with targeted ranges/sections for large documents; whole-document coverage not certified. Re-read D229-B1, I166 evidence, D269 and D270 selected records; inspected implementation blocker registry (no matching D274/LIB027 entry found in examined text). Source examples: protos/examples/io/external-execution.protos; protos/lib/core/execution/{Execution,ChildProcess}.protos; protos/lib/core/Future.protos; protos/lib/io/{files,process_streams}/module.protos. Java inspections include execution/facilities/ProtosExternalExecutionHostFacility.java, execution/host/io/{ProtosNioProcessPipeBackend,ProtosPosixProcessHandler}.java, runtime/io/execution/{ProtosExternalChildValue,ProtosExternalExecutionCapabilityValue}.java. Current host implementation limits: 16 admitted children per authority, 16 workers, 64 queued work items, 3 host transport pumps per child and shared poller; not new portable public numeric limits. Logical output close may leave native pump custody pending. I166 published at 1fa0c41728792596a1e4862f75298a2532b56bb1; earlier focal transcript 153 passes, final exact-SHA Native transcript not independently supplied. Existing test classes ProtosI166ExternalExecution{Launch,Streams,Authority,Embedding,Cli}Test and ProtosI166ExternalProcessCustodyTest; scripts/native-test.sh and Makefile inspected.

## Adversarial validation plan (not executed)

Deterministic source fixtures and existing hosted integration support: immutable snapshots/reuse, literal argv/env/cwd, denied grant and isolation; one/multiple commands, reverse launch and partial failure, capacity exhaustion; large binary streams, short reads, simultaneous stdout/stderr, slow consumer and bounded retention; independent stderr and alias destinations, EOF and no implicit flush/close of borrowed endpoints; nonzero exit, signal vs unknown, early downstream exit and generic IOError, no retry after partial writes; stop before start/during commitment/after finish, late child recovery, cancellation of one observer, owner unwind, simultaneous error ordering and cleanup-induced errors; descendants retaining native writers, termination request vs reap, logical close vs physical custody, Process/Actor/Context cutover, rejected cross-domain transfer, no new overhead when unused. Focal JVM and installed Linux x86_64 Native runs, preserve I166 regression matrix, make check-all and applicable integrated gate under human-executor policy. No tests or builds executed for D274.

## Gate status

OWNER_SELECTION=RECORDED
NATIVE_DEPENDENCY=VERIFIED (LIB027 blocked by D274)
GITHUB010_FINAL_COVERAGE=PENDING
GITHUB021_FINAL_RECONCILIATION=PENDING
NORMATIVE_PUBLICATION=PENDING
LIB027_IMPLEMENTATION=BLOCKED
PRODUCT_VALIDATION=NOT_RUN
PROJECT_RECORD_REVISION=actual commit containing this evidence, to be verified after publication
