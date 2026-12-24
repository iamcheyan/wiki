---
title: "EdgeSSH：纯跑在 Cloudflare Workers 上的开源无服务器 WebSSH 与 SFTP 工作台"
description: "基于 Cloudflare Workers + Durable Objects + D1 + TCP Sockets 的单管理员 SSH 工作台，免维护中转 VPS，支持 SFTP 与 CLI/Agent 调用。"
date: 2026-12-24
tags:
  - x-bookmarks
  - cloudflare
  - infra
  - ssh
  - devtools
---

# EdgeSSH：纯跑在 Cloudflare Workers 上的开源无服务器 WebSSH 与 SFTP 工作台

> 来源：X 收藏 [@geekbb 的推文](https://x.com/geekbb/status/2135579427853771192)（引用 [@LemonMi17688111 推荐的 EdgeSSH](https://x.com/LemonMi17688111/status/2135570092314517725)）。

## 这是什么

[EdgeSSH](https://github.com/aozorae/EdgeSSH) 是一个 Apache 2.0 开源、面向个人管理员的**自托管 WebSSH 与服务器管理工作台**。它完全构建在 **Cloudflare Workers + Durable Objects + D1 + TCP Sockets** 之上，把浏览器终端（xterm.js）、SFTP 文件管理、主机加密凭据库、进程与资源监控以及远程 HTTP 服务预览整合在一个网页里，彻底省去维护一台传统 SSH 中转 VPS 的负担。

## 为什么值得深入了解

平时管理多台分散的 VPS 或云主机，往往面临几个麻烦：换设备没带私钥、传文件要另开 SFTP 客户端、想看服务器负载又得装监控 Agent，或者自己搭堡垒机却要多养一台机器并操心它的安全更新。

EdgeSSH 的技术亮点在于充分吃透了 Cloudflare 边缘计算原语：
- **零中转服务器**：利用 Cloudflare Workers 原生 TCP Sockets 直连公网 SSH；
- **连接复用**：每个 SSH 会话独占一个 **Durable Object**，终端、SFTP 文件传输、进程监控、端口转发共用同一条 SSH 连接，切换操作无需重复登录；
- **现代密码学与高上限**：支持后量子混合密钥交换 `mlkem768x25519-sha256`，单个工作区最多管理 **200 台主机**，SFTP 单文件上传支持到 **2 GiB**；
- **还能给本地 AI Agent 当 CLI 用**：自带 `edgessh` 命令行客户端，复用 Cloudflare Access 登录态，让本地 Agent 按需执行命令或拉取日志。

## 核心原理与关键细节

- **架构分层**：浏览器负责交互与 xterm.js 渲染；Cloudflare Worker 处理路由、认证和工作台 API；每个活跃 SSH 会话对应一个独立的 Durable Object，持有一条到目标服务器的 TCP Socket；主机配置与凭据存入 **Cloudflare D1**。
- **安全设计**：
  - **加密存储**：主机密码与私钥使用 **AES-256-GCM** 加密后落盘 D1，浏览器不长期保存 SSH 凭据；
  - **主机指纹校验**：首次连接必须人工确认 SSH Host Key Fingerprint，指纹变更时会强制再次确认；
  - **单管理员 + SSRF 防护**：不开放公开注册，无多租户攻击面；建连前校验目标解析结果，仅允许连接合规公网地址；
  - **无 Agent 监控**：直接通过已有 SSH 通道采集 CPU、负载、内存、Swap、进程列表和系统架构，无需在目标服务器部署额外监控程序。

## 怎么上手 / 实操建议

### 1. 通过 GitHub Actions 一键部署到自己的 Cloudflare 账户

1. Fork [aozorae/EdgeSSH](https://github.com/aozorae/EdgeSSH) 到自己的 GitHub 账号；
2. 在仓库的 Actions Variables / Secrets 中配置认证方式（二选一）：
   - **GitHub OAuth**（无需 Zero Trust）：设置 Variables `AUTH_PROVIDER=github`、`GH_CLIENT_ID`、`GH_ADMIN`，以及 Secret `GH_CLIENT_SECRET`（回调地址为正式域名 + `/auth/callback`）；
   - **Cloudflare Access**（默认）：设置 Variables `AUTH_PROVIDER=cloudflare` 和 `ADMIN_EMAIL`；
3. 在 GitHub Actions Secrets 添加 `CLOUDFLARE_API_TOKEN`；
4. 手动触发 `Deploy` Workflow，脚本会自动创建并编排 **Worker -> Durable Object -> D1 -> Migration -> Secrets -> Deployment**，无需手工抄写 Database ID 或生成加密密钥。

### 2. 本地 CLI 与 Agent 调用（Node.js 22.12+ & cloudflared）

```bash
npm --prefix cli ci
npm install --global ./cli
edgessh login --url https://ssh.example.com
edgessh hosts
edgessh exec "<主机名>" --json -- 'uname -a'
edgessh get "<主机名>" /var/log/app.log ./app.log
```

CLI 执行命令与文件传输均为按需建连、用完即断，并内置超时与输出上限，适合安全地接入本地 Coding Agent。

## 局限与避坑

- **明确信任边界：不是端到端加密（E2EE）**：官方在文档和 README 中反复强调，Worker 本身就是真正的 SSH Client，建立连接时必然会接触明文凭据与会话数据。**只应部署在你自己完全掌控且信任的 Cloudflare 账户中**，并给目标主机的 SSH 用户配置最小权限。
- **仅支持公网可达的 SSH 主机**：受 Cloudflare Workers TCP Sockets 和 SSRF 防护限制，无法直连未暴露公网的内网机器。
- **私钥格式与认证注意**：浏览器终端目前支持密码与**未加密的 OpenSSH 私钥**；若从旧版升级 GitHub OAuth，注意环境变量前缀已从 `GITHUB_*` 迁移为 `GH_*`（GitHub 保留了 `GITHUB_` 前缀导致无法设为 Actions Secret）。

## 参考链接

- 原推文：[@geekbb](https://x.com/geekbb/status/2135579427853771192) / [@LemonMi17688111](https://x.com/LemonMi17688111/status/2135570092314517725)
- GitHub 仓库：[aozorae/EdgeSSH](https://github.com/aozorae/EdgeSSH)
- 官方文档站：[edgessh-docs.pages.dev](https://edgessh-docs.pages.dev/)
