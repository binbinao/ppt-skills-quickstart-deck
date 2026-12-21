# ADR 0003：视觉方向选择手写讲义

## 状态

已接受。

## 背景

`/design-deck` 阶段用同一组 4 页代表性内容（封面、三栏卡片、表格、结语）在 `prototype/` 下渲染了三个差异明显的方向，三者 `deckkit check` 均为 0 error 0 warning：

- `prototype/design-a-editorial/`：手写讲义，暖纸色、宋体标题、低饱和橙强调、正文 18pt。
- `prototype/design-b-terminal/`：夜间终端，深蓝底、蓝青强调、紧凑间距、正文 17pt。
- `prototype/design-c-infographic/`：蓝墨信息图，白底无衬线、正文 20pt、边距 0.8in。

## 决定

用户选择方向 A 手写讲义。正式 `theme.yaml` 与 `DESIGN.md` 固化该方向 token 与规则，`prototype/` 保留为一次性的决策证据，不合并进 `slides/`。

## 原因

- 教程需要长时间阅读与打印 handout，暖纸色与深色正文更合适；夜间终端在投影和打印场景更挑环境。
- 宋体标题与无衬线正文的对比让“讲义”与“断言”层级更清楚，正文 18pt 与表格 14pt 在 30 页信息密度下比方向 C 的 20pt 更稳。
- 三个方向在色彩、字体、版式节奏与载体倾向上都拉开了差异；方向 A 的原型页面没有溢出或可读性警告。

## 后果

- 卡片页需要写到 2 到 4 行内容，避免方向 A 原型中短卡片下半部的大片空白。
- 表格页统一按 14pt、7 行上限设计，超限时拆页或移到 notes。
- 后续如需更换视觉方向，修改 `theme.yaml` 与 `DESIGN.md`，并重跑 `deckkit check`、`deckkit render` 与逐页目检。
