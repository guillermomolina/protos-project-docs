# GITHUB033 — Artifact reuse and mandatory Wayland interoperability closure

Date: 2026-12-10.

## Publication identity

- [GITHUB033 #1458](https://github.com/guillermomolina/protos/issues/1458); [PR #1461](https://github.com/guillermomolina/protos/pull/1461), merged 18:28:06 UTC.
- PROTOS_REVISION: [`b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d`](https://github.com/guillermomolina/protos/commit/b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d).
- PR head: `8ef8fba1b14cf58cdadbf5d4407e1bdbaea900af`; tested merge candidate: `f27f26135d7a92728790ef6f88ef321dd1af28a1`.
- Tested and integrated Git trees independently verified identical: `4a6efa9f759cbb0e6aae07e3fa7c36ea83d5b473`.
- Version: `0.4.287-SNAPSHOT`; pending changelog [GITHUB033.md](https://github.com/guillermomolina/protos/blob/b95807446e2ae502c6f3dbdb1befb2dc0c9aa33d/changelog/pending/GITHUB033.md). No version bump or normative change attributable to this issue.

## Delivered contract

Compile the JVM product and Java tests once; consume the verified compiled build in Java, Protos and Native Image build lanes. Partition the ordinary foreign-provider cases across nine independent jobs using one portable JVM distribution and external FFM provider. Reuse the production Native distribution in independent regression tests, with the exact portable JVM artifact for LSP parity. Mandatory dedicated Wayland interoperability uses the same candidate-bound artifacts on both profiles, without rebuilding.

The isolated Fedora 44 image is digest-pinned; headless Sway 1.11, wl-clipboard 2.2.1, GraalVM CE 25.6.5.1. Non-root execution, no network or capabilities, read-only checkout/installations, private runtime and cache. Native guest PATH excludes Java/Maven; the compositor uses its own ordinary PATH. Executable mappings in the private temporary mount permit Truffle attachment without accepting fallback warnings. OCI identity uses the manifest's configuration digest independently of local image-storage implementation. Image manifest digest: `sha256:995be9b248317b685f7447a8d4a7f78f799617ff9cdd332ed5f14ae8c9fbad39`; configuration digest: `sha256:33d1ef730382c0f0bcc859876d2e65f9f91524af4c5715be830853ad39f1cf64`.

## Exact-candidate FULL acceptance

[CI run 48614134811](https://github.com/guillermomolina/protos/actions/runs/48614134811), attempt 1: 31/31 jobs successful; prepare 120 s; required [aggregate job 149402563727](https://github.com/guillermomolina/protos/actions/runs/48614134811/job/149402563727) PASS. [Aggregate artifact 16439725524](https://github.com/guillermomolina/protos/actions/runs/48614134811/artifacts/16439725524) was downloaded and inspected: FULL, exhaustive=true, status=pass; 795 assigned Java candidates, 792 observed, zero unresolved; testCount=7752, skippedCount=28, zero failures/errors; core 1617/1617 and libraries 6786/6786. Foreign: 133 planned, 132 PASS, one optional ordinary-compositor UNSUPPORTED, nine partitions, including all 16 TUI-control cases. This optional ordinary result is not counted as PASS; both mandatory real-compositor cases independently passed.

| Profile | Job | Producer artifact | Result artifact | Producer manifest SHA-256 |
| --- | --- | --- | --- | --- |
| JVM | [149395668580](https://github.com/guillermomolina/protos/actions/runs/48614134811/job/149395668580) | 16435789883 | [16436394497](https://github.com/guillermomolina/protos/actions/runs/48614134811/artifacts/16436394497) | `0b19710a6eb315643dd604e90c35376547bcc7dafd50909d00943c9baa2bdcc6` |
| Native | [149401156610](https://github.com/guillermomolina/protos/actions/runs/48614134811/job/149401156610) | 16438677121 | [16439285662](https://github.com/guillermomolina/protos/actions/runs/48614134811/artifacts/16439285662) | `065dceed3e325c8200c360f6bb9e6909665d6a1278cf83dccf66187a0ffecf36` |

Both producer and consumer attempts are 1. Both real Clipboard records: exit 0, stdout exactly `CLIPBOARD-WAYLAND-PASS\n`, empty stderr, no problems. JVM distribution SHA-256 `2664b1b64911ad6eaa30b8a87b01eb9312378605a3eceb82b4deb7e558eaabf6`; tested provider `8ad819793f6382503938fb3b337458326316c7b595a2788200d3e248a082e92b`. Native distribution `c3065f5c3f1cde9d41fe691535dc175d3c537dac047a758314cd0a4b4f4d0fd2`; executable `451d5a3deb2520d0d7e5b9ed74e8e7a7b70ed2a6eea75802bfbf1b4af37f2164`. Result SHA-256 JVM `cfe01d645d3a9e8e8cb333b7fa50acb53686a60c09f40ef7ad5737083659d739`; Native `ff38b0b5227c6cdf20b26b9e8e15d189382b80df4d4cb505f35c86f617853e4b`.

## Validation history and limitations

Maintainer local make check-all passed before final CI-only repairs. Subsequent targeted checks and FULL remote acceptance covered the integrated candidate. Earlier runs preserve GHCR access and OCI identity failures ([48601567009](https://github.com/guillermomolina/protos/actions/runs/48601567009)), concurrent TUI inventory reconciliation ([48607145491](https://github.com/guillermomolina/protos/actions/runs/48607145491)), and temporary-mount/compositor PATH failures ([48609296319](https://github.com/guillermomolina/protos/actions/runs/48609296319)); all mandatory gates subsequently passed on the exact integrated tree. No cross-platform Wayland generalization or measured whole-CI speedup is asserted. No production Java/C/Protos or normative changes in the PR delta; test-only Java and infrastructure changes are included. No further work item is needed for this bounded closure.
