# BRIEF

## 一句话

帮助第一次接触 ppt-skills 的开发者在 37 分钟内，从空目录走到第一份可检查、可渲染、可交付的 PPT，并知道每一步留下什么文件。

## 受众

- 能自己装软件、用命令行和 Git，但没用过 deckkit 或 agent skills。
- 可能使用 Claude Code、omp 或 skills.sh，不假设已经配置某个宿主。
- 带着一个真实的小分享任务来学，而不是先学完所有概念。

## 场合与形式

- 自学教程，37 分钟通读，配套 45 分钟动手练习。
- 交付 32 页 slide、PPTX、PDF、PNG 预览与 `HANDOUT.md`。

## 必须覆盖

1. ppt-skills 的分层：skills、deckkit 与工作区文件各自负责什么。
2. deckkit 的安装方式、agent 宿主的 skills 接入方式与前置依赖。
3. `deckkit init` 创建的工作区结构，以及 `check`、`build`、`render` 三个命令。
4. 完整主流程：`/grill-with-brief`、`/to-deck-spec`、`/design-deck`、`/to-slide-tickets`、`/build-deck`、`/claim-first`、`/deck-review`、`/deck-package`。
5. 常见错误码、入口匝道与可裁剪的流程边界。
6. 45 分钟动手练习与完成检查表。
7. 32 个 skills 的完整目录与 `/ask-deck` 路由，含 `productivity` 与 `misc` 桶的按需定位。

## 明确不覆盖

- `productivity` 与 `misc` 桶里全部工具的细节，只说明定位与入口。
- 视觉设计理论、PPTX 手动编辑、Windows 特定安装步骤。
- `/build-deck-spec` 多 agent 编排的完整操作，只在 tickets 与备注中点出。

## 成功标准

- 读者按 `HANDOUT.md` 能从空目录复现一份通过检查的 3 页小 deck。
- 读者能说出每个阶段留下什么文件，以及遇到失败时该看错误码还是换入口匝道。
- deck 本身 `deckkit check` 为 0 error 0 warning，总时长不超过 37 分钟，页数不超过 36，全部 PNG 目检通过。

## 约束

- 简体中文，命令、路径与配置值保持原样，不使用破折号。
- 复用 15 种 slide 类型，不新增渲染器功能。
- 主要命令在 macOS 实际执行；Linux 与 Windows 只给官方差异说明。
- 每页 claim 必须能被仓库文件、skill 文档或实测输出验证。

## 证据来源

- `/Users/jiduobin/Documents/Github/ppt-skills` 的 README、`skills/*/SKILL.md`、`deckkit/` 源码与 `tests/`。
- 实测输出 `.scratch/onboarding/evidence/`。
- 渲染拼图 `assets/showcase-preview.png` 与最终生成的 `assets/demo-preview.png`。
