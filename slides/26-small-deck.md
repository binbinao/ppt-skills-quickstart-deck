---
type: two_column
variant: panel
ratio: 50:50
title: 小 deck 可以缩短流程，但不能跳过验证
claim: 流程可按规模裁剪，claim、check 与渲染目检不能省
notes: >-
  小 deck 的裁剪原则是只删掉协调成本，不删掉验证闭环。一个 session 能装下时，在对话内直接运行 /build-deck，不必先写 spec 和 tickets；视觉方向拿不准时，先用 /storyboard 做单页原型定版式；不换 harness、不换目录时，不需要用 /handoff 写便携文件，Continue 或 /clear 即可。但左侧节省的步骤不能碰到右侧三条底线：每个内容页保留 claim 与匹配的 notes；deckkit check 必须 0 error 0 warning；render 出 PNG 后逐页目检；交付前仍按 Brief/Spec 与 Design/Standards 两轴自查。裁剪不是跳过验证。
---
## 可以简化
- 对话内直接 /build-deck：一个 session 能装下时，不拆 spec 与 tickets，先在当前上下文跑出可用页面
- 先做单页原型：用 /storyboard 把故事线或版式跑成可运行答案，定下视觉后再批量写页面，避免整份重排
- 不换 harness 时省 /handoff：阶段边界用 Continue 或 /clear 接着做，不必另写便携 markdown 文件

## 不能省略
- claim 与 notes 不能省：每个内容页写清一句断言，notes 说明证据与取舍，并呼应 claim；缺字段会被 check 拦下
- check 与 render 不能省：deckkit check 保持 0 error 0 warning，render 生成 PPTX、PDF 与 PNG 后逐页目检
- 交前两轴自查：Brief/Spec 看是否做对，Design/Standards 看字号、对比与溢出；漏项就回到对应页面修
