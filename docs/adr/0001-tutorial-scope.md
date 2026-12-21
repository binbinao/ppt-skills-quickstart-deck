# ADR 0001：用独立工作区承载 35 分钟从 0 到 1 的自学教程

## 状态

已接受。

## 决定

在 `/Users/jiduobin/Documents/Github/ppt-skills-quickstart-deck` 新建独立 deck 工作区与 git 仓库，制作 30 页、总时长 35 分钟的自学教程，并配 `HANDOUT.md`。

## 原因

- 已有 `/Users/jiduobin/Documents/Github/ppt-skills-teaching-deck` 是 15 分钟概念 deck，受众与目标不同，覆盖会破坏两条叙事。
- 独立工作区符合 `deckkit init` 的真实使用方式，可以直接用 `HANDOUT.md` 复现这套目录。
- 教程中的命令与错误码需要在工作区里实际运行并保留证据。

## 后果

- 内容事实需要从 `/Users/jiduobin/Documents/Github/ppt-skills` 回查，实测证据保留在 `.scratch/onboarding/evidence/`。
- 与 skills 仓库分离，渲染器修改不混入教程交付。
