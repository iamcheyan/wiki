---
title: "TailRemote：约 0.5 MB 的原生远程桌面被控端，用自研 C11 WebRTC 经 Tailscale 或局域网直连浏览器"
description: "TailRemote 是 AGPL-3.0 开源的原生远程桌面被控端，安装包约 0.5 MB，用自研纯 C11 的 TailRTC 和画质引擎 TailVision，把最高 120fps 的硬件 HEVC 画面经 Tailscale 或局域网送到任意浏览器。"
date: 2027-01-01
tags:
  - x-bookmarks
  - remote-desktop
  - tailscale
  - webrtc
  - open-source
  - networking
---

# TailRemote：约 0.5 MB 的原生远程桌面被控端，用自研 C11 WebRTC 经 Tailscale 或局域网直连浏览器

> 来源：X 收藏 [@geekbb 的推文](https://x.com/geekbb/status/2132140236377579818)，结合 [GitHub 仓库](https://github.com/LewisOrton/tailremote)、[官方文档](https://tailremote.com/docs)、[TailRTC 说明](https://github.com/LewisOrton/tailremote/blob/main/tailrtc/README.md)、[更新日志](https://github.com/LewisOrton/tailremote/blob/main/CHANGELOG.md) 与作者文章 [Why I designed TailVision for human eyes instead of PSNR](https://lewiso.com/writing/tailvision-for-human-eyes) 整理，核对于 2027-01-01。

## 这是什么

TailRemote 是 Lewis Orton 做的开源远程桌面被控端。推文里的说法是：基于 Tailscale 的 0.5 MB 原生远程桌面，延迟很低，支持 macOS、Windows 和 Omarchy。

它的设计前提很直接。现代浏览器已经能用硬件解码 WebRTC 里的 HEVC，设备之间也常常已经有一条加密的 WireGuard 隧道。远程桌面却仍然经常要求安装上百 MB 的客户端、注册厂商账号，或者经过第三方中转。TailRemote 只在被控电脑上装一个很小的原生程序，控制端用任意浏览器打开链接或扫码即可，不需要再装 TailRemote 自己的查看器。

截至 2027-01-01，GitHub 最新发布是 **v2.6.1**（2026-12-31），仓库约 2.1 万星，许可证是 **AGPL-3.0**。项目公开源码，但不接受外部 Pull Request；外部 PR 会自动关闭。反馈方式是提 Issue。

和本栏目已经写过的两篇远程桌面不是同一个项目：

- [Mac Mirroring](https://wiki.iamcheyan.com/x-bookmarks/mac-mirroring-tailscale-remote-desktop) 基于 Tailscale 和 ScreenCaptureKit，面向 Mac 远程控制。
- [AnyRemote](https://wiki.iamcheyan.com/x-bookmarks/anyremote-mygo-native-remote-desktop) 用 MyGo 做原生跨端界面，强调把电脑桌面适配成手机比例。

TailRemote 的特点是被控端极小、查看端就是浏览器，以及自己实现了一套只负责“把桌面发出去”的 WebRTC 协议栈。

## 为什么值得深入了解

**体积是真的小，但“0.5 MB”要按发布包理解。** 2027-01-01 查看 GitHub latest release 的资源大小：

| 安装包 | 字节 | 约合 |
|---|---:|---:|
| macOS `TailRemote-arm64.dmg` | 587,606 | 0.59 MB |
| Windows `TailRemote-windows-x64-setup.exe` | 588,144 | 0.59 MB |
| Linux `tailremote-amd64.deb` | 375,072 | 0.38 MB |
| Linux Arch `tailremote-x86_64.pkg.tar.zst` | 409,608 | 0.41 MB |

这里按 1 MB = 1,000,000 字节换算。宣传语里的 0.5 MB 是量级描述，不是每个平台都精确等于 0.5 MB。它能做到这个体积，是因为没有 Electron、Qt、WebView、FFmpeg，也没有把完整的 Google `libwebrtc` 塞进去。

**它把远程桌面拆成了几块可以单独理解的引擎。** 官方把核心分成采集与系统界面、画质控制 `TailVision`、传输 `TailRTC`、控制面 `TailHTTP`，以及 Windows / Linux 上的音频编码 `TailOpus`。这比“又一个远程桌面客户端”更适合拿来学习：为什么浏览器能当查看器，为什么弱网时文字会糊，为什么 Tailscale 会话有时会掉到中继。

**它同时考虑了无显示器、锁屏和自动化。** 三个平台都能创建虚拟显示器，并支持把远程分辨率匹配到当前查看窗口。可选的远程解锁用于锁屏、Windows UAC 这类需要更高权限的界面。三个平台还带纯文本输出的 `tailremote` CLI，以及给编程助手看的 `SKILL.md`。

**收藏量说明它击中了真实需求。** 原推当时约 3,000 赞、4,600 收藏。作者在 2026-12-31 的文章里也写到，项目上线三周多 GitHub 星标超过 2 万。热度不等于独立复现，但足以说明很多人在找“被控端很小、查看端不用装软件、走自己已有组网”的方案。

## 核心原理与关键细节

### 被控端按操作系统直接调用原生接口

| 平台 | 实现要点 |
|---|---|
| macOS | Swift、AppKit、ScreenCaptureKit 采集、VideoToolbox 编码、AudioToolbox 音频、`CGVirtualDisplay` 虚拟屏、`Network.framework` |
| Windows | C++、Win32 / Direct2D、DXGI 桌面复制（Windows 10 可回退到 Windows Graphics Capture）、WMF / NVENC / AMF / QSV 编码、WASAPI 回环音频 |
| Linux | C11、Wayland Hub 与 StatusNotifier 托盘、Wayland / PipeWire / xdg-desktop-portal 采集和输入、VA-API / NVENC 编码 |

Linux **只支持 Wayland**，不支持 X11 会话。官方支持矩阵里，完整测试的环境是 Hyprland、Sway、GNOME Wayland 和 KDE Plasma 6 Wayland。其他实现了相应 portal 或 wlroots 协议的合成器属于尽力支持。

macOS 版本要求在文档之间不完全一致：官方文档写的是 **macOS 14.0+（Apple Silicon）**，中文 README 写的是 **macOS 13.0+（Apple Silicon）**。按当前文档页，应按 14.0 及以上、且为 Apple Silicon 来准备。Windows 要求 Windows 10 / 11 x64。

没有独立 GPU 的 Windows 虚拟机，会回退到软件采集和软件 H.264 编码。老旧或无 GPU 主机也有软件 H.264 兜底。

### TailRTC：只做发送端的纯 C11 WebRTC

浏览器查看器之所以能直接连上，是因为被控端说的是标准 WebRTC：SDP BUNDLE、ICE / STUN、DTLS 1.2、SRTP、RTP / RTCP，以及 SCTP DataChannel。TailRTC 没有去封装完整的 `libwebrtc`，而是用 C11 实现远程桌面主机真正需要的那一部分。

它实现了：

- 向标准浏览器发送硬件 H.264 / HEVC；
- NACK、RTX、PLI / FIR，以及基于 TWCC 的 GCC 拥塞控制和发送节奏控制；
- Opus 音频发送；
- 可靠有序的 DataChannel，用来传输入事件和剪贴板；
- 在 Tailscale 模式下，由引擎限制对端地址落在 Tailscale 使用的地址范围内。

它明确不做的事情包括：接收并解码远端视频、VP8 / VP9 / AV1 软件编解码、回声消除、多方会议，以及 TURN 中继。远程桌面主机不需要把对方的摄像头画面解出来，所以这些能力被拿掉，体积才能压下去。TailRTC 说明里写，精简后的 Mbed TLS 加大约 176 KB 的 `CTailRTC`，对应签名后的 macOS 安装包大约 500 KB 这一量级。

媒体走 UDP 点对点。Tailscale 模式建立在 WireGuard 之上；如果两台设备其实在同一局域网，并且开启了直连网络，2.6 起会优先把媒体切到局域网 UDP。直连模式则用于局域网、Headscale、NetBird、ZeroTier 或自建 WireGuard。

如果 Tailscale 打洞失败，流量可能改走 Tailscale 的 DERP 中继。这不是 TailRTC 自己提供的 TURN，但会明显增加延迟。官方排障文档把“卡顿”优先归因到是否掉进了 DERP，而不是先怀疑编码器。

### TailVision：放在硬件编码器上面的画质控制

v2.6.0（2026-12-31）加入了 TailVision。作者解释的问题很具体：远程桌面大量使用 4:2:0 色度抽样，macOS 选中文字时的蓝色高亮很容易在细笔画周围渗色；点掉选区后，如果后续更新不够，白底上还会留下淡淡的痕迹。硬件编码器擅长摄像头和影片，却不擅长“屏幕长时间静止，然后突然出现一小块必须立刻清楚的变化”。

TailVision 不替换 GPU 编码，而是在帧进入编码器之前，根据画面发生了什么、当前带宽预算和编码器状态，调整这一帧的目标。它会区分滚动、静止后的局部修改和重绘，并用实际编码体积与误差继续校正下一帧。

平台实现并不相同。Apple Silicon 的统一内存让逐帧回读反馈比较便宜，所以 macOS 可以做更细的闭环。Windows 和 Linux 从 GPU 回读帧的代价太高，这两端更多依赖前向预测和各平台自己的编码器参数。作者还记录了一次对照：同一台 Intel UHD 770，同一套调参思路，在 Windows 上相对该系统基线减少了约 27% 的数据量，在 Linux 上却增加了约 35%。所以不能把某一个系统上的编码器经验直接搬到另一个系统。

作者比较过“画质优先”和“快速路径”。画质优先版本在编辑器文字上的 PSNR 更高，总数据量大约少一半，但平均显示延迟多了 5.40 ms，并且在 30.8% 的运动过程中落后一整帧。最终发布的是快速路径：作者给出的 macOS 配对测试里，平均额外显示延迟约 +0.73 ms，数据量比原来少 19.2%。这些数字来自作者自己的测试，不是第三方复测。TailVision 默认开启。只有调试时才建议在启动前设置 `TAILREMOTE_TAILVISION=0`；`tailremote status` 会显示它是开还是关。

v2.6.1 随后修了 Apple M1 上 TailVision 启动失败的问题，并在 VideoToolbox 质量探测卡住时自动回退到标准 HEVC。它还修复了 macOS HEVC 在滚动停止或关键帧刷新后，静态文字发糊的问题，并把 macOS 默认码率上限从 25 Mbps 提到 50 Mbps，与 Windows、Linux 对齐。

### 两条接入路径和端口

**Tailscale 模式**是默认的省事路径。被控端和查看设备登录同一个 Tailscale 账号后，需要在 Tailscale 管理后台的 DNS 设置里打开 MagicDNS 和 HTTPS 证书。Tailscale Serve 在 TCP `7443` 上提供受信任的 HTTPS 页面，音视频和输入则走 tailnet 内的 UDP。查看设备必须能访问这个 tailnet。

**直连模式**用于没有 Tailscale，或使用 Headscale、NetBird、ZeroTier、自建 WireGuard 的情况。没有安装或未登录 Tailscale 时，会自动进入直连模式，也可以手动打开。它在端口 `7444` 上同时提供固定证书的 TLS 和明文 HTTP，按首字节区分。访问控制包括被控端上的批准提示（允许一次、始终信任、拒绝）和 6 位访问码，会话使用随机 Cookie，已信任设备可以撤销。

防火墙如果很严，需要同时允许查看端到被控端的页面端口，以及 WebRTC 媒体使用的临时 UDP。否则 ICE 可能停在 `checking`。

### 色彩、输入和虚拟显示器

对比表里，TailRemote 支持最高 120fps 的硬件 HEVC，但不支持 4:4:4 色度，也不支持手柄。HDR10 在较新版本中覆盖三个平台：当被控显示器和查看浏览器都支持 HEVC Main10 时自动协商。色度仍然是 4:2:0，所以精细彩色文字仍可能受抽样影响，这也是 TailVision 要处理的问题之一。

输入方面，官方提到完整的中日韩输入法、跨系统修饰键，以及可选的 Ctrl / Cmd 对调。手机和平板上有触控手势：长按后松手是右键，长按后移动是拖拽。文件可以拖拽传输，剪贴板可以双向同步。

虚拟显示器方面：

- macOS 原生创建 HiDPI 虚拟屏，不需要第三方驱动；
- Windows 通过引导安装开源的 Virtual Display Driver；
- Linux Wayland 可创建无头虚拟输出。GNOME 需要一次本地批准；KDE 虚拟显示器要求 Plasma 6.5+，实时匹配屏幕尺寸要求 Plasma 6.8+。

“Match my screen”会把远程显示调整到浏览器的逻辑尺寸，可选 1× 或 2×。最后一个查看端关闭后，临时改过的显示模式会恢复。

## 怎么上手/实操

1. 在被控电脑和查看设备上安装 Tailscale，登录同一账号。若只在局域网或其他 WireGuard 类网络里使用，可以改走直连模式。
2. 使用 Tailscale 模式时，在 [Tailscale 管理后台的 DNS 页面](https://login.tailscale.com/admin/dns) 启用 MagicDNS 和 HTTPS 证书。
3. 按平台安装被控端：
   - macOS：下载公证过的 arm64 `.dmg`，把 `TailRemote.app` 放到 `/Applications`，并授予屏幕录制和辅助功能权限。
   - Windows：运行 x64 安装程序，或使用便携 zip。程序需要在已登录的桌面会话中运行。
   - Linux：安装对应的 `.deb` 或 Arch 包，然后执行 `systemctl --user enable --now tailremote-host.service`。
4. 在浏览器打开 `https://<主机名>.ts.net:7443`，或扫描 TailRemote 窗口里的二维码。直连模式则打开 `7444` 上的地址，并在被控端批准，或输入访问码。
5. 需要确认状态时，使用 CLI。输出是纯文本的键值，方便人和脚本阅读：

```sh
tailremote start          # 启动被控端并给出访问链接；Linux 上对应 tailremote up
tailremote status         # 版本、显示器、权限、会话、对端路径和延迟
tailremote url
tailremote direct on
tailremote display add --width 1920 --height 1080 --hidpi
tailremote display remove
tailremote wake <peer>
tailremote stop           # Linux 上也可以停掉用户服务
```

官方也提供一段给编程助手的安装说明：让助手阅读 [SKILL.md](https://tailremote.com/SKILL.md) 并在当前机器上安装。涉及防火墙、代理或路由器时，这份说明要求先询问，并且只改个人或家庭网络。

如果画面卡顿，先看是不是走了 DERP 中继。网页顶部控制条的形状可以区分直连和中继，颜色反映延迟和丢包。也可以运行 `tailremote status`、`tailscale status` 和 `tailscale netcheck`。官方给出的改善顺序是：先排除本机代理或 TUN 把 Tailscale 的 UDP 拐走，再考虑打开 IPv6，最后才是路由器上的 UPnP / NAT-PMP。不要为了远程桌面去改公司或受管网络的策略。

## 局限与避坑

- **它不提供“不经过任何组网、临时发给别人协助”的通道。** 对比表写明，临时远程协助且不需要 VPN 这一点，TailRemote 不支持。查看端要么在同一个 tailnet，要么能直接访问局域网或你自己的 VPN。
- **Linux 没有 X11 被控端。** 官方写明仅支持 Wayland。社区有第三方 X11 分支，但不是 TailRemote 维护或认可的版本。
- **macOS 只提供 Apple Silicon 包。** 不要假设 Intel Mac 可以直接安装当前发布包。系统版本以官方文档的 macOS 14.0+ 为准，中文 README 的 13.0+ 与之不一致。
- **“零中继”取决于网络能否打出直连。** TailRTC 自己不做 TURN，但 Tailscale 在打洞失败时仍可能走 DERP。此时延迟会上升。
- **4:2:0 仍然存在。** 120fps 和 TailVision 改善的是流畅度和常见的文字发糊，不等于专业远程桌面里的 4:4:4 无损色度。
- **远程解锁会安装额外的系统组件。** macOS 使用辅助服务，Windows 使用系统服务，以便进入锁屏或 UAC。只在自己管理的机器上按需打开。
- **自测基准要当作作者数据。** 官网和 TailRTC 文档中的帧率、延迟、与 libwebrtc 或其他远程桌面的对比，都是项目方测量。可以用来理解优化目标，不宜直接当成独立评测结论。
- **许可证是 AGPL-3.0。** 自己使用没有问题；如果修改后通过网络向他人提供服务，需要按 AGPL 履行相应的源码义务。
- **直连模式的访问码和链接不要发到公开场合。** 直连地址可能带访问令牌。公开记录里只保留占位符。

## 参考链接

- 原推：<https://x.com/geekbb/status/2132140236377579818>
- 源码：<https://github.com/LewisOrton/tailremote>
- 官网：<https://tailremote.com>
- 文档：<https://tailremote.com/docs>
- 中文 README：<https://github.com/LewisOrton/tailremote/blob/main/docs/i18n/README.zh-CN.md>
- TailRTC：<https://github.com/LewisOrton/tailremote/blob/main/tailrtc/README.md>
- Linux 支持矩阵：<https://github.com/LewisOrton/tailremote/blob/main/linux/README.md>
- 更新日志：<https://github.com/LewisOrton/tailremote/blob/main/CHANGELOG.md>
- TailVision 设计说明：<https://lewiso.com/writing/tailvision-for-human-eyes>
- Agent 安装说明：<https://tailremote.com/SKILL.md>
