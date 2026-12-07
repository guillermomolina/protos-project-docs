# D281-C — Explicit specialized variadic C bindings with default argument promotions

Date: 2026-12-07. **OWNER-SELECTED; verification and formal closure remain pending.** Non-normative decision record. Normative publication belongs to the product implementation, not this repository.

- Owner: [D281 #1377](https://github.com/guillermomolina/protos/issues/1377).
- Approval: the owner stated verbatim **“apruebo D281-C”** after the exact candidate was presented and requested durable evidence and a separate implementation Issue. [Approval coordination record](https://github.com/guillermomolina/protos/issues/1377#issuecomment-7483647259).
- Generic implementation: [I195 #1380](https://github.com/guillermomolina/protos/issues/1380).
- [Comparative evidence and remaining verification](../../evidence/D281/D281_C_COMPARATIVE_RESEARCH_AND_OWNER_APPROVAL_2026_12_07.md).
- Inspected product revision: [52c37d8a8bff0ec602657579ee1e5b43498148e3](https://github.com/guillermomolina/protos/commit/52c37d8a8bff0ec602657579ee1e5b43498148e3); main at coordination: [c5e7099f5038fe4c38521899debaa4413f94cd43](https://github.com/guillermomolina/protos/commit/c5e7099f5038fe4c38521899debaa4413f94cd43). The intervening I193 publication does not change the FFI/provider/ABI metadata surfaces inspected here.
- Parent provenance: [LIB032 #1152](https://github.com/guillermomolina/protos/issues/1152). D281 is not a blocker of the initial LIB032/D260 delivery; later terminal resize work is separate.

## 1. Selected public contract

Add precisely two ordinary Closures to the source-backed std:ffi MODULE:

```text
FFI.bindVariadic(library, symbol, returnDescriptor, fixedDescriptors, variadicDescriptors)
FFI.bindVariadicPreserving(library, symbol, returnDescriptor, fixedDescriptors, variadicDescriptors)
```

Exactly five arguments; both descriptor sequences are ordinary Arrays shallowly snapshotted. At least one fixed C parameter and zero or more variadic parameters. Empty tail remains explicitly variadic. No guest-value type inference, special delimiter descriptor, optional overload, new grammar, dynamic variadic invocation, or new public signature value kind. Existing four-argument bind and bindPreserving remain unchanged.

Validate the complete declaration before composing the provider signature. A successful declaration returns a fresh ordinary Closure whose exact invocation arity and logical types are fully determined at declaration. Rebind the same symbol explicitly for a different shape. Fixed parameters and return follow the existing FFI contract, including allowed aggregate and out positions; result, output ordering, custody and release remain unchanged.

### Tail admission and C promotions

For the supported Linux x86-64 LP64 ABI:

| Declared logical descriptor | Physical C argument |
| --- | --- |
| i8, u8, i16, u16 | int (32-bit), preserving the exact admitted signed or unsigned value |
| i32, u32 | existing 32-bit signed/unsigned carrier semantics |
| i64, u64, sizeT | existing 64-bit carrier semantics |
| f32 | round once to binary32 under existing FFI rules, then widen exactly to C double |
| f64 | C double |
| utf8z, typed pointer, nullable typed pointer, opaque, nullable opaque | existing address carrier and input admission |

Logical descriptor validation precedes promotion. u16 65535 is 65535 in C int; 65536 is rejected. Signed narrow types sign-extend correctly; unsigned narrow types must not accidentally sign-extend a Java signed carrier. f32 preserves the existing rounding rule, signed zero, infinities and semantic NaN. No new guest int or float representation, Boolean coercion, or Integer/Float coercion. C carriers are implementation-boundary types only.

Tail out, struct/union by value, zero fixed positions, va_list support, callbacks/upcalls, direct array-by-value and other previously excluded/unverified ABI forms remain deferred or excluded. No new C types. Pointer output can use explicit existing native memory and addressOf; no automatic region-to-pointer conversion or new authority. Existing nullability, provenance, extent, lifetime and opaque library/session identity continue to apply.

### Identity, admission and linking

Logical binding identity includes authorized library/session, symbol, return and parameter descriptors, preserving policy and variadic boundary. Physical shape includes return/parameter carriers and the explicit variadic boundary; fixed and variadic shapes are different even when carriers coincide. Distinct logical domains may share physical stub shapes but must not share incorrect admission behavior. The boundary counts physical C parameter positions (including fixed out positions), not guest Closure arity, hidden result allocators or other synthetic Java arguments.

Use the existing provider and standard FFM linker option firstVariadicArg at both admission and bound linking; no fallback to fixed ABI. An invalid or unregistered signature is rejected before native entry, and unsupported Native shapes before symbol lookup/linking. The existing ordinary Error vs ForeignError boundary applies; C status codes remain data. A rejected invocation has no native entry, no native write and no borrow epoch advance. Non-preserving and preserving calls retain existing epoch behavior.

## 2. Invariants and scope

Preserve D259 explicit host library allowlist, D261-R2 G2 RootActor-only authority, P2 ordinary values vs regions, P3-C1 nominal layout/prototype separation, P3-M3 bounded memory/ownership/revocation, P3-S2 scalar semantics and callback deferral, N1 finite demand-driven Native Image registrations and P4-C exact pre-existing public surface. Synchronous trusted-in-process semantics, Actor/P transfer restrictions, lazy import, ordinary Closure invocation, existing Truffle infrastructure and Bytecode DSL remain unchanged. No alternate provider, per-library Java service, custom C production adapter, syscall bypass, new global coordination or speculative dynamic stub generation.

The sole newly selected semantic extension is explicit variadic signatures within this envelope and their C promotions. The old blanket variadic exclusion becomes a bounded exclusion for unsupported forms only upon normative implementation publication. No prior approved invariant is silently reopened. D281 does not guarantee that a trusted C function interprets a caller's declared signature correctly or that native faults are recoverable.

## 3. Native Image and terminal motivation

N1 remains authoritative. Register exact needed and verified physical signatures, including firstVariadicArg, in the existing finite catalog and matching metadata. Example for Linux LP64 ioctl: return jint, parameters jint/jlong/void*, options firstVariadicArg: 2. No blanket registration; authorization is independent. A variadic registration does not authorize its fixed counterpart or a different boundary.

The motivating consumer is ioctl(int, unsigned long, ...) with TIOCGWINSZ and a pointer to a bounded winsize region (four u16 fields). Future LIB032 obtains physical dimensions, validates geometry, reconciles ncurses with resizeterm, preserves pending/present isolation, one monotonic timeout and existing active signal handlers. Real JVM and installed Native PTY tests are separate downstream acceptance, not claimed here. Initial LIB032 publication remains independent; no terminal-specific Java or production C adapter.

## 4. Handoff and closure

I195 owns co-evolving normative FFI change, implementation, regression fixtures, documentation and tests in the same product PR. Complete remaining source/reference and real ABI feasibility verification before depending on the unverified assumptions. Every new Java production behavior requires a concrete verified equivalent method, annotation and behavior in another Truffle language, preferentially GraalPy; report contradictions and return to owner if the selected contract must change. Follow the human-executor validation and exhaustive PR publication gates.

Explicit approval is established; it is not proof of completed exhaustive investigation, a successful JVM/Native run, normative publication, or product implementation. Formal D281 closure remains subject to its outstanding evidence and GITHUB015/GITHUB020 verification. No source, spec, test, release or implementation success is claimed by this record.
