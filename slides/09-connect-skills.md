---
type: cards
title: 接入 skills 看你用的 agent 宿主
claim: deckkit 与 skills 分开安装，宿主不同安装命令不同
columns: 3
notes: 先找自己正在用的宿主，再决定安装命令。Claude Code 在会话里执行 /plugin marketplace add /absolute/path/to/ppt-skills，再执行 /plugin install deck-skills@ppt-skills 启用插件。omp 在终端执行 omp plugin marketplace add /absolute/path/to/ppt-skills 与 omp plugin install deck-skills@ppt-skills --scope user 安装到用户层，装完可用 omp skill list 确认 deck-skills 已加载。skills.sh 约定用 npx skills@latest add binbinao/ppt-skills。三种方式都只装 skills，不会安装 deckkit：仍需按第 1 步单独执行 uv tool install -e .，或改走 ./bin/deckkit，装完用 deckkit --version 确认命令可用。
---
## Claude Code
在 Claude Code 会话里加载本地插件市场
路径写绝对路径，再执行 /plugin install
/plugin marketplace add /absolute/path/to/ppt-skills
/plugin install deck-skills@ppt-skills

## omp
在终端把同一套 skills 插件装到用户层
omp plugin marketplace add /absolute/path/to/ppt-skills
omp plugin install deck-skills@ppt-skills --scope user

## skills.sh
按 skills.sh 约定拉取本仓库的 skills
只装 skills，deckkit 仍需按第 1 步安装
装完跑 deckkit --version 确认可用
npx skills@latest add binbinao/ppt-skills
