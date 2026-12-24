---
title: "Webxtract：不到 100KB 的专用 HTML 正文提取小模型"
description: "零运行时依赖、CPU 上中位耗时仅 4ms 的开源 HTML 结构化提取库，用量化决策树替代脆弱规则与昂贵大模型。"
date: 2026-12-24
tags:
  - x-bookmarks
  - ai
  - ml
  - web-scraping
  - devtools
---

# Webxtract：不到 100KB 的专用 HTML 正文提取小模型

> 来源：X 收藏 [@vista8 的推文](https://x.com/vista8/status/2136003011277414722)（引用 [@taehkimmm 关于 webxtract v0.0.6 的发布帖](https://x.com/taehkimmm/status/2135918417429610755)）。

## 这是什么

[Webxtract](https://github.com/taehnkim/webxtract) 是一个 MIT 开源的轻量级机器学习库，专门用来从原始 HTML 中提取文章标题、作者、发布日期、正文纯文本、Markdown 与清洗后的 HTML。

它不是传统意义上的大语言模型，而是一套运行在本地 CPU 上的**流式分词器 + 量化决策树模型**：

- **体积极小**：gzip 压缩后浏览器端单包仅 **94,205 字节**（约 94 KB），Node.js 端包为 **92,558 字节**，零运行时依赖；
- **速度极快**：官方实测中位延迟约 **4 ms**；
- **最新进展（v0.0.6）**：基于 2.6k 份 HTML 文档重新训练并在 1.4k 个盲测页面上验证，新增支持同时或按需输出 `text`、`markdown`、`html`，并能提取图片、代码块、脚注、公式、图表等富媒体结构。

## 为什么值得深入了解

在构建 AI Agent 的网页抓取管道、RAG 知识库入库或阅读器时，HTML 正文清洗一直是个棘手环节：

- **传统启发式规则库（如 Readability 类）**：面对千奇百怪的现代站点布局容易误删正文或混入导航栏/推荐块，作者与日期提取尤其不稳定；
- **直接把原始 HTML 丢给 LLM 清洗**：成本高、延迟动辄数秒，还白白消耗大量输入 Token。

Webxtract 给出了第三条路线——**为单一高频子任务训练专用的超轻量传统 ML 模型**。在 710 个来自 270 个出版方分组的留出测试页（以 RSS/Atom 为基准）上，它能在毫秒级本地完成推理，既不需要调用外部 API，也不需要启动无头浏览器执行页面脚本。

## 核心原理与关键细节

Webxtract 的本地推理分为四步：

1. **流式分块**：把原始 HTML 切分为标题、段落、链接等细粒度文本块，不依赖浏览器 DOM 也不执行页面 JS；
2. **特征计算**：提取每个块的位置、长度、HTML 标签类型以及与上下文相邻块的关系特征；
3. **量化决策树打分**：内置多组极小的量化决策树，分别预测每个块属于标题（`title`）、作者（`authors`）、发布日期（`publishedAt`）或正文（`body`）的概率与置信度；
4. **结构化拼接**：把高置信度块按语义重新拼接为纯文本、Markdown 或 HTML，同时汇总页面元数据（`site`、`domain`、`language`、`description`、`schemaOrgData`、`metaTags` 等）。

按需输出字段对照：

| 传入 `formats` | 返回正文字段 | 附加内容 |
|---|---|---|
| 省略或 `['text']` | `bodyText` | 文章元数据与置信度（走最快的纯文本路径） |
| `['markdown']` | `markdown` | 元数据 + 图片、代码块、脚注、公式、嵌入媒体等富结构 |
| `['html']` | `html` | 元数据 + 富结构 |
| `['text', 'markdown', 'html']` | 三者全部返回 | 元数据 + 富结构 |

## 怎么上手 / 实操建议

目前 v0.0.6 正式支持 JavaScript / TypeScript（需要 Node.js 20+ 或支持 ES Modules、top-level await 和 `DecompressionStream` 的现代打包器）：

```bash
npm install webxtract
```

最小使用示例：

```js
import { extract } from "webxtract"

// 传入已知的源页面 URL，用于补全相对链接与提供元数据线索
const post = await extract(rawHtml, {
  url: "https://example.org/blog/batched-writes",
  formats: ["markdown"],
})

console.log(post.isArticle, post.title, post.authors, post.publishedAt)
console.log(post.markdown)
console.log(post.images, post.codeBlocks, post.footnotes)
```

**实操建议**：
- 如果你只做新闻/博客入库或检索索引，先检查 `article.isArticle` 再决定是否入库；
- 如果给 Coding Agent 或知识库做网页抓取前置清洗，直接请求 `formats: ['markdown']`，能把几十 KB 的脏 HTML 压缩成干净的 Markdown，大幅节省后续 LLM 的上下文 Token。

## 局限与避坑

- **只处理已有 HTML，不负责抓网页**：它不会发起网络请求也不会跑 JS，遇到强客户端渲染（CSR）的 SPA 页面仍需先拿到渲染后的 HTML；输入单页上限为 **10 MiB**。
- **富文本模式仍标为实验性**：请求 `markdown` 或 `html` 时会启用富提取逻辑（也适用于文档、讨论串和短页面，即便 `isArticle` 为 `false`），可能与纯 `text` 模式选出的区域略有差异。
- **输出渲染前必须做安全清洗**：提取出的 `html`、链接和 `markdown` 来自不可信网页，渲染到前端前务必做 XSS / 链接安全过滤。
- **Python 版尚未正式发布**：官网虽展示了 Python API 示意，但 README 明确说明 v0.0.6 阶段 Python 支持仍未发布。

## 参考链接

- 原推文：[@vista8](https://x.com/vista8/status/2136003011277414722) / 作者发布帖 [@taehkimmm](https://x.com/taehkimmm/status/2135918417429610755)
- 官方网站与在线 Playground：[webxtract.taekim.dev](https://webxtract.taekim.dev/)
- GitHub 仓库：[taehnkim/webxtract](https://github.com/taehnkim/webxtract)
- npm 包：[webxtract](https://www.npmjs.com/package/webxtract)
