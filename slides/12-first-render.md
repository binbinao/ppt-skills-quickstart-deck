---
type: two_column
title: 首次 render 成功时先核对三样产物
claim: check 返回 0 且 render 出图，最小闭环就成立
ratio: 50:50
variant: panel
notes: 首次 render 成功时，先核对三样产物与三项结果，再继续写后面的页。左侧是要找的文件：dist/*.pptx 由 build 生成，dist/*.pdf 是 render 经 LibreOffice 导出的中间文件，dist/png/*.png 是每页一张的预览图。右侧验证动作逐项对应：deckkit check 必须退出码 0 且 0 个 warning；dist/png 的图片张数要与 slides/*.md 的页数一致；逐页打开 PNG 检查溢出、截断与错位，并用 pdffonts dist/<name>.pdf 确认中文字体已嵌入。证据来自 .scratch/onboarding/evidence/demo-run：check 输出 0 个 warning，render 生成 sample-deck.pptx 与 3 张 PNG。任何一步失败都不要继续写更多页，先用 check 的错误码定位，error 改到通过、warning 清零后再扩展内容。
---
## 要找的三样产物
- dist/*.pptx：build 生成的 PPTX，页数对应 slides 数量
- dist/*.pdf：LibreOffice 导出的中间文件
- dist/png/*.png：每页一张预览图，按页编号

## 要确认的三项结果
- deckkit check 退出码 0 且 0 个 warning，才算检查通过
- 核对 dist/png 张数与 slides/*.md 页数一致
- 逐页目检 PNG，并用 pdffonts 确认字体嵌入
