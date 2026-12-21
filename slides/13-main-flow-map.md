---
type: process
title: 主流程每推进一步都留下可回看的文件
claim: 主流程把对话收束成需求、spec、设计、tickets 和交付证据
direction: horizontal
notes: 五步横向流程按产出顺序排列，箭头顺序就是文件被写出的顺序。第 1 步用 /grill-with-brief 访谈需求，只问用户决策，事实由 agent 自己查，并就地更新 BRIEF.md、GLOSSARY.md 与 ADR；第 2 步 /to-deck-spec 综合对话与 BRIEF 写出 .scratch/<slug>/spec.md 的 Slide Plan；第 3 步 /design-deck 先渲染方向原型再固化 DESIGN.md、theme.yaml 与逐页五列设计；第 4 步 /to-slide-tickets 按 spec 拆出带 blocked-by 的 ticket，再由 /build-deck 逐页构建 slides 与 dist 产物；第 5 步 /deck-review 用双轴并行审查，/deck-package 整理交付摘要与证据。跨 session 时不要一口气重跑全流程，按 ticket 逐个 build，每个 ticket 从新的 session 读取工作区文件继续。
---
## 访谈需求
/grill-with-brief 写 BRIEF 与 ADR

## 写 spec
/to-deck-spec 生成 spec.md

## 选视觉方向
/design-deck 写 DESIGN.md

## 拆票与构建
/to-slide-tickets
/build-deck 构建

## 评审与打包
/deck-review 评审
/deck-package 打包
