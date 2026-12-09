---
title: 将 PVE 宿主机原地改为普通 Debian：调查与迁移方案
description: 记录一台 Debian 13 / PVE 9 宿主机的只读调查结果、原地去除 PVE 的可行性、启动与显卡依赖，以及保留回滚能力的分阶段迁移方案。
date: 2026-12-09
tags:
  - linux
  - debian
  - proxmox
  - migration
---

# 将 PVE 宿主机原地改为普通 Debian：调查与迁移方案

## 结论

**当前宿主机已是 Debian 13（trixie），因此目标不是“换发行版”，而是在不格式化根盘的前提下，把一套安装了 PVE 9 的 Debian 系统逐步改造成普通 Debian 主机。技术上可行，不必从头重装 Debian。**

但这不是安全的一步卸载：PVE 管理栈、专用内核、固件、启动加载器和显卡直通配置相互关联。应先确保另一台机器上的 Debian 客体已能独立启动并接管所需服务，再从普通 Debian 内核启动宿主机、解除 GPU 直通，确认远程管理可用后，才模拟并执行 PVE 组件移除。

此方案属于**基于本机当前软件布局的审慎运维计划**，不是 Proxmox 官方支持的“一键转换流程”。PVE 官方指南描述的是在 Debian 上安装 PVE；反向移除 PVE 后，是否完全恢复成与干净 Debian 安装相同的包状态，官方文档没有保证。

## 已核实的当前主机状态

调查通过 SSH 对宿主机执行只读命令；没有安装、卸载、重启或改写配置。

- 系统：Debian GNU/Linux 13.6，PVE 9.2.11，x86-64。
- 根文件系统：`/dev/mapper/pve-root` 上的 ext4，约 96 GiB LV，根分区使用率约 18%。
- 启动：UEFI + GRUB，EFI 系统分区独立挂载；当前 EFI 启动项指向 Proxmox shim。Secure Boot 当前关闭。
- 存储：NVMe 使用 LVM-thin，包含宿主机根盘及多个 VM 磁盘。thin pool 使用率约 81%；正在运行的 VM 磁盘逻辑容量为 512 GiB，该 thin LV 的 Data% 约为 99.98%，表示其绝大多数逻辑块已有映射，**不是宿主机 thin pool 或客体文件系统已满**。迁移前仍须检查 pool 可用空间、快照和并发写入余量。
- 当前没有 `linux-image-amd64` 普通 Debian 内核，运行的是 PVE 7.0.14 内核。Debian 软件源可提供 Debian 6.12 内核；仅模拟安装该内核时不会移除 PVE 包。
- 宿主机核显仍由 `vfio-pci` 驱动占用，配置包含按设备 ID 绑定 `vfio-pci` 并屏蔽 `i915`，VM 配置把对应设备直通给客体。
- 宿主机网络使用 ifupdown2 管理的 `vmbr0` 静态桥接。去掉 PVE 软件包时，不能假设网桥会自动转为普通网卡配置；应先备份并验证计划中的网络配置。
- PVE 包集包括 `proxmox-ve`、`pve-manager`、`pve-cluster`、`pve-qemu-kvm`、PVE 防火墙/HA、Proxmox 专用内核与 `pve-firmware`。本机不是 Corosync 集群节点；`pvecm status` 报告未找到 corosync 配置。
- 有本地 VM（包括 Debian 客体和 Windows 客体）；本机 LVM-thin 中还存在快照及其他虚拟磁盘。此次调查没有启动、停止或修改它们。
- NAS 当前由 PVE 以只读 Btrfs 方式挂载。**不可在本迁移中顺手改为读写或执行 Btrfs 清理操作**；只读策略是为避免既有存储问题引发 OOM。

## 迁移前置条件

1. 将目标 Debian 客体放到另一台机器后，确认它独立启动，不再依赖旧 PVE 上的虚拟磁盘、网络或 PCI 设备；确认服务、远程管理入口和所需数据都在目标端可用。
2. 决定旧宿主机上的 Windows VM、其磁盘及 PVE 快照/配置是继续保留、另行迁移还是明确放弃。未作决定前不要删除 LV、thin-pool 卷或快照。
3. 保存宿主机的 `/etc`、PVE VM/存储配置、EFI/GRUB 信息、已安装包清单及重要服务配置到**不依赖宿主机系统盘**的位置；归档中不得包含未加密凭据。
4. 准备可启动的 Debian 安装/救援介质及带外控制方式（现场键盘显示器或已验证的远程控制台），并确认能从 UEFI 启动。当前远程 SSH 不能替代坏启动时的本地/带外恢复能力。
5. 预留维护窗口；普通内核首次启动和 PVE 服务移除都会要求重启。当前 VM、NAS、SMB 和网络服务可能因此短时中断。
6. 先为宿主机选择明确的用途：纯服务器、桌面主机，或服务器加图形桌面。安装桌面环境是独立决策；“普通 Debian”本身不要求安装 GUI。

## 建议的分阶段执行顺序

以下是后续实施计划，**本次未执行**。

### 阶段 A：迁出客体并冻结变更

- 在新主机上完成目标 Debian 客体的独立开机及服务验证。
- 记录 VM 关闭后是否还需要旧 PVE 上其他虚拟机；确认所有虚拟机磁盘和快照的处置方式。
- 备份宿主机设置与 PVE 配置，并把恢复副本放在独立设备/机器上。
- 不对 NAS 的只读挂载做变更。

### 阶段 B：安装普通 Debian 内核，保留 PVE 作为回退

- 使用 Debian 13 官方软件源安装 `linux-image-amd64`，并检查新 initramfs、GRUB 菜单项及 EFI 分区空间。
- **APT 模拟证明：本机单独安装 `linux-image-amd64` 会新增 Debian 内核，不会移除 PVE 软件包。** 这是适合先做、可保留原 PVE 内核回退选项的步骤。
- 确认 GRUB 仍可选择旧 PVE 内核；优先通过维护控制台进行一次可回退的 Debian 内核启动验证。
- 如果当前 PVE 组件仍在工作，先不要移除 PVE 包或 PVE 内核。

### 阶段 C：释放核显、转为普通 Debian 驱动

- 在 PVE 仍可回退的阶段，先修改 VM 设置，使目标 VM 不再占用宿主机核显；必要时先关闭 VM。
- 再移除或调整 `vfio.conf` 中对核显的绑定、`i915` 黑名单和相关 initramfs 配置，重建 initramfs 后重启。
- 验证核显由 `i915` 驱动接管、`/dev/dri` 节点存在，检查 DRM/固件日志；桌面加速另行验证。
- 不能只删除黑名单就认为显卡已切换：PCI 设备可能仍绑定 VFIO，VM 也可能仍配置直通。

### 阶段 D：去掉 PVE 管理软件，保留普通 Debian 基础

- 先禁用 PVE 软件源，并确保 Debian 13 官方源正常；先运行 `apt update` 并核对包候选版本。
- 查看 `apt-get -s purge` 对精确 PVE 包集合的完整输出。调查中模拟移除 PVE 管理栈会移除约 17 个 PVE 相关包，但也会尝试从 PVE 仓库升级部分 Perl/PVE 库，因此需先消除仓库混用影响，并重新模拟。
- **不要照抄本页的模拟命令直接执行。** 精确移除列表应按届时 VM/服务依赖生成，并检查是否误删 `openssh-server`、网络、LVM、GRUB、文件系统或必要服务。
- Debian 的 `firmware-intel-graphics` 等包与 `pve-firmware` 有冲突；本机模拟安装 Intel 固件时会移除 `pve-firmware` 及 PVE 内核元包。应在普通 Debian 内核和 GPU 回退路径已验证后，再按需求迁移固件包。
- 先按官方 Debian 包的依赖恢复普通 GRUB/EFI 包，在维护控制台检查 UEFI 启动项与 Debian GRUB 文件，再移除 Proxmox shim/PVE 启动相关包。**不要手工删除 EFI 分区、EFI 文件或全部 GRUB 包。**
- `vmbr0` 是普通 Linux bridge，可以保留并由 ifupdown2 管理；如打算改用 NetworkManager 或 systemd-networkd，应一次只切换一个网络管理器，并保留本地控制台与旧配置，避免 SSH 断连。
- 移除 PVE 包后，分别检查 systemd 单元、包依赖、网络、SSH、存储、SMB/NFS、Docker、Tailscale（若使用）及显卡。不要盲目运行 `apt autoremove`。

### 阶段 E：验收与回退

- 从冷启动测试普通 Debian 内核、EFI/GRUB、网络桥接、DNS、SSH、存储挂载、GPU 驱动和预期服务。
- 确认无需 PVE 的虚拟化管理服务、PVE Web UI 和 PVE 专用内核确实不再参与启动。
- 在宿主机稳定运行并通过重启验证之前，不清除旧 PVE 内核、VM 磁盘、thin-pool 数据或独立备份。
- 若普通内核启动失败，在 GRUB 选择保留的 PVE 内核；若 EFI/GRUB 损坏，则使用 Debian 救援介质挂载现有 root 和 EFI 分区后恢复引导。若磁盘布局或 LVM 有损，使用独立配置/数据备份恢复。

## 已完成的安全验证

- 通过 `apt-get -s install linux-image-amd64` 验证：只安装普通 Debian 内核不会移除 PVE 包。
- 通过 Debian Intel 固件安装模拟验证：会因包冲突移除 `pve-firmware` 和 PVE 内核元包，故必须延后处理。
- 通过 PVE 管理组件卸载模拟验证：当前模拟会移除 PVE 管理、集群、QEMU、HA/防火墙组件，并从 PVE 仓库升级部分 PVE/Perl 依赖；卸载前需先处理仓库优先级并重新模拟。
- 这些均为 APT 模拟，**没有实际安装或卸载任何软件**。

## 尚未核实 / 不应假设

- 当前宿主机所有 PVE 服务、定时任务和共享目录在迁移后是否仍需保留。
- Windows VM、其快照及其他历史 VM 磁盘是否需要继续保存。
- LVM-thin 占用的具体构成及安全余量；pool 使用率约 81%，当前只读命令显示的卷/快照信息尚未做完整逐项盘点。
- 迁出目标 Debian 后，旧宿主机是否还需要提供 SMB、Tailscale、仪表盘或桌面服务。
- 新主机端的备份、启动与网络恢复能力是否已经实际验收。
- 对运行中的 VM 而言，任何正式移除方案都需在维护窗口再次进行完整 APT 模拟、配置备份与带外恢复检查。

## 参考

- [Proxmox VE 管理指南](https://pve.proxmox.com/pve-docs/pve-admin-guide.html)
- [Debian 13 安装 Proxmox VE 的官方指南](https://pve.proxmox.com/wiki/Install_Proxmox_VE_on_Debian_13_Trixie)（描述的是正向安装 PVE，不是官方的反向卸载流程）
- [Debian 13 发布说明](https://www.debian.org/releases/trixie/releasenotes)
