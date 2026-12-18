# AUD026 — Agent instruction audit and publication

[Issue #1556](https://github.com/guillermomolina/protos/issues/1556) and
[PR #1557](https://github.com/guillermomolina/protos/pull/1557) cover the
governance changes integrated on 2026-12-18 in
[Protos 0.4.303](https://github.com/guillermomolina/protos/commit/ec0254486fd0e532151c0fff67ef6da273a9ae09).

Protos revision `ec0254486fd0e532151c0fff67ef6da273a9ae09` routes tasks
from the root guide and loads detailed policies by phase. Fourteen shared
skills provide optional entry points. Production Java precedent lives in
`src/AGENTS.md`. The merge changed no normative specification or runtime code.

## Instruction footprint

The comparison uses Git blob sizes at the PR base
`d62f0227aea35da02f9977baab22d87f98d4b100` and the merged revision.
For a Java task, count each complete file once before validation and publication.

| File | Base bytes | Merged bytes |
| --- | ---: | ---: |
| `AGENTS.md` | 24,467 | 2,996 |
| `AGENTS.work/IMPLEMENTATION.md` | 34,585 | 5,652 |
| `src/AGENTS.md` | 13,325 | 8,497 |
| `AGENTS.work/SPEC_MAP.md` | — | 5,531 |
| `.agents/skills/protos-implementation/SKILL.md` | — | 172 |
| `.agents/skills/protos-truffle-precedent/SKILL.md` | — | 198 |
| **Total** | **72,377** | **23,046** |

This scenario saves 68.2% in bytes. Actual token use depends on the client,
tokenizer, skill catalog and additional files loaded. Automatic skill discovery
across clients was outside the measured scope.

## Validation

- The maintainer reported passing YAML checks for all 14 skill names and
  description types and a successful `make check-all`.
- [CI run 50340554788](https://github.com/guillermomolina/protos/actions/runs/50340554788)
  concluded successfully for `88ce9283e7f8502ac6b3192b798e6b7597534920`.
  The cause of the earlier reported failure was not established.
- [Finalized CI run 50351527830](https://github.com/guillermomolina/protos/actions/runs/50351527830)
  passed for `96027056119baa61c851d93f633b782eec714091`.
- `git diff --check` passed between the base and merged revisions.
