---
title: PVE 部署双实例 Tailscale Exit Node 穿透回日本完整指南与排障手册
description: 记录在 Proxmox VE 上同时运行两个隔离 Tailscale Exit Node 的原理、netns 配置、真实 iptables NAT 故障复盘、6 步自助排障手册，以及性能优化、macOS Tailscale + Clash Verge Rev 分流与 Codex 代理排障方案。
date: 2026-12-27
tags:
  - pve
  - tailscale
  - networking
  - exit-node
  - netns
  - clash-verge
  - codex
  - troubleshooting
---

# PVE 部署双实例 Tailscale Exit Node 穿透回日本完整指南

本文档完整记录了在日本家中的 Proxmox VE（`pve`）主机上，配置 **双账号 / 双实例 Tailscale Exit Node** 的原理、部署步骤、日常用法、**2026-12-27 真实故障复盘**、**6 步自助排障手册**，以及后续优化与国内外分流思路。

> **核心目标**：人在海外/中国大陆时，手机、电脑通过 Tailscale 选择家里的 `pve` 或 `pve-second` 作为 Exit Node，将流量加密穿透回日本家庭宽带出口，且两个不同 Tailscale 账号可以**同时、互不干扰地**运行在同一台 `pve` 上。

---

## 1. 整体架构与核心原理

### 1.1 为什么 Exit Node 能“穿透回日本”？

当手机（例如 `iphone-15`）开启 Tailscale 并选择 `pve` 作为 Exit Node 后，流量会经历以下 4 个关键环节：

1. **WireGuard 加密隧道（Direct 直连 / DERP 中继）**
   - 手机与日本家中的 `pve` 建立 WireGuard 隧道（优先 P2P UDP 直连，打洞失败时自动回退到 Tailscale DERP 中继）。
   - 手机将默认路由 `0.0.0.0/0` 和 `::/0` 全部导入这条加密隧道，发给 `pve` 的虚拟网卡 `tailscale0`。
2. **DNS 代理防污染（`peerapi-dns-proxy`）**
   - 启用 Exit Node 后，手机上的 DNS 查询不再走本地运营商 DNS，而是通过隧道交给 `pve` 上的 `tailscaled` 代理，由 `pve` 用日本本地的 `/etc/resolv.conf`（如 `192.168.3.1` / `8.8.8.8`）解析后再返回给手机，从根源避免 DNS 污染。
3. **Linux 内核路由转发（`ip_forward`）**
   - 手机发来的数据包目标地址是公网 IP，而不是 `pve` 自己。
   - `pve` 的内核必须开启 `net.ipv4.ip_forward = 1`（以及 `net.ipv6.conf.all.forwarding = 1`），才会把从 `tailscale0` 进来的包转发到物理出口网卡 `vmbr0`。
4. **源地址转换（SNAT / `MASQUERADE`）——最容易出问题的一环！**
   - 数据包从 `tailscale0` 进来时，源 IP 是 Tailscale 内网地址（CGNAT 段 `100.64.0.0/10`）。
   - 家里的路由器（`192.168.3.1`）根本不知道 `100.x.y.z` 是谁。如果 `pve` 不做源地址伪装（`MASQUERADE`），包发出去后路由器要么直接丢弃，要么回包找不到路——表现就是**隧道直连正常、DNS 正常，但网页/App 完全打不开（有去无回）**。
   - 正常情况下，`tailscaled` 会在 `iptables` 里自动维护 `ts-input`、`ts-forward` 和 `ts-postrouting`（执行 `MASQUERADE`）三条链，把源 IP 伪装成 `pve` 的局域网 IP `192.168.3.10`。

---

### 1.2 为什么单机双账号需要 Linux Network Namespace（`netns`）？

Tailscale 默认假设一台 Linux 主机只运行一个 `tailscaled`：它会接管宿主机的路由表 `table 52`、策略路由 `ip rule`、虚拟网卡 `tailscale0` 和 `iptables` 规则。如果直接在宿主机强行起两个 `tailscaled`，路由和防火墙会互相覆盖。

解决方案是使用 Linux 原生的 **Network Namespace（网络命名空间）**，给第二个实例创建一个完全隔离的虚拟网络空间 `tssecond`，再通过一对虚拟网线（`veth pair`）连回宿主机，形成**双层 NAT**：

```text
【实例 1：宿主机默认网络空间（主账号）】
手机/电脑 (100.x.y.z)
   │  WireGuard 隧道 (UDP 41641)
   ▼
pve 宿主机 [tailscale0: 100.95.121.30]
   │  ts-forward (打标记 0x40000) -> ts-postrouting (MASQUERADE -> 192.168.3.10)
   ▼
pve 宿主机 [vmbr0: 192.168.3.10] ──► 家庭路由器 (192.168.3.1) ──► 日本公网


【实例 2：隔离网络空间 tssecond（第二账号）】
手机/电脑 (100.x.y.z)
   │  WireGuard 隧道 (UDP 41642)
   ▼
tssecond 命名空间 [tailscale0: 100.93.250.14]
   │  命名空间内 ts-forward + ts-postrouting (第一层 MASQUERADE -> 10.250.0.2)
   ▼
tssecond 命名空间 [veth-ts2-ns: 10.250.0.2/30]
   │  虚拟网线 (veth pair)
   ▼
pve 宿主机 [veth-ts2: 10.250.0.1/30]
   │  宿主机 FORWARD ACCEPT + POSTROUTING (第二层 MASQUERADE -> 192.168.3.10)
   ▼
pve 宿主机 [vmbr0: 192.168.3.10] ──► 家庭路由器 (192.168.3.1) ──► 日本公网
```

---

### 1.3 当前 `pve` 双实例参数对照表

| 项目 | 实例 1（主实例 / 宿主机） | 实例 2（隔离实例 / `tssecond`） |
| --- | --- | --- |
| 所属账号 | 主 Tailscale 账号 | 第二 Tailscale 账号 |
| 节点名 | `pve` | `pve-second` |
| Tailscale IP | `100.95.121.30` | `100.93.250.14` |
| WireGuard UDP 端口 | `41641` | `41642` |
| Systemd 服务名 | `tailscaled.service` | `tailscaled-second.service` |
| Socket 路径 | `/run/tailscale/tailscaled.sock` | `/run/tailscale-second/tailscaled.sock` |
| State 状态目录 | `/var/lib/tailscale/tailscaled.state` | `/var/lib/tailscale-second/tailscaled.state` |
| 配置文件 | `/etc/default/tailscaled`<br>`/etc/sysctl.d/90-tailscale-pve-exit.conf` | `/etc/systemd/system/tailscaled-second.service`<br>`/root/ts-second-netns.sh` |

---

## 2. 从零配置全过程

### 2.1 配置实例 1（宿主机主实例 `pve`）

#### 步骤 1：安装 Tailscale 并启用服务
```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo systemctl enable --now tailscaled
```

#### 步骤 2：持久化开启 Linux 内核 IP 转发
写入 `/etc/sysctl.d/90-tailscale-pve-exit.conf`（确保重启 `pve` 后依然生效）：
```ini
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
```
立即生效：
```bash
sudo sysctl -p /etc/sysctl.d/90-tailscale-pve-exit.conf
```

#### 步骤 3：登录并宣告 Exit Node（以及按需开启 Tailscale SSH）
```bash
sudo tailscale up --advertise-exit-node --ssh
```
如果已经登录，只需补充开启 Exit Node：
```bash
sudo tailscale set --advertise-exit-node
```
（可选）授权普通用户免 `sudo` 执行常规 `tailscale` 命令：
```bash
sudo tailscale set --operator=<你的用户名>
```

#### 步骤 4：在 Tailscale 管理后台批准 Exit Node（关键！）
仅在机器上执行 `--advertise-exit-node` 还不够，必须登录 [Tailscale Admin Console](https://login.tailscale.com/admin/machines)：
1. 找到 `pve` 节点，点击右侧 `...` -> **Edit route settings**。
2. 勾选 **Use as exit node** 并保存。
3. 点击 **Disable key expiry**，防止 180 天后密钥过期导致远程失联。

验证：执行 `tailscale status`，看到 `pve` 状态显示 `offers exit node` 即表示生效。

---

### 2.2 配置实例 2（`tssecond` 隔离实例 `pve-second`）

#### 步骤 1：创建网络命名空间初始化脚本 `/root/ts-second-netns.sh`
```bash
#!/bin/bash
set -e
NS=tssecond

# 1. 清理可能残留的旧命名空间与虚拟网卡，保证脚本可重复执行（幂等）
ip netns del $NS 2>/dev/null || true
umount /run/netns/$NS 2>/dev/null || true
rm -f /run/netns/$NS
ip link del veth-ts2 2>/dev/null || true

# 2. 创建隔离命名空间和一对虚拟网线 (veth-ts2 <-> veth-ts2-ns)
ip netns add $NS
ip link add veth-ts2 type veth peer name veth-ts2-ns
ip link set veth-ts2-ns netns $NS

# 3. 配置宿主机侧虚拟网卡 (10.250.0.1/30)
ip addr add 10.250.0.1/30 dev veth-ts2
ip link set veth-ts2 up

# 4. 配置命名空间内部网卡、回环口与默认路由 (网关指向宿主机 10.250.0.1)
ip netns exec $NS ip addr add 10.250.0.2/30 dev veth-ts2-ns
ip netns exec $NS ip link set veth-ts2-ns up
ip netns exec $NS ip link set lo up
ip netns exec $NS ip route add default via 10.250.0.1

# 5. 开启命名空间内部的 IPv4 / IPv6 转发（作为 Exit Node 必需）
ip netns exec $NS sysctl -w net.ipv4.ip_forward=1 >/dev/null
ip netns exec $NS sysctl -w net.ipv6.conf.all.forwarding=1 >/dev/null

# 6. 为命名空间提供独立的 DNS 配置（供 Exit Node DNS 代理使用）
mkdir -p /etc/netns/$NS
printf "nameserver 192.168.3.1\nnameserver 8.8.8.8\n" > /etc/netns/$NS/resolv.conf

# 7. 在宿主机上添加对 10.250.0.0/30 网段的转发与 NAT 规则（仅追加/查重，不清空宿主机其他规则）
iptables -t nat -C POSTROUTING -s 10.250.0.0/30 ! -o veth-ts2 -j MASQUERADE 2>/dev/null || \
  iptables -t nat -I POSTROUTING 1 -s 10.250.0.0/30 ! -o veth-ts2 -j MASQUERADE
iptables -C FORWARD -i veth-ts2 -j ACCEPT 2>/dev/null || \
  iptables -I FORWARD 1 -i veth-ts2 -j ACCEPT
iptables -C FORWARD -o veth-ts2 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT 2>/dev/null || \
  iptables -I FORWARD 1 -o veth-ts2 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# 8. 自检：确认命名空间内可以通网关和外网
echo netns-ready
ip netns exec $NS ping -c1 -W2 192.168.3.1
ip netns exec $NS curl -s -m 5 -o /dev/null -w "google:%{http_code}\n" https://www.google.com
```
赋予可执行权限：
```bash
sudo chmod +x /root/ts-second-netns.sh
```

> **注意**：`iptables -C ... || iptables -I ...` 的写法非常关键，它只会检查并插入 `veth-ts2` 自己的规则，不会干扰宿主机上实例 1 的 `ts-*` 规则或 Docker 规则。

#### 步骤 2：创建 Systemd 服务 `/etc/systemd/system/tailscaled-second.service`
```ini
[Unit]
Description=Tailscale isolated second tailnet (netns kernel mode)
After=network-online.target tailscaled.service
Wants=network-online.target

[Service]
Type=simple
ExecStartPre=/root/ts-second-netns.sh
ExecStart=/usr/bin/ip netns exec tssecond /usr/sbin/tailscaled \
  --state=/var/lib/tailscale-second/tailscaled.state \
  --socket=/run/tailscale-second/tailscaled.sock \
  --tun=tailscale0 \
  --port=41642
RuntimeDirectory=tailscale-second
RuntimeDirectoryMode=0755
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

> **避坑细节**：
> - `--state` 和 `--socket` 必须独立，不能和主实例共用。
> - `--port=41642` 与主实例 `41641` 错开，便于路由器 NAT 映射区分。
> - **不要**在宿主机命名空间随意执行 `tailscaled --cleanup`，否则会把宿主机的 `ts-*` 防火墙链清空。

#### 步骤 3：启动服务、登录第二个账号并宣告 Exit Node
```bash
sudo mkdir -p /var/lib/tailscale-second
sudo systemctl daemon-reload
sudo systemctl enable --now tailscaled-second

# 在 tssecond 命名空间内登录并开启 Exit Node
sudo ip netns exec tssecond tailscale \
  --socket=/run/tailscale-second/tailscaled.sock \
  up --advertise-exit-node --hostname=pve-second
```
同样登录第二个账号的 Tailscale 管理后台，批准 `pve-second` 的 **Use as exit node** 并 **Disable key expiry**。

---

## 3. 日常使用与运维命令速查

### 3.1 手机 / 电脑客户端使用方式
- **iPhone / Android**：打开 Tailscale App -> 打开连接开关 -> 点击 **Exit Node** -> 选择 `pve`（主账号）或 `pve-second`（第二账号）。
- **macOS**：点击状态栏 Tailscale 图标 -> **Exit Node** -> 选择 `pve` 或 `pve-second`。
- **验证是否成功穿透回日本**：浏览器访问 `https://ipinfo.io`，确认出口 IP 已变为日本家庭宽带 IP。

### 3.2 服务端管理命令对照

**管理实例 1（`pve`）**：
```bash
tailscale status
tailscale ping iphone-15
sudo systemctl status tailscaled
```

**管理实例 2（`pve-second`）**：
```bash
sudo ip netns exec tssecond tailscale --socket=/run/tailscale-second/tailscaled.sock status
sudo ip netns exec tssecond tailscale --socket=/run/tailscale-second/tailscaled.sock ping <设备名>
sudo systemctl status tailscaled-second
```

可以在 `~/.zshrc` 或 `~/.bashrc` 中加一个别名方便日常查看第二实例：
```bash
alias ts2='sudo ip netns exec tssecond tailscale --socket=/run/tailscale-second/tailscaled.sock'
```

---

## 4. 真实故障复盘（2026-12-27）

### 4.1 故障现象
- 人在中国大陆，iPhone（`iphone-15`）连接主账号并启用 `pve` 作为 Exit Node。
- 开启后手机无法访问任何外网；但同一网络下的 Mac 可以通过 Tailscale SSH 正常登录 `pve`。

### 4.2 排查思路与关键证据

1. **确认 Tailscale 账号、配置与隧道状态**
   - `tailscale status` 显示 `pve` 正在提供 Exit Node（`offers exit node`），且 `iphone-15` 是 `active; direct`（直连）。
   - `tailscale ping 100.66.156.45` 返回 `99ms`——说明**跨境 WireGuard 隧道完全畅通**。
2. **观察流量与 DNS 计数——锁定“有去无回”**
   - 连续两次查看 `tailscale status` 和 `tailscale debug metrics`：
     - `dns_exit_node_query` 从 `20915` 涨到 `20949` 且无新增错误——说明 **Exit Node 的 DNS 代理是通的**。
     - `iphone-15` 的 `rx`（手机发给 `pve`）在 1 分钟内从 `90 KB` 涨到 `1.33 MB`，但 `tx`（`pve` 回给手机）只从 `10 KB` 涨到 `39 KB`（几乎只有 DNS 回复和心跳）。
   - **结论**：数据包已经到达 `pve` 的 `tailscale0`，问题一定出在 **`pve` 本机转发到外网或 NAT 阶段**。
3. **排除常见干扰项**
   - `curl -I https://www.google.com` 返回 `HTTP/2 200`（`pve` 自身外网正常）。
   - `/proc/sys/net/ipv4/ip_forward` 为 `1`，`rp_filter` 为 `2`（内核转发配置正常）。
   - `docker` 的 `FORWARD` 策略为 `ACCEPT`，`/etc/pve/firewall/` 为空（Docker 和 PVE 防火墙都没拦）。
4. **抓到真凶：`iptables` 里的 Tailscale 链全没了！**
   - 检查 `sudo iptables-legacy -t nat -L POSTROUTING -nv` 和 `FORWARD` 链时，发现 `ts-input`、`ts-forward`、`ts-postrouting` **全部不存在**（同时检查 `iptables-nft` 也是空的）。
   - 翻看 `journalctl -u tailscaled` 日志：12 月 26 日配置第二个实例期间，宿主机上的 `ip rule` 和 `iptables` 规则被清过一次。`tailscaled` 自动恢复了 `ip rule`（日志有 `somebody deleted ip rules; restoring Tailscale's`），但**没有自动重建被删掉的 `iptables` 链**。
   - 因为缺少 `ts-postrouting` 的 `MASQUERADE`，手机流量带着 `100.66.156.45` 直接发向路由器，导致有去无回。

### 4.3 无损修复（不断开当前 Tailscale SSH！）

> **重要经验**：如果你正通过 Tailscale SSH 连在 `pve` 上修故障，**不要盲目执行 `sudo systemctl restart tailscaled`**，那样会把自己的 SSH 连接踢断。

正确的无损重建防火墙规则方法：
```bash
sudo tailscale set --netfilter-mode=off && sudo tailscale set --netfilter-mode=on
```
这条命令会让正在运行的 `tailscaled` 立即重新创建 `ts-input`、`ts-forward`、`ts-postrouting` 及其 `MASQUERADE` 规则，**完全不中断现有 Tailscale SSH 连接，也不影响 `tailscaled-second`**。

### 4.4 修复后的小插曲：Linux Conntrack 行为
- 刚重建完规则的前几秒，`ts-forward` 已经开始计数，但 `ts-postrouting` 计数一度还是 `0`。
- **原因**：Linux 内核的 `nat` 表只对**新建立的连接（`NEW`）**生效。手机在修复前发起的旧连接已经在 `conntrack` 表里记成了“不做 NAT”，重传包会继续沿用旧记录。
- 几秒后手机发起新连接，`ts-postrouting` 立刻命中，`ts-forward` 的回包（`* -> tailscale0`）与 `iphone-15` 的 `tx` 随之暴涨，手机外网恢复正常。
- **小技巧**：修复服务端后，如果手机上某个 App 还卡着，直接在手机上开关一次 Tailscale 或刷新页面即可让它发起新连接。

---

## 5. 万能排障手册（下次出问题按这 6 步自己修）

下次无论哪个账号遇到“选了 Exit Node 但上不了网”，按下面顺序从上往下查：

### 第 1 步：查服务与 Exit Node 状态
```bash
# 主实例
systemctl is-active tailscaled
tailscale status

# 第二实例
systemctl is-active tailscaled-second
sudo ip netns exec tssecond tailscale --socket=/run/tailscale-second/tailscaled.sock status
```
看 `pve` / `pve-second` 是否显示 `offers exit node`。如果没有，检查是否执行过 `--advertise-exit-node`、管理后台是否勾选批准、以及密钥是否过期。

### 第 2 步：查隧道连通性与 `tx`/`rx` 比例
```bash
tailscale ping -c 3 <手机名或IP>
tailscale status | grep <手机名>
```
- **如果 `ping` 不通**：先检查节点是否在线、密钥是否过期，或当前网络是否阻断了 UDP/DERP（尝试手机切 5G/Wi-Fi）。
- **如果 `ping` 通了，但 `rx` 狂涨、`tx` 几乎不动**：99% 是 `pve` 本机转发/NAT/防火墙问题，直接看第 4、5 步。

### 第 3 步：查 `pve` 自身外网与 DNS
```bash
# 宿主机测试
curl -sI --max-time 5 https://www.google.com | head -n 2

# 第二实例命名空间内测试
sudo ip netns exec tssecond curl -sI --max-time 5 https://www.google.com | head -n 2
```
如果连 `pve` 自己都打不开 Google，说明是日本家里宽带/路由器断网或 DNS 故障。

### 第 4 步：查内核 IP 转发
```bash
# 宿主机（应为 1 和 1）
cat /proc/sys/net/ipv4/ip_forward /proc/sys/net/ipv6/conf/all/forwarding

# 第二实例（应为 1 和 1）
sudo ip netns exec tssecond cat /proc/sys/net/ipv4/ip_forward /proc/sys/net/ipv6/conf/all/forwarding
```
如果变成 `0`，重新加载 `sudo sysctl -p /etc/sysctl.d/90-tailscale-pve-exit.conf`（主实例）或重启 `sudo systemctl restart tailscaled-second`（第二实例）。

### 第 5 步：查 `iptables` 转发链与 `MASQUERADE`（最常见根因！）

> **注意**：本机 `pve` 使用的是 `iptables-legacy` 后端，排查时建议直接用 `iptables-legacy` 查看，避免和 `iptables-nft` 混淆。

**检查主实例（宿主机）**：
```bash
sudo iptables-legacy -L FORWARD -nv --line-numbers | head -n 10
sudo iptables-legacy -L ts-forward -nv
sudo iptables-legacy -t nat -L POSTROUTING -nv --line-numbers
sudo iptables-legacy -t nat -L ts-postrouting -nv
```
正常应该看到：`FORWARD` 第 1 条跳转到 `ts-forward`，`POSTROUTING` 第 1 条跳转到 `ts-postrouting`，且 `ts-postrouting` 的 `MASQUERADE` 计数随流量增长。

**检查第二实例（`tssecond` 命名空间 + 宿主机 `veth-ts2`）**：
```bash
# 1. 宿主机上必须有 veth-ts2 的 FORWARD ACCEPT 和 10.250.0.0/30 的 MASQUERADE
sudo iptables-legacy -L FORWARD -nv | grep veth-ts2
sudo iptables-legacy -t nat -L POSTROUTING -nv | grep 10.250.0.0

# 2. tssecond 命名空间内部必须有自己的 ts-forward 和 ts-postrouting
sudo ip netns exec tssecond iptables -L ts-forward -nv
sudo ip netns exec tssecond iptables -t nat -L ts-postrouting -nv
```

### 第 6 步：一键修复命令
- **主实例 `ts-*` 链丢失（不断 SSH）**：
  ```bash
  sudo tailscale set --netfilter-mode=off && sudo tailscale set --netfilter-mode=on
  ```
- **第二实例异常（如 `veth-ts2` 或命名空间内规则丢失）**：
  ```bash
  sudo systemctl restart tailscaled-second
  ```
- **如以后启用了 Docker 严格策略或 PVE 防火墙**：确认 `ts-forward` 和 `veth-ts2` 规则排在 `DOCKER-USER` / `PVEFW-FORWARD` 之前。

---

## 6. 已落地的性能与稳定性优化

以下优化均已在 `pve` 上配置并持久化（重启自动生效）：

### 6.1 开启 TCP BBR 拥塞控制（改善跨境高延迟链路）
跨境链路（约 100ms 延迟 + 晚高峰偶发丢包）下，BBR 比默认 `cubic` 抗丢包和吞吐表现更好。
- 模块自动加载：`/etc/modules-load.d/bbr.conf`（内容 `tcp_bbr`）
- 内核参数持久化：`/etc/sysctl.d/90-tailscale-pve-exit.conf`
  ```ini
  net.ipv4.ip_forward = 1
  net.ipv6.conf.all.forwarding = 1
  net.core.default_qdisc = fq
  net.ipv4.tcp_congestion_control = bbr
  ```

### 6.2 开启物理网卡 `nic0` 的 UDP GRO Forwarding（Tailscale 官方推荐）
降低高吞吐转发时的 CPU 占用并提升速率，通过 `/etc/systemd/system/tailscale-udp-gro.service` 开机自动执行：
```ini
[Unit]
Description=Enable UDP GRO forwarding on nic0 for Tailscale Exit Node
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/sbin/ethtool -K nic0 rx-udp-gro-forwarding on rx-gro-list off
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### 6.3 双实例开机启动顺序加固
`/etc/systemd/system/tailscaled-second.service` 已设置 `After=network-online.target tailscaled.service`，保证重启时主实例先就绪，再拉起第二实例。

### 6.4 待在网页端手动勾选：关闭密钥过期（Key Expiry）
Tailscale 节点密钥默认 180 天过期。请分别登录两个账号的 [Tailscale Admin Console](https://login.tailscale.com/admin/machines)，对 `pve` 和 `pve-second` 点击 **Disable key expiry**，避免在海外期间节点到期掉线。

---

## 7. 零公网暴露的国内外分流方案（macOS / iOS / Android）

Tailscale 原生 Exit Node 是**全局代理（`0.0.0.0/0`）**，不支持按中国大陆域名/GeoIP 自动分流。为了实现**“国内网站直连、国外网站走日本 `pve`，且家庭宽带零公网端口暴露”**，我们在 `pve` 上为两个实例分别部署了仅监听 Tailscale 内网 IP 的轻量代理入口。

### 7.1 服务端架构与部署记录（已完成）

- **二进制**：`/usr/local/bin/sing-box`（v1.14.11）
- **配置目录**：`/srv/tailscale-proxy/`
- **安全边界**：只绑定在 Tailscale CGNAT IP 的 `10808` 端口（支持 **HTTP + SOCKS5 混合协议**），宿主机局域网 IP（`192.168.3.10`）和公网均拒绝连接，只有登录对应 Tailscale 账号的授权设备才能访问。

| 对应实例 | 服务名 | 配置文件 | 仅 Tailscale 内网监听地址 | 运行隔离 |
| --- | --- | --- | --- | --- |
| 实例 1（`pve`） | `tailscale-proxy.service` | `/srv/tailscale-proxy/pve.json` | `100.95.121.30:10808` | `User=nobody` + `ProtectSystem=strict` |
| 实例 2（`pve-second`） | `tailscale-proxy-second.service` | `/srv/tailscale-proxy/pve-second.json` | `100.93.250.14:10808` | 运行在 `tssecond` 网络命名空间内 |

示例配置（`/srv/tailscale-proxy/pve.json`；`pve-second.json` 仅将 `listen` 改为 `100.93.250.14`）：
```json
{
  "log": { "level": "warn", "timestamp": true },
  "inbounds": [
    {
      "type": "mixed",
      "tag": "mixed-in",
      "listen": "100.95.121.30",
      "listen_port": 10808
    }
  ],
  "outbounds": [
    { "type": "direct", "tag": "direct" }
  ]
}
```

服务端验证与排查命令：
```bash
# 检查服务状态（均应为 active / enabled）
systemctl is-active tailscale-proxy tailscale-proxy-second

# 检查监听地址（确认只监听在 100.x.y.z:10808，未监听 0.0.0.0 或 192.168.3.10）
sudo ss -tlnp | grep 10808
sudo ip netns exec tssecond ss -tlnp | grep 10808

# 测试代理连通性
curl -sI --max-time 5 --socks5-hostname 100.95.121.30:10808 https://www.google.com | head -n 2
sudo ip netns exec tssecond curl -sI --max-time 5 --socks5-hostname 100.93.250.14:10808 https://www.google.com | head -n 2
```

---

### 7.2 macOS 完整配置（Tailscale + Clash Verge Rev 分流与避坑指南）

macOS 上可以同时运行 **Tailscale（负责内网穿透到日本 `pve`）** 和 **Clash Verge Rev（负责国内外规则分流）**，实现日常打开两者即可自动分流海外流量、同时不影响国内网络速度与 CDN。

#### 1. 核心架构与开关原则

| 组件 | 推荐状态 | 关键说明 |
| --- | --- | --- |
| **Tailscale** | 保持连接，**Exit Node 选 `None`（关闭）**，**保持 `--accept-dns=true`** | 只负责加密直连 `pve`（`100.95.121.30`），不接管默认路由；保留 `--accept-dns=true` 确保 MagicDNS 与随时临时切回 Exit Node 都可用 |
| **Clash Verge Rev** | **开启「系统代理（System Proxy）」**，**关闭「TUN 模式」** | 监听 `127.0.0.1:7897`，通过 `socks5://100.95.121.30:10808` 转发海外流量，国内与局域网流量走 `DIRECT` |
| **Codex 桌面端 / CLI** | `~/.codex/config.toml` 开启 `respect_system_proxy = true` | 让 WebSocket 连接也走系统代理，避免绕过 Clash 导致「再接続中」超时 |

终端确认 / 恢复 Tailscale 状态命令：

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale set --exit-node= --accept-dns=true
```

#### 2. Clash Verge Rev 完整分流配置（`PVE Split`）

Clash Verge Rev 在 macOS 的配置目录位于：

```text
~/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/
├── profiles/         # 本地订阅配置（如 PVE Split）与全局 Merge.yaml
├── verge.yaml        # 应用设置（端口 7897、系统代理开关等）
├── config.yaml       # 内核基础配置
├── dns_config.yaml   # DNS 覆写配置
└── clash-verge.yaml  # 运行时合并生成的最终配置
```

在 Clash Verge Rev 中新建或编辑本地配置 `PVE Split`（如连第二账号，把 `100.95.121.30` 改为 `100.93.250.14`）：

```yaml
mixed-port: 7897
allow-lan: false
mode: rule
log-level: info
ipv6: true
proxies:
  - name: PVE-Japan
    type: socks5
    server: 100.95.121.30
    port: 10808
    udp: true
proxy-groups:
  - name: PVE
    type: select
    proxies:
      - PVE-Japan
      - DIRECT
rules:
  # 1. Tailscale 自身与内网设备永远直连（防止回环与唤醒重连死锁）
  - PROCESS-NAME,Tailscale,DIRECT
  - PROCESS-NAME,io.tailscale.ipn.macsys.network-extension,DIRECT
  - DOMAIN-SUFFIX,ts.net,DIRECT
  - DOMAIN-SUFFIX,tailscale.com,DIRECT
  - DOMAIN-SUFFIX,tailscale.io,DIRECT
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve
  - IP-CIDR6,fd7a:115c:a1e0::/48,DIRECT,no-resolve

  # 2. 本地 / 局域网直连
  - IP-CIDR,127.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,10.0.0.0/8,DIRECT,no-resolve
  - IP-CIDR,172.16.0.0/12,DIRECT,no-resolve
  - IP-CIDR,192.168.0.0/16,DIRECT,no-resolve
  - IP-CIDR,169.254.0.0/16,DIRECT,no-resolve
  - IP-CIDR6,::1/128,DIRECT,no-resolve
  - IP-CIDR6,fc00::/7,DIRECT,no-resolve
  - IP-CIDR6,fe80::/10,DIRECT,no-resolve
  - GEOSITE,private,DIRECT

  # 3. 常用 AI / 开发 / 海外服务优先走日本 PVE（按域名直判，不触发本地 DNS）
  - DOMAIN-SUFFIX,openai.com,PVE
  - DOMAIN-SUFFIX,chatgpt.com,PVE
  - DOMAIN-SUFFIX,oaistatic.com,PVE
  - DOMAIN-SUFFIX,oaiusercontent.com,PVE
  - DOMAIN-SUFFIX,anthropic.com,PVE
  - DOMAIN-SUFFIX,claude.ai,PVE
  - DOMAIN-SUFFIX,claude.com,PVE
  - DOMAIN-SUFFIX,google.com,PVE
  - DOMAIN-SUFFIX,googleapis.com,PVE
  - DOMAIN-SUFFIX,gstatic.com,PVE
  - DOMAIN-SUFFIX,googlevideo.com,PVE
  - DOMAIN-SUFFIX,youtube.com,PVE
  - DOMAIN-SUFFIX,github.com,PVE
  - DOMAIN-SUFFIX,githubusercontent.com,PVE
  - DOMAIN-SUFFIX,githubassets.com,PVE
  - DOMAIN-SUFFIX,cursor.sh,PVE
  - DOMAIN-SUFFIX,cursor.com,PVE
  - DOMAIN-SUFFIX,x.ai,PVE
  - DOMAIN-SUFFIX,grok.com,PVE
  - GEOSITE,openai,PVE
  - GEOSITE,anthropic,PVE
  - GEOSITE,google,PVE
  - GEOSITE,github,PVE

  # 4. 中国大陆域名与常见国内 CDN 直连
  - GEOSITE,cn,DIRECT
  - GEOSITE,apple-cn,DIRECT
  - GEOSITE,steam@cn,DIRECT

  # 5. 其余已知海外域名走日本 PVE（排在 GEOIP,CN 之前，彻底避免本地 DNS 污染）
  - GEOSITE,geolocation-!cn,PVE

  # 6. 国内 IP 直连，其余兜底走日本 PVE
  - GEOIP,CN,DIRECT
  - MATCH,PVE
```

> **规则顺序要点**：
> - `GEOSITE,geolocation-!cn,PVE` 和常用海外/AI 域名必须排在 `GEOIP,CN,DIRECT` **之前**。否则系统代理收到未命中的海外域名时，为了判断 `GEOIP,CN` 会先走本机运营商 DNS 解析，在中国大陆环境下可能拿到被污染的 IP 导致误判或超时。
> - 建议将 `100.64.0.0/10` 和 `*.ts.net` 也加入 macOS Wi-Fi 系统代理绕过列表（Bypass），避免访问 Tailnet 内其他机器时经过 Clash。

#### 3. 避坑指南 1：为什么 macOS 上不要在 Clash Verge Rev 里直接开启 TUN 模式？

在 `Tailscale App + Clash Verge Rev` 双开模式下，**不要在 Clash Verge Rev 里直接开启 TUN 模式**：

1. **代理出站被强绑 `en0` 导致黑洞**：Clash Verge Rev 的 TUN 模式默认开启 `auto-detect-interface: true`。mihomo 在 macOS 上会检测到默认网关所在的物理网卡（`en0`），并将**所有对外拨号**强行绑定到 `en0`——包括代理节点 `PVE-Japan`（`100.95.121.30:10808`）本身。但 `100.95.121.30` 仅在 Tailscale 的虚拟网卡（`utunX`）上可达，强绑 `en0` 后会导致代理流量彻底黑洞、外网全部中断。
2. **关闭 Tailscale DNS 会连带破坏 Exit Node 兜底**：如果为了配合 TUN 误执行了 `Tailscale set --accept-dns=false`，一旦后续关掉 Clash 想临时切回 Tailscale Exit Node 救急，系统会继续使用本地运营商 DNS 解析海外域名，导致 Exit Node 同样打不开外网。

> **结论**：macOS 上同时用 Tailscale App 与 Clash Verge Rev 时，**稳定方案是「系统代理模式 + Tailscale 保持 `--accept-dns=true`」**；若希望全系统（包括所有不读系统代理的终端 CLI）走单网卡 TUN 透明代理，请直接使用下面 **7.3 节的 `sing-box`（SFM）单 App 方案**（通过 `detour: "ts-ep"` 原生经内置 Tailscale 出站，不存在双 `utun` 抢路由问题）。

#### 4. 避坑指南 2：Codex 桌面端卡在「再接続中」及终端 CLI 代理配置

**故障现象**：浏览器和 Codex 普通 HTTPS 请求都能通，但 Codex 桌面端发送消息一直卡在「再接続中 2/5」并报网络错误，或终端里的 `codex` / `curl` / `claude` 无法连接外网。

**真实根因（非 Clash 规则遗漏）**：
- Codex 的普通 HTTP 请求会走 `system_proxy_fallback` 命中 `127.0.0.1:7897`；
- 但发消息使用的 WebSocket 连接（`responses_websocket` 和 `wss://chatgpt.com/backend-api/wham/remote/control/server`）在 `respect_system_proxy = false`（默认值）时会**绕过 macOS 系统代理**，直接用本机网卡连接被 DNS 污染的 IP，长期卡在 `SYN_SENT` 超时。

**修复方法（Codex 桌面端 & CLI）**：

在 `~/.codex/config.toml` 中加入：

```toml
[features]
respect_system_proxy = true
```

保存后**完全退出（`⌘Q`）再重新打开 Codex 桌面端**生效。可用下面命令确认开关已生效：

```bash
/Applications/ChatGPT.app/Contents/Resources/codex-cli/CodexCLI.app/Contents/MacOS/codex features list | grep proxy
# 应看到：respect_system_proxy  experimental  true
```

**其他终端 CLI 工具（`curl`、`git`、`claude`、`npm` 等）**：

系统代理模式下，大多数终端 CLI 不会自动读取 macOS 系统代理；需要走代理时在当前终端导出环境变量即可：

```bash
export HTTP_PROXY="http://127.0.0.1:7897"
export HTTPS_PROXY="http://127.0.0.1:7897"
export ALL_PROXY="socks5://127.0.0.1:7897"
export NO_PROXY="localhost,127.0.0.1,192.168.0.0/16,10.0.0.0/8,172.16.0.0/12,100.64.0.0/10,.local,.ts.net"
```

#### 5. 避坑指南 3：网络每隔几十秒被自动重置（遗留恢复任务）

如果遇到 Tailscale 的 Exit Node 每隔固定时间自动切回开启、同时 Wi-Fi 系统代理反复被关闭（Clash 日志频繁报 `dial tcp 100.95.121.30:10808: i/o timeout`），检查是否存在测试时遗留的 `launchd` 定时/保活恢复任务：

```bash
launchctl list | grep -iE 'pve|split|restore'
# 若看到类似 local.pve.split.check.* 的残留任务，立即移除：
launchctl remove <任务Label>
```

#### 6. macOS 分流一键验收命令

```bash
# 1. 确认 Tailscale 直连 pve、Exit Node 已关、CorpDNS 开启
/Applications/Tailscale.app/Contents/MacOS/Tailscale status
/Applications/Tailscale.app/Contents/MacOS/Tailscale debug prefs | grep -E 'ExitNodeID|CorpDNS'

# 2. 确认系统代理指向 127.0.0.1:7897
scutil --proxy

# 3. 验证国内走本地直连（应返回中国大陆宽带 IP）
curl -sS --max-time 6 -x http://127.0.0.1:7897 https://myip.ipip.net

# 4. 验证海外走日本 PVE（应返回日本家庭宽带 IP）
curl -sS --max-time 6 -x http://127.0.0.1:7897 https://ifconfig.me/ip; echo

# 5. 验证 OpenAI / Google 经 Clash 正常连通
curl -sS --max-time 6 -o /dev/null -w "OpenAI: HTTP %{http_code} (%{time_total}s)\n" -x http://127.0.0.1:7897 https://api.openai.com/v1/models
curl -sS --max-time 6 -o /dev/null -w "Google: HTTP %{http_code} (%{time_total}s)\n" -x http://127.0.0.1:7897 https://www.google.com
```

---

### 7.3 iOS（iPhone）与 Android 使用方法（单 App 零公网暴露分流）

iOS 和 Android 系统在同一时间都**只能激活一个 VPN 隧道**，因此无法同时开启“Tailscale App VPN”和“Clash/Shadowrocket VPN”。

最佳零公网暴露解法是使用官方 **sing-box 客户端**：
- **iOS**：App Store 搜索安装 **sing-box VT**（需非国区 Apple ID）
- **Android**：GitHub Release / F-Droid 安装 **sing-box (SFA)**

`sing-box` 原生内置了 `tailscale` endpoint，可以在**单个 App 内**同时完成：接入 Tailscale 内网 + 按中国大陆规则分流（国内直连、国外走 `pve` 的 `10808` 代理、访问家里 `100.64.0.0/10` 设备走 Tailscale 内网）。

#### 通用配置模板（iOS / Android / macOS SFM 通用）
将以下 JSON 导入 sing-box（使用第二账号时，将 `server` 改为 `100.93.250.14` 即可）：

```json
{
  "log": { "level": "info" },
  "dns": {
    "servers": [
      { "tag": "dns-remote", "type": "https", "server": "1.1.1.1", "detour": "pve-jp" },
      { "tag": "dns-cn", "type": "https", "server": "223.5.5.5" },
      { "tag": "dns-ts", "type": "tailscale", "endpoint": "ts-ep" }
    ],
    "rules": [
      { "domain_suffix": ["ts.net"], "server": "dns-ts" },
      { "rule_set": ["geosite-cn"], "server": "dns-cn" }
    ],
    "final": "dns-remote"
  },
  "endpoints": [
    {
      "type": "tailscale",
      "tag": "ts-ep",
      "state_directory": "tailscale-state",
      "hostname": "my-mobile-sb",
      "accept_routes": false
    }
  ],
  "inbounds": [
    {
      "type": "tun",
      "tag": "tun-in",
      "address": ["172.19.0.1/30"],
      "auto_route": true,
      "strict_route": true
    }
  ],
  "outbounds": [
    {
      "type": "socks",
      "tag": "pve-jp",
      "server": "100.95.121.30",
      "server_port": 10808,
      "detour": "ts-ep"
    },
    { "type": "direct", "tag": "direct" }
  ],
  "route": {
    "auto_detect_interface": true,
    "default_domain_resolver": "dns-cn",
    "rule_set": [
      {
        "tag": "geosite-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/SagerNet/sing-geosite/rule-set/geosite-cn.srs",
        "download_detour": "pve-jp"
      },
      {
        "tag": "geoip-cn",
        "type": "remote",
        "format": "binary",
        "url": "https://raw.githubusercontent.com/SagerNet/sing-geoip/rule-set/geoip-cn.srs",
        "download_detour": "pve-jp"
      }
    ],
    "rules": [
      { "action": "sniff" },
      { "protocol": "dns", "action": "hijack-dns" },
      { "ip_is_private": true, "outbound": "direct" },
      { "ip_cidr": ["100.64.0.0/10"], "outbound": "ts-ep" },
      { "rule_set": ["geosite-cn", "geoip-cn"], "outbound": "direct" }
    ],
    "final": "pve-jp"
  }
}
```

#### 首次启动登录步骤
1. 启动 sing-box 后，打开 App 内的 **Logs（日志）**，可以看到一条 `https://login.tailscale.com/a/...` 登录链接；在浏览器打开并登录你的 Tailscale 账号授权即可（或者直接在 Tailscale 管理后台生成一个 `auth_key` 填到 `endpoints[0].auth_key` 中免扫码自动登录）。
2. 登录成功后，之后每次开关 sing-box 就会自动连上 Tailscale，实现 **国内直连 + 国外走日本 `pve` + 零公网端口暴露**。
3. **备用方案**：如果临时不想折腾分流或只需要全局走日本网络，随时切回官方 Tailscale App 选 `pve` / `pve-second` 作为 Exit Node 即可，两套方式完全共存、互不冲突。
