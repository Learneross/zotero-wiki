# Example · Graph Health Report

示例：`/sci-wiki graph-health`（库内 ~25 节点，≥20 启用拓扑分析）。

```text
========== WIKI GRAPH HEALTH ==========
Nodes: 25 | Edges: 41 | Density: 0.137

Connected components: 3
  - Main: 21 nodes (84%)
  - Island-1: 3 nodes (learning/2022-Wang-* + asset/methods/vibration-suppression) — 无入链
  - Island-2: 1 node (insight/modal-truncation-tradeoff) — 孤立

Hub nodes (入链 ≥4):
  - asset/math/lyapunov-stability (in=7)  ★ 核心
  - asset/methods/adaptive-smc (in=5)
  - asset/models/rigid-flexible-spacecraft (in=5)

Coverage gaps (asset 类型未被引用):
  - asset/simulations/smc-benchmark-protocol — 0 引用

Symbol conflicts: 2
  - J(inertia) vs I(unit) across 4 notes → 已记 registry
  - q vs q̂(quaternion convention) across 2 notes → 待统一

Orphan figures: 1 (figures/old-screenshot.png 未引用)

RECOMMENDATIONS:
  1. [L04] Island-1：从相关 learning 补链到 asset/methods/vibration-suppression
  2. [L04] Island-2：insight/modal-truncation-tradeoff 需补 source paper 链接
  3. [L07] 删除或引用 figures/old-screenshot.png
  4. [M06] 统一 q̂ → q 约定（标量在前）

HEALTH SCORE: 72/100 (main component 强，孤岛 2 个需修复)
```

## 要点
- 连通分量/孤岛/枢纽/覆盖缺口/符号冲突/孤立图 全覆盖
- 给可执行 recommendation
- 冷启动：<20 节点时拓扑分析降级为 INFO
