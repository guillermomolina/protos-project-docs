# PLAT083 — The frontend seed is a data file with its own sources (RATIFIED, 2026-12-26)

Issue: [PLAT083 #1241](https://github.com/protoslang/protos/issues/1241). Implementation: [I190 #1249](https://github.com/protoslang/protos/issues/1249). Status: explicitly approved by the project owner on 2026-12-26. Implemented in [`60fcc47c`](https://github.com/protoslang/protos/commit/60fcc47c2713dfa457c0e6bc68cb5852a1a37230) ([evidence](../../evidence/I190/I190_PUBLICATION_AND_VALIDATION_2026_12_26.md)).

## Decision

Building Protos without the Java lexer and parser needs a starting point: Core and parser sources that something already recognized. That seed is a compressed data file in the repository. Each entry holds the text of a source and its Surface tree.

- The build runs the parser stored in the seed. That parser recognizes any library source whose current text is not in the seed.
- A working Protos build regenerates the seed. It is needed only when library sources use syntax the seed does not know, when the stored Core no longer runs on the current Java runtime, or when the current parser gives a different tree for them.
- The file is used only by the build. It is not part of the JAR or the Native executable.
- A test recognizes stored text again and checks that the tree is the same.

The Java lexer and parser, `SeedEmitter`, `scripts/i190-a.py` and the tests of the I190-A experiment are deleted.

## What changes in earlier decisions

[PLAT083-B](PLAT083_SELF_HOSTED_FRONTEND_RATIFIED_2026_12_03.md) selected a generated Java file, `GeneratedFrontendSeed.java`, that had to match the current sources exactly, and avoided a serialized format. This replaces those points. The rest stays, including that an ordinary build needs no earlier Protos executable.

## Reason

The generated Java file is 4.6 MB for about 70 sources. Any edit to one of them would fail the build until the seed was regenerated, and pull requests that touch Core would often conflict in it.

## Alternatives

- **The generated Java file.** Rejected for the reasons above.
- **An earlier published Protos in every build, as Go and Rust do.** It stores no generated file, but every clean build would depend on a download, published versions would need a stable way to hand over trees, and new syntax would have to be published before Core could use it.

## Costs

The project maintains a private format, and the file cannot be reviewed by reading it.
