# D296 — General standalone filesystem publication assurance

Issue: [D296 #1487](https://github.com/guillermomolina/protos/issues/1487).
**Unresolved research scope**, not a selected decision or implementation
authorization. Established by the approved
[D294-C1-R5/R5-R1 amendment](../../decisions/tooling/D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md).
Product research baseline:
[506a12257ce8afa541cfd869ef08dd9080b3a2a2](https://github.com/guillermomolina/protos/commit/506a12257ce8afa541cfd869ef08dd9080b3a2a2).

## Observed need and constraints

I207 [#1463](https://github.com/guillermomolina/protos/issues/1463) is completed.
FILESYSTEM section 20.5 requires the actual reinforced provider with an
explicit immutable ordinary-access-profile assurance bound to that exact
Filesystem grant; Entropy is separate. Ordinary CLI reinforced selection
does not assert this profile; the existing standalone embedding factory
`FilesystemGrant.directoryWithOrdinaryAccessProfile(root)` does.
Do not infer assurance from path, modes, provider identity, package metadata,
user identity or guest arguments. A portable provider cannot silently become
reinforced; no fallback or private operation. Unsupported publication fails
before entropy/effects under the existing contract. No editor-specific
launcher, extra provider, generic metadata subsystem or public support query
is preselected.

## Research and delivery

Read D280-P2, FILESYSTEM section 20.5, PROCESS_IO and the actual CLI/embedding
paths. Compare meaningful host assurance alternatives per GITHUB010,
including status quo/deferral. Investigate default, malformed and repeated
options, modes and grant identity, preflight isolation, diagnostics,
compatibility and failure before effects. Exact option name and scope are
unselected. Apply owner approval and GITHUB021 gates before ratification.

After ratification, allocate the appropriate I-family implementation, with
normative reconciliation in that same Issue (no separate normative Issue),
affected spec fragment, focused and integrated tests, guide/CLI help,
tutorials/examples and changelog. Every production Java change must first
have a pinned equivalent method, annotation and behavior in another Truffle
language, preferably GraalPy; guest long/double/boolean, no invention or
bypass. TOOL019 consumes the actual delivered capability, not merely this
design. Live status and scheduling belong to the owning Issue, not this record.
