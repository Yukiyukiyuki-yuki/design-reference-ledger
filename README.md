# Design Reference Ledger

一个用于整理设计灵感案例的 Codex skill。

它适合用来归档你平时看到的海报、活动 KV、户外广告、品牌视觉、文旅海报、艺术节主视觉、社交媒体设计等参考图，并把它们沉淀成可复用的设计方法库。

## 能做什么

- 保存用户发来的设计原图
- 用中文表格整理每个设计案例
- 记录视觉钩子、版式、字体、色彩、图像材质、文案机制
- 输出设计点评和“以后可借用”的方法
- 后续根据历史案例，为新的设计需求生成设计思路

## 适合触发的请求

你可以对 Codex 说：

```text
帮我把这张海报记录进设计灵感档案
```

```text
整理这组活动 KV，点评一下它为什么好
```

```text
参考我之前收藏过的设计案例，帮我想一个文旅海报方向
```

## 档案表头

skill 会使用下面这套中文表头：

```markdown
| 案例ID | 海报原图 | 记录日期 | 来源/文件 | 类型 | 场景/目标 | 第一眼钩子 | 版式结构 | 字体处理 | 色彩/光影 | 图像/材质 | 文案/信息 | 有效原因 | 可复用方法 | 标签 |
```

## 文件结构

```text
design-reference-ledger/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    └── ledger-template.md
```

## 使用方式

把整个仓库作为 Codex skill 使用即可。核心说明在 `SKILL.md`，空白档案模板在 `references/ledger-template.md`。

使用时，Codex 会把图片从临时路径复制到稳定的 `outputs/images/`，再把案例追加到 `outputs/design-inspiration-ledger.md`。

## 设计记录原则

这个 skill 不只描述“画面长什么样”，而是重点记录：

- 为什么第一眼会停下来
- 画面里真正有效的设计机制是什么
- 哪些方法以后可以借用
- 如果照搬，可能会有什么风险

