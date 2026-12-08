# I197 / D283-B1 — Modern Hangul terminal grapheme admission: implementation and closure

Date: 2026-12-08. Non-normative revision-coupled acceptance evidence.

## Publication and authority

- Implementation: [I197 #1400](https://github.com/guillermomolina/protos/issues/1400); owning decision: [D283 #1390](https://github.com/guillermomolina/protos/issues/1390).
- Exact owner approval: [selected D283-B1](../../decisions/language/D283_B1_MODERN_HANGUL_TERMINAL_GRAPHEME_ADMISSION_SELECTED_2026_12_08.md) and [comparative research and approval](../D283/D283_B1_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_08.md), previously published at project-record revision `ea866c47345eda53b75ffec61f025d60030e6298`.
- PROTOS_REVISION: [fe734dcfccf33d24d9782f9163dab65be399a61d](https://github.com/guillermomolina/protos/commit/fe734dcfccf33d24d9782f9163dab65be399a61d), integrated into main by [PR #1404](https://github.com/guillermomolina/protos/pull/1404) at 2026-12-08 04:19:37 UTC. PR candidate: `7873e97d37cb29c83e870956c39a12ab2b11a5b3`; baseline: `4f340f8d22278587e12f03e24e03367f367e692d`.
- Normative owner: [TERMINAL.md, section 5](https://github.com/guillermomolina/protos/blob/fe734dcfccf33d24d9782f9163dab65be399a61d/spec/io/TERMINAL.md). The same commit reconciles the [guide](https://github.com/guillermomolina/protos/blob/fe734dcfccf33d24d9782f9163dab65be399a61d/docs/guide/library/terminal.md), product I197 and specification D283 pending fragments.

## Accepted delta and invariants

Only modern L+V, L+V+T and LV+T single extended grapheme clusters are newly admitted: L U+1100–U+1112, V U+1161–U+1175, T U+11A8–U+11C2, LV a precomposed modern syllable without a final consonant. Native first-scalar width must be two, each tail width zero, and exact scalar representation in a single complex cell must be possible. No normalization or substitution; exactly two logical columns. Unsupported sequences reject the complete put before mutation, including beyond clipping.

The merged diff has 13 files, 378 additions and 10 deletions. The only modified executable production source is `protos/lib/terminal/screen/internal/Unicode.protos`. The classifier reuses Unicode 17 segmentation and the existing native widths and complex-cell capacity. No production Java, Core, FFI, renderer, native provider, public API or dependency changes. Existing admission, ambiguous width, pending/present isolation, clipping, overwrite, authority, input, resize, lifecycle and restoration contracts are retained. Historical Jamo, unsupported marks, complex emoji and Indic conjuncts are not added. D286 and LIB034 remain independent; LIB032 remains completed.

## Validation

| Gate | Result and provenance |
| --- | --- |
| TerminalPrivateSources JUnit | Maintainer XML: 4 tests, 0 failures/errors/skips, 12.588 s. Expected private inventory: Unicode 14, logical cells 14, lifecycle 11, events 13 (52 internal Protos cases). |
| TerminalUnicodeConformance JUnit | Maintainer XML: 1 test, 0 failures/errors/skips, 2.08 s; existing ICU differential remains intact. |
| Classification | Exhaustive 399 L+V and 10,773 L+V+T combinations (11,172 total), representative LV+T, exact scalar identity, rejection and injected incompatible widths. Exhaustive classification is not exhaustive physical rendering. |
| JVM PTY | Maintainer output: exit=0, problems=[], TERMINAL-SCREEN-PASS, empty stderr, all 31 expected stages through closed. Exact UTF-8 for all three selected forms, corner and overwrite stages, resize and restoration. |
| Installed Native PTY | Maintainer output: exit=0, problems=[], TERMINAL-SCREEN-PASS, empty stderr, all stages. Development archive 0.4.286-SNAPSHOT, SHA-256 recorded below; archive CRC/layout/internal checksum gates passed. |
| Real emulator placement | Maintainer explicitly confirmed visual alignment and complete overwrite in response to the xterm/Kitty acceptance question after running both launcher commands. The [manual protocol](https://github.com/guillermomolina/protos/blob/fe734dcfccf33d24d9782f9163dab65be399a61d/src/test/resources/lib032-terminal/ManualHangulScreen.md) checks two columns, adjacent marker, both halves of overwrite and clipping. No independent cursor-position query, screenshots, per-emulator versions, font or full environment matrix supplied; this is maintainer-reported visual acceptance, not automated emulator measurement. |
| Local check-all | Maintainer output: toolchain and guards passed; conformance 1614 passed, 0 failed. git diff --check passed. |
| Exhaustive remote CI | [Run 47983928731](https://github.com/guillermomolina/protos/actions/runs/47983928731) completed successfully for the PR candidate. All 20 returned jobs succeeded, including four Java parallel shards, Java serial, eight Protos suite shards, compilerability, native-image, protos-foreign and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47983928731/job/147205258253). Independently re-read via GitHub. |

The exact Native development archive SHA-256 reported by the maintainer is `6d612534e057f57f1b1cf310ef75f65f03789f423a8770c75ab89dd2a66ffd87`. Development artifacts were built from the dirty candidate, not claimed as published release artifacts.

The initial JVM invocation omitted the external FFM provider and failed before opening Screen. After the official provider was built and supplied, native output preserved the exact Hangul scalars; the harness initially required a full marker even though ncurses reused an unchanged prefix. Only the test markers were changed to distinct prefixes, after which JVM and installed Native PTY completed. No production fallback or relaxed Unicode assertion was introduced.

## Closure disposition

D283-B1 is normatively published and implemented by I197. The accepted bounded delta and preserved invariants match the approved decision; no broader grapheme repertoire or pixel-identical rendering promise is implied. Local validation and the required exhaustive PR gate are green, and product publication is verified. Record this evidence revision in both final Issue comments before closing; do not infer Project projection from Issue closure or claim independent measurement of the manual emulator observations.
