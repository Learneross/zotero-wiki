# 论文深度阅读工具链规则

## 核心原则

**读论文时遇到 PDF 全文/图表/公式/方法实现等"硬骨头"，必须调用对应的 MCP 或 skill 精确攻坚，而非靠猜或跳过。工具选择按阅读障碍类型映射，并与 `aero-sci-reading` skill 的分层框架（8 层 / 8 Phase）对齐。**

> 本规则管"**用什么工具深入读**"。至于"**从哪获取文献 / 往哪沉淀**"，见姊妹规则 [[paper-reading-source-priority]]；"**怎么结构化读**"，见 `aero-sci-reading` skill。

---

## 触发条件

以下场景**强制触发**本规则：

- 需要读取论文 PDF 的全文、特定页、图表或引用，而非只看摘要/metadata
- 论文图表、技术示意图、数据可视化看不懂，需要图像级理解
- 需要推导、补全或验证论文中的公式
- 需要核查论文方法的实现细节、对照官方文档或复现数值结果
- `aero-sci-reading` skill 执行到 Phase 2（图表）/ Phase 3（公式）/ Phase 4（方法）时

---

## 执行规则

### 规则 1：PDF 深度读取用 pdf-reader MCP

读论文 PDF 时，**禁止只用 `read_attachment` 粗读或只看摘要**。按需调用 `pdf-reader` MCP 的专项能力：

| 需求 | 使用工具 |
|------|----------|
| 提取全文文本、元数据、引用、文档结构 | `read_pdf` / `inspect_pdf` |
| 在 PDF 内定位某概念/公式/术语的证据 | `search_pdf` |
| 公式/扫描版/老旧论文的文字识别 | `ocr_pages` |
| 看清某页图表/公式的视觉细节 | `render_page` |
| 裁剪并分析某区域（单独的图/表/公式块） | `extract_regions` / `analyze_regions` |

**Why:** 论文的核心价值（模型、证据、方法）藏在 PDF 正文与图表里，metadata 和摘要远远不够。`pdf-reader` 提供从全文到像素级的完整读取能力，是"读透论文"的基础设施。

**How to apply:** 拿到论文 PDF 后，先用 `inspect_pdf` 了解结构，再按 `aero-sci-reading` 的当前 Phase 决定读哪部分（Phase 1 读 abstract/intro/conclusion，Phase 2 渲染图表页，Phase 3 提取公式区域）。

---

### 规则 2：图表与技术图用 zai-mcp-server 理解

论文图表、技术示意图、数据可视化看不懂时，用 `zai-mcp-server` 做图像级理解：

| 需求 | 使用工具 |
|------|----------|
| 理解技术示意图/流程图/系统框图 | `understand_technical_diagram` |
| 分析数据可视化（曲线图/柱状图/热力图的趋势与含义） | `analyze_data_visualization` |
| 从论文截图中提取文字（公式/标注/坐标轴） | `extract_text_from_screenshot` |
| 对比两张图差异（如本文方法 vs baseline 结果图） | `ui_diff_check` |

**Why:** `aero-sci-reading` 的 Phase 2（Figure/Table）要求判断"图表的证据价值"，但纯文本模型难以直接"看懂"复杂图表。`zai` 补上视觉理解这一环，配合 `pdf-reader` 的 `render_page`/`extract_regions` 先取图、再让 `zai` 解读，形成"取图→解读→判据"链路。

**How to apply:** 用 `pdf-reader` 渲染/裁剪出目标图表 → 交给 `zai` 的 `understand_technical_diagram` 或 `analyze_data_visualization` 解读 → 再填入 Phase 2 的图表证据矩阵。

---

### 规则 3：公式推导与数学验证

涉及论文公式时，分两步：**推导理解** + **正确性验证**。

| 需求 | 使用工具 |
|------|----------|
| 从第一性原理推导、补全论文跳步的公式 | `academic-formula-derivation` skill |
| 验证公式代数变形/恒等式是否正确 | `verify-math` skill |
| 用 Wolfram 引擎做符号计算/数值验证 | `verify-math-with-wolfram` skill |

**Why:** `aero-sci-reading` 的 Phase 3（Equation）要求产出 equation card 并补全推导链路，但模型纯靠心算容易在代数变形上出错。`academic-formula-derivation` 负责把推导讲清楚，`verify-math` / `verify-math-with-wolfram` 负责把每一步变形验算对，二者配合才能给出可信的公式卡片。

**How to apply:** Phase 3 先用 `academic-formula-derivation` 重建推导，对关键变形用 `verify-math` 或 `verify-math-with-wolfram` 交叉验证，再填入 equation card 的"推导链路"与"审查意见"。

---

### 规则 4：方法实现核查与复现

判断论文方法是否可信、能否复现时，用多源核查：

| 需求 | 使用工具 |
|------|----------|
| 核对方法依赖的库/框架/API 用法 | `context7` MCP（`resolve-library-id` + `query-docs`） |
| 核对微软/Azure 相关技术实现 | `microsoft-docs` MCP |
| 读论文配套的开源代码仓库 | `zread` MCP（`get_repo_structure` / `read_file` / `search_doc`） |
| 数值复现/方法验证（控制、仿真、优化类） | `matlab-mcp`（`evaluate_matlab_code` / `run_matlab_file`） |

**Why:** `aero-sci-reading` 的 Phase 4（Method）与 Phase 6（Reproduction）要求判断"方法是否真正可复现"。仅靠论文文字描述不足以下结论，需要对照官方文档（确认 API/公式实现正确）和配套代码（确认论文没有隐藏关键步骤），必要时用 `matlab-mcp` 跑一遍核心数值验证。

**How to apply:** Phase 4 找到论文方法涉及的库 → `context7`/`microsoft-docs` 核对用法；若论文有关联 GitHub 仓库 → `zread` 读代码确认实现；对关键数值结论 → `matlab-mcp` 复算验证。

---

## 与 aero-sci-reading skill 的 Phase 映射

| aero-sci-reading Phase | 主力工具 | 说明 |
|---|---|---|
| Phase 1 First Pass | `pdf-reader`（`inspect_pdf` + 读 abstract/intro/conclusion） | 建全局骨架 |
| Phase 2 Figure/Table | `pdf-reader`（`render_page`/`extract_regions`）→ `zai`（图表解读） | 取图→解读→判据 |
| Phase 3 Equation | `academic-formula-derivation` + `verify-math` / `verify-math-with-wolfram` | 推导+验证 |
| Phase 4 Method | `context7` / `microsoft-docs` / `zread` | 核查实现 |
| Phase 5 Innovation | （以 skill 内的 claim-evidence 矩阵为主，工具辅助取证） | 审稿视角 |
| Phase 6 Reproduction | `zread`（配套代码）+ `matlab-mcp`（数值复现） | 复现路线 |
| Phase 7 Final Note | 见 [[paper-reading-source-priority]] 规则 4（沉淀工具链） | 知识产出 |

---

## 闭环工作流

```text
aero-sci-reading skill 进入某 Phase
    ↓
按"障碍类型 → 工具"映射选择：
  PDF 全文/图表/引用  → pdf-reader
  图表/技术图/可视化  → pdf-reader 取图 → zai 解读
  公式推导/验证       → academic-formula-derivation → verify-math(-with-wolfram)
  方法实现/复现       → context7/microsoft-docs → zread → matlab-mcp
    ↓
工具产出的证据回填进 aero-sci-reading 的对应表格（equation card / claim-evidence / 复现表）
```

---

## 与其他规则 / skill 的配合

| 规则 / skill | 配合方式 |
|--------------|----------|
| `paper-reading-source-priority` 规则（姊妹） | 本规则管"用什么深入读"，姊妹规则管"从哪读/收集/沉淀"——先获取材料（姊妹），再深入解析（本规则） |
| `aero-sci-reading` skill | 本规则提供工具，该 skill 提供阅读框架与输出表格；工具产出回填进 skill 的 Phase 表格 |
| 全局 `matlab-official-functions` 规则 | `matlab-mcp` 复现环节须复用官方函数，禁止手写 |
| 全局 `react-loop-verification` 规则 | 工具验证的数值结论须命令行可观测、可复现 |
| 全局 `task-execution-discipline` 规则 3 | 不确定公式/方法正确性时，必须用验证工具核查，禁止拍脑袋 |

---

## 适用范围

- **项目级生效**：`E:\zotero-wiki`
- **覆盖任务**：所有论文 PDF 深度阅读、图表理解、公式推导与验证、方法核查与复现
- **优先级**：遇到对应阅读障碍时，本规则的工具映射优先于"凭记忆/猜"
- **核心精神**：读论文的硬骨头用专业工具攻坚——PDF 用 pdf-reader、图表用 zai、公式用推导+验证、方法用文档+代码+数值复现，每一步都有据可查
