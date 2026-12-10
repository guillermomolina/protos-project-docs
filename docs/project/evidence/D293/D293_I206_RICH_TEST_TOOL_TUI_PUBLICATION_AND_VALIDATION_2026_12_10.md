# D293 / I206 — Rich Test Tool TUI publication and validation

Publication date: 2026-12-10. This is a revision-bound, non-normative closure
record for [D293 #1440](https://github.com/guillermomolina/protos/issues/1440) and
[I206 #1460](https://github.com/guillermomolina/protos/issues/1460).

## Decision and product publication

- Exact approved [D293-C1-R1 candidate](https://github.com/guillermomolina/protos-project-docs/blob/7699a77a9c6cf95f47569803cdb34b6993b2f76a/docs/project/evidence/D293/D293_C1_R1_EXACT_RESIDUAL_CANDIDATE_2026_12_10.md), clauses 1–8.
- [Selection, approval provenance and normative/invariant review](https://github.com/guillermomolina/protos-project-docs/blob/d66fc53e8529140668e15dff5fa1dfdd64fed565/docs/project/decisions/language/D293_C1_R1_RICH_TEST_TOOL_TUI_CONTRACT_SELECTED_2026_12_10.md).
- [PR #1467](https://github.com/guillermomolina/protos/pull/1467), squash-merged into main at 17:40:40 UTC. Final PR head: `17e23d1d1d7d734bbf6d61a8201c42bf8e3c6e52`.
- PROTOS_REVISION: [`3f1cf091d9534c67edda5e8a92a9dcc01caf2241`](https://github.com/guillermomolina/protos/commit/3f1cf091d9534c67edda5e8a92a9dcc01caf2241); main was re-read at that exact revision. 67 changed paths.
- Implementation version remains `0.4.287-SNAPSHOT`; this is main integration, not a released distribution. GITHUB028 pending fragments, not a per-PR version bump.

The implementation and product normative reconciliation required by the
ratified decision are published together. The original selection record's
pending-publication statements are historical at its recorded revision;
this record establishes the later publication.

## Published contract and boundaries

- Ordinary Panel and exact Integer ProgressBar; guarded borrowed regional
  terminal composition with `presentationOn`, `draw`, `handle`,
  `setEnabled` and `setStyle`. Shared modal and non-modal layout/rendering/
  interaction; caller retains Screen acquisition, input, publication and close.
- Opt-in Test Tool dashboard, bounded visible running/recent-failure references,
  elapsed/counters, Pause/Resume admission and confirmed permanent Stop.
  Already admitted Cases drain normally; unadmitted Cases have no fabricated
  result. Stopped invocation exits 130 absent INFRA, or 3 with INFRA.
- Live completion-order and final logical-order failure inspection; selection
  by stable CaseRef, fixed 256-source-byte evidence blocks, reversible Raw
  escapes and Readable LF breaks. No interpretation of captured ANSI.
- One existing logical runner, one presentation child, bounded polling and
  one shared pause-only timer. D176 watchdog, distinct Ctrl+C behavior,
  Case isolation, ordinary CLI/list/CI and noninteractive capture are preserved.
- Protos-first implementation; the only production Java file changed is
  `ProtosCli.java`, covering the existing CLI stopped-outcome/exit mapping
  and help. The maintainer explicitly authorized this narrow boundary change
  during implementation after comparison with the existing launcher exit
  handling precedent; no new Java UI, scheduling, Screen or authority
  infrastructure. No new Core primitive or Screen API.
- Exact published owners:
  [WIDGETS](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/spec/ui/WIDGETS.md),
  [PROCESS_IO](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/spec/io/PROCESS_IO.md),
  [language catalogue](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/spec/PROTOS_LANGUAGE_SPEC.md).
- Product [I206](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/changelog/pending/I206.md)
  and specification [D293](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/spec/changelog/pending/D293.md)
  pending changelog fragments are present. Public
  [Test Tool guide](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/docs/guide/tools/test-tool.md),
  [UI guide](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/docs/guide/library/ui.md),
  [terminal guide](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/docs/guide/library/terminal.md),
  [regional tutorial](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/protos/tutorials/19-terminal-and-ui/07-regional-presentation.protos),
  [regional example](https://github.com/guillermomolina/protos/blob/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/protos/examples/ui/regional-presentation.protos)
  and [external admission example](https://github.com/guillermomolina/protos/tree/3f1cf091d9534c67edda5e8a92a9dcc01caf2241/protos/examples/test-tool-tui)
  are reconciled.

## Maintainer-executed local validation

The following are reported local observations from the implementation session,
not tests executed by the coordination agent. Counts from overlapping focal
runs are not added as if they were disjoint.

| Gate | Result |
| --- | --- |
| Test Tool and terminal affected Java suite | 465 tests initially, one old noninteractive progress-summary regression; repaired and the affected 21-test rerun passed |
| UI conformance | 146/146 JVM and 146/146 Native |
| Real PTY | 25/25 JVM accumulated, 25/25 Native; each includes UI acceptance, 22 Test Tool scenarios, repository routes, and no-TTY refusal |
| Repository-route acceptance | Five selected Cases passed in each applicable harness; explicit presentation authority isolation |
| Final model regression | 1/1 after selector-first bounded identity display |
| Regional module relocation | 18/18 Java focal regression |
| Documentation learning material | Semantic widget tutorial completed; admission example 7 PASS / 1 deliberate FAIL |
| Final local `make check-all` | PASS; Java smoke 40/40, Protos core smoke 1617/1617; directory inventory passed after relocation |

Local repairs covered exact-width LF capture, release of temporary pause on
unexpected presentation-child termination, deterministic PTY admission
barriers, bounded in-flight traversal, stopped-only incomplete summaries,
forced publication of regional test markers, selector-first running labels,
and grouping private presentation modules under `test/interactive/`.
The directory-limit repair reduced direct file count from 32 to 29 before
publication. The final local gate was reported before the PR was created.

## Exact-candidate remote validation

- Initial [CI 48597397833](https://github.com/guillermomolina/protos/actions/runs/48597397833)
  had eight failures in the 2052-test Java parallel partition: the commit
  omitted the locally corrected `PresentationDoubles.protos` imports after
  relocating the presentation modules. This was not classified as a flaky
  test or suppressed.
- The correction was published on the same PR; the merged fixture and
  `Main.protos` use the relocated imports. The final PR head above has
  successful [CI 48601608900](https://github.com/guillermomolina/protos/actions/runs/48601608900):
  all 20 jobs succeeded, including [protos-pr-exhaustive](https://github.com/guillermomolina/protos/actions/runs/48601608900/job/149368561220),
  compilerability, four Java parallel partitions and serial, all eight
  Protos execution shards, planning, foreign providers and Native Image.
  The aggregate job ran the required pull-request evidence verification.
- The separate post-merge push CI [48607078150](https://github.com/guillermomolina/protos/actions/runs/48607078150)
  was reported cancelled at the time of this record; it is not claimed green.
  Closure evidence is the successful exact-candidate PR gate and confirmed
  integration into main, as required by the PR publication policy.

## Independent follow-up

Manual terminal use confirmed the functionality but the owner was dissatisfied
with the visual appearance (ASCII frames, weak progress bar and button
markers, repeated identity text and empty space). The owner explicitly chose
to integrate this functional slice and track reusable presentation improvements
separately. [D295 #1466](https://github.com/guillermomolina/protos/issues/1466) records that
independent design investigation; it is not a remaining I206 requirement,
a blocking dependency, or approval of new styling semantics. No editor or
WUI/GUI claim is made. D294's editor work remains independently owned.

DECISION_APPROVAL_PROVENANCE=PASS (pinned selection record)
DECISION_INVARIANT_CONSISTENCY=PASS (ratified review, no new decision here)
PRODUCT_NORMATIVE_PUBLICATION=PASS
PRODUCT_IMPLEMENTATION=PASS
FINAL_LOCAL_VALIDATION=PASS (maintainer-reported)
EXACT_CANDIDATE_PR_CI=PASS
MERGED_MAIN=PASS
DURABLE_RECORD_DECISION=REQUIRED

Documentation publication uses the explicitly authorized repository-content
connector. Exact readback and new-text whitespace checks accompany publication;
a local documentation checkout and local git diff --check are not claimed.
