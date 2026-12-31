---
title: "Obelisk CLI：把 17 种 Coding Agent 的会话收成可跨机检索的本地记忆库"
description: "Obelisk 把 Claude Code、Codex、Pi 等 17 种 coding agent 的历史会话索引进本地 SQLite，支持跨机增量同步、agent 检索和无损 trace 导出。"
date: 2026-12-31
tags:
  - x-bookmarks
  - obelisk
  - coding-agents
  - memory
  - sqlite
  - local-first
---

# Obelisk CLI：把 17 种 Coding Agent 的会话收成可跨机检索的本地记忆库

> 来源：X 收藏 [@saladday 的推文](https://x.com/saladday/status/2137941557945008191)，该推引用了 [@QuantumTransf 发布的 Obelisk CLI v1.0.0-rc.1](https://x.com/QuantumTransf/status/2137752974634213425)。下文结合 [tommy0103/obelisk](https://github.com/tommy0103/obelisk) 的中英文 README、CLI 说明、USF v1 规范和 1.0 性能 PR 核对，核对于 2026-12-31。

## 这是什么

Obelisk 是一个本地优先的 coding agent 记忆与会话归档工具。它不替你再写一份摘要，而是把散落在各个工具隐藏目录里的原始会话，收进同一个 SQLite + FTS5 库，再让 agent 自己去查。

截至 2026-12-31，npm 上的 CLI 最新版是 **`@obelisk-apps/cli@1.0.0-rc.1`**，发布于 2026-12-28。仓库许可证是 AGPL-3.0。GitHub Releases 上的桌面应用最新稳定版仍是 2026-10-08 的 v0.2.5，和 CLI 的 1.0 RC 不是同一个版本号，不要混为一谈。

它目前索引 17 种 harness：Antigravity、Antigravity CLI、Claude Code、Codex、CodexHost Antigravity、GitHub Copilot、DeepSeek Harness、Devin、DS Bot、Hermes Agent、Kiro、Kimi Code、MiniMax Code、OMP、OpenCode、Pi 和 ZCode。所有来源写入同一套 schema，每行带 `source`；非 Claude 的 ID 会加上 provider 前缀，避免撞车。

@saladday 的收藏评价是：这是他用过最好的 memory 产品，轻量、侵入性小。他举的用法是，让 agent 用很少的 token，在任意一台设备上找到自己在另一台设备上的某次 session，再把那次工作接回来。原发布帖把这件事说成：代码有 Git，造出这些代码的几千个 agent session 却没有对应的 `git log`。

## 为什么值得深入了解

**它把“记忆”理解成对原始 session 的检索，而不是又一个摘要黑盒。** 发布帖的说法是，memory 只是 session 数据的一种消费方式。真正缺的是像 Git 管理代码一样，把试错、被否决的方案和 tool call 现场留下来。Obelisk 的查询路径也按这个思路设计：你提问，agent 现场写一段 JS 查询，执行 `obelisk --query`，拿到 JSON，再用自然语言回答。默认查询面包括 `overview()`、`sessions()`、`search()`、`messages()`、`memories()`、`summaries()` 和 `sql()`，另外还有 `fileHistory()`、`failures()`、`subagents()`、`raw()` 这类专题 helper。

**它覆盖的不只是对话正文。** README 把采集内容分成几层：

| 数据层 | 采集内容 | 覆盖范围 |
| --- | --- | --- |
| Sessions | 标题、项目、时间戳、git 分支、来源 | 全部 17 个 provider |
| Messages | 文本、思考过程、模型、token 用量、父子链 | 全部 17 个 provider |
| Tool calls | 工具名、参数、文件路径、失败结果 | 全部 17 个 provider |
| Subagents | agent 类型、描述、完整子对话 | Claude Code、Codex、DeepSeek Harness、Devin、DS Bot、Hermes Agent、Kiro、Kimi Code、OpenCode、ZCode |
| Summaries | provider 产出的压缩与会话摘要 | Claude Code、GitHub Copilot、Devin、Hermes Agent、Kimi Code、Kiro、MiniMax Code、OMP、OpenCode、Pi、ZCode |
| Workflows | workflow 脚本、结果及各 agent 记录 | Claude Code |
| Memories | 经确认的长期结论及来源锚点 | 已注册的 markdown 文件 |

**跨机器是 1.0 RC 的重点，而且刻意不走公网。** 任意一台装了 CLI 的机器都可以跑 `obelisk serve`，其他笔记本或开发机用后台守护进程增量同步。服务拒绝绑定 `0.0.0.0`、`::` 和公网地址，只接受 Tailscale IP、本机回环或私有局域网地址。远程 `--query` 跑在 QuickJS-NG WASM 沙盒和 Node `--permission` 只读 worker 池里。跨机会话用 `<machine_id>@<session_id>` 命名，避免不同机器的会话 ID 冲突。

**会话本身被做成可交换的格式。** USF v1（Universal Session Format）是 Obelisk 的规范会话中间表示。`obelisk trace` 可以在 USF v1、Harbor ATIF 1.8、Hugging Face STS-Format，以及 13 种独立原始 transcript 之间转换、导出、导入和浏览。这样 session 不必锁死在某一个 harness 的日志格式里。

## 核心原理与关键细节

### 索引与两种存储模式

CLI 要求 **Node.js 22.13+**，使用 Node 内置的 `node:sqlite`，没有必需的运行时依赖。可选安装 `@parcel/watcher` 做原生目录监听，缺失时回退到轮询。默认数据库在 `~/.obelisk/obelisk.sqlite`。首次 `obelisk install` 会建库，README 写的是 100 个会话大约 5 秒，之后走增量刷新。

存储有两种模式：

- 默认 `external`：热表文本截断在 10,000 字符，`raw()` 需要完整原文时再回读磁盘上的源文件。
- `self-contained`：把压缩后的 USF turns 存进 `obelisk.sqlite`。原始 `.jsonl` 被清掉之后，会话仍可查询、用 `raw()` 展开，并用 `obelisk trace export` 导出。

切换命令是：

```bash
obelisk config session-storage-mode self-contained
```

切到 `self-contained` 后，新会话和新增内容立即按这个模式写入。若要批量升级仍能读到源文件的历史会话，再执行一次 `obelisk --build`。切回 `external` 不会删掉已经写成 self-contained 的会话。

有一个容易忽略的保留规则：如果来源工具能标记 rewind、切分支或压缩，Obelisk 会把被覆盖的旧记录标成 `inactive`。默认查询不返回它们，支持的 helper 可以用 `includeInactive: true` 打开。Pi、OMP、ZCode、OpenCode、Devin、Hermes Agent 等可以判定这类状态；Claude Code 和 Codex 的来源本身不记录 rewind 或分支状态，所以这两类历史不会按同样方式被标成 inactive。

### USF 的四层结构

USF v1 把一次会话拆成四层，避免把“这台机器上的路径”和“会话本身”绑在一起：

1. **`UsfEnvelope`**：传输和溯源信封，包括机器标识、原始路径、工作区和项目，以及可以写成 `{ "ref": "<turn_id>" }` 的回合引用。多机增量同步靠回合内容哈希只传新增或变更的回合。
2. **`UsfSession`**：与宿主机位置无关的会话本体，只有 6 个字段，包括格式版本、会话 ID、产生它的 harness、标题、是否由子 agent 启动，以及回合列表。
3. **`UsfTurn`**：以人的一次主动提交为边界。回合 ID 是按 RFC 8785 JCS 规范化后的 SHA-256 摘要。
4. **`UsfItem` / `UsfRun`**：一次模型生成调用是一等公民，单独记录模型和 token 用量，内部再按顺序放文本、推理和 tool call。子 agent 和多 agent workflow 用 `UsfRun` 表达。

导出默认使用 `--profile published`，会去掉本机路径和 inactive 分支。`local` 形态才保留完整的机器与工作目录信息。即便如此，消息和工具输出仍按原文保留，分享前要自己检查内容。

### 查询、长期记忆和写入仲裁

`/obelisk` skill 装好之后，可以直接问这类问题：

```text
/obelisk 上次 auth bug 最后到底改了哪些文件，为什么这么改
/obelisk 这个文件最近在哪些 sessions 里被反复修改
/obelisk 找出最近失败的 tool calls，它们分别发生在哪些任务里
```

如果检索结果里有值得长期保留的结论，agent 会提议写一份 markdown 记忆，等你确认后再用 `obelisk --attune` 注册。之后的会话通过 `memories()` 召回。`/obelisk recap` 是另一条可选流程，用来把一段时间的会话整理成周报或月报卡片，只有明确触发时才加载。

桌面应用 `Obelisk.app` 运行期间会独占本机索引写入。这时 CLI 查询保持只读，同机的 `obelisk serve` 会让出写入权，`obelisk compact` 也会拒绝执行，直到桌面端关闭。

### 性能数字要分开看

发布帖写：在 4.3 GB、60 万行的真实数据库上，原本 20 秒的查询被压到 15–25 毫秒，跨机查询端到端 200–300 毫秒。仓库里的性能 PR [#452](https://github.com/tommy0103/obelisk/pull/452) 给出的是另一组可核对的基准，对象是 4.31 GiB、2,895 个会话、603,340 条消息的库：

- 稀疏项目检索从首次约 1,609 ms 降到亚毫秒级。
- 按项目聚合从首次约 3,218 ms 降到约 41 ms。
- `failures()` 从首次约 175 ms 降到约 39 ms。
- 已部署的 0.5.0 CLI 在约 60 万条消息的库上，`SELECT COUNT(*) FROM messages` 首次约 10.4 ms，热查询约 4.3 ms。

这些数字说明 1.0 的覆盖索引、常驻只读连接和渐进统计确实针对多 GB 库做了优化，但它们不是发布帖那句“20 秒到 15–25 毫秒”的逐项复现。跨机 200–300 毫秒这一项，我没有在 README 或该 PR 里找到对应表格，应视为作者发布时的说法，而不是已经独立复测的结果。前导通配符的 `LIKE '%...%'` 仍然是全表扫描，关键词检索应走 `messages_fts` / `search()`。

## 怎么上手 / 实操

手动安装 CLI：

```bash
npm install --global @obelisk-apps/cli
obelisk --version
obelisk install
```

`obelisk install` 会安装来自 `tommy0103/obelisk-skill` 的 agent skill，默认装到当前项目。全局安装用 `obelisk install --global`。官方引导文档要求先确认范围，不要静默采用“仅当前项目”。macOS、Linux 和 WSL 也可以用仓库里的 `install.sh` 只装 CLI，它不会顺带安装 skill。

如果有多套 Claude Code 配置目录，可以在 `~/.obelisk/settings.json` 里设置 `providerRoots.claude`。显式数组会替换默认的 `~/.claude`，两边都要索引时需要把默认目录也写进去。

单机用起来之后，在 agent 里直接调用 `/obelisk` 加问题即可。

多机同步的公开流程是：

```bash
# 在作为中心库的机器上启动，绑定 Tailscale 地址
obelisk serve start --tailscale --machine-name Studio-Hub

# 在其他机器上执行上一步打印出来的接入命令
# 令牌只应出现在本机，不要写进公开文档或聊天记录
obelisk remote set <服务地址> --token <接入令牌> --name Travel-MBP

# 之后普通查询会透明地走远端全量库
obelisk --search "auth token refresh"

# 单次强制只查本机
obelisk --local --search "local-only check"
```

`serve start` 和 `remote set` 会注册用户级后台服务：macOS 用 LaunchAgents，Linux 用 `systemd --user`，Windows 用登录时计划任务，不需要 root。吊销某台客户端用 `obelisk serve revoke`，解绑并回到纯本地模式用 `obelisk remote clear`。

浏览和导出 trace：

```bash
obelisk trace view
obelisk trace export --source claude --format atif --out-dir ./atif-traces
obelisk trace view --session-id <id> --export-static ./site
```

`trace view` 在 `127.0.0.1` 启动查看器。运行期间，这台电脑上的其他用户也能打开这个地址。静态导出默认走 published 配置，但正文仍是原文，公开托管前要检查有没有密钥、路径或私人内容。静态站点需要通过 HTTP 服务打开，不要直接用 `file://`。

桌面端可以按 Sessions、Memory、Activity、Recap 和 Settings 浏览。预编译包目前面向 macOS 和 Linux amd64，见 GitHub Releases。

## 局限与避坑

- **1.0 仍是 RC。** npm 的 `latest` 已指向 `1.0.0-rc.1`，但名字里仍有 rc。桌面应用的 GitHub Release 停在 v0.2.5，不要用桌面版版本号判断 CLI 能力。
- **默认不是无损库。** `external` 模式的热表会截断到 10,000 字符，完整原文依赖源文件还在。如果会清理各 agent 的历史日志，应先切到 `self-contained`，并确认历史会话已经升级。
- **不要把服务暴露到公网。** 当前设计明确拒绝通配地址和公网绑定，定位是 Tailscale 或局域网。接入令牌属于凭据，服务端只保存 SHA-256 摘要。
- **静态导出不是自动脱敏正文。** published 配置去掉的是机器身份、源路径、工作目录和 inactive 分支，不会改写消息和工具输出。
- **部分 provider 不能当独立文件直接转换。** OpenCode、Hermes、Devin、ZCode 这类多会话 SQLite 存储，在独立文件参数上会失败；需要先建索引，再 `obelisk trace export --source <id>`。
- **老库压缩有磁盘前提。** 从 0.x 升级的库如果要跑一次完整 `obelisk compact`，数据库和临时目录在同一卷时，大约需要两倍数据库大小再加 256 MiB 空闲空间。桌面应用占用写入权时，这个命令会拒绝执行。
- **许可证是 AGPL-3.0。** 自己用没有问题；如果修改后通过网络向别人提供服务，需要按 AGPL 处理源码义务。

## 参考链接

- 收藏原推：https://x.com/saladday/status/2137941557945008191
- 发布原帖：https://x.com/QuantumTransf/status/2137752974634213425
- 源码：https://github.com/tommy0103/obelisk
- 中文 README：https://github.com/tommy0103/obelisk/blob/main/README.zh-CN.md
- CLI 说明：https://github.com/tommy0103/obelisk/blob/main/packages/cli/README.md
- USF v1 规范：https://github.com/tommy0103/obelisk/blob/main/docs/usf-spec.md
- npm：https://www.npmjs.com/package/@obelisk-apps/cli
- 1.0 性能 PR：https://github.com/tommy0103/obelisk/pull/452
