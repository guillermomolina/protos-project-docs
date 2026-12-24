# D307-C — Common host capabilities by default for local programs

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record.

- Owning decision: [D307 #1643](https://github.com/protoslang/protos/issues/1643).
- Comparison and affected specification text: [decision packet](../../work/D307/D307_TRUSTED_LOCAL_CLI_DEFAULT_PACKET.md), candidate C.
- Normative owner after integration: `spec/io/PROCESS_IO.md` §22.

## Approval

The owner first rejected an explicit `--trusted` option because Python needs no argument, and chose trust by default. After the exact contract below was presented, the owner answered "apruebo D307-C". This is agent-recorded approval provenance, [also recorded on the Issue](https://github.com/protoslang/protos/issues/1643#issuecomment-8023680090), not an owner-authored comment.

## Selected contract

```sh
protos backup.protos                      # all default grants
protos --allow-network client.protos      # Network only
protos --restricted unknown.protos        # no grants
```

1. **Scope:** SOURCE files, `-e`, REPL, `run` and `debug`.
2. **Default grants**, when no capability option is given: `filesystem`, `network`, `resolver`, `entropy`, `clock`, `timing` and `execution`. The list is closed; a future capability joins only with explicit owner approval.
3. **Filesystem:** the invocation directory, in portable mode, without the migration warning.
4. **Restriction:** any `--allow-*` option for a capability in that list disables the default and grants only what is listed. `--filesystem-mode` and the ordinary-access-profile assurance keep their current rules.
5. **`--restricted`:** grants nothing by itself and may be combined with `--allow-*`.
6. **Separate trust:** `--allow-library`, `--foreign-provider-path` and `--inspect` stay explicit and do not disable the default.
7. **Unchanged:** `--service`, bundled Tools and embedding receive no default grants.
8. **Failure:** an implicit grant that is unavailable is reported on stderr and its slot is absent. An explicit grant still fails before guest execution.
9. **No inheritance:** imports, Actors, isolated parallel work and other Processes receive nothing automatically.
10. **Source of policy:** neither the project nor environment variables can change it.

**Accepted incompatibilities:**

- An invocation that omitted options in order to stay restricted must add `--restricted`.
- A script run without capability options that creates a top-level slot with one of the seven names fails, because the slot already exists.

**Security statement:** the default is for code trusted with the user's account. Neither it nor `--restricted` is an operating-system sandbox.

## GITHUB021 invariant and delta audit

| Earlier decision | Result |
|---|---|
| D247: Network and service are independent; no authority from `package.toml` | Preserved. Its default-off Network selection is **superseded** for local programs. |
| D248: one grant per session, no inheritance, in-root confinement | Preserved. The default-off selection and the explicitly selected root are **superseded**. |
| D248: `--allow-filesystem` is not a general `--allow-all` | Preserved. The option still grants Filesystem only. |
| D249: Resolver is independent of Network | Preserved: `--allow-network` alone still grants no Resolver. Its default-off selection is **superseded**. |
| D229: external execution is separate from other capabilities | Preserved. The default-off CLI selection is **superseded**; embedding is unchanged. |
| D243, D253, D269: Entropy, Clock and Timing are separate and need host authorization | Preserved, with the launcher default as that authorization. The CLI opt-in is **superseded**. |
| D250: a new Process receives only what its host authorizes | Preserved. |
| D280-P2: portable default, no fallback between modes, warning on an unqualified option | Preserved. The implicit grant is portable and prints no migration warning. |
| D282, D292, D293: Tool authority is separate | Preserved. |
| D259: native libraries need their own authorization | Preserved. |
| D297: cooperative interruption is an independent option | Preserved. |

The audit found no conflict beyond the defaults that the owner explicitly reopened. The direct contradiction in `EXTERNAL_PROCESS.md` §1 is the default-off execution selection already covered by that approval.

## Implementation requirements

- The specification, launcher, help, guide and tests change together, with a prominent notice of the incompatible security default.
- An unused default Network grant must not start its poller thread. It does today; see section 7 of the packet.
- Validation covers every entry in the contract, each restriction, implicit and explicit failures, and the unchanged service, Tool and embedding rules.

## State at ratification

Nothing in this record is implemented. The specification and the launcher at [`fbaeccccc`](https://github.com/protoslang/protos/commit/fbaeccccc70021028b81b55d45327f1f8375f8b8) still use the earlier defaults. No build or test was run for this decision, and startup cost was not measured.

## Deferred

- [D309 #1659](https://github.com/protoslang/protos/issues/1659): interpreter lines.
- [D310 #1660](https://github.com/protoslang/protos/issues/1660): host paths outside the launch directory.
