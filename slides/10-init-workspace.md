---
type: process
title: 初始化把空目录变成可运行工作区
claim: 先让模板工作区完整跑通，再替换主题和内容，排错范围最小
direction: horizontal
notes: 这五步按时间顺序把空目录变成可运行工作区。先选一个空位置，第 2 步运行 deckkit init my-first-deck，把模板工作区复制过来：BRIEF.md、GLOSSARY.md、DESIGN.md、theme.yaml、deck.yaml、7 页示例 slides 与 .scratch。第 3、4 步只做浏览和小改：看示例 slide 的 frontmatter 四个字段，再改 theme.yaml 的配色字体与 deck.yaml 的名称、时长、页数上限。第 5 步依次跑 deckkit check、deckkit build、deckkit render，确认生成 PPTX、PDF 与 PNG。模板自带 7 页示例 slides，先用它验证环境；本次实测的 demo-run 另用 3 页 sample-deck 验证同一流程，check 输出 0 个 warning。模板跑通前不要替换内容，排错范围就限制在模板与依赖上。
---
## 选空位置
确认目录没有旧文件

## deckkit init
执行 deckkit init my-first-deck

## 浏览模板 slides
看 frontmatter 的四个字段

## 改主题与配置
改 theme.yaml 与 deck.yaml

## 三命令验证
依次跑 check、build、render
