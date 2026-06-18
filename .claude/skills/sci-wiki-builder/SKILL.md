---
name: sci-wiki-builder
description: Use when doing any aerospace SCI paper reading, model/method/math distillation, simulation-protocol building, innovation-design brainstorming, or knowledge-base maintenance in the zotero-wiki vault. Covers ingesting papers into learning/ raw notes, proposing asset sedimentation (models/methods/math/scenarios/simulations) for user approval, self-generating insights, proposing designs with math+validation, normalizing symbols, running three-dimensional lint (link/symbol/research-quality), and maintaining wiki graph health. Trigger whenever the user reads or analyzes an aerospace/control/dynamics paper, asks to distill reusable models/methods/math, brainstorm innovations, build simulation protocols, unify symbols, or lint the knowledge base — even without explicitly invoking the skill.
---

# SCI-Wiki-Builder

## Overview

本 skill 把 `zotero-wiki` 作为一个 **Karpathy 式 LLM 维护的研究知识库**来运营：agent 负责 ingest、抽取、链接、lint、更新；人类负责提供材料、审方向、批准关键沉淀。每次论文阅读/解读/推导/仿真总结/创新 brainstorming，都经本 skill 结构化处理。

**不是模板填空，而是可持续演化的知识生产系统。**

## 产出模式三态（核心交互协议 · 详见图 [[sci-wiki-workflow]]）

| 产出 | 触发 | 授权 |
|------|------|------|
| `learning/` raw 笔记 | **强制**（每篇必出） | agent 直接写 |
| `asset/*` 沉淀 | **提议-批准** | agent 探索评估→提议→用户批准→写 |
| `insight/` | **agent 自主** | agent 生成并展示 |
| `design/` 创新设计 | **提议-询问** | 用户要求 或 agent 协同提议 |

## Harness（9 Stage · 详见 `references/harness.md`）

```
Stage 0 Intake → 1 Reading → 2 Asset Extraction(提议-批准)
  → 3 Cross-linking → 4 Insight(自主) → 5 Design(提议-询问)
  → 6 Lint → 7 Grill(轻量确认) → 8 Confirm → 9 Writeback+Changelog
```

## Commands（12 · 详见 `references/commands.md`）

```
/sci-wiki init              初始化骨架 + _meta
/sci-wiki ingest-paper      完整 Stage 0-9（主入口）
/sci-wiki read-paper        仅 Stage 1 → learning raw
/sci-wiki extract-assets    Stage 2 提议-批准（--type=model|method|math|scenario|simulation）
/sci-wiki link              Stage 3 交叉链接
/sci-wiki lint              Stage 6 三维 lint
/sci-wiki propose-asset     探索知识库 + 提议沉淀方案
/sci-wiki brainstorm-design design 提议-询问
/sci-wiki extract-insight   insight 自主抽取并展示
/sci-wiki build-symbol-table 构建/更新符号表 + registry
/sci-wiki graph-health      知识图谱健康报告
/sci-wiki changelog         生成/查看变更日志
```

## Agents（8 · 详见 `references/agents.md`）

`paper-reader` · `asset-extractor`(按 type 分支) · `symbol-normalizer` · `linker` · `lint` · `insight` · `design-brainstorm` · `wiki-maintainer`

## Lint（三维 · 详见 `references/lint-rules.md` + [[wiki-lint-rules]]）

链接结构 · 符号数学 · 研究质量 → ERROR / WARN / INFO 三级，写回自动运行，给 resolution 不止 flag。

## Ontology（详见 `references/ontology.md`）

```
asset/{models,methods,math,scenarios,simulations,_meta} · learning/ · design/ · insight/ · docs/ · figures/
```
子目录**双触发**动态创建（≥3 篇相关论文 OR 可复用统一符号表）。

## Asset Schemas（8 类字段 · 详见 `references/asset-schemas.md`）

model / method / math / scenario / simulation / learning / design / insight —— 每类完整字段定义 + 模板在 `assets/templates/`。

## 全局约束（harness rules · 必须遵守）

- [[symbol-system-discipline]] — 符号首现声明、论文范式、两级 registry
- [[sci-wiki-workflow]] — 产出三态、双触发、自动 lint、改旧权限、changelog
- [[wiki-lint-rules]] — 三维 lint 判定标准

## 与姊妹体系联动

- `aero-sci-reading` skill 的 8 Phase 输出 → 本 skill 的 ingest 输入
- [[paper-reading-source-priority]] / [[paper-deep-reading-toolchain]] — 来源与深度解析

## 何时读哪个 reference

| 场景 | 读 |
|------|-----|
| 执行完整论文 ingest | `references/harness.md` |
| 写/查 asset 字段 | `references/asset-schemas.md` + `assets/templates/` |
| 跑 lint / 排查报错 | `references/lint-rules.md` |
| 决定目录/命名/链接 | `references/ontology.md` |
| 用 command / 派 agent | `references/commands.md` / `references/agents.md` |
| 看完整示例 | `examples/paper-reading-workflow.md` |

## 核心精神

LLM 维护、人类把关 · raw 全量 · asset 审批 · insight 自主 · design 主导 · lint 即健康 · 变更可追溯。
