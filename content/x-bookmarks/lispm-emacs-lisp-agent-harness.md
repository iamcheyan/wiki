---
title: "LispM：把 GNU Emacs 变成 AI 智能体运行时的开源 Lisp Machine 工作站"
description: "LispM 让 AI 智能体直接运行在 GNU Emacs 内部：对话是 Org 文档，工具是 Elisp 函数，审批是 TODO 状态，记忆是 Git 仓库，并提供多 Agent 消息总线与经典风格桌面。"
date: 2026-12-25
tags:
  - x-bookmarks
  - ai
  - agent
  - emacs
  - lisp
  - org-mode
  - mcp
  - open-source
---

# LispM：把 GNU Emacs 变成 AI 智能体运行时的开源 Lisp Machine 工作站

> 来源：X 收藏 [@huihoo 的推文](https://x.com/huihoo/status/2133467703331430864)（结合 [LispMachineLab/lispm](https://github.com/LispMachineLab/lispm)、[lispm-agent](https://github.com/LispMachineLab/lispm-agent) 的 README 与 DESIGN.org，以及官网 [lispm.ai](https://lispm.ai/) 整理）。

## 这是什么

[LispM](https://github.com/LispMachineLab/lispm) 是一个基于 **GNU Emacs** 构建的开源 AI 智能体运行时（agent harness）与经典风格桌面，许可证为 **AGPL-3.0-or-later**。它的核心主张和今天大多数编程智能体相反：通常编辑器只是智能体的客户端，循环、记忆、权限和调度都放在编辑器之外的独立程序里；LispM 则让 **Emacs 本身成为 harness**。

名字来自 1970 年代 MIT 的 Lisp Machine（CONS、CADR、Symbolics Genera 等）。在那些机器上，编辑器、操作系统和程序都是同一个“活镜像”（live image）里的 Lisp 对象。GNU Emacs 诞生于同一时期，并一直保留了这种可在运行中检查、修改自身的架构。LispM 把这套思路接到现代 AI 编程工作流上：

- **对话即文档（Conversations are documents）**：每个智能体的会话是一个 Org 文件，它同时也是发给模型的上下文；
- **工具即 Lisp（Tools are Lisp）**：工具是原生 Elisp 函数，外加 MCP 工具；
- **审批即 TODO（Approvals are TODOs）**：需要批准的命令或编辑以 Org TODO 条目等待，改状态就是批准或拒绝；
- **记忆即 Git（Memory is git）**：记忆、任务和会话以纯文本 Org 文件保存在本地，并由 Git 记录每次变更。

原推还把它和另外两个 Lisp 方向的项目做了区分：Autolith 是跑在 SBCL 里的独立神经符号内核，Modus-Lisp 是从裸机启动的纯 Common Lisp 系统；LispM 则直接把 Emacs 变成智能体的运行环境、多 Agent 消息总线和 Symbolics 风格的控制中心。

项目按层拆成多个仓库，顶层 `lispm` 仓库只是总入口和发布清单（`components.eld`）：

| 仓库 | 角色 |
|---|---|
| `lispm` | 顶层总入口与版本清单，当前清单版本 0.32.0 |
| `lispm-agent` | Emacs 内部的编程智能体：Org 会话记录、工具、MCP/ACP、技能、角色与多 Agent |
| `lispm-desktop` | 围绕 LispM Agent 的 Emacs 发行版，布局成经典风格桌面，含窗口管理、控制面板、应用商店、Finder、Stickies 和安装脚本 |
| `lispm-kernel` | Common Lisp（SBCL）后台运行时：`lispm-exec`、本地 HTTP、WebSocket、认证与安全 |
| `lispm-ui` | 纯界面与 SDK：经典控件、表单、布局、系统外观皮肤 |

独立应用从 `lispm-store` 安装，例如 Emacs 内的 WebKit 浏览器 `lispm-browser`、邮件、ComfyUI 工作流和手机远程控制 `lispm-remote`。智能体本身不依赖桌面，可以装进自己的 Emacs。

## 为什么值得深入了解

- **上下文变得可见、可编辑。** 多数智能体的上下文藏在聊天窗口或 JSON 日志里。LispM 的会话就是 Org 文件：删掉一个子树，智能体就“忘记”那段内容；给标题打上 `:ignore:` 标签，这段就不再发给模型；还可以自己加标题当私人笔记。上下文从黑盒变成了可以像文档一样整理的对象。
- **审批和状态都留在同一份记录里。** 工具调用是 TODO 条目，`WAITING` 改成批准或拒绝即可；审批决定会带时间戳写进会话记录的 `Approval` 小节，但不会发给模型。
- **记忆可审计、可回滚。** 记忆目录本身是 Git 仓库，记忆整合、自我修订都会形成提交。每一轮对 Git 项目的改动会在项目之外做快照，可用 `lispm-turn-diff` 查看、`lispm-revert-turn` 撤销。
- **Emacs 停止也不丢进度。** 每次请求前都会保存会话，待审批、排队消息和委派会一起恢复，被打断的一轮会等待继续；`M-x lispm-resume-agents` 可以恢复 Emacs 退出时仍在工作的智能体。
- **能把外部编程智能体接进同一条总线。** Claude Code、Codex 可以在 Emacs 的终端里运行，并与 LispM 自己的智能体互相发消息、调用 LispM 的工具和技能。
- **权限模型比较细。** 按读、写、Shell、执行 Lisp、网络/MCP 分类，默认读操作自动放行，写文件、Shell、`eval_elisp`、网页和 MCP 默认询问；Shell 命令和 MCP 服务器还可以放进沙箱。

官网公布了一组 **FrontierHarness 1.0** 评测：在 30 个容器化任务（Terminal-Bench 2.0 与 DeepSWE）上，与另外 12 个 harness 对比，LispM 通过 20/30（66.7%），与 Codex 并列第一；通过任务的中位耗时 3 分 24 秒，为表中最短。这是项目方自己发布的结果，任务数只有 30，差距往往只有一两个任务，适合当作参考，不宜直接当成普遍结论。

## 核心原理与关键细节

### 会话记录就是上下文

DESIGN.org 给出了会话文件的结构：

- `System`：系统提示，会话开始时固定下来；
- `User` / `Assistant`：用户消息与模型回复，回复下每个内容块一个子标题，思考块以原始 JSON 保存并折叠；
- 工具调用形如 `** DONE edit_file  a.el`，TODO 状态就是它的审批和执行状态，下面可以挂 `Preview`（等待审批时的 diff）、`Result` 或 `Error`；
- `Message from reviewer`：来自其他智能体的消息；
- `Event: after-save-hook`：由 hook 或定时器产生的事件；
- `Notes`：用户自己的笔记，无法识别的标题永远不会发给模型。

聊天界面模仿 Claude Code 的布局，但它是从这份 Org 缓冲区画出来的。把 `lispm-interface` 设为 `org`，就可以直接在 Org 文件里工作。模型写出的文件修改会流式显示在对应文件里，等待审批，被删除的行会加删除线（`lispm-show-edits`）。

### 角色、智能体与“角色人物”

- **角色（role）** 是一组指令、工具、策略和模型，用 `lispm-defrole` 定义，或写成 `~/.lispm/roles/` 下的 Org 文件。
- **智能体（agent）** 是某个角色在某个项目里的一次会话，命名为 `ROLE@PROJECT`。项目里的 `AGENTS.md` 和 `CLAUDE.md` 会并入系统提示。
- **角色人物（character）** 是“某个人”：有自己的设定（soul）、记忆和经历，在每个地方各有一段会话。可以用 `@名字` 从任何地方找它；`remember` 加 `self` 作用域保存只属于它的记忆；它还能用 `revise_self` 修订对自己的认识，每次修订是一次提交。应用也可以被定义成角色人物。

### 记忆、压缩与交接

`lispm-directory`（默认 `~/.emacs.d/lispm/`）是一个 Git 仓库，存放会话、每个项目的 `memory.org` 与 `tasks.org`、各角色的记忆，以及不属于任何项目的系统级记忆。

会话过长时，会交接给一个从摘要开始的新会话（`lispm-compact-threshold`），尽量在空闲时进行（`lispm-compact-idle`）。摘要作为“片段”（episode）保存，并按周、按月汇总。记忆超过预算时也会在空闲时自动整合（`lispm-memory-max-entries`），每次变更都是一次提交。

### 权限与沙箱

| 类别 | 默认 | 覆盖范围 |
|---|---|---|
| `read` `memory` `comm` `lisp` | 自动 | 读取、记忆与任务、其他智能体、`run_lisp` |
| `write` | 询问 | 修改文件和缓冲区（在项目根目录之外总是询问） |
| `shell` | 询问 | `run_shell`；只读命令如 `ls`、`git status` 按读取处理 |
| `exec` | 询问 | `eval_elisp`、`run_elisp`、`write_skill` |
| `web` `mcp` | 询问 | `web_search`、`web_fetch`、MCP 工具 |

只由读取类程序组成的 Shell 命令（`lispm-shell-read-only-programs`，例如 `ls`、`grep`、`git log`、`gh pr view`，可以管道或串联，除 `/dev/null` 外不写任何地方）按读取处理；Shell 会展开或借此执行其他内容的命令则要询问。

审批提示里，`1` 表示同意，`2` 表示同意且不再询问，`3` 表示拒绝并说明该怎么做。“永久允许”只在本次 Emacs 会话内有效；对 `eval_elisp`，以及可能触及 Emacs 的 Shell 命令，只记住那一次完全相同的调用。

沙箱使用 Anthropic 的 [sandbox runtime](https://github.com/anthropics/sandbox-runtime)（srt）：macOS 上是 `sandbox-exec`，Linux 上是 bubblewrap，网络经代理逐个检查域名。

| 级别 | 含义 |
|---|---|
| None | 默认，不启用沙箱 |
| Low | 可读除密钥外的内容；可写项目、临时文件和包缓存；可访问软件源、代码托管站和 `lispm-sandbox-allowed-domains` |
| Middle | 可读除密钥外的内容；可写项目和临时文件；只能访问 `lispm-sandbox-allowed-domains` |
| High | 可读项目和系统；只能写项目；不能联网 |
| Custom | 自定义规则 `lispm-sandbox-custom` |

用 `M-x lispm-sandbox-set-level` 或 `/sandbox` 切换，不必重启。第一次启用非 None 级别时会用 npm 安装 srt（需要 Node.js 22.12+）。任何级别都不允许命令改写 Emacs 配置或看到 Emacs server 的 socket。**沙箱不限制 `eval_elisp`**，所以在意安全时应让 `exec` 保持 `ask`。

### 工具、技能与 Lisp

常用工具总是提供给模型；MCP 工具、Lisp 开发工具、智能体自己定义的工具，以及 `read_info`、`write_skill` 这类不常用工具则是延迟加载的，模型需要时用 `search_tools` 查找，平时不占上下文。搜索支持模糊匹配。

几个和 Lisp 有关的执行方式：

- `eval_elisp` 能做 Emacs 能做的任何事，因此每次都询问；
- `run_lisp` 运行一段 Lisp，其中智能体的工具就是函数，每次调用仍按策略检查；
- `run_elisp` 请 LispM Kernel 启动一个全新的批处理 Emacs，做独立的文件、JSON/JSONL 和文本处理。它没有实时编辑器缓冲区和智能体工具。这是进程隔离，不是文件系统沙箱，并且走 `exec` 策略；没有 Kernel 时调用会失败，没有本地回退。

Lisp 开发可以在运行中的镜像里完成：`edit_definition`、`eval_definition`、`ert_run`，配合 `xref_definitions`、`xref_references`、`flymake_diagnostics`。`read_file` 也能读图片和视频，视频会用 ffmpeg 抽取若干帧（`lispm-video-frames`）。

**技能（skill）** 是一份 Org 说明文件，其中标记为 `:lispm load` 的源码块定义辅助函数和工具。用户技能放在 `~/.lispm/skills/`，项目技能放在 `.lispm/skills/`，项目技能里的代码要等你看过之后才会运行。`write_skill` 总是询问。自带 `web` 和 `worktree` 两个技能。

### 多 Agent 与常驻智能体

智能体之间用 `send_message` 和 `ask_agent` 协作。`ask_agent` 立刻返回请求编号，最终回复作为新消息送达，调用方可以继续回答用户。按角色发起时会启动一个子智能体，它的权限不会超过调用者。`start_agent` 启动的智能体回复后仍会保留；如果在调用者项目之外启动，需要你批准。`worktree` 技能可以给每个助手一个独立的 Git worktree。

在配置里声明的常驻智能体可以跨重启保持同一段会话，并由 hook 和定时器唤醒：

```emacs-lisp
(lispm-defagent coder
  "Writes and fixes Emacs Lisp in this repository."
  :root "~/src/lispm/"
  :policy '((write . auto)))

(lispm-watch 'coder 'compilation-finish-functions
  :when (lambda (_buffer status) (string-match-p "abnormally" status))
  :prompt "The compilation failed.  Read *compilation*, find the cause and fix it.")

(lispm-every 'coder 3600 "Look at your open tasks and move one forward.")
```

### Claude Code、Codex 与外部智能体

Claude Code 和 Codex 可以在 Eat 终端里与 LispM 的智能体并排运行。每个终端会得到一个服务，把只有 Emacs 知道的信息提供给它：选区、打开且未保存的文件、Flymake 诊断。Claude Code 走 Claude 的 IDE 协议，其他智能体走 MCP。

它们通过桥接获得七个工具：`list_agents`、`send_message`、`ask_agent`、`reply` 用于互通；`search_tools`、`skill`、`call_tool` 用于查找并调用 LispM 的技能和工具。消息只会在对方的会话记录显示它正在等待输入时才写入终端，不会写进对话框。这些调用按桥接角色的策略执行：读取立即执行，写操作和 Shell 命令在 Emacs 里询问你。

不是由 LispM 启动的智能体（例如另一个终端里的 Claude Code）可以通过 LispM 提供的 stdio MCP 服务接入：

```sh
claude mcp add -s user lispm -- ~/.lispm/lispm-agent/bin/lispm-mcp
codex mcp add lispm -- ~/.lispm/lispm-agent/bin/lispm-mcp
```

服务地址和每次启动生成的令牌保存在只有本人可读的文件里，来自网页的请求会被拒绝。外部智能体不参与智能体之间的消息传递。

### 模型后端

LispM 支持两种接口形态：OpenAI Chat Completions（几乎所有模型服务都实现了它）和 Anthropic Messages。预设是两家的官方 API；Ollama、vLLM、LM Studio、llama.cpp、OpenRouter 等兼容 Chat Completions 的服务都可以自行添加。密钥可以来自环境变量（`:key-env`）、auth-source 或 LispM Auth 的加密存储，不应写进会被 Git 记录的角色或人物文件。

```emacs-lisp
(setq lispm-backend 'anthropic
      lispm-model "claude-sonnet-5-5")

(add-to-list 'lispm-backends
             '(ollama :api openai :url "http://localhost:11434/v1"
                      :model "qwen3-coder" :features (streaming)))
```

### 远程项目

智能体的根目录可以是 TRAMP 路径，例如 `/ssh:host:/work/` 或 `/docker:box:/work/`：文件和命令在远端执行，Lisp 仍在本机 Emacs 中运行。

## 怎么上手 / 实操

### 方式一：安装 LispM 桌面

官方支持 macOS（Apple Silicon）和 GNU/Linux（Debian 12/13、Ubuntu 22.04/24.04）：

```sh
curl -fsSL https://lispm.ai/install.sh | sh
```

想试用实验性的 Emacs 32 构建：

```sh
curl -fsSL https://lispm.ai/install.sh | LISPM_EMACS=32 sh
```

桌面提供 Symbolics Open Genera 2.0 风格的 1-bit 单色界面、Mac OS 9 Platinum 风格和 Windows 3.2 风格，也可以用 `emacs -nw` 在终端或 SSH 里运行。和所有 `curl | sh` 安装一样，建议先阅读脚本内容再执行。

### 方式二：装进自己的 Emacs（30.1+）

需要 Emacs 30.1+、curl，以及一个 OpenAI Chat Completions 或 Anthropic Messages 接口的模型。MELPA 需在 `package-archives` 中，用来安装依赖 `mcp.el` 和终端模拟器 Eat：

```emacs-lisp
(require 'package)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/") t)

(use-package lispm-ui
  :vc (:url "https://github.com/LispMachineLab/lispm-ui" :rev :newest))
(use-package lispm-kernel
  :vc (:url "https://github.com/LispMachineLab/lispm-kernel" :lisp-dir "lisp" :rev :newest))
(use-package lispm-auth
  :vc (:url "https://github.com/LispMachineLab/lispm-kernel" :lisp-dir "runtime/auth" :rev :newest))
(use-package lispm-agent
  :vc (:url "https://github.com/LispMachineLab/lispm-agent" :lisp-dir "lisp" :rev :newest)
  :config (lispm-mode-line-mode 1))
```

如果 Emacs 环境里已有 `OPENAI_API_KEY` 或 `ANTHROPIC_API_KEY`，不需要额外设置；否则在后端设置里添加一个后端。

### 基本操作

1. `M-x lispm` 在当前项目启动智能体并打开聊天（`C-u` 选择角色）。
2. 在 `λ >>` 提示符输入内容并按 `RET`。智能体工作时发送的消息会排队。
3. 需要审批时会显示命令或 diff：`1` 同意，`2` 同意且不再询问，`3` 拒绝并说明替代做法。
4. `C-c C-c` 中断；`/help` 列出斜杠命令（`/model`、`/diff`、`/undo`、`/compact` 等）。
5. `C-c C-a` 附加文件，也可以粘贴图片或把文件拖进聊天。
6. 关闭聊天会结束该智能体；`M-x lispm-resume` 可以恢复任何已记录的会话。

常用命令：

| 命令 | 作用 |
|---|---|
| `lispm-switch` | 切换到正在运行的智能体 |
| `lispm-ask-region` | 就选中区域询问项目智能体 |
| `lispm-dashboard` | 查看所有智能体的状态、待审批项和 token 用量 |
| `lispm-agenda` | 以 Org agenda 列出等待审批的调用 |
| `lispm-inspect` | 深入查看一个智能体的调用、收件箱、委派和策略 |
| `lispm-turn-diff` / `lispm-revert-turn` | 查看或撤销上一轮的改动 |
| `ai` | LispM 栏：查找已安装的技能、工具和应用，或直接询问 LispM 自身的常驻智能体 |

界面语言支持英语、德语、法语、日语、简体中文和繁体中文，可用 `(setopt lispm-language 'zh-Hans)` 指定。模型读到的内容（工具说明、结果、系统提示、会话记录）仍是英文。

## 局限与避坑

以下主要来自 lispm-agent 的 DESIGN.org“已知限制”一节：

- **搜索比 ripgrep 慢。** 在约 8,000 个文件的仓库上，一次搜索约 1.3 秒，ripgrep 约 0.2 秒；搜索期间 Emacs 不会卡住。
- **长会话的重绘成本。** 聊天重绘会重新解析 Org 缓冲区，普通会话问题不大，非常长的会话更适合增量解析。
- **中途切换后端会丢失推理内容。** 思考块只会回传给 Messages 形态的接口，Chat Completions 服务返回的推理文本不会回传，因此会话中途换后端后，之前的推理不会带过去。
- **`run_lisp` 的检查是允许列表，不是证明。** 它依赖 Emacs 对“无副作用”的声明，泛型函数会按参数分派；一段程序仍可能用很大的分配拖住 Emacs，可用 `C-g` 停止循环。
- **按轮次的快照会包含同时发生的其他改动。** Git 日志比较的是一轮开始和结束时的工作树，期间你或其他智能体改过的文件也会被算作这一轮的改动，并随撤销一起回退。非 Git 项目只有内存日志，Emacs 退出后不保留。
- **远程根目录没有快照，而且更慢。** 日志仓库在本机，TRAMP 逐个读取文件有往返开销。
- **一轮之内的交接要等上下文填满。** 单轮超出模型上下文时，要等响应因窗口已满而停止后才交接；如果单次请求的输入本身就过大，则会直接失败。
- **宏生成的定义找不到。** `edit_definition` 按文本查找定义，找不到 `cl-defstruct` 访问器这类由宏生成、没有对应文本的定义，这时应改用 `edit_file`。
- **xref 会让 Emacs 等待。** xref 后端是同步的，查找 Emacs Lisp 引用期间 Emacs 会被占用。
- **技能的信任范围有限。** 项目技能的固定范围是它自身的代码和旁边的文件，不包括它进一步依赖的包。
- **重新定义的工具在运行中的会话里仍用旧 schema。** 新函数体立即生效，但新增参数要到下一个会话或下一次交接才会告知模型。
- **Org 界面下的草稿。** 当 `lispm-interface` 为 `org` 时，如果你正在 `* User` 下输入，而另一个智能体的消息此时到达，草稿可能被当作一条用户消息一起发送。聊天界面不会把草稿写进会话记录。

另外几点使用上的注意：

- 沙箱默认关闭，而且不约束 `eval_elisp`；需要隔离时要主动设置沙箱级别，并保持 `exec` 为询问。
- 项目仍在快速迭代：`lispm-agent` 在 2026-12-24（UTC）同一天发布了 v0.31.3 和 v0.32.0，配置项可能变化，以仓库当前文档为准。
- 官网的 FrontierHarness 成绩是项目方自报，样本为 30 个任务，不宜过度解读排名。

## 参考链接

- 原推：[@huihoo：LispM 介绍](https://x.com/huihoo/status/2133467703331430864)
- 总入口仓库：[LispMachineLab/lispm](https://github.com/LispMachineLab/lispm)
- 智能体仓库与设计文档：[lispm-agent](https://github.com/LispMachineLab/lispm-agent)、[DESIGN.org](https://github.com/LispMachineLab/lispm-agent/blob/main/DESIGN.org)
- 桌面：[lispm-desktop](https://github.com/LispMachineLab/lispm-desktop)
- 运行时内核：[lispm-kernel](https://github.com/LispMachineLab/lispm-kernel)
- 官网：[lispm.ai](https://lispm.ai/)
- 沙箱运行时：[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)
