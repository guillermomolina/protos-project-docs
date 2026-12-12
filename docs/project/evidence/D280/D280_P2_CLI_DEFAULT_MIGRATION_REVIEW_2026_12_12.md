# D280-P2 — Filesystem CLI default and migration review

Date: 2026-12-12. **PROPOSAL — NOT RATIFIED.** This is non-normative evidence for [D280 #1374](https://github.com/guillermomolina/protos/issues/1374) and [I194 #1375](https://github.com/guillermomolina/protos/issues/1375), not implementation authorization.

## Scope and evidence baseline

The owner requested that ordinary portable Filesystem authorization be the default and that users need select reinforced confinement only when desired. The owner authorized reopening the decision, Issue coordination and bounded project-record publication. The exact default migration below has not yet been explicitly approved.

Product inspection baseline: [dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6](https://github.com/guillermomolina/protos/commit/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6). The current CLI guide documents the existing reinforced-only option, Linux x86_64, Landlock ABI >= 3, openat2, fail-closed startup and no fallback. It does not document a shipped portable application option. The current normative FILESYSTEM.md already admits ordinary controlled namespaces following I193. I193 is integrated and closed; I194 remains the writable application implementation owner. I207 safe publication requires its separate explicit immutable host assurance, not merely a writable or reinforced CLI grant.

Revision-bound product references:
- [CLI guide, lines 279–374](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/docs/guide/tools/cli.md#L279-L374).
- [FILESYSTEM.md §20.1](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/spec/io/FILESYSTEM.md#L307-L332), §20.5 including bounded reads and safe publication.
- [PROCESS_IO.md §§22, embedding grant/base](https://github.com/guillermomolina/protos/blob/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6/spec/io/PROCESS_IO.md#L62-L74).
- [D280-P1 ratification](../../decisions/language/D280_P1_PORTABLE_FILESYSTEM_AUTHORITY_RATIFIED_2026_12_07.md) and [P1 comparative evidence](D280_P1_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md).
- [D248-B original CLI contract](../../decisions/tooling/D248_EXPLICIT_CONFINED_FILESYSTEM_CLI_RATIFIED.md).
- [I193 publication and acceptance](../I193/I193_PORTABLE_FIXTURE_PUBLICATION_2026_12_07.md); [I207 publication](https://github.com/guillermomolina/protos/issues/1463).

## Exact proposed contract — P2

1. Retain one application-only authorization: `--allow-filesystem=<dir>`. In the new contract, its default is `portable` on every supported host. Add one orthogonal option, `--filesystem-mode=portable|reinforced`. Explicit portable and omitted mode select the same provider. Explicit reinforced selects the existing stronger provider and never falls back to portable. No OS-dependent automatic selection, guest-visible mode, global policy, new backend architecture or ambient authority. The not-yet-documented P1 alternate flag `--allow-filesystem-portable` is not introduced; confirm its absence from actual supported CLI code and tests before removal of any compatibility assumption.
2. Exactly one grant and at most one mode; option order is independent in the existing pre-entry region. Missing, empty, duplicate or unknown mode, mode without a grant, and ineligible Tool commands are usage errors (exit 2). Preserve exact post-entry argument forwarding. Apply to direct source, eval, REPL, run, debug and service routes; no automatic inheritance or new fixture option. Provisioning failure is exit 1 before guest evaluation (including no debug-ready signal on failure). Keep no grant/no binding semantics.
3. Preserve P1 ordinary namespace preconditions, explicit host authorization through the directory flag and documented default, exact Path component mapping, rejection of unsafe static indirections, stable resource identity, ordinary concurrent operations, exclusive creation, atomic replacement, metadata absence/failure distinction, cancellation, commitment, custody, revocation and no provider bypass. The host remains responsible for controlled topology. Explicit reinforced retains its existing platform checks and restrictions; no change to PLAT085's scope. Neither mode implies whole-process sandboxing or I207 publication assurance.
4. Proposed direct migration in the first public portable-default release, only after applicable provider validation: document it prominently as a **breaking change to confinement guarantees**, including release notes, CLI help and examples; update all first-party examples or deployment commands that require reinforced behavior to explicit reinforced. In that first public release cycle, an omitted mode with a Filesystem grant emits one clear pre-execution warning to the CLI diagnostic stream (never protocol stdout), identifying the new default, host responsibility and how to retain reinforced confinement. No prompt, no persisted migration state, no extra runtime mechanism. Explicit modes do not emit this migration warning. The warning can end after that public release cycle; the documentation and migration notice remain. Update automated deployments before upgrade. This is an intentional compatibility change, not security-equivalent; unattended upgrades or skipped notices may still change guarantees. Do not claim that a warning proves operator consent or eliminates that risk. A staged migration is the conservative alternative if the owner does not accept this residual risk.
5. Keep existing host API entry points, embedding Context policy, read-only fixture contract and package/source resolution unchanged. I194 owns normative reconciliation, docs, reusable ordinary writable provisioning and CLI implementation together. No automatic support claim for Windows/macOS or Native distribution availability. Existing I207 provider-specific safe publication refusal remains fail-closed in both ordinary and unassured reinforced cases.

## Comparative research — bounded CLI/default delta (GITHUB010)

The broader provider/Truffle/OS analysis remains in P1 evidence; this review does not select a new provider mechanism or infer Java method equivalence. Five primary-documentation systems across three approaches were checked on 2026-12-12:

| System | Relevant policy and distinction |
| --- | --- |
| [Deno permissions](https://docs.deno.com/runtime/reference/permissions/) | Runtime file read/write authority is opt-in and path-scoped. Its link and import rules differ from Protos; do not copy them or equate guarantees. |
| [Node.js permissions](https://nodejs.org/api/permissions.html) | Optional runtime permission model expressly addresses trusted-code mistakes, not hostile-code isolation. Useful precedent for clearly documented weaker threat model, not for relaxing Protos authority invariants. |
| [Wasmtime WASI context](https://docs.wasmtime.dev/api/wasmtime_wasi/struct.WasiCtxBuilder.html) | Preopened directory handles and permissions separate host authorization from guest operations. Host/provider capabilities remain distinct from CLI spelling. |
| [Docker seccomp](https://docs.docker.com/engine/security/seccomp/) | Kernel-backed policy selected independently from application resources; default protective profile and explicit overrides illustrate why changing a security default matters. |
| [Flatpak sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html) | Restricted host access by default, explicit resource grants and independent OS sandbox policies. A resource grant does not itself describe the entire isolation boundary. |

These are comparisons of authority/default selection, not equivalence proofs for race-free host directory selection. Prior P1 surveyed GraalPy, GraalWasm, Espresso, GraalJS, TruffleRuby, Sulong, SimpleLanguage, Pkl and host systems. Reuse that pinned evidence for unchanged mechanisms; every production Java change still needs its own pinned method/annotation/behavior correspondence, preferably GraalPy.

### Alternatives

A — retain P1 two authorization flags (or defer migration). B — one grant plus mode, retain reinforced default indefinitely. C — one grant plus mode, portable default in first integrated public release with the migration measures above. D — staged migration: publish explicit modes while retaining reinforced default and warning, then intentionally change default in a later release. E — auto-select reinforced when available, otherwise portable: rejected before scoring because identical invocation changes guarantees with deployment and may silently weaken the requested policy.

Scores 1–5, comparative qualitative judgments, medium confidence unless noted. Each cell states the basis; scores do not override the security red flag.

| Criterion | A | B | C | D |
| --- | --- | --- | --- | --- |
| Correctness/invariants | 5 old guarantee | 5 old guarantee | 3 breaking default | 4 prior notice |
| Protos alignment | 3 conflated options | 4 orthogonal | 5 orthogonal ordinary default | 5 same final model |
| Present proportionality | 3 duplicate grant spelling | 4 extra flag on ordinary hosts | 5 ordinary use simple | 3 extra release phase |
| Incremental growth | 4 provider choices | 5 modes compose | 5 modes compose | 5 same end state |
| Future resilience | 4 technology-neutral | 5 technology-neutral | 5 technology-neutral | 5 technology-neutral |
| Scalability | 5 no shared state | 5 no shared state | 5 no shared state | 5 no shared state |
| Conceptual simplicity | 3 dual authorization names | 4 distinct responsibilities | 5 one normal grant | 4 temporary default transition |
| Portability | 4 explicit portable | 4 extra mode required | 5 consistent default | 4 delayed default |
| Runtime/resource cost | 4 ordinary explicitly available | 4 strong default cost | 5 ordinary default | 4 transitional strong default |
| Failure/operability | 5 old behavior | 5 old behavior | 3 warning may be missed | 4 prior warning, still residual |
| Migration/reversibility | 5 old invocation retained | 5 old invocation retained | 3 deployment changes required | 4 migration time, extra publication |
| Evidence maturity/risk | 4 established design | 4 small parser change | 3 default transition untested | 3 two release gates |

C is the recommended bounded candidate for the owner's requested portable default without an extra release prerequisite. D is the safer transition if an extra public release cycle is acceptable. A and B preserve the legacy default but do not deliver the requested ordinary default. E is unacceptable. No score makes C security-equivalent; the exact default and migration risk require express approval. No users are charged runtime resources for an unused grant. Adding another provider later is a separate approved choice, not speculative infrastructure. No new scheduling, ownership or guest state is introduced. If the owner requires uninterrupted old implicit security guarantees for every upgrade, choose A/B instead; neither a warning nor a staged migration guarantees that all operators migrate.

## Invariant/delta and falsification — GITHUB021 checkpoint

| Authority | Disposition |
| --- | --- |
| D248-B and P1 clause 5 | Reopen only legacy unqualified reinforced default, separate portable flag, and deferred default migration. Proposed new default and mode are not yet approved. |
| P1 clauses 1–4 | Preserve guest protocol, ordinary host preconditions, confinement, provider mediation, identity and operation guarantees. |
| P1 clause 5 remaining scope, D247 and D250 | Preserve one root, initial RootActor only, no ambient grant, argument boundaries, service/session lifetime and non-amplification. |
| P1 clauses 6–7, PLAT054/072/073 | Preserve embedding and reinforced backend contracts. No new architecture or weaker fallback. |
| D278/D279/I193 | Preserve read-only fixtures and independent Case custody. No new fixture flag. |
| D294/I207 | Writable mode is not safe-publication assurance; unassured grants refuse publication. |
| D046/D171 | Preserve package/source capture and verify-then-use. |

Counterexamples and required behavior: existing service relying on old implicit reinforced default must migrate explicitly before upgrade; explicit reinforced on unsupported host refuses rather than selecting portable; ordinary namespace with hostile topology is outside the documented host precondition; normal concurrent regular-file operations retain guarantees; unrelated CLI commands and post-entry argument strings do not provision anything; absent authorization does not create resources; a service keeps custody until Process termination; embedding remains governed by actual Context policy; unassured publication fails before effects. Validate malformed/duplicate options, both explicit modes and omitted mode, unsupported provider failures, no grant, mode order, all application routes, debug diagnostic framing, unchanged fixture and reinforced regressions, and migration warning scope. Existing P1 ordinary provider, Java equivalence and platform validation obligations still apply.

## Status and limits

Inspected root AGENTS.md, DESIGN.md, COORDINATION.md, REFERENCE.md (relevant policy sections), spec/AGENTS.md, CLI guide authority section and headings, FILESYSTEM.md §§20.1/20.5 relevant excerpts, PROCESS_IO.md bootstrap and embedding excerpts, the prior D248/D280/I193 records and I207 Issue. This is a targeted default-policy review building on P1's broader research, not a fresh exhaustive whole-document normative or production-source audit. Remaining full affected normative/source review and GITHUB021 final consistency/approval check are gates before ratification and implementation. No production edit, new design authority, code execution, benchmark, tests, platform proof, or release performed. Repository literal git diff --check and native dependency/Project routing verification are not available in the connector workflow and are not claimed. I194 must not implement an unapproved CLI default. Reopen only the default-selection delta, not the whole Filesystem design.
