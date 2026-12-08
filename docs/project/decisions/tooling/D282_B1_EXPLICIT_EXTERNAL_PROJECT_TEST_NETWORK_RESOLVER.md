# D282-B1 — Explicit Network and Resolver authority for external project Cases

State: owner-selected D282-B1, 2026-12-07. This non-normative tooling decision is not evidence of product implementation or validation.

- Live decision: [D282 #1382](https://github.com/guillermomolina/protos/issues/1382).
- Product research baseline: [dee986a1ab492a864aef7fa5c55f5e6bf5927b4e](https://github.com/guillermomolina/protos/commit/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e).
- Prior decision record baseline: [6c1beace1c0c2b824ac34a320faf4debf0ba0da2](https://github.com/guillermomolina/protos-project-docs/commit/6c1beace1c0c2b824ac34a320faf4debf0ba0da2).
- [Comparative research, invariant audit and exact approval](../../evidence/D282/D282_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md).

## Approval provenance

After reviewing the presented D282-B1 contract, alternatives, scope and deferrals, the owner replied "apruebo" and asked whether this would become overkill. The answer explicitly committed to a small extension of TOOL017, one implementation item and one coherent slice, without additional infrastructure. The owner then explicitly stated "ok apruebo  D282-B1,," and authorized direct publication of the decision and evidence in this repository, live Issue updates, and allocation of a separate implementation Issue (I family). No product source publication or implementation acceptance follows from this approval.

## Selected contract

Extend only the explicit external-project invocation of the existing Test Tool:

```sh
protos test --project . --allow-network
protos test --project . --allow-resolver
protos test --project . --allow-network --allow-resolver
```

Each flag is independently optional, default-off, at most once, boolean and valueless; reject attached value forms and use without external project mode. Preserve literal selected option values, current unknown-token policy and unrelated CLI/tool eligibility. The flags do not authorize the Tool Process or other Tools. Both may compose with existing project selection, group, file/directory, exact Case, sharding, jobs, Timing and fixture options.

For each admitted retained Case, deliver one ordinary environment containing private stdout/stderr and the already-selected optional timing/filesystem capabilities, plus exactly the independently authorized authentic Network and Resolver capabilities in environment.network and environment.resolver. Absent grants mean absent slots, not null. The host fixes the authorization; neither tests.toml, CaseRefs, imports, declarations, project dependencies nor the Process protocol create authority. No grants are exposed during discovery, declaration rematerialization or signature validation. Private preparation before declaration evaluation is allowed only as required by the existing Process bootstrap mechanism; no connect, listen or lookup is initiated by such preparation. Only after successful declaration/signature/selector validation publish the selected environment to the body. No Case grant provision during listing, empty shards or unadmitted Cases.

Network is the ordinary host-authorized TCP Network of D247-C/D047, not a loopback-only grant: existing connectTcp and listenTcp operations and IPv4/IPv6 rules apply. Host restrictions remain effective; no implicit Resolver, Timing, Clock, Entropy, Filesystem, external execution or foreign authority. This is not an OS network namespace or protection from other local or remote services. Resolver is the independent ordinary D223-A1/D249-A1 capability; existing lookupAddresses/close, admission, result limits, cancellation, errors and host-cache qualification remain unchanged. Resolver-only and Network-only invocations are both meaningful. Numeric URLs may explicitly pass resolver: null under existing UrlClient admission; absence of an environment slot remains distinct from explicit null passed as a library argument.

Preserve a fresh semantic Process per Case, separate guest capability representations and Resolver state/custody; share physical host infrastructure only where semantically invisible. No implicit grant to imported helpers or Actors, no Actor/P transfer of Network/Resolver; existing explicit TcpAcceptor and Timing delegation remains unchanged. Preserve host cleanup custody, release late acquisitions and suppress late publication after revocation. Failed partial provisioning must not invoke a body with partial grants or leak custody. Process termination revokes its authority without claiming every underlying close succeeded, rollback of committed effects, a new hard deadline, or immediate physical release. The other Cases and shared host must not be retired by one Case's termination.

Preserve existing error lanes (configuration/ordinary guest failure 1; structured infrastructure abort 3; unexpected internal failure 70; success 0). Failure preparing authorized Case grants is not a pass, skip or fabricated HTTP failure. Preserve the existing outer Case cancellation semantics: withdrawal before admission is allowed; cancelling an observation of running work does not promise immediate Process interruption. D269 expiry does not cancel the original Future; explicit cancellation, ordinary cleanup and D270 TCP abort retain their own contracts.

## Scope boundary and implementation

One I-family implementation item, one coherent slice including normative reconciliation and validation. Extend Options.protos and Main.protos, existing CLI acquisition/binding, ProjectExecution and logical Case attempt bridge, using existing host provisioning and Process lifecycle. Keep policy/composition in Protos and Java changes to required existing host-boundary wiring, with verified equivalent Truffle-language precedent (prefer GraalPy) for new Java production behavior. Do not invent a primitive, backend, policy DSL, manager, registry, scheduler, transfer mechanism, alternate runner, test framework or fixture lifecycle. Do not alter HTTP or the website production authority. No tests.toml schema change. No speculative refactor. If a concrete implementation limitation requires a substantive new choice, stop and surface it rather than silently redesigning D282.

Reconcile applicable normative CLI provisioning wording in PROCESS_IO.md and any affected public Test Tool/library owner, guide/help, specification and product changelog fragments in the same product implementation PR; existing normative networking, Actor, Future, Timing, HTTP and Filesystem behavior remains unchanged. The decision does not itself edit product specifications.

The downstream website at [95f61a637eeaa11a4340ac0bccd8c86f1f091917](https://github.com/guillermomolina/protos-website/commit/95f61a637eeaa11a4340ac0bccd8c86f1f091917) needs only Network and Timing for its five numeric-loopback real transport checks. Acquire a listener on explicit 127.0.0.1 with port: null and use localPort() while retaining ownership. Ordinary Tasks within the Case RootActor can compose the fixture; no mandatory extra Actor. Use existing explicit acceptor delegation if appropriate. Close-without-response uses real TCP, not a fabricated HTTP response. Preserve the five observations, validate all 143 Cases with standard Test Tool on the appropriate published release, and only then retire obsolete consumer-specific runner/export/Dockerfile inclusion/Python fixture after verifying other consumers. The consumer migration is downstream, not a new Protos runtime subsystem.

## Deferrals

Loopback-only/destination policies, per-Case network namespaces, declarative capability requirements, external process execution, generic fixture orchestration, forced Case interruption/watchdogs, global Resolver pool changes and distributed host-placement policy remain unselected. They can be added independently if demonstrated needs arise. The strongest objection is that the explicitly broad ordinary Network grant exceeds the needs of the numeric loopback fixture; this is intentionally disclosed, not misrepresented as confinement. Tests receiving the grant must be trusted with its actual host-authorized scope.

## Implementation handoff — 2026-12-08

The selected contract has been integrated by [I196 #1384](https://github.com/guillermomolina/protos/issues/1384) in [PR #1394](https://github.com/guillermomolina/protos/pull/1394), at exact product revision [`4f340f8d`](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d). See [implementation and closure evidence](../../evidence/I196/I196_D282_B1_IMPLEMENTATION_AND_CLOSURE_2026_12_08.md) for final exhaustive CI and the separate downstream acceptance boundary. The original owner selection and deferrals above remain unchanged.
