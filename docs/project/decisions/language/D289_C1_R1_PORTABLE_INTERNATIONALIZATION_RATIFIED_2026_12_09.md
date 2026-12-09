# D289-C1-R1 — Ratified explicit portable Protos-first internationalization

Date: 2026-12-09.
Decision: [D289 #1397](https://github.com/guillermomolina/protos/issues/1397).
Reviewed product revision: [e59cdf750d4715aa9e4deb3c14985329fc5653f2](https://github.com/guillermomolina/protos/commit/e59cdf750d4715aa9e4deb3c14985329fc5653f2).

**Owner-approved exact design; design ratified and product implementation integrated.**

The project owner explicitly approved D289-C1-R1 in the active conversation on 2026-12-09 and authorized the final normative review, ratification, durable evidence, Issue updates, and allocation of one I-family implementation Issue. The selected contract is the [immutable exact R1 decision packet](https://github.com/guillermomolina/protos-project-docs/blob/d05430cb1b06b4edcf8005d07db0b9c9c37e21fe/docs/project/evidence/D289/D289_C1_R1_RESIDUAL_DECISION_PACKET_2026_12_09.md) (blob `b531cf9a200cdc31de8d3a1650d3267678cdaedd`), particularly sections 1–7. The earlier C1 approval remains binding; R1 resolves the explicitly deferred choices. See the [final review and approval provenance](../../evidence/D289/D289_C1_R1_FINAL_NORMATIVE_REVIEW_AND_RATIFICATION_2026_12_09.md). This record is non-normative; the selected product contract must be published under spec/ with its implementation.

## Selected boundary

- Four ordinary opt-in modules: `std:i18n/locale` (normalize), `std:i18n/catalog` (Catalog factory), `std:i18n/translator` (Translator factory with translate and translatePlural), and `std:i18n/plural` (category, requiredCategories and dataVersion). Canonical semantic String tags, not a new Locale object/family; exact bounded BCP 47 structural profile and ASCII casing.
- Catalog snapshots of ordinary validated data, exact stable message IDs, frozen normal Maps including nested plural Maps; translators capture a bounded ordered catalog list. First present ID wins, including empty String; missing ID or wrong message kind signals Error, never silent fallback.
- Strict named String-only substitutions under the exact R1 brace grammar; no expression execution, implicit conversion, recursive substitution or destination escaping. Exact scalar-based logical limits and validation/error order in the pinned packet.
- CLDR 49 source commit `96e54b273d2da4ec6fbad350ba19ff23fa24a588`, all 39 cardinal groups and all 227 non-root direct identifiers. Exact nonnegative Integer operands, including BigInteger; mandatory other plus every reachable category; rule resolution in the found catalog's language using the pinned bounded data-parent profile, never message fallback or implicit root/host rules.
- Offline reproducible generated data and Unicode data notices; load only when needed. No Core, production Java, Truffle, FFI, provider, new Prelude binding, ambient locale, application I/O authority, implicit discovery or UI coupling. Existing String, numeric, temporal, serialization, error and isolation contracts remain intact.
- Number/date/time formatting, decimal and ordinal plurals, full aliases and language negotiation, rich message languages, collation, segmentation, normalization, bidi/shaping and translation-file formats remain outside this initial scope.

The review clarifies one non-contractual sentence in the proposal: duplicate/equal keys in a source Map literal are already rejected by D136; a previously updated materialized Map cannot expose earlier overwritten associations. No change to D136 or the admitted snapshot contract is selected. The immutable proposal remains intact as historical approval evidence.

## Implementation handoff

Implementation owner: [I204 #1436](https://github.com/guillermomolina/protos/issues/1436), the independent I-family follow-up in the product repository. That Issue owns all normative reconciliation, ordinary Protos implementation, offline generation and notices, tests, guide/API documentation, tutorials, examples and both pending changelog fragments in the same product change. No separate normative Issue or new architecture decision. Product integration and closure evidence are recorded below. No product file or specification has been edited during ratification; no runtime validation is claimed. Implementation must preserve the exact selected R1 and request a new owner decision only if a substantive new choice actually emerges.

## Product integration (2026-12-09)

[I204 PR #1453](https://github.com/guillermomolina/protos/pull/1453) merged at [`1205b0bb727667c63f6d278424576e8afbaf458b`](https://github.com/guillermomolina/protos/commit/1205b0bb727667c63f6d278424576e8afbaf458b) after [successful exact-candidate CI](https://github.com/guillermomolina/protos/actions/runs/48355056187). The [normative owner](https://github.com/guillermomolina/protos/blob/1205b0bb727667c63f6d278424576e8afbaf458b/spec/semantics/INTERNATIONALIZATION.md) and implementation are published. See [integration and validation evidence](../../evidence/I204/I204_D289_C1_R1_INTERNATIONALIZATION_MERGE_VALIDATION_2026_12_09.md) for precise validation scope and limits. The selected decision is unchanged.
