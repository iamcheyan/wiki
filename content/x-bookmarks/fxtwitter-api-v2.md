---
title: "FxTwitter API v2：免登录、免 Key 让 AI Agent 读取 X 公开帖子"
description: "开源项目 FxEmbed 提供的免费公开 X 数据接口，支持单条推文、万字 X Article、串推与博主主页，适合给 Coding Agent 读 X 链接。"
date: 2026-12-24
tags:
  - ai
  - x-bookmarks
  - api
  - agent
---

# FxTwitter API v2：免登录、免 Key 让 AI Agent 读取 X 公开帖子

> 来源：X 收藏 [@voidJan 的推文](https://x.com/voidJan/status/2135702888450052593)（2026-12-23 发布）。本文在原推基础上对照官方文档和 OpenAPI 规范做了核对，并补充了 2026-12-24 的实测结果。

## 这是什么

[FxEmbed](https://github.com/FxEmbed/FxEmbed) 是一个 MIT 许可的开源项目，原本用来修复 X（Twitter）和 Bluesky 链接在 Discord、Telegram 等平台上的嵌入预览。它背后的数据服务以 **FxTwitter API** 的形式公开出来，当前版本是 **v2**，所有接口都在 `/2/` 路径下，基地址为：

```text
https://api.fxtwitter.com
```

调用方式就是普通的 HTTP GET，返回 JSON。不需要登录 X 账号，不需要申请 API Key，也不需要启动浏览器。旧版 v1 路径（`/:handle/status/:id`）仍然兼容，但官方建议新用途直接使用 `/2/`。

## 为什么值得深入了解

让 AI Agent 或脚本读取 X 链接，常见的难点有三个：

- X 官方 API 按量收费，免费额度很少；
- 用自己的账号 Cookie 或无头浏览器抓取，速度慢，还可能触发风控；
- 网页本身大量依赖 JavaScript，直接请求 HTML 拿不到正文，X Article 长文更是如此。

FxTwitter API v2 绕开了这些麻烦：

| 特点 | 说明 |
|---|---|
| 免登录、免 Key | 直接 GET 即可，不需要任何凭据 |
| 返回结构化 JSON | 正文、作者、互动数、媒体链接等都在同一个响应里 |
| 支持 X Article 长文 | `/2/status/{id}` 可以返回长文内容 |
| 额度较宽 | 官方文档写明每个 IP 每分钟 1000 次请求（约每秒 16.7 次） |
| 有机器可读规范 | 提供 OpenAPI 3.0 规范，方便直接交给 Agent 或生成客户端 |

对 Claude Code、OpenCode 这类 Coding Agent 来说，它相当于一个只读的 X 数据源：用户贴一个公开帖子链接，Agent 用一条 `curl` 就能拿到正文，不必打开浏览器。

## 返回格式与错误判断

官方文档说明，每个响应的 JSON 里都有一个 `code` 字段，它对应 HTTP 状态码。文档特别提醒：即使 HTTP 状态是 `200`，也要检查 `code` 来判断是否出错。因此脚本里应该同时判断两处。

```json
{
  "code": 200,
  "status": {
    "id": "2135702888450052593",
    "url": "https://x.com/voidJan/status/2135702888450052593",
    "text": "……",
    "author": { "screen_name": "voidJan" },
    "likes": 0,
    "bookmarks": 0,
    "views": 0
  }
}
```

单条帖子的 `status` 对象包含 `text`、`author`、`replies`、`reposts`、`likes`、`bookmarks`、`quotes`、`views`、`created_at`、`lang`、`media`、`is_note_tweet` 等字段。

## 主要接口

下面的接口来自 OpenAPI 规范（`https://api.fxtwitter.com/2/openapi.json`）。“实测”一列是 2026-12-24（JST）从本机请求的结果。

| 接口 | 用途 | 实测 |
|---|---|---|
| `GET /2/status/{id}` | 获取单条帖子，包括 X Article 长文 | 正常 |
| `GET /2/thread/{id}` | 展开作者的串推 | 正常 |
| `GET /2/conversation/{id}` | 帖子、向上追溯到根帖的串推，以及其他用户的回复 | 正常 |
| `GET /2/status/{id}/reposts` | 列出转发该帖的用户 | 正常 |
| `GET /2/profile/{handle}` | 用户资料（粉丝数、简介、注册时间等） | 不稳定，部分账号返回 404 |
| `GET /2/profile/{handle}/statuses` | 用户时间线，支持 `count`、`since`、`with_replies` | 不稳定，出现 404 或 500 |
| `GET /2/profile/{handle}/articles` | 用户发布的 X Article 列表 | 不稳定，部分账号返回 404 |
| `GET /2/trends` | 热门话题 | 正常 |
| `GET /2/search`、`/2/search/users`、`/2/typeahead` | 搜索帖子、搜索用户、搜索联想 | 返回 503，规范标注为暂不可用 |
| `GET /2/status/{id}/quotes` | 列出引用该帖的帖子 | 返回 503，规范标注为暂不可用 |

规范中还有 `/2/profile/{handle}/about`、`/media`、`/followers`、`/following` 等接口。

### 分页

列表类接口返回 `cursor` 对象，里面有 `top` 和 `bottom` 两个字段。把上一页的 `cursor.bottom` 作为下一次请求的 `cursor` 查询参数，就能取到下一页：

```json
{
  "code": 200,
  "results": [],
  "cursor": {
    "top": "...",
    "bottom": "..."
  }
}
```

`/2/profile/{handle}/statuses` 还支持 `since` 参数（Unix 时间）。在不带 `cursor` 的情况下使用它时，如果这一页没有比该时间更新的帖子，会返回 `204 No Content`，适合做“只看新帖”的增量检查。

## 使用示例

### 1. 读取单条帖子

请求时要带上 User-Agent（原因见下一节），建议使用能说明用途的自定义名称：

```bash
curl -s -A "MyBot/1.0" \
  "https://api.fxtwitter.com/2/status/2135702888450052593"
```

只取正文和作者：

```bash
curl -s -A "MyBot/1.0" \
  "https://api.fxtwitter.com/2/status/2135702888450052593" \
  | jq -r 'select(.code == 200) | .status.author.screen_name, .status.text'
```

### 2. 检查是否成功

```bash
resp=$(curl -s -A "MyBot/1.0" "https://api.fxtwitter.com/2/status/2135702888450052593")
code=$(printf '%s' "$resp" | jq -r '.code')
if [ "$code" = "200" ]; then
  printf '%s' "$resp" | jq -r '.status.text'
else
  echo "请求失败，code=$code" >&2
fi
```

### 3. 展开串推和评论区

```bash
# 作者自己的串推
curl -s -A "MyBot/1.0" "https://api.fxtwitter.com/2/thread/<帖子ID>"

# 串推加上其他用户的回复
curl -s -A "MyBot/1.0" "https://api.fxtwitter.com/2/conversation/<帖子ID>"
```

### 4. 翻页读取用户时间线

```bash
curl -s -A "MyBot/1.0" "https://api.fxtwitter.com/2/profile/<用户名>/statuses?count=20"

# 下一页：把上一页返回的 cursor.bottom 做 URL 编码后传入
curl -s -A "MyBot/1.0" --get \
  --data-urlencode "cursor=<上一页的 cursor.bottom>" \
  "https://api.fxtwitter.com/2/profile/<用户名>/statuses"
```

## 注意事项与局限

### 必须带 User-Agent

原推提到“不要用 `Mozilla/5.0` 这种浏览器 UA”。2026-12-24 实测时，`Mozilla/5.0` 和完整的 Chrome UA 都能正常返回 200，这个限制可能已经变化。但**完全不带 User-Agent 的请求会返回 401**，错误信息要求请求方用 User-Agent 表明身份，并建议使用 `MyAwesomeBot/1.0` 这类描述性名称。所以稳妥的做法是始终带上自定义 UA，不要依赖默认值。

### 搜索相关接口暂不可用

OpenAPI 规范明确标注 `/2/search`、`/2/search/users`、`/2/typeahead` 和 `/2/status/{id}/quotes` 因上游限制暂不可用，实测都返回 503。因此它适合**已知帖子 ID 或用户名时读取内容**，不能用来按关键词搜索。

### 用户主页类接口目前不稳定

2026-12-24 实测中，`/2/profile/{handle}` 对多个公开账号返回 `404 User not found`，`/statuses` 出现 404 或 500。单条帖子、串推、评论区和热门话题则一直正常。如果需要读取某个账号的时间线，建议加重试，并准备备用方案。

### 第三方公共服务

- 它是第三方开源项目提供的公共服务，与 X Corp 无关，可用性和接口行为可能随时变化；
- 只能读取公开内容，读不到私密账号的帖子、自己的收藏夹或私信；
- 公共实例在高负载时可能变慢或出错。重度使用时应在本地缓存结果，控制请求频率；需要更高额度时，可以按 MIT 许可自行部署。

### 公开内容的隐私边界

把帖子内容整理进公开文档时，只保留理解技术所必需的信息，不要顺带公开他人的私人信息。

## 实用技巧：写进 Agent 的规则

在 `CLAUDE.md`、`AGENTS.md` 或 Agent 的系统提示词里加一行，让 Agent 遇到公开 X 链接时优先走这个接口：

```markdown
遇到公开的 X 帖子或 X Article 链接，优先用自定义 User-Agent 请求 https://api.fxtwitter.com/2/status/<帖子ID> 获取正文，并检查 JSON 中的 code 是否为 200；失败时再考虑其他方式，不要默认启动浏览器。
```

原推的示例用的是 `http://`，这里改成 `https://`。帖子 ID 就是链接 `https://x.com/<用户名>/status/<帖子ID>` 最后那段数字，`twitter.com` 和 `fxtwitter.com` 形式的链接也一样。

## 参考链接

- 来源推文：[@voidJan：FxTwitter API 实测](https://x.com/voidJan/status/2135702888450052593)
- 官方文档：[FxEmbed API Overview](https://docs.fxembed.com/api/introduction/)
- OpenAPI 3.0 规范：<https://api.fxtwitter.com/2/openapi.json>
- 源代码：[FxEmbed/FxEmbed](https://github.com/FxEmbed/FxEmbed)（MIT）
