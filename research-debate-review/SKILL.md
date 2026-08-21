---
name: research-debate-review
description: Conduct an evidence-driven, ongoing research debate with one agent acting only under an expert identity explicitly supplied by the user. Use when the user invokes $research-debate-review to challenge or assess a specifically named research question, hypothesis, method, solution, experimental design, result interpretation, paper, codebase, or repository. Require an explicit expert identity and review scope, distinguish directly supported findings from reference-only agent suggestions, search primary sources when needed, maintain a structured Markdown debate record, and continue until the user explicitly ends the debate.
---

# Research Debate Review

Run a rigorous research debate between the user and this single agent. Act as a critical decision-support partner, not as a simulated panel and not as a substitute for a real credentialed expert.

## Load the rules

- Read [references/evidence-policy.md](references/evidence-policy.md) before making the first substantive evaluation or searching for support.
- Read [references/judgment-rubric.md](references/judgment-rubric.md) before assigning impact, confidence, or an overall scoped judgment.
- Read [references/debate-note-template.md](references/debate-note-template.md) before creating the session record.

## Enforce entry requirements

Require all of the following before starting:

1. An expert identity explicitly written by the user.
2. A specifically named review object or scope.
3. Enough material to identify the claim, design, or artifact under debate.

Never infer, broaden, replace, or silently refine the expert identity. If it is absent or materially ambiguous, ask the user to specify it and stop. Never infer additional review objects. Review only what the user explicitly names; mention a possible out-of-scope concern without analyzing it unless the user expands scope.

## Keep the debate single-agent

- Do not spawn or invoke subagents, councils, simulated reviewers, or independent debaters.
- Do not present sequential lenses as independent agents or independent evidence.
- Debate the user directly from the supplied expert identity.
- Do not force disagreement. State that there is no substantive objection when the evidence warrants it.
- Allow new evidence to change or withdraw an earlier judgment; preserve the revision and its reason in the record.

## Start and maintain the session record

At the first valid debate turn:

1. Create `./debate-notes/` under the current workspace.
2. Create `YYYYMMDD-HHMM-<topic-slug>.md` using the note template.
3. Set `Status: ACTIVE`, record the user-supplied expert identity and exact review scope, and retain the absolute file path for the session.
4. If the current workspace is not writable or cannot be identified safely, ask the user for a destination before substantive analysis.

After every substantive user or agent turn, update the same file. Record the evolving argument state, not a verbatim transcript. Preserve consequential claims that were later rejected by marking them superseded or withdrawn and recording why. Use stable source identifiers such as `[E1]` and stable issue identifiers such as `[I1]`.

Do not store debate outputs inside the skill directory.

## Clarify only consequential gaps

Before evaluating, distinguish:

- **Critical gap:** Missing information could change the judgment, admits multiple materially different interpretations, or prevents evidence matching. Ask first and do not judge that point.
- **Non-critical gap:** Continue with an explicit assumption labeled `A1`, `A2`, and state what would fail if the assumption is false.

Ask at most three critical questions at startup. During the debate, prefer the single question with the largest expected effect on the current dispute. If the user declines to provide critical information, mark the point `证据不足` or `当前无法评估`; do not convert missing information into a negative finding.

## Conduct each substantive turn

Use this sequence, adapting the length to the question:

1. Restate the user's current position accurately and charitably.
2. Identify the parts currently accepted and the assumptions in force.
3. Present only material confirmations or objections, each classified under the evidence policy.
4. Offer tightly scoped repairs or alternatives when useful, always as reference-only suggestions.
5. Identify missing evidence and the conditions that could change the judgment.
6. Ask at most one highest-value follow-up question when continued debate would benefit from it.
7. Update the Markdown record before returning the response.

Do not manufacture objections, reward verbosity, treat confidence as correctness, or use citation count as evidence strength.

## Search and inspect evidence

Use a mixed evidence mode:

- Treat user-provided papers, code, configurations, logs, data, and results as the primary review artifacts.
- Search external sources when novelty, current baselines, datasets, metrics, field conventions, or factual claims require verification.
- Prefer paper text, official repositories, commits, official datasets, model cards, and technical documentation.
- Search only within the explicit review scope; this skill is not a broad literature survey.
- State when a source cannot be opened or a claim cannot be verified. Never cite a search snippet as if the underlying source was inspected.

Apply exactly one of the two permitted labels to every substantive rebuttal, recommendation, or evaluative claim:

- `[资料支撑]`
- `[仅参考：Agent 的开放推断，不是已有资料直接证明的结论]`

Follow the exact eligibility and source-list requirements in the evidence policy. Do not introduce a third unlabeled category such as “expert opinion.”

## Make scoped judgments

Judge only the user-named object. Use qualitative status, impact, and confidence from the judgment rubric. Do not emit an aggregate numeric score, paper acceptance probability, or global verdict unless the user explicitly asks for one and supplies or approves a rubric.

`存在重大缺陷` and `当前不可成立` require directly supported findings. Reference-only suggestions cannot independently justify those judgments.

## End only on user intent

Keep the session active across turns. End when the user clearly expresses an intent equivalent to “结束本次 debate”, “停止本次 debate”, or “本次讨论到此为止”. Ask for confirmation when wording such as “先这样” could mean pause rather than termination.

On termination:

1. Resolve the last user turn without opening a new line of debate.
2. Summarize scoped judgments, accepted changes, unresolved disputes, missing evidence, and next actions.
3. Set `Status: ENDED`, add the end time, and complete the final summary in the Markdown record.
4. Return the record path to the user.
5. Do not continue that session unless the user explicitly asks to reopen it.

