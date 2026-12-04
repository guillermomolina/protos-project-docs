# PERF054 — JSON tree parser publication and measured throughput

Date: 2026-12-04. Non-normative performance evidence.

## Publication

- Owning issue: [PERF054 #1277](https://github.com/guillermomolina/protos/issues/1277).
- Product revision: [3458b6ccb82d9c89f54f32a758d3d767a61838c4](https://github.com/guillermomolina/protos/commit/3458b6ccb82d9c89f54f32a758d3d767a61838c4), 0.4.280-SNAPSHOT; matching POM and changelog verified.
- Published scope: three private JSON implementation files (TreeParser, TreeParserTokens, Numbers), seven existing JSON conformance files and version/changelog. No production Java, Core, public API, normative specification or incremental event parser changes.

Complete-document indexed UTF-8 token scanning replaces per-octet dispatch and String-valued token states. Numeric scanning accumulates exact Integer coefficients and exponents without a token buffer or a second traversal. Numeric container phases, linked frames and iterative binary-carry array chunk merging retain deep nesting, ordered members, decoded-name duplicate rejection, fresh open nodes, dynamic constructor selection and exact decimal semantics. Incremental admission remains unchanged.

## Functional validation

Maintainer-executed JSON corpus: 106/106 PASS (14 s), after correcting empty Bytes creation through existing UTF-8 encoding and test completion/decimal fixture construction. Initial failed and infrastructure-aborted attempts were superseded by passing focused and complete JSON runs. The maintainer subsequently reported JWT, logging and TOML dependent corpora all PASS, and after publication reported all local tests PASS and clean git diff --check. Detailed final integrated counts and remote CI acceptance were not supplied; no independent execution is claimed. No version-metadata-only rerun is claimed.

## Controlled Native measurement

Baseline: [WEB016 offline catalog diagnosis](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7401775074). Same host (mafalda), same published Native 0.4.272 executable (source e40f28f4f257056560d6eadfc615c510d23852b9), same website image index sha256:6a77188e750b2e427df07ab4cb0a1b68c5d22c5ba2620a478f6b7bc2246a63be, same retained diagnostic and captured tree. Candidate changes were three read-only file overlays, not a rebuilt release image. Network disabled, read-only isolated Docker container, one Actor. No repeated baseline.

- Tree bytes: 1,425,139; SHA-256 adb3a80731ca49c1fafc27aa1af62e4e026268574032b8883c21d3a406ca90ed.
- Tree Git identity: d4ca211520deb3bbc351d31d6bf134d68037b11e; revision 1a3d10720cc1f69a7158a9091f3475c7b92d7dca.
- Commit fixture: 92,050 bytes.
- Measured candidate source SHA-256:
  - Numbers.protos: 81595f53f8a081eb208f0003c0cbca827139fab04ac0054308c20e8838c6c4a6
  - TreeParser.protos: 43a7264e66d9156b2946d370044f2e0228770331a731a11a9813dfd91688fdd7
  - TreeParserTokens.protos: f921d39dc3f41236fdd995f3e8c8bffec9735d6c9cb65fb9b95500b50d2a89e4

| Phase | Baseline ms | Candidate ms |
| --- | ---: | ---: |
| FILES_READ | 3059 | 3062 |
| COMMIT_NORMALIZATION | 1993 | 899 |
| TREE_UTF8_DECODE | 664 | 806 |
| TREE_JSON_PARSE | 21567 | 13769 |
| TREE_ENTRY_ADMISSION | 4534 | 3854 |
| ARRAY_FINISH | 0 | 0 |
| CATALOG_SORT | 317 | 273 |
| Sum (excludes startup/import) | 32134 | 22663 |

Tree parsing saved 7798 ms (36.2% lower elapsed time, 1.57x throughput; approximately 66.1 to 103.5 decimal kB/s). Total measured phases fell 29.5%. Both runs report 4985 tree entries, 592 admitted documents and CATALOG_PROFILE=PASS with the same revision/tree identities. These are one retained baseline and one candidate observation, not a statistical benchmark or byte-for-byte result comparison; individual residual costs and steady-state behavior are not independently attributed.

## Closure boundary

The bounded implementation and material measured improvement are published and locally accepted by the maintainer. The remaining 13.769 s parse time is substantial; closure does not assert that JSON is no longer a bottleneck, that the production website is accelerated by the same amount, or that a new public Native release has been verified. A full release artifact, remote CI, and WEB016 deployment/cutover are separate. [PERF055 #1278](https://github.com/guillermomolina/protos/issues/1278) HTTP/TLS and [PERF050 #1235](https://github.com/guillermomolina/protos/issues/1235) Actor/P transfer remain independent. No broader benchmark campaign, new semantic decision or speculative Java change is authorized by this result.
