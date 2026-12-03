# D273-C2-R1 — Safe contextual social metadata admission in std:html

Date: 2026-12-03. Owner-selected exact contract, durable non-normative decision record. Normative specification and implementation publication remain I192 work.

- Design: [D273 #1256](https://github.com/guillermomolina/protos/issues/1256).
- Implementation: [I192 #1258](https://github.com/guillermomolina/protos/issues/1258), independent top-level, one slice.
- Consumer: [WEB016 #12](https://github.com/guillermomolina/protos-website/issues/12).
- Inspected PROTOS_REVISION: [11e7b764597fa7387bc9297fe96efaa2db419342](https://github.com/guillermomolina/protos/commit/11e7b764597fa7387bc9297fe96efaa2db419342).
- Predecessor: [D267-C1-R1](D267_C1_R1_STRUCTURED_HTML_EXACT_CONTRACT_SELECTED_2026_11_28.md), normatively published in [HTML.md](https://github.com/guillermomolina/protos/blob/11e7b764597fa7387bc9297fe96efaa2db419342/spec/semantics/HTML.md).
- [Research, approval provenance and invariant evidence](../../evidence/D273/D273_C2_R1_RESEARCH_AND_OWNER_APPROVAL_2026_12_03.md).

## Exact approved candidate

The owner stated in the active interaction: "Apruebo D273-C2-R1 exactamente según la propuesta. Registra la decisión y crea el issue I correspondiente según AGENTS.md." The [coordination comment](https://github.com/guillermomolina/protos/issues/1256#issuecomment-7371757596) reports this provenance; it is not represented as a separately owner-authored GitHub statement. The subsequent owner instruction expressly authorizes this bounded documentation commit/push.

Extend the existing closed vocabulary with contextual content admission. Preserve the public exports, ordinary frozen node/container shape, generic and tag-specific constructor equivalence, shared validation at construction and render, and single serializer/escape kernel. No new public operation, module, package, Core type, grammar, Java production infrastructure, privilege, I/O or configurable policy.

### Meta attributes

Only meta gains the specific String attribute property. Apart from already admitted global attributes, exactly one of these sets is required: charset; name and content; property and content. Existing charset ("utf-8") and existing six names (description, author, viewport, robots, keywords, theme-color) and their content behavior remain unchanged. Reject any other combination, including mixed selectors, missing content, unknown attributes or names. Exact case-sensitive selector comparisons; no trimming, case folding, wildcard prefix or alternate name/property placement. Existing global attributes remain unchanged; property is not global.

| Selector attribute | Exact selector | Content admission |
| --- | --- | --- |
| property | og:title | ordinary String |
| property | og:description | ordinary String |
| property | og:site_name | ordinary String |
| property | og:image:alt | ordinary String |
| property | og:type | exactly website or article |
| property | og:url | absolute HTTP/HTTPS URI |
| property | og:image | absolute HTTP/HTTPS URI |
| property | og:image:width | canonical positive ASCII decimal String |
| property | og:image:height | canonical positive ASCII decimal String |
| name | twitter:card | exactly summary or summary_large_image |
| name | twitter:title | ordinary String |
| name | twitter:description | ordinary String |
| name | twitter:image | absolute HTTPS URI |
| name | twitter:image:alt | ordinary String |

All content values are Strings; no implicit scalar conversion, Closure execution or null substitution. Dimensions match the entire ASCII pattern [1-9][0-9]*; reject zero, leading zeros, signs, whitespace, fractional values, units and non-ASCII digits. No Integer conversion or additional numeric bound. Avoid unnecessary numeric conversion and large allocations ahead of applicable resource checks. No inspection of actual images or platform-specific length constraints.

### URI admission

For og:url and og:image apply all existing HTML section 7 restrictions plus absolute scheme and authority. For twitter:image apply the same absolute restrictions plus HTTPS only. Scheme comparison remains ASCII case-insensitive; preserve exact admitted input spelling. Retain the nonempty ASCII 2048-character limit, HTTP/HTTPS-only scheme policy, conventional DNS host and port rules, rejection of user information, IP/IDN hosts, numeric final labels, controls, backslashes, malformed percent escapes, encoded controls and ambiguous encoded path octets. Reject relative, query-only, fragment-only and protocol-relative references for these three fields. Previously admitted relative references for existing URI attributes stay admissible.

Reuse std:uri and the existing Links admission path; preferably reuse the parsed result instead of parsing again. Do not resolve, normalize, authenticate, fetch or inspect destinations. This is not an SSRF guarantee, DNS policy or crawler policy. No changes to std:uri itself.

### Rendering, order and resources

Ordinary text values are treated as existing String attributes, with the same escaping, Unicode and U+0000 render rejection behavior. Never decode entities or double-process emitted markup. ASCII attribute sorting, double quotes, void-element output and existing context rules are unchanged. Example:

```protos
Html: import("std:html")
Html.render(Html.meta(%{"property": "og:title"; "content": "Protos & \"Objects\""}))
// <meta content="Protos &amp; &quot;Objects&quot;" property="og:title">
```

Preserve child occurrence order including repeated social metadata and image subproperties. No grouping, sorting, deduplication, required-field completeness checks or automatic generation of social metadata across a document. Fragments and DAG occurrences retain normal semantics. Manually assembled compatible nodes are validated again at render; shallow freeze and ownership behavior unchanged.

Preserve all D267 limits (maxOutputBytes 8388608, maxDepth 128, maxNodes 262144, maxWork 33554432, inclusive existing ranges) and logical work formula. No additional units for classification or validation. Invalid combinations/values/URIs signal ordinary Error; resource excess signals fresh HtmlLimitError; no partial returned HTML. Preserve unrelated HTML, Markdown and XML contracts.

### Intentionally deferred

No arbitrary RDFa, prefix/vocab/typeof/resource/datatype, arbitrary og:* or twitter:*, player/app cards, video/audio, extra attribution fields, Schema.org, JSON-LD, social convenience API, policy registry, document validator, raw HTML, sanitizer or URL resolution. Additional fields can later be added by explicit decisions without changing node representation or serializer. Application owns completeness, canonical origin, external destination policy and crawler behavior.

## Normative and implementation handoff

The required design record is published separately from normative product publication. I192 owns reconciliation of HTML.md (especially sections 6.2 and 7), the next live specification changelog revision and implementation together. Expected production files are Rules.protos and Links.protos; preserve existing Nodes/Serializer/Escape/Limits/module behavior, no Java. Update guide and relevant HTML conformance cases. Select focused and final validation according to definitive impact and human-executor discipline; assign moving versions only at final publication. No benchmark rerun requested. Recheck exact current source before editing; any new substantive choice needs approval.

Acceptance includes all 14 original website fields, both enumeration choices, exact shape/type/selector rejection, inherited URI cases and 2048 boundary, decimal cases, Unicode escaping, manually constructed nodes, duplicates/image ordering, complete website-like head, exact limits/work accounting, failure and unchanged export surface. WEB016 separately validates corrected Native page rendering. No product implementation, build, test, public release, crawler acceptance or deployment is claimed by this record.

## Joint normative and implementation publication — 2026-12-03

The selected contract is now normatively published in [HTML.md](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/spec/semantics/HTML.md), specification [0.1.524](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/spec/PROTOS_SPEC_CHANGELOG.md), jointly with [I192 at 8a99648df98cc368301f408614838cfcfafb8ea1](https://github.com/guillermomolina/protos/commit/8a99648df98cc368301f408614838cfcfafb8ea1) (0.4.270-SNAPSHOT). The exact published delta and maintainer validation are recorded in [I192 publication and validation evidence](../../evidence/I192/I192_D273_C2_R1_PUBLICATION_AND_VALIDATION_2026_12_03.md). All local tests and clean diff check are maintainer reports, including the witnessed focal 127/127 HTML PASS; CI, public release, corrected Native website acceptance and deployment are separate. Earlier statements about pending normative/implementation publication are historical. The design is complete and no unrelated invariant is reopened.
