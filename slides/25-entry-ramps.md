---
type: cards
title: 遇到新情况先选入口，不要硬套主流程
claim: 反馈、坏 deck 和大 effort 走各自入口匝道，产出再并回主流程
columns: 3
notes: >-
  标准主流程只适合从清晰想法出发的新 deck。收到外部请求、反馈或坏掉的旧 deck，先用 /deck-triage 分诊；需要排查导出损坏、字体替换或版式溢出时，用 /diagnosing-decks 先拿到 failing loop 再修根因。一个 session 装不下的模糊 effort，用 /deck-wayfinder 在 .scratch/<effort>/map.md 上规划 decision tickets，只产出 decisions，不直接写 slide。要整理模板或 deck 系统，用 /improve-deck-system 找 deepening 候选项。三条入口最后都要并回主流程：triage 的 tickets 交给 /build-deck 或 /build-deck-spec，wayfinder 的 decisions 交给 /to-deck-spec，系统改进选中的候选项带入 /grill-with-brief 或 /design-deck，不要另起一套流程。
---
## 新请求与坏旧 deck
- 入口 /deck-triage：收到的请求、反馈或旧 deck，分诊后产出 agent-ready tickets，直接交给 /build-deck 领取
- 入口 /diagnosing-decks：导出损坏、字体替换或叙事回归，先复现 failing loop，再定位根因并留下回归检查

## 大 effort
- 入口 /deck-wayfinder：一个 session 装不下的模糊 effort，先建 shared map 与 decision tickets，每个 ticket 只解决一个 decision
- 只产出 decisions 不写 slide；在 .scratch/<effort>/map.md 逐个解决后，交 /to-deck-spec 再进入构建

## 整理模板与系统
- 入口 /improve-deck-system：扫描模板、theme 与 checks，找重复版式与缺失 token 等 deepening 机会
- 按收益与风险排序，最多报 5 个候选项；选中项带入 /grill-with-brief 或 /design-deck
