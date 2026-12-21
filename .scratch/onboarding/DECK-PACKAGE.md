## 摘要

32 页，37 分钟，6 章：准备 2，入门 4，工作区 6，主流程 11，高级与参考 6，练习与收尾 3。叙事弧线：为什么学 → 装什么 → 在哪里做 → 怎么做 → 遇到分支去哪 → 动手并带走检查清单。

- 第 1 章（01 到 02）：结论先行，展示 12 页 showcase 成品。
- 第 2 章（03 到 06）：安装 deckkit，接入 skills，区分 User-invoked 与 Model-invoked。
- 第 3 章（07 到 12）：初始化工作区，运行模板 demo，讲解状态文件与产物边界，核对首次 render 产物。
- 第 4 章（13 到 23）：主流程地图、访谈、spec、设计、拆票、构建、claim-first、check、render、review、package。
- 第 5 章（24 到 29）：15 种 slide 类型、入口匝道、deck 桶 22 个 skills、productivity 与 misc 10 个 skills、小 deck 裁剪边界、环境排错表。
- 第 6 章（30 到 32）：45 分钟练习路线、检查清单、收尾行动。

## 证据

- **Before:** 初始工作区模板 `cb21202`
  **After:** `dist/png/slide-01.png` 到 `dist/png/slide-32.png`，总览 `.scratch/onboarding/evidence/final-contact-sheet.png`
- **检查:** `deckkit check . --json` 输出 `{"ok": true, "errors": 0, "warnings": 0, "issues": []}`；已逐页目检最终 PNG，并用修订页联系表核对版式。
- **交付物:** `dist/ppt-skills-quickstart.pptx`、`dist/ppt-skills-quickstart.pdf`、`dist/png/`、32 页 speaker notes、`HANDOUT.md`、`.scratch/onboarding/spec.md` 与逐页 tickets。
- **HANDOUT 验证:** 在干净目录 `/tmp/handout-replay/my-first-deck` 按 HANDOUT 步骤重放，check 返回 0 个 warning，build 与 render 均产出三页文件。

## 交付风险

**Door:** two-way。源文件都在工作区，修改 slides、theme.yaml 或 deck.yaml 后可随时重新 build 与 render。

**Blast Radius:** 内部教学受众。

- `claim` 是 frontmatter 元数据，不渲染到页面上；可见主张由 title 与正文表达，已在 `DESIGN.md` 说明。
- 封面左侧全高强调条来自渲染器默认样式，`title` 页不带页码。
- 字体依赖本机 Songti SC 与 Hiragino Sans GB；换机器渲染时需确认字体可用与嵌入结果。
- 第 13 页步骤 1 与步骤 4 的说明受 16pt、2 行容量限制，命令单独成行；改文案后需重跑 `deckkit check`。

## 复盘候选

- 机械性：`deckkit check` 不校验 table 页是否填写 caption/source，也不校验标题型 slide 的标题是否超过单行意图；可考虑新增检查项。
- 机械性：`step-note-long` 的 5 步 16pt 容量很紧，可在报错信息里给出剩余单位预算，减少反复试写。
- 判断性：`claim` 在 spec 与 DESIGN 中容易出现“要渲染”的误解，建议在 `claim-first/SLIDE-FORMAT.md` 明确写出 claim 只用于检查与评审、不绘制到 slide。
