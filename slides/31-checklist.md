---
type: table
title: 完成练习后逐项打勾
claim: 能独立复现这份检查表，才算真正完成从 0 到 1
caption: 六项检查从上到下覆盖命令、初始化、检查、构建、预览与内容
source: HANDOUT.md 45 分钟练习
notes: 这张检查表就是完成标准，每一项都应该能由你自己重跑一遍。先确认 deckkit 在当前 shell 可用，init 一个空目录能看到 slides 与 theme.yaml；再跑 check，必须退出码为 0 且 0 error 0 warning；build 成功后打开 dist 下的 pptx；render 生成 PDF 与逐页 PNG，并逐张目检；最后确认内容页有 claim、每页有 notes，claim 有证据或素材支撑。任何一项失败，先退回对应步骤排查：check 失败就按错误码改当前页，不要跳到后面步骤硬推。能不看答案独立复现整张表，才算真正完成从 0 到 1。
---
| 检查项 | 通过标准 |
| :--- | :--- |
| 命令可用 | deckkit --help 有输出，deckkit --version 返回版本号 |
| 工作区可初始化 | deckkit init 后出现 slides/、theme.yaml 与 deck.yaml |
| 检查通过 | deckkit check 退出码 0，输出 0 error 与 0 warning |
| 构建成功 | deckkit build 生成 dist/<name>.pptx 且能打开 |
| 预览成功 | deckkit render 生成 dist 下 PDF 与逐页 PNG |
| 内容达标 | 内容页有 claim，每页有 notes，claim 有证据或素材支撑 |
