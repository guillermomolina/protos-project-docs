# I192 / D273-C2-R1 — Social metadata publication and validation

Date: 2026-12-03.

## Exact publication identity

- Implementation owner: [I192 #1258](https://github.com/guillermomolina/protos/issues/1258).
- Design owner: [D273 #1256](https://github.com/guillermomolina/protos/issues/1256).
- PROTOS_REVISION: [8a99648df98cc368301f408614838cfcfafb8ea1](https://github.com/guillermomolina/protos/commit/8a99648df98cc368301f408614838cfcfafb8ea1), verified on main; parent f385d69c33bd70fbb363c3a566b2cbaba10b598e.
- Implementation version: [0.4.270-SNAPSHOT](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/pom.xml); [implementation changelog](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/CHANGELOG.md).
- Normative revision: [0.1.524](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/spec/PROTOS_SPEC_CHANGELOG.md); [HTML normative owner, sections 6.2.1 and 7.1](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/spec/semantics/HTML.md).
- Exact owner-approved [D273-C2-R1 selection](../../decisions/language/D273_C2_R1_SAFE_SOCIAL_METADATA_SELECTED_2026_12_03.md) and [research and approval evidence](../D273/D273_C2_R1_RESEARCH_AND_OWNER_APPROVAL_2026_12_03.md) were previously published at [0121e01a6afb05db7d38226ca2b854c6743c4e55](https://github.com/guillermomolina/protos-project-docs/commit/0121e01a6afb05db7d38226ca2b854c6743c4e55). The design closure is not reopened.

## Published delta and invariant reconciliation

The exact product commit changes 12 files (+855/-20). The only production source changes are [Rules.protos](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/lib/html/internal/Rules.protos) and [Links.protos](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/lib/html/internal/Links.protos). No Java source or Java test changes, new public exports, Core semantics, runtime/Truffle infrastructure, package, dependency, alternate parser, serializer or escape kernel.

Rules admits property only on meta, with three exclusive forms (charset, name/content, property/content) and the nine Open Graph and five Twitter Card selectors from the approved decision. All six pre-existing named selectors and charset rules remain. Exact enum membership, actual String admission and canonical positive ASCII dimensions are checked in the shared traversal used by construction and rendering. Dimensions use String.each with bounded auxiliary state and no numeric conversion or whole-string byte/character copy. The render preparation charges content scalars before contextual dimension validation.

Links uses a single admitReference operation and a single Uri.parse call per admission, with ordinary, absolute HTTP(S) and absolute HTTPS entry points. Existing screening, URI spelling, 2048-character bound and relative references outside social contexts are preserved. No fetching, resolution, destination authentication or SSRF guarantee.

The normative document and guide reconcile the exact approved delta without altering other HTML behavior. Node shape, caller ownership, shallow freezing, shared validation, deterministic attribute and child occurrence ordering, duplicate metadata, escaping, work formula and limits remain unchanged. No document-wide completeness or grouping rules are added.

The [HTML guide](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/docs/guide/library/html.md) and five affected conformance files ([social metadata](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/tests/conformance/library/html/social-metadata.protos), [URI admission](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/tests/conformance/library/html/uri-admission.protos), [serialization](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/tests/conformance/library/html/serialization.protos), [limits](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/tests/conformance/library/html/limits.protos), [stress](https://github.com/guillermomolina/protos/blob/8a99648df98cc368301f408614838cfcfafb8ea1/protos/tests/conformance/library/html/stress.protos)) cover the selected vocabulary, all presence combinations, exact enums and types, URL policies and boundaries, dimensions, escaping, structural mutation, complete website-like output, repeated occurrences, and exact limits. Existing public-surface and other HTML tests remain unchanged.

## Maintainer-executed validation

| Gate | Reported evidence |
| --- | --- |
| Initial local packaging (0.4.268-SNAPSHOT, before final metadata/version and intervening main advancement) | BUILD SUCCESS, 38.530 s |
| Initial HTML discovery | Failed in uri-admission.protos because context is a reserved token; no test bodies ran |
| Direct module import and representative social rendering | IMPORT OK; exact title, width 512 and HTTPS Twitter image output |
| Correction | Test-only rename context to uriContext; published source verified; direct source execution no longer reports a syntax error |
| Complete HTML conformance | make test-protos-suite PROTOS_REPOSITORY_TEST_SCOPE=library:html: 127 passed, 0 failed, 27 s |
| Final local validation | Maintainer explicitly confirmed all tests pass locally and git diff --check is clean after requested make check and make test; no separate final logs provided |

The deterministic impact profile for the reported delta is SELECTIVE, with html as the affected library and ordinary integrated validation required. No unrelated library suite or benchmark rerun is claimed. The maintainer explicitly reported the I192 commit pushed, a clean diff check, and all tests passing locally. The coordinator verified the published revision and paths via GitHub; did not independently execute tests, builds or benchmarks. The exact final log, native artifact execution identity and separate CI completion were not supplied; GitHub push CI was pending when inspected. Focal transcript predates publication metadata finalization. Do not equate local validation with CI or release acceptance.

## Remaining independent work

[WEB016](https://github.com/guillermomolina/protos-website/issues/12) separately owns full-page rendering acceptance using a verified corrected Native artifact. No website deployment, public release, crawler acceptance or measured performance improvement is claimed. B013 remains closed.

CROSS_REFERENCES=PASS for the verified product revision and previously published exact design selection; this record is non-normative implementation/validation evidence.
