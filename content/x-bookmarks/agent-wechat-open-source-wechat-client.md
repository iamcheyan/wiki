---
title: "Agent WeChat：用 Rust 直连协议、可接 CLI/HTTP API/AI 智能体的开源微信客户端"
description: "Agent WeChat 基于官方 Linux 版微信的实现，用 Rust 直接与微信服务器通信，把桌面端、wx 命令行、HTTP/WebSocket API 和 OpenClaw 智能体插件统一到同一个后端。"
date: 2026-12-26
tags:
  - x-bookmarks
  - ai
  - agent
  - rust
  - wechat
  - cli
  - automation
  - open-source
---

# Agent WeChat：用 Rust 直连协议、可接 CLI/HTTP API/AI 智能体的开源微信客户端

> 来源：X 收藏 [@xqliu 的推文](https://x.com/xqliu/status/2136635607677890868)（结合 [thisnick/agent-wechat](https://github.com/thisnick/agent-wechat) 的 README 与[官方文档](https://thisnick.github.io/agent-wechat/)整理，数据核对于 2026-12-26）。

## 这是什么

[Agent WeChat](https://github.com/thisnick/agent-wechat) 是一个 MIT 许可的开源微信客户端替代品，主体用 **Rust** 编写。它的定位是“不运行官方微信，也能完整使用微信”，并且同时提供四种入口：

- **桌面端应用**：日常聊天用的图形界面，支持语音/视频通话。
- **`wx` 命令行**：可输出 JSON、可监听事件流，适合脚本。
- **HTTP / SSE / WebSocket API**：守护进程默认监听本机 `127.0.0.1:6174/v1`，任何程序都能调用。
- **OpenClaw 插件**：把微信接成 AI 智能体的一个消息渠道，提供 21 个结构化工具。

这四种入口共用同一个后端（`wx serve` 守护进程），因此看到的是同一份会话、同一个发送状态和同一条事件流。

截至 2026-12-26，仓库约 709 Star、288 Fork，创建于 2026 年 2 月，更新非常频繁：v4.15.0 和 v4.16.0 都在 2026-12-25 发布，npm 包 `@agent-wechat/cli` 最新版本为 4.16.0。

## 为什么值得深入了解

过去想“程序化地用微信”，常见方案大致有几类，各有硬伤：

| 方案 | 典型问题 |
| --- | --- |
| GUI 点击 / RPA | 慢、脆弱，界面一改就失效 |
| 抓取无障碍接口 | 依赖系统 UI 树，信息不全 |
| VNC 容器里跑官方客户端 | 资源重，仍然是在“操作界面” |
| Hook Windows 版 DLL / 内存 | 客户端一升级偏移就变，且风险高 |

Agent WeChat 换了思路：**参照官方 Linux 版微信的实现，直接在协议层与微信服务器对话**，自己就是你账号上“又一台登录设备”。所以它可以在无界面的服务器上运行，手机端照常使用。对想给 AI 智能体接入微信、做消息归档或自动化的人来说，这是目前少见的“完整功能 + 统一 API”的开源方案。

另一个值得学习的点是它的工程分层：协议层被拆成独立的 crate 发布到 crates.io，可以不跑守护进程直接嵌进自己的程序。

## 核心原理与关键细节

### 1. 守护进程是唯一和微信说话的部分

所有客户端（桌面端、CLI、OpenClaw、你自己的脚本）都不直接连微信，而是通过同一套 HTTP API 和守护进程交互。守护进程内部按职责拆分：

| 组件 | 职责 |
| --- | --- |
| Account worker | 每个账号一个，保持与微信的连接和登录状态，处理恢复 |
| Sync | 通过推送连接接收新消息，断线时退回轮询 |
| Profile access | 读写资料库，同一时刻只允许一个写入者 |
| Job queue | 发送、下载、撤回、已读回执等任务，重启后仍会继续 |
| Event log | 记录每次已提交的变更，离线的客户端可以补齐 |
| HTTP server | 提供 API、校验令牌与权限、推送事件流 |

一个守护进程可以托管多个账号，每个账号有独立的 worker、登录态和事件日志。

### 2. 两个存储，刻意分开

- **微信资料库（profile）是主存储**：聊天记录、联系人、媒体都按微信客户端自己的加密格式保存，守护进程收发的消息就像官方客户端处理过一样写进去，不需要再复制一份数据库。可以用守护进程新建的资料库，也可以用 `--official` 挂接现有的官方 Linux 版资料库。
- **守护进程自有存储**：登录凭据、排队中的任务、事件日志等资料库里没有位置存放的东西。

遇到看不懂的数据时，它选择“原样保存、不写入资料库”，避免猜测导致数据损坏。

### 3. 资料库写锁与长等待

同一个资料库只有一个写入者，守护进程会加锁防止两个守护进程同时写。媒体上传/下载这类长时间网络等待不会一直占着写锁：等待期间释放，回来后先确认登录和任务仍然有效再保存，避免已登出的账号被迟到的结果写入。

### 4. 可嵌入的 Rust crate

- `wechat-protocol`：异步、纯 Rust（不依赖 OpenSSL），可编译到 `wasm32-unknown-unknown`，传输层可插拔，因此能跑在 Node.js / WebAssembly 里。
- `wechat-profile`、`wechat-calls`、`wechat-media`、`wechat-platform`：资料库读写、通话（Opus/PCM）、媒体与表情工具。
- `wechat-hub`：把完整的 `wx serve` 后端嵌入你自己的 Rust 二进制。

社区已经有基于它的项目，例如 SwiftUI 写的 iPhone 客户端 LiteTalk、Rust/GPUI 写的桌面客户端 whochats。

### 5. 功能覆盖

README 列出的范围相当完整：私聊/群聊、引用、@提及、链接卡片、接龙、拍一拍、撤回、公众号文章转 Markdown、原图原视频、超过 60 秒的 SILK 语音、视频号流式播放、1:1 与群语音视频通话、朋友圈浏览与发布、收藏、联系人标签与权限、群管理、表情包、转账与红包状态等。限制包括：搜索只覆盖本地已存的历史、不支持付费表情包、OpenClaw 里通话只支持语音。

## 怎么上手 / 实操

### 安装

`wx` 是单个二进制，既是守护进程也是命令行客户端。可选 npm、pnpm、直接下载二进制或 Docker：

```bash
# npm：安装脚本会按平台下载 wx 二进制并校验哈希，--allow-scripts 用来放行该脚本
npm install -g --allow-scripts=@agent-wechat/cli @agent-wechat/cli
wx --json version

# Docker：镜像内含 wx、FFmpeg、FFprobe（linux/amd64、linux/arm64）
docker pull ghcr.io/thisnick/agent-wechat-native:latest
```

注意：不要运行 `npx wx`，那是一个无关的 npm 包；临时调用请用 `npx -p @agent-wechat/cli wx`。需要收发语音或视频时，在守护进程所在机器上安装 FFmpeg。

### 登录与常用命令

```bash
wx serve                 # 终端 1：启动守护进程

wx auth login            # 终端 2：扫码 / 在手机上确认登录
wx chats list
wx messages send CHAT_ID --text "Hello from wx"
wx moments list --limit 10
wx favorites list --limit 10
wx events --watch        # 持续监听事件流
```

### 通过 HTTP API 接入自己的程序

除 `GET /health` 外所有请求都需要 Bearer 令牌，令牌按账号和权限范围签发，只在创建时打印一次：

```bash
wx tokens create my-bot --accounts '*' --scopes read --scopes send

export WX=http://127.0.0.1:6174/v1
curl -H "Authorization: Bearer $TOKEN" $WX/accounts
curl -H "Authorization: Bearer $TOKEN" "$WX/accounts/$ACCOUNT/threads?limit=2"
```

API 采用 `/v1/accounts/{account}/{resource}` 的资源风格，列表返回 `items` 和 `nextCursor` 分页。资源组包括 accounts、auth、calls、contacts、events、groups、media、messages、stickers 等。

### 接入 OpenClaw 智能体

```bash
openclaw plugins install @agent-wechat/agent-wechat
```

安全默认值值得注意：私聊策略 `dmPolicy` 和群聊策略 `groupPolicy` **默认都是 `disabled`**，即谁的消息都不回。可改为 `allowlist`（只回复白名单）或 `open`。群里只有真正的 @提及（不是纯文本“@名字”）才会触发回复；OpenClaw 离线期间错过的消息，重启后只处理 24 小时内、且最多最新 100 条。

### 不登录账号先体验

仓库内置模拟器，带合成的聊天和媒体：

```bash
pnpm install --frozen-lockfile
pnpm client:dev
```

## 局限与避坑

- **账号风险是第一位的**：项目明确声明与腾讯无关，微信条款仍然适用，**微信可能限制使用非官方客户端的账号**。建议先用小号或模拟器验证，不要把主力账号直接挂到 `open` 策略的智能体上。
- **不要同时用官方客户端和它写同一个资料库**：守护进程能防止两个守护进程并发写，但拦不住你打开官方微信。挂接官方资料库时先关闭官方客户端，并做好备份。
- **令牌按最小权限签发**：API 能读全部聊天、能发消息、能处理转账，令牌泄露等于账号失守。只给 `read`/`send` 等必要 scope，守护进程保持监听本机，不要直接暴露到公网。
- **智能体白名单要收紧**：保持默认 `disabled`，逐步加入可信联系人或群；群聊建议保留 `requireMention`。
- **迭代很快**：一天内连发两个大版本，文档与行为可能变化，升级前看 Release 说明，生产使用时固定版本。
- **依赖外部组件**：语音/视频需要 FFmpeg；npm/pnpm 安装需放行安装脚本，否则 `wx` 不可用（可运行 `wx-native-install` 补装）。

## 参考链接

- 原推：<https://x.com/xqliu/status/2136635607677890868>
- GitHub 仓库：<https://github.com/thisnick/agent-wechat>
- 官方文档：<https://thisnick.github.io/agent-wechat/>
- 架构说明：<https://thisnick.github.io/agent-wechat/how-it-works/architecture/>
- 安装指南：<https://thisnick.github.io/agent-wechat/start/install/>
- HTTP API：<https://thisnick.github.io/agent-wechat/api/overview/>
- OpenClaw 访问策略：<https://thisnick.github.io/agent-wechat/openclaw/access/>
- Rust crate：<https://crates.io/crates/wechat-protocol>
- Releases：<https://github.com/thisnick/agent-wechat/releases>
