# D319-B1 — Import root of a linked direct entry file

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `fc1449e8`](https://github.com/protoslang/protos/commit/fc1449e8dd0685a00e954ee57120248ded196c7f); see the [evidence record](../../evidence/I225/I225_D319_B1_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D319 #1696](https://github.com/protoslang/protos/issues/1696).
- Comparison and evidence: [decision packet](../../work/D319/D319_LINKED_ENTRY_IMPORT_ROOT_PACKET.md), candidate B1.
- Product baseline of the decision: [`9c532f2ec`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d).
- Completes [D137-B′](D137_DIRECT_ENTRY_LOCAL_SOURCE_RESOLUTION.md) and preserves [D065-B](D065_FILE_BACKED_TOOLING_SOURCE_PATH_IDENTITY.md).
- Normative owner: `spec/semantics/MODULES.md`.

## Approval

The alternatives, the scores, the eight-point contract and the exact text below were presented to the project owner in the active interaction, with the question whether to approve D319-B1 with those eight points and that text. The owner answered "Apruebo D319-B1, publica la ratificación". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

1. **Root.** If the last component of the selected path is a symbolic link, the whole chain is followed and the root is the directory of the real file. Otherwise nothing changes, even if earlier directories in the path are links.
2. **Identity.** The entry uses the name of the real file, so importing it again returns the same module instance.
3. **One resolution.** The source is read from the same file that determines the root. A later change of the link does not mix two versions.
4. **Displayed paths.** The entry keeps the path of the link, and its imports show the real path. Source read permission still admits only those exact paths.
5. **Broken or circular link.** A read error before execution, as today.
6. **Entry without a real location**, for example `protos <(...)`. It runs as today, and its relative imports fail.
7. **Scope.** The same rule applies to direct execution, `debug`, `--service` and the Java sessions that open a file, on JVM and Native.
8. **Unchanged.** Confinement to one root, rejection of links in imports, `run`, `-e`, the REPL and the default Filesystem grant, which stays on the invocation directory.

Text for `MODULES.md`:

> When the selected path of a direct-file entry ends in a symbolic link, the direct-file root is the directory containing the file that the link finally reaches, and the entry's module identity is that file's identity within that root. Otherwise the root is the directory containing the selected path.

**Accepted cost:** a program that relies on files next to the link no longer finds them. If the real directory has a file with the same name, that file is loaded without a warning.

## GITHUB021 invariant and delta audit

| Approved rule | Result |
| --- | --- |
| D137: the root is the directory of the selected direct entry | Completed for a linked entry. The approved D137 packet allowed the launcher to canonicalize the entry before setting the root; the D137 record did not carry that sentence. |
| D137: importing the entry again returns the initial instance | Preserved, and now also true for a link in the same directory as its target. |
| D137: importer-relative resolution, one confined root, no links in imports, no working-directory fallback | Preserved. |
| D137: `debug` follows the direct-file contract | Preserved. |
| D137: no general Filesystem capability | Preserved. |
| D065: tools show the selected path; links are not resolved only for presentation | Preserved. Imports show the real path because their root is the real directory. |
| D307-C: the default Filesystem covers the invocation directory | Unchanged. |

```text
DECISION_APPROVAL_PROVENANCE=PASS
DECISION_INVARIANT_CONSISTENCY=PASS
```

## Publication

[I225 #1701](https://github.com/protoslang/protos/issues/1701) published the normative text, the implementation, tests and the guide.

## Deferred

- An explicit `--source-root` option.
- Links in imports.
- `..` after a linked directory in the entry path, and entry names that differ only in case.
