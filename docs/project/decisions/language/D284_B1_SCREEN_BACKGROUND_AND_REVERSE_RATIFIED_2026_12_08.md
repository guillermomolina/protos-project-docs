# D284-B1 — Interactive Screen background colors and reverse video

Owner-selected 2026-12-08. Durable non-normative decision; the product specification and implementation were published through I200 on 2026-12-08 (see final publication below). [D284 #1391](https://github.com/guillermomolina/protos/issues/1391). [Comparative research, native evidence and exact owner approval](../../evidence/D284/D284_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md).

Owner approval in the active conversation: “Apruebo D284-B1.” The owner also explicitly authorized bounded publication of the project-docs record. The researched Protos source baseline is [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).

## Selected public contract

Extend only the existing Screen operation:

```protos
screen.put(row, column, text,
    foreground: "default",
    background: "default",
    reverse: false)
```

All existing admitted calls retain behavior, including the positional fourth argument. Introspection reflects the extended signature. No new public module, constructor, export or operation.

Both foreground and background independently admit exactly the Strings default, black, red, green, yellow, blue, magenta, cyan and white. Default denotes the corresponding terminal default appearance, not transparency or inheritance. Reverse admits exactly Boolean; true requests visual inversion of foreground/background including defaults, independently of previous drawing state. Repeated reverse writes do not toggle anything. No coercion, case folding or implicit inheritance.

Validate the complete argument domain before mutating the pending logical image, including empty or clipped text. Invalid argument domains signal ordinary Error; physical rendition limitations do not make a valid style argument invalid. Existing open/broken Screen precedence and Unicode admission are unchanged.

Each placed grapheme has its complete style, including explicitly written ASCII spaces. Both cells of a wide grapheme share that style; continuation cells are not independently styled. Empty cells have default appearance. Overwrite replaces complete text/style; touching either half of a wide glyph vacates its complete previous footprint and style. Clipped graphemes and later text do not modify cells. Empty text changes nothing. Clear and recognized resize discard all styles and contents, with resize replacing the image at its new geometry. Present publishes the pending image including style, does not consume it, and retains existing failure/poison semantics. No publication by put, clear or nextEvent.

## Limited terminal capabilities

On a monochrome backend, both colors use default appearance and reverse remains an independent request. If reverse is not supported, normal appearance or the native approximation is permitted; text and geometry remain unchanged. No promise of identical physical palettes or inversion across terminals.

Preserve current color acquisition behavior for the eight mandatory foreground pairs with default background. Attempt eight additional pairs with default foreground and explicit background, followed by 64 explicit foreground/background combinations. Pair 0 is default/default. Preserve pair identities during the Screen lifetime; never redefine, recycle or evict a pair. A rejected additional pair renders with the requested foreground and default background (pair 0 when foreground is default), with reverse still independent. Availability is established at acquisition and does not depend on subsequent drawing order. Existing mandatory setup failures keep their existing behavior; authorization, binding and foreign invocation errors retain their existing categories rather than becoming color limitations.

Use native attributes and pair IDs through the existing generic FFM and system ncursesw. No new renderer, ANSI fallback, C adapter, native provider, palette changes or dynamic pair allocator. The anticipated implementation uses existing setcchar/init_pair ABI shapes, an ordinary private per-Screen pair mapping, and extended logical cell records. No production Java change anticipated. Actual native invocation and physical rendering acceptance remain implementation gates.

## Preserved authority and intentionally deferred scope

[D190 #826](https://github.com/guillermomolina/protos/issues/826), [D191 #827](https://github.com/guillermomolina/protos/issues/827) and [LIB020 #823](https://github.com/guillermomolina/protos/issues/823) remain unchanged, including foreground-only opaque Style, equality/hash, StyledText and pure ANSI rendering. No ScreenStyle or StyledText input. D260-B1, [PLAT078-A1](https://github.com/guillermomolina/protos/issues/1155), and initial [LIB032](https://github.com/guillermomolina/protos/issues/1152) preserve RootActor ownership, host-authorized native acquisition, one active Screen per Protos Process, non-transferability, explicit present, independent input, resize, lifecycle and restoration. No new platform decision. No RGB/bright/256-color palettes, bold/italic/underline, themes, capabilities API, fill/rectangle operations or widget framework. LIB034 and D283/D285/D286/D290 remain independent, with no inferred blockers.

## Delivery and acceptance

One separate implementation Issue shall own normative reconciliation of spec/io/TERMINAL.md sections 1, 4 and 6 and relevant cross-references/changelog, ordinary Protos edits in terminal/screen/internal/Resources.protos, Cells.protos and Abi.protos, documentation/example and focal tests. Test all 81 semantic pairs and reverse flags, existing calls, exact argument rejection, styled spaces, independent defaulting, no style leakage, wide and combining glyphs, overwrite/clip/clear/resize, rejected extra pairs and mandatory acquisition failures, monochrome reverse, present/input isolation, failure and restoration. Actual Protos JVM and installed Native Image PTY checks, focal exhaustive tests, make check-all and the exact FULL PR gate are required. The original selection and feasibility gate is recorded below as a historical snapshot; final product publication is recorded separately.

### Historical selection-time markers

```text
D284_CANDIDATE=B1
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
PUBLIC_MODEL=INDEPENDENT_OPTIONAL_ARGUMENTS
FOREGROUND=DEFAULT_PLUS_BASIC_8
BACKGROUND=DEFAULT_PLUS_BASIC_8
REVERSE=BOOLEAN
STYLE_SCOPE=GRAPHEME
STYLE_INHERITANCE=NO
COLOR_PAIR_REDEFINITION=NO
COLOR_PAIR_EVICTION=NO
MONOCHROME_REVERSE=SUPPORTED_WHEN_AVAILABLE
STYLED_TEXT_CONTRACT_CHANGE=NO
ROOT_ACTOR_CUSTODY_PRESERVED=YES
PENDING_PRESENT_ISOLATION_PRESERVED=YES
NEW_CORE_TYPES=NO
PRODUCTION_JAVA_CHANGES_EXPECTED=NO
NEW_FFM_SHAPES_EXPECTED=NO
NEW_PLAT_REQUIRED=NO
NATIVE_FEASIBILITY_PROBE=PASS
PROTOS_INTEGRATION_VALIDATION=NOT_RUN
PRODUCT_NORMATIVE_PUBLICATION=PENDING
```

## Final product publication (2026-12-08)

The exact selected B1 contract is now normatively reconciled in [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4b4af43d33854a1de23f86d488e2ad99b9289067/spec/io/TERMINAL.md) through [I200 #1403](https://github.com/guillermomolina/protos/issues/1403), [PR #1408](https://github.com/guillermomolina/protos/pull/1408), merged to main as [4b4af43d33854a1de23f86d488e2ad99b9289067](https://github.com/guillermomolina/protos/commit/4b4af43d33854a1de23f86d488e2ad99b9289067). [Final implementation and closure evidence](../../evidence/I200/I200_D284_B1_IMPLEMENTATION_AND_CLOSURE_2026_12_08.md) documents the I197/LIB034 integration, final local focal/check-all acceptance and [exact-candidate FULL CI](https://github.com/guillermomolina/protos/actions/runs/47994443932) (20/20 green; tested and published Git trees identical). No change to owner-approved semantics, no new platform decision, and no new public release.

```text
PROTOS_INTEGRATION_VALIDATION=PASS
PRODUCT_NORMATIVE_PUBLICATION=PASS
PRODUCT_IMPLEMENTATION_PUBLICATION=PASS
EXACT_CANDIDATE_REMOTE_FULL=PASS
PROTOS_REVISION=4b4af43d33854a1de23f86d488e2ad99b9289067
```
