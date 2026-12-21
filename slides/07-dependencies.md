---
type: table
title: 装之前先核对五类依赖
claim: 缺任何一个依赖，都会在预览或安装阶段才暴露
caption: 五类依赖缺一不可，先用确认命令逐项核对再安装
source: README 前置条件、setup-deck-skills
notes: 五类依赖缺一不可。Python 3.10+ 是 pyproject.toml 的 requires-python 门槛，可用 python3 --version 确认；uv 是推荐的安装器，用 uv --version 确认；LibreOffice 提供 soffice，用 soffice --version 或 command -v soffice 确认；poppler 提供 pdftoppm，用 pdftoppm -v 确认；中文字体可用 fc-list :lang=zh 确认，macOS 可检查 Hiragino Sans GB 或 Songti SC。缺 uv 只影响安装方式，可改用 venv 或 ./bin/deckkit；缺 LibreOffice 或 poppler 时 check 与 build 仍可运行，但 render 无法生成 PNG，不能声称完成视觉验证；缺中文字体时预览会出现方框或字体回退。缺失的依赖往往到 render 或首次安装才暴露，所以在动手前一次核对完。
---
| 依赖 | 作用 | 怎么确认 |
| --- | --- | --- |
| Python 3.10+ | 运行 deckkit 与 python-pptx | python3 --version 查版本 |
| uv | 隔离安装并暴露 deckkit 命令 | uv --version 有输出 |
| LibreOffice | 调用 soffice 把 PPTX 转成 PDF | soffice --version 有输出 |
| poppler | 调用 pdftoppm 把 PDF 转成 PNG | pdftoppm -v 有输出 |
| 中文字体 | 渲染宋体标题与中文正文 | fc-list :lang=zh 非空 |
