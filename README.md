# Research Skills

面向 Codex 的可复用科研工作流集合。目前包含：

- `research-area-survey`：自动执行方向调研、证据核验、研究版图整理与机会分析。
- `research-debate-review`：由单 Agent 以用户指定的专家身份，对明确指定的科研对象进行持续、证据驱动的 Debate。

## Research Area Survey

### 快速调用

```text
Use $research-area-survey 帮我调研 GUI agents 推理方向
```

只需替换研究方向，无需手动指定检索式、论文类别或报告结构。

### 默认覆盖

- 近三年的代表性工作，并向前追溯奠基论文与经典 baseline
- 强 baseline、最新趋势，以及失败结果、反例和负样本论文
- 每项工作的子问题、技术路线、核心假设、数据集、指标、baseline 与关键案例
- Problem Map：研究问题、子问题和关键瓶颈
- Method Map：方法家族、核心机制和依赖假设
- Evaluation Map：任务、数据集、指标、对照方法和证据强度
- 论文对比矩阵、证据审计、研究空白与可复现的下一步建议

默认目标为 20–50 篇核心论文；若主题较窄或证据不足，会明确标注覆盖边界，而不会用弱相关论文凑数。

### 更多示例

```text
Use $research-area-survey 帮我调研 神经符号方法方向
```

```text
Use $research-area-survey 帮我调研 多模态大模型幻觉检测方向
```

也可以在调用时补充约束，例如目标会议、应用场景、时间范围、输出语言或引用格式。

## Research Debate Review

### 快速调用

```text
Use $research-debate-review 以 GUI Agent 推理与评测专家身份，针对下面的实验设计与我进行 debate：...
```

专家身份和审查对象必须由用户明确指定。Debate 使用单 Agent，不调用评审团或子 Agent；只审查用户指定的对象，并持续维护当前工作区下的 `debate-notes/` Markdown 记录，直到用户表达“结束本次 debate”等明确终止意图。

所有实质性判断严格分成两类：

- `[资料支撑]`：由已检查的论文、代码仓库、配置、数据、日志或用户材料直接支持，并注明来源与证据边界。
- `[仅参考：Agent 的开放推断，不是已有资料直接证明的结论]`：Agent 的推断、修复或替代建议，需列出借鉴资料、推断前提和可能失效条件。

默认采用定性判断、影响等级和置信度，不输出伪精确的综合分数或论文接收概率。

## 安装

克隆仓库：

```bash
git clone git@github.com:xmdjy/research-skills.git ~/cs/research-skills
```

然后将所需 Skill 目录放入你的 Codex Skills 搜索路径，或从包含这些 Skill 的工作区中调用。

## 目录结构

```text
research-skills/
├── README.md
├── .gitignore
├── research-area-survey/
│   ├── SKILL.md
│   ├── agents/
│   │   └── openai.yaml
│   ├── references/
│   │   ├── report-template.md
│   │   └── search-and-evidence.md
│   └── test/                  # 本地测试输出，不纳入版本控制
└── research-debate-review/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── debate-note-template.md
        ├── evidence-policy.md
        └── judgment-rubric.md
```

## 共同原则

- 优先使用论文原文、会议页面、作者项目页和官方数据集等一手来源。
- 将“论文声称”“实验支持”和“调研者推断”明确分开。
- 横向比较前先核对数据切分、指标定义、模型规模和工具预算，避免不可比结果的直接排名。
- 对负结果和薄弱证据保留原始语境，不把缺失报告误写为失败结论。
