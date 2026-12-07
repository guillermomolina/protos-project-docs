# D282-B1 — Comparative research and exact owner approval

Date: 2026-12-07. [D282 #1382](https://github.com/guillermomolina/protos/issues/1382); [selected decision](../../decisions/tooling/D282_B1_EXPLICIT_EXTERNAL_PROJECT_TEST_NETWORK_RESOLVER.md). Exact owner selection: "ok apruebo  D282-B1,," following the complete presented contract and explicit anti-overengineering clarification.

## Evidence baselines and coverage

- PROTOS_REVISION=dee986a1ab492a864aef7fa5c55f5e6bf5927b4e: [product baseline](https://github.com/guillermomolina/protos/commit/dee986a1ab492a864aef7fa5c55f5e6bf5927b4e).
- Prior decision baseline: [6c1beace1c0c2b824ac34a320faf4debf0ba0da2](https://github.com/guillermomolina/protos-project-docs/commit/6c1beace1c0c2b824ac34a320faf4debf0ba0da2).
- Consumer baseline: [95f61a637eeaa11a4340ac0bccd8c86f1f091917](https://github.com/guillermomolina/protos-website/commit/95f61a637eeaa11a4340ac0bccd8c86f1f091917); owner-reported cumulative 91 functional + 24 repository + 23 performance = 138 passing registered Cases, not a new same-revision exhaustive run.
- [TransportTests](https://github.com/guillermomolina/protos-website/blob/95f61a637eeaa11a4340ac0bccd8c86f1f091917/TransportTests/module.protos) and [fixture server](https://github.com/guillermomolina/protos-website/blob/95f61a637eeaa11a4340ac0bccd8c86f1f091917/tests/support/fixture_server.py): five real transport observations against numeric loopback and fixed port 18181; actual source confirms success, expiry, original cancellation/terminal outcome, no-response close and late success.

The investigation read AGENTS.md, AGENTS.work/DESIGN.md, COORDINATION.md and relevant REFERENCE.md philosophy; normative sections of NETWORK.md (especially 5–11, 14), PROCESS_IO.md (bootstrap, grants and 28), IO_CORE.md (commitment/custody), TIMING.md (4, lifetime/delegation), ACTORS.md, FUTURES_AND_TASKS.md (RootActor entries, Task ownership and cancellation), HTTP.md (2, 15, 16, 18), and the Test Tool guide. Large files were retrieved by headings and targeted source sections, not certified as exhaustive whole-document line-by-line audits. No tests, benchmarks, builds or actual JVM/Native probes were executed in this investigation. This is source-backed design evidence, not proof of implementation success. Complete the applicable normative audit and runtime validation before product publication; do not infer new semantics from gaps.

## Source findings

All product paths below refer to the product revision above.

| Path or owner | Finding |
|---|---|
| protos/tools/test/Options.protos, Main.protos | Existing project-only Timing boolean, literal option-value projection, one acquisition binding and common discovery/selection/sharding pipeline. |
| src/main/java/com/guillermomolina/protos/cli/ProtosCli.java | Current application-grant exclusion needs explicit narrow project-mode reconciliation. |
| ProtosTestLogicalCaseExecutionFacility, ProtosTestLogicalCaseAttemptBridge, ProtosLogicalCaseCallerCompletion | Immutable ProjectExecution descriptor, fresh Process, private selection environment after validation, finally termination, existing infrastructure failure path. Running outer cancellation is not forced Process termination. |
| ProtosPolyglotExecutionContext, ProtosRootTaskExecution | Case body executes as actual cooperative RootActor Task, not a non-task host entry; ordinary same-Actor Tasks can progress. |
| ProtosPolyglotRuntimeHost, ProtosNioNetworkHost, ProtosNioHostIoPoller | Existing explicit host Network provisioning uses a shared physical poller; first ordinary provision can start it. No requirement for one poller per Case. |
| ProtosProcessRuntime, ProtosNetworkConnectFlow, ProtosNetworkListenFlow, ProtosEmbeddedNetworkCustody | Existing Process/Actor custody and late acquisition handling; verify exact Case-specific cleanup and partial-provision failure during implementation rather than assume that closing a shared host is acceptable. |
| ProtosHostResolverBackend | Independent Resolver backend; 4 workers/64 queued requests per capability in current implementation, workers lazy, host JVM/OS cache qualifier, late publication suppression. These bounds are implementation facts, not public API. |
| protos/lib/http/url_client/module.protos, internal/UrlRequest.protos, internal/UrlSession.protos | Numeric URL uses Network directly, explicit null Resolver admissible; hostname requires independent Resolver. |
| protos/lib/http/server/module.protos, host/module.protos | Existing single-request service Task and optional Worker host; neither acquires Network implicitly. Close-without-response requires direct TCP fixture. |
| NETWORK.md 7–8 | port: null requests automatic nonzero port; localPort() observes the retained listener. No reserve-and-release race; zero is not an IpEndpoint port. |
| ProtosHttpUrlClientIntegrationTest, ProtosNioNetworkProvisioningTest, ProtosNetworkAuthorityConfinementTest, ProtosResolverAuthorityTest, ProtosTcpAcceptorActorDelegationTest, ProtosTerminationCleanupCloseTest | Existing reference tests for real numeric loopback, grant boundaries, delegation, lifecycle and cancellation. Presence of tests is not a new PASS. |

## Comparative sources

Three approaches, six independent systems, plus complementary host reference:

- [Deno test permissions](https://docs.deno.com/runtime/test/) and [CLI](https://docs.deno.com/runtime/reference/cli/test/): explicit executor authorization; tests can narrow rather than self-grant.
- [Node.js CLI permission model](https://nodejs.org/download/release/v26.11.1/docs/api/cli.html): explicit network opt-in, process-level rather than Protos per-Case capability ownership.
- [Go httptest](https://pkg.go.dev/net/http/httptest): ordinary real local listener and explicit close, rather than a privileged test runner.
- [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html): teardown after successful acquisition and failure-safe resource composition.
- [Tokio TcpListener](https://docs.rs/tokio/latest/tokio/net/struct.TcpListener.html): bind an automatic port and observe local_addr without releasing the listener.
- [Wasmtime WASI context](https://docs.wasmtime.dev/api/wasmtime_wasi/struct.WasiCtxBuilder.html): host socket-address policy and separate name lookup permission.
- GraalPy/Truffle embedding is complementary evidence for explicit host configuration, not a reason to add new Java primitives. Verify exact equivalent production behavior if implementation introduces Java changes beyond existing wiring.

## Candidate comparison

A: status quo/deferral. B: independent ordinary grants. C: loopback-only Network. D: Tool-managed fixture server. E: external execution. F: declarative requirements plus B, still host-authorized. G: ordinary plus restricted Network.

| Dimension | A | B | C | D | E | F | G | Rationale |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Correctness/invariants | 4 | 5 | 4 | 3 | 3 | 5 | 5 | B/F/G preserve independent grants; A leaves consumer incomplete; C excludes remote integrations; D/E add custody boundaries. |
| Protos alignment | 2 | 5 | 4 | 2 | 3 | 4 | 4 | B reuses mechanisms; C/G add policy, F metadata, D institution, E broader mechanism. |
| Present proportionality | 2 | 5 | 4 | 2 | 2 | 3 | 4 | B is minimal direct extension; A duplicates runner; C/G policy cost, D/E/F additional infrastructure/configuration. |
| Incremental growth | 2 | 5 | 3 | 3 | 4 | 5 | 5 | B/F/G additive extension; C needs another grant; A/D bespoke migration; E flexible but external. |
| Future resilience | 3 | 5 | 3 | 3 | 4 | 5 | 5 | B/F/G preserve backend and policy options; A/C/D narrow motivating scenario; E external substrate. |
| Scalability | 2 | 5 | 4 | 3 | 3 | 4 | 5 | B/G share physical infrastructure and dynamic ports; C similarly but restricted; F scheduling metadata; A/D/E orchestration. |
| Conceptual simplicity | 3 | 5 | 3 | 2 | 3 | 3 | 4 | B two independent booleans; others add orchestration, policy, manifests or external execution. |
| Portability | 3 | 5 | 4 | 3 | 2 | 4 | 4 | B reuses portable contract; C/G need policy tests; D/F extra provider/schema, E host executables. |
| Runtime/resource cost | 3 | 4 | 4 | 3 | 2 | 3 | 4 | B/C/G may share poller; lazy Resolver; A/D/E separate server/manager/process cost; F metadata. |
| Failure/operability | 2 | 4 | 4 | 4 | 2 | 4 | 4 | B/C/G explicit custody; D/F structured control at extra cost; A/E cross-process coordination. |
| Deferral/reversibility | 2 | 5 | 3 | 2 | 3 | 4 | 5 | B/G additive future policy; F reversible but more surface; A/D duplicated investment; C future broad mode. |
| Evidence maturity/risk | 5 | 5 | 3 | 3 | 4 | 3 | 3 | A real existing consumer, B existing source-backed mechanisms, E existing external mechanism, C/D/F/G novel integration. |

Confidence high for A/B architectural comparison and existing mechanism presence, medium for implementation/scaling estimates, medium-low for enforceable C/G restrictions without tested provider. Scores are judgment aids, not measured outcomes. B is selected by explicit owner approval, not arithmetic.

## Adversarial and incremental assessment

- No authority from manifest, declaration, imported helper, endpoint data, source selection or CaseRef. Independent Network/Resolver cases, absent slots, no transfer or discovery/listing/empty-shard acquisition.
- Parallel Cases use separate Process-local capabilities, listeners and automatically allocated ports. Same OS network is not isolated by Process; even loopback-only can reach other local services. Ordinary Network intentionally permits effective host-authorized remote destinations and local listeners. No unsupported sandbox claim.
- Late connect/listen/accept/resolution, partial grant preparation, failure, cancellation, worker/Process termination must retain existing custody and error rules. Explicit observation expiry is separate from original Future cancellation. No forced timeout or new watchdog contract.
- C/G require real endpoint admission, explicit wildcard handling, IPv4/IPv6/mapped-address policy and portable verification. A separate narrow provider may be added later without changing B, Case identity or scheduling. D is an unjustified privileged institution; E grants excess authority; F adds speculative declarative metadata. Future distributed placement and Resolver pool sizing can evolve behind existing host bindings.
- Pay only for explicit authorization and admitted Cases; no mandatory unused network/DNS setup. Shared poller is not shared guest authority. Resolver worker bound can multiply with concurrent grants (100 actively querying Cases could imply 400 workers under current implementation); no benchmark or global pool redesign selected.
- Strongest counterargument: least-authority loopback grant would reduce scope for this consumer. B deliberately chooses ordinary explicit trusted-code grants now; future untrusted workloads can motivate constrained host grants. No foundational rewrite is needed to add such a grant later.
- Same-Actor Tasks suffice in principle for the website fixture; separate Actor via existing TcpAcceptor delegation is optional. Verify actual JVM and Native execution, bounded test cleanup and all five observations with real TCP; no public DNS dependence for numeric fixture, no widened budgets or disabled assertions.

## GITHUB021 invariant and delta audit

| Authority | Result |
|---|---|
| D047, D217, D223-A1 | Preserve authentic independent Network/Resolver, transfer restrictions and explicit acceptor exception, host cache qualifier. |
| D125, D153 | Preserve existing execution requirement/binding, authority-free discovery, inert plan and fresh rematerialization/signature validation. |
| D247-C and D249-A1 | Explicitly extend application-only eligibility to separately authorized external Case environment, not the Tool Process. No change to ordinary grant meaning or other modes. |
| D264 | Preserve sharding, identity, selection and empty shards. |
| D269-F2, D270-D | Preserve exact observation/cancellation distinction, explicit abort and custody. |
| D278-C1 | Explicitly extend optional Case environment with two slots; no authority during declaration, no automatic manifest permissions. |
| D280-P1 | Preserve ordinary read-only fixture contract; no new filesystem policy or change to fixture semantics. |

Owner approved the exact bounded D282-B1 delta, including broad ordinary Network and deferred loopback confinement. No unpresented change to existing invariants is selected. Implementation and applicable whole-document normative reconciliation remain to be verified; if evidence reveals a substantive conflict, return to the owner.

## Acceptance handoff

Allocate one I-family item with one coherent implementation slice. Negative CLI/authority combinations, declaration and helper probes, grant-free listing/empty shards, actual TCP dynamic listener, Resolver-only and Network-only, parallel custody, cancellation/late acquisition, assertion failure and partial preparation cleanup, existing corpus/fixture regressions, JVM and installed Native acceptance, focal checks then check-all and required exhaustive PR CI. Consumer migration remains separate downstream verification of 143 Cases on a published release. No product edits or tests claimed in this decision record.
