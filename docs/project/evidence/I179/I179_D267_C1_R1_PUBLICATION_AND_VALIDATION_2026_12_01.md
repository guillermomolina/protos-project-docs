# I179 / D267-C1-R1 — Structured HTML publication and validation

Date: 2026-12-01.

## Publication identity

- Implementation owner: [I179 #1198](https://github.com/guillermomolina/protos/issues/1198).
- Design owner: [D267 #1195](https://github.com/guillermomolina/protos/issues/1195).
- PROTOS_REVISION: [6ab5e5626779674d4598fc644297993b9630162e](https://github.com/guillermomolina/protos/commit/6ab5e5626779674d4598fc644297993b9630162e), verified on product main; parent 257ba17193a27f256466de1a661eac88c1f7adc5.
- Implementation version: [0.4.260-SNAPSHOT](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/pom.xml); [implementation changelog](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/CHANGELOG.md).
- Normative revision: [0.1.521, 2026-12-01](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/spec/PROTOS_SPEC_CHANGELOG.md); [HTML normative owner](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/spec/semantics/HTML.md), [language specification index](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/spec/PROTOS_LANGUAGE_SPEC.md) and [Error registry](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/spec/semantics/ERRORS.md).
- Approved [R1 contract](../../decisions/language/D267_C1_R1_STRUCTURED_HTML_EXACT_CONTRACT_SELECTED_2026_11_28.md) and [approval/invariant evidence](../D267/D267_C1_R1_OWNER_APPROVAL_AND_INVARIANT_REVIEW_2026_11_28.md); the owner authorized joint normative and implementation publication. B013 was already retired as a separate pre-implementation gate.

## Published implementation and invariant review

The exact commit contains 33 changed paths (+2757/-6). Seven new library SOURCE/MODULE files implement the complete ordinary-Protos `std:html` module, including 58 tag constructors, six general callable exports and the ordinary Error prototype HtmlLimitError. There are no production Java changes; the only Java file changed is the existing progress-grouping test oracle. No Core type, Prelude binding, new grammar, host facility or external dependency is added.

- [Module](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/module.protos): concise generic and tag-specific combinators, ordinary Strings as children, optional first Map, ordinary invocation and a private frozen default empty Map. The default implements the approved omission semantics without extending runtime default-expression support.
- [Nodes](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Nodes.protos) and [Rules](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Rules.protos): fresh shallow-frozen records and containers, caller-owned descendants retained, a single admission table/traversal, construction without discarded sorting, sized entry allocation and precomputed ASCII ordering keys.
- [Escape](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Escape.protos), [Links](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Links.protos), [Serializer](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Serializer.protos) and [Limits](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/lib/html/internal/Limits.protos): shared contextual escaping, exact Unicode/BOM preservation, strict std:uri reuse, conservative URL admission, deterministic ASCII attribute order, explicit iterative stack and active-path identity cycle checks, one private output accumulator, inclusive byte/depth/node/work limits and fresh errors with no partial output. Work accounting follows the approved logical formula; lower-bound checks precede large text encoding. Entity encodings are prepared once. No timing/allocation benchmark is claimed.
- [Guide](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/docs/guide/library/html.md) and [example](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/examples/html/document.protos) use valid quoted Map keys and ordinary spread. The approved example's original bare Map-key spelling was illustrative, not a change to grammar.
- [Manifest](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/tests/conformance/manifest.tsv) registers eight HTML suite-native sources. [Ownership](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/protos/tools/test/RepositoryTestOwnership.protos) adds html; [validation impact](https://github.com/guillermomolina/protos/blob/6ab5e5626779674d4598fc644297993b9630162e/scripts/validation_impact.py) preserves URI-to-HTTP and adds URI-to-HTML.
- The specification preserves C1 value-returning combinators, shallow freezing, exact R1 vocabulary, URI boundary, resource fields/defaults/ranges and logical accounting, no raw/trusted markup escape hatch, no ambient builder/authority and no new Core semantics. The numeric-final-host interpretation, meta and disabled-checkbox requirements and IDN exclusion are made explicit consistently with the selected policy. The product specification is the normative authority; the project decision record is non-normative.
- HTML is structured generation, not a general sanitizer, HTML parser or arbitrary Markdown projection. URI admission is not destination authentication. WEB016 retains catalogue/revision-aware resolution and projection policy; Markdown, XML and URI normative contracts are unchanged.

## Maintainer-executed validation

The maintainer supplied the focal terminal transcript on 2026-12-01, before publication metadata finalization. It records:

| Gate | Reported result |
| --- | --- |
| HTML focal conformance | 110 passed, 0 failed; 19 s |
| Validation-impact Python tests | 38 passed |
| ProtosTestToolRepositoryCorpusPlansTest | 10 passed, no failures/errors/skips |
| ProtosTestToolTool011ProgressGroupingTest | 9 passed, no failures/errors/skips |
| Targeted Maven invocation | BUILD SUCCESS; 19 tests, no failures/errors/skips; 57.201 s |
| git diff --check | clean (maintainer report; final report confirms clean diff check) |
| Final local validation | maintainer explicitly confirmed all tests pass locally and pushed the I179 commit |

Final confirmation: "I179: Implement D267-C1-R1 structured HTML Standard Library with normative contract pushed." and "el git diff check esta limpio. todos los tests pasan en local."

The coordinator verified the exact published revision and changed paths through GitHub, and did not execute builds or tests. The final aggregate test log and separate native-distribution/CI execution identities were not supplied; do not infer those or claim a release artifact or measured performance improvement. The focal results are local pre-finalization evidence, not a rerun against altered publication metadata.

## Remaining independent work

[TOOL016 #1237](https://github.com/guillermomolina/protos/issues/1237) owns automatic owner-derived progress labels. The HTML scope already selects the correct tests, but I179 intentionally retains the current data-text-test display group. This is not a remaining I179 semantic or execution blocker. No changes to TOOL016's scope/status are implied. General default-expression Map lowering and consumer-side Markdown projection are outside I179.

This record preserves the exact joint publication and the maintainer's validation report; it does not claim that the historical comparative investigation was repeated in full. Normative publication is complete for D267-C1-R1. B013 remains closed.
