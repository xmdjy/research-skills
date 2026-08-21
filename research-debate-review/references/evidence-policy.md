# Evidence and sourcing policy

## Two permitted classes

Every substantive rebuttal, recommendation, confirmation, or evaluative claim must use exactly one class.

### `[资料支撑]`

Use only when inspected material directly supports the exact claim. Eligible material includes user-provided artifacts, peer-reviewed paper text, official preprints, official repositories and commits, configurations, experiment logs, official datasets, model cards, and technical documentation.

For each finding include:

- The finding or rebuttal.
- The reasoning that connects the source to the finding.
- Stable source identifiers and precise locations: section, page, table, figure, equation, file, line, configuration key, commit, or result row when available.
- The evidence boundary: what the material supports and what it does not establish.
- Confidence: `高`, `中`, or `低`, with a short reason.

A nearby citation is not enough. If the source requires a new assumption, analogy, extrapolation, or preference to reach the conclusion, classify the conclusion as `[仅参考]` instead.

Direct contradictions or reproducible deductions from user material may use `[资料支撑]`. Cite the relevant user-artifact sections as sources.

Do not:

- Treat author claims as independent verification.
- Turn correlation into causation.
- Infer failure from an unreported result.
- Cite an abstract or search snippet for a detail only present in the full paper.
- Hide credible conflicting evidence. Record both sides.

### `[仅参考：Agent 的开放推断，不是已有资料直接证明的结论]`

Use for every inference, design preference, alternative route, repair proposal, expected failure mode, research taste, or analogy not directly established by inspected evidence.

For each item include:

- The suggestion or inference.
- A concise reasoning chain.
- `借鉴资料` as a list of stable source identifiers and the specific idea borrowed from each.
- The relation to those sources, explicitly stating that they do not prove this conclusion.
- Assumptions under which the suggestion is useful.
- Conditions under which it may fail.
- Confidence with a short reason.

If no source inspired the inference, write:

```text
借鉴资料：
- 无。这是基于当前输入进行的纯逻辑推演。
```

Never fabricate a source merely to populate this list.

## Source priority

Prefer sources in this order:

1. User-provided original proposal, code, data, and experiment outputs.
2. Peer-reviewed paper or official paper version.
3. Author-maintained repository, commit, configuration, or issue containing primary evidence.
4. Official dataset, benchmark, model card, or technical documentation.
5. Systematic review or high-quality survey.
6. Blog, news article, forum, or community discussion.

Use levels 5–6 mainly for discovery or `[仅参考]`. Trace decisive facts to primary sources whenever possible.

## Source ledger

Assign sources in first-use order:

```text
[E1] Title — authors/organization — year — direct URL or local artifact path
     Inspected location: Section 4.2, Table 3
     Used for: compute-budget comparison
```

Reuse the same identifier throughout the debate. Distinguish inaccessible, partially inspected, and fully inspected sources. Put links next to the claims they support in chat and in the note.

## Pre-response audit

Before each substantive response verify:

- Every evaluation, rebuttal, and recommendation has exactly one permitted label.
- Every `[资料支撑]` source directly supports the wording used.
- Every `[仅参考]` item contains its borrowed-source list or an explicit no-source statement.
- Conflicting evidence and uncertainty are visible.
- No unsupported “as an expert” assertion remains.

