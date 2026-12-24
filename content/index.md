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

- [[x-bookmarks/fxtwitter-api-v2|FxTwitter API v2：免登录、免 Key 让 AI Agent 读取 X 公开帖子]]：开源项目 FxEmbed 提供的免费公开 X 数据接口，支持单条推文、万字 X Article、串推与博主主页，适合给 Coding Agent 读 X 链接。

## サービス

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
