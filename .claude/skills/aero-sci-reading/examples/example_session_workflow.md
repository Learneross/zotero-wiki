# Example Session Workflow

## Round 1

User:

```text
我上传了一篇航空航天 SCI 论文，请先帮我判断它是否值得读。
```

Agent uses:

- `references/phase-1-first-pass.md`

Expected output:

- paper identity
- one-sentence summary
- reading value judgment
- suggested next step

---

## Round 2

User:

```text
帮我先读图表，判断作者的实验是否支撑结论。
```

Agent uses:

- `references/phase-2-figure-table.md`

Expected output:

- figure/table matrix
- claim-evidence mapping
- visual evidence critique

---

## Round 3

User:

```text
这个模型推导我没看懂，请你专业但友好地解释。
```

Agent uses:

- `references/phase-3-equation.md`
- `references/phase-4-model-method.md`

Expected output:

- equation cards
- assumptions
- derivation steps
- professional explanation
- beginner explanation

---

## Round 4

User:

```text
我感觉这篇论文创新性不强，你帮我严苛审查。
```

Agent uses:

- `references/phase-5-innovation-review.md`

Expected output:

- claimed contribution vs real contribution
- evidence matrix
- reviewer questions

---

## Round 5

User:

```text
生成最终 Notion 阅读笔记和复现路线。
```

Agent uses:

- `assets/final-note-template.md`
- `references/phase-6-reproduction.md`
