---
title: "Mac Mirroring：基于 Tailscale + ScreenCaptureKit 的开源免费 Mac 远程控制方案"
description: "Mac Mirroring 用 Mac 菜单栏小程序抓屏并以 H.264 硬编码推流，经 Tailscale 内网和 TLS-PSK 加密直连 iPad、iPhone、Android 或另一台 Mac，无账号、无中转服务器、GPL-3.0 开源。"
date: 2026-12-27
tags:
  - x-bookmarks
  - macos
  - remote-desktop
  - tailscale
  - screencapturekit
  - swift
  - android
  - open-source
---

# Mac Mirroring：基于 Tailscale + ScreenCaptureKit 的开源免费 Mac 远程控制方案

> 来源：X 收藏 [@QingQ77 的推文](https://x.com/QingQ77/status/2136824270747848795)（结合 [MacMirroring/MacMirroringApp](https://github.com/MacMirroring/MacMirroringApp) 的 README、自签安装文档与源码整理，核对于 2026-12-27）。

## 这是什么

[Mac Mirroring](https://github.com/MacMirroring/MacMirroringApp) 是一个开源（GPL-3.0）的“把 Mac 屏幕装进其他设备”的工具，口号是 *Your Mac. Your Rules!*。它由两部分组成：

- **Host（被控端）**：Mac 上的一个菜单栏小程序，Swift 编写，用 **ScreenCaptureKit** 抓屏、用 VideoToolbox 硬件编码，并把远端发来的触摸、Apple Pencil、键盘事件注入回 Mac。
- **Client（控制端）**：iPad / iPhone 客户端（Swift）、Android 客户端（Kotlin），以及一个 Mac 版 Viewer（用一台 Mac 看另一台 Mac）。

系统要求：被控端 macOS 15+，客户端 iOS / iPadOS 17+ 或 Android 11+。配对方式是在设备上扫一次 Mac 显示的二维码；网络默认走用户自己的 **Tailscale** 内网。

截至核对时，Releases 页提供 v0.1.2 的 Mac Host（`.dmg`）、Mac Viewer 和 Android 安装包；iPhone / iPad 版暂未上架 App Store，需要自己用 Xcode 构建（官方说 App Store 与 Google Play 版“coming soon”）。

## 为什么值得深入了解

市面上的远程桌面方案大多有两个痛点：要注册账号、流量经过厂商中转服务器，而且常常按月订阅。Mac Mirroring 的取舍正好相反：

| 维度 | 常见商业远程桌面 | Mac Mirroring |
| --- | --- | --- |
| 账号 | 需要注册厂商账号 | 不需要（只用你自己的 Tailscale） |
| 中转 | 常经厂商服务器 | 设备之间直连，无项目方服务器 |
| 费用 | 常为订阅制 | 免费、开源 |
| 数据收集 | 视厂商而定 | README 声明不收集任何数据，仅每天检查更新（可关） |

对已经在用 Tailscale 组网的人来说，它几乎是“零新增信任方”的方案：画面、键盘、声音和文件只在你配对过的设备之间传输。另外，它对 **iPad + Apple Pencil**、**折叠屏手机半折形态**这些触控场景做了大量专门设计，不是简单地把 VNC 画面缩放到手机上。

## 核心原理与关键细节

### 1. 抓屏与编码：ScreenCaptureKit + VideoToolbox H.264

Host 端的 `Mac/ScreenStream.swift` 用 `SCStream` 抓取屏幕，`minimumFrameInterval` 设为 1/60 秒，即目标 60 fps。编码用 `VTCompressionSession`：

- 编码格式 **H.264 Main Profile**，开启 `RealTime`，**关闭帧重排（B 帧）** 以降低延迟；
- 基础码率按分辨率估算，限制在约 18–40 Mbps 区间；
- 有“Full Resolution”和“Adaptive（自适应）”两种模式。

自适应模式由 `Shared/AdaptiveBitrate.swift` 实现：根据发送耗时判断拥塞，**拥塞时快速降码率、需要持续稳定才逐步恢复**（迟滞策略），并可分档降低帧率和分辨率（100% / 75% / 50% / 37.5%），画面静止时再做“空闲细化”提升清晰度。这是低带宽下仍能保持跟手的关键。

### 2. 虚拟显示器：私有 CGVirtualDisplay

除了镜像现有屏幕，它还能**为本次会话创建一个独立的虚拟显示器**（比如给竖屏的 iPad 一块合适比例的屏幕）。源码 `Mac/VirtualDisplayBridge.h` 注释写明，这是对 CoreGraphics **未公开的 `CGVirtualDisplay` 系列类**的一层窄封装，并在运行时检查这些私有类和方法是否存在（`isSupported`）。

这意味着：功能很实用，但依赖 Apple 私有 API，未来 macOS 升级有可能失效，也是它短期内难以通过 Mac App Store 分发的原因之一。

### 3. 传输与加密：TCP + TLS 1.2 PSK

`Shared/Wire.swift` 里能看到传输层设计：

- 使用 Apple Network 框架的 `NWConnection`，**TCP 并开启 `noDelay`**（关闭 Nagle 算法）减少输入延迟；
- 加密为 **TLS 1.2 预共享密钥（PSK）** 模式，密码套件 `0x00A8`（即 `TLS_PSK_WITH_AES_128_GCM_SHA256`），PSK 来自扫码配对时带外传递的**随机配对密钥**，双方互相认证；
- 默认端口 49732；音频走另一条单独认证的 TCP 连接；
- 发送端限制“在途帧”数量，避免网络变慢时延迟越积越大。

配对密钥在 iOS 端存放在钥匙串（Keychain）里，并通过 keychain access group 与分享扩展共享。Host 启动后就监听端口，但**只有已配对设备认证通过后才会创建显示**。

### 4. 网络：Tailscale 优先，可选局域网

默认所有设备通过 Tailscale 互通，因此在外面用手机也能连回家里的 Mac，不需要公网 IP 或端口映射。在家时可以在 Mac 设置中打开 “Also connect on my local network”，能走 Wi-Fi 就走 Wi-Fi，否则回退到 Tailscale。官方提示未来会支持“你自己的 VPN”。

### 5. 交互细节

- 单指当笔记本触控板用：移动、滚动、拖标题栏移动窗口；也可切换为直接触摸模式；
- Apple Pencil 可点击、悬停、滚动；支持画中画（PiP）、Scribble 手写输入、浮动键盘、快捷键行和完整 Mac 键盘布局；
- 三指上滑调度中心、横滑切换 Spaces；支持罗技 MX 鼠标侧键；
- Drop Box：从 iPad/iPhone 分享文件到 Mac；Mac Viewer 支持双向拖拽文件；
- 连接时可把 Mac 本机显示器“熄屏”（Gamma Blanking），避免旁人看到屏幕内容。

## 怎么上手 / 实操

1. **Mac 端**：从 [Releases](https://github.com/MacMirroring/MacMirroringApp/releases/latest) 下载 Mac Host 的 `.dmg` 安装，首次运行按引导授予“屏幕录制”和“辅助功能”权限（抓屏与输入注入必需）。
2. **两端装 Tailscale 并登录同一个 tailnet**（[下载页](https://tailscale.com/download)）。
3. **客户端**：
   - Android：直接安装 Releases 里的 APK；
   - 另一台 Mac：安装 Mac Viewer；
   - iPhone / iPad：按仓库里的 [Agent-Assisted-Setup.md](https://github.com/MacMirroring/MacMirroringApp/blob/main/Agent-Assisted-Setup.md) 自签安装。需要 Xcode（项目用 Xcode 27 构建）、一根数据线和一个 Apple 账号；把 `com.macmirroring` 的 Bundle ID 前缀改成自己的，选 Personal Team 签名，在手机上开启开发者模式并信任描述文件。文档本身就是写给 AI 编程智能体执行的，可以直接把链接丢给智能体让它一步步带你做（Apple 账号密码等步骤必须自己操作）。
4. **配对**：用客户端扫描 Mac 上显示的二维码，之后点选这台 Mac 即可连接。
5. **从源码构建**：用 Xcode 打开 `MacMirroring.xcodeproj`，`MacMirroringHost` scheme 构建 Mac 端，`MacMirroring` 构建 iOS 客户端；Android 在 `Android/` 目录执行 `./gradlew assembleDebug`。

## 局限与避坑

- **iOS 版需自签**：免费 Apple 账号签出的 App **7 天后无法打开**，需重新构建；免费账号能同时安装的自签 App 数量也有限。
- **重启后的 FileVault 问题**：开启 FileVault 的 Mac 重启后在登录前是锁定的，Mac Mirroring 无法启动。README 建议事先在“系统设置 › 通用 › 共享”中打开“远程登录”和“屏幕共享”，重启后从同一局域网的另一台电脑 SSH 解锁（需要 Apple 芯片和 macOS 26+）；此时 Tailscale 可能还没启动，要用局域网地址。
- **依赖私有 API**：虚拟显示器基于未公开的 `CGVirtualDisplay`，系统升级可能导致该功能失效。
- **只支持 Mac 作为被控端**：不能控制 Windows / Linux；客户端也没有 Windows 版。
- **TCP 传输**：在高丢包网络（如弱信号移动网络）下，TCP 的队头阻塞可能比基于 UDP 的方案更容易出现卡顿，自适应码率能缓解但无法完全消除。
- **项目很新**：版本号仍是 0.1.x，功能和稳定性在快速变化，重要场景建议保留 macOS 自带“屏幕共享”作为后备。

## 参考链接

- 原推：[@QingQ77](https://x.com/QingQ77/status/2136824270747848795)
- GitHub 仓库：[MacMirroring/MacMirroringApp](https://github.com/MacMirroring/MacMirroringApp)
- iPhone / iPad 自签安装：[Agent-Assisted-Setup.md](https://github.com/MacMirroring/MacMirroringApp/blob/main/Agent-Assisted-Setup.md)
- Apple ScreenCaptureKit 文档：[developer.apple.com/documentation/screencapturekit](https://developer.apple.com/documentation/screencapturekit)
- Tailscale 下载：[tailscale.com/download](https://tailscale.com/download)
