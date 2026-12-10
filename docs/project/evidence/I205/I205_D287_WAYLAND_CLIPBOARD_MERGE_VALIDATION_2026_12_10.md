# I205 / D287 — Wayland clipboard integration and validation

Date: 2026-12-10.
Implementation: [I205 #1452](https://github.com/guillermomolina/protos/issues/1452).
Decision: [D287 #1395](https://github.com/guillermomolina/protos/issues/1395).
PR: [#1456](https://github.com/guillermomolina/protos/pull/1456), squash merged 2026-12-10 08:49:06 UTC.
PROTOS_REVISION: [d41399fc898b8c35c39624a5f9ebcbbd580784b6](https://github.com/guillermomolina/protos/commit/d41399fc898b8c35c39624a5f9ebcbbd580784b6).
Validated PR head: `f5ed72df0842b52d2fdad613764cb7a25487a7f4`.
Both commits have tree `da0bb396a80cdc20671ff8d887899a31e3a3d2b4`, independently verified through GitHub.
Owner selection: [D287 minimal Wayland selection and research evidence](../../decisions/language/D287_MINIMAL_WAYLAND_CLIPBOARD_SELECTED_2026_12_09.md), originally published at `87790cf0cb36ae646d329c56edf78841194df95e`; [selection comment](https://github.com/guillermomolina/protos/issues/1395#issuecomment-7557713678). The merged normative owner explicitly records owner approval of the residual public contract for I205.

## Published contract and invariant reconciliation

The exact [CLIPBOARD.md](https://github.com/guillermomolina/protos/blob/d41399fc898b8c35c39624a5f9ebcbbd580784b6/spec/io/CLIPBOARD.md) is the normative owner; this record is not a second specification. The [IO Core reconciliation](https://github.com/guillermomolina/protos/blob/d41399fc898b8c35c39624a5f9ebcbbd580784b6/spec/io/IO_CORE.md), [guide](https://github.com/guillermomolina/protos/blob/d41399fc898b8c35c39624a5f9ebcbbd580784b6/docs/guide/library/clipboard/README.md), [tutorial](https://github.com/guillermomolina/protos/blob/d41399fc898b8c35c39624a5f9ebcbbd580784b6/protos/tutorials/19-terminal-and-ui/06-clipboard.protos), [examples](https://github.com/guillermomolina/protos/tree/d41399fc898b8c35c39624a5f9ebcbbd580784b6/protos/examples/clipboard), and both pending changelog fragments are integrated. The existing release-cycle version remains 0.4.287-SNAPSHOT; no new public release is asserted.

| Selected invariant | Merged contract / reconciliation |
| --- | --- |
| Ordinary opt-in module, explicit acquisition, independent state | Sections 1–3, one connection per object, explicit socket, seat, mode, byte limit and timeout, no defaults or ambient acquisition |
| Exact UTF-8, empty versus absent, bounded rejection | Sections 3–6, strict decoding, exact text, one absolute deadline, no truncation or MIME fallback |
| Four synchronous operations, cooperative progress | Sections 1, 5–9; poll returns null, no independent service, no persistence guarantee |
| Existing RootActor and FFI authority | Sections 2, 4, 8–9; ordinary Error for inactive provider, unauthorized-library ForeignError for active provider without grant; existing custody and irrevocable retirement rules preserved |
| Minimal backend, no fallback, no extra infrastructure | Sections 3, 7, 9–10; Linux x86-64, ext-data-control v1, no X11, SSH, browser or other platform guarantee |
| No clearing another client's selection | Sections 6 and 8; replacement and close semantics preserved |

The original exploratory ABI failure is superseded by runtime evidence below. The final implementation uses ordinary Protos over existing FFI/libc; the 33-file merge delta has 4,559 insertions and 2 deletions. The only production Java delta is the declarative six-signature addition to the existing FfmBinding native-shape inventory, mirrored by six reachability metadata entries; no Java execution mechanism, C adapter, Core grant or alternate provider was added. This record does not claim an independently verified equivalent GraalPy registration method. The native signature inventory and FFI ownership semantics remain existing mechanisms, not new semantics. No unapproved backend or independent service was introduced.

## Maintainer-reported local acceptance

| Check | Result |
| --- | --- |
| Java FFI/foreign focal | 194/194 PASS |
| Validation impact | 53/53 PASS, repeated after layout correction |
| JVM isolated scripted compositor | Denial, protocol, publication and Screen composition PASS |
| Installed Native isolated scripted compositor | Provider-off, denial, protocol, publication and Screen composition PASS |
| Native regression script | NATIVE_CLIPBOARD=PASS; NATIVE_REGRESSION_SUITE=PASS; 32 FFI cases; zero fallback runtime and compilation failures |
| Actual compositor, isolated Fedora 44 rootless Podman | JVM and Native PASS; Sway 1.11, wl-clipboard 2.2.1, GraalVM CE 25.6.5.1 |
| Final make check-all | PASS, 1,617 Protos cases passed, 0 failed; no directory-file-limit violations; Native runtime compilation check PASS |

Real compositor evidence predates the final test/documentation-only changes and directory move; production was unchanged by those edits. Both actual runs ended with exit 0, no harness problems, CLIPBOARD-WAYLAND-PASS and empty guest stderr. Each verified external 17-octet input, 44-octet Unicode publication twice, 122,880-octet transfer, replacement, absence and preservation of a 23-octet external selection after close. The first JVM run reported an unwritable Truffle cache because the repository was mounted read-only; rerunning with XDG_CACHE_HOME=/tmp/graal-cache succeeded without fallback or warning. The Fedora image used Sway without its packaged cap_sys_nice file capability, removed inside the test image, not on the host. No personal desktop clipboard was accessed. The KWin virtual probe was exploratory and not used as full interoperability evidence.

The final scripted coverage includes malformed frames and broken lifecycle, descriptor association, backpressure, abandoned receivers, SIGPIPE survival, timeout/cancellation, unchanged shared status flags and cooperative Clipboard plus real PTY Screen composition. The directory limit initially rejected dist (32) and docs/guide/library (31); the new harness was moved under dist/clipboard_tests and guide under docs/guide/library/clipboard. The final directory inventory reported zero violations; Python imports and impact checks passed. No raw local logs are archived here; these are maintainer-reported results, not independent reruns.

## Independently verified remote evidence

[CI run 48505856490](https://github.com/guillermomolina/protos/actions/runs/48505856490) on exact PR head above completed successfully: all 20 jobs successful, including compilerability, four parallel Java shards, serial Java, two Core and six library shards, foreign tests, native-image and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/48505856490/job/149019261161).

- [JVM foreign job](https://github.com/guillermomolina/protos/actions/runs/48505856490/job/149013345392): I205_CLIPBOARD_DENIED, PROTOCOL, PUBLISH and SCREEN all PASS; DISTRIBUTION_UNMODIFIED=PASS. COMPOSITOR=UNSUPPORTED because external tools are unavailable.
- [Native job](https://github.com/guillermomolina/protos/actions/runs/48505856490/job/149013345294): provider-off, denied, protocol, publish and screen checks PASS; NATIVE_CLIPBOARD=PASS and NATIVE_REGRESSION_SUITE=PASS. Real compositor NOT SELECTED.
- [Post-merge push CI 48508246607](https://github.com/guillermomolina/protos/actions/runs/48508246607) was still in progress at inspection; no final result is claimed.

The actual compositor test is implemented in [dist/clipboard_tests](https://github.com/guillermomolina/protos/tree/d41399fc898b8c35c39624a5f9ebcbbd580784b6/dist/clipboard_tests) and has manual isolated JVM/Native acceptance. The owner agreed to defer its mandatory CI execution to a separate general GitHub interoperability pipeline follow-up: reuse revision-bound JVM distribution and external FFM JAR and Native distribution, run in purpose-specific containers without rebuilding Protos, integrate the resulting gate. No new issue identifier or implemented pipeline is claimed here.

## Closure basis

The selected D287 invariants are preserved by the exact published normative contract; residual admission, lifecycle and custody are reconciled against the existing authority. Approval provenance is the recorded selection, the normative owner's explicit residual approval statement, and the maintainer's accepted implementation. PRODUCT_NORMATIVE_PUBLICATION=PASS; PRODUCT_IMPLEMENTATION=MERGED; REQUIRED_PR_GATE=PASS. The exact product revision and CI run above are stable publication and validation identities. Closure is governed by revision-bound comments in I205 and D287, not this record as a live status mirror.
