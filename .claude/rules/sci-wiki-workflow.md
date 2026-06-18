# SCI-Wiki 工作流规则（harness 全局约束）

## 核心原则

**本项目是一个 Karpathy 式 LLM 维护的研究知识库：LLM（agent）负责 ingest、抽取、链接、lint、更新；人类负责提供材料、提问题、审方向、批准关键沉淀。所有论文阅读任务必须经 `sci-wiki-builder` skill 结构化处理，按"产出模式三态 + 子目录双触发 + 自动 lint + 受限改旧 + changelog"的约束运行。**

> 本规则是 harness 的全局约束层。具体 9-Stage 执行流程见 `sci-wiki-builder` skill 的 `references/harness.md`；数学严谨性见 [[symbol-system-discipline]]；质量检查见 [[wiki-lint-rules]]。

---

## 触发条件

以下场景**必须**经 `sci-wiki-builder` skill 处理：
- 论文阅读、论文解读、模型分析、方法推导
- 数学证明整理、仿真实验总结
- 创新点 brainstorming、研究设计构建
- 知识沉淀、概念归档、交叉引用、符号统一、可复用方法抽象

---

## 规则 1：产出模式三态（核心交互协议）

不同产出类型有不同的触发与授权模式，**严禁混淆**：

| 产出类型 | 触发模式 | 落地路径 | 授权 |
|---------|---------|---------|------|
| **learning raw 笔记** | **强制**（每篇阅读必出） | `learning/<topic>/YYYY-AuthorKeyword-Problem-Method.md` | agent 直接写 |
| **asset 沉淀**（model/method/math/scenario/simulation） | **提议-批准** | `asset/<type>/<sub>/` | agent 探索评估→提议→**用户批准**→写 |
| **insight** | **agent 自主** | `insight/<sub>/` | agent 自行生成并向用户展示重要发现 |
| **design**（创新设计） | **提议-询问** | `design/<sub>/` | 用户显式要求，或 agent 协同评估后提议+询问理由 |

**asset 提议-批准的具体流程**（关键）：
1. 每次 learning raw 产出后，agent **主动探索知识库**，评估当前内容的知识价值（首次覆盖？特异方法？顶级思路？可复用范式？）
2. 若判定值得沉淀，agent **提出沉淀方案**（建议归入哪个 asset 类型/子目录、与现有条目的关系、是否新建子目录）
3. **用户批准后**，agent 才执行 asset 写入
4. 禁止未经批准直接创建 asset

**Why:** raw 是知识源头必须全量保留；asset 是高价值抽象，错沉淀会造成分类污染与重复，须人把关；insight 是 agent 的认知副产品，自主生成最有活力；design 是研究方向决策，须人主导。

**How to apply:** 每完成一篇 raw，自问"这段内容是否值得抽象为可复用 asset？"——值得则提议，不值得则止于 raw。

---

## 规则 2：asset 子目录动态创建（双触发）

`asset/<type>/` 下一级子目录**不得预先写死**，由 agent 基于实际知识增长动态提议。创建子目录须满足**双触发条件之一**：

1. 出现 **≥3 篇**与某主题相关的论文；**或**
2. 提炼出**可复用的统一符号表**（说明该主题已具备抽象基础）

每次创建子目录，agent 必须说明：
- 创建理由（满足哪个触发条件）
- 归属逻辑（为何归入该 asset 类型）
- 与现有子目录的差异（为何不并入已有目录）
- 是否可能与已有目录合并（合并优先于新建）

**Why:** 过早分目录产生空洞分类；过晚分目录导致单文件臃肿。双触发平衡覆盖度与抽象成熟度。

---

## 规则 3：每次写回自动 lint

任何内容写入知识库（raw / asset / insight / design）后，**立即运行 lint**（[[wiki-lint-rules]]），输出报告。ERROR 必须修复后方可视为完成；WARN 记录待处理；INFO 提示优化。

**Why:** Karpathy LLM Wiki 的核心是"lint 即健康维护"。写回不 lint = 知识库逐步腐化。

---

## 规则 4：修改旧 asset 的权限边界

agent 可对已有 asset 做**增量更新**（新论文作为 source 加入、补充字段、修正笔误），但：

| 操作 | 权限 |
|------|------|
| append source / 补充示例 | ✅ 允许，记 changelog |
| 修正笔误、补声明 | ✅ 允许，记 changelog |
| **结构性修改**（改公式/改假设/改结论） | ⚠️ 须生成 changelog 条目并标 `[MODIFIED]`，重大改动提示用户 |
| **发现矛盾**（新论文与旧 asset 冲突） | ❌ 不自动改 → 升级为 open question 或触发 design |

**Why:** 旧 asset 是已审核的知识资产，agent 不可擅自推翻；矛盾是创新来源，应转入 design 而非掩盖。

---

## 规则 5：全程 changelog 可追溯

`asset/_meta/changelog.md` 记录所有结构性变更：新增 asset、合并重复、修改公式/假设、矛盾处理。每条含时间、文件、变更类型、理由、触发论文。

**Why:** 知识库是演化的，可追溯的变更史让信任可审计，也支撑 GitHub 托管的版本价值。

---

## 规则 6：写作严谨性全局约束

所有产出必须遵守 [[symbol-system-discipline]]（符号声明 + 论文范式 + 两级 registry）。这是非可选的硬约束。

---

## 与其他规则 / skill 的配合

| 规则 / skill | 配合方式 |
|--------------|----------|
| [[symbol-system-discipline]] | 数学严谨性约束（规则 6 的具体规范） |
| [[wiki-lint-rules]] | 规则 3/4 的检查机制 |
| `sci-wiki-builder` skill | 本规则的全局约束由 skill 的 9-Stage harness 落地执行 |
| `aero-sci-reading` skill | 论文阅读方法论；其 8 Phase 输出 → 本 skill 的 ingest 输入 |
| [[paper-reading-source-priority]] | 保障材料来源（本地 Zotero 优先） |

---

## 适用范围

- **项目级生效**：`E:\zotero-wiki`
- **覆盖**：全部论文阅读、知识沉淀、创新设计任务
- **核心精神**：LLM 维护、人类把关、raw 全量、asset 审批、insight 自主、design 主导、lint 即健康、变更可追溯
