# D294-C1-R3 — Owner-selected Protos-first Editor Tool contract

Date: 2026-12-10
Decision: [D294 #1462](https://github.com/guillermomolina/protos/issues/1462)
Product research revision: [`4617718b1758aa02b80eb490252598a1702bf9d5`](https://github.com/guillermomolina/protos/commit/4617718b1758aa02b80eb490252598a1702bf9d5)

**Status: R3 and the R4 residual delta owner-selected; concluding design
review recorded. Governed formal closure/implementation delivery separate.** Durable non-normative decision record, not product
specification, implementation acceptance or completed GITHUB015 closure.
The owner expressly authorized bounded publication to this repository.

## Exact selection and scope

The owner selected [D294-C1-R3](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7586379230), clauses 1–5, without additional
semantic deltas. The complete candidate and approval chain are retained in
[revision-coupled evidence](../../evidence/D294/D294_C1_R3_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_10.md).

- **D294-C1**: owner stated `apruebo D294-C1`; [agent-recorded provenance](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7585321379).
- **D294-P2**: owner stated `apruebo D294-C1-P2`; [agent-recorded provenance](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7585538670).
- **D294-P2-R1**: owner stated `apruebo, D294-C1-P2-R1`; [agent-recorded provenance](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7586023015).
- **D294-P2-R2**: owner stated `ok acepto D294-C1-P2-R2`; [agent-recorded provenance](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7586242457).
- **D294-C1-R3**: owner stated `apruebo D294-C1-R3`; [agent-recorded provenance](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7586609084).

The explicit KISS constraint retains one ordinary editing model, a single
grapheme-boundary operation, one borrowed regional presentation, two bounded
filesystem-library operations and one bundled Tool event loop. No new Core
family, scheduler, metadata administration, framework, implicit authority,
fallback or extra Actor. Reuse canonical source highlighting and optional
explicit Wayland clipboard. One UTF-8 document, bounded history, literal
search/replace, navigation and explicit dirty-state confirmation.

## Invariant and delta review (GITHUB021)

| Invariant | Disposition |
|---|---|
| C1 reusable editor and separate presentation/persistence | Retained |
| P2 private staging, original preservation before commit, atomic live publication and exclusive new target | Retained |
| R1 verified access profile or refusal, conflict and publication/cleanup distinction | Retained |
| R2 explicit host guarantee for ordinary access profile | Only approved change to R1 proof/admission boundary; no confinement downgrade |
| KISS / Protos-first | Retained; representation private |
| D041/D042, D276, D280, D293, scalar String and existing Future semantics | Intended unchanged; exact transversal normative audit remains required |

R3 explicitly selects names, bounds, cursor/selection semantics, receipt
outcome, CLI opt-in and application behavior. No general CAS, namespace
crash durability, arbitrary hostile writer exclusion, universal metadata
replication or portable provider support is claimed.

## Implementation routing

Independent implementation scopes: (1) safe filesystem publication and
bounded read; (2) shared grapheme segmentation, editor model and terminal
presentation; (3) official bundled Editor Tool. The first two may proceed
independently after the design closure gate, subject to I206 for the second's
shared presentation changes. The Tool consumes both. Initial reinforced Linux
route does not depend on I194 portable application grants.

Each implementation owner includes normative reconciliation (canonical owners
and pending spec changelog fragment), product tests, public API guide,
tutorials and examples; no separate normative-only issue. No production Java
change without pinned equivalent method, annotation and behavior in another
Truffle language, preferably GraalPy; guest primitives long/double/boolean,
no bypass or old path. Provider/CLI edit-by-edit feasibility is an
implementation gate, not established by this record.

## Closure limits

Research inspected the filesystem, terminal, UI, text, source analysis,
clipboard, Process and relevant Future/IO clauses. The preceding
investigation explicitly did not complete the entire transversal normative
audit. That limitation remains visible; this record must not be used to
declare GITHUB015 complete or release dependent work prematurely. No builds,
tests, product code/spec edits, or product publication performed.

## Subsequent audit checkpoint

The [R4 falsification record](../../evidence/D294/D294_C1_R4_SCREEN_REPRESENTABILITY_FALSIFICATION_2026_12_10.md) explicitly
reopens only the R3 clause 2 representability-error discrimination. R3
remains owner-selected; R4 is a proposal awaiting exact approval. No
implementation release or formal closure is asserted.

## Owner-selected R4 and concluding design audit

The owner explicitly approved [R4](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7587645548) after the
[exact proposed delta](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7587460917). It supersedes only the R3 clause 2
external Error discrimination: `screen.textWidth(text, allowUnsupported: false)`
retains strict default behavior; true returns null only for actual
representability refusal, while operational failures propagate. All other
R3 and earlier invariants remain selected. See the [final design audit](../../evidence/D294/D294_C1_R4_FINAL_NORMATIVE_AND_INVARIANT_AUDIT_2026_12_10.md)
for normative interactions, comparative scoring, provenance and remaining
implementation/coordination gates. No further substantive design decision
identified; formal Issue closure/implementation release subject to GITHUB015.
