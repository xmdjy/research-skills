# Research Skills

面向 Codex 的可复用科研工作流集合。目前包含 `research-area-survey`：输入一个研究方向，即可自动执行文献检索、证据核验、研究版图整理与机会分析。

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

## 安装

克隆仓库：

```bash
git clone git@github.com:xmdjy/research-skills.git ~/cs/research-skills
```

然后将 `research-area-survey` 目录放入你的 Codex Skills 搜索路径，或从包含该 Skill 的工作区中调用。

## 目录结构

```text
research-skills/
├── README.md
├── .gitignore
└── research-area-survey/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── references/
    │   ├── report-template.md
    │   └── search-and-evidence.md
    └── test/                  # 本地测试输出，不纳入版本控制
```

## 调研原则

- 优先使用论文原文、会议页面、作者项目页和官方数据集等一手来源。
- 将“论文声称”“实验支持”和“调研者推断”明确分开。
- 横向比较前先核对数据切分、指标定义、模型规模和工具预算，避免不可比结果的直接排名。
- 对负结果和薄弱证据保留原始语境，不把缺失报告误写为失败结论。
