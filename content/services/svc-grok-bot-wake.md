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

本文区分四种容易混淆的行为：页面刷新、远端状态采样、定时探测和真正的启动请求。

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

命令参数由服务端固定，不从 HTTP 请求接收目标主机或命令。收到成功的 `pong` 视为在线；超时或没有 `pong` 视为不可达，可以进入唤醒分支。如果本机 Tailscale CLI 或 daemon 无法工作，探测结果是“未知”，后端返回错误并**停止流程**，不会把本地 Tailscale 故障误判成机器离线后盲目发送 webhook。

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
