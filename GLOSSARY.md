# GLOSSARY

术语以本文为准，slide、spec 与 ticket 使用同一套说法。

| 术语 | 定义 |
| --- | --- |
| ppt-skills | 面向演示文稿写作的 skills 集合与渲染工具仓库，对应 `binbinao/ppt-skills` |
| skill | 一个 `SKILL.md` 指令包，分为 user-invoked 与 model-invoked |
| user-invoked | 需要用户输入 slash command 才触发的 skill，frontmatter 设置 `disable-model-invocation: true` |
| model-invoked | agent 在构建、评审或讨论术语时自动调用的 skill |
| bucket | `skills/` 下的分类目录：`deck`、`productivity`、`misc` |
| deckkit | 本仓库的渲染与检查工具，提供 `init`、`check`、`build`、`render` 四个命令 |
| workspace | 由 `deckkit init` 创建的 deck 工作区，保存需求、设计、slide 与生成物 |
| claim | 一页 slide 要证明的可反驳断言，内容页必填 |
| 低密度页 | `section`、`statement`、`quote`、`big_number` 四种页面，占比受限 |
| 视觉载体 | 非纯文字的页面结构，例如 `table`、`chart`、`image`、`cards`、`process` |
| deterministic seam | 确定性接缝，由 `deckkit check` 等自动检查覆盖 |
| visual seam | 视觉接缝，由 `deckkit render` 产出 PNG 后目检 |
| judgment seam | 判断接缝，由 `/deck-review` 与人工评审覆盖 |
| main flow | 从 idea 到可交付 PPT 的主流程 |
| on-ramp | 入口匝道，处理反馈、坏 deck、大 effort 等非标准起点 |
| vocabulary layer | 词汇层，`/narrative-modeling` 与 `/deck-design` 等 model-invoked reference |
| red-green 循环 | `/claim-first` 的做法：先写 claim 与验收标准，再用 check 与 render 迭代 |
| ticket | `/to-slide-tickets` 产出的逐页垂直切片，可独立构建 |
| task graph | 以 blockers 连接 ticket 的依赖图 |
| ready frontier | 当前 blockers 已全部满足、可并行构建的 ticket 集合 |
| Slide Plan | spec 中的逐页计划表，是设计与拆票的唯一事实来源 |
| design five columns | 设计五列：版式、视觉载体、构图与层级、素材、留白节奏 |
| direction prototype | `/design-deck` 阶段生成的低成本视觉方向原型 |
| HANDOUT.md | 配套可复制命令与 45 分钟练习手册 |
