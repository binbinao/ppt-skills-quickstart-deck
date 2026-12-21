---
type: table
title: slide 文件只写内容，不写坐标
claim: 15 种 slide 类型覆盖入门所需的视觉载体
caption: 六行按视觉载体归组，先找版式，再看用途与字段
source: claim-first/SLIDE-FORMAT.md 与 deckkit/model.py
notes: >-
  这一页回答「为什么不用在 slide 里写坐标」。15 种类型按视觉载体分成六组，写 slide 时只填 frontmatter 和正文内容，坐标、字号、颜色与间距全部由 deck.yaml、theme.yaml 与渲染器决定。字段定义来自 claim-first 的 SLIDE-FORMAT.md；遇到新需求先选最接近的载体，不要自创版式，也不要往 slide 文件里塞尺寸或位置。
---
| 类型 | 用途 | 关键字段 |
| --- | --- | --- |
| title / section / closing | 开场、转折与收尾，不承载论证 | title，subtitle |
| bullets / two_column | 要点陈述；两栏做对照或取舍 | claim，正文列表或分栏 |
| statement / quote / big_number | 单点断言、引述或关键数字 | claim，quote 或 value |
| table / chart | 字段与命令对照；数据分布与趋势 | Markdown 表格，chart |
| image / image_text | 展示成品或渲染证据；图文并列 | image，alt，caption |
| cards / process / metrics | 三栏分类、步骤流程、关键指标 | 分节标题，columns，direction |
