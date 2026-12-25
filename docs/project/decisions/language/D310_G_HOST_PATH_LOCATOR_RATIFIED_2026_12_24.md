# D310-G — Host path locator for trusted local programs

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `bff0bc9a`](https://github.com/protoslang/protos/commit/bff0bc9a165eb41620c27578376b0a7d8ce2dbf4); see the [evidence record](../../evidence/I222/I222_D310_G_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D310 #1660](https://github.com/protoslang/protos/issues/1660).
- Comparison and evidence: [decision packet](../../work/D310/D310_HOST_PATH_ACCESS_PACKET.md), candidate G.
- Product baseline of the decision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88).
- Normative owners: `FILESYSTEM.md` §§20, 20.1, 20.2 and 20.6, `PROCESS_IO.md` §22 and `MODULES.md`.

## Approval

The candidates, the scores and the 13 points below were presented to the project owner in the active interaction, followed by examples. The owner was asked to approve D310-G, with `hostPaths` as the eighth default grant and `followLink: false`, and answered "apruebo D310-G". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

```text
source: hostPaths.locate("/etc/hosts").value()
Files.readAllText(source.filesystem, source.path, Encoding.UTF8).value()
```

1. **Capability:** a `hostPaths` slot, only in the initial module of the RootActor, with one operation: `locate(text, followLink: false) -> Future`.
2. **Result:** a frozen object with `filesystem` and `path`. The Filesystem is portable and writable, over the real parent directory. The Path has one component.
3. **Directories without a final name** (`/`, `..`, `C:\`): the Filesystem is that directory and `path` is `Path.relative()`.
4. **Relative text** starts at the launch directory, fixed at startup. `~`, variables and wildcards are not expanded.
5. **Links and `..` in the parent** are resolved as the operating system does, never by removing text.
6. **Final entry:** not followed if it is a link. `followLink: true` locates its target, which must exist.
7. **Existence:** the parent must exist; the final entry may be absent. `locate` creates nothing.
8. **Errors:** an invalid argument or unrepresentable text fails with `InvalidIOArgument`. A missing or denied parent fails with `IOError`.
9. **Special files** cannot be opened, as today. The program is responsible for not selecting a pseudo filesystem; §20.1 must say so.
10. **Windows:** drive and UNC paths are accepted. `D:foo`, `\foo`, `\\?\`, `\\.\`, device names and alternate data streams are rejected.
11. **Grant:** `hostPaths` becomes the eighth default grant of D307-C. `--allow-host-paths` selects it explicitly, under the same rules as the other capability options.
12. **Reach:** services receive it only with the option; embedding and bundled Tools do not receive it. Imports, Actors, isolated parallel work and other Processes do not inherit it. It is revoked when the Process ends.
13. **Reinforced mode** affects only `filesystem`. Located Filesystems are always portable.

**Accepted incompatibility:** a script run without capability options that creates a top-level slot named `hostPaths` fails, because the slot already exists.

**Security statement:** the default is for code trusted with the user's account. A located Filesystem covers the whole parent directory, not only the named entry. Neither this capability nor `--restricted` is an operating-system sandbox.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
| --- | --- |
| D307-C: closed set of seven default grants | **Reopened and extended** to eight by this approval. Its other rules are preserved. |
| D248, D250, D276: no derivation of Filesystems by a guest program | **Reopened** only for `hostPaths.locate`. An ordinary Filesystem still derives nothing. |
| D250: derived grants for a new Process never exceed the authority of the requester | Preserved. `locate` works inside one Process. |
| D037, D169: structural, downward `Path` without authority | Preserved. `Paths.parse` still rejects absolute paths and `..`. |
| D276: `std:io/files` does not follow links | Preserved. Links are resolved before the Filesystem exists. |
| D280-P1: controlled-namespace preconditions | Preserved, with the program selecting the directory (point 9). |
| D280-P2: portable and reinforced modes, no fallback | Preserved. |
| D171: no guest capture; captured Filesystems create no others | Preserved. |
| D229: host text for external commands is separate from `Path` | Preserved. |
| No ambient access through `Path` or `import` | Preserved. |
| PLAT085 | Independent and unchanged. |

Both reopened points were identified as such in the proposal that the owner approved.

## Publication

[I222 #1693](https://github.com/protoslang/protos/issues/1693) published the normative text, runtime, launcher, tests and documentation. The approved points did not say how to treat empty text or a trailing separator (`/etc/`). Both choices returned to the owner; see the next section.

## Owner clarifications for I222

The project owner selected both answers in the active I222 interaction. This is agent-recorded approval provenance.

- **Trailing separator:** it behaves as in the operating system. `/etc/` means the same as `/etc/.`: the Filesystem is that directory and `path` is `Path.relative()`. A missing directory or a regular file fails with `IOError`.
- **Empty text:** `locate("")` fails with `InvalidIOArgument`.

## Deferred

- Conversion of a Path back to host text.
- Creation of missing parent directories.
- Read-only locations.
- Embedding.
