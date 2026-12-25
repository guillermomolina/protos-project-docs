# D314-B — Cooperative cleanup on a host termination request

Owner-selected and ratified design, 2026-12-24. Durable non-normative decision record. The normative text and the implementation were published on 2026-12-25 in [main `04ef0198`](https://github.com/protoslang/protos/commit/04ef0198221769d330a93c76a25230141e2ca89e); see the [evidence record](../../evidence/I226/I226_D314_B_PUBLICATION_AND_VALIDATION_2026_12_25.md).

- Owning decision: [D314 #1675](https://github.com/protoslang/protos/issues/1675).
- Comparison and evidence: [decision packet](../../work/D314/D314_COOPERATIVE_TERMINATION_REQUEST_PACKET.md), candidate B.
- Product baseline of the decision: [`fb25b17c4`](https://github.com/protoslang/protos/commit/fb25b17c479b2c8c660796ad63ba4769735eef88).
- Normative owner: `spec/io/PROCESS_IO.md` §28.1.

## Approval

The candidates, the scores and the exact contract below were presented to the project owner in the active interaction of 2026-12-24. The owner was asked to approve D314-B as written, naming four points explicitly: status 143, the rule that the first request counts, the rule for ignored signals, and the changes to D297 and D312-B. The owner answered "Apruebo D314-B". This is agent-recorded approval provenance, not an owner-authored comment.

## Selected contract

1. **Sources.** `--cooperative-interrupt` accepts SIGINT and SIGTERM. Its modes, position, platform and default-off state do not change.
2. **Effect.** Both request the same cooperative cancellation of the RootTask.
3. **Several requests.** The first accepted one counts. Later ones, of the same or the other kind, do not change the status, do not escalate and do not cut cleanup short.
4. **Status.** 130 when the first request was SIGINT and 143 when it was SIGTERM. 143 takes the same place as 130 in D312-B: 70, 1, **130 or 143**, the selected status, then 0. It does not prove that a signal ended the operating-system process.
5. **Extent.** As in D297. Before it begins, the normal behavior of the host applies. After the final result, both signals are ignored until the previous handlers are restored.
6. **No deadline.** The supervisor sets the limit. SIGKILL allows no cleanup.
7. **Signal inherited as ignored.** It stays ignored, and this is not an error. If the host refuses the registration, the program fails before it starts and no handler is left partly installed.
8. **Children.** The request is not forwarded to them. The program can end them in `ensure`; the rest follow the existing custody when the Process ends.
9. **Exclusions.** Services, REPL, `debug`, bundled Tools and embedding stay outside.

**Accepted cost:** SIGTERM is no longer a way out for a program that uses the option and does not reach a suspension. Such a program needs SIGKILL.

## GITHUB021 invariant and delta audit

| Earlier decision or rule | Result |
|---|---|
| D297-C1-R1 rule 9: SIGINT is the only initial source | **Changed with explicit approval.** SIGTERM is added to the same option. |
| D297-C1-R1 rule 7: 130 for accepted interruption | **Extended with explicit approval.** 143 when the first request was SIGTERM. |
| D297-C1-R1 rule 9: a policy that cannot be established fails visibly | **Narrowed with explicit approval.** A signal inherited as ignored stays ignored without an error. |
| D297-C1-R1 rule 6: repetition is idempotent, with no escalation or timeout | Preserved, and applied across both signals. |
| D297-C1-R1 rules 1, 2 and 5: option form, default off, exclusions and extent | Preserved. |
| D297-C1-R1 rules 3 and 4: no guest code in the handler, no preemption, no public signal object | Preserved. |
| D312-B rule 7: precedence of the final status | **Extended with explicit approval.** "130" becomes "130 or 143", in the same position. |
| PROCESS_IO §28: Process termination runs no guest cleanup | Preserved. Cleanup runs in the RootTask, before termination. |
| FUTURES_AND_TASKS §§23 and 24: cancellation and structured cleanup | Preserved. |
| D313-C: custody of children and owned groups | Preserved. It was ratified while D314 was under investigation, and rule 8 defers to it. |
| D307-C: closed set of default grants | Unchanged. No new grant. |

## Publication

[I226 #1702](https://github.com/protoslang/protos/issues/1702) published the normative text, launcher, tests and documentation. [I223 #1695](https://github.com/protoslang/protos/issues/1695) published the precedence of 143 over a status selected through D312-B ([evidence](../../evidence/I223/I223_D312_B_PUBLICATION_AND_VALIDATION_2026_12_25.md)).

## Deferred

- SIGHUP, macOS and Windows.
- Orderly stop of a program started with `--service`. It no longer has a RootTask to cancel, so it needs its own decision.
- A general host-signal API, cleanup deadlines and escalation.
