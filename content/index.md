---
title: ナレッジベース
description: 技術、ツール、サービスに関する記事一覧。
---

# ナレッジベース

技術の実践、ツールの設定、サービスの運用に関する記事をまとめています。

<!-- この下の一覧は scripts/generate-index.mjs が自動生成します。 -->

## AI Agent

- [[ai-agent/为什么值得订阅-ai-agent|为什么值得订阅 AI Agent：从聊天工具到真正的工作伙伴]]：AI Agent 和普通聊天机器人的区别、适合订阅的场景、成本判断，以及如何用一个小任务开始。
- [[ai-agent/minicpm5-linux-ollama|Linux 安装 Ollama 并运行 MiniCPM5：从下载到第一次对话]]：在 Ubuntu 或 Debian 下载并校验 Q4_K_M，启动 Ollama、导入 GGUF，再用中文对话和 API 检查模型与生成速度。
- [[ai-agent/minicpm5-ollama-pi|MiniCPM5 换机部署手册（Ollama + Pi）]]：下载并校验 Q2_K 和 Q4_K_M，配置本地推理与 Pi Agent，参考 HX90 上的速度和 token 用量。

## Hermes Agent

- [[hermes-agent/index|Hermes Agent]]：Hermes Agent 的公开使用说明、工作约定与隐私边界。
- [[hermes-agent/state-db-backup-design|Hermes state.db 备份与恢复设计要点]]：安全制作 Hermes SQLite 状态库快照、处理全文索引并验证恢复的通用方法。
- [[hermes-agent/使用指南|Hermes Agent 使用指南]]：Hermes Agent 的核心能力、常见任务方式和结果验收原则。
- [[hermes-agent/工作约定|Hermes Agent 工作约定]]：Hermes Agent 与用户之间目前确认的公开协作规则与术语。
- [[hermes-agent/隐私与公开知识库边界|Hermes Agent 隐私与公开知识库边界]]：面向公开网站的内容脱敏规则，以及 Hermes 记忆、技能和知识库的边界。

## X 收藏

- [[x-bookmarks/ranix-ai-written-unix-like-kernel|Ranix：大半代码由 AI 写出的实验性类 Unix 内核，能直接跑原版 Debian、Ubuntu 和 Arch]]：Ranix 是 EUPL-1.2 开源的实验性类 Unix 内核。自 2026 年 11 月起 AI 智能体参与写补丁，每次改动都要附带一条没有它就会失败的测试，并由维护者签名；它能直接运行发行版原样提供的 Debian、Ubuntu 和 Arch 用户态。
- [[x-bookmarks/tailremote-tailscale-native-remote-desktop|TailRemote：约 0.5 MB 的原生远程桌面被控端，用自研 C11 WebRTC 经 Tailscale 或局域网直连浏览器]]：TailRemote 是 AGPL-3.0 开源的原生远程桌面被控端，安装包约 0.5 MB，用自研纯 C11 的 TailRTC 和画质引擎 TailVision，把最高 120fps 的硬件 HEVC 画面经 Tailscale 或局域网送到任意浏览器。
- [[x-bookmarks/obelisk-cli-local-agent-session-memory|Obelisk CLI：把 17 种 Coding Agent 的会话收成可跨机检索的本地记忆库]]：Obelisk 把 Claude Code、Codex、Pi 等 17 种 coding agent 的历史会话索引进本地 SQLite，支持跨机增量同步、agent 检索和无损 trace 导出。
- [[x-bookmarks/anyremote-mygo-native-remote-desktop|AnyRemote：用 MyGo 做的原生跨端远程桌面，面向手机操控电脑与 AI 会话]]：AnyRemote 是基于 MyGo 原生界面的跨端远程桌面，可把电脑桌面适配成手机比例，并提供常驻终端、语音输入，以及经 Tailscale 等组网的加密直连。
- [[x-bookmarks/telegram-tinyasr-offline-speech-recognition|Telegram TinyASR：单语言包约 30–38 MiB 的 Rust 离线端侧语音识别]]：TinyASR 是 Telegram Android 集成的开源离线语音识别库，用 Rust 运行按语言分包的 INT4 量化模型，在手机、电脑和浏览器中提供实时转写与录音精校。
- [[x-bookmarks/needy-agent-execution-decoupling|Needy：把 Agent 的“推理、运行、执行”三件事拆开的系统层执行路由]]：Needy 由 @luoling8192 与 @ayakaneko 开发，在操作系统层把 Agent 进程与命令执行环境解耦：Agent 跑在隔离的 VM/容器里，命令按规则路由到容器、Mac Mini 等不同执行器，还能直接拒绝 git push，对 Agent 透明、无需逐个适配 MCP。
- [[x-bookmarks/mac-mirroring-tailscale-remote-desktop|Mac Mirroring：基于 Tailscale + ScreenCaptureKit 的开源免费 Mac 远程控制方案]]：Mac Mirroring 用 Mac 菜单栏小程序抓屏并以 H.264 硬编码推流，经 Tailscale 内网和 TLS-PSK 加密直连 iPad、iPhone、Android 或另一台 Mac，无账号、无中转服务器、GPL-3.0 开源。
- [[x-bookmarks/agent-wechat-open-source-wechat-client|Agent WeChat：用 Rust 直连协议、可接 CLI/HTTP API/AI 智能体的开源微信客户端]]：Agent WeChat 基于官方 Linux 版微信的实现，用 Rust 直接与微信服务器通信，把桌面端、wx 命令行、HTTP/WebSocket API 和 OpenClaw 智能体插件统一到同一个后端。
- [[x-bookmarks/lispm-emacs-lisp-agent-harness|LispM：把 GNU Emacs 变成 AI 智能体运行时的开源 Lisp Machine 工作站]]：LispM 让 AI 智能体直接运行在 GNU Emacs 内部：对话是 Org 文档，工具是 Elisp 函数，审批是 TODO 状态，记忆是 Git 仓库，并提供多 Agent 消息总线与经典风格桌面。
- [[x-bookmarks/divemakeup-open-source-skydive|Dive Makeup：仅 30MB 的纯 Go 开源桌面实时语音视觉 AI 伴侣（Skydive 平替）]]：100% 纯 Go、零 Electron、支持 macOS/Windows/Linux 的视觉语音 AI 助手，默认只读安全分级，支持屏幕穿透标注、Computer Use、BYOK 与 MCP 2.0。
- [[x-bookmarks/edgessh-cloudflare-workers|EdgeSSH：纯跑在 Cloudflare Workers 上的开源无服务器 WebSSH 与 SFTP 工作台]]：基于 Cloudflare Workers + Durable Objects + D1 + TCP Sockets 的单管理员 SSH 工作台，免维护中转 VPS，支持 SFTP 与 CLI/Agent 调用。
- [[x-bookmarks/fxtwitter-api-v2|FxTwitter API v2：免登录、免 Key 让 AI Agent 读取 X 公开帖子]]：开源项目 FxEmbed 提供的免费公开 X 数据接口，支持单条推文、万字 X Article、串推与博主主页，适合给 Coding Agent 读 X 链接。
- [[x-bookmarks/google-gemini-api-cli|Google 官方 gemini-api CLI：用单二进制把 Gemini 多模态与托管 Agent 接入任意 Coding Agent]]：Google 开源的 Go 单文件无状态命令行工具，支持图片/视频/音频/音乐生成、文件分析与 Deep Research，一条命令安装 Skill 到主流 Agent。
- [[x-bookmarks/guesthouse-linux-windows-gpu-vm|Guesthouse：免显卡直通，让宿主机与多台虚拟机共享同一块主 GPU]]：ruxnlabs/guesthouse 通过 Hyper-V GPU-PV 与零拷贝帧路径，在 Linux/Windows/macOS 宿主机上实现近原生 3D、CUDA 与硬件编解码虚拟机。
- [[x-bookmarks/hoshi-reader-desktop-japanese-reader|Hoshi Reader Desktop：开源原生跨平台日文竖排 EPUB 阅读与查词桌面端]]：基于 Rust + Tauri 的开源日文电子书桌面阅读器，支持竖排（縦書き）、Yomitan 词典弹窗查词、Anki 制卡与多端同步。
- [[x-bookmarks/local-ai-voice-to-text-zh-en|零订阅费替代 Wispr Flow：voxtype + faster-whisper 本地极速中英混合语音输入方案]]：200 行 FastAPI 配合 RTX 3090 上的 large-v3-turbo，实现 0.3–0.8 秒往返延迟、自动防幻觉与 fcitx5 兼容的本地语音听写工作流。
- [[x-bookmarks/mobiinfer-mobile-llm-inference|MobiInfer：16GB 安卓手机本地高速跑通 35B MoE 大模型的端侧 NPU 推理框架]]：上海交大 IPADS 实验室开源的安卓端侧推理框架，结合高通 Hexagon NPU、闪存流式加载与弹性专家缓存，在手机上跑出 45–76 tok/s。
- [[x-bookmarks/nowledge-mem-bridge|Nowledge Bridge：放在上下文层的跨工具 Agent 通信邮箱]]：Nowledge Mem 推出的克制型 Agent-to-Agent 通信方案，让 Claude Code、Codex 与个人助理在授权范围内直接传话与交接任务。
- [[x-bookmarks/strata-0-2-37-qwen4-local-inference|Strata 0.2.37 发布：Qwen4-35B-A3B 本地推理全平台满血提速解析]]：MIT 开源本地大模型引擎 Strata 合并 340 个社区 PR，带来零环境变量全平台调优、显存溢出 CPU 并发补位与 Apple Silicon DFlash 2 默认开启。
- [[x-bookmarks/webxtract-94k-html-model|Webxtract：不到 100KB 的专用 HTML 正文提取小模型]]：零运行时依赖、CPU 上中位耗时仅 4ms 的开源 HTML 结构化提取库，用量化决策树替代脆弱规则与昂贵大模型。

## サービス

- [[services/tailscale-exit-node|PVE 部署双实例 Tailscale Exit Node 穿透回日本完整指南与排障手册]]：记录在 Proxmox VE 上同时运行两个隔离 Tailscale Exit Node 的原理、netns 配置、真实 iptables NAT 故障复盘、6 步自助排障手册，以及性能优化、macOS Tailscale + Clash Verge Rev 分流与 Codex 代理排障方案。
- [[services/svc-grok-bot-wake|SVC 检测与唤醒 grok-bot 的实现说明]]：说明 SVC 如何通过 Tailscale 探测 grok-bot、在离线时调用安全 webhook，并区分页面刷新、缓存采样和每 30 分钟的自动检查。
- [[services/reverse-proxy-guide|反向代理使用指南：Tailscale Serve 与 Nginx]]：解释反向代理的请求流向，并记录 Tailscale Serve 的 tailnet 内 HTTPS 转发、常用命令、安全边界、Nginx 配置模板和故障排查。
- [[services/syncthing|本机 Syncthing 文件同步服务]]
- [[services/xserver-domain-email-setup|日本 Xserver 域名申请与企业邮箱搭建指南]]：参考 Xserver 官方文档，从域名申请、绑定、邮箱账号创建到 IMAP/SMTP、SPF、DKIM、DMARC 和安全检查的完整流程。
- [[services/xserver-japan-initial-architecture|日本 Xserver 初期架构：先把边界搭对，再考虑扩容]]：面向日本用户的 Xserver VPS 初期部署架构，包含入口层、应用层、数据层、备份、安全边界和后续演进路线。
- [[services/docker-backups|Docker 服务备份与恢复手册]]
- [[services/docker-overview|本机 Docker 服务总览]]
- [[services/immich|Immich 相册服务]]
- [[services/opencode2api|OpenCode2API（未运行）]]
- [[services/paperless|Paperless-ngx 文档管理服务]]
- [[services/webmail|NAS 邮件客户端 Snappymail 部署与多邮箱配置]]

## ツール

- [[tools/wsl-neovim-split-search-troubleshooting|WSL 中 Neovim 分屏独立搜索无效排查]]：检查 WSL 实际加载的 Neovim 配置、Git 与子模块版本，并用最小复现区分配置未更新和运行时行为问题。
- [[tools/git-hooks自动生成文档目录|用 Git Hook 自动生成 Markdown 文档目录]]：通过 pre-commit 在提交前扫描文章、更新首页目录，并理解 Git 暂存区、提交钩子与 CI 兜底之间的关系。
- [[tools/cosmic-desktop-evaluation|COSMIC 桌面作为 Inua 目标环境的评估]]：核对 COSMIC Epoch 1.11、Debian 13 可用性、Wayland 协议、窗口管理接口与逐窗捕获，判断 Inua 接入条件。
- [[tools/Magpie-模型网关使用指南|Magpie 模型网关使用指南]]：安全管理本机 AI 模型供应商、模型目录和 Agent 路由的实用手册。
- [[tools/wayland-compositor-inua|满足 Inua 依赖的 Wayland compositor 对比]]：对比具备 layer-shell 与窗口管理接口的 Wayland compositor，说明 Inua 适配条件、复核方法和选型取舍。
- [[tools/音乐库整理与联网元数据匹配流程|音乐库整理与联网元数据匹配流程]]：从 SMB 音乐共享盘开始，安全整理目录、识别异常文件、补全标签并匹配专辑封面。

## プロジェクト

- [[projects/pve-to-debian-in-place|将 PVE 宿主机原地改为普通 Debian：调查与迁移方案]]：记录一台 Debian 13 / PVE 9 宿主机的只读调查结果、原地去除 PVE 的可行性、启动与显卡依赖，以及保留回滚能力的分阶段迁移方案。
- [[projects/windows11-wsl-nvim-setup|Windows 11 + WSL Ubuntu 24.04 开发环境部署记录]]：记录 PVE 上 Windows 11 虚拟机、远程桌面接入、WSL 与 dotfiles/chezmoi/Neovim 配置同步的当前进度、已核实事实和后续资料需求。
- [[projects/sambalite-nas-download|SambaLite：从 NAS 下载音乐到 FiiO JM21 TF 卡]]：记录 192.168.3.10 NAS、media 账号、NAS/Media/music 路径、FiiO JM21 TF 卡和 SambaLite 首次递归下载的完整配置与维护方法。
- [[projects/index|个人项目]]：正在构思、验证或持续开发的个人项目。
- [[projects/miyako|Miyako：原生 Android NAS 音乐播放器]]：将 NAS 音乐同步到 Android 本地音乐库，并基于成熟原生播放器继续开发。
- [[projects/miyako-sync-research|Miyako：Android NAS 同步底座调研]]：现成 Android SMB/NAS 同步项目的候选底座、技术路线和 Fork 评估。
- [[projects/cindy-debian-host|Cindy 在 Debian 上的运行与凭据故障恢复]]：记录 Cindy 桌面端与 cindy-host 在 Debian 测试机上的运行方式，以及 2026-11-06 因 safeStorage 主密钥被重建导致的「模型无法选择、发消息没有反应」的排查、修复与长期防护。
