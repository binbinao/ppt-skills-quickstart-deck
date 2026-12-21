---
type: cards
title: 工作区把状态文件和生成物分开
claim: init 生成的每类文件只承担一种状态，换一个 session 也能接着做
columns: 3
notes: 三列按从左到右的阅读顺序分工。左列是必须由人写或确认的状态：BRIEF.md 记受众、目标与约束，GLOSSARY.md 统一术语，docs/adr 保存叙事与格式决策，.scratch/<slug>/spec.md 存逐页计划与 claim，这些文件决定为什么做、做成什么样。中列是内容与主题：slides/*.md 每页只写内容与 type，theme.yaml 管颜色字体与版式 token，deck.yaml 管名称、时长、页数上限与检查阈值，assets/ 放图片素材。右列是运行与产物：dist 下的 pptx、pdf 与 png 全部由 deckkit build 与 render 生成。日常只编辑 slides 与 theme 等源文件，不要手改 dist；产物可以随时重建，换一个 session 打开工作区，读 BRIEF.md、spec 与 tickets 就能接着做。
---
## 需求与设计
- BRIEF.md 记受众、目标与约束，GLOSSARY.md 统一术语，docs/adr 保存叙事与格式决策
- .scratch/<slug>/spec.md 存逐页计划与 claim，.scratch/<slug>/issues/ 存 ticket 与 blockers

## 内容与主题
- slides/*.md 每页只写内容与 type，不写坐标与样式，assets/ 放图片素材
- theme.yaml 定颜色字体与 layout token，deck.yaml 定名称、时长、页数上限与检查阈值

## 运行与产物
- dist/*.pptx、dist/*.pdf、dist/png/*.png 只由 deckkit build 与 render 写入
- 不手改产物，产物可随时重建；换一个 session 打开工作区，读状态文件就能接着做
