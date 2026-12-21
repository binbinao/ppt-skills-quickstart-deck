---
type: cards
title: ppt-skills 把演示写作拆成三层
claim: skills 负责决策，deckkit 负责确定性检查与渲染，工作区负责保存状态
columns: 3
notes: 三层各管一件事。Skills 是决策层：32 个 skills 里 18 个 user-invoked 由你点名作为阶段入口，14 个 model-invoked 由模型在构建与评审时自动调用；例如 /grill-with-brief 访谈后写出 BRIEF.md、GLOSSARY.md 与 ADR，/design-deck 产出 DESIGN.md 并填写逐页五列。deckkit 是工具层：init 生成工作区模板，check 做确定性检查，build 生成 PPTX，render 生成 PDF 与逐页 PNG，它不判断内容好坏。Workspace 是状态层：BRIEF、spec、slides 与 theme.yaml 保存人写的决策，dist/ 保存机器产物，换一个 session 也能接着做。
---
## Skills 决策层
- 32 个 skills 只做流程与判断：18 个阶段入口由人点名，14 个在构建与评审时自动接力
- 访谈产出 BRIEF 与 spec，设计产出 DESIGN.md 与逐页五列，构建按 claim-first 循环推进

## deckkit 工具层
- init 生成工作区模板，check 检查缺 claim、溢出、占位符与低对比度并给出错误码
- build 在检查通过后生成 dist/ppt-skills-quickstart.pptx，render 再输出 PDF 与逐页 PNG

## Workspace 状态层
- 人写的状态：BRIEF.md、GLOSSARY.md、DESIGN.md、theme.yaml、slides/*.md 与 .scratch/ 下的 spec、tickets
- 机器产物：dist/ 下的 pptx、pdf 与 png；换一个 session 或并行 agent 都能从文件接着做
