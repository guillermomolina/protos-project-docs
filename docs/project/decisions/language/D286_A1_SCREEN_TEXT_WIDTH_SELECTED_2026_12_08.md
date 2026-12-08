# D286-A1 — Screen-bound terminal text width

**Status: exact owner-selected design (2026-12-08). Normative product publication and implementation pending.**

This durable record is non-normative. Observable Standard Library semantics are established only by the owning specification in guillermomolina/protos.

- [D286 #1393](https://github.com/guillermomolina/protos/issues/1393)
- [Comparative research, invariant audit and approval evidence](../../evidence/D286/D286_A1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md)
- Inspected product revision: [4f340f8d22278587e12f03e24e03367f367e692d](https://github.com/guillermomolina/protos/commit/4f340f8d22278587e12f03e24e03367f367e692d).
- Authority: [D260-B1](../language/D260_B1_INTERACTIVE_TERMINAL_SCREEN_CONTRACT_SELECTED_2026_11_23.md), [PLAT078-A1](../platform/PLAT078_A1_NCURSESW_DIRECT_FFM_R2_RATIFIED_2026_12_07.md), [D157](https://github.com/guillermomolina/protos/issues/618) and [published Screen specification](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md).
- Exact owner approval in the active conversation on 2026-12-08: “Apruebo D286-A1”, following the explicit proposal of the complete contract of `screen.textWidth(text)`. This records conversation provenance, not a purported owner-authored GitHub comment. The owner separately authorized direct publication in guillermomolina/protos-project-docs.

## Exact selected public contract

Add precisely one public operation to the existing Screen receiver of `std:terminal/screen`:

```protos
screen.textWidth(text)
```

- The successful result is the exact nonnegative semantic Integer sum of the logical column widths of all admitted grapheme clusters of the complete String, before clipping. Empty String answers 0. No native-sized coercion, wraparound, saturation or Float conversion. The result is not byte, scalar, grapheme or pixel count, nor an absolute cursor position.
- Use the same Unicode 17.0.0 default extended grapheme segmentation, complete text admission, representability and backend width policy as `put` for the receiving Screen. The policy for ambiguous widths is consistent within that Screen's lifetime. Preserve exact scalars: no normalization, substitution, truncation, removal or implicit String conversion.
- Reject non-Strings and any unsupported grapheme or control anywhere in the String with ordinary Error, even when it would be clipped by drawing. No sentinel or partial result.
- The width is independent of geometry, position, foreground, pending image and resize. If the width fits the available columns, all admitted graphemes can be placed by a valid `put` on an operational Screen. Otherwise existing clipping rules apply; the width alone need not identify the fitting prefix. It is not the net number of changed cells when overwriting wide graphemes. Physical emulator rendering is not guaranteed identical.
- The query is synchronous and does not change pending image, call present, consume events, process resize or move the physical cursor. Private caches and existing authorized native width/locale operations may be used. No new authority or native acquisition, Task, Future, Actor, reentry or synchronization mechanism.
- Availability is the same as `put`: check open/drawable state before argument domain. After irreversible close cutover, signal fresh IOLifecycleError. After prior presentation failure, signal ScreenError kind "render". Invalid or unsupported text signals ordinary Error. Locale installation failure signals ScreenError kind "render"; locale restoration failure signals ScreenError kind "restore" if no primary failure exists, preserving the existing primary error otherwise. Existing foreign-error categories remain unchanged where applicable. Own ScreenError operation is "textWidth". A measurement failure does not itself establish a presentation failure. Preserve existing uncertain locale custody/cleanup.
- RootActor custody, non-transferability, non-delegability and no automatic proxy remain unchanged. The result is ordinary transferable Integer data. Inert module import and existing explicit acquisition remain unchanged.
- D283 may later expand admission; measurement follows the same revised admission/width rules as drawing, without changing its signature. D283 and LIB034 are not prerequisites.

## Scope and deferrals

No public per-grapheme records, fitting/truncation, index-to-column mapping, word wrapping, multiline metrics, policy object, detached/headless measurement module, universal widget metric, pixel layout, Core String change or additional error type. Width is not additive across arbitrary scalar splits: a base and a combining mark may be one admitted cluster together although the mark alone is rejected. Editors must use valid grapheme boundaries, not infer them from scalar counts. A later independently justified facility may add boundaries/fitting or explicit detached policies without changing this contract.

## Implementation boundary

Reuse ordinary Protos in the existing Screen implementation, especially the shared classification under the Screen's owned locale. Existing `Unicode.protos` produces cluster records and `Resources.protos` caches native scalar widths; `Cells.protos` places already admitted clusters. No probing by drawing, duplicate width engine, new terminal-specific Java, C adapter, native provider, fallback or Truffle bypass. No new native entry point is expected. Any unexpected substantive change requires a new owner decision; any genuinely necessary production Java change requires verified equivalent method, annotation and behavior in another Truffle language, preferably GraalPy, with existing guest primitive and production identifier/comment restrictions.

A separately tracked implementation item owns normative TERMINAL.md reconciliation, guide, pending changelog fragments, focal conformance (including measurement versus logical drawing, lifecycle and locale failures), JVM and installed Native Image PTY parity, make check-all and exact-candidate exhaustive PR CI. No implementation, validation success or portability expansion is claimed by this record. Initial LIB032 remains complete. INC001 and D290 can consume the operation after publication; no blanket widget dependency or native hierarchy edge is inferred.
