# D289-C1 — Direction approval and residual research checkpoint

Date: 2026-12-09.
Live owner: [D289 #1397](https://github.com/guillermomolina/protos/issues/1397).
PROTOS_REVISION (investigated snapshot): `f706f6b9725f87493138831e60461f1d77c61202`.
Product main observed at this checkpoint: `e59cdf750d4715aa9e4deb3c14985329fc5653f2` (PERF078 publication; not a new complete normative review).

**State: OWNER-APPROVED DIRECTION / OPEN RESIDUAL DESIGN. Not ratified. No implementation authorization.**

## Approval provenance and bounded scope

In the active conversation on 2026-12-09, after the comparative investigation and explicitly provisional D289-C1 recommendation, the project owner stated “apruebo D289-C1” and requested Issue updates and durable evidence publication. The owner also explicitly authorized commit/push in this documentation repository and required any eventual implementation to be tracked as an I Issue, with normative reconciliation, documentation, tutorials and examples included in that same Issue. This records conversational approval, not a purported owner-authored GitHub comment.

The selected direction is **Explicit, portable and incremental Protos-first internationalization**:

- Ordinary Standard Library facilities, independent of UI, with explicit locale and translator choices; no ambient process-, Actor- or Task-global mutable locale. Locale identification and availability of locale data are distinct.
- Immutable catalog snapshots of admitted ordinary data, not aliases to caller-owned mutable containers. Stable exact String message identifiers express contextual distinctions; explicit ordered catalog alternatives, first match wins, absent message signals ordinary Error, and an existing empty translation is not absent.
- Named, String-only interpolation; literal substitutions are never evaluated or recursively interpreted. No Core interpolation syntax, implicit textual conversion, normalization, or locale-sensitive change to ordinary String or numeric operations.
- Initial cardinal pluralization for nonnegative Integers using versioned generated CLDR data. Selection belongs to the language of the complete message found, not the originally requested language; no mixing variants across catalogs. No implicit numeric formatting or conversion through Float.
- Separate translation from regional number/date/time presentation. Preserve the existing temporal value model, explicit clock authority, machine-readable serializers and exact String semantics. Regional formatting is a subsequent bounded extension, not an initial full Intl implementation.
- No new production Java, Core, Truffle, FFI, native provider or hidden provider fallback. No implicit environment, filesystem, network or clock acquisition. Lazy feature-specific data acquisition, with no initialization cost for nonusers; actual distribution footprint remains to be measured.
- TUI, GUI, WUI, CLI, services and documents consume translated Strings through their ordinary APIs; presentation admission, escaping, shaping, collation, segmentation, normalization and layout remain independent. No requirement for I202 or mandatory UI integration.

The previous packet's module names (`std:i18n/locale`, `catalog`, `translator`, `plural`, later `number` and `datetime`), factory/selector examples, precise representation, and CLDR 48.2 were illustrative proposals. The packet expressly deferred the exact public surface, language-tag grammar, resource limits, plural representation and data release selection. Approval does not settle those residual questions or ratify the contract.

## Comparative research retained

The conversational comparison considered A (ambient locale), B (host/ICU facade), C (explicit incremental Protos library), D (complete CLDR/MessageFormat upfront) and E (application-local maps/defer). A violates explicit locality; B exposes portability/provider risk; D imposes speculative surface and data cost; E risks duplicated incompatible lookup/interpolation and migration. C permits additional independent formatters without changing the catalog or authority model.

The preliminary twelve-dimension scores in DESIGN.md order were:

| Candidate | Correctness | Alignment | Proportionality | Growth | Future | Scale | Simplicity | Portability | Resources | Failure | Reversibility | Maturity | Sum |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 1 | 1 | 3 | 2 | 2 | 2 | 3 | 2 | 4 | 2 | 1 | 4 | 27 |
| B | 3 | 2 | 4 | 3 | 3 | 4 | 4 | 2 | 3 | 3 | 2 | 4 | 37 |
| C | 5 | 5 | 5 | 5 | 5 | 5 | 4 | 5 | 4 | 5 | 5 | 4 | 57 |
| D | 5 | 3 | 1 | 3 | 5 | 4 | 1 | 5 | 2 | 3 | 3 | 2 | 37 |
| E | 3 | 4 | 4 | 2 | 2 | 2 | 4 | 5 | 5 | 2 | 2 | 4 | 39 |

D's sum corrects the conversational arithmetic (39 was printed). These are qualitative estimates, not measured results; high confidence in locality constraints, medium confidence in unmeasured implementation/resource costs. Complete per-candidate justification and confidence, hybrid alternatives and residual falsification remain required before final ratification.

Primary-source reference leads, with Python gettext, Java and Unicode/ECMA documentation rechecked at this checkpoint:

- [Python gettext](https://docs.python.org/3/library/gettext.html) (explicit translation objects, context and fallback); [Python locale](https://docs.python.org/3/library/locale.html) (ambient locale counterexample).
- [Java ResourceBundle](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/ResourceBundle.html) (default-host-locale fallback is not selected); [DateTimeFormatter](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/time/format/DateTimeFormatter.html) (immutable explicit formatting).
- [ECMA-402](https://402.ecma-international.org/13.0/) (separate Intl operations and implementation-defined locale data).
- [Go x/text/message](https://pkg.go.dev/golang.org/x/text/message), [.NET CultureInfo](https://learn.microsoft.com/en-us/dotnet/api/system.globalization.cultureinfo), [Fluent](https://projectfluent.org/) (local translators, resource/format culture distinction, declarative message languages; further primary-source review required).
- [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646), [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647) (tag identification versus matching; exact profile remains open).
- [UTS #35 core](https://www.unicode.org/reports/tr35/), [numbers and plurals](https://www.unicode.org/reports/tr35/tr35-numbers.html), [MessageFormat](https://www.unicode.org/reports/tr35/tr35-messageFormat.html), [CLDR release table](https://cldr.unicode.org/index/downloads), [CLDR 48 release notes](https://cldr.unicode.org/downloads/cldr-48). CLDR 48.2 is a candidate, not an approved baseline; patch releases exist and exact data/license/version must be selected and recorded.
- [GraalVM Native Image documentation](https://www.graalvm.org/latest/reference-manual/native-image/) (host locale availability is not a suitable portability contract; exact distribution behavior still needs review).

## Source and invariant evidence

The original investigation used targeted reads and source searches at the investigated revision, not whole-document coverage of every relevant owner:

- [VALUES_AND_COLLECTIONS.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/semantics/VALUES_AND_COLLECTIONS.md): exact Unicode scalar sequence, strict concat, shallow freezing and ordinary identity. Preserve [D141 #569](https://github.com/guillermomolina/protos/issues/569), [D150 #588](https://github.com/guillermomolina/protos/issues/588), [D157 #618](https://github.com/guillermomolina/protos/issues/618).
- [MODULES.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/semantics/MODULES.md), [ACTORS.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/concurrency/ACTORS.md): Actor-local module state and complete transfer graph, including delegation parent. A frozen wrapper does not make Closures transferable. Pass ordinary transferable data and reconstruct locally; no JSON transport requirement or new transfer privilege.
- [ERRORS.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/semantics/ERRORS.md), [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/io/PROCESS_IO.md): ordinary error and explicit bootstrap authority; no implicit Process/environment acquisition.
- [Date module](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/protos/lib/datetime/date/module.protos), [datetime guide](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/docs/guide/library/datetime.md): existing frozen ordinary values and no locale formatting; preserve [LIB013 #430](https://github.com/guillermomolina/protos/issues/430).
- [TERMINAL.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/io/TERMINAL.md), [WIDGETS.md](https://github.com/guillermomolina/protos/blob/f706f6b9725f87493138831e60461f1d77c61202/spec/ui/WIDGETS.md): preserve [D283 #1390](https://github.com/guillermomolina/protos/issues/1390), [D286 #1393](https://github.com/guillermomolina/protos/issues/1393), [D290 #1399](https://github.com/guillermomolina/protos/issues/1399) and [D292 #1428](https://github.com/guillermomolina/protos/issues/1428). [INC001 #994](https://github.com/guillermomolina/protos/issues/994) is a motivating cross-reference, not a dependency.
- Root AGENTS.md, DESIGN.md, REFERENCE.md, COORDINATION.md, spec/AGENTS.md, protos/AGENTS.md, Standard Library guide and documentation repository path policy were consulted.

No conflicting invariant was intentionally reopened. The direction-level check preserves these identified invariants; final GITHUB021 consistency and GITHUB010 exhaustive coverage are still pending. Durable-record searches in the prior investigation returned no results for the queried identifiers; that is not proof of absence. No builds, tests, generated CLDR artifacts, runtime probes or size measurements were performed. The earlier interactive plural and number examples are illustrations only, not conformance evidence.

## Residual work within D289

1. Read the complete directly applicable normative owners and find/pin the relevant durable decisions; reconcile the exact current product baseline, including numeric, text I/O, format, module and Actor/P contracts.
2. Compare minimal tag-as-String versus frozen Locale, exact BCP 47 profile, canonical casing, aliases/extensions/private use, validity versus data availability, explicit fallback and CLDR parent mapping.
3. Settle the minimal public API, admitted semantic values, identity/recognition, catalog representation, snapshot depth, duplicate observability, singular/plural mismatch and error precedence, exact template grammar, argument validation and output bounds.
4. Choose a stable CLDR release and supported language/region scope, rule generation and lazy distribution, reproducible provenance/license, exact integer operands/categories, unsupported data handling, and deterministic conformance vectors. Measure footprint and account for unbounded Integers. In particular, Spanish cardinal many must not be reduced to only one/other for arbitrary integers.
5. Complete comparative scoring and stress cases: large catalogs, concurrent Tasks/Actors, different formatting and translation preferences, fallback across languages, malformed templates, literal substitution, missing/empty entries, shallow freeze, deterministic failure, no authority on import, JVM/Native parity. Reject speculative general-purpose message evaluation.
6. Present the exact residual candidate for explicit owner approval, then complete ratification and handoff. No new implementation Issue until its contract is ready. The future I Issue owns normative reconciliation and implementation in the same product PR, including generated-data notices, tests, user documentation, tutorials and examples. No separate normative Issue. No new hierarchy, priority or assignee inferred.

DECISION_APPROVAL_PROVENANCE=PASS for direction only.
DECISION_INVARIANT_CONSISTENCY=NOT_FINAL.
GITHUB010_EXHAUSTIVE_RESEARCH=INCOMPLETE.
RATIFICATION=NOT_COMPLETE.
PRODUCT_VALIDATION=NOT_RUN.
