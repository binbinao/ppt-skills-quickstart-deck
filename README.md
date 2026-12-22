# ppt-skills-quickstart-deck

## 项目定位

这是一份面向首次接触 `ppt-skills` 的开发者的中文入门 deck：目标是在 37 分钟内讲清从空目录到第一份可检查、可渲染、可交付 PPT 的完整闭环。仓库保存 32 页教学幻灯片、45 分钟动手练习、设计规范、术语表、主题配置、视觉原型和真实渲染预览；默认分支为 `build/quickstart`。

## 目录结构

- `.gitignore`：忽略本地生成物。
- `.scratch/`：入门流程的实测工作区与证据。
- `BRIEF.md`：受众、范围、必须覆盖项、成功标准和约束。
- `DESIGN.md`：“手写讲义”视觉方向、版式、色彩、字体和检查配置。
- `GLOSSARY.md`：deck 与 `ppt-skills` 术语说明。
- `HANDOUT.md`：45 分钟动手练习，完成从初始化到检查、构建和渲染的 3 页 deck。
- `assets/`：showcase 与真实 demo 的渲染预览图。
- `deck.yaml`：deck 名称、标题、作者、37 分钟时长、页数上限、备注要求、输出目录和最小字号。
- `docs/`：设计决策记录；当前包含 `docs/adr/`。
- `prototype/`：三个一次性视觉方向原型及其 README，保留选型证据。
- `slides/`：32 页正式幻灯片源文件。
- `theme.yaml`：16:9 尺寸、布局、颜色、字体和字号 token。

## 用法 / 入口

```bash
deckkit check .
deckkit build .
deckkit render .
```

- 教学入口：按 `slides/01-cover.md` 至 `slides/32-closing.md` 阅读或渲染；`HANDOUT.md` 是配套动手练习。
- deck 配置入口：`deck.yaml` 定义元数据与检查约束，`theme.yaml` 定义视觉 token，`DESIGN.md` 记录设计规则。
- 练习入口：`HANDOUT.md` 指导运行 `deckkit init my-first-deck`，再执行 `deckkit check .`、`deckkit build .` 和 `deckkit render .`，最终检查 3 页小 deck。
- 前置条件：`HANDOUT.md` 列出 Python 3.10+、`uv`、LibreOffice（`soffice`）和 `pdftoppm`；本仓库本身不包含 deckkit 安装脚本。
- 产物位置：`deck.yaml` 将输出目录设为 `dist/`；当前仓库未提交该目录，需由上述 build/render 命令生成。

## 当前状态

仓库最近一次提交为 2026-12-21，GitHub 显示内容规模约 3.5 MB。32 页教学 deck、handout、设计规范、主题和原型均已存在，最近提交说明已完成 skill 覆盖；它是可继续检查、构建和渲染的教程 deck 工作区，不是归档仓库。默认分支名 `build/quickstart` 表示当前交付仍围绕 quickstart 构建流程。
