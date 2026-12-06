# PERF063 — Markdown parsing and GFM autolink optimization

Publication evidence, 2026-12-06. Non-normative; live coordination remains in the product repository.

## Published implementation

- Issue: [PERF063 #1318](https://github.com/guillermomolina/protos/issues/1318).
- Product PR: [#1325](https://github.com/guillermomolina/protos/pull/1325), merged 2026-12-06 07:06:08 UTC.
- PROTOS_REVISION: [233a9148a9f4535f2f353342dbb7d3dcc4585df3](https://github.com/guillermomolina/protos/commit/233a9148a9f4535f2f353342dbb7d3dcc4585df3).
- Validated PR head: 4e3ad2d2c97a71c34705f0bc0a6c8bf42967f0ae.
- [Published changelog fragment](https://github.com/guillermomolina/protos/blob/233a9148a9f4535f2f353342dbb7d3dcc4585df3/changelog/pending/PERF063-markdown.md).

The merged delta comprises 27 files, including Markdown internals, nine conformance files, benchmark workloads and documentation, and the changelog fragment. No production Java, public API or normative specification changes. The implementation remains Protos-first.

- Admit plausible GFM autolink groups conservatively before projection; preserve original tokens on no-match and allocate replacements only after the first match. Classify candidates once and share domain-run analysis.
- Coalesce contiguous source descriptors and ordinary text tokens; exploit sequential range locality and direct scalar/line access.
- Defer code-span, link and HTML scan state; reduce redundant work in block dispatch, table recognition, reference lookup, entities, delimiters and optional source extents.
- Extend adversarial, GFM, block, inline, reference, Unicode, isolation, position and resource-limit coverage. Add representative benchmark workloads.

## Correctness and integration evidence

| Check | Result | Provenance |
| --- | --- | --- |
| Markdown conformance | 3076/3076 passed | Maintainer's PR description |
| Local check-all Protos tests | 1614/1614 passed | Maintainer's PR description |
| Added regression cases | 88 | Maintainer's PR description |
| Exact rebased PR head CI | PASS | [CI #2599](https://github.com/guillermomolina/protos/actions/runs/47619576720) |
| Required protos-pr-exhaustive job | PASS | Same CI run; job conclusion inspected |
| Native-image and compilerability jobs | PASS | Same CI run; job conclusions inspected |
| Integration into main | PASS | PR #1325 merge metadata |

The post-merge CI #2600 was queued at the time of evidence collection; no completed result is claimed for it. No tests or benchmarks were rerun for this record.

## Historical consumer observation

Source: [maintainer's PERF063 local-candidate evidence](https://github.com/guillermomolina/protos/issues/1318#issuecomment-7450462540). The measurement is not a benchmark of the final published merge revision.

The maintainer overlaid a local Markdown-only candidate (HEAD 9f8adc779bacb54c474d53595b427020ec7b77dd, archive SHA-256 94c471c5fa2447434a0be7425768a52cd4fb237f3422b90482b0fea98cb6d4be) on diagnostic Native runtime 379c6fa63685c39a5954cfbd577bfda3b4df8e75, with website fixture revision 907e5b8329cc0fa3048b02acb49ad3e73935b4c2. The same 598-document catalog and 113032-byte editorial changelog were used.

| Phase | Original (ms) | Prior PERF062 overlay (ms) | PERF063 local candidate (ms) |
| --- | ---: | ---: | ---: |
| Front matter | 438 | 521 | 448 |
| Markdown parse | 36292 | 32498 | 12575 |
| Markdown projection | 2145 | 2829 | 2295 |
| Page model | 355 | 405 | 379 |
| HTML render | 3641 | 4029 | 4345 |
| SHA-256 | 251 | 218 | 90 |
| Sum of phases | 43122 | 40500 | 20132 |

Markdown parse elapsed time decreased 65.4% versus the original observation (2.89x speedup), and 61.3% versus the prior overlay (2.58x). All three produced 148355 HTML bytes with SHA-256 e67650533b34b69ea48fd5a9cd6da264676575c9429709682b137c223d13dcbd. The maintainer reported ASSETS=PASS, CATALOG=PASS and RENDER_PROFILE=PASS.

These are single observations on a shared host, not controlled statistical measurements. The candidate archive is not the final published revision. The HTML digest establishes equivalence for this fixture only; it is not proof of full AST or corpus equivalence. The published PR supplies separate correctness evidence. No production website deployment or final-revision speedup is claimed.

## Disposition

PERF063 is independently complete as integrated Markdown optimization work. Preserve the earlier PERF062 Markdown evidence and keep the broader [PERF062 investigation #1313](https://github.com/guillermomolina/protos/issues/1313) independent. No semantic decision, additional runtime infrastructure or repeat benchmark is implied.
