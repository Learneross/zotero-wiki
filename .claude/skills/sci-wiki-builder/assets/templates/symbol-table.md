---
type: symbol-table
topic: ""          # 主题，如 lyapunov-stability
created: 2026-06-18
updated: 2026-06-18
---

# Symbol Table · {{topic}}

本主题局部符号表。全局高频/冲突符号见 `asset/_meta/symbol-registry.md`。

| 符号 | 含义 | 维度 | 坐标系 | 单位 | 原论文符号 | wiki 推荐 | 来源 citekey |
|------|------|------|--------|------|-----------|----------|-------------|
| q | 姿态四元数 | ℝ⁴ | — | — | q | q | Liu2024 |
| ω | 本体系角速度 | ℝ³ | body | rad/s | ω | ω | Liu2024 |
| J | 惯量矩阵 | ℝ³ˣ³ | body | kg·m² | I | J | Liu2024 |

## 映射说明（original → normalized）
- 原 I（惯量）→ wiki J（避免与单位阵冲突）

## 冲突记录
- （同物理量不同符号 / 同符号不同物理量，附 resolution）
