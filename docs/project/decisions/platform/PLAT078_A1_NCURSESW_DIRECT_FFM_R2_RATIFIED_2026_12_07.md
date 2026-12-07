# PLAT078-A1 — Direct system ncursesw through existing FFM R2

**Owner selected: 2026-12-07. Scope: platform/backend architecture only.**
This is a non-normative durable decision, not a product specification or a claim of full terminal conformance.

- [PLAT078 #1155](https://github.com/guillermomolina/protos/issues/1155)
- [D260 #1154](https://github.com/guillermomolina/protos/issues/1154)
- [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152)
- [D261 #1158](https://github.com/guillermomolina/protos/issues/1158) / [I174 #1166](https://github.com/guillermomolina/protos/issues/1166): FFM R2 published.
- Product baseline: [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3).
- [Native feasibility, GITHUB010 comparison and GITHUB021 invariant/delta record](../../evidence/PLAT078/PLAT078_A1_NATIVE_FEASIBILITY_AND_OWNER_APPROVAL_2026_12_07.md).
- Owner approval in the active conversation: “apruebo PLAT078-A1”, following the explicit A1 proposal including the D260 exclusivity adjustment. The owner separately authorized direct publication of this bounded project-docs record. This quotation records the conversation, not an owner-authored GitHub comment.

## Selected architecture

Use the host-supplied wide-character ncurses shared library directly through the existing generic `std:ffi` R2 provider, with explicitly authorized native libraries and ordinary Protos code. Initial demonstrated host is Linux x86-64 LP64, ncurses 6.4.20240127 (`libncursesw.so.6`). Use libc as needed for controlling-TTY stream acquisition. No bundled ncurses, terminal-specific Java class, new Truffle node, new provider, custom C adapter, native widget system, or replacement terminal renderer is selected.

Use `newterm` with independently acquired controlling-terminal streams, not `initscr` or guest standard-stream substitution. Use exported `newwin` and `newpad` rather than native data-symbol access to `stdscr`. Separate rendering from input so the input operation does not implicitly publish pending window contents. Use explicit presentation; reuse the ncurses virtual/physical screen machinery. The demonstrated bottom-right insertion operation avoids the erroneous failure interpretation of a successful last-cell append. Exact library internals, color mapping, Unicode prevalidation, clipping/overlap, error conversion, cleanup and resize integration belong to LIB032.

Use existing R2 typed native regions and compatible cross-library pointer declarations; do not smuggle raw addresses or bypass library authorization. Native Image downcall shapes must be added only as genuinely required by real integration under D261-R2-N1, with matching generic registration and evidence; no blanket ABI widening.

## Explicit D260-B1 delta

The earlier B1 design selected at most one active Screen per OS host process and Actor-local ownership. D261 subsequently restricts direct native operations to the Protos Process RootActor. The owner explicitly rejected unnecessary global coordination and approved the presented replacement: acquisition and custody by RootActor only; at most one active Screen per Protos Process; no transfer or auto-proxy; independent Context/Process coordination is a host responsibility. This is not a guarantee of safe concurrent ncurses use by multiple independent Contexts sharing native global state. The host must not overlap incompatible terminal sessions in the same OS process. Do not introduce global Java registries, locks, proxy Actors or new concurrency infrastructure to enforce the superseded stronger guarantee. A private ordinary module-local active Screen reference is the proposed implementation mechanism, subject to normal module/custody semantics.

This is an approved design delta, **not yet normative product text**. D260 remains open for publication of the reconciled B1 contract. Preserve all unaffected B1 semantics, including explicit acquisition, bounded synchronous input, logical-cell validation, explicit present, errors, close/restoration and non-transferability. No claim is made that arbitrary native process effects or fatal termination can be recovered. The exact previously approved B1 record remains historical evidence.

## Implementation and remaining proof

LIB032 owns product code/spec reconciliation, complete public API, example, regression tests and JVM/installed Native Image validation. The PTY/ctypes probes establish bounded native feasibility, not actual Protos FFM invocation, full grapheme coverage, all signal dispositions, complete timeout semantics, restoration on faults, concurrent host safety or portability. Manual resize through Python ioctl is not proof of a bindable fixed FFM call. Prefer existing native resize events; prove a supported path with preinstalled handlers without inventing a variadic FFM bypass. If B1 cannot be met through the selected mechanisms, expose the exact conflict and seek approval rather than silently relaxing it.

Defer widgets, extra terminals, alternate backends and platform ports until demanded. Keep the public screen abstraction backend-neutral. Do not repeat successful native probes as a prerequisite to beginning implementation. No product changes, tests, builds, release or performance measurements are claimed by this record.
