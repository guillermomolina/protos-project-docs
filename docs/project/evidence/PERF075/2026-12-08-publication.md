# PERF075 — SHA-256 compression and input preparation publication

Date: 2026-12-08.

## Publication identities

- Work: [PERF075 #1407](https://github.com/guillermomolina/protos/issues/1407); follows [PERF052 #1262](https://github.com/guillermomolina/protos/issues/1262).
- Semantic decision: [D291 #1410](https://github.com/guillermomolina/protos/issues/1410), [owner-selected D291-A record](https://github.com/guillermomolina/protos-project-docs/blob/8ae59ceb8d3c95ce276fd23c8d4c355b923c88c3/docs/project/decisions/language/D291_A_SHA256_ACTUAL_BYTES_SELECTED_2026_12_08.md). That immutable selection record predates normative integration; this evidence records the subsequent publication.
- [PR #1411](https://github.com/guillermomolina/protos/pull/1411), merged into main on 2026-12-08 at 05:59:44 UTC.
- PROTOS_REVISION: [352b76625d0476bee471baa263ae3a88fc06d4cb](https://github.com/guillermomolina/protos/commit/352b76625d0476bee471baa263ae3a88fc06d4cb).
- Validated PR head: [f76094d7653173c1c6d8ff2c50832941c06fd1d0](https://github.com/guillermomolina/protos/commit/f76094d7653173c1c6d8ff2c50832941c06fd1d0).

## Published changes

The existing [SHA-256 module](https://github.com/guillermomolina/protos/blob/352b76625d0476bee471baa263ae3a88fc06d4cb/protos/lib/crypto/sha256/module.protos) defers redundant 32-bit reductions in sigma rotations and temporary sums until schedule and working-word reductions; chaining reductions remain. The source delta removes 48 * 4 + 64 * 8 = 704 explicit masks per 64-octet compression block. This is a source-operation count, not a compiled instruction count or measured throughput gain. Nonnegative 32-bit inputs and bounded intermediates preserve signed-long arithmetic: the largest shift is 30, compression sigma values are below 2^62 and 2^58, and combined temporary sums fit signed 64 bits. Projection modulo 2^32 commutes with the relevant bitwise operations and addition.

Schedule construction is fused with compression: each word is generated immediately before use, stored for later expansion, and consumed directly. Length and digest octet emission use shifts and masks rather than division/modulo. Existing Latin1 decode/encode operations replace guest per-octet copying with an independent, exact-domain snapshot. Length is obtained from that private copy before padding.

D291-A is now normatively integrated in [CRYPTO.md section 8](https://github.com/guillermomolina/protos/blob/352b76625d0476bee471baa263ae3a88fc06d4cb/spec/semantics/CRYPTO.md#8-unkeyed-sha-256-d291-a): actual standard Bytes octets and actual length, independent of caller-defined slots; no guest callbacks to obtain input; existing length bound, ordinary Error rejection, synchronous deterministic calculation, input ownership and fresh independent open 32-octet result. HMAC and JWT contracts are unchanged. No Java production code, provider, new primitive, or public API was introduced.

The six published files comprise the module, two SHA-256 regression files (ownership/domain and vectors/boundaries), CRYPTO.md, and the pending implementation/specification changelog fragments. Tests cover high-bit binary input, padding boundaries, shadowed Bytes behavior and invalid structural facades. No consolidated changelog or version bump occurred in this PR.

## Validation

Maintainer-reported local validation before the clean rebase (PR description):

| Gate | Result |
| --- | --- |
| SHA-256 | 20/20 passed |
| Core | 1614/1614 passed |
| Java smoke | 40/40 passed |
| make check-all | PASS |

Remote [PR workflow run 47996266854, attempt 1](https://github.com/guillermomolina/protos/actions/runs/47996266854) on the exact PR head concluded success. The [protos-pr-exhaustive gate](https://github.com/guillermomolina/protos/actions/runs/47996266854/job/147247627771) succeeded, as did both Core shards, all six library shards, four Java parallel jobs, Java serial, compilerability, foreign tests and Native Image. These are recorded GitHub check results, not tests rerun by the documentation agent.

## Measurement and closure boundary

Historical PERF052 Native digest observations and subsequent website timings remain separate, non-controlled observations; see [PERF052 evidence](https://github.com/guillermomolina/protos-project-docs/blob/main/docs/project/evidence/PERF052/2026-12-03-implementation-and-native-validation.md). PERF075 has no matched post-change benchmark in the inspected PR evidence. No latency, throughput, speedup ratio, compiled instruction reduction, release publication or website deployment is claimed. Preserve the existing measurements and defer a matched timing comparison to the next authorized measurement round. The implementation and approved semantic contract are published and passed the remote exhaustive gate; GitHub auto-closed both owning issues on merge. WEB016 consumer validation is independent.
