# Scoped judgment rubric

Apply judgments only to the review object explicitly named by the user.

## Status

- `资料支持`: Direct evidence supports the scoped object's reasonableness.
- `有条件合理`: The object is reasonable under stated assumptions that still require verification.
- `证据不足`: Available material neither supports nor rejects the relevant claim.
- `存在重大缺陷`: A supported problem can materially change the conclusion but appears repairable.
- `当前不可成立`: A blocking contradiction or decisive supported problem prevents the current claim.
- `当前无法评估`: Decisive information is unavailable or the object is underspecified.

Do not treat absence of evidence as evidence of absence. Do not upgrade a conclusion merely because several weak sources agree.

## Impact

- `阻断性`: The target conclusion cannot currently be maintained without resolving the issue.
- `重大`: The issue may change the main result or its interpretation.
- `次要`: The issue affects rigor, clarity, or reproducibility without changing the core conclusion.
- `开放问题`: Worth investigating but not a demonstrated defect in the scoped object.

## Confidence

- `高`: Direct, specific, mutually consistent evidence with few consequential assumptions.
- `中`: Relevant evidence exists, but scope, transfer, missing controls, or one consequential assumption limits it.
- `低`: Sparse or indirect evidence, unresolved conflict, or high sensitivity to assumptions.

Always give the reason for confidence. Confidence measures support for the judgment, not rhetorical certainty.

## Constraints

- Require `[资料支撑]` findings for `存在重大缺陷` or `当前不可成立`.
- Do not let `[仅参考]` suggestions independently justify a negative status.
- Do not provide aggregate numeric scores or acceptance probabilities by default.
- If the user explicitly requests a number, state the rubric, dimensions, weights, missing-data rule, and error boundary first.
- Preserve `证据不足` and unresolved disagreement as valid outcomes.

## Compact format

```text
结论：有条件合理
影响等级：重大
置信度：中
证据类别：[资料支撑]

理由：...
证据边界：...
改变结论所需信息：...
```

