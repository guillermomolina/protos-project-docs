# BUG050 — HTTPS loopback close observation publication and acceptance

Date: 2026-12-06

## Publication identity

- [BUG050 #1329](https://github.com/guillermomolina/protos/issues/1329).
- [PR #1330](https://github.com/guillermomolina/protos/pull/1330), merged into main at 04:27:38 UTC.
- PR head [`b89344fd6d24c8ac5d37d84bfdead9f5c905f91d`](https://github.com/guillermomolina/protos/commit/b89344fd6d24c8ac5d37d84bfdead9f5c905f91d); base `a0139307c27823c55ed1294ff1e3daa0efcb2b6e`.
- Integrated revision [`afee083c1af30f56cf73c9b06024732b8dff1f5f`](https://github.com/guillermomolina/protos/commit/afee083c1af30f56cf73c9b06024732b8dff1f5f), Maven `0.4.286-SNAPSHOT`. One Java test file changed, eight additions and three deletions. No production, specification, version or implementation changelog change.

## Defect and bounded correction

Two independent library PRs reproduced the same error in Java parallel shard 3:

- [XML PR #1321, run 47601636344, job 145931543204](https://github.com/guillermomolina/protos/actions/runs/47601636344/job/145931543204): 1,882 tests, zero assertion failures, one error, 13 skipped.
- [Markdown PR #1325, run 47601961531, job 145933802847](https://github.com/guillermomolina/protos/actions/runs/47601961531/job/145933802847): identical counts and exception.

Both logs report `SocketTimeoutException: Read timed out` in `Origin.serveTls:895`, propagated through `Origin.afterResponse:860` and `largeBinaryHttpsBodyOverLoopbackPreservesContentAndVerifiedTls:737`. The original test had already verified the full 1,425,139-byte response before this exception. A five-second fixture read budget began immediately after transmitting ciphertext, while guest-side response processing could still be active. A fixture deadline race is a supported explanation, not a deterministically established root cause of every historical TLS timeout.

The integrated correction is limited to [ProtosHttpUrlClientIntegrationTest.java](https://github.com/guillermomolina/protos/blob/afee083c1af30f56cf73c9b06024732b8dff1f5f/src/test/java/com/guillermomolina/protos/execution/integration/http/ProtosHttpUrlClientIntegrationTest.java): it retains the five-second accept/request and Future observation budgets, sets a 30-second socket read inactivity timeout after response transmission, and observes transport closure immediately after the guest invocation returns, before host-side traversal of the returned bytes. The existing 30-second JUnit method timeout, TCP EOF, TLS close_notify, TLS 1.3, ALPN and exact byte-content assertions remain. No test exclusion, acceptance waiver, retry policy or production transport change was introduced.

## Acceptance evidence

- Maintainer-provided focal transcript: 19/19 PASS, no failures/errors/skips, 10.76 seconds for the class, Maven BUILD SUCCESS.
- Maintainer reports local `make check-all` PASS; Core and tool suite 1,614/1,614, zero failures, 29 seconds. Local tests were not independently rerun.
- [Required exhaustive PR CI 47606691870](https://github.com/guillermomolina/protos/actions/runs/47606691870): first attempt, all 20 jobs successful, including Java parallel/serial, both Core shards, all six Standard Library shards, foreign providers, compilerability, Native Image and [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/47606691870/job/145951873987).
- [Java parallel shard 3](https://github.com/guillermomolina/protos/actions/runs/47606691870/job/145947512296): HTTP URL client class 19/19 PASS, zero failures/errors/skips, 36.14 seconds total class duration; full shard 1,882 tests, zero failures/errors, 13 skipped, BUILD SUCCESS. This is the same shard and class as the preceding failures; class duration is not the individual method or response-close duration.
- CI tested merge `7a179bc62e343750e8eecaba674b91a983ef90eb` and integrated commit share identical tree `eaa8b47f96e79c3dde839102c5213e63932c742a`, verified through GitHub Git commit metadata. The integrated squash commit has the tested base as its parent.
- [Post-merge push CI 47608321680](https://github.com/guillermomolina/protos/actions/runs/47608321680) was queued at the publication checkpoint; no final post-merge result is asserted.

## Disposition

The bounded fixture correction is published and has passed the required exhaustive PR gate, including the formerly failing lane. Close the implementation issue on that evidence. Subsequent unrelated PRs must validate against current main through the existing strict gate. Their post-fix outcomes were not yet observed at this checkpoint, so this record does not claim that all intermittent transport failures are eliminated. If the timeout recurs, investigate the actual TLS/TCP cleanup path rather than further enlarging deadlines. No additional benchmark or semantic change is claimed.
