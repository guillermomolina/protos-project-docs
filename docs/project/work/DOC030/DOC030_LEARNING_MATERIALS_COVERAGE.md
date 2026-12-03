# DOC030 — Learning materials coverage and publication

Date: 2026-12-03

- Owning issue: [DOC030 #1259](https://github.com/guillermomolina/protos/issues/1259).
- PROTOS_REVISION: [91be82fb223f7039fbc04360bdade52f5da1ed3b](https://github.com/guillermomolina/protos/commit/91be82fb223f7039fbc04360bdade52f5da1ed3b).
- Prior implementation baseline: [bff70d72df721082226ed284d4ae64c3dd9b95df](https://github.com/guillermomolina/protos/commit/bff70d72df721082226ed284d4ae64c3dd9b95df).
- Published product source version: 0.4.271-SNAPSHOT; latest distribution at closure: [v0.4.252](https://github.com/guillermomolina/protos/releases/tag/v0.4.252).
- Non-normative record. The product specifications and public module contracts govern behavior.

## Published scope

The verified commit adds 37 Protos sources (35 runnable entries and two imported workers), extends one existing runnable return-home lesson, and changes 30 Markdown files, including five new library guides and the changelog. It changes no production Java, Core, library or tool implementation, normative specification, CI, or test implementation. The actual commit also advances pom.xml from 0.4.270-SNAPSHOT to 0.4.271-SNAPSHOT and adds a matching documentation changelog entry, despite the original documentation-only plan not requiring a version increment. This record reflects the published state, not a new binary release.

## Coverage matrix

Paths below are relative to the exact product revision. The learning paths and coverage disposition combine the editing agent's reconciliation report, targeted inspection of module and specification contracts, exact published delta and maintainer execution evidence. Rows marked existing reuse maintained materials rather than introducing duplicates. Historical coverage was reconciled in the editing pass as reported; a separate exhaustive independent historical release-by-release audit is not claimed.

Availability: R = available in v0.4.252 according to the editing inventory; M = later main, not advertised as part of that distribution; E = existing instructional material retained, with individual availability governed by the product revision and release notes. The former first-party source package is not the current import surface. I190-A remains experimental.

| Feature / authority | Availability | Gap and disposition / maintained learning paths | Validation |
|---|---|---|---|
| JSON — protos/lib/json/json/module.protos | R | Added docs/guide/library/json.md; tutorials/15-structured-data/01-json-tree and 02-json-events; examples/data/json-report | Direct PASS |
| TOML — protos/lib/toml/toml/module.protos | R | Added library/toml.md, 15/03-toml-configuration, examples/data/toml-settings; dialect and temporal nodes | Direct PASS |
| CSV — protos/lib/csv/csv/module.protos | R | Added library/csv.md, 15/04-csv-rows, examples/data/csv-summary | Direct PASS |
| URI — protos/lib/uri/module.protos, internal/Resolution.protos, tests/library/uri/resolve.protos | R | Added library/uri.md, 15/05-uri-references, examples/data/uri-links; corrected resolution base to require scheme and absent fragment, added rejection demonstration | Initial lesson FAIL; corrected rerun PASS; cookbook PASS |
| I/O helpers — spec/io/IO_CORE.md, TEXT_IO.md, FILESYSTEM.md, PROCESS_IO.md; std:io modules | R | Added library/io.md and chapter 11 resource map; reuse existing filesystem, process and buffered I/O lessons | Existing examples reused; focal documentation PASS |
| Reflective slots — spec/semantics/OBJECT_MODEL.md, EXECUTION_AND_CONTROL.md | R | Chapters 01/02 and 02-objects/03-reflective-slots | Direct PASS |
| Set / IdentitySet — std:collections/set, identity_set | R | Chapter 05 and 05-collections/06-sets-and-identity-sets | Direct PASS |
| Closure return homes — spec/semantics/CALLABLES.md, BUG048 | M for corrected method-send behavior | Chapter 03 and extended 03-closures/03-return-home; factory-created method, callback, extraction, InvalidReturn | Direct PASS |
| Contextual match — spec/semantics/MATCHING.md, DOC029 | R | Existing chapter 04/12, 04-control-flow/05-contextual-match and three control-flow cookbook examples retained; no duplicate | Existing materials; CLI learning-material regression PASS |
| Resolved references — spec/semantics/MODULES.md, spec/concurrency/ACTORS.md, spec/io/HTTP.md | R | Chapters 06/10, library/http.md; 08-language-interactions/10-resolved-imports plus worker; examples/modules/resolved-actor/main plus worker | Direct PASS including imported workers |
| Timing — spec/io/TIMING.md | M | Chapters 08/10/11; 09-futures/04-deadline-observation; existing examples/timing/deadline and worker | Direct PASS with --allow-timing |
| TCP abort — spec/io/NETWORK.md | R | Chapter 11 and library/networking.md; examples/io/tcp-abort | Direct PASS with --allow-network |
| HTML and safe social metadata — spec/semantics/HTML.md, I179/I192 | M | library/html.md, 16-documents/01-structured-html and 05-social-metadata; examples/html/social-card; cross-library examples | Direct PASS |
| Markdown — spec/semantics/MARKDOWN.md | R | library/markdown.md, 16/02-markdown-tree, examples/markdown/article-preview; limited composition rather than general renderer | Direct PASS |
| XML — spec/semantics/XML.md | M | library/xml.md, 16/03-xml-tree and 04-xml-events; reuse Atom, incremental parser and sitemap examples | Direct PASS; no new XML corpus execution claimed |
| Source analysis — spec/semantics/SOURCE_ANALYSIS.md, std:source/lexer, highlight, parser | M | library/source.md; 17-source-analysis/01-lossless-lexer, 02-highlighting, 03-surface-ast, 04-analysis-limits; examples/source/highlighted-html and source-summary | Direct PASS; highlighting rerun PASS |
| CLI specifications — std:cli/command_line | R | library/cli.md, 12-system-resources/08-command-line-options | Direct PASS |
| Datetime — std:datetime/* | R | Existing guide; 18-application-libraries/01-dates-and-durations | Direct PASS |
| Regex — std:regex/regex | R | Existing guide; 18/02-regular-expressions | Direct PASS |
| Logging — std:logging/* | R | Existing guide; 18/03-structured-logging | Direct PASS |
| Semantic versions — std:semver/sem_ver | R | Existing guide; 18/04-semantic-versions | Direct PASS |
| Text encoding/style — std:text/* | R | Existing guide; 18/05-text-encoding-and-style | Direct PASS |
| Tests/assertions — std:test/test, std:test/assertions; Test Tool | R | tools/test-tool.md, 18/06-tests-and-assertions; replaced obsolete integer/add-small example with current suite-native registration | Direct PASS for lesson; focal documentation PASS |
| Crypto/password — spec/semantics/CRYPTO.md, PASSWORD.md | R | library/crypto.md navigation; existing HMAC and Argon2id examples | Existing examples; CLI regression PASS |
| Arithmetic, array algorithms, ranges, linear algebra | E | Existing chapter 05 and library guide; added cross-links to numeric and linear algebra lessons | Existing material reused |
| Core objects, contexts, evaluation, control, errors, values, modules, Futures, Actors, groups, isolated P | E | Existing chapters 01–12 retained, targeted additions above; no new semantic authority | Existing material reused |
| Clock, entropy, filesystem, streams, external processes, resolver, TLS, FFI, SQLite, HTTP | E | Chapter 11 resource map and existing domain guides/tutorials/examples; explicit grants retained | Existing material reused |
| JWT, runtime, inspect, interop | E | Existing library guides retained and module index reconciled | Existing material reused |
| Package and Test Tools, distribution, validation scopes | E | Current package schema implementation links, test-tool scope table, maintained CLI/distribution guides; no new command or package semantics | Focal documentation and CLI PASS |
| PERF work, I186/I187/I188 splits, experimental I190-A, CI caching | Not applicable | Internal optimization/infrastructure or experimental frontend; no new public tutorial asserted | No benchmark rerun or experimental production claim |

Tutorial and example paths abbreviated in the table are under protos/tutorials/ and protos/examples/ respectively; library/tool guide paths are under docs/guide/. See exact published file list below.

## Validation and publication evidence

- Initial direct execution of every changed standalone learning program: 35 PASS, one FAIL (URI base included a fragment), two imported workers excluded as standalone entrypoints. Corrected URI example and highlighting comment; both targeted reruns passed. Cumulative 36/36 standalone entries passed, including explicit Timing and Network grants. Imported workers exercised through their entrypoints.
- Observed outputs include exact JSON decimal encoding, TOML/CSV serialization, XML events and limit rejection, safe HTML metadata rejection, lossless lexer and highlighting reconstruction, Surface AST kinds and parser errors, return-home 42/4/InvalidReturn/42, Actor reference rejection, and TCP post-abort lifecycle failures.
- Maintainer Maven transcript: 2026-12-03T12:43:17Z, BUILD SUCCESS, 177 tests, zero failures/errors/skips. ProtosSourceDocumentationTest 16; ProtosStandardLibraryDocumentationExtractorTest 18; ProtosDocumentationJsonTest 3; ProtosDocumentationModelTest 8; ProtosCliLearningMaterialsTest 132.
- The CLI learning-material regression checks exit status, nonempty stdout and empty stderr; it does not assert every printed comment. Direct outputs were inspected separately.
- Maintainer confirmed clean git diff --check and all local tests passing, followed by push. No aggregate full-suite count or separate final make check-all transcript supplied. The local relative-link scan was requested; its separate result was not supplied. Historical design and manifest links and stale test example were corrected and inspected against current repository paths. No claim of an independently executed complete anchor/external-link scan.
- Exact published commit and changed-path inventory independently verified through GitHub. All 37 newly added Protos sources contain the required Adaptive Public License Part 5 notice in the published patch; modified return-home lesson preserves existing notice.
- [Push CI](https://github.com/guillermomolina/protos/actions/runs/47114225531) was in progress at verification; no CI PASS asserted. The maintainer explicitly authorized closure based on completed publication and local results.
- Website and devcontainer use the prior released runtime baseline; no downstream edits or release promotion were authorized here. Main-only examples must not be presented as working on v0.4.252. Website/devcontainer refresh remains a distribution-aligned follow-up rather than a duplicate canonical content change.

## Exact product changed paths

- modified: `CHANGELOG.md`
- modified: `README.md`
- modified: `docs/README.md`
- modified: `docs/guide/01-bindings-contexts-and-state.md`
- modified: `docs/guide/02-objects-delegation-and-composition.md`
- modified: `docs/guide/03-closures-methods-and-receivers.md`
- modified: `docs/guide/05-values-identity-equality-and-collections.md`
- modified: `docs/guide/06-modules-and-imports.md`
- modified: `docs/guide/08-futures-and-structured-concurrency.md`
- modified: `docs/guide/10-actors-actorrefs-and-groups.md`
- modified: `docs/guide/11-process-io-filesystems-and-authority.md`
- modified: `docs/guide/README.md`
- modified: `docs/guide/library/README.md`
- modified: `docs/guide/library/cli.md`
- modified: `docs/guide/library/crypto.md`
- added: `docs/guide/library/csv.md`
- modified: `docs/guide/library/html.md`
- modified: `docs/guide/library/http.md`
- added: `docs/guide/library/io.md`
- added: `docs/guide/library/json.md`
- modified: `docs/guide/library/markdown.md`
- modified: `docs/guide/library/networking.md`
- modified: `docs/guide/library/source.md`
- added: `docs/guide/library/toml.md`
- added: `docs/guide/library/uri.md`
- modified: `docs/guide/library/xml.md`
- modified: `docs/guide/tools/package-tool.md`
- modified: `docs/guide/tools/test-tool.md`
- modified: `pom.xml`
- modified: `protos/examples/README.md`
- added: `protos/examples/data/csv-summary.protos`
- added: `protos/examples/data/json-report.protos`
- added: `protos/examples/data/toml-settings.protos`
- added: `protos/examples/data/uri-links.protos`
- added: `protos/examples/html/social-card.protos`
- added: `protos/examples/io/tcp-abort.protos`
- added: `protos/examples/markdown/article-preview.protos`
- added: `protos/examples/modules/resolved-actor/main.protos`
- added: `protos/examples/modules/resolved-actor/worker.protos`
- added: `protos/examples/source/highlighted-html.protos`
- added: `protos/examples/source/source-summary.protos`
- added: `protos/tutorials/02-objects/03-reflective-slots.protos`
- modified: `protos/tutorials/03-closures/03-return-home.protos`
- added: `protos/tutorials/05-collections/06-sets-and-identity-sets.protos`
- added: `protos/tutorials/08-language-interactions/10-resolved-imports.protos`
- added: `protos/tutorials/08-language-interactions/10-resolved-imports/worker.protos`
- added: `protos/tutorials/09-futures/04-deadline-observation.protos`
- added: `protos/tutorials/12-system-resources/08-command-line-options.protos`
- added: `protos/tutorials/15-structured-data/01-json-tree.protos`
- added: `protos/tutorials/15-structured-data/02-json-events.protos`
- added: `protos/tutorials/15-structured-data/03-toml-configuration.protos`
- added: `protos/tutorials/15-structured-data/04-csv-rows.protos`
- added: `protos/tutorials/15-structured-data/05-uri-references.protos`
- added: `protos/tutorials/16-documents/01-structured-html.protos`
- added: `protos/tutorials/16-documents/02-markdown-tree.protos`
- added: `protos/tutorials/16-documents/03-xml-tree.protos`
- added: `protos/tutorials/16-documents/04-xml-events.protos`
- added: `protos/tutorials/16-documents/05-social-metadata.protos`
- added: `protos/tutorials/17-source-analysis/01-lossless-lexer.protos`
- added: `protos/tutorials/17-source-analysis/02-highlighting.protos`
- added: `protos/tutorials/17-source-analysis/03-surface-ast.protos`
- added: `protos/tutorials/17-source-analysis/04-analysis-limits.protos`
- added: `protos/tutorials/18-application-libraries/01-dates-and-durations.protos`
- added: `protos/tutorials/18-application-libraries/02-regular-expressions.protos`
- added: `protos/tutorials/18-application-libraries/03-structured-logging.protos`
- added: `protos/tutorials/18-application-libraries/04-semantic-versions.protos`
- added: `protos/tutorials/18-application-libraries/05-text-encoding-and-style.protos`
- added: `protos/tutorials/18-application-libraries/06-tests-and-assertions.protos`
- modified: `protos/tutorials/README.md`
