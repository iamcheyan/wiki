---
title: "MobiInfer：16GB 安卓手机本地高速跑通 35B MoE 大模型的端侧 NPU 推理框架"
description: "上海交大 IPADS 实验室开源的安卓端侧推理框架，结合高通 Hexagon NPU、闪存流式加载与弹性专家缓存，在手机上跑出 45–76 tok/s。"
date: 2026-12-24
tags:
  - x-bookmarks
  - ai
  - llm
  - mobile
  - inference
---

# MobiInfer：16GB 安卓手机本地高速跑通 35B MoE 大模型的端侧 NPU 推理框架

> 来源：X 收藏 [@NFT_Chen 的推文](https://x.com/NFT_Chen/status/2134651827127984560)（对照官方仓库 `IPADS-SAI/Mobiinfer-Android` 文档核对整理）。

## 这是什么

[MobiInfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android) 是由上海交通大学 IPADS 实验室开源的端侧大模型推理框架及安卓应用。它引入了完整的 **Qualcomm Hexagon NPU 后端**，专门攻克“在内存受限的智能手机上流畅运行超大 MoE（混合专家）模型”这一难题——典型代表就是将整包约 **24.8 GB** 的 **Qwen4-35B-A3B（Q2_K 量化）** 塞进一台 **16 GB 内存的安卓手机**里高速推理。

## 为什么值得深入了解

传统上，24.8 GB 的权重文件超过 16 GB 物理内存，在手机上要么直接 OOM 闪退，要么退回纯 CPU 推理（同级模型在手机纯 CPU 上仅 0.68–1.51 tok/s，几乎不可用）。

MobiInfer 利用 MoE 模型“总参数大、但每个 Token 仅激活约 3B 参数”的稀疏特性，打通了 NPU 算力 + UFS 闪存带宽 + 内存弹性调度的整条链路，让 16 GB 旗舰安卓机不仅能以 **76.7 tok/s** 峰值解码，甚至在**与《原神》分屏并发时仍稳定在 45.4 tok/s 且游戏侧 0% 掉帧**。

## 核心原理与关键细节

1. **高通 Hexagon NPU 全链路加速**：采用 0-spill HVX 内核，将矩阵计算卸载到骁龙旗舰的 Hexagon HTP/NPU 上。
2. **专家权重闪存流式加载（`O_DIRECT`）+ 跨层预取**：不把全部 40 层专家常驻内存，而是基于 `O_DIRECT` 绕过系统页缓存直接从闪存流式读取所需专家，并做跨层预取隐藏 I/O 延迟。
3. **DFlash2 / DSpark 投机采样**：在端侧引入轻量草稿模型（如 DFlash2 Q4_0）并行验证多个 Token，把单次专家加载摊薄到多个输出 Token 上，极大放大有效解码速率。
4. **弹性专家缓存（Elastic Expert Cache）**：当手机前台启动大型游戏等导致系统内存承压时，框架可在约 **10 ms** 内瞬时回收 **1.85–5.60 GiB** 的专家缓存池，同时保证输出 **100% 逐位一致**，配合自适应 DMA 防掉帧机制不抢占游戏流畅度。
5. **长对话优化**：支持 **2.5 GiB 磁盘 KV 快照**（恢复提速 3.5×–10.5×）以及多轮对话 `<think>` 剥离后的 **100% 前缀缓存复用**，上下文长度最高可设到 128K。

官方公布的关键实测表现（16 GB 骁龙旗舰，开启 `O_DIRECT`）：
- **Prefill（4K/8K）**：突破 **500+ tok/s**（Gen6 最高 767.8 tok/s）；
- **Decode 解码**：峰值 **76.7 tok/s**（中文代码场景约 58.3 tok/s）；
- **4 GB 低内存档位**：仍可保持 **24.3 tok/s**；
- **分屏跑《原神》**：模型稳在 **45.4 tok/s**，游戏零掉帧；
- 额外还支持端侧文生图（MOSS-Image FP16，骁龙 8 Elite 上 256×256 4 步耗时 10 秒）。

## 怎么上手 / 实操建议

整体只需三步（App 默认已配好 Hexagon NPU 最优参数、投机采样与弹性缓存）：

1. **安装 APK**：从 [GitHub Releases](https://github.com/IPADS-SAI/Mobiinfer-Android/releases) 下载最新安装包并安装（也可通过 ADB）：

```bash
adb install -r MobiInfer-Android-<version>.apk
```

2. **下载默认模型**：打开 App -> **模型管理（Model Manager）** -> 选择默认推荐的 `Qwen4-35B-A3B (Q2_K, NPU)` 下载。整包约 **24.8 GB**（含主模型、DFlash2 草稿与 40 层 tiled 专家），App 会从 ModelScope 拉取并按 `SHA256SUMS` 逐一校验。务必连 Wi-Fi 并预留至少 25 GB 存储空间。
3. **直接开聊或按需微调**：选中模型即可对话；如需控制后台占用，可在设置页手动调整内存预算、上下文长度（最高 128K）和自适应 DMA 防掉帧开关。

## 局限与避坑

- **芯片门槛明确**：目前仅支持搭载**骁龙 8 Elite、骁龙 8 Elite Gen 5、骁龙 8 Elite Gen 6**（第四代至第六代骁龙旗舰）的安卓手机，其他芯片或 iOS 暂不支持。
- **存储空间占用大**：单套默认模型包接近 25 GB，加上磁盘 KV 快照会占用可观的闪存空间。
- **商业授权边界**：项目采用 Apache 2.0 许可，但原推与仓库提示**商业使用需另行签署协议**，商用集成前请仔细核对仓库 LICENSE 说明。

## 参考链接

- 原推文：[@NFT_Chen](https://x.com/NFT_Chen/status/2134651827127984560)
- GitHub 仓库：[IPADS-SAI/Mobiinfer-Android](https://github.com/IPADS-SAI/Mobiinfer-Android)
- Android APK 发布页：[Mobiinfer-Android Releases](https://github.com/IPADS-SAI/Mobiinfer-Android/releases)
