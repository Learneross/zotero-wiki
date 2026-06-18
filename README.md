# zotero-wiki

> 一个 **Karpathy 式 LLM 维护的航空航天研究知识库** —— LLM 负责 ingest、抽取、链接、lint、更新；人类负责提供材料、提方向、批准关键沉淀。

基于 **Obsidian vault + Zotero 文献库**，服务 SCI 论文阅读、动力学/控制/数学模型沉淀、创新设计与论文写作。核心理念源自 [Andrej Karpathy 的 LLM Wiki 模式](https://gist.github.com/karpathy/4426bf555914893e9891c11519de94f)：用可读的 plain-markdown 构建一个**会复利增长、可链接、可审计**的知识库，替代无状态的 RAG。

## 为什么

- **论文读完就忘** → 结构化沉淀到 `learning/` + `asset/`，跨论文复用
- **方法/模型/数学分散** → 抽象为可复用 asset，符号统一、可交叉链接
- **创新点转瞬即逝** → `design/` 触发式捕获，要求数学表达 + 验证计划
- **知识库逐步腐化** → `lint` 三维质量门禁（链接 / 符号数学 / 研究质量）

## 架构

```
asset/            可复用知识资产（提议-批准沉淀）
  ├── models/  methods/  math/  scenarios/  simulations/
  └── _meta/   符号注册表 · graph 索引 · changelog
learning/         论文 raw 阅读笔记（每篇强制）
design/           触发式创新设计（提议-询问）
insight/          知识点/范式沉淀（agent 自主）
docs/             外部规范 · 会议/期刊要求
figures/          图表/框图/机制图素材
.claude/
  ├── rules/      全局约束（harness）
  └── skills/     sci-wiki-builder · aero-sci-reading
```

## 产出模式三态

| 类型 | 触发 | 授权 |
|------|------|------|
| `learning/` raw | **强制**（每篇必出） | agent 直接写 |
| `asset/*` 沉淀 | **提议-批准** | agent 评估→提议→用户批准 |
| `insight/` | **agent 自主** | agent 生成并展示 |
| `design/` | **提议-询问** | 用户要求 或 agent 协同提议 |

## 全局规则（harness）

| 规则 | 作用 |
|------|------|
| [symbol-system-discipline](.claude/rules/symbol-system-discipline.md) | 符号声明 · 论文范式 · 两级 registry |
| [sci-wiki-workflow](.claude/rules/sci-wiki-workflow.md) | 产出三态 · 子目录双触发 · 自动 lint · changelog |
| [wiki-lint-rules](.claude/rules/wiki-lint-rules.md) | 三维 lint · ERROR/WARN/INFO 分级 |
| [paper-reading-source-priority](.claude/rules/paper-reading-source-priority.md) | 来源：Zotero 优先 → 网络调研 → 入库 |
| [paper-deep-reading-toolchain](.claude/rules/paper-deep-reading-toolchain.md) | 深度阅读工具链 |

## Skills

- **`sci-wiki-builder`** —— 知识库构建主 skill（9-Stage harness · 12 commands · 8 agents · lint · 模板）
- **`aero-sci-reading`** —— 航空航天论文阅读方法论（8 层框架 / 6 模式 / 8 Phase）

## 快速开始

```bash
# 1. 在 Claude Code 中打开本 vault
# 2. 阅读论文时，skill 自动触发；或显式调用：
/sci-wiki ingest-paper    # 完整 intake → raw → 提议沉淀 → lint
/sci-wiki lint            # 全库质量检查
/sci-wiki graph-health    # 知识图谱健康报告
```

## 设计参考

- [Karpathy LLM Wiki gist](https://gist.github.com/karpathy/4426bf555914893e9891c11519de94f)
- [DAIR.AI · LLM Knowledge Bases 4-phase](https://academy.dair.ai/blog/llm-knowledge-bases-karpathy)
- [wiki-lint skill](https://www.claudepluginhub.com/skills/kfchou-wiki-skills/wiki-lint)
- [Zettelkasten Atomic Notes](https://zettelkasten.de/atomicity/guide/)

## License

Private research knowledge base.
