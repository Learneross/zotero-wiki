# Example · 完整论文 Ingest 工作流

示例论文：`2024-Liu-FlexibleSpacecraft-KoopmanMPC`（挠性航天器 Koopman-MPC 姿态控制）。展示 `/sci-wiki ingest-paper` 走完 Stage 0-9，体现**产出三态**。

---

## Stage 0 · Intake
**输入**：Zotero 条目 `Liu2024` + PDF；用户方向"挠性航天器姿态控制"；开关：需要数学推导 + 探索创新点 + 交叉链接。
**intake 卡**：citekey=Liu2024, type=control+method, needs=[derivation, cross-link, design-explore]。

## Stage 1 · Reading → 强制 raw
`paper-reader`（调 `aero-sci-reading` 8 Phase + `paper-deep-reading-toolchain`：pdf-reader 读全文 + verify-math 验推导）。
**产出**：`learning/flexible-spacecraft-control/2024-Liu-FlexibleSpacecraft-KoopmanMPC.md`
- 符号首现声明：q(ℝ⁴ 姿态四元数)、ω(ℝ³ body 角速度)、ξ(ℝⁿ 模态坐标)、Â(Koopman 升维矩阵)...
- 公式范式 B：Eq.(12) 后 "其中，Â 为升维线性矩阵..."
- 链接占位（asset 待 Stage 2）

## Stage 6 · Lint（raw 写回后自动）
见 `assets/examples/example-lint-report.md`：2 ERROR（M01 ξ 未声明→已补 / M04 Â 未解释→已补）→ 修复 → 过。

## Stage 2 · Asset Extraction（提议-批准）
`asset-extractor` 探索知识库，发现：
- Koopman lifted dynamics 在库内**首次覆盖** → 提议新建 `asset/models/koopman-lifted-dynamics/`（双触发：特异方法 + 可统一符号表）
- adaptive control 已有 → 不重复，提议 append source 到 `asset/methods/mpc/`

**提议输出给用户**：
```
提议沉淀：
1. [新建] asset/models/koopman-lifted-dynamics/ — 首次覆盖 Koopman 动力学，符号可统一
   理由：≥1 篇核心论文 + 可复用升维范式；与现有 rigid-body-dynamics 差异在 lift 步骤
2. [更新] asset/methods/mpc/ — append Liu2024 为 source（MPC 家族补充 Koopman 变体）
是否批准？（可调整）
```
**用户批准** → 写入。`symbol-normalizer` 同步 `symbol-registry.md`（Â 等新符号）。

## Stage 3 · Cross-linking
`linker` 建立：learning↔{model:koopman-lifted-dynamics, method:mpc, math:lyapunov-stability}；model↔method↔math。

## Stage 4 · Insight（agent 自主）
`insight` 自主发现："Koopman 升维把挠性非线性项转为线性 MPC 可解，但升维基函数选择是性能瓶颈" → 生成 `insight/koopman-basis-selection-tradeoff.md`，**主动展示给用户**。

## Stage 5 · Design（提议-询问）
`design-brainstorm` 评估发现缺口：Liu2024 未处理模态截断误差对 MPC 约束可行性的影响。
**提议**：
```
提议 design：模态截降误差显式约束下的 Koopman-MPC 鲁棒可行域
- Gap：Liu2024 假设截断模态可忽略，未约束可行性
- 数学表达：max truncation error ξ̃ s.t. MPC 约束 (8) 仍可行 → LMI 条件
- 验证计划：挠性航天器 benchmark + vs Liu2024 baseline
- 风险：LMI 可能保守
是否进入 design？（含数学+验证+baseline+风险）
```
**用户确认** → 写 `design/2026-truncation-robust-koopman-mpc.md`（status=brainstorm）。

## Stage 6 · Lint（全产出）
design 过质量门：有数学（LMI）✓ / 有验证 ✓ / 有 baseline ✓ / 有风险 ✓ → WARN 升级条件未触发（仍 brainstorm）。

## Stage 7-8 · Grill & Confirm
新建子目录 `koopman-lifted-dynamics` + 生成 design → 已在 Stage 2/5 交互确认，轻量复核命名。

## Stage 9 · Writeback + Changelog
`wiki-maintainer` 落盘 + 写 `asset/_meta/changelog.md`：
```
2026-06-18 | +model asset/models/koopman-lifted-dynamics | new | 首次覆盖 Koopman 动力学 | Liu2024
2026-06-18 | ~method asset/methods/mpc | append-source | 补 Koopman 变体 | Liu2024
2026-06-18 | +design design/2026-truncation-robust-koopman-mpc | new | 模态截断鲁棒性 | Liu2024
2026-06-18 | +insight insight/koopman-basis-selection-tradeoff | new | 升维基函数权衡 | Liu2024
```
更新 `graph-index.md`。

---

## 产出小结
- ✅ learning raw（强制）：1 篇
- ✅ asset（提议-批准）：1 新建 + 1 更新
- ✅ insight（自主）：1 篇
- ✅ design（提议-询问）：1 篇
- ✅ lint 全过 · changelog 可追溯 · graph 更新

**体现核心**：raw 强制、asset 把关、insight 自主、design 主导、lint 即健康、变更可追溯。
