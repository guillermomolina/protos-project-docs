# D294-C1-R4 — Final design audit and exact selection

Date: 2026-12-10
Product research revision: [`4617718b1758aa02b80eb490252598a1702bf9d5`](https://github.com/guillermomolina/protos/commit/4617718b1758aa02b80eb490252598a1702bf9d5)
Issue: [D294 #1462](https://github.com/guillermomolina/protos/issues/1462)

## Authority and scope

The owner selected [R3](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7586379230) and then explicitly
approved [R4](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7587460917) in [the recorded owner statement](https://github.com/guillermomolina/protos/issues/1462#issuecomment-7587645548):
`apruebo D294-C1-R4, investiga exhaustivamente, no pares hasta que no me necesites`.
The historical [R3 candidate and full approval chain](D294_C1_R3_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_10.md)
and [R4 falsification](D294_C1_R4_SCREEN_REPRESENTABILITY_FALSIFICATION_2026_12_10.md)
remain immutable evidence. R4 replaces only the R3 clause 2 external Error
discrimination mechanism. All other C1/P2/R1/R2/R3 and KISS decisions remain
selected. No extra API, behavior, authority or implementation technique is
selected in this audit. The [maintained decision](../../decisions/language/D294_C1_R3_EDITOR_CONTRACT_SELECTED_2026_12_10.md)
links the exact source records.

This is the concluding technical design review, not normative product
publication or evidence of an implementation. The full design is selected.
Formal Issue closure remains subject to GITHUB015/GITHUB020 verification.
The owner previously authorized bounded direct publication of D294 records
in this repository.

## Governing-document review

The complete primary contracts of the editor's direct library surfaces were
reviewed across the D294 investigation at the pinned product revision,
using segmented reads where necessary: FILESYSTEM (sections 18, 20, 21),
TERMINAL (sections 1–10), WIDGETS (sections 1–9 and the separately ratified
D293 delta), CLIPBOARD (sections 1–10), SOURCE_ANALYSIS (module lifecycle,
lexer, highlight and parser), TEXT_IO (sections 14–17, including strict
one-shot codecs), and the applicable Process/IO/byte/Entropy contracts.
Transversal owners were inventoried and governing clauses inspected; this
is not a claim that every unrelated Core or concurrency clause was reread
line by line. The final review expands earlier partial review with the
specific interactions below. No unresolved contradiction requiring another
owner selection was identified within this reviewed boundary.

| Owner (revision-bound) | Constraint and reconciliation outcome |
|---|---|
| [FILESYSTEM.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/FILESYSTEM.md), §§18,20.1–20.5,21 | Stable selected File; no follow; capability confinement; existing D280 environmental assumptions are not proof of ordinary access profile. R2 adds explicit, separate host assurance only for publication. R3 adds two library operations; the exact 21-operation list and all-Future wording must be updated by I207 for the explicit receipt-returning exception, not Core. Existing replace/remove unchanged, no implicit transaction or namespace durability. |
| [IO_CORE.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/IO_CORE.md), §§1–4,8–9,13 | Invalid read arguments fail the returned Future; receipt construction is synchronous as expressly selected. Retain exact operation and close Futures; no new state or implicit suspension. No extension of D112/D121 cleanup authorization to ordinary namespace work. |
| [BYTE_IO.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/BYTE_IO.md), §§3,5–7,10–12 | Positive bounded read request, short reads and null EOF; read at most maxBytes+1, no partial success on failure. Snapshot Bytes before scheduling; await chunks and sync; do not retry an uncertain prefix or close. File sync is not directory sync. |
| [TEXT_IO.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/TEXT_IO.md), §§14–17 | Strict UTF-8; default decoder consumes one initial BOM, default encoder emits none. Preserve BOM as data using the existing synthetic-leading-BOM composition. Do not frame with readLine (loses exact terminators). Preserve CR/LF/CRLF and exact scalar text. |
| [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/TERMINAL.md), §§1–10 | Screen RootActor custody, no fallback, logical geometry only, wide-cell overwrite, nontransferability, explicit present, style approximation and bounded polling unchanged. R4 is the explicit amendment to §4.4 and linked §5 admission wording; true-mode null does not change put. R3 editing keys are explicit opt-in. |
| [WIDGETS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/ui/WIDGETS.md), §§1–9; [D293 exact candidate](https://github.com/guillermomolina/protos-project-docs/blob/7699a77a9c6cf95f47569803cdb34b6993b2f76a/docs/project/evidence/D293/D293_C1_R1_EXACT_RESIDUAL_CANDIDATE_2026_12_10.md) | Reuse ordinary receiver-local construction and structural reflection, shared per-operation guard, borrowed regional presentation, caller-owned focus/dispatch/clear/present/close. No new role or TextBox change; keep I206's compatibility contract. |
| [CLIPBOARD.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/CLIPBOARD.md), §§1–10 | Exact explicit Wayland socket/seat, libc, limits, strict UTF-8; null means absent selection, empty String distinct. Poll cooperatively; no background service or promise after close; independent internal clipboard. No FFI bypass of Filesystem. |
| [SOURCE_ANALYSIS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/SOURCE_ANALYSIS.md) | Existing recovering Highlight.runs, scalar positions and exact raw text; no execution or authority, no duplicate frontend. Only LexerLimitError selects explicit unhighlighted view; other failures propagate. |
| [OBSERVABLES.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/OBSERVABLES.md), §§1–7 | Synchronous callbacks/guards already defined. Not required by one ordinary model and sequential redraw. No new observer or forced notifications. |
| [PROCESS_IO.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/PROCESS_IO.md), §§22–26,28 and grant clauses; [ENTROPY.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/io/ENTROPY.md), §§1–5 | Bootstrap slots absent without host grants; exact argument data; no import/Actor inheritance; no embedding change. D292 Tool authority is a narrow precedent, not a generic privilege. Editor uses fixed authorized ncursesw/libc; no extra Timing grant is necessary for existing synchronous Screen polling. Host guarantee is not a guest Boolean that manufactures authority. |
| [FFI.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/FFI.md), authority and binding/admission clauses | Native aliases are trusted host authority, never a confined Filesystem substitute. Ordinary provider admission Errors are not distinguishable by Error ancestry; R4 separates representability from operational failure at the classification point. No new ABI for R4. |
| [OBJECT_MODEL.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/OBJECT_MODEL.md), §§2–3,22–24/reflection; [CALLABLES.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/CALLABLES.md), capture/invocation/construction; [MODULES.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/MODULES.md), module identity/initialization | Ordinary construction, receiver-local state, shallow freeze, Actor-local inert imports, no hidden special family. The outcome Closure reads its own captured state; no public return-home or scheduler machinery. |
| [VALUES_AND_COLLECTIONS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/VALUES_AND_COLLECTIONS.md), String/Array/Bytes/Integer rules | Scalar offsets and strict semantic membership; immutable exact Strings, fresh frozen boundaries/selection; explicit byte snapshot/comparison, no assumption of host-unit indexing or identity equality. No Core grapheme operation. |
| [ERRORS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/ERRORS.md), §25; [EXECUTION_AND_CONTROL.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/semantics/EXECUTION_AND_CONTROL.md), cleanup | Ordinary nonresumable handling, exact Error identity and precedence; use local handlers in cleanup to record diagnostics, not hidden suppression or retry. R4 default strict failure behavior preserved. |
| [FUTURES_AND_TASKS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/concurrency/FUTURES_AND_TASKS.md), §§23–29; [ACTORS.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/concurrency/ACTORS.md), §§16,24A,24L,32; [PARALLEL_EXECUTION.md](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/spec/concurrency/PARALLEL_EXECUTION.md), isolation | Waiter cancellation does not cancel producer, pending commit must be observed in existing ensure unwind; structured Task completion follows cleanup. No generic mask, detach, new Actor or P authority. Receipt graph contains Future and Closure and is nontransferable under existing rules; ordinary editor/model follows existing graph/reflective rules. |

Reviewed governing instructions: AGENTS.md, AGENTS.work/DESIGN.md,
COORDINATION.md, REFERENCE.md, TOOL.md, LIBRARY.md, IMPLEMENTATION.md,
spec/AGENTS.md and protos/AGENTS.md. Relevant actual implementation
evidence: Files module and its existing release helper; Screen
Resources/Unicode/Abi and existing strict measurement; widget
Structure/Layout/Rendering/Interaction and ordinary receiver state; existing
source lexer/highlighter and generated Unicode data; existing CLI bundled
dispatch and filesystem bridge/native provider. No product file was edited.

## Comparative confirmation (GITHUB010)

This is a post-selection consolidation of the earlier comparative work,
not a new candidate approval. Primary sources rechecked:
- [GNU Nano manual](https://www.nano-editor.org/manual.html): small terminal
  editor, explicit mark, undo, internal clipboard, search; motivates accessible
  commands without a large framework.
- [Micro key reference](https://github.com/micro-editor/micro/blob/master/runtime/help/defaultkeys.md),
  blob `7e2440e0ee6727ff75e3cfe96ab55cfa81d0e1e5`: conventional shortcuts,
  function keys and selection. Useful UX contrast, not a reason to require raw
  modifier handling or Ctrl+S/Ctrl+Q.
- [CodeMirror state](https://github.com/codemirror/state/blob/main/src/state.ts),
  blob `f83d92f9f00cb4c9a5567728658c6602afcbdcd2`, and
  [view](https://github.com/codemirror/view/blob/main/src/editorview.ts),
  blob `63cbfaad67877dc128c498651719a9fe6dafc3ff`: document/selection and
  viewport separation. Do not import its immutable transaction framework
  when ordinary local mutation suffices.
- [Turbo Vision](https://github.com/magiblot/tvision/blob/master/include/tvision/editors.h),
  blob `166d45ef1420feecf50e90cf0c98abfc38a8b3e1`: TEditor is a TView with
  gap/selection state, TFileEditor derives from it. Useful reusable terminal
  precedent; avoid requiring a full view framework or coupling file authority
  to reusable model.
- [Neovim backupcopy](https://github.com/neovim/neovim/blob/master/runtime/doc/options.txt),
  blob `3ab1c57be625f46c2232e58cddb33924d745c276`: replacement vs copy and
  hardlink/symlink behavior are distinct policy, not transparent save.
- [Emacs file/interlocking manual](https://github.com/emacs-mirror/emacs/blob/master/doc/emacs/files.texi),
  blob `1aa046996129e6132cd22e0ad94305aca793219d`: warn on external changes,
  cooperative locking cannot prove exclusion of arbitrary writers.
- [Qt QSaveFile](https://doc.qt.io/qt-6/qsavefile.html): prepared replacement
  and explicit direct-write fallback. Protos rejects that fallback.
- [Python atomicwrites](https://python-atomicwrites.readthedocs.io/en/latest/):
  same filesystem staging; link/unlink no-clobber has two-name interval,
  permissions may change, directory sync separate.
- [Rust tempfile](https://docs.rs/tempfile/latest/tempfile/struct.NamedTempFile.html):
  persist_noclobber and independent cleanup/security limitations.
- [Go renameio](https://github.com/google/renameio): atomic creation/
  replacement distinct from durable storage.
- [Python tempfile](https://docs.python.org/3/library/tempfile.html):
  exclusive private creation precedent; Protos keeps its one-attempt rule.
- [Linux ACL](https://man7.org/linux/man-pages/man5/acl.5.html) and
  [listxattr](https://man7.org/linux/man-pages/man2/listxattr.2.html):
  mode bits alone do not prove access equivalence, attributes may be omitted
  from enumeration. Supports approved explicit R2 trust boundary.
- [Unicode UAX29 revision 47](https://www.unicode.org/reports/tr29/tr29-47.html):
  Unicode 17 default boundaries, finite-state implementation allowed,
  distinguish scalar positions from grapheme segmentation. Do not upgrade
  Unicode version implicitly.

### Architecture comparison

Qualitative 1–5 scores, with short justifications in each cell. Confidence
MEDIUM overall (no performance measurements); invariant failures and
observed API restrictions HIGH. A=defer/status quo, B=private Screen editor,
C=selected ordinary model plus borrowed regional presentation,
D=full generic editor/UI framework, E=pure model only with no reusable
terminal presentation.

| Criterion | A | B | C | D | E |
|---|---|---|---|---|---|
| Correctness | 1 no editor | 3 useful but coupled | 5 explicit boundaries | 4 can implement | 2 no complete tool |
| Protos alignment | 4 no changes | 3 tool-local duplication | 5 ordinary composition | 2 speculative framework | 4 ordinary model |
| Present proportionality | 2 need unmet | 5 minimal UI | 5 two actual consumers | 1 excess surface | 3 incomplete |
| Incremental growth | 2 later start | 2 extract later | 5 substitute buffer | 3 extension burden | 4 add view later |
| Future resilience | 3 uncommitted | 2 file/UI coupling | 5 separate authorities | 2 framework lock-in | 4 pure model |
| Scalability | 1 no solution | 3 one view | 4 bounded/private buffer | 5 richer features | 4 pure buffer |
| Simplicity | 5 no new code | 4 direct | 4 small contracts | 1 extra institutions | 5 minimal model |
| Portability | 5 no coupling | 2 terminal-specific | 4 pure model, backend separate | 3 abstract but broad | 5 pure |
| Resource cost | 5 none | 4 one loop | 4 bounded history, no extra Actor | 2 framework overhead | 4 bounded model |
| Failure/operability | 1 need unmet | 3 local policies | 5 precise separation | 3 more interactions | 2 no saving/UI |
| Deferral/migration | 2 whole feature later | 2 split later | 5 private evolution | 2 API burden | 3 add view |
| Evidence/risk | 5 no change | 4 existing Screen | 4 precedents, integration pending | 2 unneeded unknowns | 4 ordinary operations |
| Total | 36 | 37 | 55 | 30 | 44 |

A/E do not deliver the requested Tool; B defers a real reuse boundary and
risks rewriting editing logic for Test Tool; D has a noncompensating
overengineering red flag. C is smallest sufficient: no callback layer,
multi-document service, editable tree, general menu system, observer,
scheduler, provider factory or GUI/LSP.

### Publication comparison

A=in-place overwrite, B=naive staging and replace, C=selected private stage
and verified ordinary access profile under R2, D=general ACL/xattr/metadata
replication subsystem, E=new files only. Confidence MEDIUM for feasibility,
HIGH for rejected invariants. Scores do not waive mandatory safety gates.

| Criterion | A | B | C | D | E |
|---|---|---|---|---|---|
| Correctness | 1 partial data loss | 2 permissions/no-clobber gap | 5 fail closed and exact outcome | 3 proof incomplete | 2 cannot edit existing |
| Protos alignment | 3 existing file ops | 3 existing replace | 5 existing capability/ordinary composition | 1 speculative security API | 4 narrow |
| Present proportionality | 4 minimal | 4 minimal | 4 two necessary operations | 1 broad subsystem | 2 unmet need |
| Incremental growth | 2 rewrite save | 2 change contract | 5 add providers later | 2 wide APIs first | 3 extend save later |
| Future resilience | 2 destructive | 2 access loss | 5 explicit provider refusal | 3 metadata coupling | 3 narrow |
| Scalability | 4 low memory | 4 staging | 4 bounded explicit payload | 2 metadata costs | 4 staging |
| Simplicity | 5 direct | 4 simple but unsafe | 4 narrow profile | 1 general policy | 5 one case |
| Portability | 4 ordinary write | 3 provider rename | 3 Linux initial, portable contract | 1 host-specific security | 3 provider dependent |
| Resource cost | 5 no stage | 4 one stage | 3 bytes/stage/sync as needed | 1 repeated metadata | 4 new stage |
| Failure/operability | 1 old file damage | 2 ambiguity | 5 actual outcome/cleanup | 2 uncertainty | 4 no clobber |
| Deferral/migration | 2 unsafe compatibility | 2 upgrade behavior | 5 no generic API to undo | 1 entrenched policy | 2 existing-file rewrite |
| Evidence/risk | 5 established | 4 established primitive | 3 provider changes not validated | 1 no complete proof | 4 precedents |
| Total | 38 | 36 | 51 | 19 | 40 |

A/B fail P2/R1, D is both disproportionate and insufficient to prove all
relevant access constraints, E misses ordinary editing. C costs explicit
authorization, data snapshot, staging and file sync only for the save use
case. It rejects profiles that cannot be established. Strongest objection:
the conservative profile restrictions and 1MiB initial budget may make
ordinary editing less convenient than other editors. That is deliberate;
expand provider/profile support or private buffer representation on actual
evidence without weakening normal Save or changing selection/receipt
semantics. No directory durability promise or generic CAS/lock added.

### R4 comparison

Previously selected strict default and unsupported-data projection preserved.
A=catch ordinary Error, B=change error taxonomy, C=separate public width
query, D=selected optional Boolean. Confidence HIGH for Error ambiguity and
current private null classifier, MEDIUM for implementation details.

| Criterion | A | B | C | D |
|---|---|---|---|---|
| Correctness | 1 hides failures | 3 changes default | 5 explicit result | 5 actual classifier result |
| Protos alignment | 2 heuristic | 3 new category | 4 ordinary query | 5 existing query |
| Present proportionality | 3 small but wrong | 2 new taxonomy | 3 extra selector | 5 one parameter |
| Incremental growth | 1 unreliable | 3 category evolution | 4 reuse helper | 5 retain default |
| Future resilience | 2 ambiguity | 3 new ancestry | 4 separate query | 4 explicit policy |
| Scalability | 3 throwing path | 3 throwing path | 4 ordinary result | 4 ordinary result |
| Simplicity | 3 heuristic | 3 taxonomy | 3 duplicate surface | 5 one optional |
| Portability | 3 backend errors vary | 4 taxonomy | 4 Screen-bound | 4 Screen-bound |
| Resource cost | 2 exception per rejection | 2 exceptions | 4 reuse possible | 4 one classification |
| Failure/operability | 1 masks provider Error | 3 old callers affected | 5 clear outcome | 5 clear outcome |
| Deferral/migration | 1 fix later | 2 compatibility break | 4 additive | 5 default preserved |
| Evidence/risk | 1 falsified | 3 feasible | 4 feasible | 5 existing private null |
| Total | 23 | 34 | 48 | 56 |

A violates the no-swallow invariant. B changes the existing immediate
Error parent contract. C is viable but has unnecessary public surface.
D is the selected minimal explicit option. Strongest objection: one extra
optional argument on a previously strict query. It preserves old semantics
and avoids a second classifier; a dedicated richer query can be added later
only if a real use case warrants it.

## Counterexamples and future scenarios

- Inserting/removing a combining scalar can merge neighbouring graphemes;
  private reversible history restores raw scalar intervals, then validates
  restored selection. CRLF is one grapheme and one line terminator. A
  standalone combining mark/control remains exact data but projects to '?'.
  Do not assume width additivity when concatenating separate cluster draws.
- A valid Unicode String with unsupported glyph is not an operational
  failure. R4 true mode returns null only from real admission classification;
  wrong Boolean/type, closed or broken Screen, FFI admission and locale
  restoration failure remain actual failures. Strict callers and put remain
  unaffected. Reverse is logical requested style, not guaranteed physical
  rendition; a visible caret can use ordinary explicit glyph decoration.
- New document with trailing newline has an editable final empty logical
  line; actual line representation is private. Undo to saved bytes is
  clean independently of monotonic revision; no automatic normalization.
  One document up to 1MiB, bounded history, no full IDE or speculative
  multi-view sharing. Large line/document stress and responsiveness are
  explicit I208 measurements, not asserted performance.
- Metadata absence is only proven absence; read refusal never becomes blank
  file. A file added after observing absence loses to exclusive publication
  if occupied at cutover. A matching byte observation is not CAS; R2
  conditions and explicit conflict limitations preserved.
- Ordinary creation may commit before open result, or close may fail after
  release. Retain actual stage custody/path and acquired/late acquired
  resources, never infer failed open means absent, never retry uncertain
  destruction or delete ambiguous pathname. A successfully published target
  is never rolled back because cleanup fails; possible leftover stage link
  may cause future single-link validation to refuse until handled explicitly.
- Task cancellation before start has no target effect. While waiting,
  cancellation of the Task is distinct from cancellation of producer; keep
  exact Future and observe commitment during existing ensure unwind. Install
  ensure before possible waits (including cleanup waits), retain already
  committed close Future. On actor termination D112/D121 authorize lifecycle
  close, not new namespace mutation. Refused cleanup is reported as leftover,
  not a fabricated success. No forced-termination guarantee.
- Independent library calls need no global ordering. Same-Actor
  non-suspending model operations and one application event loop give
  straightforward local reasoning; no ordinary object references cross
  Actor boundaries and receipt cannot transfer. CPU-only clients import
  pure graphemes/editor without native or I/O authority.
- Other platforms and embeddings keep their existing grants; publication
  unsupported unless provider establishes the selected profile, never NIO
  downgrade or FFI host-path escape. Future supported providers may add same
  contract. Multi-document or shared editable views, richer keyboard,
  clipboard backend, incremental highlighter, large buffers, recovery and
  directory durability remain deferred. A private line model can become
  gap/piece representation without public migration; shared concurrent
  editing/transaction semantics require their own later decision.

## GITHUB021 invariant and delta conclusion

| Approved invariant | Disposition |
|---|---|
| C1 pure reusable editing, specialized borrowed TUI and separate application ownership | Preserved |
| P2 private stage from creation, original preservation before commit, exclusive new-target publication | Preserved |
| R1 ordinary profile preservation/refusal, exact comparison, explicit race limits, actual outcome and cleanup | Preserved except the explicitly approved R2 proof boundary |
| R2 explicit genuine host assurance, no guest assertion or downgrade | Preserved |
| R3 surface, limits, selection, history, receipt, CLI and application policy | Preserved except R4 discriminator |
| R4 opt-in null classification, strict default and operational failures | Explicitly selected by owner; replaces only R3 external Error catching |
| KISS / Protos-first / no invented Java / no Core or infrastructure addition | Preserved as binding implementation gates |

No new owner decision is introduced by this audit. Normative publication
belongs to the implementation owners in the same slices as tests, docs,
tutorials and examples; do not invent a separate reconciliation issue.

## Implementation feasibility and gates

Actual method-level precedent rechecked at pinned GraalPy revision
`2ab4685926ebc3529c95999995fc88bc11065b7e`:
[NativePosixSupport.java](https://github.com/oracle/graalpython/blob/2ab4685926ebc3529c95999995fc88bc11065b7e/graalpython/com.oracle.graal.python/src/com/oracle/graal/python/runtime/NativePosixSupport.java)
openat L772–777, fsync L1097–1102, fstat L1189–1194, unlinkat L1300–1305,
linkat L1314–1319, mkdirat L1350–1355, renameat L1625–1630, fchmod
L1691–1696, uid/gid L1943–1965 (Override and TruffleBoundary).
[Guest tempfile.py](https://github.com/oracle/graalpython/blob/2ab4685926ebc3529c95999995fc88bc11065b7e/graalpython/lib-python/3/tempfile.py) L256/L435
uses private creation modes 0600/0700. Existing Protos native provider
[ProtosLinuxConfinedFilesystemNative.java](https://github.com/guillermomolina/protos/blob/4617718b1758aa02b80eb490252598a1702bf9d5/src/main/java/com/guillermomolina/protos/execution/host/io/ProtosLinuxConfinedFilesystemNative.java)
L93/L96 has ordinary creation modes, stat layout L164–167 has link count/
mode/uid/gid, L236 record lacks several fields, L494 existing confined
selection, L676 rename, L716 directory create. These are operation-level
precedents, not a blanket proof of Java provider/bridge/CLI edit equivalence
or permission profile security. I207/TOOL019 must establish every proposed
production Java method/annotation/behavior correspondence before editing;
no invented infrastructure, no guest int, no legacy/bypass. I208 R4 uses
existing Protos classifier, no new Java or ABI identified.

- I207 [#1463](https://github.com/guillermomolina/protos/issues/1463): R3 clause 3, own
  FILESYSTEM/authority interaction, read bounds, actual filesystem and
  permission checks, no-clobber, sync/close, custody/cancellation and real
  JVM/Native acceptance.
- I208 [#1464](https://github.com/guillermomolina/protos/issues/1464): R3 clauses 1–2 plus
  approved R4; shared Unicode 17 algorithm, GraphemeBreakTest, editor/history
  and regional presentation, strict old Screen regressions, optional
  null-classification and actual provider/restore failures. I206 #1460
  remains direct prerequisite.
- TOOL019 [#1465](https://github.com/guillermomolina/protos/issues/1465): R3 clause 4,
  selected CLI grants, no additional Timing grant absent necessity,
  single event loop, explicit save outcomes, PTY interruption and restoration,
  JVM/Native packaging. Consumes I207 and I208; do not duplicate transitive
  dependencies. I194 portable route remains independent.

## Coordination and evidence boundaries

Project routing confirmed from successful repository-owned Project status
sync jobs at the product revision: D294
[run 48552096896](https://github.com/guillermomolina/protos/actions/runs/48552096896/job/149171521457)
reports ISSUE_INTAKE PASS, Ready, priority unset; I207
[run 48551933894](https://github.com/guillermomolina/protos/actions/runs/48551933894/job/149170949878),
I208 [run 48551939401](https://github.com/guillermomolina/protos/actions/runs/48551939401/job/149170966927),
TOOL019 [run 48551945562](https://github.com/guillermomolina/protos/actions/runs/48551945562/job/149170986153)
report intake PASS, item added, Blocked and priority unset. These are
observed workflow results, not manually inferred Project state. No native
parent intended for these independent works. Exact direct native blocked-by
edges remain to be established via an interface with mutation support:
1463->1462; 1464->1462 and 1460; 1465->1463 and 1464.
The connector's GET results were empty and no mutation action is available;
do not claim dependency reconciliation or release downstream work before
required coordination is verified.

No product build, test, PTY or benchmark performed. The records are
non-normative selected design evidence, not implemented product guarantees.
Actual Java feasibility and implementation validation remain with the I/TOOL
owners. Documentation publication requires exact revision readback and
whitespace validation; literal local git diff --check was not run through
the connector. No further substantive owner selection is requested.
