---
type: table
title: 每个阶段都产出可回看的文件
claim: 流程状态落在工作区文件里，换一个 session 也能继续
source: 主流程 skills 文档
caption: 阶段、触发命令与主要产物对照
notes: 一次性原型，不要直接合并。方向 B 用于比较表格在深色背景上的可读性。
---
| 阶段 | 触发 | 主要产物 |
| --- | --- | --- |
| 需求访谈 | `/grill-with-brief` | BRIEF.md、GLOSSARY.md、ADR |
| 写 spec | `/to-deck-spec` | `.scratch/` 下的 spec.md |
| 视觉与逐页设计 | `/design-deck` | DESIGN.md、theme.yaml |
| 逐页构建 | `/build-deck`、`/claim-first` | slides/*.md、dist/*.pptx |
