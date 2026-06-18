# Example · Lint Report

示例：ingest `2024-Liu-FlexibleSpacecraft-KoopmanMPC` 后的增量 lint 输出（`/sci-wiki lint --scope=file`）。

```text
========== LINT REPORT · learning/2024-Liu-FlexibleSpacecraft-KoopmanMPC.md ==========
[LINT-ERROR] M01 variable ξ appears in Eq.(7) but not defined
  → resolution: 补声明 ξ ∈ ℝⁿ 为挠性模态坐标
[LINT-ERROR] M04 Eq.(12) symbol Â not explained in text
  → resolution: 公式后加 "其中，Â 为升维后的 Koopman 线性矩阵"
[LINT-WARN]  M06 J(inertia) conflicts with I(unit) across notes
  → resolution: 已在 symbol-registry 标注，建议统一 J；本文件 I 实指单位阵，加括注
[LINT-WARN]  R08 conclusion "控制效果更好" lacks numerical support
  → resolution: 补数值（如姿态收敛时间 -37% vs LQR）
[LINT-WARN]  L04 this note is currently orphan (no inbound link)
  → resolution: 待 asset 沉淀后自动获得入链
[LINT-INFO]  L10 no asset link yet — suggest propose-asset (Koopman lifted model is novel)
[LINT-INFO]  M10 Lyapunov used but not linked to asset/math — suggest link once asset created

SUMMARY: 2 ERROR (must fix) · 3 WARN · 2 INFO
STATUS: BLOCKED — fix 2 ERROR before Stage 9 writeback
```

## 要点
- ERROR 阻塞 writeback（Stage 8→9）
- WARN 记录但不阻塞
- 每条给 resolution（不止 flag）
- 冷启动：<10 文件时 L04 降为 INFO
