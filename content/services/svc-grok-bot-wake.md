---
title: SVC 检测与唤醒 grok-bot 的实现说明
description: 说明 SVC 如何通过 Tailscale 探测 grok-bot、在离线时调用安全 webhook，并区分页面刷新、缓存采样和每 30 分钟的自动检查。
date: 2026-12-21
tags:
  - svc-dashboard
  - grok-bot
  - tailscale
  - systemd
  - operations
---

# SVC 检测与唤醒 grok-bot 的实现说明

SVC 的 grok-bot「启动」功能是一个**先探测、后按需唤醒**的流程。页面点击和 systemd 定时任务都会调用同一套后端逻辑：先用 Tailscale 检查机器是否在线；在线时结束，不发送启动请求；确认离线后，才向已配置的 HTTPS webhook 发送唤醒请求。

本文区分四种容易混淆的行为：页面刷新、远端状态采样、定时探测和真正的启动请求。2026-12-21 核对：当前接收地址的主机属于 Cursor 兼容自动化服务，采用 Bearer 认证；接收后的具体自动化和执行动作尚未核实，不应假定 webhook 本身就能启动任意机器。

## 工作流程

```text
页面按钮或 systemd timer
          │
          ▼
      tailscale ping
       ┌──┴───────────────┐
   在线 / 可确认       离线
       │                  │
 不发启动请求       HTTPS webhook
                          │
                    5 秒间隔探测
                    最多约 30 秒
                          │
                   上线后刷新缓存
```

### 1. 探测在线状态

后端执行等价于下面的命令：

```bash
tailscale ping --c 1 --timeout 3s --until-direct=false grok-bot
```

命令参数由服务端固定，不从 HTTP 请求接收目标主机或命令。收到成功的 `pong` 视为在线；超时或没有 `pong` 会被代码判为不可达，并进入唤醒分支。如果本机 Tailscale CLI 缺失、进程发生系统错误，或输出匹配已识别的 daemon 不可用信息，结果是“未知”，后端返回错误并停止流程。**其他未识别的网络或命令错误也可能被判为离线**，不能保证所有本机故障都被拦截。

### 2. 向 webhook 请求唤醒

只有探测为离线时才会向本机保存的 webhook 地址发送 POST。请求体包含固定事件类型、来源、简短原因和时间戳；不会接受浏览器传入任意 URL 或命令。

凭据形式按配置支持：

- `whsec_...`：按 Standard Webhooks 方式生成 HMAC-SHA256 签名。
- 其他共享密钥或 bearer token：放在 Authorization header；除特定兼容端点外，也附带 Standard Webhooks 签名字段。
- 没有密钥时仍会发送无密钥的 webhook 请求；实际接收端是否允许由其配置决定。

收到 2xx 才算 webhook 接受请求。后端不跟随 HTTP 重定向；HTTP 错误、网络错误和拒绝响应都会返回失败。

### 3. 等待机器上线

定时任务发送成功后，每 5 秒再做一次 Tailscale ping，最多 6 次，约 30 秒。确认上线后会刷新 grok-bot 机器状态和 Magpie 用量/配额缓存；等待结束仍未上线时记录“仍在启动”状态。该等待过程不会重复发送 webhook。

页面手动启动的等待方式略有不同：前端每 3 秒读取一次机器状态，最多 8 次，约 24 秒。页面的状态读取带 `refresh=1`，因此每次会尝试一次远端 SSH 采样；这与 timer 的 Tailscale ping 不是同一种探测。

## 手动从 SVC 页面唤醒

1. 在私有 SVC 首页的 grok-bot 机器卡片找到启动按钮。
2. 如果尚未配置 webhook，按钮先打开配置对话框；填写 HTTPS webhook 地址及接收端要求的凭据并保存。
3. 已配置时点击启动按钮。若 grok-bot 已在线，页面会显示已在线，不会调用 webhook。
4. 若它离线，页面提交启动请求并显示检查状态；上线后刷新机器卡片及相关 Magpie 数据。

实时路由区域也可能显示 grok-bot 来源的唤醒入口。它复用同一后端接口和相同的在线检查规则。

此入口只用于私有 SVC。POST 接口要求请求来自允许的私有网络，并通过同源 Origin 检查；公网静态版不包含唤醒按钮。不要把 webhook URL 或 secret 放进聊天、截图、公开 issue 或 Git。

## Cursor / Grok Build 端：逐步配置 webhook 自动化

> 以下是可复用的配置方法，不等于已经核实当前实例的接收端动作。当前 SVC 配置指向 Cursor 兼容的自动化 webhook，但具体选用了哪个云端环境、自动化名称和启动指令尚待核对。**webhook 被接受并不等于目标机器已经上线。**

### 第一步：准备目标和权限

1. 准备一台运行 SVC 的机器，以及要启动或恢复的目标机器；本实现的目标名称固定为 `grok-bot`。其他环境要改目标时，必须修改代码和测试，不能仅在对话框里更改目标。
2. 确认运行 SVC 的用户可以使用 Tailscale，且目标名称能被正确解析。测试在线探测可用上一节的 `tailscale ping` 命令；它本身不会发送启动 webhook，但会产生一次真实网络探测。
3. 确认 Cursor / Grok Build 账号能创建云端自动化，并了解云端 Agent 的计费。还需要一个**确实能使目标机器恢复在线的执行环境或受控启动工具**：仅创建 webhook 或输入一段提示词，并不能保证启动任意云主机。
4. 按最小权限配置执行环境：只连接目标操作所需的机器、账户或工具；不要让自动化拥有不必要的仓库写入或基础设施管理权限。目标是由云端环境自身启动，还是通过其他 API / MCP 工具启动，取决于具体部署，需要先在接收端核实。

### 第二步：创建自动化

1. 登录 Cursor / Grok Build，在 Agents Window 或网页的 **Automations** 打开自动化管理。界面名称可能随版本调整，以官方文档和当前界面为准。
2. 新建自动化，选择 **Webhook** 触发器；按目标工作需要选择无仓库、单仓库或现有环境。仅需触发恢复时，不要为了创建自动化而额外授予仓库写权限。
3. 写清任务目标、允许使用的启动能力、成功标准和禁止的其他动作。示例说明可写为：“检查授权的目标环境；仅在需要时使用已配置的受控方式恢复指定目标；报告执行结果；不要修改其他资源。”这只是提示词模板，不能替代实际的工具授权或启动机制。
4. 如果使用团队账号，检查自动化的 **Run as / Share** 执行身份、权限和费用归属。个人账号通常按创建者计费。只连接可信的工具：添加 MCP 服务器可能授予其暴露的全部工具能力。
5. 保存并启用自动化。官方文档说明：保存后取得 webhook URL，再点击 **Generate auth header** 生成 webhook API key；**Copy auth header** 复制的是完整的 `Authorization: Bearer …` 行。实际操作应在受信任的私有设备上进行，不要把该地址或密钥提交到公开 Wiki、Git 或聊天。

参考：[Automations 官方说明](https://cursor.com/docs/cloud-agent/automations)（其中 Webhook triggers 一节介绍保存自动化、生成认证头和响应状态）。

### 第三步：把接收端配置到 SVC

1. 从可信设备打开私有 SVC，找到首页 **grok-bot** 机器卡片上的「唤醒」；未配置时进入配置对话框。已配置时可使用旁边的配置按钮修改。
2. 在 **Webhook URL（HTTPS）** 填接收端生成的完整 webhook 地址。地址必须为公网 HTTPS；SVC 会拒绝本地、内网和 Tailscale 域名等目标。不要将地址截图或粘贴到公开文章。
3. 在 **密钥 / 令牌** 填对应的 webhook API key。SVC 接受纯 token，也会去掉输入开头的 `Authorization:` 和 `Bearer `；不要把同一个前缀重复拼接。点击「保存配置」。
4. 页面显示已配置后，检查对话框和系统日志是否有报错。SVC 不回显已保存的 URL 和 secret。配置默认存放于运行账号的 `~/.local/state/svc-dashboard/grok-wake.json`，权限应为 `0600`；别把它作为普通配置文件加入版本库或公开备份。
5. 更新 URL 时，页面密钥留空会尝试保留已有密钥；请确认新旧端点确实使用同一个密钥，否则应输入新密钥。环境变量配置优先于文件，因此如环境变量仍设置旧值，页面保存或清除文件不一定改变实际生效的配置。不要打印进程环境或配置内容到日志。

### 第四步：核实而不误触启动

先做只读检查：

```bash
# 检查定时器是否启用、下次检查时间和日志
systemctl --user is-enabled svc-dashboard-grok-wake.timer
systemctl --user list-timers svc-dashboard-grok-wake.timer --all
journalctl --user -u svc-dashboard-grok-wake.service -n 50 --no-pager
```

确认目标在线后，在私有 SVC 点击「唤醒」：预期显示已在线，且不向 webhook 发送请求。**离线时点击会真正发起启动**，应事先征得目标环境所有者同意，确认可能产生的云端 Agent 费用、资源变化和副作用。不要在不知目标状态或不允许启动时调用生产 webhook、执行 `--check-and-wake` 或重启 timer 做实验；timer 启停或重载时可能触发一次检查。

要验证完整链路，应在获得许可后选择可控维护窗口：分别核对 SVC 日志、接收端 Automations 的运行记录、接收端实际动作结果，以及目标机器最终的 Tailscale 在线状态。webhook 的 2xx 仅表示接收端接受了请求，不保证 Agent 的任务成功，更不保证目标机器已上线。SVC 当前读取状态码和少量响应，并不追踪云端 Agent 运行 ID；需在接收端查看后续结果。

### 排障与凭据轮换

- **显示未配置**：确认已在私有 SVC 保存；检查环境变量是否覆盖文件。不要直接公开打印配置文件。
- **本机探测不可用**：检查 Tailscale 客户端/daemon 和目标名称。当前代码识别部分本机 daemon 错误为未知并阻止唤醒，但其他未识别的 ping 失败可能被当作离线；网络故障不等于机器一定休眠。
- **401 / 403 或 webhook 失败**：检查接收端 key、执行身份、团队 IP allowlist 和自动化是否启用；不要反复重试生产请求。官方文档列出了常见的认证和团队 IP 限制错误。
- **2xx 后仍未上线**：查看自动化运行记录和真正执行启动的环境/工具；检查目标的启动耗时及 Tailscale 连接。SVC 的轮询超时不是远端启动失败的最终证明。
- **密钥泄露或轮换**：先在接收端撤销旧 key、生成新 key，再在 SVC 私有配置界面更新；确认旧 key 不再有效，并排查日志与备份。URL 也可能包含敏感标识，应同时保护。

## 每 30 分钟自动检查

自动任务由用户级 systemd timer 管理：

- Timer：`svc-dashboard-grok-wake.timer`
- Service：`svc-dashboard-grok-wake.service`
- 计划表达式：`OnCalendar=*:0/30`，即每小时的 `00` 和 `30` 分
- `RandomizedDelaySec=2min`：每次允许在基准时刻后随机延迟最多 2 分钟
- `Persistent=false`：关机期间错过的触发不会在开机后补跑
- service 是 `oneshot`，最长运行 90 秒，资源上限为 `MemoryMax=256M`、`CPUQuota=20%`
- 执行入口：`python3 -m svcdash.grok_wake --check-and-wake`

这表示**每 30 分钟检查一次**，并不表示每 30 分钟启动一次。在线时只做 ping 并退出；离线时才发送 webhook。

查看配置与下一次触发时间：

```bash
systemctl --user status svc-dashboard-grok-wake.timer --no-pager
systemctl --user list-timers svc-dashboard-grok-wake.timer --all
systemctl --user cat svc-dashboard-grok-wake.timer
```

查看最近执行结果：

```bash
journalctl --user -u svc-dashboard-grok-wake.service -n 50 --no-pager
```

常见日志含义：

- `grok-bot is online ... no wake needed`：探测在线，没有发送 webhook。
- `grok-bot was sleeping; wake sent ...`：探测为离线且 webhook 接受请求，开始等待上线。
- `grok-bot came online ... refreshing cache`：上线确认成功，开始刷新缓存。
- `wake sent but grok-bot still booting after 30s`：webhook 已接受，但 30 秒内未探测到在线。
- `probe_unavailable` 或 Tailscale daemon 错误：本机探测环境不可用，未盲目启动。

## 页面刷新、状态采样与缓存

它们不会自动调用唤醒 webhook：

| 行为 | 实际动作 | 是否会发送启动 webhook |
| --- | --- | --- |
| 普通刷新 SVC 页面 | 读取页面数据，复用机器缓存 | 否 |
| 浏览器内机器卡片缓存 | 约 30 秒内复用最近一次 API 响应 | 否 |
| 普通 `/api/machines` | 返回本机实时状态与 grok-bot 缓存状态 | 否 |
| `/api/machines?refresh=1` | 尝试用固定 Tailscale SSH 采样脚本读取 grok-bot 指标并更新缓存 | 否 |
| systemd timer | 运行 Tailscale ping；确认离线后才调用 webhook | 仅离线时 |
| 页面启动按钮 | 运行同一在线探测；确认离线后才调用 webhook | 仅离线时 |

远端机器卡缓存 TTL 为 30 分钟。采样历史用于资源趋势图，最多保留 1440 个点；它是展示数据，不是自动启动检查记录。页面桌面自动刷新约 10 秒、手机约 30 秒，也不代表相同频率的远端 SSH 采样。

## 配置与安全边界

配置存放在 SVC 用户状态目录中的 `grok-wake.json`，文件权限为 `0600`。可以通过页面配置，也可以由服务环境变量提供 webhook 地址和凭据。接口状态只返回是否配置、是否有密钥、冷却时间和 peer 状态，不返回 webhook 地址或 secret。

保存 URL 时要求 HTTPS，拒绝 localhost、单标签主机名、局域网/保留地址、CGNAT 地址及 `.local`、`.internal`、`.ts.net` 主机。真正发送前还会解析 DNS 并要求全部结果为公网 IP；请求不会跟随重定向。不要将私有 Tailscale 地址当作 webhook 目标。

当前 15 秒唤醒冷却保存在进程内，服务重启会清零。它用于抑制连续重复请求，不是跨重启的持久速率限制。

## 相关组件

- `svcdash/grok_wake.py`：配置读取/保存、URL 校验、签名、Tailscale 探测、webhook 发送及定时任务等待流程。
- `svcdash/handler.py`：私有 POST 路由和 Origin 检查。
- `static/app.js`：机器卡片按钮、配置对话框、手动触发与页面上线轮询。
- `systemd/svc-dashboard-grok-wake.timer`：30 分钟定时表达式及随机延迟。
- `systemd/svc-dashboard-grok-wake.service`：oneshot 执行入口与资源限制。
- `tests/test_grok_wake.py`：URL SSRF 防护、签名、配置权限、探测与冷却等测试。

测试时不要直接调用生产唤醒接口或 `--check-and-wake`，因为二者可能向真实 webhook 发送请求。可以在隔离测试中 mock Tailscale 和 HTTP 请求：

```bash
python3 -m unittest tests.test_grok_wake
```
