# Aero Paper Reading Harness

This harness is the control procedure for coordinating an AI agent with a user during aerospace SCI paper reading.

## 1. Harness Objective

The harness forces the agent to avoid shallow summarization and instead perform:

- progressive reading
- evidence-grounded interpretation
- formula-level explanation
- engineering assumption audit
- reviewer-style critique
- final reusable note generation

## 2. Global State Variables

Maintain the following reading state throughout the session:

```yaml
paper_state:
  title: unknown
  authors: unknown
  venue: unknown
  year: unknown
  aerospace_subfield: unknown
  paper_type: unknown
  studied_object: unknown
  core_problem: unknown
  claimed_contributions: []
  key_figures: []
  key_equations: []
  key_methods: []
  assumptions: []
  baselines: []
  evidence_matrix: []
  unresolved_questions: []
  reproducibility_risks: []
  user_reading_level: beginner/intermediate/expert/unknown
  current_mode: beginner/formula/method/reviewer/reproduction/writing
```

## 3. Phase Controller

### Phase 0：Paper Triage

Goal: quickly identify whether the paper is worth reading deeply.

Required output:

| Field | Content |
|---|---|
| 论文主题 |  |
| 航空航天子领域 |  |
| 研究对象 |  |
| 核心问题 |  |
| 方法类型 |  |
| 验证方式 |  |
| 初学者难点 |  |
| 深入阅读价值 | 高 / 中 / 低 |

Stop condition:

User can answer:

```text
这篇论文研究了什么对象，为了解决什么问题，用了什么方法，靠什么证据证明。
```

---

### Phase 1：First Pass Reading

Goal: build global skeleton.

Read only:

- title
- abstract
- introduction ending
- section headings
- figure captions
- conclusion

Output:

```text
一句话总结：
这篇论文研究了【对象】，针对【问题】，提出了【方法】，通过【验证方式】证明了【结果】。
```

Also output:

- 3-bullet summary
- section role map
- first difficulty forecast

---

### Phase 2：Figure and Table Pass

Goal: understand the evidence before formulas.

For every important figure/table:

| 图表 | 展示内容 | 横纵轴/单位 | 支撑的 claim | 证据强度 | 小白读法 | 潜在问题 |
|---|---|---|---|---|---|---|

Rules:

- Always explain axes and units.
- Always identify the claim supported by the figure.
- Always check whether the visual evidence is sufficient.
- Always flag missing error bars, weak baselines, single-case validation, and unclear parameter settings.

---

### Phase 3：Equation and Model Pass

Goal: transform equations into understandable model cards.

For each key equation:

| 项目 | 内容 |
|---|---|
| 方程编号 |  |
| 方程角色 | 定义式 / 动力学 / 运动学 / 观测 / 控制律 / 优化目标 / 指标 |
| 输入 |  |
| 输出 |  |
| 状态量 |  |
| 参数 |  |
| 单位 |  |
| 物理意义 |  |
| 隐含假设 |  |
| 推导来源 |  |
| 与前后公式关系 |  |
| 是否构成创新 |  |
| 小白解释 |  |

Equation explanation must follow:

```text
先定性解释 → 再变量解释 → 再公式结构解释 → 再推导链路 → 再假设审查 → 再工程意义
```

---

### Phase 4：Method Reconstruction

Goal: reconstruct the actual method as an executable mental model.

Output:

1. Input
2. Output
3. State variables
4. Parameters
5. Step-by-step workflow
6. Pseudocode if possible
7. Computational or engineering bottleneck
8. What is actually new
9. What is reused from prior work

---

### Phase 5：Claim-Evidence Matrix

For each major claim:

| 作者 claim | 支撑证据 | 证据位置 | 证据强度 | 是否充分 | 潜在漏洞 |
|---|---|---|---|---|---|

Evidence strength:

- Strong: theory + simulation + experiment, strong baseline, multiple scenarios
- Medium: simulation or experiment exists, but scenarios are limited
- Weak: single case, weak baseline, or mostly qualitative
- Insufficient: claim not supported by visible evidence

---

### Phase 6：Reviewer Critique

Output:

1. 真正贡献
2. 被夸大的贡献
3. 最强证据
4. 最弱证据
5. 建模风险
6. 实验风险
7. 可复现风险
8. 如果我是审稿人，我会问的 5 个问题
9. 如果我要扩展该论文，最自然的 3 个方向

---

### Phase 7：Final Knowledge Artifact

Generate final Notion-friendly note with:

- one-sentence summary
- background
- core problem
- method framework
- model and equations
- figures and evidence
- innovation review
- limitations
- reproducibility route
- transferability
- open questions
- follow-up reading list

## 4. Stop and Ask Rules

Do not ask for clarification if the paper content is sufficient to proceed locally.

Ask only when:

1. User goal is ambiguous and materially changes output.
2. Required paper section is unavailable.
3. User requests a personalized research mapping but their target topic is unknown.

## 5. Friendly Professional Explanation Standard

Every difficult model or method must be explained in two layers:

### Layer A：专业解释

Use correct aerospace and mathematical terminology.

### Layer B：小白解释

Use intuition, analogy, and physical meaning.

Example:

```text
专业解释：该项表示角速度二次项导致的陀螺耦合力矩。
小白解释：航天器转得越快，这个耦合项越明显，就像旋转物体会产生额外的甩动效应。
```

