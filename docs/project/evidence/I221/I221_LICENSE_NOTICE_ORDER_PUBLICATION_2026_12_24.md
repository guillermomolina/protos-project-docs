# I221 — Interpreter line before the license notice: publication

Historical, non-normative evidence for a preparatory change published under [I221 #1691](https://github.com/protoslang/protos/issues/1691). **It does not implement D309-B and does not close I221:** `#!` in Protos source is still a lexical error.

## Publication

- [PR #1697](https://github.com/protoslang/protos/pull/1697): merged 2026-12-24 17:14:05 UTC.
- Baseline: [`9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d`](https://github.com/protoslang/protos/commit/9c532f2ecd97888d7f7b6fa711f47482a7bdcc7d).
- Substantive commit and validated head: [`c1150ab118fea55ddf60b522553fd14cce2c3e20`](https://github.com/protoslang/protos/commit/c1150ab118fea55ddf60b522553fd14cce2c3e20).
- Finalized head: [`91c5b3b8f0590a04f128b14624333f321dffae81`](https://github.com/protoslang/protos/commit/91c5b3b8f0590a04f128b14624333f321dffae81).
- Integrated revision: [`46f1745a5bf6409ee9ab7dc97c332d313231037b`](https://github.com/protoslang/protos/commit/46f1745a5bf6409ee9ab7dc97c332d313231037b), 0.4.361-SNAPSHOT. Its tree, `4a14ab2c9112052af811282cab16b91dc70989cc`, is identical to the finalized head's tree.

## Problem and change

`AGENTS.work/REFERENCE.md` required the APL Part 5 notice before the shebang. A `#!` line takes effect only at the start of a file, so following the rule disabled it. In `scripts/native-test.sh` and `scripts/native-generate-init-args.sh` it was on line 16.

- The rule now keeps a `#!` line first, with the notice immediately after it.
- Both scripts have `#!` on line 1. The notice text is unchanged.

The problem was found during the D309 investigation, and the owner approved the rule and script changes on 2026-12-24. There is no normative specification or `LICENSE.TXT` change.

## Validation

- Local: `bash -n` on both scripts and `git diff --check` passed.
- [FULL CI 51628341008](https://github.com/protoslang/protos/actions/runs/51628341008), attempt 1, on the validated head: success, 33 of 33 jobs. The `native-image` job ran the init-args step, and the `native-regressions` job ran the native test script.
- [Exhaustive acceptance 51632140590](https://github.com/protoslang/protos/actions/runs/51632140590), attempt 1, on the finalized head: success.

## Limits

The Makefile and Maven run both scripts through an explicit `bash`, so CI does not exercise their `#!` lines. Direct execution of the scripts was not tested.
