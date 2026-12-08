# D285-B1-R1 — Native mouse deadline evidence and exact owner approval

Date: 2026-12-08. [D285 #1392](https://github.com/guillermomolina/protos/issues/1392), [I198 #1401](https://github.com/guillermomolina/protos/issues/1401).
The project owner explicitly stated "apruebo D285-B1-R1" in the active interaction after the exact revision was presented. This is the approval provenance, not a purported owner-authored GitHub comment.
The [original B1 selection](https://github.com/guillermomolina/protos-project-docs/blob/51f1d198ab379a626471f14725c9e93b7f3a4cde/docs/project/decisions/language/D285_B1_TERMINAL_MOUSE_EVENTS_SELECTED_2026_12_08.md) and [comparative evidence](https://github.com/guillermomolina/protos-project-docs/blob/241feb3a86f9aac9089db1ea043543dae8420d71/docs/project/evidence/D285/D285_B1_COMPARATIVE_RESEARCH_AND_APPROVAL_2026_12_08.md) remain historical records.

## Source and invariant evidence

- The normative [TERMINAL.md baseline](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md) requires zero polling without waiting and a bounded positive synchronous wait including escape disambiguation. Current Screen Resources.protos uses a one-cell input pad, wget_wch, wtimeout(0), a capped escape delay and bounded descriptor polling. No public event or ownership contract is reopened.
- [ncurses lib_getch.c, 6.5+20250216](https://sources.debian.org/src/ncurses/6.5%2B20250216-2/ncurses/base/lib_getch.c) and [lib_mouse.c](https://fossies.org/linux/ncurses/ncurses/base/lib_mouse.c) show the KEY_MOUSE path and native report readers. The [upstream report on incomplete reads](https://www.mail-archive.com/bug-ncurses%40gnu.org/msg01024.html) is corroborating context, not proof of a fix.
- [define_key/key_defined public extension overview](https://man7.org/linux/man-pages/man3/ncurses.3x.html), [user_caps(5)](https://man7.org/linux/man-pages/man5/user_caps.5.html), [mousemask manual](https://manpages.debian.org/trixie/ncurses-doc/mousemask.3ncurses.en.html) document runtime key definitions, SGR terminfo capabilities and native mouse activation. Use the existing ncurses input machinery, not a general replacement decoder.
- Rejected: direct KEY_MOUSE/getmouse after a recognized prefix (unbounded native wait); O_NONBLOCK alone (prior interaction reported leaked suffix text, not independently re-tested here); replacement keyboard/terminal engine, C adapter or Java service (disproportionate). Selected: reserve the recognized SGR prefix as an ordinary ncurses key and parse only the SGR payload incrementally in Protos. Limit initial support to compatible SGR terminals; no legacy protocol fallback.

## Direct isolated PTY observation, 2026-12-08

A temporary Python ctypes probe was executed in the assistant's isolated container, outside the product repository. No product tests/builds or benchmark suite were executed. Actual library: ncurses 6.5.20250216, libncursesw.so.6; TERM=xterm-256color. Each scenario used a fresh controlling PTY, FILE streams for /dev/tty, cbreak/noecho, one-cell input pad, keypad enabled, wtimeout(0), set_escdelay(0), mouseinterval(0). Requested and accepted mask 237046883, previous mask 0, kmous bytes ESC [ <. The parent wrote the complete prefix before invoking wget_wch, withheld the suffix for 250 ms, then supplied ASCII 0;13;6M.

Observed output (elapsed values are individual diagnostic observations, not a performance benchmark):

```text
baseline: key_defined(prefix)=409
PREFIX_BEFORE_SUFFIX=None
PREFIX_AFTER_SUFFIX=[256, 409, 250.502]
KEYBOARD=[[256,259,0.011],[0,97,0.022],[-1,0,0.002]]
EXIT=0 ATTR_RESTORED=True

r1: define_key(prefix,1024)=0; key_defined(prefix)=1024
PREFIX_BEFORE_SUFFIX=[256,1024,0.017]
PREFIX_AFTER_SUFFIX=already returned
SUFFIX=[[0,48,0.027],[0,59,0.002],[0,49,0.002],
        [0,51,0.001],[0,59,0.001],[0,54,0.001],
        [0,77,0.001],[-1,0,0.001]]
KEYBOARD=[[256,259,0.006],[0,97,0.003],[-1,0,0.081]]
EXIT=0 ATTR_RESTORED=True
```

Status 256 is KEY_CODE_YES, 409 is KEY_MOUSE, 1024 is the probe's reserved custom code, 259 is KEY_UP, status 0 denotes an ordinary scalar and -1 denotes ERR. The probe explicitly restored the previous key definition, mask, interval and escape delay before destroying the pad, ending the screen and closing FILE streams. Physical output included ESC [ ?1006;1000h and ESC [ ?1006;1000l in both scenarios; terminal attributes matched the pre-acquisition snapshot and both exited normally.

This reproduces the fundamental blocking problem and the narrow prefix-routing alternative. The suffix was deliberately read as individual scalars by the native probe; no production parser exists yet, and no claim is made that this alone suppresses suffix text. The 250 ms observation is new direct evidence, separate from earlier reported 350 ms observations. The probe's reserved code is not a public API or prescribed universal constant.

## Remaining acceptance and invariant delta

GITHUB021: explicitly reopen only B1's internal prohibition on a mouse payload decoder and its native decoding assumption, in favor of a narrow incremental Protos SGR payload parser and explicit initial SGR admission. Preserve D260-B1, PLAT078-A1 and B1's public shape, timeout, RootActor, Process ownership, explicit native authority, geometry at delivery, no implicit presentation, ordering and restoration. Pre-prefix escape disambiguation remains existing ncurses behavior; do not promise recognition before the full prefix is recognized. No Java/Truffle infrastructure change, new provider, fallback, thread, event loop or general decoder is approved.

Target ncurses 6.4 and actual Protos JVM and installed Native Image acceptance remain outstanding. Verify FFM signatures and finite native admission, capability and key-code collision checks, native mode activation and restoration including failure, repeated acquisition, render/resize interaction, complete/fragmented reports (including fragmentation before prefix recognition), zero/positive budgets, malformed input recovery without suffix leakage, bounded state across calls, ordinary text/keys and event validity. Do not equate this minimal native experiment with conformance of the future parser. If the proposed narrow strategy cannot preserve the approved invariants, stop and surface the exact conflict. Prior incomplete cross-domain normative reading remains disclosed.

The earlier local diagnostic file dist/terminal_mouse_deadline_probe.py created by the editing agent is not required as an implementation artifact; no local working-tree operation is performed here. Reuse the product's existing PTY acceptance harness rather than ship a standalone investigation as implementation.

```text
OWNER_APPROVAL_PROVENANCE=PASS
INVARIANT_DELTA_REVIEW=PASS
NATIVE_DIRECT_PREFIX_BLOCKING=REPRODUCED
NATIVE_CUSTOM_PREFIX_ROUTING=OBSERVED
NATIVE_NORMAL_RESTORATION=OBSERVED
PROTOS_IMPLEMENTATION_VALIDATION=PENDING
TARGET_ABI_NATIVE_IMAGE_VALIDATION=PENDING
NORMATIVE_PUBLICATION=PENDING
```
