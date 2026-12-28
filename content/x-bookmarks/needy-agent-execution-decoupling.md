---
title: "Needy：把 Agent 的“推理、运行、执行”三件事拆开的系统层执行路由"
description: "Needy 由 @luoling8192 与 @ayakaneko 开发，在操作系统层把 Agent 进程与命令执行环境解耦：Agent 跑在隔离的 VM/容器里，命令按规则路由到容器、Mac Mini 等不同执行器，还能直接拒绝 git push，对 Agent 透明、无需逐个适配 MCP。"
date: 2026-12-28
tags:
  - x-bookmarks
  - ai-agent
  - sandbox
  - firecracker
  - kubernetes
  - codex
  - devops
  - infra
---

# Needy：把 Agent 的“推理、运行、执行”三件事拆开的系统层执行路由

> 来源：X 收藏 [@luoling8192 的推文](https://x.com/luoling8192/status/2137239143902249356)（结合作者同串回复、[nekomeowww/rc](https://github.com/nekomeowww/rc) 仓库 README，以及 rc 中公开的 needy 客户端 Go 包文档 [`pkg/needy`](https://pkg.go.dev/github.com/nekomeowww/rc/pkg/needy)、[`pkg/needy/profile`](https://pkg.go.dev/github.com/nekomeowww/rc/pkg/needy/profile) 整理，核对于 2026-12-28）。

## 这是什么

起因是另一条推文介绍的 [Agent Share](https://x.com/object_nullll/status/2137190342546141430)：一个 DeepSeek Harness（DSH）插件，可以把自己的 Claude Code、Codex 等 Agent “借”给朋友——Agent 还跑在出借人的电脑上，但读写的是借用人电脑上的文件、执行命令也用借用人的环境。

[@luoling8192](https://x.com/luoling8192)（RainbowBird / 洛灵）看到后介绍了他和 [@ayakaneko](https://x.com/ayakaneko) 之前做的同类东西 **Needy**，并说它“更激进一点”：

- **直接在操作系统层面把 Agent 和执行环境解耦**。
- 例子：让一个跑在 Linux 上的 Codex，**单元测试在 Linux 容器里跑、iOS 应用在 Mac Mini 上编译，同时禁止它执行 `git push`**。
- 整个过程**对 Agent 透明**，不需要为每个 Agent 单独适配 MCP。

作者在回复里给了一个好理解的比喻：可以把它理解成“把 Codex 放进容器里”，但当你在 Mac Mini 上使用 needy 时，Agent 实际在远程容器里运行，**它的系统调用会被传回 Mac Mini 上执行**，效果就像 Codex 本身跑在 Mac Mini 上一样。

他的核心观点是一句话：

> 模型在哪里推理、Agent 在哪里运行、命令在哪里执行，应该是三个可以独立决定的问题。

同一串里作者还提到配套项目 [rc](https://github.com/nekomeowww/rc)：“如果说 Needy 解决了 Agent 在哪里执行的问题，那么 rc 解决的就是如何管理这些执行环境的问题。”

## 为什么值得深入了解

今天主流的 Coding Agent（Codex、Claude Code 等）默认假设“Agent 进程所在的机器 = 执行命令的机器 = 文件所在的机器”。这带来几个常见痛点：

| 痛点 | 常见做法 | Needy 的思路 |
| --- | --- | --- |
| 想让 Agent 在隔离环境里跑，但又要用宿主机的工具链 | 把整个项目和工具链搬进沙箱 | Agent 在 VM/容器里，命令按规则路由回宿主机或别的执行器 |
| 一个任务需要多种平台（Linux 测试 + macOS 编译 iOS） | 给 Agent 写专门的 MCP 工具 / SSH 脚本 | 在 profile 里按命令模式把不同命令送到不同执行器 |
| 不想让 Agent 做某些危险操作（如 `git push`） | 依赖 Agent 自身的权限提示 | 在执行层用命令规则直接拒绝，Agent 绕不过去 |
| 每换一个 Agent 都要重新适配 | 为每个 Agent 写插件或 MCP | 工作在系统调用 / 进程层，对 Agent 透明 |

这和 Agent Share 是同一类问题的两种粒度：Agent Share 在 Harness 插件层解决“借 Agent”，Needy 则下沉到 OS/进程层，变成通用的**执行路由**能力。对自己有 PVE、Mac Mini、云主机等多台机器的人来说，这种“Agent 跑哪儿都行、命令该去哪儿就去哪儿”的模型很有参考价值。

## 核心原理与关键细节

> 说明：截至核对时，我没有找到 needy 本体公开的源码仓库或官方文档；下面的细节来自作者推文，以及 rc 仓库里公开的 needy **客户端**包文档（其中注明 profile 结构对应 needy v0.0.20，直到 v0.0.22 未变）。字段含义以包文档注释为准，具体写法请以 needy 官方发布为准。

### 1. 三个角色：daemon、actor、executor

从 rc 的 `pkg/needy` 包可以看出 needy 的基本组成：

- **daemon（守护进程）**：控制面，管理 run（一次运行）、runner（运行节点）的注册和凭据，提供控制地址和一个 **gateway（网关）**。
- **actor（行动者）**：真正跑“驱动程序”（也就是 Agent 本身，例如 Codex）的那台机器。包文档里 actor 的 driver 有：
  - `linux-firecracker`：Firecracker microVM（需要 `/dev/kvm`）；
  - `linux-container`：OCI 容器；
  - macOS 上的 Virtualization.framework VM（通过 vfkit），以及 `macos-apple-container`（Apple 的容器方案）。
  - actor runner 的说明是“在一个 Firecracker VM 里服务一个 actor，actor 结束后退出”。
- **executor（执行器）**：被路由过来的命令真正运行的地方，可以绑定到某个 runner，也可以通过 `exec:<command>` 或 `unix:<path>` 连接外部的桥接端点；driver 默认是 `native`（直接在 runner 本机执行），也可以是 `linux-container`（还可选 gVisor `runsc` 运行时）。

也就是说：**Agent 在 actor 里“以为”自己在本地执行命令，needy 在下面根据规则把命令送到对应的 executor 去跑**，并把结果送回来。

### 2. 命令路由规则（commands）

profile 中最关键的是 `commands` 规则列表，包文档里的语义是：

- 每条规则有一个 `match`，“写法就像它要匹配的命令”，例如 `git **`；
- 可以加 `when` 条件：参数中是否包含某些 flag、环境变量、祖先进程是否匹配某个命令模式（`under`）、是否有 TTY 等；
- 动作包括：`to`（送到 `actor` 本地或某个 executor）、`deny`（带一段提示信息直接拒绝）、`wrap`（在命令外面再包一层命令）、为该命令追加文件映射、`use` 复用预设、`final`（命中后停止继续匹配）；
- **所有命中的规则会按顺序生效**；没有任何规则放置的命令走 `default_executor`，未设置时就在 actor 本地跑。

推文里的例子可以对应成这样一份**示意** profile（字段名来自包文档，仅用于理解，不保证可直接运行）：

```yaml
# 示意：Agent 跑在 Linux microVM 里
actor:
  driver: linux-firecracker
executors:
  linux-test:            # 跑单元测试的 Linux 容器
    driver: linux-container
  mac-builder:           # 一台 Mac Mini 上的 runner
    runner: mac-mini
commands:
  - match: git push **
    deny: "这个环境里禁止推送，请让人类来推。"
  - match: xcodebuild **
    to: mac-builder
  - match: go test **
    to: linux-test
```

### 3. 文件：host_fs 投影与文件映射

命令跑在别处，文件就必须“看起来在同一个地方”。needy 提供两种机制：

- **`host_fs`**：把某个执行器的文件系统按**原路径（identity path）投影**进 actor，可以是 `true/false` 简写，也可以是表形式，设置是否可写、工作目录如何选择等。它自带排除预设：`default` 会排除凭据、缓存/回收站等敏感路径，`minimal` 只排除系统钥匙串路径，`none` 不排除。这个默认值很值得注意——**默认就不把凭据目录暴露给 Agent**。
- **files（文件映射）**：每个映射是 host、actor、`executor:NAME` 三者之间的复制进入、挂载、回写或 `sync`。`sync` 模式会先把存储拷进来，结束时做**三方合并**；冲突可以按路径模式选择保留存储侧、运行侧、按行合并，或交给自定义 merge driver。过滤规则采用 rclone 风格的有序 `+`/`-` 规则。
- 另有 `workspace`：Agent 要操作的那个目录，needy 由它自动推导出映射和路径对应关系。

### 4. 网络出口走网关

actor 的网络“只能通过 actor gateway 访问外部”，还可以声明以 `NAME.needy` 访问的纯 HTTP 服务；actor runner 支持把网关上游再接到 SOCKS5 代理。rc 在集成时甚至会拒绝 profile 里的 `actor.network.services`，理由是其 URL 会绕过网关的出口策略。也就是说，**网络边界也是由执行层而不是 Agent 自觉来控制的**。

### 5. 内置故障注入（chaos）

profile 还支持 `faults`：可以针对命令执行、文件访问（返回指定 errno）、网络连接/请求等注入故障，按概率、第 N 次命中、或运行开始后某个时间窗口触发，并用 seed 保证可重放。这对“测试 Agent 在环境出错时会不会乱来”非常有用——这一点在同类 Agent 沙箱里并不常见。

### 6. rc：管理执行环境的那一半

[rc](https://github.com/nekomeowww/rc) 是同一作者圈的另一个开源项目（Apache-2.0，仍在快速迭代，CRD 为 `v1alpha1`）：基于 Kubernetes 的持久化开发工作区与 Agent 沙箱。

- Git 仓库镜像到 PVC，Worktree 通过 **CSI 卷克隆**分支出来，无需重复 clone；
- 长期存在的 Workspace Pod，由 `rc-kube` 托管进程，终端断开也不丢；支持休眠与恢复；
- 可选的数据面网关，兼容 **E2B（`envd`）和 OpenSandbox（`execd`）SDK**，走 SPIFFE/SPIRE mTLS；
- Workspace 可以跑在 Linux、Windows、macOS 节点上，支持 GUI 和 Computer Use；
- 代码里已经有 needy 集成：rc 会把 needy daemon、actor runner、executor runner 部署到集群上，并为 runner 签发凭据。

两者合起来的分工就是作者那句话：**Needy 决定命令在哪里执行，rc 管理这些执行环境本身**。

## 怎么上手 / 实操

1. **先理解概念**：读作者推文串和 Agent Share 的推文，弄清“推理位置 / Agent 运行位置 / 命令执行位置”三分的思路。
2. **看 profile 结构**：在 [`pkg/needy/profile`](https://pkg.go.dev/github.com/nekomeowww/rc/pkg/needy/profile) 里浏览 `Actor`、`Executor`、`Rule`、`HostFS`、`FileMapping`、`Fault` 等类型的注释，这是目前能公开看到的最完整的 needy 配置说明。
3. **想试 rc**：README 提供 Homebrew 安装 `rcctl`（`brew install --cask nekomeowww/rc/rcctl`）、Helm Chart 部署和本地 Kind 试用指南；注意 v0.52.2 起要求 Kubernetes ≥ 1.35，以及支持 CSI 卷克隆的 StorageClass。
4. **想试 needy 本体**：目前需要关注作者（@luoling8192、@ayakaneko）后续发布的仓库或文档；在拿到官方说明前，不建议照着上面的示意 YAML 直接部署。
5. **不用 needy 也能借鉴的做法**：哪怕继续用现有工具，也可以按同样思路设计：Agent 放在隔离 VM 里，危险命令（`git push`、发布、删库）在执行层统一拦截，平台相关构建交给专门的远程执行机。

## 局限与避坑

- **本体资料有限**：截至 2026-12-28，我没有检索到 needy 的公开源码仓库或官方文档，版本号（v0.0.20–v0.0.22）也说明它还很早期；本文的机制细节来自 rc 的客户端包注释，可能随版本变化。
- **依赖虚拟化能力**：Firecracker 驱动需要 `/dev/kvm`；在嵌套虚拟化受限的云主机或 PVE 虚机里要先确认 KVM 是否可用。
- **透明 ≠ 无成本**：命令和文件跨机器路由会引入延迟；大仓库的文件同步、三方合并冲突都需要认真配置过滤和冲突规则。
- **安全边界要自己设计**：规则是“所有命中都生效”，顺序和 `final` 用错可能导致漏拦；`host_fs` 若改成 `exclude_preset: none` 会把凭据目录暴露给 Agent。
- **rc 门槛高**：它面向 Kubernetes 集群（需要较新的 K8s、containerd 与 CSI 克隆能力），更适合团队/平台场景，个人单机用户可能过重。

## 参考链接

- 原推：[@luoling8192 介绍 Needy](https://x.com/luoling8192/status/2137239143902249356)
- 作者补充：[Agent 在远程容器运行、系统调用回到 Mac Mini 执行](https://x.com/luoling8192/status/2137241806928781655)
- 作者补充：[rc 负责管理执行环境](https://x.com/luoling8192/status/2137242095601824241)
- 引用推文：[@object_nullll 介绍 Agent Share（DSH 插件）](https://x.com/object_nullll/status/2137190342546141430)
- rc 仓库：<https://github.com/nekomeowww/rc>
- needy 客户端包文档：<https://pkg.go.dev/github.com/nekomeowww/rc/pkg/needy>
- needy profile 结构文档：<https://pkg.go.dev/github.com/nekomeowww/rc/pkg/needy/profile>
