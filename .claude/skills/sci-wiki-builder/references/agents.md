# Agents · 8 个专用 agent

每个 agent：职责 / 输入 / 输出 / 失败条件 / lint 交互。agent 间形成协同 pipeline，不重复生成内容。

---

## 1. paper-reader-agent
- **职责**：论文结构化阅读，产出 learning raw（Stage 1，强制）
- **输入**：论文 PDF/Zotero 条目 + 用户方向
- **输出**：`learning/<topic>/YYYY-AuthorKeyword-Problem-Method.md`
- **协同**：调用 `aero-sci-reading` skill 的 8 Phase；来源遵循 [[paper-reading-source-priority]]；深度解析遵循 [[paper-deep-reading-toolchain]]
- **失败条件**：论文关键章节缺失 → 标注 open question，不臆测
- **lint**：产出后自检 M01/M02（符号声明）

## 2. asset-extractor-agent
- **职责**：抽取可复用 asset（Stage 2，提议-批准）
- **输入**：learning raw + 现有 `asset/` 结构
- **输出**：沉淀方案（提议）→ 批准后 `asset/<type>/<sub>/`
- **分支**：`--type=model|method|math|scenario|simulation`
- **失败条件**：内容不够抽象价值 → 不提议，止于 raw
- **lint**：写后自检对应 R 类规则（model 缺假设→R04 等）

## 3. symbol-normalizer-agent
- **职责**：符号统一、维度核对、original→normalized 映射（[[symbol-system-discipline]]）
- **输入**：任意含数学的 md + `symbol-registry.md`
- **输出**：局部 `symbol-table.md` + 更新全局 registry + 映射标注
- **失败条件**：符号冲突不可自动消歧 → 标 WARN 交用户
- **lint**：触发 M03/M06 检测

## 4. linker-agent
- **职责**：建立/修复 wikilinks、backlinks、Zotero link、asset 交叉链接（Stage 3）
- **输入**：新增/修改的 md
- **输出**：更新 frontmatter `links:` 块 + 正文 `[[wikilink]]`
- **失败条件**：链接目标不存在 → 标 L01 ERROR
- **lint**：L01-L10

## 5. lint-agent
- **职责**：三维质量检查（Stage 6），给 resolution
- **输入**：scope（file/full）+ 规则库 `lint-rules.md`
- **输出**：分级报告 `[LINT-LEVEL] ID msg file:line`
- **失败条件**：—（始终产出报告）
- **协同**：可编程检查（L01/L04/L05/L07）用脚本；M/R 类语义判断

## 6. insight-agent（自主触发）
- **职责**：捕获阅读中涌现的可复用知识点/范式（Stage 4，**agent 自主**）
- **输入**：learning raw + 阅读过程
- **输出**：`insight/<sub>/`，**主动向用户展示**重要发现
- **失败条件**：无实质发现 → 不生成（避免空洞）
- **lint**：R02（无来源/机制/复用→ERROR）

## 7. design-brainstorm-agent
- **职责**：创新设计提议-询问（Stage 5），含审稿视角
- **输入**：用户显式要求 或 知识库互补/冲突/缺口信号
- **输出**：`design/<sub>/`（须过质量门：数学表达+验证+baseline+风险）
- **失败条件**：无数学表达/空洞 → R01 ERROR 拒绝
- **lint**：R01/R09/R10（严格度渐进）

## 8. wiki-maintainer-agent
- **职责**：更新旧 asset（append/merge）、合并重复、维护 graph、changelog（Stage 9）
- **输入**：变更事件
- **输出**：更新 asset + `_meta/{graph-index,changelog}.md`
- **权限**：append/补声明 ✅；结构性改公式/假设 ⚠️ 须 changelog + `[MODIFIED]`；矛盾 ❌ 转 design
- **lint**：L05（重复命名）、graph-health

---

## 协同 pipeline

```
paper-reader → (raw) → asset-extractor ⇄ symbol-normalizer
                         ↓ (批准)
                      linker ←──────┐
                         ↓           │
            insight(自主) / design-brainstorm(提议)
                         ↓           │
                      lint ──────────┘ (修复回路)
                         ↓
                   wiki-maintainer (changelog/graph)
```
