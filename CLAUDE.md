# zotero-wiki · 研究知识库

本项目是一个 **Karpathy 式 LLM 维护的航空航天研究知识库**：LLM 负责 ingest、抽取、链接、lint、更新；人类负责提供材料、提问题、审方向、批准关键沉淀。基于 Obsidian vault + Zotero 文献库，服务 SCI 论文阅读、模型/方法/数学沉淀、创新设计与论文写作。

## 知识架构（一级 Ontology）

```
zotero-wiki/
├── asset/            可复用知识资产（提议-批准沉淀）
│   ├── models/       动力学系统刻画模型
│   ├── methods/      控制/滤波/优化/学习等方法论
│   ├── math/         定理/引理/证明范式/几何结构（Lyapunov、SO(3)/SE(3)...）
│   ├── scenarios/    研究场景/工程背景/任务设定
│   ├── simulations/  仿真实验最佳实践（参数/baseline/图表/指标范式）
│   └── _meta/        符号注册表 + graph 索引 + changelog（全局可发现）
├── learning/         论文 raw 阅读笔记（每篇强制产出）
├── design/           触发式创新设计（提议-询问）
├── insight/          触发式知识点/范式沉淀（agent 自主）
├── docs/             外部规范、会议/期刊要求、补充资料
├── figures/          图表/框图/机制图素材
└── .claude/
    ├── rules/        全局约束（harness）
    └── skills/       sci-wiki-builder + aero-sci-reading
```

> asset/design/insight 下二级子目录**动态创建**（双触发：≥3 篇相关论文 OR 可复用统一符号表），不预先写死。

## 全局规则（harness · 必须遵守）

| 规则 | 作用 |
|------|------|
| [`symbol-system-discipline`](.claude/rules/symbol-system-discipline.md) | 符号首现声明、论文范式 A/B、两级符号 registry |
| [`sci-wiki-workflow`](.claude/rules/sci-wiki-workflow.md) | 产出三态（raw 强制 / asset 提议-批准 / insight 自主 / design 提议-询问）、子目录双触发、自动 lint、改旧权限、changelog |
| [`wiki-lint-rules`](.claude/rules/wiki-lint-rules.md) | 三维 lint（链接/符号数学/研究质量）+ ERROR/WARN/INFO 分级 |
| [`paper-reading-source-priority`](.claude/rules/paper-reading-source-priority.md) | 论文来源：本地 Zotero 优先 → 网络调研 → 入库 |
| [`paper-deep-reading-toolchain`](.claude/rules/paper-deep-reading-toolchain.md) | 深度阅读工具链（PDF/图表/公式/方法） |

## Skills

| Skill | 作用 |
|-------|------|
| `sci-wiki-builder` | 知识库构建主 skill：9-Stage harness、12 commands、8 agents、lint、模板 |
| `aero-sci-reading` | 航空航天论文阅读方法论（8 层框架 / 6 模式 / 8 Phase） |

## 工作流总览

```
论文（Zotero/PDF）
  → [paper-reading-source-priority] 本地优先获取材料
  → [aero-sci-reading] 8 Phase 结构化阅读
  → [sci-wiki-builder] ingest → 强制产出 learning raw
  → agent 探索知识库 → 提议 asset 沉淀 → 用户批准
  → insight agent 自主生成 → design 提议-询问
  → 自动 lint（三维）→ changelog 写回
  → [paper-deep-reading-toolchain] 深度解析（PDF/图表/公式/方法）
```

## 全局要求（适用于所有 .md）

1. **符号首现必声明**：含义 + 维度 + 坐标系 + 单位 + 来源（见 symbol-system-discipline）
2. **公式遵循论文范式** A（先定义后公式）/ B（公式后 where/其中）
3. **链接用 `[[wikilink]]`** + frontmatter `links:` 块 + Zotero citekey
4. **每次写回自动 lint**，ERROR 必修复
5. **中文笔记主体 + 英文符号/术语/公式**

## 变更可追溯

所有结构性变更记入 `asset/_meta/changelog.md`，支撑 GitHub 版本托管。
