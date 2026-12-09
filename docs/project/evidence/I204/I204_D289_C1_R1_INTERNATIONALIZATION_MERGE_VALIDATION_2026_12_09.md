# I204 / D289-C1-R1 — Internationalization integration and validation

Date: 2026-12-09.
Implementation: [I204 #1436](https://github.com/guillermomolina/protos/issues/1436).
Decision: [D289 #1397](https://github.com/guillermomolina/protos/issues/1397).
PR: [#1453](https://github.com/guillermomolina/protos/pull/1453), merged 2026-12-09 17:09:32 UTC.
PROTOS_REVISION: [1205b0bb727667c63f6d278424576e8afbaf458b](https://github.com/guillermomolina/protos/commit/1205b0bb727667c63f6d278424576e8afbaf458b).
Validated PR head: `6ede90edbf1838783c64976c2a4c1de42c70284c`.
Approval and invariant review: [exact ratified R1 record](../../decisions/language/D289_C1_R1_PORTABLE_INTERNATIONALIZATION_RATIFIED_2026_12_09.md), originally published at `0d159d31b2039b0c8170475e3772b76fdfb29724`.

## Published product

The merged change publishes the four independent ordinary Standard Library modules for locale normalization, immutable catalogs, explicit ordered translation, and exact nonnegative Integer cardinal plural selection. The normative owner is [INTERNATIONALIZATION.md](https://github.com/guillermomolina/protos/blob/1205b0bb727667c63f6d278424576e8afbaf458b/spec/semantics/INTERNATIONALIZATION.md). The [guide](https://github.com/guillermomolina/protos/blob/1205b0bb727667c63f6d278424576e8afbaf458b/docs/guide/library/i18n/README.md), tutorial, two examples and their indexes are included. Product and specification pending fragments are present; no version bump or consolidated release publication is claimed.

The merge delta contains 47 files (11,437 additions, 3 deletions), no production Java changes, and one Java test-support change registering the Actor transfer fixture. No new Core, Truffle, FFI or host capability path is introduced. Retained upstream inputs, generated sources and notices are under their respective ownership; the exact original indentation is preserved by a file-specific Git whitespace attribute. The generated CardinalData source has 21,093 characters (connector text length, not an installed distribution or memory measurement), blob `ac64765d75a43d4034f9fcc98c97c48d3fe8a5b3`.

## Validation evidence

Maintainer-reported local evidence from the implementation session, before the final test-only fixture registration:

| Check | Result |
|---|---|
| i18n conformance | 136/136 passed |
| Python validation impact | 52/52 passed |
| Learning materials | 145/145 passed |
| Repository corpus plans | 10/10 passed |
| make check-all | PASS on the second invocation, after directory-layout correction |
| Relative guide links | PASS |
| git diff HEAD --check | PASS |
| Offline generator check | 39 groups, 227 direct keys, 149 parent edges, 377 identifiers, 5,001,743 representatives |

The original CLDR 49 source is pinned to `96e54b273d2da4ec6fbad350ba19ff23fa24a588`. The maintainer verified the three Git blob identities: plurals.xml `b59084796f7bf0c21f56800e98da464d336d2c49`; supplementalData.xml `6eb247fa4dfd19465f48d845316c78dff2ee10e5`; LICENSE `b4132054a5d2b95b6f1a4c8b511a211086023e55`. The final generator is [tools/i18n/cldr_data_projection.py](https://github.com/guillermomolina/protos/blob/1205b0bb727667c63f6d278424576e8afbaf458b/tools/i18n/cldr_data_projection.py).

Remote evidence independently read through GitHub:

- [Initial CI 48350487996](https://github.com/guillermomolina/protos/actions/runs/48350487996), head `8de95c836234e20e4314e41bccc6a7271a31aef8`: Java parallel shard 3 failed solely on `UNCLASSIFIED_SOURCE conformance/library/i18n/Transfer.protos`; aggregate gate failed as a consequence. The correction registers the existing helper in Java test support, using the existing XML transfer-fixture precedent.
- [Final CI 48355056187](https://github.com/guillermomolina/protos/actions/runs/48355056187), validated PR head above: completed successfully; all 20 jobs successful, including all Java partitions, all eight Protos suite shards, compilerability, native-image, foreign tests and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/48355056187/job/148496565876). Aggregate job downloaded coverage artifacts, executed the verification command successfully and uploaded aggregate artifact ID 16312036209 (candidate identifier `adf646a5fc71ff25516fc2a86fd81389f8100888`). PR merged after this gate.

The prior local 343 focal passes are not added to CI counts. No standalone installed-Native i18n-only run, runtime memory/initialization instrumentation, independent license audit or installed footprint measurement is asserted here. Native-image and the exact-candidate exhaustive PR gate are confirmed successful; the remaining measurement details are not independently established by the available evidence. This record documents integrated acceptance rather than claiming new semantic decisions or unobserved checks.

## Closure basis

Exact R1 approval and ratification are already published; the implementation and normative owner are now integrated. DECISION_APPROVAL_PROVENANCE=PASS; DECISION_INVARIANT_CONSISTENCY=PASS for the ratified exact R1; PRODUCT_NORMATIVE_PUBLICATION=PASS; PRODUCT_IMPLEMENTATION=MERGED; REQUIRED_PR_GATE=PASS. The exact product revision and CI run above are the stable publication and validation identities. Issue closure is governed by the final revision-bound comments in I204 and D289, not by this record as a live status mirror.
