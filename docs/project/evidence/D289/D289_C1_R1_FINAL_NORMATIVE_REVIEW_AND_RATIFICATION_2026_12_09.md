# D289-C1-R1 — Final normative review and design ratification

Date: 2026-12-09.
Decision: [D289 #1397](https://github.com/guillermomolina/protos/issues/1397).
PROTOS_REVISION: `e59cdf750d4715aa9e4deb3c14985329fc5653f2`.
Reviewed exact proposal: [immutable R1 packet](https://github.com/guillermomolina/protos-project-docs/blob/d05430cb1b06b4edcf8005d07db0b9c9c37e21fe/docs/project/evidence/D289/D289_C1_R1_RESIDUAL_DECISION_PACKET_2026_12_09.md), blob `b531cf9a200cdc31de8d3a1650d3267678cdaedd`.
Selected record: [D289-C1-R1](../../decisions/language/D289_C1_R1_PORTABLE_INTERNATIONALIZATION_RATIFIED_2026_12_09.md).

## 1. Exact approval provenance

The project owner first selected the C1 direction (see [direction checkpoint](https://github.com/guillermomolina/protos-project-docs/blob/41ce604a55525497638a536e016358b9d62e4a37/docs/project/evidence/D289/D289_C1_DIRECTION_APPROVAL_AND_RESIDUAL_RESEARCH_2026_12_09.md)). After the exact residual decision packet was published and presented, the owner explicitly stated: “Apruebo D289-C1-R1. Continúa con la revisión normativa, ratificación, evidencias, actualización de issues y creación del I según AGENTS.md. No pares hasta que me necesites.” This records active conversational approval, not a purported owner-authored GitHub statement. The owner previously explicitly authorized documentation-repository commit/push for this bounded work. The product reconciliation, implementation, docs, tutorials and examples belong in the same I Issue.

The proposal remains unchanged in scope. This review does not choose additional public features, change resource ceilings, change locale resolution, or reopen a settled invariant.

## 2. Normative source review

Current product main was verified at the above exact commit, identical to the R1 packet baseline. The canonical authority map was read in root AGENTS.md; DESIGN.md including GITHUB010/GITHUB021, COORDINATION.md including GITHUB015, REFERENCE.md, spec/AGENTS.md, protos/AGENTS.md and documentation-repository AGENTS.md were consulted across the investigation and approval stages.

Complete file retrieval and section inventories were obtained at the pinned revision for the following cross-cutting owners. Directly applicable clauses were inspected in full via bounded line reads; the review is a section-based scope/consistency review rather than a claim that every unrelated transitive clause was manually audited line by line.

| Owner | File extent | Blob | Constraint checked |
| --- | ---: | --- | --- |
| [VALUES_AND_COLLECTIONS.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/VALUES_AND_COLLECTIONS.md) | 5251 lines | `547de4111af23d08ed30e47b5bc71554a2b7e7bf` | Exact semantic String/Integer/Array recognition; no Map.recognizes; exact BigInteger modulo; scalar indexing, strict concat, shallow freezing, Map initial associations, insertion-order snapshots, lookup/error semantics and ordinary identity. |
| [OBJECT_MODEL.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/OBJECT_MODEL.md) | 851 | `61c620d6eb26d543e2c91113c214df516e0790e2` | Ordinary receiver/parent/slot rules, structural state, shallow freeze, local-only reflection and deterministic slotNames. |
| [CALLABLES.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/CALLABLES.md) | 1034 | `f5fe08897eb7d81a4efac6c7a1e783d3ad61d481` | Ordinary factories, exact binding of named/default arguments, closure capture, receiver, call/construct forwarding, invocation and control-transfer order. |
| [MODULES.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/MODULES.md) | 1029 | `dbdf066ba3ba01361d368be75be977ea2840bce5` | Ordinary MODULE export slots and private initialization, Actor-local cache, explicit lazy import via existing closures, no global shared guest state. |
| [MATCHING.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/MATCHING.md) | 631 | `88ab44bcc18d106f33320dc14b8ad5c9417cfcfc` | Empty normal Map matcher recognizes true normal Map state without child behavior; preserve ordinary overrides and snapshots. |
| [EXECUTION_AND_CONTROL.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/EXECUTION_AND_CONTROL.md) | 1006 | `b83175f9118fedde39c3300fea20363c27fff247` | Lexical/receiver distinction, left-to-right evaluation, standard iteration, no hidden suspension, ordinary unwind. |
| [ERRORS.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/semantics/ERRORS.md) | 538 | `99bc3c062f6f79ddf1f5828ab38ad786bd355d37` | Generic fresh Error, non-resumable signaling and exact propagation; no taxonomy change or error swallowing. |
| [ACTORS.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/concurrency/ACTORS.md) | 2614 | `4f0093ca85b377cd844d382b41e8b46f5d6d8934` | Pass-by-value complete transfer graph, no automatic Closure transfer or shared mutable state; no new Actors or coordination. |
| [PARALLEL_EXECUTION.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/concurrency/PARALLEL_EXECUTION.md) | 1100 | `d5e70f1f9d2b3a18a34bae2024aa1e243c2effdf` | Existing isolated P snapshots and semantic invisibility of physical sharing; no deep-freeze or transfer privilege. |
| [FUTURES_AND_TASKS.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/concurrency/FUTURES_AND_TASKS.md) | 1348 | `c43b49ea2d58082127e11fcb3573da95704b1d7d` | No implicit Future adoption, await, new task, cancellation or scheduler boundary. |
| [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/io/PROCESS_IO.md) | 821 | `257e94dea81de47d72ccef0347e6070542a7803e` | Explicit Environment/Process acquisition and grants; no environment/FS/Network acquisition through library import. |
| [TEXT_IO.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/io/TEXT_IO.md) | 374 | `d4bd16360af3613a4904145bdc21c38c6ff03fdc` | Separate semantic text, encoding, streams, failure and resource ownership. |
| [TERMINAL.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/io/TERMINAL.md) | 530 | `03a3db08ce5eab710381c3ef58a695728fdbe74c` | No change to Unicode admission, Screen width, styling or RootActor/terminal authority. |
| [WIDGETS.md](https://github.com/guillermomolina/protos/blob/e59cdf750d4715aa9e4deb3c14985329fc5653f2/spec/ui/WIDGETS.md) | 482 | `6ee30a16d91d09c681dd1fdee79ed8e34a04f44e` | Widgets consume ordinary Strings; no translation dependency, layout or widget state change. |

Additional direct boundary reads: CLOCK.md (103 lines), HTML.md (417), COMMANDS.md (363), PROTOS_LANGUAGE_SPEC.md and PROTOS_SPEC_CHANGELOG.md, source and guide contracts for JSON, TOML, CSV and datetime, THIRD_PARTY_NOTICES.md, logging/logger and HTML Limits.protos, existing generated Unicode data and generator references. The actual spec directory listing confirms there are no standalone JSON.md/TOML.md/CSV.md under spec/semantics; use their maintained module documentation, guides (non-normative) and conformance evidence, not guessed spec files. The current standard-library directory list has no i18n module. The blocker registry was inspected; no D289-specific blocker was found.

## 3. GITHUB021 invariant and delta review

| Applicable invariant | R1 consequence |
| --- | --- |
| C1 explicit locale and translator, no ambient mutable state | Preserved; canonical String replaces only the illustrative, previously undecided Locale wrapper. Owner approved exact R1. |
| C1 stable IDs, frozen catalog snapshots, explicit alternatives | Preserved; exact ordinary record/Map shape, first present complete message, wrong kind fails, no silent fallback. Fresh copies of nested plural maps, not a new deep-freeze contract. |
| C1 strict interpolation | Preserved; exact grammar, ASCII names, String-only values, literal insertion, no expression evaluation or syntax changes. |
| C1 plural cardinal nonnegative Integer domain, CLDR pin | Preserved; all 39 groups, 227 non-root keys, exact profile, mandatory other and reachable categories, no Float coercion. |
| C1 number/date/time presentation independent; no UI dependency | Preserved; deferred extension, no temporal/serializer/widget contract changes. |
| D141/D150/D157 | Strict concat, literal String syntax including literal dollar-brace spelling, immutable exact scalar identity and scalar indices retained. No Core interpolation, normalization or grapheme semantics. |
| D136 and standard Map behavior | Preserve duplicate rejection in initial Map literal associations, ordinary subsequent atPut replacement and lookup law. Catalog observes only current materialized Map. The proposal's phrase about source duplicates already collapsed must be read as prior overwrite in a materialized input or prior external parsing, not an exception to D136. No selected behavior changes. |
| LIB013/D253 | Date/Time/Instant semantics, canonical explicit adapters and independent Clock authority retained; no implicit formatting/zone/clock. |
| D242 / Actors / P | Ordinary module objects and captures, independent local state, transfer according to existing complete graph; data can be reconstructed locally without a new JSON requirement. |
| D283/D286/D290/D292 | Terminal Unicode and measurement, ordinary widget presentation and Test Tool behavior remain independent. No required translation of existing tools. |
| Owner production constraints | No production Java, new Core, Truffle or FFI infrastructure, old paths, provider fallbacks or hidden grants. No new PLAT decision. |

The pinned durable records previously found through closure issues were reviewed: D141 `e33b775d10e189d864d449cd37a4db9efbc4bed5`, D150 `3d97a840003a6c758029257639deeb8135c75ae8`, D157 `93e3d4acc3448bd50cff78ee523809c7c528a907`, LIB013-D `282f253235ce6eb954a32b9f5557dcd963771b08`, D283 `0ef794dcc0b58e061ea20a37ef5bf94d38265aeb`, D286 `43e69da64a32fcad0da4018a271339b548a5b1b6`, D290 `e2c44883b3a3f4cadd4b879a3e51d06036671e2b`, D292 `635bcf811001a83b09763bd5ebc353eaa2fae2e4`. No applicable owner-approved invariant is changed; no new semantic decision is required. The exact R1 choices of tag shape, public API, limits and CLDR source are explicitly approved, not silently inherited from direction-only approval.

## 4. Additional analytical upstream evidence

Pinned CLDR 49 commit `96e54b273d2da4ec6fbad350ba19ff23fa24a588`. Re-read plurals.xml and supplementalData.xml. The main parent block contains 149 non-root explicit locale-to-parent edges; the plurals component block is empty. The direct cardinal table contains 227 non-root keys. A read-only independent application of R1's resolution algorithm to the union of direct keys, explicit parent keys and parent values examined 377 distinct identifiers: zero profile violations, zero unresolved identifiers in that union and zero cycles. In addition, unknown zz-ZZ returned no rule, as required. Examples: pt-BR -> pt; pt-PT, pt-AO, pt-Latn-PT and pt-Latn-AO -> pt-PT; kok-Latn-IN -> kok-Latn; hi-Latn -> en (via explicit parents); zh-Hant-MO -> zh; en-Latn-AU -> en. This supplements the prior finite-domain analysis (5,001,743 representatives, zero overlaps). It is not a Protos execution, generated artifact, benchmark or full product conformance test.

## 5. Ratification and implementation boundary

DECISION_APPROVAL_PROVENANCE=PASS.
DECISION_INVARIANT_CONSISTENCY=PASS for exact R1 and the directly relevant reviewed clauses.
EXACT_CANDIDATE_CHANGED=NO.
DESIGN_RATIFICATION=COMPLETE for the explicitly owner-selected design.
PRODUCT_NORMATIVE_PUBLICATION=PENDING.
PRODUCT_IMPLEMENTATION=PENDING.
PRODUCT_VALIDATION=NOT_RUN.

The normative owner proposed in R1 is spec/semantics/INTERNATIONALIZATION.md; reconcile its navigation in PROTOS_LANGUAGE_SPEC.md and any genuinely affected normative owner in the same I implementation change. Preserve the existing grammar, Core model, concurrency, capabilities and text/format contracts. The one independent I follow-up must contain the ordinary Protos modules, private generated data, offline reproducible generation and notices, conformance tests, documentation/tutorials/examples and the specification/product pending changelog fragments. No separate normative Issue or independent implementation slice requiring a new identifier is justified at this stage. No production Java is expected or authorized by this decision. Any unexpected genuinely necessary Java proposal would require prior exact verified method, annotation and behavior precedent in another Truffle language (prefer GraalPy), and a substantive deviation would require a new explicit decision; guest primitives and naming/comment constraints remain binding.

The review retrieved entire cross-cutting normative documents, inventoried their sections and read the directly relevant clauses in bounded ranges. It does not claim a line-by-line manual audit of every unrelated section, full validation of all upstream data, measured footprint, runtime correctness, or local git diff --check. No product files were changed, no product tests/builds run. Connector publication content checks and revision readback are distinct from local validation and Project routing; report any unavailable Project verification explicitly. D289 remains open until the product normative/implementation PR and durable closure evidence are complete.
