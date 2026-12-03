# D273-C2-R1 — Research and owner approval evidence

Date: 2026-12-03. Snapshot of the decision packet accepted by the owner; not normative semantics or executable validation evidence.

## Source and motivation

- [D273 #1256](https://github.com/guillermomolina/protos/issues/1256) reports WEB016 complete-page failure at Site/Render.protos:39 using installed Native 0.4.266-SNAPSHOT ([e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8](https://github.com/guillermomolina/protos/commit/e7d6cb355f7a3b418f7aafb86e250ceb802cf6c8)). It is a design gap, not a bug under the existing contract.
- Product research baseline [11e7b764597fa7387bc9297fe96efaa2db419342](https://github.com/guillermomolina/protos/tree/11e7b764597fa7387bc9297fe96efaa2db419342). Read root AGENTS, DESIGN, REFERENCE, spec/AGENTS, protos/AGENTS and complete HTML.md; inspected HTML Rules, Links, Nodes, Serializer, Escape, Limits, module, guide and focal construction/security/URI/serialization/limits/import-surface cases. Rules.traverse is shared by validate and prepare; Links.admit uses std:uri. Existing B013 is closed; do not reopen D267/I179.
- Website baseline [67d8e311452b98fa997d738cf5852c312e539e01](https://github.com/guillermomolina/protos-website/tree/67d8e311452b98fa997d738cf5852c312e539e01); [index.astro lines 41–83](https://github.com/guillermomolina/protos-website/blob/67d8e311452b98fa997d738cf5852c312e539e01/src/pages/index.astro#L41-L83) establishes nine Open Graph and five Twitter metadata fields. canonical-domain.test.mjs checks canonical origin; live.astro and astro.config.mjs inspected for context. Local unpublished WEB016 source unavailable; failure is maintainer-reported through [WEB016 checkpoint](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7353949689).

## GITHUB010 comparison retained from the approved proposal

External research references: [WHATWG meta](https://html.spec.whatwg.org/multipage/semantics.html#the-meta-element) distinguishes metadata and active directives; [Open Graph](https://ogp.me/) defines core fields, structured image properties and order; [RDFa initial context](https://www.w3.org/2011/rdfa-context/rdfa-1.1) supplies og prefix; [Next.js metadata](https://nextjs.org/docs/app/api-reference/functions/generate-metadata) illustrates higher-level metadata generation; [Astro syntax](https://docs.astro.build/en/reference/astro-syntax/) illustrates template attribute flexibility and raw-markup boundary; [Rails TagHelper](https://api.rubyonrails.org/classes/ActionView/Helpers/TagHelper.html) illustrates general tag construction/escape; [Go x/net/html](https://pkg.go.dev/golang.org/x/net/html) separates tree and serialization; [Go html/template](https://pkg.go.dev/html/template) distinguishes contextual URL/text handling; [OWASP Java HTML Sanitizer](https://owasp.org/www-project-java-html-sanitizer/) illustrates closed admission policies. Historical official Twitter Cards technical documentation could not be fully recovered in the research; the accepted proposal uses the actual website fields, contemporary implementation references and reported X HTTPS policy, not historical platform length limits. No live crawler compatibility claim. No Truffle-specific implementation research is required for this ordinary-library-only change.

Candidates: C0 status quo/deferral (fails WEB016); C1 closed names with text-only content (fails URI semantic admission); C2 closed names with contextual values (selected); C3 wildcard prefixes (unknown semantics and difficult later restriction); C4 specialized API atop C2 (unnecessary public abstraction); C5 configurable policies (speculative complexity and weaker fixed contract). Dynamic raw String markup rejected outright. Scores below preserve the comparative matrix in the owner-approved proposal; higher is better. Architectural confidence high, implementation cost/external consumer compatibility confidence medium; no measured performance claim.

| Dimension | C0 | C1 | C2 | C3 | C4 | C5 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Correctness/invariants | 2 | 3 | 5 | 2 | 5 | 2 |
| Protos alignment | 3 | 4 | 5 | 3 | 3 | 2 |
| Present proportionality | 1 | 4 | 5 | 4 | 2 | 1 |
| Incremental growth | 3 | 4 | 5 | 2 | 4 | 3 |
| Future options | 3 | 3 | 5 | 2 | 4 | 3 |
| Scalability | 5 | 5 | 5 | 5 | 4 | 3 |
| Simplicity | 5 | 5 | 4 | 4 | 3 | 1 |
| Portability | 5 | 5 | 5 | 5 | 5 | 5 |
| Runtime/resource cost | 5 | 5 | 4 | 5 | 4 | 2 |
| Failure/operability | 4 | 2 | 5 | 2 | 5 | 2 |
| Migration/reversibility | 2 | 3 | 5 | 2 | 3 | 2 |
| Evidence maturity | 5 | 4 | 4 | 3 | 4 | 3 |

C2 adds local checks and a small closed vocabulary, not a second traversal, cache, shared mutable state or runtime layer. C0 avoids costs but blocks migration; C1 avoids checks but permits inadmissible URI content; C3 trades small present cost for future compatibility risk; C4 duplicates expressive ordinary Closures; C5 imposes policy dispatch, maintenance and semantic variability. New social fields can be added later without a foundational rewrite. Strongest counterargument: adding new properties requires library changes. This is intentionally consistent with D267's bounded admission. No cost/benchmark measurements were run.

## GITHUB021 and approval

The exact [selected contract](../../decisions/language/D273_C2_R1_SAFE_SOCIAL_METADATA_SELECTED_2026_12_03.md) is the approved delta. Owner's active-interaction statement: "Apruebo D273-C2-R1 exactamente según la propuesta. Registra la decisión y crea el issue I correspondiente según AGENTS.md." [Issue approval comment](https://github.com/guillermomolina/protos/issues/1256#issuecomment-7371757596) records reported provenance. DECISION_APPROVAL_PROVENANCE=PASS.

Compared with the exact ratified [D267-C1-R1](../../decisions/language/D267_C1_R1_STRUCTURED_HTML_EXACT_CONTRACT_SELECTED_2026_11_28.md): ordinary library, unchanged exports and node shape, shallow freeze, bounded vocabulary, shared construction/render validation, one serializer and escape kernel, existing URI parser, no raw/trusted Strings, no authority or hidden I/O, deterministic output/order, errors/limits, ordinary composition, no Java/Core change, independent Markdown/XML all preserved. The sole deliberate observable expansion is meta attribute combinations, closed social selectors and contextual rules; no previously admitted values intentionally narrowed. Additional HTTP/HTTPS and HTTPS-only absolute requirements apply only to new fields. No implicit global policy, document completeness, normalization, deduplication or numeric conversion. DECISION_INVARIANT_CONSISTENCY=PASS.

Counterexamples for I192: active attributes, mixed selectors, unknown/case variants, relative/unsafe URLs, credentials, encoded path ambiguities, controls, decimal zero/leading zero/non-String, player/app, forged mutable nodes, hostile delimiter text, repeated images, exact resource accounting and failed render. Existing unaffected URI and metadata behavior remains regression coverage.

I192 [#1258](https://github.com/guillermomolina/protos/issues/1258) was allocated after checking current Issue history and durable paths/registries; post-create search returned one exact identifier. Independent top-level work, no native parent, priority or assignee inferred. The owner separately authorized direct documentation publication in this task. Product normative publication and implementation remain I192 acceptance, not this decision record. No product files modified, tests/builds/benchmarks executed or Native/crawler/website deployment validated.
