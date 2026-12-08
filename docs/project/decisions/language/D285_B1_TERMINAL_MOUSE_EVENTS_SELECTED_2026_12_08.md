# D285-B1 — Explicit terminal mouse input

Date: 2026-12-08. Status: OWNER SELECTED; normative publication and implementation pending.

Owner: [D285 #1392](https://github.com/guillermomolina/protos/issues/1392). The project owner explicitly stated "Apruebo D285-B1" in the active conversation after presentation of the exact candidate. [Revision-pinned comparative evidence and approval provenance](https://github.com/guillermomolina/protos-project-docs/blob/241feb3a86f9aac9089db1ea043543dae8420d71/docs/project/evidence/D285/D285_B1_COMPARATIVE_RESEARCH_AND_APPROVAL_2026_12_08.md).

This is a non-normative selected decision record. The sole normative owner remains [TERMINAL.md](https://github.com/guillermomolina/protos/blob/4f340f8d22278587e12f03e24e03367f367e692d/spec/io/TERMINAL.md). D260-B1, PLAT078-A1 and the published LIB032 baseline remain in force except for this explicitly selected additive public delta. LIB034 is an independent related follow-up, not a blocking dependency.

## Exact selected public contract

Extend the existing acquisition operation with an optional argument:

```protos
Screen.openControlling(mouse: "none")
```

The exact admitted values are Strings "none" (default, no mouse capture) and "buttons" (request elementary press, release and vertical wheel reporting). Invalid argument domains signal ordinary Error. Existing no-argument acquisition retains its meaning; no mouse-specific binding, native allocation or reporting cost is required for disabled mode. Mouse capture is scoped to the acquired Screen lifetime; no dynamic capture operation is added.

Extend the existing synchronous nextEvent(timeoutMs) result by the following ordinary, fresh, frozen, transferable event with exactly eight local slots:

```protos
{
    kind: "mouse"
    action: "press"
    row: 5
    column: 12
    button: "left"
    shift: false
    alt: false
    ctrl: false
}
```

- kind is the String "mouse".
- action is exactly one of "press", "release", "scrollUp", "scrollDown".
- row and column are exact Integer zero-based cell coordinates relative to the complete logical Screen, including individual cells of wide characters.
- button is "left", "middle" or "right" for an identified button; null for scroll events or a release whose button is not reported by the backend. No invented identity.
- shift, alt and ctrl are Boolean indicators reported for this event, not global keyboard observations.
- Do not expose native masks, devices, pointers, click synthesis, or gesture state. No synthetic press/release pair or wheel-as-held-button interpretation.
- Keep text/key/resize event shape and semantics. Preserve backend-recognized order; use logical geometry current at delivery. Discard out-of-bounds reports without clipping or fabricating coordinates. Resize continues to update the logical image only on event delivery; no new generation numbers or additional event queue.
- Preserve the single monotonic timeout budget, zero-time polling, synchronous RootActor execution, existing recognized/unrecognized input and demonstrable failure distinctions, and pending/present isolation. No waiting for release or a second click.
- If the requested capture is determined unsupported, acquisition signals existing ScreenError with operation "openControlling", kind "unsupported". Acceptance is not proof of a physical mouse or that every terminal will report all possible events. Do not silently downgrade an explicitly requested unsupported mode.
- Acquisition failure and close restore the terminal changes made by this Screen, retaining primary error and attempting safe remaining cleanup. Uncertain terminal restoration follows existing busy/lifecycle rules. No arbitrary external emulator state restoration guarantee; host coordination remains required.

## Boundaries and implementation

Use ordinary Protos and existing generic FFM/ncursesw only. Verify mousemask, getmouse, mouseinterval(0), target header and layout, existing physical signature admission, input-pad behavior, fragmented input timeouts and terminal restoration. No Java mouse service, custom C adapter, native provider, fallback or escape decoder, new Core type, event loop, Actor, thread, synchronization or timer. If a truly necessary Java change is discovered, require exact verified method, annotation and behavior precedent in another Truffle language (prefer GraalPy), guest long/double/boolean, no issue identifiers or other-language references in production names/comments, and preservation of existing Truffle infrastructure.

Deferred: hover and continuous motion/drag, horizontal wheel, click/double/triple-click interpretation, drag and drop, pixel coordinates, device identities, dynamic capture, asynchronous input and universal UI event propagation. These may be added later without replacing Screen or its input channel; no current commitment to particular future names.

Implementation and normative reconciliation belong together in a separately tracked I item; update TERMINAL.md, guide and applicable pending changelog fragments. Complete required focal checks and make check-all, exact-candidate exhaustive PR CI and integration into main. Actual target ABI and JVM/installed Native Image PTY validation are outstanding. In particular do not weaken the existing zero/positive timeout or restoration guarantees if native behavior proves incompatible; surface the conflict for owner decision. No product implementation, normative publication, test success or performance measurement is asserted here.

The decision is selected, not yet closed as a normative product contract. The prior investigation disclosed partial exhaustive reads; do not claim full research or implementation conformance without evidence.
