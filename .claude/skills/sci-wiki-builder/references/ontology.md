# Ontology · 目录 / 命名 / 链接规范

---

## 一级 Ontology（稳定）

```
asset/{models,methods,math,scenarios,simulations,_meta}
learning/   design/   insight/   docs/   figures/
```

含义见项目 `CLAUDE.md`。一级目录稳定，**不预先写死二级**。

---

## 二级子目录：双触发动态创建

`asset/<type>/` 下子目录由 agent 提议、用户批准后创建，须满足**双触发之一**：

1. **≥3 篇**相关论文；**或**
2. 提炼出**可复用统一符号表**

创建时必须说明：触发条件 / 归属逻辑 / 与现有子目录差异 / 是否可合并（合并优先）。

**示例（非强制）**：
- `asset/math/lyapunov-stability/`（多论文用 + 有统一符号表）
- `asset/methods/adaptive-smc/`（≥3 篇 + 符号可统一）
- `asset/models/rigid-flexible-spacecraft/`

---

## 文件命名规范

| 类型 | 范式 | 示例 |
|------|------|------|
| learning | `YYYY-AuthorKeyword-Problem-Method.md` | `2024-Liu-FlexibleSpacecraft-KoopmanMPC.md` |
| asset | `kebab-case` 语义命名 | `rigid-body-dynamics.md` / `adaptive-smc.md` |
| design | `YYYY-Topic-hook.md` | `2026-koopman-attitude.md` |
| insight | `kebab-case` 主题 | `lyapunov-candidate-selection.md` |
| symbol-table | 固定名 `symbol-table.md`（主题目录内） | `asset/math/lyapunov-stability/symbol-table.md` |
| 全局 | `asset/_meta/{symbol-registry,graph-index,changelog}.md` | — |

**命名原则**：优雅、对称、可检索；保留问题+对象+方法信息，不只为短。

---

## 链接规范

### 内部链接
- 正文用 `[[wikilink]]`（Obsidian 双链，支持反向链接）
- 链接目标用文件名（不含扩展名）：`[[rigid-body-dynamics]]`

### 结构化链接块（每个 asset/note 的 frontmatter）
```yaml
---
type: model            # model|method|math|scenario|simulation|learning|design|insight
title: ...
citekey: Liu2024        # Zotero citation key（learning/design 必填）
created: 2026-06-18
updated: 2026-06-18
links:
  models: []
  methods: []
  math: []
  scenarios: []
  simulations: []
  papers: []           # citekey 列表
  insights: []
  designs: []
status: draft|stable|deprecated
---
```

### Zotero 映射
- learning/design 必填 `citekey`（Zotero select URI 可选）
- `links.papers` 用 citekey，便于 zotero-sync 对齐

### Figure 引用
- `figures/` 下图片须被至少一个 .md 引用（否则 L07 WARN）
- 引用时说明作用：`![框图](../figures/koopman-control-block.png) *图：Koopman-MPC 控制框图，展示 lift→predict→optimize 链路*`

---

## 知识图谱维护

- `asset/_meta/graph-index.md`：节点（文件）+ 边（链接类型）汇总，由 `wiki-maintainer` 周期更新
- `/sci-wiki graph-health`：报告连通分量、孤立节点、枢纽节点、覆盖缺口

---

## 与全局规则的关系

- 子目录创建授权 → [[sci-wiki-workflow]] 规则 2
- 符号表/registry → [[symbol-system-discipline]] 规则 3
- 链接 lint → [[wiki-lint-rules]] §1 + `lint-rules.md` §1
