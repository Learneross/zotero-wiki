# Commands · 12 个可复用命令

每条说明 输入 / 输出 / 触发 / 调用 agent / 写入路径 / lint 要求。完整 harness 见 `harness.md`。

| Command | 作用 | 主 Agent | 写路径 | lint |
|---------|------|----------|--------|------|
| `init` | 初始化骨架 + `_meta` | wiki-maintainer | `asset/_meta/{symbol-registry,graph-index,changelog}.md` | — |
| `ingest-paper` | **主入口**，完整 Stage 0-9 | paper-reader→asset-extractor→linker→lint | learning/ + (批准后)asset/ | 增量 |
| `read-paper` | 仅 Stage 1 → raw | paper-reader | `learning/<topic>/` | 增量 |
| `extract-assets` | Stage 2 提议-批准 | asset-extractor (`--type=`) | `asset/<type>/<sub>/` | 增量 |
| `link` | Stage 3 交叉链接 | linker | 更新各 frontmatter `links:` | 增量 |
| `lint` | Stage 6 三维全库检查 | lint | 报告（不写知识库） | — |
| `propose-asset` | 探索知识库 + 提议沉淀方案 | asset-extractor | 提议（待批准） | — |
| `brainstorm-design` | design 提议-询问 | design-brainstorm | `design/<sub>/` | 增量 |
| `extract-insight` | insight 自主抽取并展示 | insight | `insight/<sub>/` | 增量 |
| `build-symbol-table` | 构建/更新符号表 + registry | symbol-normalizer | `<topic>/symbol-table.md` + `_meta/symbol-registry.md` | 增量 |
| `graph-health` | 知识图谱健康报告 | wiki-maintainer | `_meta/graph-index.md` 更新 + 报告 | — |
| `changelog` | 生成/查看变更日志 | wiki-maintainer | `_meta/changelog.md` | — |

---

## 关键命令细则

### `/sci-wiki ingest-paper`（主入口）
- **输入**：论文 PDF/Zotero 条目/citekey + 用户研究方向 + 开关项
- **流程**：Stage 0→1（强制 raw）→2（提议-批准，不批准则止于 raw）→3→4（自主）→5（提议-询问）→6→9
- **保证**：至少产出 1 篇 learning raw + lint 报告；asset/design/insight 按触发条件产出

### `/sci-wiki extract-assets --type=model|method|math|scenario|simulation`
- **提议-批准**：先输出沉淀方案（类型/子目录/双触发判定/与现有关系），用户批准后写
- **冲突处理**：与旧 asset 矛盾 → 不改旧，升级 open question 或转 design

### `/sci-wiki lint [--scope=file|full]`
- **输出**：`[LINT-LEVEL] ID message file:line` + resolution
- **scope=file**：增量（写回后自动）；**scope=full**：全库

### `/sci-wiki propose-asset`
- 读最新 learning raw → 探索 `asset/` → 评估知识价值（首次覆盖/特异方法/顶级思路）→ 提议方案 → 等批准

---

## 调用约定

- 命令在 Claude Code 中以 `/sci-wiki <name>` 触发，或 skill 激活后按需调用
- 所有写命令完成后**自动跑增量 lint**（[[sci-wiki-workflow]] 规则 3）
- 结构性变更命令（extract-assets/brainstorm-design/merge）触发 Stage 7 Grill
