# PERF052 — SHA-256 compression and Integer bitwise specialization

Date: 2026-12-03.

- Owning issue: [PERF052 #1262](https://github.com/guillermomolina/protos/issues/1262).
- Product publication: [6c4f3070b1f5ff17867de276f534bf032d51a221](https://github.com/guillermomolina/protos/commit/6c4f3070b1f5ff17867de276f534bf032d51a221), main, 0.4.272-SNAPSHOT. Both pom.xml and CHANGELOG.md carry the implementation version.
- Triggering consumer: [WEB016 #12](https://github.com/guillermomolina/protos-website/issues/12). Website acceptance and deployment remain separate.
- Scope: implementation/performance only; no normative specification changes.

## Implementation and investigation

The original ordinary-Protos implementation allocated a schedule for each block, traversed blocks recursively, and invoked helper Closures in compression rounds. The published implementation retains the exact Bytes admission, private padded snapshot, original length encoding, input immutability and fresh 32-byte result; uses scalar chaining and working state, iterative loops, one reusable schedule and inline sigma/choose/majority expressions. No host-backed SHA-256 implementation was introduced.

The five existing binary Integer bitwise messages and their operator forms converge on the new IntegerBitwise Bytecode DSL operation. Standard admitted signed-long operands execute directly; left shifts require an exact reverse-shift check, shift counts are guarded, other standard operands use existing exact kernels, and selected nonstandard behavior uses the existing overload and continuation infrastructure. Unary bitNot and the compact arithmetic builtin path remain unchanged.

Upstream evidence inspected during investigation: [GraalPy ec97698d00ae290e6e7f2e21611ea2aa6523e973](https://github.com/oracle/graalpython/tree/ec97698d00ae290e6e7f2e21611ea2aa6523e973), lib/fastpath/PyNumber{And,Or,Xor,Lshift,Rshift}FastPathsBase.java (typed long specializations and exact shift admission), lib/PyNumber{And,Or,Xor,Lshift,Rshift}Node.java (operation proxy, specialization and general dispatch), builtins/objects/ints/IntBuiltins.java (exact integer semantics and BigInteger paths), nodes/bytecode_dsl/PBytecodeDSLRootNode.java and compiler/bytecode_dsl/RootNodeCompiler.java (operation registration and lowering). Existing Protos numeric selection, continuation, direct result commit and Bytecode DSL conventions were reused. This is not a new cryptographic provider or a change to integer semantics.

## Maintainer-executed validation

The following evidence was supplied by the maintainer; the documentation agent did not run the product tests.

| Gate | Reported outcome |
| --- | --- |
| Java compile and Bytecode DSL generation | PASS |
| LocalAccessor, Bytecode API, Local Range Index and Local Range Operands PE guards | PASS |
| Generated BCI topology | PASS: 539 transitions, 537 proven, 2 dynamic exception-table transitions, 0 risk, 0 unknown |
| Synchronous Truffle compilation check | PASS: 51 compilations (43 generated roots), zero permanent or BCI/PE constant failures |
| Focal Java Core/I115/I091/numeric regressions | 916 selected, 0 failures/errors, 1 opt-in skip |
| Focal Java indexed storage and iteration | 83 selected, 0 failures/errors/skips |
| Focal Java package content identity/HMAC and frontend selection | 71 selected, 0 failures/errors, 12 opt-in skips |
| Protos SHA-256 / HMAC-SHA256 / JWT | 17 / 24 / 41 passed |
| Protos Integer / surface sugar / collections | 104 / 75 / 108 passed |
| Native build | PASS |
| Final local validation and git diff --check | PASS, maintainer report |

The Java focal totals are 1,070 selected, 1,057 executed successfully and 13 opt-in skips (I115-R graph capture, exhaustive I189 parser comparison, 11 I190-A frontend tests). Protos focal total: 369 passed. The baseline changes admit two LocalAccessor and two Bytecode API entries and the exact generated BCI topology delta (nine additions, six removals); no risk or unknown was accepted. No guard was weakened. The final gate requested was make check-all; the owner subsequently reported all local tests passing and a clean diff. No full-suite or opt-in frontend rerun is claimed.

## Native digest measurements

Local pre-version-bump worktree, Maven 0.4.271-SNAPSHOT, GraalVM CE 25.6.5.1+2.1 / Java 25.0.5.1+2, Linux x86_64. The final commit records 0.4.272-SNAPSHOT. The measured executable printed "Protos development"; its exact binary hash was not recorded. Do not equate it with a released artifact or claim that the post-bump commit itself was benchmarked.

Command: make build-native, followed by PROTOS_HOME="$PWD" timeout 120s target/native/protos --allow-timing protos/benchmarks/crypto/Run.protos 1.

Deterministic synthetic input byte i = i mod 256; input construction outside the measured digest interval. One first sample per size and one subsequent sample in the same process, full digest checked each time against independently computed known answers.

| Bytes | First (ns) | Subsequent (ns) | SHA-256 |
| ---: | ---: | ---: | --- |
| 6932 | 50323123 | 67847753 | 1194c764c79e1b4157dd706929b4e91393d7252635ccf98f15ea189bc984c285 |
| 65536 | 512312040 | 310063209 | 7daca2095d0438260fa849183dfc67faa459fdf4936e1bc91eec6b281b27e4c2 |
| 1550857 | 2274004435 | 2074487821 | a42fba004fe0128f50efc0c64cbb2f0f8f01a82e0ddb16b31de543fe8770535e |

All six digests passed. The previous website banner read-and-digest probe (1,550,857 bytes) timed out after 30.021 s on installed Native 0.4.270-SNAPSHOT (exact installed artifact identity not established). The original observation includes cold process/read overhead and actual banner bytes; the new samples isolate digest work on synthetic equal-sized inputs after smaller inputs in the same process. This demonstrates completion at realistic size in approximately 2.1–2.3 s, not a controlled speedup ratio, cold-start measurement or steady-state throughput claim.

## Closure boundary

The owner reported the product commit pushed and all local tests passing, and directed closure without unnecessary review. Product-side PERF052 implementation is complete. At documentation time [push CI](https://github.com/guillermomolina/protos/actions/runs/47135683217) was in progress; no CI success or release publication is claimed. WEB016 real asset-startup revalidation with unchanged integrity checks remains consumer acceptance, not demonstrated by the synthetic benchmark. Duplicate hashing in the website is independent consumer work. No website deployment, cutover, or WEB016 closure is implied.
