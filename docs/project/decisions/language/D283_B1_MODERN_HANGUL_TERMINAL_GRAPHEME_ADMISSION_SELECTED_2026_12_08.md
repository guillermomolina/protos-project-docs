# D283-B1 — Bounded modern Hangul grapheme admission for terminal Screen

**Status: OWNER-APPROVED AND IMPLEMENTED, 2026-12-08. Normative publication and bounded acceptance complete.**

Published in [PR #1404](https://github.com/guillermomolina/protos/pull/1404), product revision [`fe734dcfccf33d24d9782f9163dab65be399a61d`](https://github.com/guillermomolina/protos/commit/fe734dcfccf33d24d9782f9163dab65be399a61d). See [I197 implementation and closure evidence](../../evidence/I197/I197_D283_B1_IMPLEMENTATION_AND_CLOSURE_2026_12_08.md) for verified CI and the limits of maintainer-reported visual acceptance. The original selected contract and pre-integration gates below are retained.

This is a non-normative decision record. [D283 #1390](https://github.com/guillermomolina/protos/issues/1390) owns design coordination; observable semantics remain under the product specification. The owner explicitly approved D283-B1 after the exact contract was presented and separately authorized this durable publication.

- [Comparative research, invariant review and owner approval](../../evidence/D283/D283_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md) (initial evidence publication revision [0d85f42b1b61dd504fbcfde22c6e5a2f2dc7e019](https://github.com/guillermomolina/protos-project-docs/commit/0d85f42b1b61dd504fbcfde22c6e5a2f2dc7e019)).
- Product baseline: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d); [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md), sections 4–5.
- Preserve D157 #618, D260 #1154, PLAT078 #1155 and initial LIB032 #1152. D286 #1393 and LIB034 #1389 remain independent; INC001 #994 remains exploratory.

## Exact selected delta

Keep the existing public Screen API and Unicode 17.0.0 default extended grapheme segmentation. Preserve every previously admitted input and its existing admission conditions. Extend the repertoire only to the following modern Hangul syllable forms, when the complete sequence is one extended grapheme cluster:

| Form | Exact scalar domain |
| --- | --- |
| L + V | U+1100–U+1112, then U+1161–U+1175 |
| L + V + T | Same L and V, followed by U+11A8–U+11C2 |
| LV + T | Modern precomposed Hangul LV syllable (U+AC00–U+D7A3, no final consonant; scalar offset from U+AC00 divisible by 28), followed by U+11A8–U+11C2 |

Admission requires all of the following: the first scalar has backend width two; every following scalar has backend width zero; the backend can preserve every original scalar in a single complex cell occupant; and the logical footprint is exactly two columns. Otherwise signal the existing ordinary Error with no partial logical mutation. Do not normalize, compose, truncate, substitute or synthesize text. Do not extend these newly admitted forms with additional marks or admit historical Jamo, fillers or arbitrary L/V/T sequences through this extension.

No other repertoire extension is selected: existing exclusions for unsupported spacing marks, Indic conjuncts, emoji modifiers, variation selectors, regional-indicator sequences, ZWJ sequences, over-capacity clusters, controls and standalone combining marks remain. Existing ambiguous-width policy remains consistent per Screen. A possible existing keycap width issue is unconfirmed and outside this change; no new rejection is authorized.

## Preserved contracts

- No new public methods, Core types, String semantics, normalization, encoding or public grapheme/width API. Input remains one scalar per text event; no aggregation.
- Validate the entire text and all other arguments before logical mutation, including invalid graphemes after the clipping boundary. Clip whole clusters; overwrite either half of a wide cluster by clearing its entire footprint. Preserve logical pending versus physical present separation.
- Preserve exact existing RootActor custody, one active Screen per Protos Process, explicit native authority, no transfer/proxy/fallback, error classifications, resize, close and terminal restoration. No pixel-identical rendering promise.
- Use ordinary Protos over the existing generic FFM/ncursesw backend. No terminal-specific Java infrastructure, C adapter, native provider, second renderer, raw terminal bypass, new dependencies or speculative widget framework. No production Java change anticipated.

## Implementation and integration gates

A single I-family work item owns implementation and normative reconciliation of the affected TERMINAL.md sections, documentation and applicable changelog fragments in the same product integration. Re-check current main and applicable complete normative owners before editing.

Reuse the existing segmentation and cell model. Verify the exact selected repertoire, positive/negative boundaries and width conditions, intact scalar output, atomic admission, clipping/overwrite and lifecycle regressions. Real JVM and installed Native Image PTY acceptance plus representative real terminal emulator evidence are mandatory; PTY bytes alone do not prove cell occupancy. If native storage or representative emulator width falsifies feasibility, stop before integration and obtain a new decision rather than relaxing the contract or swapping backends. Maintainer executes focal checks and check-all, followed by required exhaustive PR CI and merged main. No new tests or product implementation are asserted here.

D283-B1 was selected on exact owner approval. The integration and acceptance outcome is recorded above and in the linked I197 evidence.
