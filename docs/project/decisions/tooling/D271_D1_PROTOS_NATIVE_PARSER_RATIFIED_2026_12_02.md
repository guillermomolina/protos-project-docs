# D271-D1 — Ratified reusable Protos-native language parser

Date: 2026-12-02. Non-normative project decision record.

## Decision and authority

The selected contract is exactly D271-D1 as specified in the [revision-bound candidate and owner approval record](https://github.com/guillermomolina/protos-project-docs/blob/af562d1dcccf007481e81b6fd0d944cbf8e3a4eb/docs/project/evidence/D271/D271_D1_EXACT_CANDIDATE_AND_OWNER_APPROVAL_2026_12_02.md). That record is incorporated by reference, including its complete schema, error and budget contract, alternatives, comparison and invariant review; no substantive change to the selected candidate is made here.

Approval provenance: the project owner expressly accepted D271-D1 on 2026-12-02 ("acetpto la proposición D271-D1."). Subsequently the owner confirmed the I189 push, clean diff check, and all local tests passing. After the publication and acceptance evidence was recorded and the remaining governance caveats were explicitly reported, the owner directly instructed closure of the completed issues ("cierra los issues de una vez ... ya esta todo hecho"). This is the owner's explicit completion/closure determination for D271 and I189, not a generic permission to investigate or inferred approval of another design.

## Settled scope

Use the existing protos-source package, with an ordinary Protos Parser module and one strict invocation of the existing lossless Lexer. Return the written Surface AST, with fresh ordinary records, Unicode scalar spans, optional original-source and lexer-piece retention (default false), structured syntax and resource-limit errors, and inclusive record/depth budgets. Preserve all written syntax distinctions specified in the exact approved candidate. Do not execute analyzed source. No normative language change, production Java addition, new privileged mechanism, recovery framework, canonicalization, compiler replacement, or production frontend cutover is approved by this decision. The Java production frontend remains authoritative in this increment.

## Published implementation and acceptance

PROTOS_REVISION=90daaf45391ab6104561d5f2dc4c57b212fec688 (0.4.264-SNAPSHOT), [product commit](https://github.com/guillermomolina/protos/commit/90daaf45391ab6104561d5f2dc4c57b212fec688).

The [I189 publication and acceptance evidence](https://github.com/guillermomolina/protos-project-docs/blob/6efd37055a7b7c7afd88f1b8e236dc256b7240d7/docs/project/evidence/I189/2026-12-02-publication-and-parser-acceptance.md) records the focused contracts, bounded and exhaustive differential (1,301 inputs, 34/34 required own-source inputs accepted), installed JVM/Native structural parity, check-all, final owner-reported local functional PASS, and performance baseline. The exhaustive test remains opt-in. No additional execution or measurement is claimed.

The prior candidate record accurately disclosed that complete coverage of the secondary normative-document audit had not been independently certified; the implementation evidence also identifies unsupplied cold-start, allocation/retention and guest Tier-2 measurements. Those historical evidence boundaries remain true. Ratification and closure now proceed on the exact candidate approval and the owner's express completion determination, not on a fabricated audit or measurement PASS. The invariant/delta review in the prior record remains PASS for the unchanged candidate. No retrospective claim is made that the formal ratification preceded implementation.

## Coordination

[D271 #1238](https://github.com/guillermomolina/protos/issues/1238) and [I189 #1236](https://github.com/guillermomolina/protos/issues/1236) are the decision and implementation being concluded. [PLAT083 #1241](https://github.com/guillermomolina/protos/issues/1241) remains separate bootstrap/production frontend research; [INC005 #1031](https://github.com/guillermomolina/protos/issues/1031) remains the broader incubation. No decision or closure is inferred for either. This record supersedes the pending-ratification status in the historical D271 candidate and I189 acceptance evidence, without changing their historical contents.

Direct documentation publication is within the owner's authorization for this task. Whitespace checked on the exact submitted text; a separate local Git diff check is not claimed because the connector does not expose a checkout. Project projection and native dependency verification remain connector limitations.
