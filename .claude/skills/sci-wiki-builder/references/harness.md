# Harness · 9-Stage 执行流程

本 skill 的标准 harness。支持多 agent 协同、command 调用、lint 回路、用户确认。全局约束见 [[sci-wiki-workflow]]，lint 标准见 [[wiki-lint-rules]]。

---

## Stage 0 · Intake

**输入**（按可用项收集，不假设缺失项）：
论文 PDF / Zotero 条目 / 标题 / DOI / BibTeX / Citation Key；用户研究方向与当前关注问题；开关项：是否需要数学推导、创新 brainstorming、仿真设计、SCI 写作素材、交叉链接、生成 design、生成 insight。

**输出**：intake 卡片（写入会话上下文，不落盘）。

**Agent**：`paper-reader`（主控）。

---

## Stage 1 · Source-grounded Paper Reading → 强制产出 learning raw

**目标**：结构化读懂论文，产出 `learning/` raw 笔记（**强制**，每篇必出）。

**流程**：优先调用 `aero-sci-reading` skill 的 8 Phase；来源遵循 [[paper-reading-source-priority]]（本地 Zotero 优先）；深度解析遵循 [[paper-deep-reading-toolchain]]（pdf-reader / zai / verify-math）。

**输出**：`learning/<topic>/YYYY-AuthorKeyword-Problem-Method.md`，字段见 `references/asset-schemas.md` §learning。必须含 Zotero citekey、符号声明（[[symbol-system-discipline]]）。

**Agent**：`paper-reader`。

**写回后**：自动跑 Stage 6 lint（仅对此文件）。

---

## Stage 2 · Asset Extraction（提议-批准 · 非强制）

**目标**：评估 raw 内容是否值得抽象为可复用 asset。

**流程（提议-批准，不可跳过）**：
1. `asset-extractor` 探索知识库，评估知识价值（首次覆盖？特异方法？顶级思路？可复用范式？）
2. 若值得：**提出沉淀方案**——建议归入哪个 asset 类型、子目录（双触发判定，见 `ontology.md`）、与现有条目关系、是否新建子目录、理由
3. **等待用户批准**
4. 批准后写入 `asset/<type>/<sub>/`，字段见 `asset-schemas.md`
5. 若新内容与旧 asset 冲突 → 不自动改，升级为 open question 或转 Stage 5

**Agent**：`asset-extractor`（按 `--type` 分支）+ `symbol-normalizer`（符号统一）。

**关键**：未经用户批准，**禁止**创建 asset。

---

## Stage 3 · Cross-linking

**目标**：建立知识图谱双链。

**链接类型**：Paper↔{Model,Method,Math,Scenario,Simulation}；Model↔{Math,Method}；Method↔{Math,Simulation}；Scenario↔{Model,Method,Simulation}；Insight↔{Paper,Asset}；Design↔{Paper,Model,Method,Math,Scenario,Simulation}。

**实现**：`[[wikilink]]` + frontmatter `links:` 块 + Zotero citekey。规范见 `ontology.md`。

**Agent**：`linker`。

---

## Stage 4 · Insight Extraction（agent 自主 · 非强制）

**目标**：捕获阅读中涌现的可复用知识点/范式。

**触发**（agent 自行判断）：公式/证明范式有复用价值；模型假设影响方法适用性；仿真设计值得迁移；审稿风险值得记录；场景描述可用于引言；方法组合有启发性；负面结果/limitation 有研究价值。

**输出**：`insight/<sub>/`，agent **自行生成并向用户展示**重要发现。字段见 `asset-schemas.md` §insight。必须链接到至少一个 learning 笔记。

**Agent**：`insight`（自主触发，无需批准）。

---

## Stage 5 · Design Brainstorming（提议-询问 · 非强制）

**目标**：捕获可落地的创新设计。

**触发**：用户**显式要求**；或 agent 协同已有知识沉淀评估后发现互补/冲突/缺口/可组合机制/可迁移方法/可验证改造空间时，**给出 design 的理由与必要性并提出询问**。

**design 必须通过质量门**（[[wiki-lint-rules]]）：
- 有明确问题 + 现有缺口
- **有数学表达**（否则 ERROR）
- 有可实现算法 + 仿真验证路径 + baseline
- 有失败风险与贡献边界

**输出**：`design/<sub>/`，字段见 `asset-schemas.md` §design。

**Agent**：`design-brainstorm`（含审稿视角）。

**严格度**：brainstorm 阶段缺验证计划/baseline = WARN；正式立项升 ERROR。

---

## Stage 6 · Lint

**目标**：三维质量门禁。

**流程**：`lint` agent 对本次产出（及可选全库）运行三类检查（链接/符号数学/研究质量），按 ERROR/WARN/INFO 分级，给 resolution 建议。标准见 `references/lint-rules.md` + [[wiki-lint-rules]]。

**规则**：ERROR 必须修复方可完成；WARN 记录；INFO 提示。冷启动阈值见 [[wiki-lint-rules]] 规则 4。

**Agent**：`lint`。

---

## Stage 7 · Grill（轻量确认）

**目标**：重大决策前向用户确认，避免误写。

**触发全量 Grill**：新建 asset 子目录、结构性修改旧 asset、生成 design、合并重复条目。
**轻量（默认）**：仅确认产出路径与命名。

**Agent**：主控交互。

---

## Stage 8 · Confirmation & Refinement

据 Stage 7 用户反馈修订。ERROR 未清不得进入 Stage 9。

---

## Stage 9 · Writeback + Changelog

**写回**：落盘全部 approved 产出。
**Changelog**：结构性变更（新建 asset / 合并 / 改公式假设 / 矛盾处理）写入 `asset/_meta/changelog.md`，含时间、文件、变更类型、理由、触发论文。
**Graph**：更新 `asset/_meta/graph-index.md`（可选，由 `wiki-maintainer` 维护）。

**Agent**：`wiki-maintainer`。

---

## Stage 速查

| Stage | 产出 | 模式 | 主 Agent |
|-------|------|------|----------|
| 0 Intake | intake 卡 | — | paper-reader |
| 1 Reading | learning raw | **强制** | paper-reader |
| 2 Asset | asset/* | **提议-批准** | asset-extractor |
| 3 Link | 双链 | 自动 | linker |
| 4 Insight | insight/* | **自主** | insight |
| 5 Design | design/* | **提议-询问** | design-brainstorm |
| 6 Lint | 报告 | 自动 | lint |
| 7 Grill | 确认 | 交互 | 主控 |
| 8 Confirm | 修订 | 交互 | 主控 |
| 9 Writeback | 落盘+changelog | 自动 | wiki-maintainer |
