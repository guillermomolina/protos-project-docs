# D297-C1-R1 — Standalone cooperative interruption

Owner selection: 2026-12-13. Issue: [D297 #1488](https://github.com/guillermomolina/protos/issues/1488).

**Owner-selected exact contract.** This is the durable non-normative decision
record, not a delivered feature, product specification, implementation acceptance
or claim that all formal coordination gates have already passed.

## Revision-bound authority and approval

- Research baseline: [8516a4c508730336caf23ace2ef52a5a73dd11af](https://github.com/guillermomolina/protos/commit/8516a4c508730336caf23ace2ef52a5a73dd11af).
- Product main at publication preparation: [65a7fcc7dd31defb4fc3b313390c55080b484107](https://github.com/guillermomolina/protos/commit/65a7fcc7dd31defb4fc3b313390c55080b484107).
- Project-record main before this publication: [414b283757ea67fdf2e20d0f5fda85411b96758f](https://github.com/guillermomolina/protos-project-docs/commit/414b283757ea67fdf2e20d0f5fda85411b96758f).
- [Original D297 research scope](../../work/D297/D297_RESEARCH_SCOPE.md); [D294 R5/R5-R1 selected amendment](D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md).
- Exact owner statement in the active design interaction: `Apruebo D297-C1-R1`. [Agent record and readback](https://github.com/guillermomolina/protos/issues/1488#issuecomment-7666181113) records that statement, not an owner-authored GitHub comment. DECISION_APPROVAL_PROVENANCE=PASS.
- The owner expressly authorized bounded direct commit/push of project-docs and
  Issue coordination for this task, including the exception to the root human
  execution restriction. This is not a standing exception for other work.
- The initial C1 candidate with a bootstrap-local `checkInterruption()` is
  superseded, not selected.

## Exact selected contract

1. Add executable-only, valueless, default-off `--cooperative-interrupt`,
   accepted once before ordinary direct SOURCE, `-e`, or `run` logical MODULE
   entry. For `run`, it may be before or after the subcommand but before the
   entry. Duplicate, attached-value and incompatible-mode forms are ordinary
   CLI usage errors (2). After the entry it is an application argument, not
   host policy.
2. Exclude service mode, REPL, Debug Adapter, bundled Tools, programmatic CLI,
   Polyglot embedding, help and version. Preserve all independent grants and
   the private Test Tool contract.
3. An accepted host interrupt requests cooperative cancellation of the exact
   existing RootTask executing the selected standalone entry, using its current
   first-start, suspension/resume, unwind, cleanup, child ownership and terminal
   outcome rules. No arbitrary guest execution in the signal handler, preemption,
   global Engine/Context/Actor cancellation, extra scheduler or task created by
   receipt of a signal.
4. No new guest selector, bootstrap slot, prototype, Error, Future state, Task
   kind, public signal module or Core mechanism. Ordinary explicit `future()`
   plus `value()` composition permits synchronous application loops to reach a
   real suspension. Observing an already-resolved Future is not a demonstrated
   checkpoint. Applications choose their suspension boundaries; there are no
   hidden checks in loops or calls.
5. The policy begins after ordinary host preparation and package preflight,
   before the first guest expression. Retain one request accepted before the
   exact Task is associated and deliver it at its existing first-start boundary.
   The launcher seals acceptance when observing its terminal result. A request
   accepted after task terminalization but before sealing may affect CLI status,
   not rewrite the guest outcome. Do not accept new requests after sealing;
   retire resources and restore the previous host handler. No policy for
   preflight work itself.
6. Repeated interruption is idempotent and does not pierce cleanup, create
   stronger requests, escalate to forced termination or introduce a timeout.
   No bounded liveness guarantee for non-suspending code or unfinished cleanup.
7. Status 0 for normal completion without accepted interruption; 1 for ordinary
   application/provision/cleanup failure or unrelated cancellation; 2 for CLI
   usage; 70 for internal toolchain failure, including host-handler restoration
   failure (preserve earlier diagnostics); 130 for accepted interruption with
   completed/cancelled guest outcome and no prevailing failure. An escaping
   guest Error retains its identity and diagnostic. Status 130 is a launcher
   outcome, not a fifth Future state or proof of OS signal termination.
8. The option grants no Filesystem, Entropy, Clock, Timing, Network, Screen,
   Clipboard, native-library or other authority and creates no guest signal
   object or cross-Process control.
9. Initial supported platform Linux x86-64, JVM and Native, subject to acceptance
   in both. Initial host source SIGINT, including real terminal Ctrl+C and
   externally delivered SIGINT; a controlling terminal is not required for
   external delivery. An explicitly selected policy that cannot be established
   fails before application execution, without fallback. No portable Core POSIX
   signal concept.
10. Preserve all I/O commitment, cancellation, ownership and custody contracts.
    No implicit close, rollback, retry, autosave or forced-termination cleanup
    guarantee. Keep and observe exact operation Futures and publication
    receipts; restoration remains ordinary application cleanup.
11. Preserve dirty confirmation for normal editor New/Open/Quit. External
    interruption is not the normal Quit command and can abandon unsaved
    in-memory edits; it must not conceal a committed publication or claim
    successful recovery. The approved candidate explicitly disclosed this
    distinction.
12. No invented production Java infrastructure, legacy paths, bypass of
    Truffle, indiscriminate thread interruption, private Test Tool API use by
    applications, or new hot-path checks. Every eventual production Java edit
    requires a pinned verifiable equivalent method, annotation and behavior
    in another Truffle language, preferably GraalPy. Only long/double/boolean
    guest primitives; no issue identifiers in production identifiers or
    cross-language references in production comments.

Examples of selection (not delivered behavior yet):

```sh
protos run --cooperative-interrupt Main
protos --cooperative-interrupt application.protos
protos --cooperative-interrupt -e '...'
```

## GITHUB021 invariant and delta audit

| Previously selected invariant | Disposition |
|---|---|
| D294 R5/R5-R1 ordinary independent package and public-only Protos application | Preserved; generic host option, not editor-specific. |
| R3/R4 dirty confirmation for normal commands; exact bytes/receipt; no rollback/retry | Preserved; approved external interruption is distinct from Quit. |
| I207 exact publication commitment and custody | Preserved, no new filesystem contract. |
| I208 Screen/editor and Unicode contracts | Preserved, no new Terminal protocol. |
| I209 appearance/composition | Independent, not reopened. |
| Existing cleanup/unwind and Actor termination cleanup | Preserved; no generic mask or new authority. |
| Actor non-preemption and structured Task ownership | Preserved; explicit cancellation only. |
| Stable Future terminal state and producer/consumer separation | Preserved. |
| Process versus OS process, independent embedding and explicit grants | Preserved. |
| D292/D293 private Test Tool behavior | Preserved, no public exposure. |
| KISS, Protos-first, pay as you grow, no hidden scheduler | Preserved. |

DECISION_INVARIANT_CONSISTENCY=PASS for the recorded delta. No new substantive
choice selected after approval. No previously approved invariant is silently
reopened.

## Comparative research (GITHUB010)

- [Python signal](https://docs.python.org/3/library/signal.html): asynchronous
  KeyboardInterrupt can interrupt invariants; reject asynchronous injection.
- [Go signal.NotifyContext](https://pkg.go.dev/os/signal#NotifyContext): explicit
  signal-to-cancellation association; reuse existing Protos cancellation instead
  of adding Context abstractions.
- [Node.js signal events](https://nodejs.org/api/process.html#signal-events) and
  [Deno addSignalListener](https://docs.deno.com/api/deno/~/Deno.addSignalListener):
  explicit subscription/lifetime, but a general listener API is excessive here.
- [Rust ctrlc](https://docs.rs/ctrlc/latest/ctrlc/): separation of receipt and
  handling, not justification for a dedicated guest thread.
- [Kotlin cancellation and timeouts](https://kotlinlang.org/docs/cancellation-and-timeouts.html):
  distinguish explicit cancellation check from actual suspension/yield; existing
  Protos composition is sufficient.
- [GraalPy asyncio Runner](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/lib-python/3/asyncio/runners.py#L87-L158):
  associates SIGINT with the exact main task, cancels and wakes the loop, restores
  handler. Protos deliberately retains idempotent cancellation rather than
  second-signal KeyboardInterrupt.
- [GraalPy signal implementation](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/builtins/modules/SignalModuleBuiltins.java):
  `Signals.setSignalHandler` lines 625–633 with `@TruffleBoundary` and
  synchronization; `SignalNode.signal` lines 399–414 with
  `CompilerAsserts.neverPartOfCompilation`; `resetSignalHandlers` line 226;
  deferred receipt. [PythonOptions](https://github.com/oracle/graalpython/blob/4651ab9b7869bbcdc590ec55a7ada57acc678f8d/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/PythonOptions.java#L251-L255)
  default-off options; launcher selects policy and language disposal restores
  handlers. This is evidence for host mechanics, not all Protos Task edits.
- [TruffleRuby Signals](https://github.com/truffleruby/truffleruby/blob/2f41db7e1aa7668fd4bae1d47fbafe8ac596742f/src/main/java/org/truffleruby/platform/Signals.java):
  registration/restoration and JVM/Native caveats.
  [GraalJS watchdog](https://github.com/oracle/graaljs/blob/d9d9e2137627e76f06c79727e89b47438cdfbe72/graal-nodejs/src/node_watchdog.cc):
  SIGINT listener ownership. Polyglot Context interruption is a different
  lifetime/granularity and is not a substitute for Task cancellation.

These are semantic and selected mechanical precedents, not a complete per-edit
Java correspondence ledger. Linux POSIX, other POSIX hosts and Windows console
mechanisms differ; no inferred portability. ncurses may install handlers or
affect terminal input; real PTY evidence is mandatory.

A=status quo/deferral; C=Boolean polling; E1=new explicit cancellation-check
Closure plus Task cancellation; E2=selected existing cancellation plus public
suspension composition; F=general signal API. Asynchronous exception injection
is disqualified by normative non-preemption. Cancellation without an actual
cooperative boundary is incomplete for synchronous loops.

| Criterion | A | C | E1 | E2 | F |
|---|---|---|---|---|---|
| Correctness | 2 no unwind | 3 misses suspended consumer | 5 explicit | 5 existing unwind | 4 needs new rules |
| Alignment | 3 ordinary but unmet | 4 ordinary polling | 4 new operation | 5 ordinary composition | 2 special subsystem |
| Proportionality | 2 no delivery | 4 narrow | 3 permanent API | 5 minimal host policy | 1 speculative |
| Growth | 2 need replacement | 4 extend later | 4 extend later | 5 additive | 3 more commitments |
| Future resilience | 4 no lock-in | 4 narrow | 4 new API | 5 open options | 4 broad but binding |
| Scalability | 4 no machinery | 4 polling costs | 5 no extra Task | 4 explicit Task cost | 3 listener coordination |
| Simplicity | 5 unchanged | 4 simple Boolean | 3 special transfer | 5 existing rules | 2 event semantics |
| Portability | 5 unchanged | 4 host source | 4 host source | 4 host source | 2 host signal surface |
| Resource cost | 5 no addition | 5 cheap check | 5 cheap check | 4 Task/Future per explicit unit | 2 subscriptions |
| Operability | 1 abrupt exit | 3 cleanup race | 5 explicit unwind | 5 existing unwind | 4 policy complexity |
| Reversibility | 3 defer unmet need | 4 additive | 3 API commitment | 5 additive | 2 broad API |
| Evidence/risk | 5 current | 4 known polling | 2 new transfer | 4 precedent and existing semantics | 3 platform variance |
| Total | 41 | 47 | 47 | 56 | 32 |

High confidence in normative differences and existing composition; medium in
exact host association, runtime cost and platform acceptance. A leaves the need
unmet; C cannot wake suspended consumers; E1 adds permanent guest surface without
present necessity; F is speculative infrastructure. E2 keeps host-only policy
and public composition but costs one ordinary Task/Future per explicitly
asynchronous unit and permits normal Actor-local reentry at actual suspension.
This is the strongest objection; benchmark actual editor event polling rather
than assume cost. The unselected path must incur no new mandatory per-loop or
per-Task checks. The score is a comparison aid, not authority to override an
invariant.

A future low-cost cancellation-check/yield, service shutdown, additional signals,
platforms or escalation can be independently designed without rewriting the
policy, Task/Future identities or Actor isolation. Avoid paying today for event
queues, subscriptions, signal-specific guest types or service lifecycle
semantics. Multiple Contexts/Actors/nodes remain independently owned; no
implicit broadcast or distributed signal propagation. Alternative runtimes and
schedulers can implement the same host contract without Truffle-specific
semantics. The concrete escape path if CPU-intensive code needs a non-reentrant,
allocation-free check is a separately justified explicit cancellation boundary;
that need does not justify a new Core operation today.

## Normative and implementation evidence

Research at the pinned baseline inspected primary contracts and material
dependent sections, not a fresh whole-line reread of every unaffected document.
`spec/io/PROCESS_IO.md` is the primary affected owner (sections 22–28,
especially 28). `FUTURES_AND_TASKS.md` sections 23/24/27/29 and `ACTORS.md`
sections 24A/24C/24D/32 and 5 retain ordinary cancellation and Actor lifecycle.
`EXECUTION_AND_CONTROL.md` cleanup, `ERRORS.md` cleanup precedence,
`IO_CORE.md` sections 4/8, `FILESYSTEM.md` safe publication, `TERMINAL.md`
sections 7/9, and `CLIPBOARD.md` sections 7/8 are unchanged constraints.
No new Core rule proposed; any discovered semantic discrepancy must be
explicitly resolved, not buried in implementation.

`ProtosCli.java` private Test Tool handler is an internal precedent, not a public
API. `ProtosRootTaskExecution.runRootTask` and
`ProtosActorExecutionDomain.runFreshRootTaskDirectly` run the first segment
before returning the Task: registration after return is too late. Preserve the
existing direct path and associate the exact Task before its first guest
expression; precise Java changes need pinned equivalence.
`ProtosTask.requestCancellation` already wakes suspended consumers;
`ProtosBytecodeTaskExecution` handles normal cancellation unwind.
`ProtosFutureValue.observeValueForContinuationForRuntime` takes a direct
terminal-result path: repeated observation of `Future.all()` cannot be assumed
a working checkpoint. `(() => null).future().value()` or
`(() => screen.nextEvent(100)).future().value()` deliberately reaches a real
ordinary suspension while retaining the same Actor. These are illustrative
application compositions, not new runtime APIs. Do not use a worker that can
concurrently access a closing Screen.

Screen `close()` returns a Future; retain exact close observation and never
retry native destruction. Clipboard `close()` is synchronous. First
interruption during normal cleanup is not automatically shielded; use ordinary
nested ensure/custody and existing rules, not a new mask. The publication
receipt's completion and outcome must be observed together, preserving
committed effects even if task completion is cancelled. No automatic cleanup
guarantee on forced termination.

### Main advancement audit before publication

The product advanced by one merge since research: PLAT084, PR
[#1490](https://github.com/guillermomolina/protos/pull/1490), at the current
product revision above. The compare returned no spec changes. It did change
CLI, standard Future protocol, Task C-prime entry, and executable machinery.
Reread the changed CLI interruption sites, Future protocol and Task C-prime
entry and source policy; the established Test Tool cancellation and ordinary
Future observation routes remain. The normative contract is unchanged. The
implementation must re-audit current main, preserve PLAT084 shared-executable
ownership and adopted indexed builtins, and not restore previous machinery.
This is a design-delta read, not implementation acceptance or a claim that the
per-edit Java correspondence has been established. Concurrent PLAT084
project-docs evidence is preserved.

## Implementation routing and required acceptance

After durable ratification allocate a collision-checked I-family implementation.
All normative reconciliation, affected spec changelog fragment, CLI help,
public guide/tutorials/examples, tests and implementation changelog belong to
that same Issue, not a separate normative item. Verify option positions/modes
and negative cases; preflight isolation; unsupported host refusal; startup and
terminal races; exact Task identity; repeated SIGINT; non-suspending behavior;
suspended consumer wakeup; cleanup suspension/failure/normal-cleanup
interruption; exact producer and receipt outcomes before/after commitment; no
unrelated Context cancellation; handler restoration; regression of Test Tool
and unselected paths; performance; real PTY Ctrl+C/external SIGINT with terminal
mode and alternate-screen restoration on JVM and rebuilt Native. Exhaustive
focal tests, final make check-all, remote gate and version discipline apply.
No implementation/build/test evidence is claimed.

[TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465) remains
blocked on actual general delivery, including D296. Retain its identity and
register the native direct delivery blocker when allocated. The blocked-by
GET before publication returned #1462 (closed), #1487 and #1488 (open).
Design selection does not release application work. No priority, assignee
or native parent is inferred. No duplicate formal Issue. Exact publication SHA,
readback, closure comment, remaining coordination gates and native successor
dependency are verified/recorded separately; text is not a native edge.

## Publication validation boundary

Static full-record checks for added-line whitespace, conflict markers,
balanced code fences, repository spelling and mention safety precede the
bounded direct contents-API publication. The exact commit and record readback
are recorded in the Issue. No literal local checkout git diff --check or product
validation is claimed by this record.
