# Spec：第一次用 ppt-skills，从 0 到交付第一份 PPT

- 状态：设计已定稿（方向 A 手写讲义）
- 目标时长：37.0 分钟
- 页数：32
- 依据：`BRIEF.md`、`GLOSSARY.md`、ADR 0001、ADR 0002、ADR 0003
- 方向原型：`prototype/design-a-editorial/`
- 渲染边界：页面不单独绘制 claim，claim 是 frontmatter 元数据供 check、拆票与评审追溯，可见主张由 title 与正文表达

## Slide Plan

| 页 | 标题 | Claim | 类型 | 版式 | 视觉载体 | 构图与层级 | 素材/图表规格 | 留白与节奏 | 证据 | Notes 要点 | 分钟 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | 用 ppt-skills 交付第一份 PPT | 无（封面） | title | 封面左对齐，标题单行内，副标题紧随其下，页脚署名与时长 | 纯文字 | 宋体大标题第一眼，副标题说明从 0 到 1 的定位与体量；左侧全高强调条作阅读起点 | 无 | 舒展 | README | 副标题写清从 0 到 1、32 页、约 37 分钟；说明配套 HANDOUT。0.5 |
| 02 | 先跑通一份 3 页小 deck，再扩展 | 从 0 到 1 只需要一次完整的安装、构建与渲染闭环 | image_text | 左文右图，图片占比 45，标题在顶部 | 图片 | 右侧 showcase 12 页拼图先展示成品形态，左侧四条要点支撑 claim，强调“37 分钟闭环” | assets/showcase-preview.png，2520×1107，12 页渲染拼图，image_side 右，image_ratio 45，alt 写明 showcase 12 页渲染预览 | 舒展 | README、showcase final | 四个要点：37 分钟走完 6 个阶段；每步都有可检查产物；失败按错误码或入口匝道定位；HANDOUT 可复制命令与 45 分钟练习。1.0 |
| 03 | ppt-skills 把演示写作拆成三层 | skills 负责决策，deckkit 负责确定性检查与渲染，工作区负责保存状态 | cards | 三列等宽卡片，标题在顶部，卡片标题加两行内说明 | 图示 | 三卡从左到右依次是决策层、工具层、状态层；每卡顶部强调短线，正文控制三行内 | 无 | 标准 | 根 README、skills 目录 | 卡片：Skills 决策层；deckkit 工具层；Workspace 状态层。1.0 |
| 04 | skills 按用途分成三个 bucket | 32 个 skills 分成 22、8、2 三个 bucket，入门先掌握 deck 桶的主流程 | chart | 通栏柱状图，标题在上，数值标签在柱顶，caption 与 source 在图下 | 图表 | 22、8、2 三根柱的主次一眼可见；claim 中的 22、8、2 是强调点，说明入门先学 deck 桶 | 柱状图，类别 deck、productivity、misc，数值 22、8、2，单位“个”，x_label “bucket”，y_label “skills 数量”，caption 说明 32 个 skills 分三个 bucket，source 为 skills/README.md 与三个 bucket README | 标准 | skills/README.md 与三个 bucket README | 柱图：deck 22、productivity 8、misc 2，单位个。备注说明主流程只在 deck 桶，其余按需触达。1.0 |
| 05 | 两种调用方式决定谁来发起下一步 | user-invoked 给阶段入口，model-invoked 在构建与评审时自动接力 | two_column | 双栏 panel 50:50，标题在顶部，每栏三条要点 | 对比 | 左栏 User-invoked（18 个）是用户发起的阶段入口，右栏 Model-invoked（14 个）是自动接力的质量与词汇层 | 无 | 标准 | docs/invocation.md、实测 grep 计数 | panel 对照：User-invoked 18 个；Model-invoked 14 个。1.5 |
| 06 | 第一次使用按这条顺序走 | 先装工具并验证渲染，再进入主流程，问题更容易定位 | process | 五步横向流程，步骤标题加一行说明，节点圆点连接 | 图示 | 从左到右阅读，先装工具再验证三命令再进主流程；第 4 步验证是进入主流程的门槛，第 5 步不会选时用 /ask-deck | 无 | 标准 | README 安装段、ask-deck skill | 五步：安装 deckkit；接入 skills；初始化工作区；验证三命令；进入主流程，不会选时调用 /ask-deck。1.0 |
| 07 | 装之前先核对五类依赖 | 缺任何一个依赖，都会在预览或安装阶段才暴露 | table | 三列表格“依赖、作用、怎么确认”，6 行含表头 | 表格 | 依赖名最重，作用解释为何需要，确认列给可执行检查；强调五类缺一不可 | 无 | 紧凑 | README 前置条件、setup-deck-skills | Python 3.10+、uv、LibreOffice、poppler、中文字体，各行给确认方式。1.0 |
| 08 | 安装 deckkit 有三种方式 | 在仓库根目录执行可编辑安装，deckkit 命令就能指向你的当前源码 | table | 三列表格“方式、命令、适合谁”，4 行含表头 | 表格 | 第一行 uv 是推荐路径，命令列保持原样字符，第三列帮助读者按习惯选择 | 无 | 紧凑 | README 安装段 | 三种方式：uv tool install -e .；venv；./bin/deckkit，给命令与适合谁。1.0 |
| 09 | 接入 skills 看你用的 agent 宿主 | deckkit 与 skills 分开安装，宿主不同安装命令不同 | cards | 三列卡片对应 Claude Code、omp、skills.sh，每卡短说明与安装命令 | 图示 | 三种宿主并列，卡片标题即宿主名；每卡 4 到 6 行，先给场景说明再给可复制命令 | 无 | 标准 | setup-deck-skills、README | 卡片：Claude Code、omp、skills.sh；命令在正文与 HANDOUT，notes 补充 omp skill list 验证。1.0 |
| 10 | 初始化把空目录变成可运行工作区 | 先让模板工作区完整跑通，再替换主题和内容，排错范围最小 | process | 五步横向流程，初始化与验证按时间顺序排列 | 图示 | 第 2 步 deckkit init 是动作中心，第 4 步改 theme 与 deck.yaml，第 5 步三命令验证 | 无 | 标准 | 实测 init 与 demo run | 五步：选空位置；deckkit init；浏览模板 slides；改 theme.yaml 与 deck.yaml；check、build、render 验证。1.5 |
| 11 | 工作区把状态文件和生成物分开 | init 生成的每类文件只承担一种状态，换一个 session 也能接着做 | cards | 三列卡片：需求与设计、内容与主题、运行与产物，每卡两条展开要点 | 图示 | 按人写的状态、内容与主题、机器生成物从左到右阅读；卡片标题加粗，每条要点写出文件角色与边界，正文五到六行填满底板 | 无 | 标准 | 实测 init 产物 | 卡片：需求与设计；内容与主题；运行与产物。1.5 |
| 12 | 首次 render 成功时先核对三样产物 | check 返回 0 且 render 出图，最小闭环就成立 | two_column | 双栏 panel 50:50，左侧产物文件三条、右侧验证动作三条 | 对比 | 左侧列出 dist 下三类产物，右侧逐项对应确认结果；claim 在两栏上方收束为闭环标准 | 无 | 舒展 | demo run 日志 | panel 对照：要找的文件（pptx、pdf、png）与要确认的结果（0 warning、字体嵌入、逐页目检、按错误码定位）。1.5 |
| 13 | 主流程每推进一步都留下可回看的文件 | 主流程把对话收束成需求、spec、设计、tickets 和交付证据 | process | 五步横向流程，主流程命令与产物写在步骤说明 | 图示 | 第 1 步访谈需求开始，第 4 步拆票并构建是执行段，第 5 步评审与打包收尾；箭头顺序即产出顺序 | 无 | 紧凑 | 主流程 skills | 五步：访谈需求；写 spec；选视觉方向；拆票与构建；评审与打包。1.5 |
| 14 | 每个阶段都产出可回看的文件 | 流程状态落在工作区文件里，换一个 session 也能继续 | table | 三列表格“阶段、触发、主要产物”，7 行含表头 | 表格 | 阶段列按时间顺序，触发列给命令，产物列给文件路径；强调换 session 能继续 | 无 | 紧凑 | 各主流程 skill | 六行：需求访谈、写 spec、视觉与逐页设计、拆票、逐页构建、评审与交付。1.0 |
| 15 | 访谈只问决策，事实让 agent 自己查 | /grill-with-brief 结束时，BRIEF.md 不再留下空白问题 | two_column | 双栏 panel 50:50，左侧它会问你三条、右侧它自己查三条 | 对比 | 左栏是用户要做的决策输入，右栏是 agent 主动补齐的仓库事实；claim 给出访谈结束标准 | 无 | 标准 | grill-with-brief skill | panel 对照：它会问你（受众、目标、范围、成功标准）与它自己查（仓库事实、现有模板、缺失证据、写回状态文件）。1.0 |
| 16 | spec 用一行写清一页的 claim、证据与分钟数 | spec 的 Slide Plan 是视觉设计与拆票的唯一事实来源 | table | 两列表格“字段、它回答什么”，7 行含表头 | 表格 | 左列字段名短而重，右列解释用途；重点落在“设计五列”与“证据”两行 | 无 | 紧凑 | to-deck-spec skill、claim-first | 六列含义：页与标题、Claim、类型、设计五列、证据、Notes 与分钟。1.5 |
| 17 | 设计阶段先比较方向，再填写逐页五列 | /design-deck 用可渲染原型和五列设计代替口头描述 | cards | 三列卡片：方向原型、固化 token、逐页五列，每卡两条要点 | 图示 | 从左到右是设计阶段三步；每卡两行内短句，强调原型与五列都服务于 claim | 无 | 标准 | design-deck、deck-design | 卡片：方向原型；固化 token；逐页五列。1.0 |
| 18 | ticket 是 task graph 的节点，不是待办清单 | 每个 ticket 标明 blockers 与验收标准，ready frontier 上可以并行构建 | table | 两列表格“字段、作用”，7 行含表头，左列窄右列宽 | 表格 | 左列字段名纵向扫描，右列说明任务图如何连接；强调 Blocked by 与 Acceptance | 无 | 紧凑 | to-slide-tickets、build-deck-spec | 六行字段：Claim、Slide 与类型、Design、Build、Blocked by、Acceptance。1.5 |
| 19 | claim-first 每页只走五步 red-green 循环 | 每页先写 claim 与验收标准，再用检查和渲染逐轮补证据 | process | 五步横向流程，claim-first 循环按顺序排列 | 图示 | 第 1 步写 claim 与验收是起点，第 3、4 步分别对应确定性检查与视觉检查，第 5 步目检修复闭环 | 无 | 标准 | claim-first skill | 五步：写 claim 与验收；写 slide 内容；跑 check；跑 render；目检 PNG 并修复。1.5 |
| 20 | 一次真实的 check 到 render 输出 | 命令行通过并看到 PNG，才算跑通最小闭环 | image_text | 左图右文，图片占比 50，标题在顶部 | 图片 | 左侧 demo 3 页实际渲染拼图证明输出存在，右侧四条要点对应 check、build、render、字体确认 | assets/demo-preview.png，由 demo-run 的 3 张真实 PNG 拼成，image_side 左，image_ratio 50，caption 与 alt 写明真实 demo 的 3 页渲染预览 | 舒展 | .scratch/onboarding/evidence | 四个要点：check 0 warning；build 生成 pptx；render 生成 PDF 与 3 张 PNG；pdffonts 确认中文字体嵌入。1.5 |
| 21 | 常见 check 错误先看错误码再动手 | 大多数报错只需要改文字、拆页或补字段，不需要改渲染器 | table | 两列表格“错误码、怎么修”，7 行含表头 | 表格 | 错误码列短而重，修复列直接给动作；按 missing-claim 到 low-contrast 的排查频率排序 | 无 | 紧凑 | checks.py、red-run | 六行错误码：missing-claim、missing-notes、too-many-bullets、table-overflow 与 table-too-dense、text-overflow、missing-image 与 low-contrast。1.5 |
| 22 | deck-review 用两条独立轴线审查 | Brief/Spec 看是否做对，Design/Standards 看是否做好 | cards | 三列卡片：Brief/Spec、Design/Standards、运行与输出，每卡两条要点 | 图示 | 两轴并列形成对照，第三卡说明并行评审方式；标题直接使用 skill 原始术语 | 无 | 标准 | deck-review skill | 卡片：Brief/Spec；Design/Standards；运行与输出。1.0 |
| 23 | deck-package 把交付物和证据放在一起 | 交付不是只交 PPTX，而是交可核验的摘要、产物与风险 | cards | 三列卡片：交付物、证据、风险与复盘，每卡两条要点 | 图示 | 左交付物、中证据、右风险与复盘，形成从产物到可信度再到改进的阅读路径 | 无 | 标准 | deck-package、deck-retro | 卡片：交付物；证据；风险与复盘。1.0 |
| 24 | slide 文件只写内容，不写坐标 | 15 种 slide 类型覆盖入门所需的视觉载体 | table | 三列表格“类型、用途、关键字段”，7 行含表头 | 表格 | 六行把 15 种类型按视觉载体分组；先找版式，再看用途与字段 | 无 | 紧凑 | claim-first/SLIDE-FORMAT.md、model.py | 六行分组：title/section/closing；bullets/two_column；statement/quote/big_number；table/chart；image/image_text；cards/process/metrics。1.5 |
| 25 | 遇到新情况先选入口，不要硬套主流程 | 反馈、坏 deck 和大 effort 走各自入口匝道，产出再并回主流程 | cards | 三列卡片：新请求与坏旧 deck、大 effort、整理模板与系统，每卡两条要点 | 图示 | 三种非标准起点并列，每卡先给入口命令再给适用场景；产出最终并回主流程 | 无 | 标准 | ask-deck skill | 卡片：新请求与坏旧 deck（triage、diagnosing-decks）；大 effort（wayfinder）；整理模板与系统（improve-deck-system）。1.0 |
| 26 | deck 桶 22 个 skills 按用途分三组 | 主流程 11 个贯穿全流程，入口与诊断 5 个处理分支，词汇与素材 6 个支撑设计与表达 | cards | 三列卡片：主流程与构建（11 个）、入口与诊断（5 个）、词汇与素材支撑（6 个），每卡两条要点 | 图示 | 三组从左到右覆盖 deck 桶全部 22 个 skills；每组先给分类再列出名称，与第 25 页入口匝道互补 | 无 | 标准 | skills/deck 下 22 个 SKILL.md、ask-deck skill | 卡片：主流程与构建 11 个；入口与诊断 5 个；词汇与素材支撑 6 个。1.0 |
| 27 | productivity 与 misc 10 个 skills 按需取用 | 10 个跨领域与工程防护 skills 不进入主流程，需要时按场景调用 | table | 三列表格“用途分组、Skills、什么时候用”，5 行含表头 | 表格 | 左列按 productivity 与 misc 分组，中列列出名称，右列给调用时机；强调按需取用不增加入门负担 | 无 | 紧凑 | skills/productivity、skills/misc 下 10 个 SKILL.md、skills/README.md | 四行分组：计划访谈；沟通协作；学习与文档；质量与防护。1.0 |
| 28 | 小 deck 可以缩短流程，但不能跳过验证 | 流程可按规模裁剪，claim、check 与渲染目检不能省 | two_column | 双栏 panel 50:50，左侧可以简化三条、右侧不能省略三条 | 对比 | 左栏给裁剪空间降低门槛，右栏守住 claim、check、render 与两轴自查四条底线 | 无 | 标准 | ask-deck skill、claim-first | panel 对照：可以简化（对话内直接 build、单一视觉先做原型、不换 harness 时省 handoff）与不能省略（claim 与 notes、check、render 目检、两轴自查）。1.0 |
| 29 | 第一次搭环境最容易卡在四处 | 先把工具与字体链路验证通，再进入内容创作 | table | 三列表格“症状、原因、处理”，5 行含表头 | 表格 | 左列症状用终端式短句，中列一句话原因，右列最短处理动作 | 无 | 紧凑 | README、preview.py、SLIDE-FORMAT | 四行症状：command not found；缺 soffice 或 pdftoppm；中文方框或回退；check 失败不知从哪改。1.0 |
| 30 | 45 分钟动手练习：做出你的第一份 3 页 deck | 跟着 HANDOUT 走完一次，你会得到一个能继续扩展的工作区 | process | 五步横向流程，练习步骤与 HANDOUT 五个时间盒一一对应 | 图示 | 第 1 步确认环境开始，第 2 步建工作区并改主题是准备段，第 3 步写三页是核心练习，第 4 步检查渲染后看 PNG，第 5 步复盘扩展 | 无 | 标准 | HANDOUT.md | 五步：确认环境 5 分钟；建工作区并改主题 10 分钟；写三页 15 分钟；检查渲染 8 分钟；复盘扩展 7 分钟。1.5 |
| 31 | 完成练习后逐项打勾 | 能独立复现这份检查表，才算真正完成从 0 到 1 | table | 两列表格“检查项、通过标准”，7 行含表头 | 表格 | 左列动作项，右列可观察结果；从上到下覆盖命令、init、check、build、render 与内容达标 | 无 | 紧凑 | HANDOUT 实测 | 六行检查项：命令可用、工作区可初始化、检查通过、构建成功、预览成功、内容达标。1.0 |
| 32 | 今天就跑通第一份小 deck | 无（结语） | closing | 结语页左对齐，宋体大标题，补充句在下方，页脚署名 | 纯文字 | 回扣封面承诺“先跑通、再扩展”，下方一句指出下一步打开 HANDOUT.md | 无 | 舒展 | 无 | 回扣承诺：先跑通、再扩展；指向 HANDOUT.md 与仓库文档。0.5 |

## 时长与结构核算

- 总时长 37.0 分钟，页数 32，上限 36。
- 低密度页 0 页，占比 0%，低于 15% 上限。
- 硬视觉载体 26 页（table 10、cards 8、process 5、image_text 2、chart 1），占内容页 86.7%，高于 40% 下限。
- 纯文字页 4 页（two_column：05、12、15、28），没有连续两页纯文字。
- 所有内容页五列设计字段已填写；没有 `待新增` 版式。
- 每页证据都指向仓库文件、skill 文档或 `.scratch/onboarding/evidence/` 实测输出。

## 后续

- 拆票并构建页面，生成 `assets/demo-preview.png` 并在第 20 页引用。
- 完成后运行 `/deck-review`、写 `HANDOUT.md` 并做干净目录重放。
