---
title: "Strata 0.2.37 发布：Qwen4-35B-A3B 本地推理全平台满血提速解析"
description: "MIT 开源本地大模型引擎 Strata 合并 340 个社区 PR，带来零环境变量全平台调优、显存溢出 CPU 并发补位与 Apple Silicon DFlash 2 默认开启。"
date: 2026-12-24
tags:
  - x-bookmarks
  - ai
  - llm
  - local-ai
  - inference
---

# Strata 0.2.37 发布：Qwen4-35B-A3B 本地推理全平台满血提速解析

> 来源：X 收藏 [@xiangxiang103 的推文](https://x.com/xiangxiang103/status/2135191090428846154)（对照官方 Release [Niko1221/Strata v0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) 核对整理）。

## 这是什么

[Strata](https://github.com/Niko1221/Strata) 是一个 MIT 开源的跨平台本地大模型推理引擎，支持桌面端聊天、代码工具接入和多模态图像处理。

**v0.2.37**（包含 App 0.2.37、Control 0.1.89 与 Qwen4-35B-A3B 引擎 0.1.89）是一次专门针对 **Qwen4-35B-A3B** MoE 模型的大版本性能重写：共合并 **178 位贡献者的 340 个 PR**，在横跨 NVIDIA CUDA、AMD HIP、Intel Arc SYCL 和 Apple Silicon Metal 4 的 **14 款以上真机 GPU** 上完成验证，实现了**零环境变量开箱即满血**。

## 为什么值得深入了解

本地运行 35B 级别的 MoE 模型（如 Qwen4-35B-A3B）一直有三大痛点：中端显卡显存一溢出就断崖式掉速、Mac 上吃不到最新投机采样红利、不同显卡厂商要翻遍文档调一堆环境变量。Strata 0.2.37 把这三块硬骨头集中啃了下来，还把所有投机采样模式做到 **100% 逐词无损对齐（bit-exact）**。

## 核心原理与关键细节

### 1. 显存溢出不再断崖掉速：CPU 缺页专家并发池 + 自动 KV 溢出
- 显存充足时零线程、零额外开销；
- 显存局部溢出（官方实测 25%–40% 溢出区间）时，自动调用全平台通用 CPU 并发池计算未驻留显存的 MoE 专家，同时把长上下文的冷 KV 缓存流式卸载到系统内存，把宝贵显存留给热专家；
- 单流冷解码速度最高提升 **4.90 倍**，并修复了 4 GB 笔记本独显 0 槽位卡死硬盘的问题。

### 2. Apple Silicon 全面补齐：默认开启 DFlash 2 + LOOK 与磁盘管线缓存
- 此前 Mac 用不了 DFlash 2，0.2.37 起正式在 Apple Silicon 上默认开启 **DFlash 2 + LOOK** 投机采样；
- 新增磁盘管线缓存，冷启动耗时从 **9.4 秒**压缩到 **0.56 秒**（提速 **16.7 倍**）；
- 修复了 16 GB M2 Pro 爆显存输出 NaN、M1 崩溃和 M4 长提示词卡死等顽疾。

### 3. 零环境变量全系实测数据（默认 `--kv int8` + DFlash 2）

| 设备 | 模型档位 | 0.2.37 实测亮点 |
|---|---|---|
| **RTX 5090 (32 GB, Linux)** | `GSQ-RCO-Q4_K_S + BF16 PLE` | 日常对话 **500.8 tok/s**、写代码 **812.7 tok/s**、长结构化输出峰值 **1,210.2 tok/s**（+34.4%）；32K 读速 **24,575.5 tok/s** |
| **RTX 5070 (12 GB, Windows)** | `Compact-v3` / `UD-Q4_K_XL` | 读速暴涨 **6.41×** 到 **1,431.2 tok/s**，写速翻 **2.36×** 到 **111.5 tok/s**（服务模式 145.2）；`UD-Q4_K_XL` 达 **174.8 tok/s**，可跑通 256K 与 8 并发 |
| **RTX 4090 (24 GB)** | `Compact-v3` | 读速翻 **2.24×**（5,265 tok/s），Decode@4K 达 **396.8 tok/s** |
| **Apple M5 Max (128 GB)** | `GSQ-RCO-Q4_K_S` | 改代码 **295.0 tok/s**（+34.3%）、结构化输出 **246.3 tok/s**（+46%），512K 上下文稳在 **262.6 tok/s** |
| **AMD R9700 (32 GB)** | 128K / 256K | 128K 16 并发暴涨 **12.3×** 到 **297.3 tok/s**，256K 达 **571.4 tok/s** |
| **Intel Arc Pro B70 / B580** | 28 GB Ultra / Win | Pro B70 读速涨 **3.8×** 且 28 GB Ultra 可 100% 塞进显存；Windows Arc B580 正式解锁 |

稳定性方面，RTX 5090 连续多小时跑完 **1,184 万 Token** 的 Agentic 写代码压测，0 MiB 显存泄漏，993K 近百万上下文大海捞针一次通过。

## 怎么上手 / 实操建议

- **桌面端用户**：直接在 App 内点击 **Update**，或前往 [GitHub Releases](https://github.com/Niko1221/Strata/releases/tag/v0.2.37) 下载对应 Win / Mac / Linux 安装包。
- **终端用户务必连敲两遍升级命令**：

```bash
# 第一遍将 Control 升级到 0.1.89
strata update
# 第二遍才会拉取 Qwen4-35B-A3B 新引擎 0.1.89
strata update
```

升级过程会自动刷新未改动过的默认配置、**无需重新下载模型权重**，且会完整保留用户自己写过的自定义参数。

## 局限与避坑

- **只更新了 Qwen4 引擎**：0.2.37 仅升级 Qwen4-35B-A3B 引擎，NemoChonk-Nano-95B-A7B（已在 0.2.36 更新）等其余 5 个模型引擎本次零改动；直接升到 0.2.37 可一次收齐两版更新。
- **看清 1,210 tok/s 的口径**：该数字是 RTX 5090 在长结构化输出开 DF2+LOOK 时的峰值，日常多轮聊天口径是 500.8 tok/s、写代码是 812.7 tok/s，不要跨场景硬比。
- **显存低于 23 GB 的 N 卡默认改 CPU 识图**：为了给 4060 / 3060 / 5070 / 5060 Ti 等 8–16 GB 显卡多腾出约 1.5 GiB 显存给热专家，新版默认把 Qwen4 视觉模块放 CPU 跑（0 显存占用）。如果你经常传大图觉得慢，手动加 `--vision-mode gpu` 即可切回显卡。

## 参考链接

- 原推文：[@xiangxiang103](https://x.com/xiangxiang103/status/2135191090428846154)
- 官方 Release 页面：[Niko1221/Strata v0.2.37](https://github.com/Niko1221/Strata/releases/tag/v0.2.37)
- GitHub 仓库：[Niko1221/Strata](https://github.com/Niko1221/Strata)
