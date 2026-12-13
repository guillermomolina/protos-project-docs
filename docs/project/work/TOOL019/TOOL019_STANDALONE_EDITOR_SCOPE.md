# TOOL019 — Standalone Protos source Editor application

Issue: [TOOL019 #1465](https://github.com/guillermomolina/protos/issues/1465).
Authority: [selected D294-C1-R5/R5-R1 amendment](../../decisions/tooling/D294_C1_R5_R1_STANDALONE_EDITOR_DISTRIBUTION_SELECTED_2026_12_12.md),
retaining the unchanged [R3/R4 contract](../../decisions/language/D294_C1_R3_EDITOR_CONTRACT_SELECTED_2026_12_10.md).
This record defines scope and acceptance routing, not implementation release.
Live lifecycle and blockers remain Issue-owned.

## Scope

Retain the existing TOOL019 identity. Implement an ordinary independently
released Protos application in [protos-tools](https://github.com/guillermomolina/protos-tools),
using an ordinary package, `protos run Main`, documented public APIs only,
explicit host grants, and the repository's exact APL source notice.
No bundled editor command, production Java, private toolchain modules,
duplicate editor/lexer/segmentation/terminal/filesystem facilities, bypass,
installer or speculative framework. The historical bundled deliverables are
superseded, not a second implementation route.

Owner clarification (2026-12-13): ordinary repository-local shell launch
scripts in `bin/` are permitted. The final owner-selected application name is
ProtosEdit, package `protosedit`; `bin/pedit` (previously proposed as
`bin/protos-editor`) is a convenience
entry point to the existing public `protos run Main` route, not a new
execution mechanism, installer, bundled command or privileged bootstrap.
The script may resolve the package root and the requested document directory,
construct explicit host grants and forward guest arguments. Its grant policy
must be documented: the requested file's parent (or the current directory
when no file is supplied), independent Entropy and native-library grants,
and an explicitly named clipboard socket and seat when selected by the host
script. The host script is responsible for any ordinary-access-profile
assertion; it must not claim safe publication from a guest argument, bypass
provider admission, silently downgrade confinement or infer authority from
package identity. Host-side session discovery does not change the guest
clipboard contract. All application functionality remains in Protos.
The user approved this bounded clarification; no new work identity or
runtime contract is introduced.

I207 #1463 and I208 #1464 are delivered; I209 is independent. D294 governance
integration is verified at
[Protos PR #1489](https://github.com/guillermomolina/protos/pull/1489) and
[Protos Tools PR #1](https://github.com/guillermomolina/protos-tools/pull/1);
see the linked decision's final integration checkpoint. The general Filesystem publication assurance implementation
[I210 #1492](https://github.com/guillermomolina/protos/issues/1492) is delivered
by [PR #1498](https://github.com/guillermomolina/protos/pull/1498); see
[revision-bound evidence](../../evidence/I210/I210_D296_C1_PUBLICATION_AND_VALIDATION_2026_12_13.md).
The independent upstream delivery of [I211 #1493](https://github.com/guillermomolina/protos/issues/1493)
(D297-C1-R1 [cooperative interruption](../../decisions/tooling/D297_C1_R1_STANDALONE_COOPERATIVE_INTERRUPTION_SELECTED_2026_12_13.md)) is delivered by [PR #1502](https://github.com/guillermomolina/protos/pull/1502); see
[revision-bound evidence](../../evidence/I211/I211_D297_C1_R1_PUBLICATION_AND_VALIDATION_2026_12_13.md).
Both independent general capabilities are now integrated and validated. TOOL019
retains its own application acceptance obligations; live readiness is Issue-owned.
Native dependency registration and live status remain Issue-owned; these links
do not themselves establish native edges.
Do not implement upstream authority or interruption in TOOL019 or treat
design closure as capability delivery.

## Acceptance and documentation

Retain R3/R4 single-document/UTF-8/Unicode and history budgets; one ordinary
event loop with borrowed presentation, Escape menu, New/Open/Save/Save As,
Find/Replace/Go to line/mark/internal clipboard/Undo/Redo/Quit, optional
explicit Wayland clipboard, dirty confirmation and exact conflict/commit
outcomes. Application owns Screen and cleanup. No silent discard, fallback,
automatic retry, CAS or crash-durable namespace promise.

Validate actual matching manifest/lock, compatible runtime, argument split,
help after ordinary host preparation, guest invalid args 1 and host usage 2,
missing/unused independent grants, safe publication refusal, exact byte
fidelity, conflict/no-clobber, cleanup and cancellation before/after commit,
small/resized terminal, optional clipboard, and real PTY restoration on
Native distributions only. The main Protos repository owns runtime JVM/Native
compatibility validation. Validate the repository launch script separately
for argument forwarding, path/grant scope, and actual ordinary Native execution. Keep application documentation, launch instructions,
tutorials and examples in the application repository, including capabilities,
supported distribution and negative cases; document public library/runtime
changes in the respective upstream I issues. No separate normative Issue.
No version or release publication before required validation. No tests after
a final version-only bump under the applicable repository policy.

## Integrated implementation checkpoint (2026-12-13)

The 0.1.0 source implementation, application documentation and launch policy
were integrated in [Protos Tools PR #2](https://github.com/guillermomolina/protos-tools/pull/2)
at [fe89f1612145f3472bedcb905f43e0e56ca2ee6c](https://github.com/guillermomolina/protos-tools/commit/fe89f1612145f3472bedcb905f43e0e56ca2ee6c).
See [revision-bound validation evidence](../../evidence/TOOL019/TOOL019_PROTOS_EDIT_0_1_0_MERGE_AND_VALIDATION_2026_12_13.md).
Integrated Native validation passed, including all 33 live PTY scenarios and
38 observer tests, with KDE Wayland clipboard exercised. Separate GitHub
release tagging was not verified at this checkpoint. The initial scope does
not include permanent menus, mouse interaction, windows, scrollbars or a
performance improvement claim. No new formal work identity is allocated.
