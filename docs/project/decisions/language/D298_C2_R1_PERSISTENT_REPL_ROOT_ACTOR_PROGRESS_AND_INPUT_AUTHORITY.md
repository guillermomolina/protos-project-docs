# D298-C2-R1 — Persistent REPL RootActor progress and command-input authority

**Status: OWNER-APPROVED AND RATIFIED DESIGN — NOT IMPLEMENTED.**

Date: 2026-12-13. This is the canonical non-normative selected decision record. The product specification remains the normative authority; the product must integrate the approved changes before claiming conformance.

## Exact approval and research authority

- [D298 #1499](https://github.com/guillermomolina/protos/issues/1499), implementation/repair owner [BUG057 #1496](https://github.com/guillermomolina/protos/issues/1496).
- C2: owner stated “apruebo D298-C2”; [approval transcription](https://github.com/guillermomolina/protos/issues/1499#issuecomment-7667704183).
- R1: owner stated “apruebo D298-C2-R1” directly in response to the explicit question whether to approve D298-C2-R1-A, the proposed exclusive REPL command-input authority. [Approval transcription](https://github.com/guillermomolina/protos/issues/1499#issuecomment-7668825464). This approves R1-A only, not the alternative shared-input or separate-channel proposals. Both comments are coordinator transcriptions of the actual interaction, not owner-authored GitHub comments.
- [C2 selection and source audit](https://github.com/guillermomolina/protos-project-docs/blob/9eab54a2dc2bf895b99d2aee9f0b4dc22771424d/docs/project/evidence/D298/D298_C2_OWNER_SELECTION_AND_SOURCE_AUDIT_2026_12_13.md).
- [GITHUB010 comparative review and R1 proposal](https://github.com/guillermomolina/protos-project-docs/blob/c0a5a999b5b0fe1bc18b4b53662b92a6ae5db96d/docs/project/evidence/D298/D298_C2_R1_COMPARATIVE_REVIEW_AND_STDIN_AUTHORITY_2026_12_13.md). Its corrected twelve-dimension scores: C1 51, C2 54, C3 39, C6 42; R1-A 59, R1-B 34, R1-C 44 (out of 60). Scores aid comparison, not approval authority.
- Inspected product revision [441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5](https://github.com/guillermomolina/protos/commit/441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5), verified identical to main by GitHub compare immediately before final review. This is a research baseline, not a fixed implementation or proof of the first defective revision.

The final review retrieved FUTURES_AND_TASKS.md (1–1348), PROCESS_IO.md (1–844), and BYTE_IO.md (1–713) in bounded ranges, and reconciled the ACTORS.md sections across the previous and final segmented reads (including ordering, creation, initialization, transfer, termination, failure, non-preemption, foreign calls, isolation, supervision, RootActor, and turn rules). The relevant secondary MODULES, CALLABLES, ERRORS, EXECUTION_AND_CONTROL, IO_CORE and TERMINAL clauses were inspected in the earlier and final reviews. Secondary documents were not all independently re-read end-to-end in this final pass; no claim that every unrelated normative clause was re-audited. The exact owner-approved observable delta is confined to the primary domains below.

Primary external comparison was rechecked against official [Julia asynchronous programming](https://docs.julialang.org/en/v1/manual/asynchronous-programming/#Basic-Task-operations) (idle REPL progress and explicit wait), [IPython 8.22.2 Autoawait](https://ipython.readthedocs.io/en/8.22.2/interactive/autoawait.html) (per-block loop vs persistent kernel), [Node.js REPL](https://nodejs.org/api/repl.html#await-keyword) (top-level wait and documented lexical-scope caveat), [Lua 5.4 §2.6](https://www.lua.org/manual/5.4/manual.html#2.6) (explicit suspension/resumption), [OTP 28 shell](https://www.erlang.org/docs/28/apps/stdlib/shell.html) (separate evaluator and recovery), [CPython asyncio REPL source](https://github.com/python/cpython/blob/main/Lib/asyncio/__main__.py) (thread-safe submission to persistent loop, coroutine Task creation), and [Jupyter messaging 5.5](https://jupyter-client.readthedocs.io/en/stable/messaging.html#messages-on-the-stdin-router-dealer-channel) (separate input channel, explicit allow_stdin). These cover persistent scheduling, scoped/manual scheduling and process/channel separation. None authorizes a production Java edit by analogy. GraalPy pinned source, specific methods/annotations and limits are in the earlier research records. Some Truffle survey secondary source retrieval remained incomplete; per-edit method/annotation/behavior correspondence is a separate mandatory implementation gate.

## Selected contract

### Persistent direct CLI entry

One CLI REPL session uses one live Process, one RootActor incarnation and one persistent, non-importable lexical context. Each complete submitted unit executes against that exact context. Incomplete/invalid input does not execute guest code. The ordinary lexical, object, Closure and module-cache identity rules apply; do not wrap each unit in a synthetic Closure or module that changes lookup, return homes, identity or effects.

This is not a standard Polyglot Context.eval namespace, not service initialization, not a new Actor mode requiring a behavior or READY cutover, and not a per-unit Task. Preserve existing other direct and service entry policies.

### Q1: independent progress

A legitimate task-free REPL unit that starts ordinary task-backed asynchronous work owns no separate structured scope. Its work belongs to the existing root asynchronous scope of that Actor incarnation, established on demand. The root scope is not a Task or guest value. A unit's normal return does not wait, cancel, observe, detach or reparent work; merely returning a Future does not implicitly observe it.

While the REPL awaits more command input, no guest segment is occupied by that input wait. Eligible Actor-local Tasks, their continuations and runtime-owned completions can make progress without another user command, including after an independently completed I/O or timer operation. Existing weak fairness applies when the semantic prerequisites and recurrent scheduling opportunities exist. No latency guarantee, fixed execution order or hidden preemption is introduced. One running segment at a time; ordinary messages remain governed by existing readiness. A non-suspending CPU-bound segment can monopolize the Actor.

### Q2: explicit task-free suspension

A submitted REPL unit may explicitly suspend at a pending Future.value() under the ordinary observation contract. Terminal observations do not suspend. The unit retains exact logical continuation and exclusive submitted-unit custody; it releases exclusive execution of its suspended guest segment so other eligible same-Actor Task segments may run serially. The host still receives only the unit's final result/failure/termination, never provisional success, and no second submitted unit executes while it is suspended. No arbitrary concurrent host entry is authorized.

Registration and terminalization must exclude lost wakeups, and every live eligible continuation can resume once under admission. Resume the exact suspension point without replay, repeated side effects, a new Task, producer cancellation or hidden ownership change. Ordinary Future result identity, failure re-signaling in the consumer's own dynamic context, fresh Cancelled observations, return-home validity, handler locality, ensure continuity, I/O commitment and cancellation remain unchanged. Other work never inherits a unit's control state. Suspension is not unwinding. Synchronous foreign callbacks remain prohibited from actually suspending; already-terminal observation remains ordinary.

On suspension the shared Actor-local mutable state may change through other authorized serial segments, as in ordinary C execution. No new mutation point appears inside a non-suspending segment. Execution cannot use a read-only observation permit as an execution permit.

### R1: command input is not guest Process stdin

The input supplied to the persistent CLI REPL is the command channel for the entire session, for both interactive terminal and stream/programmatic CLI routes. Its guest Process has no standard-input binding and no stdin encoding association from bootstrap onward. Both process.stdin() and process.stdinEncoding() fail according to the existing unavailable-standard-stream capability acquisition rules. This is stable absence, not EOF, null, a fabricated empty readable, a dynamically revoked stream, a busy error, or a new operation failure protocol. A delegated view of that Process has no additional input authority.

The command channel is not exposed as a guest Process standard stream, duplicated, re-routed or consumed by a guest raw-read backend. No new flag, multiplexing protocol, independent guest input channel or runtime value kind is introduced. The ordinary host input acquisition, command editing, paste, history, completion and EOF semantics remain; stdout/stderr and their encoding, all other explicit grants, file, -e, run, debug, services, bundled Tools and standard embedding retain existing provisioning. This is the single newly approved public compatibility narrowing. It concerns Protos Process stdin, not revocation of separately authorized native libraries, external child endpoints or other independent resources; no promise of an operating-system sandbox against explicitly trusted native code.

The concrete motivating conflict is verified: ProtosCli creates the Process with readableBackend(in) while the stream path independently reads the same input through BufferedReader and the terminal path uses its editor. Scheduling Tasks during input wait would permit two competing consumers and read-ahead loss. PROCESS_IO.md §25 fixes availability for the lifetime; BYTE_IO.md §5 fixes exact logical input consumption. Retaining both consumers with a lock around a read cannot define which logical request owns command versus program data. R1 resolves the conflict by never provisioning the unused guest stream. Existing optional-stream bootstrap machinery is the target, not a speculative new Java subsystem.

### Recovery, presentation and termination

The REPL preserves its existing interactive recovery at the defined submitted-unit boundary: an ordinary guest Error after ordinary unwind and cleanup is reported before escaping the fatal Actor boundary. Preserve the final exact Error occurrence and truthful diagnostics, prior lexical bindings and committed effects. Do not retry, resume the signal point, roll back, substitute an Error, restart the Process or classify arbitrary host/runtime failures as recoverable guest Errors. Ordinary Task failures are retained in their Futures; the REPL does not implicitly observe them. Standard embedding escaping Error fatality and ordinary Actor turn failure remain unchanged.

Result and final Error inspection must read coherent state under actual owner-Actor admission, or a legitimate execution-local boundary that excludes other guest segments. Only inert bounded diagnostic representation can leave that authority for presentation; not a new semantic copy. D063 inspection remains distinct from print and serialization. D227/D228 completion remains bounded, read-only, non-evaluating and fail-closed when observation authority is unavailable. Neither a persistent host gate nor a Context lifecycle lock alone proves exclusive Actor execution/observation.

Guest stdout/stderr preserve their existing ordered byte-flow contracts. Host prompt/redisplay is presentation, not an excuse to transcode guest bytes, add line breaks to guest writes or invent global stdout/stderr ordering. No new guarantee of compatibility between arbitrary native terminal manipulation and the editor; TERMINAL.md and FFI authority remain unchanged.

EOF, :quit and :exit terminate the existing session under ordinary Process/Actor lifecycle. Close/termination must exclude new ordinary execution before draining existing required cleanup; foreground, resumed, background and shutdown execution must obey the same owner-Actor admission. A running segment is not arbitrarily preempted. A suspended task-free unit is invalidated on termination, with wait registration removed or made inert, and cannot resume or report success after invalidation. Do not manufacture a Task cancellation flag or execute its abandoned guest continuation merely to release it. Existing Actor-local Task cancellation, unwind, child drain and pre-cutover committed guest-release obligations remain mandatory; ordinary operation Futures retain producer-specific commitment and residual host custody. No post-terminal guest execution, hard kill, artificial timeout or bounded shutdown guarantee. Existing input-interrupt behavior is not a new active-evaluation cancellation mechanism; D297's REPL exclusion remains.

### Intentionally separate standard embedding reconciliation

HOST-FUT-1 in FUTURES_AND_TASKS.md §29 rules 7/9, ACTORS.md §24C and PROCESS_IO.md standard embedding continue to govern standard host entries. They exclude ordinary same-RootActor Task execution while a suspended entry retains exclusivity. The observed ProtosHostEntrySuspension.awaitReady ordinary dispatch and the human witness conflict with that text. [D299 #1501](https://github.com/guillermomolina/protos/issues/1501) owns the reconciliation; neither restoring the implementation nor widening that contract is selected here. D298 grants a specific REPL suspension permission; it does not silently reinterpret HOST-FUT-1, D251-A1 real bootstrap, or foreign callback boundaries. D299 is not an implementation prerequisite for the REPL repair, provided the latter preserves standard embedding semantics and does not change its implementation behavior inadvertently.

## Final GITHUB021 invariant/delta check

| Authority / recorded invariant | Disposition in C2-R1 |
| --- | --- |
| C2 exact owner selection: persistent RootActor/context and task-free idle progress + explicit suspension | Preserved; no change in R1. |
| Future ownership, identity, terminal states, cancellation and observation, then/all, root scope | Preserved; no additional Task, reparenting, implicit wait, cancellation propagation, new combinator or state. |
| Actor serial segments, weak fairness, readiness, transfer, lifecycle and failure authority | Preserved. Explicitly defined REPL unit boundary permits suspension and local recovery; ordinary Actor/host fatal escape unchanged. No new READY cutover. |
| CLI001 persistence, CLI007 standalone RootTask, CLI008/D063 inspection | Preserved except the explicitly disclosed REPL stdin provisioning delta. Standalone RootTask unaffected. |
| PLAT054/I086 approved standard embedding invariants and HOST-FUT-1 | Preserved normatively. D299 owns existing discrepancy. No implicit REPL namespace, context reuse policy change, authority enlargement, new host concurrency or per-entry Task. |
| D251-A1 initialization exclusivity, module-cache identity and cleanup | Preserved; direct RootActor lifecycle state alone grants no D251 permission. |
| D227-A1 and D228-A1 actual owner-domain read-only completion | Preserved; no evaluation or observation bypass. |
| PROCESS_IO §25 input availability/encoding fixed at bootstrap, BYTE_IO exact consumption | Global invariants preserved. REPL-only provisioned-to-absent delta explicitly disclosed and approved by R1. No changes to other routes or output protocols. |
| D297-C1-R1 standalone interruption exclusions | Preserved; no new REPL signal/cancellation policy. |
| Capability independence, Process delegation, trusted native authority and termination custody | Preserved; guest stdin absent for all views of REPL Process; other independent grants unchanged. |
| I115/PLAT084, Protos-first, no new guest primitive or hot-path infrastructure | Preserved as implementation gates. No speculative scheduler, duplicate execution path, polling, hidden Task, fallback or Truffle bypass. |

No remaining material design contradiction in the selected scope was identified. The only reopened compatibility point is R1, expressly approved. Any future new consequence must return to the owner rather than be inferred from this record.

## Incremental, adversarial and portability review

C2 solves both demonstrated failures without a synthetic Task, a second scheduler or a guest public eval API. C1 is a useful diagnostic/implementation substage but cannot alone satisfy the explicit pending observation; C6 retains the dependency stall; C3 is a larger change to approved embedding semantics, independently routed as D299. A synchronous drain before a prompt cannot handle a Future made runnable by later external completion and may wait indefinitely for unrelated work; a real Task per input changes structured ownership and normal completion. Deferring the Q2 repair would preserve the very failure being investigated. Q1 and Q2 can be verified independently within one repair owner.

R1-A is the smallest coherent command/data boundary; shared arbitration (R1-B) adds competing queues, cancellation/commitment and prompt-state semantics, and R1-C adds an unneeded public input provisioning surface. The strongest objection is loss of an existing guest input capability for interactive experiments. That is a real compatibility change, approved, not ignored. The escape path is future explicit provisioning of a separate guest ByteReadable and encoding at bootstrap, without changing Actor scope, continuation identity, scheduler or stream contracts. No such input source or new CLI flag is preimplemented. Standalone/-e remains available for testing guest stdin now.

For a long-lived session with many Tasks, retain only the necessary current unit continuation while suspended, and release completed/cancelled waiter and diagnostic state; ordinary Tasks and operation retention follow existing bounds. One owner-Actor segment admits no concurrent mutation even with many carriers or Contexts. For distributed Actors and P, do not transport the REPL's mutable state, continuations or return homes; existing independent Actor/P execution and transfer rules suffice. Timers, I/O completions, then chains, nested imports and cleanup must not require new input to reactivate eligible work. Non-returning computation, true dependency cycles and cleanup that never completes remain possible under cooperative semantics; do not introduce watchdog or preemption. For host/OS portability the decision prescribes no thread, native event mechanism, VM, carrier, terminal library, queue or lock. Unused standalone routes and ordinary synchronous paths must pay no new per-call overhead. The future request for interleaving in general embedding may justify D299, but broadening HOST-FUT-1 now would create immediate compatibility and failure/custody complexity for embedders not using a REPL. C2-R1 preserves that escape path.

## Normative and implementation routing

BUG057 is the existing repair owner, not a new duplicate issue. Its implementation slice must incorporate the normative change and specification pending fragment as applicable, together with product code, guide/help/examples and tests. Primary owners:

- spec/concurrency/FUTURES_AND_TASKS.md §29: explicitly separate task-free CLI REPL suspension/progress from HOST-FUT-1 and D251; §24 root scope remains unchanged.
- spec/concurrency/ACTORS.md §§24C, 32 and 5 as needed: explicitly reference REPL unit recovery and authorized serial segments without altering standard embedding, Actor readiness or ordinary fatality.
- spec/io/PROCESS_IO.md §§22, 25 and 28 as needed: CLI REPL input bootstrap absence and lifecycle reference, keeping independent streams and grants unchanged.
- spec/semantics/MODULES.md: preserve and clarify the distinct persistent non-importable REPL context if needed; standard embedding section remains unchanged. No duplicate normative owners; secondary specifications only change where genuinely affected.
- Add a pending spec changelog fragment under spec/changelog/pending and an implementation fragment under the repository's existing pending changelog contract. Do not directly advance global spec revision. Update CLI help, docs/guide/tools/cli.md, relevant Futures guide/tutorial/examples and user-visible compatibility note. No version bump until validation passed; no tests after final version-only bump.

No source edits authorized without the ordinary implementation instructions. First inspect exact current main, establish all exact corresponding methods, applicable annotations (or demonstrable absence), and behavior in another Truffle language, preferably GraalPy, for every production Java change; the cited survey supports mechanism research only. If no equivalent is verified, no such change enters the implementation proposal. Protos-first, minimal production Java, no legacy fallback, no duplicated scheduler, no hot-path message dispatch for existing specialized operations, no new guest primitive beyond long/double/boolean, no issue identifiers in production identifiers or cross-language references in production comments. Preserve I115/PLAT084. No new semantic choice may be buried in BUG057.

## Acceptance matrix (not executed)

1. Human-reported minimal reproducer on JVM and Native, independently identified artifact/revision; confirm pre-I210 history where feasible without misattributing the issue.
2. Independent Task start/completion with no additional REPL input, already-pending I/O/Timer reactivation and ordinary then continuation. Use barriers/controlled streams, not sleeps as sole race proof. Prove real scheduling points and no second concurrent same-Actor segment.
3. Pending observation inside one unit, exact nested continuation, multiple waits, completion-versus-registration race, side effects exactly once, same lexical/Closure/object identity and correct failed/cancelled Future observations. No extra unit Task, no hidden wait on returned Future, no inherited handler/return home. Preserve normal non-suspending direct path and already-terminal value.
4. Existing multiline, paste, lexical/selector TAB authority, diagnostic result/error and recovery, guest print and output ordering. Exercise concurrent eligible work with coherent observation, no raw guest access after authority release.
5. R1 absent stdin and stdinEncoding with ordinary Error in both terminal and stream/programmatic routes (including delegated Process authority). No guest read steals command bytes; EOF and exit remain host commands. Other modes retain guest stdin, including actual EOF vs absence, byte exactness, UTF-8 associations and stdout/stderr.
6. Quit/EOF, termination versus wakeup/resume/close, failed or cancelled producers, cleanup and committed release obligations, no lost registration, duplicate dispatch or post-terminal guest code. Running segments not preempted; no spurious success after invalidation. No concurrent direct shutdown drain with attached scheduler.
7. JVM/Native PTY and pipe acceptance; ordinary standalone, service/bootstrap, standard embedding characterization (preserve known discrepancy pending D299), capabilities including I210, C-prime/return-home/ensure and I115/PLAT084 focused regressions. Later final repository acceptance under human-executor policy. Do not claim standard embedding discrepancy fixed by a REPL test.

## Final design disposition

```text
PROTOS_REVISION=441dacd3e1d1ce7a7708d6c1d7c16ab049aa22e5
DECISION_APPROVAL_PROVENANCE=PASS_C2_AND_R1_A
DECISION_INVARIANT_CONSISTENCY=PASS
GITHUB010_COMPARATIVE_MATRIX=PASS
GITHUB010_PRIMARY_PRECEDENT_BREADTH=PASS
DESIGN_SELECTED=D298-C2-R1
PRODUCT_NORMATIVE_PUBLICATION=PENDING_BUG057
IMPLEMENTATION_OWNER=BUG057_1496
STANDARD_EMBEDDING_RECONCILIATION=D299_1501_INDEPENDENT
PRODUCTION_JAVA_EQUIVALENCE=REQUIRED_PER_EDIT_NOT_YET_PROVEN
PRODUCT_FILES_CHANGED=NO
AGENT_TESTS_EXECUTED=NO
```

This record closes the selected design scope, not the defect or D299. Product acceptance, exact executable regression history, per-edit implementation proof and normative integration are not established by design ratification.
