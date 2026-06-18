# Lint 规则库（执行视角）

本文件是 [[wiki-lint-rules]] 的执行细化，供 `lint-agent` 与 `/sci-wiki lint` 使用。判定依据 [[symbol-system-discipline]]。

---

## 严重性分级

```text
ERROR  正确性/链接完整/数学严谨 → 必须修复方可完成
WARN   质量/复用/创新可信 → 记录待处理
INFO   可优化不阻塞 → 提示
```

---

## 1. 链接与结构 lint

| ID | 检查 | 级别 | resolution |
|----|------|------|-----------|
| L01 | 未解析 `[[link]]` | ERROR | 建议创建目标 or 修正链接 |
| L02 | design 无论文/asset 链接 | ERROR | 要求补充来源 |
| L03 | insight 无来源论文 | ERROR | 要求补 citekey |
| L04 | 孤立 markdown（无入链） | WARN* | 建议从相关笔记加链 |
| L05 | 重复/近似命名 | WARN | 建议合并 or 区分命名 |
| L06 | asset 无 learning 引用 | WARN | 建议补 source paper |
| L07 | figure 未被引用 | WARN | 建议引用 or 删除 |
| L08 | citation 不完整 | WARN | 要求补 DOI/citekey |
| L09 | Zotero 与 wiki 路径不同步 | WARN | 建议跑 zotero-sync |
| L10 | learning 无 asset 链接 | INFO | 提示可沉淀 |

*冷启动：库 <10 文件时降为 INFO（见 [[wiki-lint-rules]] 规则 4）。

---

## 2. 符号与数学 lint

| ID | 检查 | 级别 | resolution |
|----|------|------|-----------|
| M01 | 变量首现未声明含义 | ERROR | 要求补声明 |
| M02 | 变量首现未声明维度 | ERROR | 要求补 ∈ ℝⁿ |
| M03 | 同符号代表不同物理量 | ERROR | 要求消歧/重命名 |
| M04 | 公式符号正文未解释 | ERROR | 要求 where/其中 |
| M05 | 矩阵/向量维度不匹配 | ERROR | 要求核对 |
| M06 | 同物理量跨文件冲突符号 | WARN | 建议归一化映射，记 symbol-registry |
| M07 | 稳定性证明缺假设 | WARN | 要求补假设清单 |
| M08 | Lyapunov 缺正定/导数/收敛结论 | WARN | 要求补全证明要素 |
| M09 | SO(3)/SE(3) 未说明坐标系/误差定义 | WARN | 要求补约定 |
| M10 | 数学工具用但未链接 asset/math | INFO | 建议加链 |

---

## 3. 研究质量 lint

| ID | 检查 | 级别 | resolution |
|----|------|------|-----------|
| R01 | 空洞创新点（无数学表达） | ERROR | 拒绝写入 design |
| R02 | insight 无来源/机制/复用方式 | ERROR | 要求补全 or 删除 |
| R03 | method 无公式或无变量解释 | WARN | 要求补 |
| R04 | model 缺假设条件 | WARN | 要求补 assumptions |
| R05 | scenario 只写背景无工程约束 | WARN | 要求拆解到可选题颗粒度 |
| R06 | simulation 只列图不说明必要性 | WARN | 要求解释每图作用 |
| R07 | 仿真无指标 | WARN | 要求补 metric |
| R08 | 结论只描述现象无数值/机制 | WARN | 要求补数值支撑 |
| R09 | design 无验证计划 | WARN→ERROR* | brainstorm=WARN，立项=ERROR |
| R10 | design 无 baseline | WARN→ERROR* | 同上 |
| R11 | 论文弱点评价泛泛 | INFO | 建议具体化 |

*R09/R10 严格度渐进，见 [[sci-wiki-workflow]]。

---

## 输出格式

```text
[LINT-ERROR] M01 variable J undefined at asset/models/rigid-spacecraft/dynamics.md L23
[LINT-WARN]  R09 design has no validation plan: design/2026-koopman-attitude/idea.md
[LINT-INFO]  L10 learning note has no asset link: learning/2024-Liu-FlexibleSpacecraft-KoopmanMPC.md
```

每行：`[级别]` + 规则 ID + 问题 + 文件:行。

---

## 执行要点

- **可编程检查优先**：L01/L04/L05/L07（链接、孤儿、命名、figure 引用）可用脚本扫；M/R 类需 agent 语义判断。
- **resolution 必给**：不止 flag，给修复建议（Karpathy 改进点）。
- **冷启动友好**：<10 文件时结构类 lint 降级，避免噪声。
- **全库 vs 增量**：写回后增量 lint 本文件 + 受影响链接；`/sci-wiki lint` 全库；`/sci-wiki graph-health` 拓扑分析（≥20 节点）。
