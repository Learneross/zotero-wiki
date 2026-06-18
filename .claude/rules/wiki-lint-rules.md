# Wiki Lint 规则（知识库质量检查范式）

## 核心原则

**lint 不只是 markdown 链接检查，而是研究知识库的三维质量控制：链接结构 + 符号数学 + 研究质量。每次写回自动运行，按 ERROR/WARN/INFO 三级分级，输出可定位、可修复的报告。lint 的具体交叉应用由本地 agent 结合项目实际探索最佳实践，本规则提供推荐规则、检查维度、输出格式与严重性分级。**

> 本规则定义 lint 的**创建范式与判定标准**。具体执行由 `sci-wiki-builder` skill 的 `lint-agent` 与 `references/lint-rules.md` 落地。符号判定依据 [[symbol-system-discipline]]。

---

## 触发条件

- 任何内容写入知识库后（强制，见 [[sci-wiki-workflow]] 规则 3）
- 用户显式 `/sci-wiki lint`
- 定期 `/sci-wiki graph-health` 全库审计

---

## 规则 1：三类检查维度

### 1.1 链接与结构 lint
| 检查 | 严重性 |
|------|--------|
| 孤立 markdown（无入链） | WARN |
| 未解析的内部 `[[link]]` | ERROR |
| 重复或高度近似命名 | WARN |
| asset 条目无任何 learning 引用 | WARN |
| learning 笔记无 asset 链接 | INFO |
| design 无论文/asset 链接 | ERROR |
| insight 无来源论文 | ERROR |
| figure 文件未被引用 | WARN |
| citation 信息不完整 | WARN |
| Zotero 条目与 wiki 路径不同步 | WARN |

### 1.2 符号与数学 lint（依据 [[symbol-system-discipline]]）
| 检查 | 严重性 |
|------|--------|
| 变量首现未声明含义 | ERROR |
| 变量首现未声明维度 | ERROR |
| 同物理量跨文件冲突符号 | WARN |
| 同符号代表不同物理量 | ERROR |
| 公式中符号正文未解释 | ERROR |
| 矩阵/向量维度不匹配 | ERROR |
| 稳定性证明缺假设条件 | WARN |
| Lyapunov 分析缺正定性/导数/收敛结论 | WARN |
| SO(3)/SE(3) 未说明坐标系或误差定义 | WARN |
| 数学工具被用但未链接 `asset/math` | INFO |

### 1.3 研究质量 lint
| 检查 | 严重性 |
|------|--------|
| 空洞创新点（无数学表达） | ERROR |
| design 无验证计划 | WARN（正式立项升 ERROR） |
| design 无 baseline | WARN |
| method 总结无公式或无变量解释 | WARN |
| model 总结缺假设条件 | WARN |
| scenario 只写背景无工程约束 | WARN |
| simulation 只列图不说明必要性 | WARN |
| 仿真无指标 | WARN |
| 结论只描述现象无数值/机制 | WARN |
| 论文弱点评价泛泛 | INFO |
| insight 无来源/无机制/无复用方式 | ERROR |

---

## 规则 2：严重性分级

```text
ERROR  影响知识库正确性、链接完整性、数学严谨性 → 必须修复方可完成
WARN   影响论文质量、复用质量、创新可信度 → 记录待处理
INFO   可优化但不阻塞 → 提示
```

**design 严格度渐进**（依据 [[sci-wiki-workflow]]）：
- brainstorm 阶段：无数学表达/空洞 = ERROR；缺验证计划/baseline = WARN
- 正式立项阶段：所有 WARN 升级为 ERROR

---

## 规则 3：输出格式

统一标签化输出，便于命令行阅读与脚本解析：

```text
[LINT-ERROR] unresolved link: [[Koopman-MPC]] in learning/2024-Liu-FlexibleSpacecraft-KoopmanMPC.md
[LINT-ERROR] variable J appears in Eq.(3) but not defined in asset/models/rigid-spacecraft/dynamics.md
[LINT-WARN]  method note has equations but missing symbol table: asset/methods/adaptive-smc/
[LINT-WARN]  design has no validation plan: design/2026-koopman-attitude/idea.md
[LINT-INFO]  model note shares symbols with another model, check consistency
```

每行含：`[级别]` + 问题 + 涉及文件/位置。

---

## 规则 4：冷启动阈值

空知识库下，部分 lint（孤儿检测、graph health）无意义。设冷启动阈值：
- 孤儿/coverage lint：库内 **≥10 个文件**后启用 WARN
- graph health 报告：**≥20 个节点**后生成有意义的拓扑分析
- 阈值以下仅输出 INFO 提示"库尚小，跳过 X 检查"

**Why:** 避免空库下大量噪声 WARN 干扰，也避免给初期使用造成挫败。

---

## 规则 5：lint 即知识健康维护（Karpathy 思想）

lint 不止报错，还应给出 **resolution 建议**（超越 Karpathy 原版只 flag 不 resolve）：
- 未解析链接 → 建议创建目标文件或修正链接
- 符号冲突 → 建议归一化映射或标记 open question
- 矛盾主张 → 建议升级为 design 或记录 contradiction

---

## 与其他规则 / skill 的配合

| 规则 / skill | 配合方式 |
|--------------|----------|
| [[symbol-system-discipline]] | 符号数学 lint 的判定依据 |
| [[sci-wiki-workflow]] | lint 触发时机（规则 3）与改旧 asset 权限（规则 4） |
| `sci-wiki-builder` skill | `lint-agent` 执行；`references/lint-rules.md` 给完整规则；`/sci-wiki lint`、`/sci-wiki graph-health` 触发 |

---

## 适用范围

- **项目级生效**：`E:\zotero-wiki`
- **覆盖**：全部 markdown 内容的质量检查
- **核心精神**：三维质量门禁 + 三级分级 + 冷启动友好 + 给 resolution 不止 flag
