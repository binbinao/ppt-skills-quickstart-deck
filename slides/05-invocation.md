---
type: two_column
title: 两种调用方式决定谁来发起下一步
claim: user-invoked 给阶段入口，model-invoked 在构建与评审时自动接力
variant: panel
ratio: 50:50
notes: "判断一个 skill 属于哪类，看它的 frontmatter：SKILL.md 写了 disable-model-invocation: true 就是 user-invoked，只能由人点名触发；省略这个字段就是 model-invoked，模型和人都能调用，Codex 侧用 agents/openai.yaml 的 policy.allow_implicit_invocation: false 保持同步。规则上 user-invoked 可以调用 model-invoked，但永远不能调用另一个 user-invoked，因此阶段边界由人掌握。按仓库实测，18 个 user-invoked 负责 /grill-with-brief、/to-deck-spec、/design-deck、/build-deck 等阶段入口，14 个 model-invoked 包括 claim-first、deck-review、deck-package、narrative-modeling 与 deck-design，在构建、评审与收尾时自动接力。"
---
## User-invoked（18 个）
- 只有人类点名才触发：阶段入口、访谈需求与需要拍板的命令都由你发起，模型不会自动启动
- 例：/grill-with-brief 访谈需求、/to-deck-spec 收束 spec、/design-deck 选方向、/build-deck 建页面
- 不能调用其他 user-invoked skill；user-invoked 只能调用 model-invoked，阶段边界由人掌握

## Model-invoked（14 个）
- 模型与用户都能调用：在构建、评审与收尾时自动接力，由模型判断何时补上内容检查、设计词汇与交付证据
- 例：narrative-modeling 打磨 claim、deck-design 提供版式词汇、claim-first 逐页构建
- 也可直接点名调用；deck-review 做双轴评审，deck-package 在交付阶段整理证据与风险
