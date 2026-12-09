# D289-C1-R1 — Exact initial internationalization contract proposal

Date: 2026-12-09.
Live owner: [D289 #1397](https://github.com/guillermomolina/protos/issues/1397).
PROTOS_REVISION: `e59cdf750d4715aa9e4deb3c14985329fc5653f2`.
Prior owner direction approval: [D289-C1 checkpoint](https://github.com/guillermomolina/protos-project-docs/blob/41ce604a55525497638a536e016358b9d62e4a37/docs/project/evidence/D289/D289_C1_DIRECTION_APPROVAL_AND_RESIDUAL_RESEARCH_2026_12_09.md).

**PROPOSED — pending exact owner approval. Not normative, ratified, or implementation authorization.**

## 1. Exact decision and invariant delta

Retain owner-selected C1: explicit ordinary local translation, immutable catalog snapshots, stable contextual identifiers, ordered message fallback, named String-only substitutions, cardinal plural selection for nonnegative Integers using versioned generated CLDR data, independent subsequent number/date/time presentation. No ambient locale, Core/Java/Truffle/FFI expansion, hidden provider fallback, or UI integration requirement.

R1 settles the residual choices. Use canonical String locale identifiers instead of the illustrative Locale object in C1. An immutable String already represents the only initial locale state; no extra type, equality/hash, identity or transfer contract is needed. This is a proposed exact choice, not a reinterpretation of owner approval. A later formatter can hold its own explicit ordinary configuration without changing a language tag.

## 2. Public initial surface

- `std:i18n/locale`: `normalize(tag)` -> canonical String.
- `std:i18n/catalog`: callable module `Catalog(locale, messages)` -> fresh frozen ordinary record.
- `std:i18n/translator`: callable module `Translator(catalogs)` -> fresh frozen ordinary translator.
- Translator local methods: `translate(id, arguments: emptyMap)` and `translatePlural(id, count, arguments: emptyMap)` -> semantic String. Here emptyMap means an omitted argument defaults to an empty frozen normal Map; explicitly supplied null is not admitted. Parameter names are part of the ordinary named-call API.
- `std:i18n/plural`: `category(locale, count)` -> category String; `requiredCategories(locale)` -> fresh frozen Array of category Strings; read-only-by-contract data version String `dataVersion` = "49". No ambient default. The public module can be used without creating a catalog.
- No mandatory aggregate module, new prelude binding, locale type, custom equality, public message AST, custom rule evaluator or parser for a catalog file format.

All operations are ordinary synchronous Protos operations. Standard invocation rules apply. Domain/shape, malformed template, unavailable rule, missing message/parameter, wrong message kind and budget violations signal ordinary Error; no sentinel, fallback-on-error, partial result or new Error taxonomy. Do not mask errors/non-local transfers from ordinary caller evaluation.

## 3. Bounded language-tag profile

`normalize` accepts a semantic String of 2..128 ASCII characters matching the following structural subset of BCP 47:

- Primary language: 2 or 3 ASCII letters.
- Optional script: 4 ASCII letters.
- Optional region: 2 ASCII letters or exactly 3 ASCII digits.
- Zero or more variants: 5..8 ASCII alphanumerics, or an ASCII digit followed by exactly 3 ASCII alphanumerics. No duplicate variant after ASCII case folding.
- Separate every subtag with exactly one hyphen. Reject empty subtags, surrounding whitespace, underscores, non-ASCII, extlang, extensions (including Unicode preference extensions), private-use sequences, and non-profile grandfathered forms. No special grandfathered interpretation or registry admission.
- Normalize language and variants to ASCII lower case, script to ASCII title case, alphabetic region to ASCII upper case; preserve numeric region and variant order. No IANA registry, aliases, likely subtags, Unicode normalization, implicit language negotiation, or host environment. A structurally admitted identifier need not be a registered/available locale. Existing tag identity is ordinary String identity.

Examples: ES-es -> es-ES; zh-hant-tw -> zh-Hant-TW; ca-es-VALENCIA -> ca-ES-valencia. en_US, en-US-u-nu-arab, duplicate variants and x-private fail. A syntactically admitted tag with no known plural data may still own ordinary singular messages.

## 4. Catalog and translator data contract

Catalog accepts a tag String and normal standard Map, excluding IdentityMap and Map lookalikes. Message ID is a nonempty semantic String of at most 256 scalars, exact and case-sensitive, without normalization; IDs are data, not selectors or resource paths. Each mapped value is either a semantic String template or a normal standard Map of cardinal category Strings to semantic String templates. No other shapes or recursion. Empty catalogs and empty templates are valid. A plural map has at most the six known keys, requires every reachable category plus other, and may supply any other of those six keys (unreachable in the initial Integer domain). Every supplied template is validated. An unsupported plural locale fails on a plural entry; singular-only catalogs never need plural rules.

Catalog answers a fresh frozen ordinary Object-descendant with exactly local data slots `locale` (canonical String) and `messages` (fresh frozen normal Map of admitted data, including fresh frozen copies of every nested plural Map). Do not freeze or retain caller-owned mutable collections, retain caller behavior, or introduce provenance/authentication identity. The bounded shape is not a general deep-freeze mechanism.

Translator admits a nonempty standard Array (1..64 elements) of ordinary catalog records with exactly these local data slots. Validate and capture their contents again through the same admission contract in Array order; ordinary compatible records need not be factory-provenanced. The result has exactly its two local translation methods over private, immutable captured data. No mutable public configuration or caller collection alias. Construction may compile literal/placeholder fragments or index messages; such representations are private. Reuse an admitted snapshot or compiled data only when observably equivalent to the required capture. No guarantee that the same logical catalog shares identity or physical storage.

Use existing Array.recognizes and empty normal Map matcher (%{}.match(value)) for semantic collection domain checks; Map.recognizes does not exist. Use ordinary reflection/iteration and validate/copy admitted values. Ordinary source-level method overrides on executable objects deliberately supplied by the caller remain governed by existing dispatch and error/effect rules; data-only catalog guarantees are for standard collection/record behavior, not a new sandbox or bypass of ordinary lookup. No user-supplied executable value is admitted as message data, invoked by the template evaluator, or retained as a catalog dependency. For standard Maps, observe associations in existing insertion-order snapshots; Arrays in index order. Reject invalid data before exposing any result. Duplicate lexical/source keys already collapsed by Map construction cannot be recovered; do not pretend to validate source formats here.

Translator lookup examines captured catalogs in supplied order. The first existing ID selects the complete message. An empty String is present. If none contains the ID, signal Error. If selected message kind disagrees with translate versus translatePlural, signal Error without searching later catalogs. Plural category is computed for the selected catalog's locale, not the first catalog's locale; never mix categories across catalogs. All input arguments are validated before lookup, then selected template is substituted. No implicit default locale, fallback to ID, fallback to another variant on a missing required argument, or exception swallowing.

## 5. Template grammar and rendering

Read semantic String scalars left-to-right. Outside placeholders, double opening braces and double closing braces each denote one literal brace. A single opening brace begins a placeholder and consumes exactly one name followed by one closing brace. Name: ASCII letter or underscore, then 0..63 ASCII letters, digits or underscores. No whitespace, nesting, dotted access, expressions, format specifiers, evaluation, markup interpretation, or special backslash handling. A lone closing brace or malformed/unterminated placeholder signals Error at Catalog admission. A literal opening brace followed by a placeholder and literal closing brace can be encoded with doubled braces around the placeholder. All other scalars (including controls and non-normalized Unicode) remain exact.

The arguments parameter is a normal standard Map of admitted name Strings to semantic String values, defaulting to empty when omitted. Validate all associations, even unused ones, in standard insertion order; missing name in the selected template signals Error in template order. Extra valid names are allowed. Repeated names use the same captured String. No implicit toString, Float conversion, count insertion, recursive template evaluation or destination-specific escaping. A plural count selects grammar only; any displayed count must be provided explicitly as a String argument if needed. A rendered result is ordinary untrusted text; consumers retain HTML, terminal, encoding and format-specific contracts.

## 6. Exact plural data and resolution

Select CLDR 49 source tag `release-49`, commit [96e54b273d2da4ec6fbad350ba19ff23fa24a588](https://github.com/unicode-org/cldr/commit/96e54b273d2da4ec6fbad350ba19ff23fa24a588), published 2026-10-22 according to the [release table](https://cldr.unicode.org/index/downloads). Use source data rather than the reduced production archive. Inputs re-read at the exact commit:

- [plurals.xml](https://github.com/unicode-org/cldr/blob/96e54b273d2da4ec6fbad350ba19ff23fa24a588/common/supplemental/plurals.xml), blob `b59084796f7bf0c21f56800e98da464d336d2c49`.
- [supplementalData.xml](https://github.com/unicode-org/cldr/blob/96e54b273d2da4ec6fbad350ba19ff23fa24a588/common/supplemental/supplementalData.xml), blob `6eb247fa4dfd19465f48d845316c78dff2ee10e5`.
- [LICENSE](https://github.com/unicode-org/cldr/blob/96e54b273d2da4ec6fbad350ba19ff23fa24a588/LICENSE), blob `b4132054a5d2b95b6f1a4c8b511a211086023e55`. Data file explicitly declares Unicode-3.0; the license distinguishes data from UTS publication text. Retain applicable data notices, not a copy of the technical-standard publication.

Read-only upstream analysis: 39 rule groups, 228 unique direct locale keys including root, two qualified keys kok_Latn and pt_PT, 25,119 source characters and 3,959 characters of compact extracted rule text plus locale identifiers (not generated source size). Include all 39 groups and all 227 non-root direct keys, not a hand-picked language subset. Root is not an admitted tag and is never an implicit fallback.

Define a bounded Protos rule resolution profile, not full CLDR locale canonicalization or full Intl. Normalize tag; discard variants only for rule-data lookup; retain catalog's original normalized tag. Use hyphen-normalized keys from the exact cardinal table and non-root explicit main parent mappings in supplementalData.xml. The pinned plurals-component parent block has no entries. For a lookup candidate:

1. Direct rule key wins.
2. If a non-root explicit parent exists, recursively resolve that parent.
3. Otherwise, when candidate has both script and region, try language-region first if it has a direct rule or a non-root explicit parent; if no rule resolves, continue.
4. Otherwise remove the last subtag and repeat. Stop before root or after exhaustion. Unavailable rules signal ordinary Error. Generator checks parent chains for cycles and known profile. Nonlikely-script-to-root rules are not used; no aliases, likely subtags, root/default-rule fallback, host/provider lookup, or message fallback.

This is an intentionally bounded, explicitly specified projection. The pinned [CLDR getPlurals reference](https://github.com/unicode-org/cldr/blob/96e54b273d2da4ec6fbad350ba19ff23fa24a588/tools/cldr-code/src/main/java/org/unicode/cldr/util/SupplementalDataInfo.java#L4597-L4613) uses explicit parents and simple parent fallback when root would be selected. R1 additionally preserves an explicit region when a script is present so pt-Latn-PT and pt-Latn-AO retain the European Portuguese rule. Explicit data parents may cross a language boundary (hi-Latn -> en-IN -> en); that is a pinned data rule, never a search for another application's messages. Direct rule entries for deprecated spellings remain direct entries; no general alias equivalence is promised. Examples: pt-BR -> pt; pt-PT -> pt-PT; pt-AO -> pt-PT; kok-Latn-IN -> kok-Latn; unknown zz-ZZ -> Error for plural data. Adding future data or changing resolution requires explicit compatibility review; no silent upgrade.

Count must be semantic Integer >= 0, including BigInteger, never coerced to Float or host-sized integer. On the plain integer domain use n=i=count and all fraction/exponent operands zero (v,w,f,t,c,e). Apply the pinned cardinal rule predicates in source order; if none holds answer other. Valid category names/order are zero, one, two, few, many, other. requiredCategories answers the set of mathematically reachable categories plus mandatory other in that order. The six strings are not numeric equality tests. No exact-value overrides, decimal/ordinal/range/compact-number support.

### Analytical exhaustiveness evidence

Parsed all 39 rule groups from the fetched XML, using only relation operators =, !=, modulo, numeric/range lists and and/or; all moduli are 10, 100, 1000, 100000 or 1000000. For a given rule group let M be largest non-modular operand-n/i upper endpoint (0 if none), P be largest modulo divisor (1 if none). All divisors divide P. After M, every comparison against the unmodulated n/i is constant and all modular predicates repeat with P. Thus representatives 0..M+P inclusive cover the entire nonnegative domain. Read-only independent analytical evaluation examined 5,001,743 representatives across groups, zero overlapping explicit categories. This was analysis of upstream predicates, not product code execution, generator validation or a Protos test run.

Representative required sets: ja: other; en: one/other; es and ca: one/many/other; pt and pt-PT: one/many/other (different category for 0); ru/uk/pl/be: one/few/many/other (other mandatory despite no integer witness); cs/sk: one/few/other (many is decimal-only); ar: all six. Spanish many is reached at 1,000,000; Russian 21 -> one, 22 -> few, 11 -> many. The original C1 demonstration's narrow Spanish one/other example must not be used as the rule generator.

Generator must deterministically derive the integer predicates, exact category reachability and parent mapping from retained pinned inputs; fail on unknown grammar or unexpected structure. Prefer compact generated frozen Protos data and ordinary Protos evaluation or generated Protos predicates; no new native infrastructure and no runtime XML or network acquisition. Load the cardinal carrier only when plural operations are needed. Reuse the repository's offline generated-data practice, not the UCD tables themselves. Retain checksums and data notices, and measure actual generated/distributed size and import/memory cost.

## 7. Exact deterministic initial budgets

Inclusive fixed limits in semantic scalar/entry units (not JVM UTF-16, bytes, host ints, time or instruction count):

| Budget | Maximum |
|---|---:|
| Canonical/input locale length | 128 |
| Message ID length | 256 |
| Placeholder name length | 64 |
| Catalogs in Translator | 64 (minimum 1) |
| Message entries per Catalog and aggregate per Translator | 65,536 |
| Raw template length per variant or singular message | 65,536 |
| Aggregate source scalars per Catalog and per Translator | 8,388,608 |
| Argument Map entries | 256 |
| Aggregate argument scalars | 1,048,576 |
| Rendered String scalars | 1,048,576 |

Source scalar accounting includes normalized locale tag once per catalog, each message ID once per occurrence, each plural category key and every raw template, including repeated catalogs/entries as separate logical occurrences. Count each template independently. Arguments count every name and value once (including unused names). Result counts literal scalars after brace decoding plus the length of every substituted value at each occurrence, even repeated placeholders. Validate bounds before admitting the corresponding captured data or materializing an oversized result; no truncation or partial result. Collection snapshot and host memory exhaustion remain ordinary implementation constraints; these are logical admission bounds, not a byte-precise heap or CPU guarantee. A count is an unbounded Integer, not subject to a numeric magnitude cap.

These proposed ceilings accommodate ordinary application catalogs and very large individual messages while excluding unbounded template expansion and aggregate copying. Fixed limits avoid a speculative public policy object; future limits changes require review. No benchmark or claim that these are optimal. Catalog/Translator construction validates locale, collection shape/entry limit, then records in insertion/index order and template grammar; translation validates ID, count if present, argument data/bounds, then lookup/kind, selected rule, and substitution in template order. The first detected invalid operation signals ordinary Error; no public classification or diagnostic text guarantee.

## 8. Comparative residual analysis

Prior direction comparison in the C1 checkpoint remains applicable. Primary precedents verified: [Python gettext](https://docs.python.org/3/library/gettext.html), [Java ResourceBundle](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ResourceBundle.html), [ECMA-402 2026](https://tc39.es/ecma402/2026/), [Go message](https://pkg.go.dev/golang.org/x/text/message), [.NET ResourceManager](https://learn.microsoft.com/en-us/dotnet/fundamentals/runtime-libraries/system-resources-resourcemanager), [Fluent selectors](https://projectfluent.org/fluent/guide/selectors.html), [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646), [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647), [CLDR 49 plural chart](https://www.unicode.org/cldr/charts/49/supplemental/language_plural_rules.html), [UTS #35 core](https://www.unicode.org/reports/tr35/tr35.html) and [numbers](https://www.unicode.org/reports/tr35/tr35-numbers.html). Python/Go demonstrate catalog objects and independent lookup; Java/.NET provide resources but ambient fallback is not selected; ECMAScript separates formatting concerns; Fluent demonstrates expressivity beyond current need. ICU's closest-parent/default behavior is evidence, not the contract. No claim of implementation equivalence for production Java.

Residual candidates: S = selected R1 canonical String + separate bounded catalog/translator/plural profile; O = same mechanism plus frozen Locale object; X = exact rule keys only, require callers to supply explicit rule tags for regional cases; F = full BCP 47 aliases/likely subtags, message language and broader CLDR formatting now. All compared subject to C1 constraints.

| Criterion | S | O | X | F |
|---|---|---|---|---|
| Correctness | 5 explicit and exact | 5 explicit but extra type | 4 avoids guesses but burdens regional callers | 4 more interacting rules |
| Alignment | 5 ordinary String/data | 4 redundant wrapper | 4 explicit but duplicate state | 3 speculative institution |
| Present proportionality | 5 compact data | 4 extra object | 4 caller work | 1 broad upfront |
| Growth | 5 additive modules | 5 extensible wrapper | 3 caller migration to automatic data selection | 3 premature commitments |
| Future resilience | 5 tag and policies separate | 4 locale identity commitments | 3 manual rule metadata persists | 4 comprehensive but locked to profile |
| Scale | 5 local immutable state | 4 more per-locale objects | 4 repeated application configuration | 3 larger data |
| Simplicity | 5 no extra type | 3 identity/recognition | 3 two tags to manage | 1 complex grammar and negotiation |
| Portability | 5 pinned profile | 5 pinned profile | 5 explicit data | 4 more version dependencies |
| Resources | 4 measured data small, runtime unmeasured | 3 wrappers | 4 simple lookup | 2 unnecessary data |
| Failure | 5 explicit absence/errors | 4 more recognition cases | 3 frequent unsupported regional forms | 3 more ambiguity |
| Reversibility | 5 additive extensions | 3 remove wrapper breaking API | 3 reconfigure catalogs | 2 widespread new contracts |
| Evidence maturity | 4 pinned source analysis, no product test | 4 existing ordinary object precedent | 4 simple but poor ergonomics | 3 no product feasibility |

Confidence high for semantic locality, exact source inventory and finite-rule analysis; medium for prospective allocation/performance, implementation convenience and arbitrary proposed budgets. F has an overengineering red flag; X has an underengineering signal because pt-AO and pt-Latn-PT would impose repeated regional configuration. O is viable, but a locale currently contains only one immutable String; wrappers add equality/identity/transfer considerations without solving a present problem. S is recommended. Full future formatting, aliases, locale negotiation and rich grammatical messages can be added as independent facilities; no need to change existing tag identity or fallback. Strongest counterargument: the limited template grammar and tag profile may need richer MessageFormat support. Preserve the message key/lookup contract; later explicit syntax/profile APIs may coexist rather than reinterpret existing templates.

## 9. Normative and implementation implications

No new Core family/recognizer, Java production change, Truffle mechanism, FFI/provider, capability, system locale change, UI dependency or ambient global state. Ordinary imports use existing module resolution authority only; no explicit application Filesystem/Network/Process/Clock acquisition. No runtime data-provider fallback. Synchronous local operations introduce no intentional suspension or task coordination. Ordinary user-defined overrides remain ordinary. Actors and P retain existing transfer graph rules; no new transfer guarantee for a translator or Map/Closure-containing graph. Use ordinary transferable data and reconstruct locally, not JSON transport. Different Tasks and Actor contexts use independent snapshots.

Relevant pinned product source: VALUES_AND_COLLECTIONS.md (semantic String/Integer and Array recognition, no Map.recognizes, shallow collection snapshots, exact concat), MATCHING.md §§7.1–7.6 (empty Map recognition), OBJECT_MODEL.md §§23–24 and reflection, CALLABLES.md (named/default bindings), MODULES.md (Actor-local modules), ERRORS.md, ACTORS.md §16, PARALLEL_EXECUTION.md §§71.3–71.4, PROCESS_IO.md §24, TEXT_IO.md, CLOCK.md, TERMINAL.md §§4–5, WIDGETS.md, HTML.md, COMMANDS.md. Existing `protos/lib/logging/logger/module.protos` and HTML Limits.protos use empty Map matching; COMMANDS.md and std:datetime have ordinary frozen data snapshots. Existing `tools/generate_unicode17_data.py`, `protos/lib/source/internal/UnicodeData.protos` and THIRD_PARTY_NOTICES.md demonstrate generated data provenance and license separation. Current blocker registry contains no D289-specific blocker.

Pinned durable records inspected through closure issue links: D141 `e33b775d10e189d864d449cd37a4db9efbc4bed5`; D150 `3d97a840003a6c758029257639deeb8135c75ae8`; D157 `93e3d4acc3448bd50cff78ee523809c7c528a907`; LIB013-D `282f253235ce6eb954a32b9f5557dcd963771b08`; D283 `0ef794dcc0b58e061ea20a37ef5bf94d38265aeb`; D286 `43e69da64a32fcad0da4018a271339b548a5b1b6`; D290 `e2c44883b3a3f4cadd4b879a3e51d06036671e2b`; D292 `635bcf811001a83b09763bd5ebc353eaa2fae2e4`. No identified conflict: no Core interpolation, scalar sequence/identity unchanged, no locale-dependent temporal values or machine format semantics, no new terminal admission/width/layout contract. D289 needs a new ordinary library normative owner, proposed spec/semantics/INTERNATIONALIZATION.md, not copied rules across unrelated spec owners.

Future implementation I Issue (only after exact approval and ratification) owns normative reconciliation and code together, generated inputs/data/license notices, pending changelog fragments, Standard Library/user guides, tutorials, examples and tests. Verify offline generation reproducibility, all rule groups and locale keys, finite periodic domain and category reachability against independent evaluation, BigInteger period shifts, region/script/parent counterexamples, all template/admission/missing/empty/wrong-kind/budget boundaries, immutable snapshots, no input authority, ordinary Actor/Task independence, JSON/TOML/CSV and temporal independence, JVM and installed Native parity, data packaging and actual footprint. Maintainer runs applicable complete focal checks, then make check-all and exact-candidate exhaustive PR CI. No mandatory translation migration of existing UI or tools. No independent normative Issue.

## 10. Decision checkpoint and limitations

C1 direction remains owner-approved. R1 changes only the unresolved exact surface, tag/profile, budgets and source data selection; no prior invariant intentionally reopened. Exact approval required. Comparative source review and upstream analytical evidence are material progress, not product test results. Product direct relevant ranges and durable records have been inspected; exhaustive whole-document review of all cross-cutting owners has not yet been completed and must precede final ratification. Three guessed JSON/TOML/CSV standalone spec paths returned 404; use their actual normative/maintained authorities rather than treating those guessed paths as missing features. No generated production artifacts, no builds/tests, no local git diff --check; connector content checks only. No product modifications.

DIRECTION_APPROVAL=PASS.
EXACT_R1_APPROVAL=PENDING.
FINAL_RATIFICATION=PENDING.
PRODUCT_VALIDATION=NOT_RUN.
