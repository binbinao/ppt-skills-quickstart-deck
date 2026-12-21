---
type: table
title: ticket 是 task graph 的节点，不是待办清单
claim: 每个 ticket 标明 blockers 与验收标准，ready frontier 上可以并行构建
caption: Blocked by 连接任务图，Acceptance 定义完成标准
source: /to-slide-tickets 模板与 .scratch/onboarding/issues 目录
notes: ticket 不是按图层切的待办清单，而是一张 slide 的垂直切片，做完就能独立渲染和目检。Blocked by 只记录真正阻止开始的前置 ticket，例如第 17 页依赖第 16 页的 spec 五列设计，第 19 页依赖第 17 页；不要为了排序把所有前序页面都写进去。没有未满足 blockers 的 ticket 组成 ready frontier，可以并行派发构建。Acceptance 是开工时就写好的完成定义，通常包括 check 返回 0、render 出 PNG、目检无溢出或截断、notes 与 claim 一致。字段模板见 /to-slide-tickets，本 deck 的实例在 .scratch/onboarding/issues/17.md 到 30.md。
---
| 字段 | 作用 |
| :--- | :--- |
| Claim | 一句话可反驳的断言，来自 spec 已确认的 claim |
| Slide 与类型 | 目标文件名与 slide 类型，决定版式与必填字段 |
| Design 五列 | 从 spec 原样复制版式、视觉载体、构图、素材与留白 |
| What to build | 要传达的具体机制、场景与 speaker notes 要点 |
| Blocked by | 只列真正阻止开始的前置 ticket，没有即可立即开工 |
| Acceptance | 验收清单：check 返回 0、render 出图并目检无缺陷 |
