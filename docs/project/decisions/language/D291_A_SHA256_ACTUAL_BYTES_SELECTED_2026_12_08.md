# D291-A — SHA-256 over actual standard Bytes octets

Date: 2026-12-08. Status: owner-selected; normative integration pending.

- Decision: [D291 #1410](https://github.com/guillermomolina/protos/issues/1410).
- Consuming work: [PERF075 #1407](https://github.com/guillermomolina/protos/issues/1407).
- Approval provenance: in the active PERF075 conversation, the owner replied “apruebo esa precisión semántica” to the exact proposal that SHA-256 always operates on actual Bytes octets independently of caller-redefined slots. The subsequent “a si, lo apruebo” authorizes direct publication of this bounded project-documentation record.
- Inspected product baseline: [2465200bf0b31db07d5e94d893cb56f2de44ce17](https://github.com/guillermomolina/protos/commit/2465200bf0b31db07d5e94d893cb56f2de44ce17); the local PERF075 candidate remains unpublished.

## Selected contract

The existing ordinary Actor-local module `std:crypto/sha256` exports its existing `digest(bytes)` operation. It accepts actual standard Bytes, including open, closed and frozen values, not a delegating object, structural facade, String or Array. It computes the full unkeyed SHA-256 digest of the actual octets and their actual length, independently of shadowed `size`, `at` or `each` (or any other caller-defined slot). No caller-provided behavior is invoked to obtain input octets or length. Preserve the existing upper bound of 2^61−1 octets imposed by SHA-256's unsigned 64-bit bit-length field, ordinary Error rejection, synchronous deterministic calculation, input immutability and fresh independent open 32-octet Bytes result. Ordinary evaluation and invocation before entering the operation are unchanged. No new authority, public API, primitive, provider, implicit String conversion or streaming semantics. HMAC and JWT are unaffected.

The normative owner is `spec/semantics/CRYPTO.md`, with references to existing Bytes, module and Error contracts. This project record is non-normative. It does not require the use of Latin1 or prescribe a physical snapshot representation.

## Comparison and rationale

The existing implementation validates the domain by Latin1 decoding and discards the decoded value, then calls ordinary size and iteration on the input. Shadowing can make the encoded bit length or octets disagree with actual storage. A structural facade must still fail; accepting arbitrary byte suppliers would broaden admission and introduce callbacks. The HMAC contract in CRYPTO.md already resolves its own analogous raw-octet boundary, but does not itself govern unkeyed SHA-256.

Public precedents: [Python hashlib](https://docs.python.org/3/library/hashlib.html) admits bytes-like buffers; [Node crypto](https://nodejs.org/api/crypto.html#hashupdatedata-inputencoding) admits binary buffers/views and separately supports encoded text; [Go SHA-256](https://pkg.go.dev/crypto/sha256#Sum256) accepts a byte slice; [Java MessageDigest](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/security/MessageDigest.html) offers byte-array digest operations; [Rust Digest](https://docs.rs/digest/latest/digest/trait.Digest.html) admits explicit AsRef<[u8]> adaptation. These span dynamic buffer admission, typed byte sequences and trait-based adaptation. The common raw-content operation supports the selected boundary; broader input adaptation, streaming and provider architectures are not adopted.

Qualitative scores (1–5, high confidence for semantic consequences, medium for unmeasured runtime cost):

| Criterion | Existing ordinary dispatch / defer | Selected exact Bytes | Broader adaptation |
| --- | --- | --- | --- |
| Correctness | 1: length/content can diverge | 5: actual octets | 3: adapter contract needed |
| Protos alignment | 3: ordinary dispatch but wrong digest | 5: existing value-domain mechanism | 3: additional protocol |
| Present need | 2: repeated work remains | 5: bounded change | 1: unnecessary admission |
| Incremental growth | 3: repair later | 5: future API can be separate | 3: commits to adapters |
| Future resilience | 2: accidental behavior exposed | 5: backend independent | 3: callback commitments |
| Scalability | 2: per-octet copy and callback | 4: bulk conversion, compression unchanged | 2: unknown callback cost |
| Simplicity | 2: validation then separate traversal | 5: exact-domain input | 2: adapter/failure rules |
| Portability | 4: ordinary Protos | 5: existing portable contracts | 3: adapter rules needed |
| Runtime cost | 2: extra traversal | 4: removes guest copy, unmeasured | 2: additional dispatch |
| Failure/operability | 2: caller behavior affects digest | 5: predictable admission | 2: callback failures |
| Deferral/migration | 2: leaves correctness ambiguity | 5: no new public API | 2: compatibility burden |
| Evidence/risk | 3: existing but flawed | 4: existing encoding implementation, tests pending | 2: unapproved protocol |

The exact-content option pays only for the digest, introduces no new category of object or runtime mechanism and can later support other separately approved binary APIs. A caller relying on intercepting size/each inside SHA-256 loses that accidental interception; ordinary Bytes messages everywhere else are unchanged. Counterexamples include shadowed slots that signal or return misleading values, empty Bytes, binary high octets, frozen input, facades and result mutation. No inter-Actor shared state or caller callbacks are needed.

## Implementation and evidence boundary

Reuse ordinary Latin1 decode and encode: decode validates the exact standard Bytes domain and snapshots octets; encode creates independent Bytes preserving all octets. Obtain size from this private copy before padding. The earlier PERF075 scalar/mask and fused-round changes are independent of this semantic correction. No Java production code or new fallback is needed. Add regressions for shadowed size/at/each, delegation/facades, ownership and high-bit vectors. The owner previously reported SHA-256 18/18 and Java package focal 43/43 for earlier candidates; the final candidate is not yet validated. No performance gain is claimed.

DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS

Normative integration and exact product-revision validation remain pending. D291 stays open until the publication postconditions are satisfied.
