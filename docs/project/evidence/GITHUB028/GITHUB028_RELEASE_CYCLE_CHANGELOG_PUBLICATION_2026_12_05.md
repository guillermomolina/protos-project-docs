# GITHUB028 — Release-cycle versioning and changelog fragments

Date: 2026-12-05

## Published prerequisite

- Owner: [GITHUB028 #1293](https://github.com/guillermomolina/protos/issues/1293).
- Product revision: [`8e0962968d9e7cb317cbed0db5b343bfda4eafc5`](https://github.com/guillermomolina/protos/commit/8e0962968d9e7cb317cbed0db5b343bfda4eafc5), published to main by the human executor.
- Parent: `cf7ea06fbbcf130b7f9b52f4c7dd5a27f4e71595`.
- Maintainer terminal: 27 files, 1,173 insertions, 208 deletions.
- Maven development version unchanged: `0.4.286-SNAPSHOT`.
- Consolidated specification revision unchanged: `0.1.525`.

The owner approved release-cycle versioning and independent changelog fragments
as a prerequisite to mandatory validated PR integration. This publication
changes governance and distribution tooling, not normative language semantics
or production Java.

## Implemented behavior

Ordinary changes no longer reserve a numeric version or edit shared consolidated
changelogs. Implementation and specification fragments are independent Markdown
files, committed with their respective changes. Explicit human consolidation
preserves historical entries and precedes release baseline selection. The two
version streams remain independent. Normative changes are authoritative upon
accepted integration.

Local Native SNAPSHOT installation keys use the first 12 hexadecimal digits
of SHA-256 of the verified file-checksum inventory, with full identity and
inventory verification retained. Legacy bare SNAPSHOT installations remain
manageable; public release naming and Maven coordinates remain unchanged.

Release baseline validation rejects pending fragments at the selected revision.
Release preparation reads the specification revision from that exact baseline,
rather than the moving checkout. The existing release-only POM transition and
candidate lineage contract remain in force. The directory-limit exception is
limited to the two pending folders; implementation fragment impact classification
matches the consolidated implementation changelog. Missing required fragments
remain a review concern, not a path-to-issue admission engine.

## Validation and limitations

The human executor reported the focused infrastructure regressions and final
`make check-all` PASS. The focused command covered consolidation, release
identity, local SNAPSHOT and official installer behavior, candidate lineage,
version transition, candidate validation, release preparation, portable
release mode, directory limits and validation impact. No independent per-test
counts or complete logs were supplied. The staged diff check succeeded in the
maintainer's commit/push command. The exact product commit was independently
retrieved from GitHub with all 27 changed paths.

[Push CI 47481041543](https://github.com/guillermomolina/protos/actions/runs/47481041543) was pending at this checkpoint; no remote
exhaustive PASS is claimed. No public release was authorized or published.

## Remaining GITHUB028 scope

Mandatory exhaustive PR aggregate acceptance, current-base enforcement,
repository branch protection, maintainer PR handoff, safe evidence custody
and real rejection/merge demonstrations remain outstanding. Existing push CI
must remain unless equivalent exact-tree evidence transfer is established.
This is a publication checkpoint, not closure of GITHUB028 or a change to
existing historical DIST001 release evidence.
