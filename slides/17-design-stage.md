---
type: cards
title: 设计阶段先比较方向，再填写逐页五列
claim: /design-deck 用可渲染原型和五列设计代替口头描述
columns: 3
notes: 这一页讲 /design-deck 的三个动作。先别讨论「什么风格好」，直接用同一组代表页在 prototype/design-a-editorial/ 这类临时工作区里渲染出方向；本例用封面、三栏卡片、表格、结语四页拉了三个方向，选定后把方向固化进 theme.yaml 与 DESIGN.md；最后为 spec 的每一页填写设计五列。这是本教程自己的做法，完整决策记录见 docs/adr/0003-visual-direction-editorial.md，三个原型保留为一次性证据，不合并进 slides。
---
## 方向原型
- 在 prototype 下的 design-a-editorial 工作区，用 4 页代表页（封面、三栏卡片、表格、结语）渲染 2 到 3 个方向
- 每个方向在色彩、版式节奏与载体上拉开差异，全部通过 deckkit check 后由用户选定，并写入 ADR

## 固化 token
- 选定方向写入 theme.yaml：背景与强调色、标题与正文字体、字号层级与 layout token
- DESIGN.md 写明版式、视觉载体策略、构图层级、强调色用法、留白规则与禁止事项

## 逐页五列
- 为 spec 每页填五列：版式、视觉载体、构图与层级、素材规格、留白节奏
- 五列只服务已确认的 claim，不改写叙事弧线与证据，填完才进入拆票
