# AUD028 — protos-devcontainer launcher reconciliation (2026-12-25)

- **Work item:** [AUD028 #1751](https://github.com/protoslang/protos/issues/1751). This record covers `protoslang/protos-devcontainer` only.
- **Contract:** [D307-C](../../decisions/tooling/D307_C_TRUSTED_LOCAL_CLI_DEFAULT_RATIFIED_2026_12_24.md), available since Protos 0.4.357.
- **Pinned runtime:** Native Protos 0.4.317, which predates that contract.
- **Audited baseline:** [`eab8d5c7fd537ed8606e399d785b724bf1ec24d2`](https://github.com/protoslang/protos-devcontainer/commit/eab8d5c7fd537ed8606e399d785b724bf1ec24d2) on `main`, the only remote branch.
- **Publication:** [`b0a7328d4d75ef51369500d3e7d83c7a000f11db`](https://github.com/protoslang/protos-devcontainer/commit/b0a7328d4d75ef51369500d3e7d83c7a000f11db), 59 files, all under `examples/`.
- **Authority:** non-normative. No permission policy, API or runtime change.

## Result

No launch command needed a different grant. On the pinned runtime nothing is granted by default, so the explicit `--allow-...` options in the examples are required, not redundant. `--restricted` was not added because 0.4.317 rejects it.

The publication synchronizes the example snapshot with Protos 0.4.317, plus `io/hidden-secret.protos` from Protos `main`. The accompanying README came from [`protos@d1c9470b0`](https://github.com/protoslang/protos/commit/d1c9470b0), which already described the D307-C defaults. Two passages were corrected before publication to state the 0.4.317 behavior and present the defaults as starting with 0.4.357.

## Launch sites

| Launch site | Classification | Action |
|---|---|---|
| `examples/README.md`, network and `filesystem` default passages | Documentation of the default | Corrected for the pinned runtime |
| Example commands with `--allow-...`, in READMEs and source comments | Explicit least privilege | None; required on 0.4.317, and the same grants replace the defaults from 0.4.357 |
| `entropy/actor-broker.protos` with `--service=service` | Service | None; services receive no defaults |
| `protos test` commands in `modules/public-module-pricing/` and `test-tool-tui/` | Bundled Tool | None; receives no defaults |
| `protos run` commands in `modules/public-module-pricing/` and `modules/package-invoice/` | Trusted local | None; outcomes do not depend on absent capabilities |
| `ffi/` commands with `--allow-library` | Independent native-library trust | None |
| `.devcontainer/Dockerfile` smoke checks; root `README.md` commands | Trusted local; `--version` or print only | None |
| `.devcontainer/devcontainer.json` | Not a launch command; sets the runtime path | None; extension Run/Debug belongs to the `protos-vscode-extension` part of the audit |

No example declares a top-level slot with one of the seven capability names.

## Validation

Run by the agent on the working tree before the commit, on the Linux x86_64 host, outside the container. The runtime was the published 0.4.317 Native asset, matching the SHA-256 in `versions.json`.

| Check | Result |
|---|---|
| Seven common capabilities without options | All absent |
| `--restricted` | Rejected, status 2 |
| Clock, timing, filesystem, entropy, external command and TCP abort examples | Succeed with their grant; fail without it |
| Password hashing, byte pipeline, external execution and resolver-only examples | Succeed with their grant; not run without it |
| `entropy/actor-broker.protos` | With Entropy, prints `entropy-broker ok` and keeps running as a service until stopped; without it, fails |
| Package test groups `timing`, `network` and `resolver` | 2/2 PASS each with their grant; 0/2 each without it |
| `git diff --check` | PASS |

`io/hidden-secret.protos` was run only without a terminal, where it reported that no token was available.

**Not run:** container build; `protos run` package commands and `test-tool-tui/`; interactive `terminal/`, `ui/` and `clipboard/` examples; `ffi/` examples; examples that contact external hosts; Run/Debug from VS Code; any runtime from 0.4.357 onwards.

## Follow-up

When the container moves to Protos 0.4.357 or later, the two README passages must be revised. The examples README also retains `bin/protos protos/examples/...` commands and `../../docs/...` links that match the product repository rather than this one; that predates this work and was not changed.
