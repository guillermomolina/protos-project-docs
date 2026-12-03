# D276 — L2-R1: capability-confined Protos-first Filesystem and Path Standard Library

**Status: RATIFIED DESIGN — 2026-12-03.** Normative publication, product implementation and validation remain pending. This non-normative record does not change `spec/`.

- Owner's exact active-conversation approval: “Apruebo **D276-L2-R1**”.
- Selected proposal: [D276-L2-R1, issue comment](https://github.com/guillermomolina/protos/issues/1268#issuecomment-7388606842); [D276 #1268](https://github.com/guillermomolina/protos/issues/1268).
- Product research baseline: [`6c4f3070b1f5ff17867de276f534bf032d51a221`](https://github.com/guillermomolina/protos/commit/6c4f3070b1f5ff17867de276f534bf032d51a221); this is a research revision, not an implementing revision.
- [Complete selected proposal and research evidence](../../evidence/D276/D276_L2_R1_RESEARCH_AND_OWNER_APPROVAL_2026_12_03.md).
- Living inventory: [INC008 #1267](https://github.com/guillermomolina/protos/issues/1267). Design selection is not implementation evidence.

## Owner constraints and selected scope

The owner objected to needless Core expansion, then rejected the insufficient two-operation L1 scope as disproportionate to the design work, explicitly requesting a useful library with `unzip` as a motivating workload. L2-R1 replaces L1, not the existing Core contract. Preserve Core's four Filesystem selectors, Path representation and File protocols. No new public Core selector, prototype, constructor, error ancestry, syntax, permission flag, scheduler, ambient authority or new guest Filesystem grant. The 25 public additions are:

| Module | Selected functions |
|---|---|
| `std:io/files` (17) | createDirectory, createDirectories, metadata, exists, isFile, isDirectory, isLink, writeNewBytes, writeNewText, copy, copyTree, removeTree, walk, glob, createTemporaryFile, createTemporaryDirectory, setTimes |
| `std:io/paths` (8) | components, parent, name, extension, stem, join, parse, format |

Retain the four existing whole-file helpers. The exact signatures, return values, defaults, failure and cancellation rules, budgets, exclusive creation policy, no-follow requirements, timestamp representation and parsing grammar are in the linked complete selected proposal. In particular:

- Three principal new physical operations: single-directory creation, no-follow metadata and timestamp modification of a selected live authorized writable File. Additional provider integration may be necessary to prove actual safe selection; no claim that exactly three Java edits suffice.
- Metadata distinguishes proven absence from denial/unsupported/invalid/confinement failure; kind and optional size/access/modified times use ordinary frozen data, exact Integer epoch nanoseconds. No fabricated captured metadata.
- All new I/O APIs are Future-returning; composed ordinary source Tasks can fail or cancel after partial committed progress. No transaction, hidden FIFO, compensating deletion by stale name or implicit retry of committed writes.
- Copy is exclusive bounded streaming across explicitly supplied capabilities; copyTree uses a bounded source traversal plan, accepts only regular files/directories and a new target root; removeTree and walk/glob do not descend links, preserve grant root and have bounded traversal. Existing replace supplies atomic replacement within one Filesystem; no new move wrapper.
- Temporaries require explicit Entropy and exclusive creation, named parent and caller custody; no private-mode guarantee or automatic deletion. Late acquisition/cancellation resource-custody proof is mandatory.
- setTimes is on the already selected authorized live writable File, not a re-resolved Path; both timestamps supplied explicitly, provider precision allowed, no silent clamp/overflow or ambient Clock.
- Path utilities operate on downward, authority-free semantic values; parent is a library function, not reflection override or parent traversal component. Strict portable slash parser/formatter is a subset of opaque semantic components, not a change to Path identity.

## Explicit non-selection and future work

Keep INC008 open. Deferred: no-clobber atomic rename, cross-Filesystem move, overwrite/metadata-preserving copy convenience, symlink creation/read target/followed stat, chmod/owner/ACL, path/directory timestamp mutation and touch, namespace sync, append (D170), native-path/file-URL conversion and private-mode/automatic temporary cleanup. ZIP/DEFLATE parsing, CRC and archive extraction policies are independent; synthetic decoded ZIP-entry acceptance tests exercise the selected filesystem library. A lexical extraction subtree is not a new confined capability.

## GITHUB021 invariant/delta review

| Authority | Result |
|---|---|
| D169, AUD021/I094 | Preserve immutable relative downward Path and private carrier; no native path conversion or public Path parent override. |
| D041/D042/D046/D171 | Preserve atomic final-entry replace/remove, stable selected-resource identity, observation without reservation, captured immutable trees and no guest capture/derivation. |
| D170 | No change to positioned write or non-atomic append composition; no atomic append. |
| D241/D242/D205 | Preserve ordinary named arguments and private canonical module member installation; no new module privilege mechanism or public Core slot. |
| D248-B | Explicitly reopen only the previously excluded new operation surface for a full mutable application grant, as disclosed in L2-R1; exact approval covers this bounded delta. No new permission flag, no implicit authority, no relaxation of no-follow/race/mount boundaries, no widening restricted Tool/captured/read-only scopes. |
| D250-B1 | No guest attenuation/derivation, automatic Process/Actor/P/import inheritance or widened derived grants. |
| PLAT072-E / PLAT073-C / I156 | Retain pinned-root openat2, grant-specific Landlock, Java 25 private FFM, existing workers, provider mediation and fail-closed behavior; deterministic moved-parent and actual Native/JVM proof required. |
| Clock/Entropy, IO_CORE and Future/Actor contracts | Explicit entropy, explicit timestamps, no Clock acquisition, no new Future state, no rollback of committed effects, no live File leakage, no transfer or lifetime change. |

Prior exact records: [D248-B](https://github.com/guillermomolina/protos-project-docs/blob/afe0cb9d3304108de80a049c26e2475abac5d50c/docs/project/decisions/tooling/D248_EXPLICIT_CONFINED_FILESYSTEM_CLI_RATIFIED.md), [D250-B1](https://github.com/guillermomolina/protos-project-docs/blob/709fc5ea6570e1f99f7451bca7b62b6a84c2d278/docs/project/decisions/language/D250_SESSION_SCOPED_PROCESS_AUTHORITY_B1_RATIFIED_2026_11_10.md), [PLAT073-C](https://github.com/guillermomolina/protos-project-docs/blob/55e786259762f99f4141975fead63eddc8e798a7/docs/project/decisions/platform/PLAT073_JAVA_25_FFM_AMENDMENT_TO_PLAT072_E.md).

The selected candidate preserves the reviewed invariants except the explicit approved bounded operation expansion. No weaker provider or pathname fallback is approved. Full implementation must establish exact per-change Truffle/GraalPy method, annotation and behavior precedent and prove the stronger no-follow/custody contracts; any genuinely new design choice returns to the owner.

## Delivery and evidence limits

One coherent Standard Library work item owns governed normative publication and implementation, with four bounded implementation blocks: Path/physical primitives; ordinary operations; trees/search; temporaries/timestamps/integral acceptance. Keep the existing public Core shape unchanged. Include exhaustive focal tests, security falsification and real Native/JVM parity, source-first docs/tutorials/examples, final project validation and publication under the human-executor rules. No production code, spec edit, test, build or benchmark was performed in this decision. Research examined affected normative sections rather than a complete line-by-line read of every transversal document; the GraalPy operation precedents are detailed, other systems primarily semantic/API comparisons. No implementation security or performance claim follows from selection.
