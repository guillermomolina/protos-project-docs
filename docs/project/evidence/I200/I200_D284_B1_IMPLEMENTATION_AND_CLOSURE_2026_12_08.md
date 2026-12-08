# I200 / D284-B1 — Screen background colors and reverse video: implementation and closure

Date: 2026-12-08. Historical, non-normative implementation and acceptance evidence.

## Authority and publication

- [D284 #1391](https://github.com/guillermomolina/protos/issues/1391) was explicitly owner-approved as B1 on 2026-12-08; see the [ratified decision](../../decisions/language/D284_B1_SCREEN_BACKGROUND_AND_REVERSE_RATIFIED_2026_12_08.md) and [comparative research and approval](../D284/D284_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md). The original isolated ncurses feasibility result (2,600/2,600 round trips, five restorations) is historical research, not product integration evidence.
- [I200 #1403](https://github.com/guillermomolina/protos/issues/1403), [PR #1408](https://github.com/guillermomolina/protos/pull/1408), merged at 05:41:25 UTC. PROTOS_REVISION: [4b4af43d33854a1de23f86d488e2ad99b9289067](https://github.com/guillermomolina/protos/commit/4b4af43d33854a1de23f86d488e2ad99b9289067). Final PR head: `54d71b6c7c84e930d274bee24f1ca61b92b24c2c`; base: [2465200bf0b31db07d5e94d893cb56f2de44ce17](https://github.com/guillermomolina/protos/commit/2465200bf0b31db07d5e94d893cb56f2de44ce17), LIB034. Exact tested synthetic merge commit: `7e98a5804b346427e0dadef9ec084691294fbb53`. Its Git tree SHA and the published squash commit tree SHA are identical: `bcf97c8b3eafec530bcfcc464ff0b89663b592dd` (verified from GitHub commit metadata).
- The merged delta comprises 17 files, 678 additions and 125 deletions. The development cycle remains 0.4.286-SNAPSHOT. No public release is asserted.

## Published contract and implementation

```protos
screen.put(row, column, text,
    foreground: "default",
    background: "default",
    reverse: false)
```

[TERMINAL.md](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/spec/io/TERMINAL.md) §§1, 4 and 6, the [specification fragment](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/spec/changelog/pending/D284.md), [implementation fragment](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/changelog/pending/I200.md), [guide](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/docs/guide/library/terminal.md) and [example](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/protos/examples/terminal/screen.protos) publish the additive contract together. Existing positional foreground calls remain valid. Independent exact default/basic-eight color Strings and Boolean reverse are validated before any logical mutation. Complete immutable styles belong to each written grapheme, including spaces; no inheritance, toggling or partial wide-cell overwrite. Clear and actual resize discard styles; present remains explicit and non-consuming.

[Resources.protos](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/protos/lib/terminal/screen/internal/Resources.protos), [Cells.protos](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/protos/lib/terminal/screen/internal/Cells.protos) and [Abi.protos](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/protos/lib/terminal/screen/internal/Abi.protos) implement this in ordinary Protos. Pair 0 represents default/default; mandatory foreground pairs 1–8 remain, followed by 8 background-only and 64 combined pairs at acquisition. Additional rejected pairs degrade to the existing foreground/default-background representation without changing logical style or reverse; monochrome color degradation leaves reverse independent. Pair identities remain stable. Existing generic FFM shapes carry the native reverse attribute. No production Java/C change, new binding signature, renderer, native provider or new public style type. Existing StyledText, ownership, authorization, Unicode admission and lifecycle contracts remain intact. LIB034's physical geometry reconciliation and I197's modern Hangul admission remain intact.

## Validation and concurrent reconciliation

The first local implementation passed 79 Python FFM/PTY tests, 33 JIT validator tests, five focal JUnit methods, installed JVM/Native terminal checks and a complete installed Native Test Tool run of 7,927 passed / zero failed. Native validation initially rejected a legitimate compiler invalidation trace; the external validator correction retained all failure and Tier-2 requirements.

The initial [CI run 47989045098](https://github.com/guillermomolina/protos/actions/runs/47989045098) failed Java shard 2 ([job 147217728439](https://github.com/guillermomolina/protos/actions/runs/47989045098/job/147217728439)): 2,103 tests, one failure, zero errors, three skipped. LogicalCellsTest case 11 compared the old two-element presentation records in the concurrently integrated I197 Hangul tests with I200's new three-element records. This was deterministic test-contract drift, not an observed renderer defect or a proven intermittent failure. The aggregate also failed; the other 18 jobs passed.

Integration with [I197 #1400](https://github.com/guillermomolina/protos/issues/1400) and [LIB034 #1389](https://github.com/guillermomolina/protos/issues/1389) corrected 23 outdated expected presentation records, leaving coordinate tuples and substantive assertions intact; preserved 17 logical, 14 Unicode, 13 lifecycle and 25 event cases (69 private cases); combined rendition-aware PTY observations with all three host scenarios; and consolidated independently developed invalidation regression coverage. The published validator classification preserves the main-side whitespace-delimited invalidation event rule; no change to runtime compilation behavior.

### Final local evidence (maintainer logs, integrated dirty checkout)

- Three focused Python modules passed (terminal PTY, Native FFM and JIT validator); focal JUnit 5/5 PASS including all 69 private cases and Unicode conformance. Maven elapsed 55.880 s.
- Extracted portable JVM: denied, no TTY, ordinary PTY, inherited SIGWINCH ignore and active host handler, all five PASS; archive build PASS.
- Rebuilt extracted Native distribution: all five terminal cases PASS, no bundled ncurses or ncurses DT_NEEDED, ELF/ABI admission PASS, checksum unchanged during validation. ZIP SHA-256 `7dcbd93b390544c459749985b7d92697b823082ee10696f415c625f3e9137b19` (source head `bbcff5c6f125035c61af0bf9508307a9b2a0519b`, dirty integration marker; development distribution).
- Native guest JIT: successful result, four opt done events, two Bytecode-root Tier-2 and two BuiltinCall-root Tier-2 compilations, zero opt failed, frame failures, compilation failures or fallback runtime markers; INTEGRATED_NATIVE_TERMINAL=PASS and INTEGRATED_NATIVE_JIT=PASS.
- Final make check-all PASS reported, Java smoke 40/40 and Protos Core 1,614/1,614 PASS. The complete 7,927-test local Native run belongs to the earlier candidate; it was not repeated locally after concurrent integration. No benchmark was requested or performed.

### Exact-candidate remote evidence

[Final CI run 47994443932](https://github.com/guillermomolina/protos/actions/runs/47994443932), pull_request event, attempt 1, exact final PR head: completed successfully with all 20 jobs green, including [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47994443932/job/147239909468), compilerability, native-image, protos-foreign, Java serial and all four Java parallel shards, both plans, two Core and six library shards. The aggregate ran the coverage verifier and published artifact 16139850719 for synthetic merge SHA `7e98a5804b346427e0dadef9ec084691294fbb53`. Final [Java shard 2](https://github.com/guillermomolina/protos/actions/runs/47994443932/job/147235089427): 2,103 tests, zero failures/errors, three skipped; all four terminal private JUnit methods passed. Final [foreign provider job](https://github.com/guillermomolina/protos/actions/runs/47994443932/job/147235089537) explicitly reports all five terminal scenarios PASS. Native job success independently verified; no independent complete remote Native test-count claim is made from the truncated job log.

## Closure

D284-B1 is normatively published and I200 is integrated with exact-candidate exhaustive remote acceptance. No outstanding in-scope defect or decision identified. No broader terminal portability, RGB/extended palettes, additional attributes, widgets or public release claimed. LIB032, I197 and LIB034 remain completed and independent; no unrelated Issue reopened or new blocker inferred. Project dashboard projection is not independently verified. Direct publication of this bounded project-docs record was explicitly authorized by the owner; live Issue closure is separate.
