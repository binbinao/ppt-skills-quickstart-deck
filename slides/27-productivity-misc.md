---
type: table
title: productivity 与 misc 10 个 skills 按需取用
claim: 10 个跨领域与工程防护 skills 不进入主流程，需要时按场景调用
caption: productivity 8 个与 misc 2 个 skills 的用途与调用时机
source: skills/productivity、skills/misc 的 SKILL.md
notes: 这一页补齐另外两个 bucket 的 10 个 skills。productivity 有 8 个：grill-me 做无状态持续访谈，grilling 是不带 wrapper 的访谈 primitive，两者适合打磨计划或做压力测试；handoff 在阶段边界写便携 Markdown 交给同事或换 harness，to-questionnaire 当阻塞信息在别人头脑里时写问卷，wait-what 在反馈没落地时请 agent 重新表述；teach 把当前目录当 stateful workspace 跨 session 学概念，wizard 生成交互式 bash wizard 引导人工步骤，writing-for-agents 编写 skills 与 AGENTS.md 等 agent 文档。misc 有 2 个：setup-deck-checks 把 deckkit check 接入 pre-commit 或 CI，git-guardrails-claude-code 在危险 git 命令前阻止 push、reset 或 clean。这些都不需要提前学，遇到对应问题再按名称调用。
---
| 用途分组 | Skills | 什么时候用 |
| --- | --- | --- |
| productivity · 计划访谈 | grill-me、grilling | 打磨计划或做持续追问 |
| productivity · 沟通协作 | handoff、to-questionnaire、wait-what | 交接上下文、收集阻塞信息、请求重述 |
| productivity · 学习与文档 | teach、wizard、writing-for-agents | 学习概念、引导人工步骤、编写 agent 文档 |
| misc · 质量与防护 | setup-deck-checks、git-guardrails-claude-code | 接入 pre-commit 或 CI 检查、阻止危险 git 命令 |
