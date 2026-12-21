---
type: image_text
title: 一次真实的 check 到 render 输出
claim: 命令行通过并看到 PNG，才算跑通最小闭环
image: assets/demo-preview.png
alt: 真实 demo 的 3 页渲染预览拼图，自上而下依次为封面、指标页与结语页
caption: 真实 demo 的 3 页渲染预览拼图，自上而下为封面、指标页与结语页
image_side: left
image_ratio: 50
notes: 左侧是 demo-run 用最终主题重新渲染出的 3 页真实 PNG 拼图，对应 .scratch/onboarding/evidence 下的 demo-check.txt、demo-build.txt 与 demo-render.txt。右侧四条对应四条验证：check 输出“检查通过：0 个 warning”，build 生成 3 页 sample-deck.pptx，render 列出 dist/png 下 3 张 PNG，最后用 pdffonts dist/sample-deck.pdf 确认宋体与冬青黑体确实嵌入。四项都看到结果，才把最小闭环算作跑通。
---
- deckkit check：0 个 warning，退出码 0
- build 生成 3 页 dist/sample-deck.pptx
- render 生成 PDF 与 3 张 PNG
- pdffonts 确认 PDF 已嵌入中文字体
