# LIB033 — Filesystem and Path Standard Library publication and local validation

Date: 2026-12-04. Non-normative implementation evidence, not a new design decision.

## Exact product identities

- [LIB033 #1269](https://github.com/guillermomolina/protos/issues/1269); [D276 #1268](https://github.com/guillermomolina/protos/issues/1268) remains ratified and closed; [INC008 #1267](https://github.com/guillermomolina/protos/issues/1267) remains a living inventory.
- Ratification revision: [ec4f53bd78d831d7ba69157f2cb4ee44629b3c47](https://github.com/guillermomolina/protos-project-docs/blob/ec4f53bd78d831d7ba69157f2cb4ee44629b3c47/docs/project/decisions/language/D276_L2_R1_FILESYSTEM_PATH_LIBRARY_RATIFIED_2026_12_03.md).
- A: [2626973850fabc2e0238f4bde478dddb17281015](https://github.com/guillermomolina/protos/commit/2626973850fabc2e0238f4bde478dddb17281015), 0.4.277-SNAPSHOT, 17 changed paths.
- B: [36dac23d3cedd014bb61e15d8a40264e6287cad4](https://github.com/guillermomolina/protos/commit/36dac23d3cedd014bb61e15d8a40264e6287cad4), 0.4.278-SNAPSHOT, 42 changed paths.
- C / PROTOS_REVISION: [7959aabcf3127bb88badb95ffdbcf9f63c49b6c9](https://github.com/guillermomolina/protos/commit/7959aabcf3127bb88badb95ffdbcf9f63c49b6c9), 0.4.279-SNAPSHOT, 35 changed paths. POM and root changelog agree; the three commits were directly verified in the repository.

## Delivered surface

Eight new pure Path exports: components, parent, name, extension, stem, join, parse, format.

Seventeen new file exports: createDirectory, createDirectories, metadata, exists, isFile, isDirectory, isLink, writeNewBytes, writeNewText, copy, copyTree, removeTree, walk, glob, createTemporaryFile, createTemporaryDirectory, setTimes. The four earlier whole-file helpers remain, giving exactly 21 + 8 exports. Source declarations and [normative FILESYSTEM.md](https://github.com/guillermomolina/protos/blob/7959aabcf3127bb88badb95ffdbcf9f63c49b6c9/spec/io/FILESYSTEM.md) were checked at the final revision. No public Core additions. Source owns naming, traversal, glob, copy composition and exact timestamp decomposition; existing private bridge, acquisition/observation/mutation flows and File queue are reused. Linux physical operations select under the existing confined authority; timestamp mutation uses an already open descriptor and verifies exact readback. Unsupported provider/precision fails rather than falling back or claiming success. No rollback or ambient authority. Guides and examples are published.

## Validation provenance

Human-executor transcripts before final metadata/version changes: A Path 20/20 source cases; B protocol/backend/conformance/ownership 193 Java successes with two environmental bind-mount omissions and 42 Python successes (cumulative focal checkpoint, not a disjoint count to add to C). C protocol, ordering and cancellation reported green; language/library/surface 36/36 after repair; final ABI/backend/security/architecture group 94 total, 92 passed, 2 skipped, zero failures/errors (17 ABI, 51 backend, 18 security passed + 2 skips, 6 architecture). Both staged and unstaged diff checks clean. Independent test-only libc timestamp probe corrected the OpenJDK NIO negative-remainder/zero-retry reference issue; deterministic guest tests exercise negative and greater-than-signed-64 nanoseconds. The older NIO-only ABI diagnostic is not reliable proof of filesystem inability to store negative timestamps. No production workaround was introduced for that test issue.

Rebuilt Native O2: GraalVM CE 25.6.5.1, 2026-12-04 05:47:35 UTC, BUILD SUCCESS, executable 98.50 MiB. Native Path 20/20 and Files 11/11; real grant example printed exact timestamp storage and completed copy, metadata, glob, walk and removal. This is pre-final-version validation, not an installed release-asset verification. Owner subsequently explicitly reported all local tests pass, clean git diff check, and pushed A/B/C. Full final raw log was not supplied; no tests were independently executed by the coordinating agent. CI for C was in progress when checked; no remote CI success is asserted.

## Remaining publication/acceptance reconciliation

All 25 selected exports are published and locally validated as above. The root implementation changelog is complete. The global specification changelog at C and observed main still ends at 0.1.525 (D274-C1 / LIB027) and has no D276/LIB033 entry, despite the normative FILESYSTEM.md delta. The required next global revision entry is a bounded metadata repair, not a new design or runtime change. Do not rewrite the three commits. Also, the published synthetic decoded-archive fixture verifies nested creation, exclusive writes, hostile path names, links, collisions and byte limits; timestamp preservation is covered in independent C fixtures but not in that integrated archive fixture itself. The original issue explicitly requests dates in that fixture; record this residual rather than claim integrated acceptance not demonstrated. ZIP/DEFLATE itself remains outside scope. Keep LIB033 open only for these bounded reconciliation items, not an indefinite review state; do not reopen D276. INC008 selected capabilities can be recorded as delivered, with its deferred and mixed candidates retained.

## References inspected

Product AGENTS.md, AGENTS.work/LIBRARY.md, COORDINATION.md, REFERENCE.md, spec/AGENTS.md; project-docs AGENTS.md and docs/project/README.md, evidence/README.md; exact commits, POM, implementation and specification changelogs, FILESYSTEM.md, both library module export declarations, decoded-archive fixture and its Java conformance harness. Exact approval record and live issues were consulted. No new design selection or full independent license/security audit is claimed. Project-document publication is explicitly authorized by the owner for this task.

## Final acceptance reconciliation — 2026-12-05

The two residuals recorded on 2026-12-04 are resolved. [PR #1302](https://github.com/guillermomolina/protos/pull/1302) merged into main at 08:10 UTC. Final PROTOS_REVISION: [8ac1aae557f69b32003522cb529788173345f700](https://github.com/guillermomolina/protos/commit/8ac1aae557f69b32003522cb529788173345f700). PR candidate: `396b25671889d5ee2512e41eb15e57aea8bd5038`. Comparison with main at inspection confirmed the merged revision.

- [Specification changelog fragment](https://github.com/guillermomolina/protos/blob/8ac1aae557f69b32003522cb529788173345f700/spec/changelog/pending/D276-L2-R1.md) records the approved normative delta under the current GITHUB028 pending-fragment workflow. Consolidation and assignment of a global specification revision belong to the subsequent changelog consolidation, not this work item. No new normative semantics were introduced by the repair.
- [Integrated decoded-archive fixture](https://github.com/guillermomolina/protos/blob/8ac1aae557f69b32003522cb529788173345f700/protos/tests/filesystem/library/files-zip-extraction.protos) now writes through an exclusively acquired File, applies explicit access and modification timestamps using setTimes, and ensures closure. It verifies exact metadata before content reads, confirms that a duplicate cannot replace original content or timestamps, and retains hostile-path, link, collision and byte-limit checks. Archive decoding/compression remain outside scope.
- Maintainer PR validation: 33 JVM focal tests passed; local check-all reported 1,572 Protos tests passed, zero failures.
- [PR CI run 47495403102](https://github.com/guillermomolina/protos/actions/runs/47495403102) on the exact PR candidate: completed, success, verified through GitHub Actions. [Post-merge CI run 47497695005](https://github.com/guillermomolina/protos/actions/runs/47497695005) was in progress at inspection; no post-merge success is asserted.
- The repair changes only the test fixture and specification changelog fragment; no production Java, public Core or new API changes. Earlier JVM/Native validation and its limitations remain recorded above; no additional Native run or independently executed tests are claimed for this repair.

All selected 25 exports and the two residual acceptance requirements are now published. The owner explicitly requested closure of LIB033 on 2026-12-05. D276 remains ratified and closed; INC008 remains open for its deferred and partially delivered candidates. No new decision or implementation work is required for LIB033. The preceding section records the historical state on 2026-12-04 and is superseded by this reconciliation.

This closure update inspected the root and project-docs AGENTS.md, AGENTS.work/COORDINATION.md, AGENTS.work/LIBRARY.md, spec/AGENTS.md at the merged revision, the prior evidence, live issues, PR and exact commit/fixture/fragment, and Actions run summaries. Documentation publication was explicitly authorized by the owner. The appended Markdown was checked for trailing whitespace and unintended account mentions; literal local git diff --check is not executable through the connector.
