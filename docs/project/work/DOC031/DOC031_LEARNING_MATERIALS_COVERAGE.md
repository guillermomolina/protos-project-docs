# DOC031 — Learning materials coverage and publication

Date: 2026-12-09

- Owning issue: [DOC031 #1433](https://github.com/guillermomolina/protos/issues/1433).
- Prior coverage: [DOC030](../DOC030/DOC030_LEARNING_MATERIALS_COVERAGE.md), product revision `91be82fb223f7039fbc04360bdade52f5da1ed3b`.
- Inspected implementation baseline: [e59cdf750d4715aa9e4deb3c14985329fc5653f2](https://github.com/guillermomolina/protos/commit/e59cdf750d4715aa9e4deb3c14985329fc5653f2).
- Reviewed PR head: [d05854b099af7b78fbe2c39c2eb3ff99ca4c7c7a](https://github.com/guillermomolina/protos/commit/d05854b099af7b78fbe2c39c2eb3ff99ca4c7c7a).
- PROTOS_REVISION: [c44cc9153ab0fdb46a3c3462498114012c2f8160](https://github.com/guillermomolina/protos/commit/c44cc9153ab0fdb46a3c3462498114012c2f8160).
- [PR #1437](https://github.com/guillermomolina/protos/pull/1437), merged 2026-12-09 09:48:58 UTC.
- Source version: 0.4.286-SNAPSHOT; planning public distribution: v0.4.272. No new release or version bump claimed.
- Non-normative evidence. Product specifications and public contracts remain authoritative.

## Scope and reconciliation

42 files: 20 Markdown documents, 20 Protos sources (16 added, four modified), one test descriptor and one CSV fixture; 1904 additions, 81 deletions. No production Java, library/tool implementation, normative specification, version, changelog, or CI change. The pricing project manifest and lock are unchanged. The PR head was one commit ahead and zero behind main at submission; the merge revision was main at closure verification. I202 (#1430) remained open and its TUI was not advertised.

## Coverage matrix

The editing slice reported inspection of all 76 public MODULE initializers excluding internal paths. Their count is independently confirmed against the merged tree. Each suffix in the first column denotes an exact std: import and its implementation/public-contract locator is protos/lib/<suffix>/module.protos. Grouped rows reconcile the module inventory, governing contracts and learning paths; retained coverage is not a claim of fresh direct execution of every unchanged module or an independent exhaustive export-by-export re-audit. Availability is source revision only unless otherwise indicated.

| Module suffixes | Authority and learning paths | Disposition |
|---|---|---|
| math/math, math/integer, math/linear_algebra | VALUES_AND_COLLECTIONS.md; guide 05, library/linear-algebra.md, tutorial 14 | Retained |
| collections/array, collections/set, collections/identity_set, collections/range | VALUES_AND_COLLECTIONS.md; guide 05, collection lessons | Retained |
| json/json, toml/toml, csv/csv | Public contracts; corresponding guides and tutorial 15 | Retained; CSV reused in fixtures |
| uri | Public contract; library/uri.md, tutorial 15 | Retained |
| io/paths, io/files | FILESYSTEM.md §§20.2–20.5; library/io.md and tutorial 12/10–12 | Added lexical paths, exclusive acquisition, absence, metadata, copy, temporary ownership and cleanup |
| io/process_streams, io/buffered_reader, io/buffered_writer | Byte/text/Process I/O owners; guide 11 and library/io.md | Retained, reused Process writers |
| io/commands | COMMANDS.md; tutorial 12/09 and pipeline examples | LIB027 coverage retained |
| test/test, test/assertions | Public contracts; tutorial 18/06, tools/test-tool.md | External project Cases, independent grants, output and selection |
| regex/regex | Public contract; library/regex.md, tutorial 18/02 | Retained; no performance claim |
| datetime/date, datetime/time, datetime/local_date_time, datetime/offset, datetime/offset_date_time, datetime/instant, datetime/duration, datetime/period, datetime/iso8601, datetime/rfc3339 | Public contracts; library/datetime.md, tutorial 18/01 | Retained |
| logging/level, logging/log_event, logging/logger, logging/memory_sink, logging/text_sink, logging/text_formatter, logging/json_formatter, logging/colored_formatter | Public contracts; library/logging.md, tutorial 18/03 | Retained |
| text/style, text/styled_text, text/color_mode, text/ansi, text/utf8, text/utf16le, text/utf16be, text/latin1, text/base64url | BASE64URL.md and public contracts; library/text.md, tutorial 18/05 | Retained |
| crypto/sha256, crypto/hmac_sha256, crypto/password | Crypto owners; library/crypto.md | Retained; internal optimization not a learning API |
| auth/jwt | JWT.md; library/jwt.md | Retained, improved navigation |
| markdown | Public contract; library/markdown.md, tutorial 16 | Retained; no new API or measured speedup claimed |
| xml/xml | XML.md; library/xml.md, tutorial 16 | Retained |
| html | HTML.md; library/html.md, tutorial 16 | Retained |
| source/lexer, source/highlight, source/parser | SOURCE_ANALYSIS.md and grammar; library/source.md, tutorial 17 | Removed stale BUG047 warning; two assignment demonstrations executed |
| semver/sem_ver | Public contract; library/semver.md, tutorial 18/04 | Retained |
| http/server, http/host, http/client, http/router, http/url_client | HTTP.md; HTTP guide and examples | Retained; corrected CLI grant navigation |
| network/ip_addresses, network/ip_endpoints, network/resolvers | NETWORK.md; networking guide | Added loopback and separate localhost Resolver Cases |
| tls/client | TLS.md; TLS guide | Retained; corrected launcher guidance |
| sqlite | Public contract; SQLite guide and examples | Retained |
| ffi | FFI.md; library/ffi.md, interop/ffm-provider.md | Hypothetical library declaration identified; exact variadic declaration and Native registration restrictions |
| cli/command_line | Public contract; library/cli.md, tutorial 12/08 | Retained; improved navigation |
| terminal/screen | TERMINAL.md; library/terminal.md, tutorial 19/02–04, terminal examples | Screen lifecycle, width, Hangul, styles, keyboard, resize, mouse; close returns Future |
| ui, ui/terminal | WIDGETS.md; library/ui.md, tutorial 19/01 and 05, UI examples | Semantic widgets, draft/commit/cancel, owned modal and borrowed Screen, public prototype retrieval |
| interop, runtime, inspect | Public contracts; runtime/introspection guides | Retained |

Bundled tools: CLI/formatter/linter/language server retain existing contracts; CLI guide distinguishes ordinary grants from Test Tool Case options. Package Tool guide links the existing pricing project to testing without promising unsupported commands. Test Tool guide and pricing walkthrough cover project acquisition, groups, CaseRef/file selection, jobs, captured streams, read-only fixtures, Timing, Network and Resolver grants, and per-source progress; no I202 interactive interface claim.

Change reconciliation from editing inventory: LIB032/LIB034 (Screen and resize), I193 (fixture metadata/read/absence/rejected mutation), I195 (variadic declaration), I196 (Network/Resolver), I197 (Hangul), I198 (mouse), I199 (textWidth), I200 (foreground/background/reverse), I201 (semantic UI), TOOL017 (project testing), TOOL018 (source-grouped progress). LIB027 and LIB033-A/B/C reconciled against consolidated history. Internal parser/compiler/Engine/CI/crypto/Markdown optimizations are not exposed as new public APIs. No earliest release claim for each feature.

## Observed human validation

- All 20 changed Protos sources linted with fail-on-warning: 20/20 PASS.
- Standalone tutorial 12/10, 19/01, 17/03: PASS; latter prints Assignment twice.
- Tutorial 12/11: seven expected lines, ten bytes, exclusive second acquisition rejected, missing result null, copy and owned subtree cleanup. Tutorial 12/12: four lines, 13-byte readback and owned subtree cleanup. Both disposable roots removed. Total noninteractive lessons 5/5 PASS.
- Pricing project: manifest and run (price=42), default 5, listing 5 CaseRefs, file 4, jobs 2 selection 5, output selection 5 (captured stdout/stderr), fixtures 4, timing 2, network 2, resolver 2, exact CaseRef 1. Total executed Cases 30/30 PASS; listing not counted as execution.
- Initial installed Native binary was an older same-version revision (06ad44185016); Screen import failed. It was not the tested candidate; cause was not established.
- Current checkout portable JVM build (dist/build_portable.py --allow-dirty --skip-project-build) and FFM provider build (dist/build_ffm_provider.py): PASS. Terminal demos used current bin/protos, explicit provider JAR, ncursesw and libc grants.
- Initial modal run found incorrect module-qualified constructor usage; corrected modal and borrowed-Screen examples to retrieve public prototypes before construction. Corrected close Future wording and variadic boundary guidance.
- Final real-terminal execution: tutorial 19/02–05, terminal mouse-events and screen, UI borrowed-screen, confirmation and server-configuration. 9/9 successful exits and 9/9 exact stty mode restoration after stty sane. Not a claim that every possible event or visual permutation was exercised. Some CJK glyphs did not render visibly on the terminal; the maintainer deferred font investigation. Unicode conformance is not inferred from that observation.
- Focused Maven: ProtosCliLearningMaterialsTest, ProtosDoc020LearningMaterialsTest, ProtosSourceDocumentationTest, ProtosStandardLibraryDocumentationExtractorTest, ProtosDocumentationJsonTest, ProtosDocumentationModelTest, ProtosTestToolExternalProjectPublicIntegrationTest: 207 tests, 0 failures/errors/skips, BUILD SUCCESS, 02:17. Differential parser/lexer suites intentionally excluded from this focused run because implementations unchanged.
- make check-all: PASS, including toolchain, PE guards (existing two baselined risks, no new risk), Native/compilerability checks, Java smoke and 1614/1614 Protos smoke Cases.
- Local link scan initially 684 paths, seven broken pre-existing destinations. Six design references moved to the historical archive in the project-docs repository; targets independently verified. Removed stale link to absent protos/tools/shared directory. Human applied repairs and git diff --check and git diff --cached --check passed. No repeat local compilation for final prose/link-only corrections.
- Final remote path scan on merged revision: 20 changed Markdown documents, 677 local destinations, zero missing (354 + 115 + 208). This checks inline relative path existence, not all external URLs, reference-style syntax or section anchors.
- Human committed and pushed d05854b09; clean working tree. Exact merged delta 42 files.

## Remote acceptance

[CI run 48272498520](https://github.com/guillermomolina/protos/actions/runs/48272498520) completed successfully for PR #1437 head. Required protos-pr-exhaustive check and all 18 component checks returned success (including Java serial/parallel, Core and libraries shards, foreign tests, compilerability and native-image). Main merge verified. No product modifications were made by the coordination agent.

## Handoff

DOC031 acceptance is complete with the explicit visual-rendering limitation and link-scan scope above. [DIST030 #1434](https://github.com/guillermomolina/protos/issues/1434) may begin baseline/release preparation; this is not selection of a public version or authorization to publish. I202 remains its own implementation work, including documentation.

Public announcement drafts prepared for human publication; no actual discussion, Reddit or X publication URLs available yet. Record publication URLs when provided; do not duplicate news archives here.

Evidence publication: this record is published in the project-docs repository under the maintainer's explicit authorization. Its exact repository revision is established by its containing commit and linked from the owning issue. Connector publication does not expose a local git worktree: checked generated Markdown for trailing whitespace and verified readback; no claim of executing local git diff --check for this evidence repository.
