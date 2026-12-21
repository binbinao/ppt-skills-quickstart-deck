---
type: process
title: 第一次使用按这条顺序走
claim: 先装工具并验证渲染，再进入主流程，问题更容易定位
direction: horizontal
notes: 这五步把工具链风险放在内容创作之前。先安装 deckkit 并确认命令可用，再按自己用的宿主接入 skills，然后用 deckkit init my-deck 生成模板工作区；第 4 步是进入主流程的门槛，先运行 deckkit check、deckkit build、deckkit render，确认 check 为 0 warning、生成 PPTX 与模板全部 7 页的 PNG，并用 pdffonts 确认中文字体已嵌入。如果先开始 /grill-with-brief 再发现 soffice、pdftoppm 或字体链路有问题，内容、版式与工具故障会混在一起，定位成本更高。验证通过后再用 /setup-deck-skills 核对环境并进入主流程，从 /grill-with-brief 开始；不知道下一步用哪个 skill 时直接调用 /ask-deck。
---
## 安装 deckkit
uv tool 可编辑安装

## 接入 skills
按宿主装 skills 包

## 初始化工作区
init 生成模板工作区

## 验证三命令
deckkit 三命令跑通

## 进入主流程
/grill-with-brief
不会选 /ask-deck
