# D280-P2 — Portable Filesystem default and explicit reinforced confinement

**Status: RATIFIED — 2026-12-12.** Non-normative decision record. Implementation and normative reconciliation belong to I194; no current product behavior change is claimed.

- [D280 #1374](https://github.com/guillermomolina/protos/issues/1374), [I194 #1375](https://github.com/guillermomolina/protos/issues/1375).
- [Exact comparative proposal and migration evidence](https://github.com/guillermomolina/protos-project-docs/blob/d1b77bc97d78d86fca6f4f8780ab8dc1b9673dd2/docs/project/evidence/D280/D280_P2_CLI_DEFAULT_MIGRATION_REVIEW_2026_12_12.md).
- [Previous P1 ratification](D280_P1_PORTABLE_FILESYSTEM_AUTHORITY_RATIFIED_2026_12_07.md).
- Inspected product revision: [dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6](https://github.com/guillermomolina/protos/commit/dca3f309ede4aa12218aa9fedc7cff05b5bcd7e6).
- Owner approval provenance: in the active interaction, the owner answered “joder siiii, venga ya tira” to the explicit question “¿Apruebas D280-P2, incluido el cambio directo del modo por defecto a portable?” after presentation of the three exact CLI forms, direct migration and first-publication-cycle warning. This explicitly approves the proposed C default change and its disclosed security compatibility cost. The owner previously authorized bounded direct commit/push in this project-record repository.

## Selected contract

The five numbered P2 clauses in the revision-bound comparative proposal are selected without extension. Specifically:

```sh
protos run --allow-filesystem=./data app
protos run --allow-filesystem=./data --filesystem-mode=portable app
protos run --allow-filesystem=./data --filesystem-mode=reinforced app
```

The first two select ordinary portable Filesystem; the third requires reinforced confinement. No OS-dependent automatic selection or fallback. The host explicitly grants a single root with the directory option; without a grant no Filesystem binding exists. Mode without grant, duplicate/malformed/unknown options and ineligible commands fail with usage status 2. Preserve pre-entry option parsing and post-entry argument forwarding, application direct/eval/REPL/run/debug/service routes, and startup refusal before guest execution (status 1) if the chosen provider cannot establish its contract. Do not introduce the previous proposed separate portable flag; I194 must verify that it has never shipped before treating it as absent.

Direct migration in the first public portable-default release, after applicable provider validation: prominent breaking-security-contract notice, CLI help and documentation, migration examples, update first-party deployments requiring reinforced to request it explicitly, and one pre-execution warning on the diagnostic stream per unqualified grant during that release cycle. Explicit modes do not emit this warning. No prompt or persisted migration state. Existing unattended invocations may acquire weaker guarantees; this is the explicitly accepted compatibility change, not security equivalence or a guarantee of migration awareness. The old default remains implemented until I194 is integrated.

## Final bounded invariant/delta review (GITHUB021)

| Prior authority | Disposition |
| --- | --- |
| D248-B and P1 clause 5 | Explicitly supersede only the two-flag application selection and unqualified reinforced default; migration consequence disclosed and accepted. |
| P1 clauses 1–4, FILESYSTEM.md §§18, 20.1–20.5 | Preserve the same guest protocol, ordinary controlled-namespace host obligations, exact-component authority, static indirection refusal, identity, atomicity, metadata, cancellation, commitment and revocation. No broader provider authority. |
| PROCESS_IO.md §§22, 23, 26, 28 and service bootstrap; D250 | Preserve initial RootActor-only grant, absent binding, exact argument snapshot, explicit delegation/non-amplification and Process/session lifetime. |
| PLAT054/072/073 and P1 clauses 6–7 | Preserve configured Context authority and reinforced backend/platform checks. No change to embedding host entry points or new backend architecture. |
| D278/D279/I193 | Preserve published read-only fixture contract and per-Case custody. I193 remains completed. |
| D046/D171 | Preserve package/source capture and verification boundaries. |
| D294/I207 | Neither mode grants safe-publication assurance by itself; provider admission and refusal remain unchanged. |
| PLAT085 | Independent research remains unchanged. |

The reopened security-default invariant is the sole substantive changed guarantee; the remaining P1 invariants remain binding. The product CLI guide and normative authority/bootstrapping sections were checked at the product revision above. The five comparative external documentation pages linked in the proposal were retrieved again on 2026-12-12. No new implementation-specific Java correspondence is asserted. The exact concrete production/source and normative reconciliation audit, focal checks, native and platform acceptance remain I194 obligations. This review is bounded to the selection/default policy, not a claim that every provider implementation or every unrelated normative clause has been audited.

## Implementation and coordination

I194 owns the approved CLI change, ordinary writable provider implementation, relevant normative reconciliation, docs/help/examples, migration notice and release-cycle warning, preserving the existing reinforced route. Reuse I193 and existing Truffle infrastructure; no new guest API, fallback, parallel runtime stack or speculative Java machinery. Every production Java change still requires verified method, applicable annotation and equivalent behavior in another Truffle language, preferably GraalPy. Preserve guest long/double/boolean and Protos-first policy.

No code, test, build, native acceptance, product release or literal git diff --check execution is claimed here. Connector-only publication is owner-authorized; exact published record must be reread. Native dependency and Project projection verification remain connector limitations, not semantic blockers. No new decision required to start I194 under P2.
