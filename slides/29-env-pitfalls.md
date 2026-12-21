---
type: table
title: 第一次搭环境最容易卡在四处
claim: 先把工具与字体链路验证通，再进入内容创作
caption: 四类高频故障的症状、原因与最短处理动作
source: README 安装段、deckkit/preview.py
notes: 这张排错表把环境问题集中在工具链和字体链路两处。第一行 command not found，通常是因为安装后的 bin 目录或 venv 没有进入 PATH，最快是重开终端，或者直接用仓库自带的 ./bin/deckkit。render 提示找不到 soffice 或 pdftoppm，说明缺少 LibreOffice 或 poppler，先装好再重跑；缺少它们时 check 与 build 仍可完成，但不能声称视觉验证通过。中文方框或字体回退发生在字体链路：本仓库在 macOS 上已自动生成包含系统字体目录的临时 fontconfig 配置并传给 LibreOffice，无需手动设置 FONTCONFIG_FILE；若仍然失败，先检查系统是否装有 Songti SC 与 Hiragino Sans GB，再用 pdffonts dist/<name>.pdf 确认字体已嵌入。check 失败时先读错误码和文件路径，大多数问题只需改文字、拆页或补字段，不要先动渲染器。
---
| 症状 | 原因 | 处理 |
| :--- | :--- | :--- |
| deckkit: command not found | 安装 bin 目录不在 PATH | 重开终端，或改用 ./bin/deckkit |
| 找不到 soffice | 未装 LibreOffice 或不在 PATH | 装好后跑 soffice --version 确认 |
| 找不到 pdftoppm | 未装 poppler 或不在 PATH | 安装 poppler，如 brew install poppler |
| 中文显示成方框 | 主题字体缺失或未正确加载 | 换本机已装中文字体，用 pdffonts 核对 |
| check 报错不知从哪改 | 错误码对应具体字段或版式问题 | 先读错误码与文件路径，再改文字或拆页 |
