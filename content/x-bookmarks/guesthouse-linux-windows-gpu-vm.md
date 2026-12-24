---
title: "Guesthouse：免显卡直通，让宿主机与多台虚拟机共享同一块主 GPU"
description: "ruxnlabs/guesthouse 通过 Hyper-V GPU-PV 与零拷贝帧路径，在 Linux/Windows/macOS 宿主机上实现近原生 3D、CUDA 与硬件编解码虚拟机。"
date: 2026-12-24
tags:
  - x-bookmarks
  - linux
  - virtualization
  - gpu
  - infra
---

# Guesthouse：免显卡直通，让宿主机与多台虚拟机共享同一块主 GPU

> 来源：X 收藏 [@haoyn231 的推文](https://x.com/haoyn231/status/2135046562074198370)（结合官方仓库 `ruxnlabs/guesthouse` 文档整理）。

## 这是什么

[Guesthouse](https://github.com/ruxnlabs/guesthouse) 是由 ruxnlabs 开发的跨平台 GPU 虚拟机方案，核心目标是**让宿主机和所有虚拟机同时共享同一块主显卡**，在 Windows、Ubuntu、Android 和 macOS 客户机里直接跑真实的 3D 渲染、GPU 计算（CUDA / OpenCL / Vulkan）和硬件视频编解码——而且**不需要做 VFIO 显卡直通、不需要插显卡欺骗器（dummy plug），也不会让宿主机黑屏失去桌面显示**。

## 为什么值得深入了解

在 Linux 上开一台“能干重活”的 Windows 虚拟机（跑工业软件、CAD 或 3D 应用）一直是老大难问题：

- **VFIO 显卡直通**：整张卡独占给虚拟机，单卡用户宿主机直接失去图形输出，配置 IOMMU 分组和 Looking Glass 也非常折腾；
- **VirGL / VirtIO-GPU**：通用性好但对 Windows 驱动和重度 3D / CUDA 生态支持始终不完整。

Guesthouse 走的是**直接 GPU 共享**路线，在 Linux 宿主机上实测 Windows 虚拟机跑 Unigine Superposition 可达 **122 FPS**，甚至支持 Proxmox VE、NixOS 和无头 CLI 部署，非常适合单显卡 Linux 桌面或服务器用户。

## 核心原理与关键细节

1. **Linux / Windows 宿主机：直接 GPU 共享，无图形 API 翻译损耗**
   - **Linux 宿主机**：通过 VMBus 上的 **Hyper-V GPU-PV（`dxgkrnl`）** 协议与 Windows 客户机通信，因此 Windows 客户机可以直接加载原厂 NVIDIA、AMD 或 Intel 驱动；Ubuntu 等 Linux 客户机则可通过 `nvfwd` 使用 `nvidia-smi`、CUDA 和 Vulkan。
   - **Windows 11 宿主机**：直接借助系统自带的 HCS / Virtual Machine Platform 对显卡进行切分（Home 版与 Pro 版均可用，无需 Hyper-V Pro 授权）。
   - **Apple Silicon macOS 宿主机（预览版）**：客户机显卡由 **Kosmodrom** 提供，底层映射到 Metal 4，并配有原生 GPUI 管理界面和 2x Retina 缩放。
2. **零拷贝帧路径**：画面全程停留在显存内（Linux 走 DMA-BUF，Windows 走 DXGI，macOS 走 IOSurface），最高支持 4K、HDR 和高刷新率。
3. **硬件编解码与计算完整透出**：NVIDIA 卡支持 NVENC、NVDEC、CUDA（`nvfwd`）和 OpenCL；AMD Radeon 支持硬件编解码。
4. **桌面整合与安全隔离**：支持快照（驱动升级前自动快照）、秒级克隆、拖拽传文件、共享文件夹、Wayland 独立应用窗口模式、共享宿主机 CUPS 打印机以及基于 `remoteman` 的局域网硬编码串流；Linux 下 QEMU 与 GPU 守护进程默认跑在 **Landlock + seccomp** 沙箱内。

## 怎么上手 / 实操建议

Linux 与 macOS 均提供统一安装脚本（支持先 `--dry-run` 检查会改动哪些文件）：

```bash
# 先预览安装计划，不修改系统
curl -fsSL https://pkg.ruxn.com/install.sh | sh -s -- --os=linux --dry-run

# 正式安装（自动识别 Linux 或 macOS）
curl -fsSL https://pkg.ruxn.com/install.sh | sh
```

发行版原生包仓库（[pkg.ruxn.com](https://pkg.ruxn.com)）已覆盖：
- Debian 13 / Ubuntu 24.04+（`apt`）、Fedora（`dnf`）、Arch Linux（`pacman`）以及 **Proxmox VE**；
- 也提供便携 GUI AppImage（GitHub Releases）、NixOS Flake 和纯命令行无头工具 `guesthouse-vm`。

## 局限与避坑

- **仍处于早期快速迭代阶段**：当前 Linux 端为 0.24.0、Windows 端为 0.17.0 预览版、macOS 为签名 Nightly（且 macOS 端要求 Apple Silicon + macOS 27）；NVIDIA 和 AMD 显卡较稳定，Intel Arc 仍属实验性，Linux 上跑 Android / macOS 客户机也为预览状态，动手前务必先查 `docs/card-support.md`。
- **注意许可证并非 OSI 开源协议**：项目采用 **RUXN Personal Use 1.1** 个人使用许可（商用需走 Enterprise 授权），不要误当成 MIT / Apache 项目直接用于企业生产分发。

## 参考链接

- 原推文：[@haoyn231](https://x.com/haoyn231/status/2135046562074198370)
- GitHub 仓库：[ruxnlabs/guesthouse](https://github.com/ruxnlabs/guesthouse)
- 官方网站：[guesthouse.ruxn.com](https://guesthouse.ruxn.com)
- 软件包仓库：[pkg.ruxn.com](https://pkg.ruxn.com)
