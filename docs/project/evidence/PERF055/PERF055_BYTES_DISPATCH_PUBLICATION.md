# PERF055 — Bytes dispatch optimization publication

Date: 2026-12-04.

## Publication identity

- Work item: [PERF055 #1278](https://github.com/guillermomolina/protos/issues/1278).
- PROTOS_REVISION: [39e4396e91252fdcf21427cd93fc6b5a849bbf2d](https://github.com/guillermomolina/protos/commit/39e4396e91252fdcf21427cd93fc6b5a849bbf2d).
- Published source version: 0.4.282-SNAPSHOT (not a claim of a distributed release).
- Commit: PERF: Cache Bytes method selection, extend dispatch regressions, refresh BCI baseline and remove devcontainer tmpfs size limit.

## Published change

The commit adds independent own-slot and inherited structural selection caches for Shape-backed Bytes receivers in ProtosExperimentalGetMethodNode. It reuses existing ordinary selection and binding, guards exact parent identity and mutable owner validity, and isolates the receiver family's cache budget. No HTTP/TLS library source or normative specification is changed by this commit.

ProtosI115BytesDirectOperationTest and ProtosPerf038ITerminalMethodSendTest extend regression coverage for shared Shapes, distinct parents, independent receiver storage, warmed site redefinitions, slot replacement/removal, argument evaluation before selection, extracted methods, suspension and return homes, and independent receiver-family cache budgets. The generated BCI partial-evaluation topology baseline is refreshed for the updated dispatch layout and structured ErrorHandler operation. The same commit separately removes the development container's explicit 256 MiB /tmp tmpfs limit; this is not credited as the runtime optimization. The pom and changelog advance to 0.4.282-SNAPSHOT.

## Validation and measured evidence

The maintainer explicitly reported the commit pushed, git diff --check clean, and all local tests passing. The remote commit and its changed paths were inspected; tests were not independently rerun. No new benchmark campaign was requested.

The original production-host diagnosis is preserved at [WEB016 diagnostic](https://github.com/guillermomolina/protos-website/issues/12#issuecomment-7401679016): published Native v0.4.272, 1,425,139-byte tree exchange 6,758 ms with a diagnostic-only increased deadline; the unchanged 5 s deadline was exceeded.

The interactive PERF055 investigation summarized subsequent diagnostics as 2,258 ms Native and 3,179 ms JVM for the real HTTPS exchange, 802/840 ms Native HTTP/HTTPS loopback, 87 ms framing and 62 ms accumulation. These are historical diagnostic observations summarized in the interaction, not newly executed benchmarks or exact-revision production acceptance measurements. The original host and optimized run conditions are not established as identical here; no controlled speedup or universally applicable throughput is asserted.

The separate bytecode diagnostic compared nested and staged copy loops and actual MessageSyntax.copyRange: identical contents for a 512-byte range, with physical instruction counts of 115/112/115. These observations and their limitations are recorded in [the PERF055 work update](https://github.com/guillermomolina/protos/issues/1278#issuecomment-7409834548).

## Scope boundary and follow-up

The maintainer judged the PERF055 optimization objective fulfilled and confirmed publication and local validation. The general lowerer, primitive transport and continuation-composition investigation remains independently tracked as [PERF056 #1284](https://github.com/guillermomolina/protos/issues/1284). Its cause and improvements are not claimed by this record.

The original WEB016 production-host exchange/admission within the 5 s deadline has not been reverified on the published optimized runtime in the available evidence. This is retained as a website integration/deployment acceptance gate in [WEB016 #12](https://github.com/guillermomolina/protos-website/issues/12), not evidence that production is already ready or deployed. PERF055 completion refers to the accepted runtime optimization; no timeout relaxation, public release, or production cutover is asserted.

This non-normative snapshot preserves the distinction between published implementation, maintainer-reported local validation, earlier diagnostics, and outstanding deployment acceptance.
