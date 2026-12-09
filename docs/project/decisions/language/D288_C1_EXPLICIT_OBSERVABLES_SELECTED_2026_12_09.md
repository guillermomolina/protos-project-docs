# D288-C1 — Explicit Actor-local observables and on-demand computed values

Date: 2026-12-09. Durable non-normative selection and comparative evidence.

## Authority and provenance

- Operational owner: [D288 #1396](https://github.com/guillermomolina/protos/issues/1396).
- Product research baseline: [f706f6b9725f87493138831e60461f1d77c61202](https://github.com/guillermomolina/protos/tree/f706f6b9725f87493138831e60461f1d77c61202).
- Exact owner approval in the active interaction on 2026-12-09: “apruebo D288-C1.” The owner also requests one I-family follow-up including normative reconciliation, implementation, documentation, tutorials and examples, and explicitly authorizes bounded publication in this repository.
- DECISION_APPROVAL_PROVENANCE=PASS for the presented C1 proposal. This record is selection evidence, not normative specification, implementation evidence, or final ratification. Whole-document normative review was explicitly incomplete in the presented investigation; no build, test, or prototype was executed. Do not infer approval of a materially new residual choice.
- [INC001 #994](https://github.com/guillermomolina/protos/issues/994) is motivation, not a parent or dependency. Existing [D290-C1-R1](https://github.com/guillermomolina/protos/issues/1399) widgets remain independent.

## Selected proposal (as presented)

1. Ordinary opt-in Standard Library MODULE `std:observable`, exporting `Observable` and `Computed` prototypes. No Prelude addition, Java/Core/Truffle/syntax changes, interception of normal slots, new scheduler, global dependency graph, UI or terminal dependency, or overhead for ordinary non-observable objects. Use existing object, Closure, collection and cleanup protocols.
2. `Observable(initialValue)` creates independent receiver-local state; `value()` returns the exact current value; `set(value)` returns receiver on normal completion; `subscribe(callback)` registers a Closure and returns an independent subscription. All ordinary value domains admitted including null, objects, Arrays, Maps, Closures and Futures. A Future is a stored value, not implicitly awaited.
3. Compare using non-customizable semantic identity `===`; equal identity suppresses notification. No deep observation, copying, implicit equality invocation, or touch operation. Replacing a different ordinary object notifies even if custom equality says equal.
4. Each registration has its own identity, even with repeated callback. No initial invocation; registration does not execute application callback or suspend. `unsubscribe()` is idempotent, returns null, removes future and not-yet-started calls, does not interrupt an executing callback, and releases unnecessary retained references. No required weak references, finalizers or GC-based unsubscription.
5. Commit new value before synchronous notification in the invoking Task. Callback receives old and new exact values. Registration order; logical snapshot at emission start, active check before invocation. Registration during emission does not enter that emission; removal before callback start skips it. No implicit Task/Future, queue, retry or rollback.
6. Reject any set on the same observable during its active emission (including same identity) before mutation; different observables can be written. A synchronous cycle reaching the active source fails. Reads, registration and removal remain permitted during emission. Callback suspension is allowed under existing semantics, and same-source writes from interleaved Tasks fail while the guard is held. Guard is source-local, not module/Actor-global. Future results are not awaited.
7. First escaping Error/non-local return/cancellation stops further callbacks, leaves committed value and prior effects intact, propagates ordinary control transfer (same Error identity within domain), and releases emission guard through existing ensure/unwind. No suppression, wrapping, aggregation or rollback. Consequently a later observer may miss a notification if an earlier callback fails; no reliable-delivery guarantee. Forced termination follows existing runtime guarantees.
8. `Computed(sources, calculate)`: fixed explicit ordered shallow-copied Array of admitted library observables, duplicate source identities rejected; no nested Computed sources in first scope. Read current source values in declared order without suspension, then invoke calculate with those captured values; `value()` answers exact normal result and evaluates every call. Calculation may suspend after capture; references are shallow, not a transaction or deep snapshot. No memo, eager recomputation, graph, dependency tracking or implicit await. Independent calls have independent capture state. Ordinary closure captures and side effects keep ordinary semantics.
9. `onInvalidate(callback)` registers a no-argument notification of changes to any declared source, using a grouped subscription with explicit unsubscribe of all registrations. No computed evaluation merely to notify, no promise of change of the result, coalescing, global order or serialization between different sources. Conditional computations may receive unnecessary invalidations. Under fail-fast source emissions a later invalidation can be skipped. No automatic binding of widgets.
10. No batching, transactions, automatic dynamic tracking, transitive invalidation, two-way binding, deep mutation observation or cross-Actor propagation. Applications needing coherent multi-field updates may replace one composite state value. Actor/P transfer follows existing complete-graph rules, including rejection of nontransferable Closures where applicable; no new transfer exception, proxy, live authority or shared mutable reference.

Illustrative API (not executed):

```protos
Observables: import("std:observable")
Observable: Observables.Observable
Computed: Observables.Computed
price: Observable(10)
quantity: Observable(3)
total: Computed([price, quantity], (p, q) => p * q)
subscription: total.onInvalidate(() => {
    print(total.value())
})
quantity.set(5)
subscription.unsubscribe()
```

## Comparative evidence

Primary references verified during the selection-record preparation (external systems are evidence, not authority):

- [QML property bindings](https://doc.qt.io/qt-6/qtqml-syntax-propertybinding.html) and [Qt bindable properties](https://doc.qt.io/qt-6/bindableproperties.html): automatic read tracking and evaluation cycles; attractive declarative convenience, but a tracking scope is required.
- [GObject signals](https://docs.gtk.org/gobject/signals.html), [disconnect](https://docs.gtk.org/gobject/func.signal_handler_disconnect.html), [notify](https://docs.gtk.org/gobject/signal.Object.notify.html), [binding](https://docs.gtk.org/gobject/class.Binding.html), [freeze_notify](https://docs.gtk.org/gobject/method.Object.freeze_notify.html): explicit connections, deterministic disconnection, distinction between writes and notifications and optional grouping. C1 uses explicit lifetime and synchronous calls without importing GObject's object/property machinery.
- [Solid memos](https://v1.solidjs.com/reference/basic-reactivity/create-memo) and [batch](https://docs.solidjs.com/reference/reactive-utilities/batch): cached derivations and deferred downstream work; additional coordination is useful at scale, not necessary for C1.
- [Svelte stores](https://svelte.dev/docs/svelte/svelte-store): explicit store protocol and derived sources. C1 deliberately does not notify during subscription.
- [Java PropertyChangeSupport](https://docs.oracle.com/en/java/javase/26/docs/api/java.desktop/java/beans/PropertyChangeSupport.html): explicit listener registration and removal; C1 avoids user equality and uses semantic identity.
- [Swift Observation](https://developer.apple.com/documentation/Observation): opt-in access tracking scopes; no justification for adding analogous macros/runtime support to Protos.

Alternatives: A explicit application updates (no library); B explicit subscriptions only (smallest reusable notification mechanism); C1 B plus declared-source on-demand calculation and invalidation; C2 explicit evaluation-local tracking reader for conditional dependencies; D implicit read tracking; E ordinary slot interception. E is disqualified by scope. D cannot use an Actor-global current computation or stack as Tasks can interleave at suspension points. C2 avoids that specific attribution defect but needs lifetime, changing dependencies and stale invalidation policy. B is a credible smaller option; C1 earns its extra layer through repeated reuse of one computation across independent UI, configuration, progress and inventory consumers. A remains appropriate for simple applications.

Original qualitative scores (1–5, not measurements):

| Criterion | A | B | C1 | C2 | D |
| --- | ---: | ---: | ---: | ---: | ---: |
| Correctness | 5 | 5 | 5 | 4 | 2 |
| Protos alignment | 5 | 5 | 5 | 4 | 2 |
| Present proportionality | 4 | 5 | 5 | 3 | 2 |
| Incremental growth | 3 | 5 | 5 | 4 | 3 |
| Future options | 5 | 5 | 5 | 5 | 3 |
| Scalability | 3 | 4 | 4 | 4 | 4 |
| Conceptual simplicity | 5 | 5 | 4 | 3 | 2 |
| Portability | 5 | 5 | 5 | 5 | 3 |
| Resource cost | 5 | 5 | 4 | 3 | 3 |
| Failure/operability | 4 | 5 | 4 | 3 | 2 |
| Reversibility | 5 | 5 | 5 | 4 | 2 |
| Evidence maturity | 5 | 5 | 4 | 3 | 2 |

High confidence in conceptual A/B comparison; medium for C1/C2 and scale; low for D feasibility under constraints. A/B/C1 avoid ambient Task tracking; C1 trades a source capture and grouped lifetime for reuse; C2/D increase dependency bookkeeping and failure states. Costs are local to opted-in objects. Objective O(1) value access/no-observer write, O(n) emission plus callback costs, O(k) capture plus calculation and registration across k sources, not measured. Strongest argument against C1: B plus ordinary Closures might suffice, and a suspended observer can reject otherwise independent writes to that source; invalidation is not reliable delivery or a glitch-free reactive graph. Deferred memoization/tracking/batching can be separate additive library layers if demand is demonstrated, without redesigning Core.

## Normative and invariant review status

Directly relevant product owners inspected in the investigation: OBJECT_MODEL, CALLABLES, EXECUTION_AND_CONTROL, VALUES_AND_COLLECTIONS, MODULES, ERRORS, ACTORS, FUTURES_AND_TASKS, PARALLEL_EXECUTION, WIDGETS (under spec). Instructions consulted: AGENTS.md, AGENTS.work/DESIGN.md, REFERENCE.md, COORDINATION.md, spec/AGENTS.md and protos/AGENTS.md. Existing UI implementation inspected in protos/lib/ui/module.protos, internal/Widgets.protos and internal/Domains.protos; located UI conformance tests. Durable context: [INC001 exploration](../../evidence/INC001/INC001_WIDGET_MODEL_EXPLORATION_2026_12_07.md), [D290 ratification](../../evidence/D290/D290_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_08.md), implementation blocker registry. Baseline sources are not new semantics.

Presented invariants are preserved by selection: ordinary object/delegation/local slots; no new value kind or equality; Closure execution and unwind unchanged; Actor isolation, serialized segments and explicit suspension; ordinary module ownership; UI remains independent; no production Java. No earlier recorded D288 owner selection is superseded. No new semantic delta is selected beyond the presented C1. Whole-document coverage and final consistency verification remain pending (large normative reads were incomplete). Before implementation or final ratification, inspect all required normative sections at current main; resolve any newly exposed substantive choice with explicit owner approval, not by convenience. In particular verify library-only source admission/non-suspending reads despite ordinary override/reflection, grouped registration failure/unwind and lifetime, ordinary freeze/close semantics, callback result/control transfer and transfer/P boundaries. These are review checks, not permission to add machinery or a new contract.

## Acceptance and follow-up

One I-family follow-up owns the normative publication and implementation together: new normative owner (proposed spec/semantics/OBSERVABLES.md), navigation and pending spec/product changelog fragments, Protos-only library, tests, guide/API docs, tutorials, working examples for UI-independent configuration and monitoring. No separate normative implementation issue, no mandatory widget migration.

Focal acceptance: independent receivers; identity/value-identity cases and custom equality not invoked; null, ordinary object, mutable payload and Future; no deep observation; registration order and duplicate registrations; no immediate delivery; removal/self-removal/new subscription during emission; grouped removal and reference release; same-source reentrancy including same identity, different-source nesting and cycle; deterministic interleaved Tasks while callback suspended; read/register/remove permitted and set rejected; cancellation and non-local return cleanup, exact Error and committed state, skipped later callbacks; subsequent writes; ordered shallow source capture and independent interleaved computations, duplicates rejected, no memoization, conditional extra invalidation, no evaluation at subscription, grouping/lifetime; explicit composite state update versus intermediate separate writes; Actor/P graph transfer and absence of implicit propagation; inert import, no UI/native capability, JVM/Native conformance. Validate docs/examples, full focal coverage then make check-all and exact PR exhaustive gate under AGENTS. No execution result claimed.

D288 remains open pending required final whole-document review/ratification. The owner has approved the presented C1; do not request repeat approval of unchanged scope. No production modification or normative publication has occurred.
