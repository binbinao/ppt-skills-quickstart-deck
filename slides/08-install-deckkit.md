---
type: table
title: 安装 deckkit 有三种方式
claim: 在仓库根目录执行可编辑安装，deckkit 命令就能指向你的当前源码
caption: 三种方式任选其一，第一行的 uv 是推荐路径
source: README 安装段、setup-deck-skills
notes: 三种方式都必须在包含 pyproject.toml 的仓库根目录执行。推荐 uv tool install -e .，它在隔离环境里安装并以可编辑模式指向当前源码，改代码后无需重装即可生效；如果偏好项目内环境，用 python3 -m venv .venv，再用 .venv/bin/pip install -e .，之后通过 .venv/bin/deckkit 调用；不想安装时直接用仓库自带的 ./bin/deckkit，但要求系统 Python 已装 python-pptx、PyYAML、Pillow，后续所有 deckkit 命令都替换成该脚本路径。安装后在任意目录运行 deckkit --version 与 deckkit --help 确认命令可用；若系统 Python 受 PEP 668 管理，pip install -e . 会被拒绝，优先选 uv tool install 或启动脚本。
---
| 方式 | 命令 | 适合谁 |
| --- | --- | --- |
| uv（推荐） | uv tool install -e . | 想隔离环境又要全局 deckkit 命令 |
| venv | python3 -m venv .venv && .venv/bin/pip install -e . | 习惯项目内虚拟环境、不装全局工具 |
| 启动脚本 | ./bin/deckkit --version | 不想安装，系统 Python 已有三项依赖 |
