---
type: table
title: 常见 check 错误先看错误码再动手
claim: 大多数报错只需要改文字、拆页或补字段，不需要改渲染器
caption: 按 missing-claim 到 low-contrast 的排查频率排序，先修 error 再看 warning
source: deckkit/checks.py 与 docs/usage.md
notes: deckkit check 的每条结果都带错误码和文件路径，例如 ERROR [too-many-bullets] (slides/02-metrics.md)：列表项 7 条，超过上限 6。加 --json 可得到机器可读输出，先按错误码定位到具体 slide 与字段。error 阻断检查，warning 不阻断，但 short-bullet、table-cell-long 这类 warning 也值得顺手修掉。修复动作集中在改正文、拆页、补 frontmatter 或调 theme.yaml，只有规则本身不合理时才考虑改检查配置。
---
| 错误码 | 怎么修 |
| :--- | :--- |
| missing-claim | 补一句可验证的 claim，并写清证据来源 |
| missing-notes | 补上与 claim 一致的两到三句口播稿 |
| too-many-bullets | 合并重复项，删到上限 6 条内，或拆成两页 |
| table-overflow / table-too-dense | 删行、缩短单元格或拆页，每格控制在两行内 |
| text-overflow | 删减文字，细节移到 notes，或换用其他载体 |
| missing-image / low-contrast | 修正 assets 相对路径，或调整 theme.yaml 颜色 |
