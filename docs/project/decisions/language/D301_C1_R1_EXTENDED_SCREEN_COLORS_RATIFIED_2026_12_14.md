# D301-C1-R1 — Extended Screen colors and bounded rendition

Owner-selected and ratified design, 2026-12-14. This is a durable non-normative decision; the product specification and implementation remain to be delivered. [D301 #1520](https://github.com/guillermomolina/protos/issues/1520). Product research baseline [72c15ee12a68aafcd237cb15abd7de191305567b](https://github.com/guillermomolina/protos/commit/72c15ee12a68aafcd237cb15abd7de191305567b). [Comparative evidence and invariant audit](../../evidence/D301/D301_C1_R1_COMPARATIVE_RESEARCH_AND_INVARIANT_AUDIT_2026_12_14.md).

## Approval and scope

The owner selected C1 (“apruebo D301-C1, sigue con la investigación”) and then the exact R1 (“apruebo D301-C1-R1.”). [C1 selection and R1 proposal](https://github.com/guillermomolina/protos/issues/1520#issuecomment-7693044069); [R1 approval record](https://github.com/guillermomolina/protos/issues/1520#issuecomment-7693140854). The latter also authorizes this bounded documentation publication. The motivating modern desktop appearance does not reopen I213 or make D301 its prerequisite. D284-B1 remains authority except for the explicitly selected palette and acquisition extensions; D295 is extended by the explicit UI opt-in and planning query.

## Selected public domain and acquisition

Maintain `screen.put(row, column, text, foreground: "default", background: "default", reverse: false)` unchanged in arity and argument positions. Each color independently admits exactly semantic Strings: "default", "black", "red", "green", "yellow", "blue", "magenta", "cyan", "white", "color0" through "color255" in canonical ASCII decimal without leading zeroes, and "#" followed by exactly six lowercase ASCII hexadecimal digits. No uppercase, whitespace, abbreviated RGB, alpha, coercion or integer argument. Index aliases 0..7 canonicalize to the corresponding existing named colors in the private style representation; language String equality is unchanged. Named/indexed palette colors remain distinct from explicit RGB, including black versus #000000. Reverse is exactly canonical Boolean and independent.

Extend acquisition with a trailing optional argument:

```protos
Screen.openControlling(mouse: "none", keys: "basic", colorPairs: null)
```

The argument is canonical null or a genuine Array of 0..256 declarations (raw count before deduplication), each a genuine two-element Array of admitted foreground/background values. Existing mouse and keys validations precede complete plan validation, before busy/native acquisition. Snapshot both levels, canonicalize, deduplicate preserving first declaration order; later mutation cannot affect the Screen. Null or empty plan has old acquisition behavior and no additional native capability binding/query. No mutable plan, public color type, extra Screen method or general theme facility.

Validate complete put admission before pending image mutation, including empty and clipped writes. Retain all D284 grapheme, continuation, space, default, overwrite, clear, resize, forceRedraw, broken/closed precedence and explicit presentation guarantees. Requested logical styles are not destructively quantized.

## Stable bounded physical rendition

Preserve D284 pair zero and all 80 original initialization attempts, order, mandatory eight foreground/default pairs and optional results. Prepare distinct additional declared foreground/default pairs first, then declared full pairs in first-occurrence order. Reuse an already established equivalent physical pair without redefining it; do not retry failed basic pairs or reuse failed IDs for other combinations. A maximum of 256 foreground and 256 full-pair additional attempts bounds total attempts at 592 and physical identifiers at 0..592. This does not bound internal ncurses memory independently of terminal profile. No allocating, redefining, recycling, eviction, renegotiation, or growing conversion cache during put/present/clear/resize; pairs remain stable throughout acquisition lifetime. No palette mutation.

On an actual monochrome backend, use default/default and request reverse independently. Basic combinations follow D284 exactly, including optional-pair fallback. For an admitted declared extended pair, use its prepared representation when available; on optional rejection use its established foreground/default or deterministic basic approximation/default. For an undeclared extended pair use an established foreground/default when available, otherwise deterministic basic approximation/default; default foreground without available pair uses default/default. No physical limitation makes a syntactically valid style invalid. No dynamic priority by draw order.

Use established indexed positions when representable. For explicit RGB on a verified conventional 256-color profile, quantize to indices 16..255 (cube and grey ramp); on established 8/16-color profiles use the corresponding nominal palette. Squared Euclidean RGB distance, lowest index on ties. The nominal xterm basic palette is 000000, 800000, 008000, 808000, 000080, 800080, 008080, c0c0c0, 808080, ff0000, 00ff00, ffff00, 0000ff, ff00ff, 00ffff, ffffff. Cube indices 16..231 have components from [0,95,135,175,215,255]; ramp 232..255 has channels 8+10*i. Unavailable indexed colors may be approximated through their nominal RGB values. Do not equate nonconventional palettes with xterm. Physical palettes/defaults can be user configured and exact visual correspondence is not guaranteed.

For a verified 24-bit direct profile with reserved indexed prefix R (8, 16, or 256), preserve representable palette indices; a packed RGB at or above R is direct. RGB below R must be approximated to the nearest representable RGB, never passed through as a palette index. For that reserved prefix the nearest candidates are the lowest non-reserved blue value when R < 256 and the same blue with green=1; choose least squared channel distance and lower packed value on tie. This is the arithmetic consequence of the selected nearest-RGB rule, not a separate public representation. Unknown or insufficiently characterized direct profiles use only established safe indexed/basic representation. Do not infer direct rendition from TERM, COLORTERM, RGB flag or color count alone. Private backend capability/template evidence and actual native statuses are required; exact ABI/profile implementation remains an implementation choice under these constraints. No TERM override, terminfo installation, guest raw ANSI, new renderer or new native adapter.

Mandatory setup refusal remains ScreenError unsupported on acquisition. Optional representability refusal degrades; do not catch general Errors to classify color support. Preserve authorization, binding, invocation, lifecycle, render/poison and restoration categories and first-error precedence.

## Reusable UI and compatibility

Add a trailing optional `extendedColors: false` canonical Boolean to owned and borrowed UI presenters (showModal, confirm, message, showOn, presentationOn, editorOn and D300 desktopOn when integrated). Existing calls and structural Screens need only D284 colors for automatic styles. Explicit true enables extended automatic modern styles; plain stays neutral (including true); editorOn has its existing appearance policy with the explicit color opt-in, not a new appearance argument. Explicit setStyle admits the expanded Screen domain regardless of opt-in; actual structural Screen Errors propagate. Validate options under the existing Actor-local guard before structural preflight/acquisition. No structural probing or error-catching capability negotiation, no second renderer.

Add `Terminal.colorPairs(appearance: "modern")`: validate exact modern/plain; answer a frozen Array of frozen two-color Arrays, plain empty, modern the reusable policy's required combinations, not a fixed public palette. No Screen operation, native authority or acquisition. Reuse existing guard discipline without nested public guard calls. Owned opt-in presenters use this plan internally; borrowed presenters never acquire or alter Screen. Applications compose plans using ordinary collections before acquisition, subject to the 256-declaration limit. ProtosEdit and Test Tool opt in explicitly in their own acquisition and presentation policy; do not change legacy UI defaults. Preserve explicit state markers without color/reverse, shared projection and desktop composition. No extra Screen, ownership, background service or global theme registry.

```protos
Screen: import("std:terminal/screen")
Terminal: import("std:ui/terminal")
screen: Screen.openControlling(mouse: "drag", keys: "desktop",
    colorPairs: Terminal.colorPairs())
desktop: Terminal.desktopOn(screen, appearance: "modern", extendedColors: true)
```

This example assumes D300 desktop delivery; it is not a claim that desktopOn is already in the research baseline.

## Implementation handoff and boundaries

One independent I-family issue owns normative reconciliation (TERMINAL §§1, 2, 4, 6; WIDGETS relevant public signatures, domains, appearance, borrowed/owned policy and any other genuine owning references), implementation, public documentation/tutorials/runnable examples, both pending changelog fragments and validation. No separate normative issue. Re-audit I213's actual integrated surface before desktop integration; no new inferred blocker for I213. The reusable Screen implementation can proceed independently; external ProtosEdit consumes public upstream APIs, never private terminal controls. Coordinate existing TOOL020 rather than duplicating the application work.

Protos-first: use existing generic FFM, ordinary local state and canonical shared private color validation; no production Java anticipated, no new FFM shape or provider expected. Native i32 ABI carriers are not guest int primitives. Any unavoidable production Java edit requires a pinned verifiable equivalent method, annotation and behavior in another Truffle language, preferably GraalPy, before proposing the edit. No legacy/bypass paths, issue references in production identifiers, or cross-language references in production comments.

Required delivery: human-executed native feasibility with exact runtime/library/TERM and actual rendition (not mere capability reports); exhaustive admitted/invalid domains, aliasing, plan bound and mutation, stable rejected and reused IDs, no drawing-time growth, color degradation/tie and reserved-boundary tests; old structural Screen compatibility and error identity; styled spaces, wide/combining graphemes, default/reverse, overwrite/clip/clear/resize/forceRedraw and cleanup; actual JVM and Native PTY witnesses including RGB and indexed SGR, monochrome/8/16/256 and direct/unknown profiles, tmux and owner Konsole visual acceptance with horizontal/vertical tabs, mosaic/cascade, modal, scrollbars, editor and Test Tool. Preserve Style/StyledText. Focal checks, make check-all and exact FULL PR gate. Timings informative, not an independent performance gate. No executable evidence claimed by ratification.

Intentionally excluded: bold/italic/underline, alpha, transparency, palette mutation, public depth query, RGB StyledText, CSS/themes, GUI/WUI, dynamic allocation and new terminal renderer. A later capability must be separately approved if it changes semantics.
