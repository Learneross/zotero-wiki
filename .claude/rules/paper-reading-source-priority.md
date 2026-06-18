# 论文阅读来源优先级规则

## 核心原则

**论文阅读任务优先使用本地 Zotero 文献库（beaver-zotero MCP），本地检索不足时再用全局相关 skill 与 MCP 进行网络调研和目标文献收集，收集到的高价值文献回流入库并沉淀为结构化知识，形成"本地优先 → 网络补充 → 入库沉淀"的闭环。**

> 本规则管"**从哪读 / 怎么收集 / 往哪沉淀**"。至于"**用什么工具深入读 PDF/图表/公式**"，见姊妹规则 [[paper-deep-reading-toolchain]]；"**怎么结构化读**"，见 `aero-sci-reading` skill。

---

## 触发条件

以下场景**强制触发**本规则：

- 用户要求阅读、分析、综述某篇论文或某个主题的文献
- 用户上传论文后追问"有没有相关的""我之前读过类似的吗""帮我找几篇"
- 论文阅读类 skill（如 `aero-sci-reading`）被触发，需要获取或补充文献材料时
- 用户要求写 related work、文献综述、引用查找

---

## 执行规则

### 规则 1：任何论文阅读任务，先查本地 Zotero

接到论文阅读任务，**第一步必须用 beaver-zotero MCP 检索本地文献库**，确认本地是否已有目标文献或相关文献，再决定是否网络调研。

| 场景 | 使用工具 |
|------|----------|
| 探索性发现（按主题找相关文献） | `search_by_topic` |
| 已知引用（按作者/标题/期刊精确查找） | `search_by_metadata` |
| 验证论文具体发现或方法（不能只靠 metadata） | `read_attachment` |
| 了解库结构（分类、标签、条目） | `list_collections` / `list_tags` / `list_items` |
| 结果不足时翻页 | 通过 `offset` 分页继续检索 |

**禁止行为**：
- ❌ 跳过本地检索，直接网络搜索
- ❌ 仅凭 metadata 判断论文内容，不读附件就下结论
- ❌ 用户本地可能有相关文献，却不查就说"没有"

**Why:** 用户的 Zotero 库是经过筛选、标注、组织的权威来源。优先复用本地文献能避免重复劳动，减少网络调研的不确定性与信息遗漏。

**How to apply:** 接到任务先问"本地 Zotero 有没有目标或相关文献？"——先用 `search_by_topic` 或 `search_by_metadata` 检索，命中则优先基于本地材料阅读（配合 `read_attachment` 读全文）。

---

### 规则 2：本地不足时，网络调研与文献收集

本地检索无果、不充分，或用户明确需要本地之外的文献时，按任务性质选择工具：

| 目的 | 优先使用 |
|------|----------|
| 按 ID 获取 arXiv 论文 | `fetch-arxiv-paper` skill |
| 学术文献关键词/高级搜索、作者信息 | `google-scholar` MCP（`search_google_scholar_key_words` / `_advanced` / `get_author_info`） |
| 通用高质量网络搜索 | `web-search-prime` MCP |
| 抓取指定 URL 网页内容 | `web-reader` MCP |
| 深度、多源、可核查的调研报告 | `deep-research` skill |
| 调研方法论支撑 | `research` / `research-survey` / `research-with-mcp` skill |
| 访问需交互的学术站点（登录/动态页） | `browse`(gstack) skill 或 `playwright` MCP |

调研纪律：
- 网络调研结果必须**标注来源**（URL、作者-年份、citation_key），禁止编造引用
- 调研获取的 PDF 用 `pdf-reader` MCP 读全文后再分析，不要只看摘要
- 多源交叉验证重要结论，不轻信单一来源

**Why:** 本地库覆盖有限，网络调研能补充最新或本地未收录的文献；但调研结果质量参差，须可溯源、可核查。

**How to apply:** 本地检索确认不足后，已知 arXiv ID 用 `fetch-arxiv-paper`，开放式学术调研用 `google-scholar` + `deep-research`，结果带来源标注。

---

### 规则 3：高价值文献回流入库

网络调研中发现的对用户研究有价值的文献，主动建议（或直接调用）`add-to-zotero` skill 纳入本地库，并补全元数据（作者、年份、期刊、标签、所属分类），使下次阅读任务能直接从本地命中。

**Why:** 调研成果不沉淀就会丢失。回流入库让本地库持续增值，形成"越用越准"的飞轮。

**How to apply:** 调研结束后，对判定为高价值的文献提示"是否加入 Zotero"或直接 `add-to-zotero`。

---

### 规则 4：知识沉淀为结构化产出

阅读与分析完成后，按用户需求沉淀知识（承接 `aero-sci-reading` skill 的 Phase 7 终稿）：

| 沉淀目标 | 使用工具 |
|----------|----------|
| Notion 结构化阅读笔记（对接 `aero-sci-reading` 的 final-note 模板） | `notion` MCP |
| 写入本项目 wiki（zotero-wiki） | `llm-wiki-builder` skill / 直接编辑 vault 内 .md |
| Word 笔记/汇报材料 | `word-document-server` MCP |
| 论文/报告写作 | `write-paper` / `technical-report-method-writing` / `sci-latex-builder` skill |

**Why:** 阅读的终点不是"读懂"，而是"沉淀为可复用的知识资产"。本项目是 Obsidian + Zotero 的 wiki vault，沉淀应落到 vault 或 Notion，而非散落在对话里。

**How to apply:** 询问用户希望的沉淀形式（Notion 笔记 / wiki 页面 / Word 文档），再用对应工具产出。

---

## 闭环工作流

```text
论文阅读任务
    ↓
[规则1] 先查本地 Zotero（beaver-zotero MCP）
    ↓ 本地命中？
   是 → read_attachment 读全文
   否 ↓
[规则2] 网络调研与文献收集（fetch-arxiv-paper / google-scholar / deep-research 等）
    ↓
[规则3] 高价值文献回流入库（add-to-zotero）
    ↓
进入深度阅读 → 见 [[paper-deep-reading-toolchain]] + aero-sci-reading skill
    ↓
[规则4] 知识沉淀（notion / llm-wiki-builder / word-document-server / write-paper）
```

---

## 与其他规则 / skill 的配合

| 规则 / skill | 配合方式 |
|--------------|----------|
| `paper-deep-reading-toolchain` 规则（姊妹） | 本规则管"从哪读/收集/沉淀"，姊妹规则管"用什么工具深入读 PDF/图表/公式" |
| `aero-sci-reading` skill | 本规则保障"材料来源"，该 skill 决定"怎么结构化读" |
| beaver-zotero MCP instructions | 本规则是项目级优先级声明，MCP instructions 给出具体工具用法与引用格式 |
| `add-to-zotero` skill | 规则 3 的执行工具 |
| 全局 `best-practice-research` 规则 | 网络调研环节的方法论参考 |
| 全局 `task-execution-discipline` 规则 3 | 不确定文献是否存在时先检索（本地）再下结论，禁止拍脑袋 |

---

## 适用范围

- **项目级生效**：`E:\zotero-wiki`
- **覆盖任务**：所有论文阅读、文献综述、引用查找、related work 写作、阅读笔记沉淀
- **优先级**：与其他来源选择冲突时，本地 Zotero 优先
- **核心精神**：本地优先、网络补充、调研沉淀——让用户的文献库越用越厚、越用越准
