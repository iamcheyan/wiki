---
title: "Dive Makeup：仅 30MB 的纯 Go 开源桌面实时语音视觉 AI 伴侣（Skydive 平替）"
description: "100% 纯 Go、零 Electron、支持 macOS/Windows/Linux 的视觉语音 AI 助手，默认只读安全分级，支持屏幕穿透标注、Computer Use、BYOK 与 MCP 2.0。"
date: 2026-12-24
tags:
  - x-bookmarks
  - ai
  - agent
  - go
  - mcp
---

# Dive Makeup：仅 30MB 的纯 Go 开源桌面实时语音视觉 AI 伴侣（Skydive 平替）

> 来源：X 收藏 [@xqliu 的推文](https://x.com/xqliu/status/2134627377007493178)（结合官方仓库 `web-casa/divemakeup` 文档整理）。

## 这是什么

[Dive Makeup](https://github.com/web-casa/divemakeup)（`divemakeup`）是一个 Apache 2.0 开源、净室实现的跨平台桌面实时视觉语音 AI 助手与可控 Computer Use 伴侣，被社区视为 **OpenAI Skydive 的开源替代品**。

它可以一边看你的屏幕、一边和你实时语音交流：你可以在屏幕上直接点击穿透标注告诉模型“看这里”，在开启授权后也可以让模型反过来操作鼠标键盘帮你干活。整个软件用 **100% 纯 Go + MyGo Native GPU** 编写（`CGO_ENABLED=0`，零 Electron），内存占用仅约 **30 MB**，原生支持 **macOS 14+、Windows 10/11 以及 Linux（Wayland 与 X11）**。

## 为什么值得深入了解

市面上多数闭源桌面 AI 伴侣存在三大局限：绑定单一操作系统、锁死自家云端订阅、给模型键鼠控制权时权限黑盒。Dive Makeup 在工程架构和安全控制上都给足了诚意：

- **极致轻量与跨平台**：放弃 Electron，关闭 CGO（Linux 下通过 `purego` 对接 Wayland Portal/PipeWire 与 X11，Windows 走 DXGI 截屏与 UIA 元素定位），分发和运行都非常干净；
- **模型自由（BYOK + 本地零成本）**：支持 Qwen Omni、Gemini Live、OpenAI、MOSS、Doubao、OpenCode Go，以及 Ollama、LM Studio、Lemonade、oMLX 等本地引擎；
- **四档安全控制 + 瞬间接管**：默认处于**只读模式（Read-Only）**，只能看和说，不会乱动你的鼠标键盘；只有在你放开权限后才允许操作，并提供独立审批进程、`<15ms` 人类瞬间接管与 **0-LLM LIFO 撤销机制**；
- **原生生态接入**：内置 13 个签名视觉 Skill，并完整支持 **MCP 2.0**（`stdio` 与 HTTP/SSE），可把外部工具直接挂给桌面伴侣使用。

## 核心原理与关键细节

| 维度 | Dive Makeup 实现方式 |
|---|---|
| 语言与图形栈 | 100% 纯 Go（`CGO_ENABLED=0`）+ MyGo Native GPU，无浏览器运行时 |
| 安全分级 | 4 档模式：`Read-Only`（默认） / `Ask First` / `AI Auto` / `Full Auto` |
| 视觉交互 | 实时屏幕流 + 点击穿透标注（click-through annotation）+ 悬浮岛 UI |
| 平台适配 | macOS 14+（Apple 签名公证 `.dmg`）、Windows 10/11（DXGI + HDR 色调映射 + UIA）、Linux（`.deb`/`.rpm`/AUR） |
| 工具扩展 | MCP 2.0 双向集成，支持一键打印适配 Claude / Cursor / Codex / OpenCode / Antigravity 的 MCP 配置 |

## 怎么上手 / 实操建议

### 1. 直接下载预编译安装包（推荐）

前往 [GitHub Releases](https://github.com/web-casa/divemakeup/releases/latest) 或官网 [dive.makeup](https://dive.makeup) 下载对应平台包（下载后核对 `SHA256SUMS.txt`）。

### 2. 从源码构建并导出 MCP 配置

官方要求通过 `dive-launcher` 启动全部 7 个配套二进制：

```bash
# 构建全部子命令并启动
go build -o bin/ ./cmd/...
./bin/dive-launcher --lang en

# 一键生成可直接粘贴的 MCP 2.0 配置（支持 claude / cursor / codex / opencode / all）
./bin/dive-launcher --print-mcp-config --mcp-host claude

# 只读环境诊断
./bin/dive-launcher --doctor --json
```

**实操建议**：第一次使用时保持默认的 `Read-Only` 模式，把它当成“能看屏幕的语音结对编程/软件教程导师”来用，熟悉响应延迟与识别精度后再考虑在低风险任务上切到 `Ask First`。

## 局限与避坑

- **认准官方下载渠道**：官方 README 特别警示，只有 `dive.makeup` 和 `github.com/web-casa/divemakeup` 是官方来源，诸如 `divemakeup.cn`、`divemakeup.com` 等域名与官方无关，切勿从非官方站下载二进制。
- **源码构建对 Go 版本要求较新**：从源码自行编译需要新版 Go 工具链（README 标明 Go 1.27.5 + `GOTOOLCHAIN=local`），普通用户优先使用 Releases 预编译包。
- **实时屏幕 + 语音的隐私边界**：如果接入云端多模态 API（BYOK），屏幕画面会发送到对应模型厂商，涉及密码管理器、私密聊天或敏感代码时请暂停共享或切换到本地模型后端。

## 参考链接

- 原推文：[@xqliu](https://x.com/xqliu/status/2134627377007493178)
- GitHub 仓库：[web-casa/divemakeup](https://github.com/web-casa/divemakeup)
- 官方网站：[dive.makeup](https://dive.makeup)
