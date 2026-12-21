# 45 分钟动手练习：做出你的第一份 3 页 deck

配套讲稿：`slides/` 下的 32 页教学 deck。本练习只依赖 `ppt-skills` 仓库与 `deckkit`，不需要修改 deckkit 源码，也不需要预先准备素材。

完成标准：你有一个名为 `my-first-deck` 的工作区，`deckkit check .` 输出 0 error 0 warning，`deckkit render .` 生成 PDF 与三张 PNG，并且你逐页看过 PNG。

## 时间盒

| 时间 | 做什么 | 完成标志 |
| --- | --- | --- |
| 0 到 5 分钟 | 确认环境与命令 | `deckkit --help` 有输出 |
| 5 到 15 分钟 | 初始化工作区并改主题与配置 | `deck.yaml`、`theme.yaml` 已改 |
| 15 到 30 分钟 | 写 3 页 slide | `slides/` 下只有 3 个文件 |
| 30 到 38 分钟 | check、build、render 并看 PNG | 0 warning，三张 PNG 可打开 |
| 38 到 45 分钟 | 对照检查表与复盘 | 下方检查表全部打勾 |

## 第 1 步：确认环境（5 分钟）

在 `ppt-skills` 仓库根目录完成安装：

```bash
cd /path/to/ppt-skills
uv tool install -e .
deckkit --help
```

确认渲染工具与中文字体已安装：

```bash
which soffice pdftoppm
fc-list :lang=zh family | head -5
```

缺失的依赖对应处理：

| 依赖 | 作用 | 怎么确认 |
| --- | --- | --- |
| Python 3.10+ | 运行 deckkit | `python3 --version` |
| uv | 安装与运行 deckkit | `uv --version` |
| LibreOffice | 生成 PDF 与预览 | `which soffice` |
| poppler | PDF 转 PNG | `which pdftoppm` |
| 中文字体 | 标题与正文渲染 | `fc-list :lang=zh family` |

如果 `deckkit` 不在 PATH 中，把 `~/.local/bin` 加入 PATH，或在仓库里用 `./bin/deckkit` 代替下文所有 `deckkit`。

## 第 2 步：初始化工作区并改配置（10 分钟）

```bash
mkdir -p ~/decks && cd ~/decks
deckkit init my-first-deck
cd my-first-deck
ls
```

你会得到 `slides/`、`theme.yaml`、`deck.yaml`、`BRIEF.md`、`GLOSSARY.md`、`DESIGN.md`、`assets/`；`dist/` 会在 build 与 render 后生成。先试跑模板，确认环境通：

```bash
deckkit check .
deckkit render .
ls dist/png
```

把 `deck.yaml` 改成你的项目信息：

```yaml
name: my-first-deck
title: 我的第一份小 deck
author: 你的名字
duration_min: 5
max_slides: 10
require_notes: true
output_dir: dist
min_font_pt: 12
```

把 `theme.yaml` 里的 `colors.accent` 改成你喜欢且对浅色背景有足够对比度的强调色，例如：

```yaml
colors:
  accent: "#B45309"
  on_accent: "#FFFFFF"
```

如果改了 `colors.background`，记得同时确认 `colors.text` 与它的对比度足够；`deckkit check` 会报 `low-contrast`。

## 第 3 步：写 3 页 slide（15 分钟）

删除模板自带示例页，只留下练习要的三页：

```bash
rm slides/*.md
```

新建 `slides/01-cover.md`：

```markdown
---
type: title
title: 我的第一份小 deck
subtitle: 45 分钟练习成果
notes: 开场说明这份小 deck 只讲一个结论，后面两页分别给证据和下一步。
---
```

新建 `slides/02-table.md`：

```markdown
---
type: table
title: 我从练习里带走了什么
claim: 先跑通最小闭环，再扩展更多页面
caption: 三件事对应安装、构建与验证
source: 个人练习记录
notes: 逐行说明安装、构建、验证各留下什么可检查的产物，强调没有跳过渲染目检。
---
| 环节 | 我做了什么 | 留下的产物 |
| --- | --- | --- |
| 安装 | 用 uv 安装 deckkit 并确认版本 | deckkit 命令可用 |
| 构建 | 写主题与三页内容后运行 build | dist 下的 pptx |
| 验证 | 运行 check 与 render 并看 PNG | 0 warning 与三张预览 |
```

新建 `slides/03-closing.md`：

```markdown
---
type: closing
title: 先跑通，再扩展
notes: 收尾回扣开场结论，告诉听众下一步可以从增加第四页或替换主题开始。
---

下一步：给这份小 deck 增加一页图表或表格页，或运行 /grill-with-brief 规划下一份演示。
```

写作要求：每页先写清 `title` 与 `claim`，`notes` 写你上台会说的两到三句话；正文页给出具体命令、路径、数据或对比，不要只写短句提纲。

## 第 4 步：检查、构建、渲染、目检（8 分钟）

```bash
deckkit check .
echo "exit=$?"
deckkit build .
deckkit render .
ls dist dist/png
```

预期结果：

- `deckkit check .` 输出 `✓ 检查通过：0 个 warning`，退出码 0。
- `dist/my-first-deck.pptx` 生成，可编辑。
- `dist/my-first-deck.pdf` 与 `dist/png/slide-1.png` 到 `slide-3.png` 生成。
- 逐页打开三张 PNG：标题不折成三行，表格不溢出，没有文字被截断或重叠。
- 可选：`pdffonts dist/my-first-deck.pdf` 确认中文字体已嵌入。

任何一步失败，先看错误码再改内容或字体配置，不要手改 `dist/` 里的文件：

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| `command not found` | 安装目录不在 PATH | 把 `~/.local/bin` 加入 PATH，或改用 `./bin/deckkit` |
| `render` 报缺少工具 | 缺 LibreOffice 或 poppler | 安装 `soffice` 与 `pdftoppm` 后重跑 |
| 中文显示为方框 | 字体未安装或被回退 | 安装主题声明的字体，或改 `theme.yaml` 为已安装字体 |
| `check` 报错 | 缺 claim、notes、行数或字数超限 | 读错误码信息，改文字、拆页或补字段，再重跑 check |

## 第 5 步：对照检查表与复盘（7 分钟）

逐项打勾：

- [ ] `deckkit --help` 有输出，命令可用。
- [ ] `deckkit init my-first-deck` 生成了 `slides/`、`theme.yaml`、`deck.yaml`。
- [ ] `deckkit check .` 退出码 0，0 error 0 warning。
- [ ] `deckkit build .` 生成了 `dist/my-first-deck.pptx`。
- [ ] `deckkit render .` 生成了 PDF 与三张 PNG，且你逐页看过 PNG。
- [ ] 三页都有 `title`、`notes`，内容页有 `claim` 与具体证据，没有短句提纲或大面积空白。
- [ ] 你知道下一步该从哪继续：补第四页、替换主题，或进入 `/grill-with-brief`。

复盘三个问题：哪一步最花时间；哪个错误码让你停下来最久；下一次你想把这 3 页扩展成什么主题的 deck。把答案写进工作区的 `BRIEF.md`，它就是你下一份 deck 的起点。

## 继续扩展

- 需要完整主流程时，从 `/grill-with-brief` 开始，把需求写进 `BRIEF.md`，再走 `/to-deck-spec` 与 `/design-deck`。
- 想换配色或字体，只改 `theme.yaml`，不要改 slide 文件里的坐标。
- 想看更多版式与真实工作区，打开仓库的 `examples/showcase-deck/`。
- 想定位检查规则，运行 `deckkit check --json`，按错误码回到对应页面修改。
- 不知道下一步用哪个 skill，直接调用 `/ask-deck`，它按问题把流程路由到合适的 skill。
