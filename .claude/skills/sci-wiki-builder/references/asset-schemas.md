# Asset Schemas · 8 类字段定义

每类的完整模板在 `assets/templates/`。字段标注 **必填** / 选填。所有含数学的字段须遵守 [[symbol-system-discipline]]。

---

## 1. model（`asset/models/<sub>/`）

```
Model Name ** | Source Papers ** | Applicable Scenario
State Variables ** | Input Variables ** | Disturbance Terms | Coordinate Frames **
Assumptions ** | Continuous-time Form ** | Discrete-time Form | Linearized Form
Parameter Table | Symbol Table ** | Physical Interpretation **
Relation to Other Models | Reusable Components | Limitations
Potential Interfaces for Innovation
Linked: Methods / Math / Scenarios / Simulations
Lint Checklist
```

---

## 2. method（`asset/methods/<sub>/`）

```
Method Name ** | Method Family ** | Source Papers ** | Problem Setting **
Inputs and Outputs ** | Mathematical Principle ** | Core Equations **
Symbol Table ** | Algorithmic Pipeline ** | Paper-level Derivation **
Stability/Convergence Analysis ** | Required Assumptions **
Computational Complexity | Simulation Verification | Typical Baselines
Strengths | Limitations | Transferability | Possible Combinations
Linked: Models / Math / Scenarios / Simulations
Lint Checklist
```

> 稳定性分析须给：candidate→正定→导数→交叉项→不确定上界→控制律抵消→半负定/负定→Barbalat/LaSalle→结论类型。

---

## 3. math（`asset/math/<sub>/`）

```
Math Item Name ** | Type ** (theorem|lemma|identity|proof-pattern|geometric-structure|inequality)
Source Papers ** | Formal Statement ** | Symbols and Dimensions ** | Assumptions **
Proof Sketch ** | Full Derivation | How It Is Used in Papers
Typical Application (control/dynamics/estimation) | Common Misuse
Connection: Models / Methods / Simulations
Reusable Writing Pattern ** | Related Theorems/Lemmas
Lint Checklist
```

**Lyapunov 类额外必填**：candidate 选取 / 正定性 / 导数计算 / 交叉项处理 / 不确定项上界 / 控制律抵消 / 半负定-负定 / Barbalat-LaSalle / 稳定性结论类型 / 论文表达流程。

**SO(3)/SE(3) 类额外必填**：群元素 / 李代数 / hat-vee / 指数映射 / 对数映射 / 旋转误差定义 / 姿态误差函数 / 与四元数-欧拉角-旋转矩阵关系 / 典型使用方式 / 符号冲突解释。

---

## 4. scenario（`asset/scenarios/<sub>/`）

```
Scenario Name ** | Engineering Background ** | Mission Objective ** | Research Object **
System Components | Actuators | Sensors | External Disturbances | Fault Conditions | Constraints **
Typical Models | Typical Methods | Relevant Math Tools | Simulation Setup | Evaluation Metrics
Representative Papers ** | Open Problems | Possible Research Extensions
Linked: Models / Methods / Math / Simulations
Lint Checklist
```

> 禁止空泛（如"本文研究姿态控制"）。须拆解到可用于选题/引言/实验设计的颗粒度（R05）。

---

## 5. simulation（`asset/simulations/<sub>/`）

```
Applicable Scenario ** | Simulation Objective **
Parameter Tables ** | Initial Conditions ** | Disturbance Settings
Controller/Estimator Parameters | Baseline Selection Rules ** | Fair Comparison Requirements **
Figure Checklist ** | Metric Checklist ** | Result Analysis Template
Common Reviewer Concerns | Minimal Acceptable Setup | High-quality Setup
Linked: Papers / Models / Methods / Math / Scenarios
Lint Checklist
```

> 控制类研究 Figure Checklist 至少含：姿态参数收敛时序 / 角速度响应 / 控制力矩 / 姿态误差范数 / 角速度误差范数 /（振动）模态坐标与速度 / 柔性末端位移 / 控制能耗 / 扰动估计误差 / 执行器饱和 / 鲁棒性分析。每图须说明必要性（R06）。

---

## 6. learning（`learning/<topic>/`）· 强制

```
Bibliographic Info ** | Zotero Link | DOI/arXiv/URL | Citation Key **
Research Problem ** | Motivation ** | Scenario | Model | Method | Math Tools
Simulation Setup | Results ** | Strengths | Weaknesses | Reusable Knowledge
Potential Innovation Triggers
Links: models / methods / math / scenarios / simulations / design / insight
Open Questions | Lint Checklist
```

> 命名 `YYYY-AuthorKeyword-Problem-Method.md`。每篇必出。

---

## 7. design（`design/<sub>/`）· 提议-询问

```
Problem ** | Gap ** | Evidence from Papers **
Core Idea ** | Mathematical Formulation ** | Algorithmic Pipeline **
Theoretical Claim | Required Proof | Validation Plan ** | Baseline Plan **
Simulation Protocol | Expected Contribution | Contribution Boundary
Risks and Failure Modes **
Related Notes | Linked: Papers / Models / Methods / Math / Scenarios / Simulations
Lint Checklist
```

> 无数学表达 → ERROR（R01）。缺验证计划/baseline → WARN（立项升 ERROR）。

---

## 8. insight（`insight/<sub>/`）· agent 自主

```
Insight Statement ** | Source Paper ** | Why It Matters **
Technical Mechanism ** | Mathematical Explanation | Reusable Pattern **
Possible Research Extension
Related: Models / Methods / Math / Scenarios / Simulations
Lint Links **
```

> 必须来自具体论文/公式/实验/证明/缺口。必须链接 ≥1 learning（R02）。

---

## 公共要求

- 所有 `**` 必填字段缺失 → 对应 lint 规则
- 所有数学字段 → 符号首现声明（M01/M02）
- 所有 asset → frontmatter `links:` 块（见 `ontology.md`）
- 所有 learning/design → `citekey` 必填
