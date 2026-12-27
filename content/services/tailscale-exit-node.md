---
title: PVE 部署双实例 Tailscale Exit Node 穿透回日本完整指南与排障手册
description: 记录在 Proxmox VE 上同时运行两个隔离 Tailscale Exit Node 的原理、netns 配置、真实 iptables NAT 故障复盘、6 步自助排障手册，以及性能优化与国内外分流方案。
date: 2026-12-27
tags:
  - pve
  - tailscale
  - networking
  - exit-node
  - netns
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

## 6. 进阶优化建议

1. **在管理后台关闭密钥过期（高优先级）**
   - 默认节点密钥 180 天过期。建议分别登录两个账号的 Tailscale 管理后台，给 `pve` 和 `pve-second` 开启 **Disable key expiry**，防止人在海外时节点到期失联。
2. **开启物理网卡 UDP GRO Forwarding（官方推荐性能调优）**
   - Tailscale 官方文档推荐在 Linux Exit Node 的物理网卡（本机为 `nic0`）上开启 UDP GRO 转发，可明显降低高吞吐时的 CPU 占用并提升速率：
     ```bash
     sudo /sbin/ethtool -K nic0 rx-udp-gro-forwarding on rx-gro-list off
     ```
   - 如需重启后持久化，可通过 systemd oneshot 服务或 `/etc/network/interfaces` 的 `post-up` 钩子自动执行。
3. **开启 TCP BBR 拥塞控制（改善跨境高延迟链路）**
   - 跨境链路（~100ms 延迟 + 晚高峰偶发丢包）下，BBR 比默认 `cubic` 抗丢包表现更好，可在 `/etc/sysctl.d/` 中配置 `net.core.default_qdisc = fq` 与 `net.ipv4.tcp_congestion_control = bbr`。

---

## 7. 国内外分流方案（中国网站直连、国外网站走日本 `pve`）

Tailscale 原生 Exit Node 是**全局代理（`0.0.0.0/0`）**，不支持按中国大陆域名/GeoIP 自动分流。如果人在国内，想实现“国内 App/网站直连、海外服务走日本 `pve`”，推荐按设备采用以下方案：

### 7.1 macOS（最简单、零公网暴露）
macOS 可以同时运行 Tailscale 与分流代理客户端（如 **Clash Verge Rev**、**Surge**、**Mihomo**、**Sing-box**）：
1. **在 `pve` 上跑一个仅监听 Tailscale 内网的轻量代理**（例如 `sing-box` / `mihomo` / `gost` 监听在 `100.95.121.30:10808`，提供 SOCKS5/HTTP，不暴露到公网）。
2. **Mac 上打开 Tailscale，但不要选择 Exit Node**（只用来保持与 `pve` 的加密直连内网）。
3. **Mac 上打开 Clash Verge Rev / Surge**：
   - 新增一个 SOCKS5/HTTP 节点，指向 `100.95.121.30:10808`（走 Tailscale 加密隧道）。
   - 分流规则选常规的“规则模式”：`GEOSITE,CN` / `GEOIP,CN` 走 `DIRECT`，其余国外流量走 `pve` 节点。

### 7.2 iPhone / iOS（解决“只能开一个 VPN”的限制）
iOS 系统限制同一时间只能激活一个 VPN 隧道，因此无法同时开启 Tailscale App 和 Shadowrocket/Surge 的 VPN。常见两种做法：
- **方案 A（推荐，单 App 同时搞定 Tailscale 内网 + 国内外分流）**：使用支持内置 Tailscale 协议栈的客户端（如 **sing-box / SFI** 的 `tailscale` endpoint），在客户端里直接接入 Tailscale 并用 GeoIP/GeoSite 规则把国内流量直连、国外流量发往 `pve` 代理端口。
- **方案 B（轻量稳妥，适合 Surge / Shadowrocket / Stash 用户）**：在 `pve` 上直接部署标准代理入站（如 VLESS+Reality / Hysteria2 / WireGuard，配合路由器端口转发或 DDNS），iPhone 只开 Surge / Shadowrocket 做国内外分流；需要访问家里内网或管理 `pve` 时再按需切换 Tailscale。
