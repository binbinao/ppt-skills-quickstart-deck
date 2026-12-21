---
type: table
title: 每个阶段都产出可回看的文件
claim: 流程状态落在工作区文件里，换一个 session 也能继续
source: 主流程 skills 文档
caption: 阶段、触发命令与主要产物对照
notes: 这张表按时间顺序列出六个阶段，每一行的产物都是下一行触发命令的输入。需求访谈由 /grill-with-brief 触发，产出 BRIEF.md、GLOSSARY.md 与 docs/adr/；写 spec 由 /to-deck-spec 触发，把对话与 BRIEF 综合成 .scratch/<slug>/spec.md 的 Slide Plan；视觉与逐页设计由 /design-deck 触发，固化 DESIGN.md、theme.yaml 与五列设计字段；拆票由 /to-slide-tickets 触发，在 .scratch/<slug>/issues/ 下为每页生成 ticket；逐页构建由 /build-deck 触发，按 ticket 写出 slides/*.md 并生成 dist 下的 pptx、PDF 与 PNG；评审与交付由 /deck-review 和 /deck-package 触发，产出双轴评审报告与交付包摘要。换一个 session 时，agent 只要读这些文件就能恢复上下文，不需要重述之前的对话。
---
| 阶段 | 触发 | 主要产物 |
| --- | --- | --- |
| 需求访谈 | /grill-with-brief | BRIEF.md、GLOSSARY.md、ADR |
| 写 spec | /to-deck-spec | .scratch/<slug>/spec.md、Slide Plan |
| 视觉与逐页设计 | /design-deck | DESIGN.md、theme.yaml、逐页五列 |
| 拆票 | /to-slide-tickets | .scratch/<slug>/issues/NN.md |
| 逐页构建 | /build-deck | slides/*.md、dist/*.pptx 与 PNG |
| 评审与交付 | /deck-review、/deck-package | 双轴评审报告、交付包摘要 |
