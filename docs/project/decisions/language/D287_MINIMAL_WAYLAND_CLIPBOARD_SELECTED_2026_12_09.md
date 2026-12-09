# D287 — Minimal Protos-first Wayland clipboard

Date: 2026-12-09. Non-normative owner-selection and research record.

## Authority and provenance

- Decision: [D287 #1395](https://github.com/guillermomolina/protos/issues/1395).
- Implementation follow-up: [I205 #1452](https://github.com/guillermomolina/protos/issues/1452).
- Research reference baseline: [1657516761332b97ad87fe8c9486daa511c7293f](https://github.com/guillermomolina/protos/tree/1657516761332b97ad87fe8c9486daa511c7293f). Product main observed at coordination: [dbdb0c39d520a867c7404cdffee909933b34ccef](https://github.com/guillermomolina/protos/tree/dbdb0c39d520a867c7404cdffee909933b34ccef). These are inspection references, not proof that local binaries were built from either exact revision.
- Explicit owner approval in the active interaction: “ok apruebo”, immediately following the four-operation KISS proposal. The owner expressly rejected an auxiliary process/service and requests one I issue including normative reconciliation, implementation, tests, documentation, tutorials and examples. Bounded direct publication of this record was explicitly authorized.
- DECISION_APPROVAL_PROVENANCE=PASS for that exact presented architecture. This is a selection record, not normative text, completed implementation or final ratification. Whole-document normative reconciliation and exact residual operation contracts remain pending; do not infer approval of additional substantive choices.

## Approved minimal proposal

An ordinary opt-in Standard Library `std:clipboard`, implemented in Protos using existing generic authorized FFI and libc. One Clipboard object owns its connection and selection. Its four proposed operations are:

| Operation | Purpose |
| --- | --- |
| `readText()` | Read clipboard text. |
| `writeText(text)` | Publish text. |
| `poll()` | Cooperatively service pending Wayland requests without blocking. |
| `close()` | Release the connection and resources. |

Use the existing application/TUI event loop to call poll explicitly. Clipboard itself has no widget dependency. No separate event loop, process, Actor, thread, scheduler, service, clipboard manager, generalized transfer framework, retained callbacks, C adapter, production Java, new Core capability, or automatic X11 fallback. Use existing Native Image registration for required physical signatures. No guarantee of service while the application does not poll, or persistence after application termination. Desktop manager persistence is external, not a feature to implement.

Initial demonstrated backend is native Wayland with ext_data_control_manager_v1 version 1. This optional protocol is not universal Wayland support. Keep the original D287 explicit acquisition/injection, direction authorization, no ambient/import-time access, local authority and resource/Actor isolation invariants. FFI is trusted native authority, not a sandbox; an object-level restriction is not a restriction on separately granted FFI. Preserve exact UTF-8 bytes and distinguish empty text from absent selection. Do not clear another application's replacement selection. No unapproved provider fallback or additional representation; terminal client/SSH, browser, X11, Windows/macOS, image/file formats and command routing remain outside the selected first implementation.

The exact acquisition shape, result/commitment/error contracts, limits, deadlines, cancellation and ownership/custody details must be reconciled in I205 against existing normative owners. The experimental 65,536-byte rejection threshold is not a ratified API limit. Do not treat the four names as approval of additional defaults, public methods or semantics.

## Prior art and alternatives

- [Wayland ext-data-control-v1 XML](https://gitlab.freedesktop.org/wayland/wayland-protocols/-/blob/main/staging/ext-data-control/ext-data-control-v1.xml): optional compositor-mediated selection, offers, transfer descriptors, cancellation. Standard wl_data_device has seat/focus/serial constraints.
- [Go clipboard Wayland implementation](https://github.com/golang-design/clipboard/blob/main/clipboard_wayland.go): direct wire protocol precedent; not a wholesale correctness or concurrency model to copy.
- [Qt QClipboard](https://doc.qt.io/qt-6/qclipboard.html), [GTK GdkClipboard](https://docs.gtk.org/gdk4/class.Clipboard.html), [SDL clipboard](https://wiki.libsdl.org/SDL3/SDL_GetClipboardText), [arboard](https://docs.rs/arboard/latest/arboard/struct.Clipboard.html), [Neovim clipboard providers](https://neovim.io/doc/user/provider.html), [Tauri clipboard plugin](https://github.com/tauri-apps/plugins-workspace/tree/v2/plugins/clipboard-manager): different event-loop, native ownership, process/provider and permission models.
- Direct cooperative Protos is selected: minimal infrastructure and explicit progress. Status quo/defer leaves applications to implement the same protocol; native callback-based libwayland would need retained callback semantics absent from current FFI; native dedicated service adds unjustified infrastructure; a separate Protos process demonstrated independent progress but was explicitly rejected for complexity; external tools/implicit subprocesses and a new Core clipboard grant were rejected as initial architecture. No claim that all platforms or independent progress are solved. The earlier exploratory X11 clipboard-manager handoff and multiprocess hypotheses are superseded, not fallback paths.

The strongest limitation of the selected design is that the owner must service events; a stalled RootActor or exiting application cannot promise continuing publication. This is an explicitly accepted tradeoff of the minimal architecture. Nonblocking I/O alone does not provide scheduling or independent progress.

## Human-reported experimental evidence (2026-12-09)

All probes are temporary, isolated development experiments, not product tests or checked-in implementation. JVM CLI reported 0.4.287-SNAPSHOT; existing external FFM provider, libc on Linux x86-64. Host auxiliary test compositor Sway 1.12 / wlroots 0.20.2 / Wayland 1.26.0 / wl-clipboard 2.3.0, headless Pixman, XWayland disabled. The compositor container is a test fixture only, not a product service. No personal desktop clipboard was used.

| Experiment | Observed outcome |
| --- | --- |
| X11/XCB ABI and ownership, isolated Xvfb, live read | Initial ABI 7 markers PASS; live 7 and read 6 markers PASS; exact test text D287 café €; no X11 write claimed. |
| POSIX descriptor transport | 9 markers PASS: layouts, socketpair, fdopen, sendmsg, recvmsg, SCM_RIGHTS, independent descriptor lifetime, release, transfer. |
| Wayland registry | 6 markers PASS: native connect, registry request, sync, seat, ext-data-control, native registry. Sway advertised ext v1, wlr v2, seat v9. |
| Wayland read | 14 reported markers PASS; selection event, exact UTF-8 offer, pipe transfer, EOF and exact D287 Wayland café €, normal release. |
| Wayland publish | 2 independent wl-paste comparisons PASS; publication sync, repeated send, source cancelled on replacement, release, write PASS. |
| Ownership and empty/absent | Replacement preserved after close PASS; empty UTF-8 offer received zero bytes; absent selection distinct; normal release PASS. |
| Large/bounded transfer | 122,880 bytes exact (8192 lines); rejection at 65,537 bytes for experimental 65,536-byte limit; normal release PASS. |
| SIGPIPE | JVM write returned -1 after last reader closed; new pipe usable; process status 0. No exact errno or Native claim. |
| Native Image 0.4.287-SNAPSHOT | 5 complete probes fail at binding before transport; 14 independent declarations match predicted admission: 10 FAIL, 4 PASS. Native end-to-end remains unproven. |
| Nonblocking transport | 11 markers including layout PASS; O_NONBLOCK, poll immediate, monotonic 150 ms deadline, readable data, backpressure, recovery, HUP/EOF, release; status 0. |
| Descriptor status | 8 markers PASS: variadic fcntl, shared O_NONBLOCK on duplicated descriptions, separate reader unaffected, restoration, duplicate survival, release; status 0. |
| Pipe-to-pipe splice | 9 markers PASS: admission, transfer, saturation, unchanged destination flags, recovery, broken pipe, release, JVM survival; status 0. Not a mandatory solution; not guaranteed for arbitrary fd types. |
| Separate Protos OS process | Explicit execution.start, own FFI grant, two external reads, cancellation, release, child wait and exit 0 PASS. Parent busy-loop experiment completed; timestamps not independently captured. Architecture rejected by owner; no permanent service or subprocess in product. |

Temporary probe IDs (historical local paths, not repository files): `/tmp/wayland-fd-D8M9jo.protos`, `/tmp/wayland-registry-XIEyQ1.protos`, `/tmp/wayland-read-X5IdPI.protos`, `/tmp/wayland-large.protos`, `/tmp/wayland-bounded.protos`, `/tmp/wayland-sigpipe-1jUia9.protos`, `/tmp/wayland-poll-XTZSi6.protos`, `/tmp/wayland-flags-pyIAZb.protos`, `/tmp/wayland-splice-v87kfQ.protos`, `/tmp/wayland-worker-ZsaFtU.protos`. Raw logs not archived here. Earlier probe-generation errors (ambiguous source replacement, duplicate declaration and shell substitution) were corrected and rerun successfully; no product defect inferred.

No production Java/C/API changes, product test run, release, or product publication occurred in this research.

## Native registration evidence

Baseline [reachability metadata](https://github.com/guillermomolina/protos/blob/1657516761332b97ad87fe8c9486daa511c7293f/src/main/resources/META-INF/native-image/com.guillermomolina/protos/reachability-metadata.json) lacks seven distinct nonvariadic shapes used by the initial probes:

| Functions | Physical shape |
| --- | --- |
| socket | jint(jint,jint,jint) |
| socketpair | jint(jint,jint,jint,void*) |
| connect | jint(jint,void*,jint) |
| fdopen | void*(jint,void*) |
| sendmsg, recvmsg | jlong(jint,void*,jint) |
| send, recv | jlong(jint,void*,jlong,jint) |
| read, write | jlong(jint,void*,jlong) |

pipe2, close, fclose, fileno individually admitted. Recheck the final exact set, including any variadic shapes actually used; do not register speculative signatures. Native SIGPIPE survival and actual read/write/custody remain pending.

## Normative consistency and implementation gate

Reviewed relevant root and coordination/design instructions, the directly governing FFI, Terminal, Timing, Process I/O, External Process, I/O Core, Futures/Tasks, Actors, Modules, Errors, Values and Collections, Widgets, Network and native metadata. Some normative documents were inspected in excerpts, not exhaustive whole-document review. No completed invariant/delta ratification claim. The selected architecture preserves the RootActor-only FFI and synchronous native-call rules, ordinary local ownership, existing explicit capability model, and does not change Core, Truffle or scheduler. Timer observation does not cancel its producer. Host entry/initialization exclusivity may prevent same-Actor Task progress; no implicit asynchronous service promise.

I205 owns the bounded normative reconciliation, source and test implementation, pending spec/product changelog fragments, guide and API docs, tutorials/examples and indexes. Validate partial protocol frames and descriptor association/custody, cancellation and error outcomes, malformed messages, bounded service and transfer, unsupported backend, ownership races, no new ambient authority, JVM and installed Native parity, including SIGPIPE and repeated publication, and cooperative TUI behavior. Prefer existing mechanisms and do not impose new Java/C or generalized services. If a truly substantive unresolved contract choice arises, return to the owner rather than inventing semantics. Human executes focal checks, final make check-all and exact-candidate FULL PR gate. No normative or implementation publication is claimed by this record.

D287 must not be closed merely on architecture selection. Reconcile and ratify the exact residual contract within the I workstream as requested, then establish the required closure evidence and exact revision links. No separate reconciliation issue.
