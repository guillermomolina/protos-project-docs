# D294-C1-R5-R1 — Standalone Protos Editor distribution and launch

Owner selections: 2026-12-12. Durable evidence publication: 2026-12-13.
Decision: [D294 #1462](https://github.com/guillermomolina/protos/issues/1462).

**Owner-selected amendment; both governance integrations verified on 2026-12-13.
This record supplies the durable ratification evidence for formal D294 closure.**
This is a non-normative decision record, not a shipped application, product
specification or application implementation acceptance. The owner
explicitly authorized bounded direct commit/push of this project-documentation
record on 2026-12-13, including the exception to the human-executor publication
restriction. This is not a standing exception for other repositories or work.

## Revision-bound authority and approval provenance

- Product research baseline and main at publication preparation:
  [506a12257ce8afa541cfd869ef08dd9080b3a2a2](https://github.com/guillermomolina/protos/commit/506a12257ce8afa541cfd869ef08dd9080b3a2a2).
- Application repository baseline and main:
  [921d4dccb6fa92c0cc32f161083bb81bb4176712](https://github.com/guillermomolina/protos-tools/commit/921d4dccb6fa92c0cc32f161083bb81bb4176712);
  repository-specific APL-1.0 and exact source notice are already present.
- Prior project-record main:
  [62b79a36622f52cb60131560b8c89f09cf4abcc1](https://github.com/guillermomolina/protos-project-docs/commit/62b79a36622f52cb60131560b8c89f09cf4abcc1).
- Preserve [R3 selection](../language/D294_C1_R3_EDITOR_CONTRACT_SELECTED_2026_12_10.md),
  [exact R3 contract](../../evidence/D294/D294_C1_R3_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_10.md)
  and [R4 concluding audit](../../evidence/D294/D294_C1_R4_FINAL_NORMATIVE_AND_INVARIANT_AUDIT_2026_12_10.md).
- R5 owner statement: `apruebo D294-C1-R5`; [recorded exact selection](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7658874308).
- [Exact R5-R1 proposal and falsification](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7658986458).
  Owner statement: `apruebo D294-C1-R5-R1`; [recorded exact selection](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7660234885).
- [Post-selection audit and handoff](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7660346011).

I207 [#1463](https://github.com/guillermomolina/protos/issues/1463) and I208
[#1464](https://github.com/guillermomolina/protos/issues/1464) are completed;
I208 merged in [PR #1482](https://github.com/guillermomolina/protos/pull/1482)
at the exact product baseline. Neither their contracts nor I209 are reopened.
Only R3 clauses 4–5 concerning application distribution, launch, provisioning
and governance are amended here.

## Selected amendment

1. The source/text editor is an ordinary application in
   `guillermomolina/protos-tools`, written entirely in Protos, independently
   versioned and released, consuming documented public interfaces only.
   Protos has no dependency on that application repository. Reusable mechanisms
   remain in Core/Standard Library under their existing owners.
2. Use an ordinary package root and the existing public `protos run Main`
   MODULE entry. Ship a consistent `package.toml`, `protos.lock`, application
   source and license, with an identified compatible Protos distribution.
   Initial distribution is a versioned source tree, not a new registry,
   installer, global command or package resolver. The example directory name
   is not an extra public API. Preserve ordinary package preflight and
   SOURCE/MODULE rules.
3. No bundled `protos edit`, Java application wrapper, privileged resolver,
   private library dependency, authority bypass or alternate execution path.
   Package/Test Tool remain exact toolchain components; their contracts are
   unchanged.
4. Host options precede the logical entry; application arguments follow it and
   are consumed through `process.args()`. Guest options cannot mint or assert
   host authority. Filesystem, Entropy, native-library authorization and
   optional clipboard remain independently explicit. The initial MODULE's
   bootstrap slots are private; pass grants to imported application modules
   explicitly. No ambient working-directory grant or implicit authorization
   from package identity.
5. `protos run Main --help` with no host grant options prints application help
   and completes normally after successful ordinary preflight/bootstrap,
   without acquiring Screen/Clipboard or opening documents. Guest help and
   argument validation do not suppress host parsing, package validation or
   explicitly requested grant provisioning. Host errors can precede guest
   execution; no editor-specific CLI recognition. Invalid guest arguments
   use ordinary failure status 1; host CLI usage remains status 2. Clean exit
   0 and fatal errors 1 retain ordinary semantics. D297 owns the exact
   cooperative interrupt mechanism/status contract.
6. Retain one optional relative file operand and the guest `--` delimiter,
   paired explicit clipboard socket/seat, no ambient clipboard detection, and
   the original editing policy. File operands require Filesystem. Save
   admission uses genuine Filesystem and Entropy; actual `publishBytes`
   admission remains the authority for safe publication. An unsupported
   provider or missing profile fails visibly, before entropy/effects as
   specified, without weakening the grant. No public support query, inference
   from provider name/mode or access to private bridges. R5 expressly
   supersedes the bundled incomplete-pair/authority-flag policy and allows
   unused independent host grants. D296 owns the exact general public
   provisioning of the existing host assurance.
7. Screen ownership, editing keys, borrowed editor presentation, one-document
   bounds, byte fidelity, dirty confirmation, conflict/no-clobber publication,
   retained completion/outcome, cleanup and cancellation remain R3/R4. No
   automatic retry, data loss, fallback, forced-termination guarantee, CAS or
   crash-durable namespace claim. Optional system clipboard remains explicit
   and independently scoped; internal clipboard is independent. Retain the
   R3 1 MiB clipboard limit and 1000 ms timeout and other unchanged constraints.
8. Permit official independently maintained ordinary applications without
   permitting alternative first-party packages that replace Core or Standard
   Library. TOOL retains responsibility for official developer-tool/application
   policy; bundled and independent acquisition paths remain distinct.
   Preserve TOOL019 identity; no new family or duplicate editor issue.
   File Manager and Viewer are proposals only. No application framework or
   future application contract is selected.
9. Route missing general public capabilities upstream to D296 #1487 and
   D297 #1488. This decision does not select their option names, exact
   contracts or implementation. No production Java proposal is authorized
   here. Every future such edit requires a pinned equivalent method,
   annotation and behavior in another Truffle language, preferably GraalPy;
   guest primitives long, double and boolean only, no old paths or bypass,
   no issue identifiers in production identifiers or cross-language
   references in production comments.

## GITHUB021 invariant and delta audit

| Previously selected invariant | Disposition |
|---|---|
| C1 ordinary reusable model; borrowed presentation; application owns Screen | Preserved; only application repository and acquisition change. |
| P2 exclusive private stage, old content retained before commitment, no-clobber | Preserved; use delivered I207 verbatim. |
| R1 ordinary access-profile preservation/refusal; exact conflict and outcome | Preserved; no weaker admission, no substitute save. |
| R2 explicit genuine host assurance, not inferred or asserted by guest | Preserved; D296 owns general CLI provisioning gap. |
| R3 clauses 1–3, exact bounds, scalar/grapheme/UTF-8 behavior, receipt | Preserved; I207/I208 delivered. |
| R4 strict default measurement and representability null only | Preserved. |
| R3 bundled application acquisition and driver flags | Expressly superseded by R5 ordinary package and R5-R1 argument split. |
| R3 Save enabled only when bundled host assertion/Entropy pair supplied | Explicit R5 delta: separate ordinary grants, operation checks actual provider/assurance; no public query or weaker publication. |
| R3 help exits 0 before acquisition | Explicit R5-R1 delta: no guest document/Screen/Clipboard acquisition after successful host preparation; host options/preflight may fail first. |
| R3 application usage status 2 and cooperative status 130 | R5/R5-R1 guest usage becomes ordinary failure 1; host usage remains 2; retain cooperative cleanup intent, exact selected interruption/status path delegated to unresolved D297. |
| KISS, Protos-first, no speculative infrastructure, no bypass | Preserved; no Java application code or runtime privilege. |

No new substantive D294 decision was identified in the post-selection delta
review. This does not claim D296/D297 feasibility or ratification.

## Comparative research and trade-offs (GITHUB010)

Primary-source precedents consulted in the R5 research:

- [Deno run](https://docs.deno.com/runtime/run/) and
  [permissions](https://docs.deno.com/runtime/reference/permissions/):
  separate runtime permissions from application arguments; no implicit grant.
- [pipx](https://pipx.pypa.io/latest/index.html): independent application
  lifecycle and isolation; global installer unnecessary for the present case.
- [Cargo install](https://doc.rust-lang.org/cargo/commands/cargo-install.html)
  and [Cargo run](https://doc.rust-lang.org/cargo/commands/cargo-run.html):
  separate distribution and argument forwarding after preparation; no compiler
  or installer subsystem implied for Protos.
- [Wasmtime WASI preopened directories](https://docs.wasmtime.dev/api/wasmtime_wasi/struct.WasiCtxBuilder.html):
  host-selected directory authority independent of guest package identity.
- [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html)
  and [manifests](https://docs.flatpak.org/en/latest/manifests.html):
  separate app/runtime distribution and permission policy; no additional
  sandbox/package platform.
- [Protos Website](https://github.com/guillermomolina/protos-website):
  independent ordinary first-party application precedent, not a substitute
  for the editor's exact terminal and filesystem contracts.

Comparison of surviving options from the publication handoff. Qualitative
scores; high confidence in boundary differences, medium in launch ergonomics
and integration risk until actual validation. A=bundled, B=optional app in
product repository, C=independent direct SOURCE, D=independent ordinary package
(selected), F=defer application. A privileged Java launcher was eliminated by
the application repository's explicit architecture rule.

| Criterion | A | B | C | D | F |
|---|---|---|---|---|---|
| Correctness | 4 known bootstrap | 4 ordinary app possible | 4 source root | 5 exact ordinary package | 2 no app |
| Alignment | 2 privileged acquisition | 3 coupled repo | 5 public source | 5 public package | 4 no invention |
| Proportionality | 2 product coupling | 4 optional | 5 minimal source | 5 existing metadata | 5 no app cost |
| Incremental growth | 2 migration | 3 split later | 4 package conversion | 5 package growth | 2 delayed delivery |
| Future resilience | 2 toolchain coupling | 3 repo coupling | 4 public source | 5 public package | 4 uncommitted |
| Scalability | 2 release coupling | 3 coordination | 4 independent | 5 independent | 2 no application |
| Simplicity | 3 familiar | 3 two roles | 5 simple launch | 4 preflight | 5 no additions |
| Portability | 3 bundled host | 4 ordinary host | 4 ordinary host | 4 ordinary host | 5 no app |
| Resource cost | 3 distribution | 4 optional | 5 only when run | 5 only when run | 5 none |
| Failure/operability | 4 dedicated policy | 3 coordination | 3 no package preflight | 4 exact preflight | 3 unmet use case |
| Deferral/migration | 2 split later | 3 split later | 4 migrate to package | 5 additive distribution | 3 deferred editor |
| Evidence/risk | 4 prior Tool | 4 conventional | 4 current CLI | 4 existing package path | 5 no implementation |
| Total | 33 | 41 | 51 | 56 | 45 |

For the residual help problem, special CLI recognition adds a pet, a wrapper
duplicates preparation and argument policy, and ordinary launch preserves
authority and failure ordering. The last is selected. Deno, Python, Node.js,
Cargo and Go supply analogous argument/host-preparation boundaries; the exact
R5-R1 correction and comparison are preserved in the linked falsification.
The strongest objection is package ergonomics: launching from the package
root, preparing an exact lock and selecting explicit grants is less convenient
than a globally installed command. The alternative's bootstrap coupling and
duplicate policy are worse for this initial application. Future installers or
launcher conveniences can be added independently without rewriting the editor
or weakening authority. No speculative framework, registry, installer or
global launcher is justified. Independent instances keep separate Process
and Screen custody; no global editor service or shared mutable document state.
Future GUI, providers and larger private model representations can compose
with the same public boundary. The selected initial scope does not promise
portable save or forced termination cleanup.

## Revision-bound normative and implementation review

The prior R4 audit remains the baseline for unchanged contracts; the narrowed
R5 audit compares that baseline against the verified product SHA, rereads
launch/authority sections and inspects affected normative deltas. This is not
a fresh whole-line reread of every unrelated Core/concurrency specification.

- `spec/semantics/MODULES.md`: unchanged blob
  `dbdf066ba3ba01361d368be75be977ea2840bce5`; ordinary MODULE/private
  initializer, cache-before-execute, explicit self and relative SOURCE
  imports, no special entry identity or implicit grant inheritance.
  `std:runtime.info()` reports implementation identity without authority.
- `spec/io/PROCESS_IO.md`: blob `216ea8c4f9165f4a9ab050eabbc8b0e53160972a`,
  sections 22–28 and grant clauses: stable application arguments, separate
  default-off grants and Process custody. Portable default is not reinforced;
  bundled Test Tool exception is not an app privilege. Section 28 leaves a
  signal contract open and rejects arbitrary guest code in a signal handler.
- `spec/io/FILESYSTEM.md`: blob `9579f1f62d1841127fb219ec33825eb0d9a16a24`;
  sections 20.1 and 20.5, 23-operation surface, delivered bounded read and safe
  publication. Unassured writable capability fails publication before entropy
  or effects. No path/mode/platform inference or portable fallback; retain exact
  stage and namespace operation custody.
- `spec/io/TERMINAL.md`: blob `ed28a8256e28f1a1cde995d4607be9c9c650afa7`;
  module surface, sections 2, 4.4, 5 and 7.2. Inert import, explicit controlling
  terminal, RootActor, no stdout/ANSI fallback, editing keys and R4 measurement.
- `spec/ui/WIDGETS.md`: blob `7bceb6629bce41181d9b18058d46c15c73e6fd4a`;
  exports, regional policy and sections 10–12. Borrowed editorOn and exact
  receiver-local editor/history; no hidden Screen operations.
- `spec/semantics/VALUES_AND_COLLECTIONS.md`: blob
  `f7ec94226bc27a5b48e6d49d0ca72805b8aa3b23`; new grapheme boundaries
  section preserves scalar String semantics and inert pure module.
- Unchanged relative to R4: `spec/io/IO_CORE.md`, `BYTE_IO.md`, `TEXT_IO.md`,
  `ENTROPY.md`, `CLIPBOARD.md`, `spec/semantics/FFI.md`,
  `SOURCE_ANALYSIS.md`, `ERRORS.md`, `EXECUTION_AND_CONTROL.md`,
  `spec/concurrency/FUTURES_AND_TASKS.md`, `ACTORS.md`,
  `PARALLEL_EXECUTION.md` (exact blob equality checked).
- `docs/guide/tools/package-tool.md`, `docs/guide/tools/README.md` and
  `docs/guide/tools/cli.md`: actual ordinary package route, lock requirement,
  no public lock/install/publish command, distinction from toolchain
  bootstrap, ordinary grants before entry.
- `ProtosCli.java`, `ProtosPackageRunDriver.java`,
  `ProtosWorkspacePackageApplicationExecution.java`: final application
  authority distinct from preflight. Existing ordinary outcome mapping is
  completed=0, failed/cancelled=1. Application help cannot preempt host
  preparation. Test Tool interruption is private.
- `ProtosStandaloneHostedExecution.java`: existing assured reinforced grant
  factory; no current ordinary CLI path to assert that guarantee. No new
  provider justified.
- `protos/tools/package/ResolutionInput.protos`, `ResolutionRoot.protos`,
  `LockFile.protos`: canonical resolution-input text and SHA-256. Independently
  calculated the digest for the existing dependency-free pricing example's
  manifest (root, 1.0.0, no compatibility declaration) from the exact three
  LF-terminated lines shown below:

  ```text
  protos-resolution-input-v1
  language "0.1"
  manifest root "root" "1.0.0" compatibility none
  ```

  Result
  `7041a8afff9ffd0879673557d5c88e47b5fa7f577b369165679d8899f382f579`
  matches the checked-in lock. This is an independent calculation, not
  execution of the Package Tool or validation of a future editor package.
  Never reuse that digest for a different manifest.
- Companion `AGENTS.md`, `README.md`, `CONTRIBUTING.md`, `LICENSE.TXT`
  establish public-only application code and the exact source-license notice.

## Implementation routing and required acceptance

- [D296 #1487](https://github.com/guillermomolina/protos/issues/1487):
  [unresolved general publication assurance research scope](../../work/D296/D296_RESEARCH_SCOPE.md).
- [D297 #1488](https://github.com/guillermomolina/protos/issues/1488):
  [unresolved general cooperative interruption research scope](../../work/D297/D297_RESEARCH_SCOPE.md).
- [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465):
  [standalone editor implementation scope](../../work/TOOL019/TOOL019_STANDALONE_EDITOR_SCOPE.md).
  Existing identity retained; full acceptance needs actual delivery of both
  general capabilities, not their design approval alone. I209 is independent.

Allocate the necessary I-family implementation work only after the respective
exact general design is selected/ratified. Normative reconciliation is part of
each owning I issue alongside implementation, affected spec changelog fragment,
tests, public guide/CLI help, relevant tutorials/examples and implementation
changelog; no separate normative issue. TOOL019 owns application code, package,
distribution and application documentation/tutorials/examples/acceptance,
not upstream runtime mechanisms.

Required future acceptance includes missing/unused grants, unsupported portable
or unassured reinforced publication, absent/occupied/conflicting target,
interrupted wait before/after commitment, cleanup failure, explicit dirty
confirmation, tiny/resized terminal, optional clipboard, exact bytes and
Unicode, invalid guest arguments, host failure preceding help, package-lock
mismatch, incompatible runtime, real PTY restoration, JVM and rebuilt Native.
Forced termination is not a graceful cleanup guarantee. Large documents,
recovery, multiple documents/views, GUI, richer distribution, external
dependencies and other applications remain deferred.

## Historical pre-integration handoff (2026-12-13)

At the original evidence publication, product and companion main matched the
research baselines above. The following preserves the then-pending handoff;
the subsequent integrated-governance checkpoint below supersedes it.

- In Protos, reconcile root `AGENTS.md` first-party paragraph and TOOL routing
  row, `AGENTS.work/TOOL.md` scope and boundaries, and
  `docs/guide/tools/README.md` independent application distinction. Include
  an implementation changelog fragment if required by the governance impact
  rule. No source, spec, version or license change needed for R5/R5-R1 itself.
- In Protos Tools, reconcile `AGENTS.md` and `README.md`: approved ordinary
  independent application boundary, editor still blocked until prerequisites
  delivered, File Manager/Viewer still proposals. No application source or
  metadata before authorized implementation.
- Product/companion edits must be human-executed and integrated through their
  normal PR paths; the owner's current direct publication exception concerns
  project-docs only. Record exact integrated revisions and validation once
  observed. Do not silently change the unrelated conflicting direct-publication
  wording in the repositories' AGENTS files.
- Project intake/routing evidence:
  [D296](https://github.com/guillermomolina/protos/actions/runs/49019993084/job/150779069514),
  [D297](https://github.com/guillermomolina/protos/actions/runs/49020032281/job/150779207402),
  [TOOL019](https://github.com/guillermomolina/protos/actions/runs/49020384818/job/150780348203).
  D294 previous in-progress synchronization
  [failed](https://github.com/guillermomolina/protos/actions/runs/49020381381/job/150780337110)
  due to absent priority; the
  [Ready synchronization](https://github.com/guillermomolina/protos/actions/runs/49028724853/job/150807369336)
  verified intake PASS, Ready and unchanged unset priority. Work queue view
  unavailable to the token. No priority/assignee invented.
- Native TOOL019 direct blocker reconciliation is verified on 2026-12-13.
  The live blocked-by GET after the evidence publication returned exactly
  open Issues #1462 (D294), #1487 (D296) and #1488 (D297). The earlier empty
  GET is historical; no dependency mutation was performed by the agent.
  No native parent intended. Register the applicable delivery successors
  when allocated, without duplicating transitive edges or treating design
  closure as implementation delivery.
- No product/companion publication, application build, test, PTY execution
  or validation of a checkout is claimed here. The exact project-docs commit
  and readback results must be recorded in the Issue after publication.
  Literal local `git diff --check` and product/companion governance validation
  remain unverified unless separately evidenced. Do not describe the decision
  as formally closed before the remaining applicable GITHUB015/GITHUB020 gates.

`DECISION_APPROVAL_PROVENANCE=PASS`; bounded R5/R5-R1 invariant/delta review
completed. The approved decision is being recorded before the remaining
governance integration; full cross-repository closure is pending.

## Integrated governance and final ratification evidence (2026-12-13)

The owner reported the PR integration and authorized direct publication to
project-docs for this bounded closure. Independent GitHub readback establishes
both merges and their exact validated trees. No additional substantive
decision or production implementation is introduced.

| Repository | Integrated revision and PR | Validated PR head | Git tree |
|---|---|---|---|
| Protos | [8516a4c508730336caf23ace2ef52a5a73dd11af](https://github.com/guillermomolina/protos/commit/8516a4c508730336caf23ace2ef52a5a73dd11af), [PR #1489](https://github.com/guillermomolina/protos/pull/1489) | e6386ea3229c95a5809d5960556c766a11435eb4 | e246671a592c79f7b43bf029244b15dafcf8dec5 |
| Protos Tools | [1ee3308488c6ed227b5568aa4543bc0c459a8e1f](https://github.com/guillermomolina/protos-tools/commit/1ee3308488c6ed227b5568aa4543bc0c459a8e1f), [PR #1](https://github.com/guillermomolina/protos-tools/pull/1) | 9490d32edc2eeec325c7e232023239cb6c514f92 | 30db86e5766914a59c286eea331ae9d7fb5ee62b |

Protos merged at 04:24:46 UTC and Protos Tools at 04:25:12 UTC on
2026-12-13. Both merge revisions were main heads at verification, and
each merged Git tree equals its tested PR head tree.

### Validation and cross-references

- Protos [exhaustive CI run 49065506146](https://github.com/guillermomolina/protos/actions/runs/49065506146):
  all 31 reported check runs completed successfully, including the mandatory
  [protos-pr-exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/49065506146/job/150929609401),
  Java, Protos Core and library suites, compilerability, Native and JVM/Native
  external interoperability. This is remote CI evidence, not a claim that the
  coordinating agent ran local tests.
- Protos Tools [repository-hygiene check](https://github.com/guillermomolina/protos-tools/actions/runs/49065538675/job/150926865179)
  completed successfully. This includes the repository's required-file and
  PR-diff whitespace validation; it does not establish application behavior.
- Exact integrated files reread:
  [root policy](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/AGENTS.md),
  [TOOL policy](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/AGENTS.work/TOOL.md),
  [tools guide](https://github.com/guillermomolina/protos/blob/8516a4c508730336caf23ace2ef52a5a73dd11af/docs/guide/tools/README.md),
  [application policy](https://github.com/guillermomolina/protos-tools/blob/1ee3308488c6ed227b5568aa4543bc0c459a8e1f/AGENTS.md),
  [application README](https://github.com/guillermomolina/protos-tools/blob/1ee3308488c6ed227b5568aa4543bc0c459a8e1f/README.md).
  The README references the exact prior durable decision revision
  [c5f775f40096c581814c55bae01a5f7fad726a52](https://github.com/guillermomolina/protos-project-docs/commit/c5f775f40096c581814c55bae01a5f7fad726a52).
  Both PRs reference D294 #1462; the guide references TOOL019.
- Only three Markdown files in Protos and two Markdown files in Protos Tools
  changed. Ordinary Protos-first orchestration, exact bundled acquisition,
  public-only standalone applications, no runtime dependency on applications,
  explicit authority, upstream ownership and corrected launch Markdown are
  retained. No Java, Protos sources, normative specification, version, license,
  or executable application artifact changed. No implementation or specification
  changelog fragment was added for this documentation/governance-only slice;
  no version bump or tutorial/example application implementation is claimed.
- The previous R5/R5-R1 provenance and GITHUB021 audit were reread against
  the merged scope; the governance changes introduce no additional semantic
  delta. I207 and I208 remain completed. I209 remains independent and ready.

### Remaining work and closure boundary

D294's selected application distribution and governance scope is complete.
D296 #1487 and D297 #1488 remain independent unresolved design work.
TOOL019 #1465 is still blocked on their actual general capability delivery,
including subsequent I-family implementations when approved. No editor
release, application acceptance, new CLI option, or interrupt policy is
selected by this checkpoint. The verified native dependency graph before
D294 closure contained #1462, #1487 and #1488; retain the completed D294 edge
as history and register the applicable delivery successors when allocated.
No separate normative Issue. Each owning I implementation includes its
normative reconciliation, tests, documentation/tutorials/examples and
applicable changelog fragments.

The prior audit and this integration checkpoint provide the required durable
decision evidence. The exact publication SHA, readback, live Issue/Project
verification and final closure comment are recorded in the owning Issue after
publication. Static added-line whitespace and conflict-marker checks and
reference verification are used for the bounded direct project-docs edit;
a literal local checkout git diff --check has not been run by the agent.
No application build or tests have been claimed.

## Subsequent owner clarification (2026-12-13)

The owner approved ordinary repository-local shell launch scripts in
`protos-tools/bin/`, specifically `bin/protos-editor`. This clarifies the
launch-convenience boundary of clauses 2–4: a shell script that invokes the
existing public package entry with explicit host grants is not an alternate
execution path. No new installer, global registration, runtime privilege,
Java wrapper, guest authority, public API or work identity is selected.
The ordinary package and all R3/R4 safety contracts remain authoritative.
The detailed current grant policy and Native-only application acceptance
routing are maintained in the [TOOL019 scope](../../work/TOOL019/TOOL019_STANDALONE_EDITOR_SCOPE.md).
Historical selection and integration evidence above is retained unchanged.
The companion working-tree policy and launcher integration remain subject to
maintainer validation and publication; this record is not release evidence.
