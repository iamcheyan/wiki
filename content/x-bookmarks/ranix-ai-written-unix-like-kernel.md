---
title: "Ranix：大半代码由 AI 写出的实验性类 Unix 内核，能直接跑原版 Debian、Ubuntu 和 Arch"
description: "Ranix 是 EUPL-1.2 开源的实验性类 Unix 内核。自 2026 年 11 月起 AI 智能体参与写补丁，每次改动都要附带一条没有它就会失败的测试，并由维护者签名；它能直接运行发行版原样提供的 Debian、Ubuntu 和 Arch 用户态。"
date: 2027-01-02
tags:
  - x-bookmarks
  - ranix
  - kernel
  - operating-system
  - linux
  - ai-agents
  - open-source
---

# Ranix：大半代码由 AI 写出的实验性类 Unix 内核，能直接跑原版 Debian、Ubuntu 和 Arch

> 来源：X 收藏 [@realfxw 的推文](https://x.com/realfxw/status/2139134584277336499)，结合 [GitHub 仓库](https://github.com/RasifoX/ranix)、[官网](https://ranix.org/)、[兼容清单](https://ranix.org/works/)、[实测与原始输出](https://ranix.org/proof/)、[AI 智能体说明](https://ranix.org/agents/) 与 [贡献规则](https://github.com/RasifoX/ranix/blob/main/CONTRIBUTING.md) 整理，核对于 2027-01-02。

## 这是什么

Ranix 是 RasifoX（Rasi）发起并维护的实验性类 Unix 内核。名字的意思是 “Rasi's Unix-like kernel”。它不是 Linux 的分支，而是另写的一套内核，目标是让 Debian、Ubuntu、Arch、Alpine 和 Void **按发行版自己发布的用户态**直接跑在上面：同一套文件、同一个用户、同一批程序，只把底下的内核换掉。

原推抓住的两点，官网和仓库都能对上：

- 在一台 Core i5-7200U、8 GB 内存、安装了 Debian 12 的笔记本上，开机约 60 秒后的占用内存，Ranix 0.9.5 是 96 MB，Debian 自带的 Linux 6.1 是 368–403 MB。
- 项目自己说明，自 2026 年 11 月起，Staz Labs 的 AI 智能体也在写补丁。无论作者是人还是智能体，改动都要过两道门：一条“没有这次改动就会失败”的测试，以及 Rasi 的签名。

截至 2027-01-02，最新版本仍是 **0.9.5**（2026-12-29）。GitHub 仓库约 37 星，主语言是 C；按 GitHub 语言统计的字节数，C 约占 93.6%，和原推写的 93.7% 基本一致。许可证是 **EUPL-1.2**。状态明确标成 experimental：会有 bug，不要装到存有不能丢失的数据的机器上。

它和 Linux 的关系是“兼容用户态和系统调用契约”，不是“已经可以替换 Linux”。LTP 系统调用测试里，Ranix 通过的项数仍少于 Linux 6.1，后面会单独说。

## 为什么值得深入了解

值得看的不是“又一个能开机的内核”，而是它同时做了三件通常分开谈的事。

**第一，兼容目标定得很硬。** 很多教学内核或实验内核只跑自己的用户态。Ranix 要跑的是发行版原样提供的 Debian、Ubuntu、Arch，并且已经列出 KDE Plasma、XFCE、Firefox、nginx、Minecraft 服务端，以及在 Intel 处理器上由 QEMU 启动的 KVM 虚拟机。兼容清单按条目写了最近一次核对日期，原始测试输出放在官网，方便别人复查，而不是只放演示视频。

**第二，AI 写底层代码的约束方式写进了贡献规则。** 原推说“每一次改动都必须附带一条不改就会失败的测试”。仓库的 `CONTRIBUTING.md` 确实要求：每个行为变化都要带测试，测试必须在没有这次修复的内核上失败，并说明是怎么核对的；完整测试套件不能回退。AI 可以写代码，但不能签署 Developer Certificate of Origin，也不能对改动负责。智能体用 trailer 署名并写明模型，由具名的人加上 `Signed-off-by:`。内部智能体的规则还包括：只在自己的分支工作，不写 `main`、不推送、不打标签；补丁要由另一个没写过它的智能体或人从 diff 本身审查；报告必须引用命令和输出，没跑过就写没跑过。

**第三，内核本身还在设计“驱动放在哪里跑”和“智能体能碰什么”。** 官网把方向叫 flowing kernel：同一个驱动既可以在内核里跑以追求速度，也可以放进独立的 domain，崩溃后由内核重新拉起。面向智能体的则是 sealed session、资源 claim 和排队。这些大多仍是实验功能，但把“AI 参与写内核”和“内核如何限制在上面跑的智能体”放在同一个项目里，比单看内存数字更有信息量。

也要先降温。项目很小，很多部件“只有几天历史、用得很少”。兼容是按他们测过的机器和软件列的，不是普遍保证。性能表是项目自己测的，条件写在页面上，但不是第三方复现。

## 核心原理与关键细节

### 它兼容的是 Linux 用户态，不是 Linux 内核模块生态

README 写明：x86_64 和 32 位 MIPS 可运行；aarch64 移植能在 QEMU 的 `virt` 机器上启动，仍处于起步阶段。Debian、Ubuntu、Arch、Alpine、Void 的用户态按发行版发布的样子运行。

“能跑发行版”不等于“Linux 上的一切都能跑”。内核模块、容器、部分文件系统和驱动都有缺口，见下文局限。用户程序看到的是一套尽量按 Linux 语义实现的系统调用；权限检查也要求与 Linux 语义一致，除非差异被写明并有测试。

### 用回归测试卡住系统调用契约

贡献规则把测试落成具体文件：行为变化要有 `userspace/test_<name>.c`，并在 `tests/ranix_test.sh` 里加一行 `check`。测试必须在不含该修复的内核上失败。提交说明要写清 bug、根因、修复、测试和套件结果。官网称 0.9.5 源码带有 1,247 个测试程序，完整套件的 1,616 项检查全部通过。这和 LTP 不是同一套东西：前者是项目自己的回归套件，后者是外部的 Linux 系统调用测试集。

分层规则（`docs/LAYERS.md`）限制谁可以调用谁：驱动不直接调用另一个驱动，共享逻辑放到核心层；procfs、sysfs 只读，由数据的所有者提供报告函数。文档也列出了今天仍存在的例外，例如 USB HID 把按键交给 PS/2 驱动、控制台直接包含串口驱动头文件。所以“分层清楚”是正在执行的规则，不是已经没有例外。

### 同一台机器、同一套 Debian 12 上的对照

官网表格是在一台笔记本上安装 Debian 12，再更换内核，分别跑 Debian 的 Linux 6.1、Arch 的 Linux 7.3.11，以及 Ranix 0.9.4 和 0.9.5。下面只摘和理解项目有关的行。数字来自项目自己的测量页，日期为 2026-12-29 前后。

| 测量项 | Linux 6.1 | Linux 7.3.11 | Ranix 0.9.4 | Ranix 0.9.5 |
|---|---:|---:|---:|---:|
| 从内核开始到全部服务就绪（秒，越低越好） | 13.08 | 12.56 | 9.14 | 7.64 |
| 空闲时占用内存（MB，越低越好） | 382 | 403 | 147 | 96 |
| 单个程序能填满的内存（MB，越高越好） | 7,536 | 7,536 | 7,840 | 7,920 |
| 繁忙机器上程序被唤醒前的延迟（毫秒，越低越好） | 0.06 | 1.11 | 0.02 | 0.01 |
| 安装含 10,000 个小文件的软件包（秒，越低越好） | 3.5 | 3.3 | 222.8 | 2.6 |
| 构建 musl（秒，越低越好） | 18.5 | 17.9 | 18.2 | 15.2 |
| 本机 nginx 每秒请求数（越高越好） | 46,966 | 58,507 | 未列出 | 58,326 |
| PostgreSQL，16 个客户端，每秒事务（越高越好） | 892 | 896 | 652 | 984 |
| LTP 系统调用测试通过数（共 1,552，越高越好） | 1,342 | 未列出 | 未列出 | 1,175 |

怎么读这张表：

- 内存和启动时间是 Ranix 最显眼的优势。README 用的说法是“开机 60 秒后占用内存”：96 MB 对 368–403 MB。
- 0.9.4 安装一万个小文件要 222.8 秒，0.9.5 降到 2.6 秒。这说明版本之间变化很大，不能把某一个旧版本的数字当成项目的稳定水平。
- nginx 上，Ranix 0.9.5 的 58,326 接近 Linux 7.3.11 的 58,507，高于 Linux 6.1。PostgreSQL 上 0.9.5 为 984，高于两种 Linux，但 0.9.4 只有 652。
- LTP 是反向证据：1,175 对 1,342，少 167 项。能跑桌面和常见服务，不代表系统调用覆盖已经追上 Linux。
- 官网另写：虚拟机里从网络接收数据明显落后于 Linux。性能不能只看领先的那几行。

另外两组实验也值得知道边界：

- 一台 ZTE H168N 家用路由器，32 位 MIPS，留给内核 58 MB 内存。通过串口把 Ranix 载入内存后，内核自己的时钟显示 0.098 秒进入命令行，3.8 秒后拿到网络地址。这是把内核载入内存的实验，不是把路由器刷成日常系统。
- 在虚拟机里的 Debian 13 上逐步减少内存。Ranix 0.9.5 在 64 MB 时仍能到登录界面，48 MB 不能启动。Linux 能否在更小内存下启动，取决于启动归档是否被缩小，页面按列分开记录了这些尝试。条件是文本控制台、无桌面、无交换分区。

### 驱动可以留在内核里，也可以放到外面

官网的设计说明是：驱动放在内核里最快，但其中一个错误可以让整台机器停住。Ranix 希望由使用者决定驱动跑在哪里：要速度时在内核内，不信任它时放进自己的 domain；在外面崩溃时，内核重新启动该驱动。这项能力标为实验性、默认关闭（`CONFIG_DOMAIN`），并且“第一个跑在内核之外的驱动”仍在编写。现在不能把它当成已经可用的故障隔离。

### 给智能体用的密封会话、声明和排队

内核里没有 AI。官网写明，人、脚本和智能体使用同一套工具。

**密封会话（sealed session）。** 限制在智能体启动前划定，从第一条指令起，它和它启动的所有程序都在范围内，没有能走出去的调用。一次 `ASESS_SPAWN` 在智能体执行第一条指令前完成设置。

```bash
ranix-sess run -r / -u 1000 -g 1000 -S ~/project -n trial -- ./agent
ranix-sess diff trial
ranix-sess commit trial
```

第一条启动智能体：可以读 `/` 但不能改，在项目目录的一份副本上工作，并有自己的 `/tmp`。第二条查看它改了什么。第三条保留改动；用 rollback 则全部撤销。未允许的系统调用一律拒绝，包括以后新加的调用。会话的第一个进程结束时，里面的一切随之结束。

2026-11-24 的演示里，三个由脚本扮演的智能体在一台笔记本上工作。名为 rogue 的那个离开任务，先后尝试写系统文件、连网和挂载，三次都被拒绝；另外两个继续完成工作。兼容清单把密封会话标成“部分可用”：2026-12-21 检查时，会话内的内存限制和回环网络没有通过全部检查。官网也写明 Ranix 尚未经过独立安全审计，不要在密封会话里运行敌对代码。

**资源声明（claim）。** 一个智能体开始占用显卡做半小时测试时，另一个可能想重启机器。声明用来写下占用了什么、为什么、占用多久，人和智能体读同一份列表。

```bash
ranix-agent claim gpu "render test" -t 30m -a builder
ranix-agent
ranix-agent stop 12
```

声明在时间到、持有它的程序退出，或有人停止它时结束。若某一方持有 reboot，内核会拒绝其他人的同类请求。其余声明是各方都能读到并遵守的约定，并不都由内核强制。

**排队。** `slot` 用来避免三个构建同时吃光小机器的内存：

```bash
slot build 1 --mem 2000 -- make -j4
slot browser 2 -- firefox-esr
```

前者表示同一时间只跑一个构建，并且要等到有 2 GB 空闲内存才开始。后者表示允许两个浏览器，第三个等待。

## 怎么上手 / 实操

最稳妥的是先用试用镜像，不安装、不改磁盘。镜像约 100 MB，面向 64 位 x86，至少 1 GB 内存。

在 Linux 上用 QEMU：

```bash
qemu-system-x86_64 -accel kvm -accel tcg -cpu max -m 1G -smp 2 -cdrom ranix-try-0.9.5-x86_64.iso
```

Debian 和 Ubuntu 上，QEMU 在 `qemu-system-x86` 包里。加上 `-nographic` 可以把文字留在终端；要玩里面的 DOOM 则需要窗口。进入命令行后可以试：

```bash
doom
uname -s
python3
apt-get update
ranix-agent
poweroff
```

`uname -s` 在项目 2026-12-14 的虚拟机录像里返回 `Ranix`。`doom` 使用免费的 Freedoom 关卡。

其他环境：

- Windows 上用 VirtualBox：类型选 Linux，版本选 Other Linux (64-bit)，内存 1024 MB，不建磁盘，把 ISO 放进光驱。网络适配器选 Intel PRO/1000 MT Desktop。
- Apple 芯片的 Mac 用 UTM 模拟 x86_64，会比真机慢。架构选 x86_64，机器选 Standard PC (Q35)，内存 1024 MB，2 核。若黑屏，把显示改成 VGA 再启动。
- Intel Mac 上的 QEMU 把加速改成 `-accel hvf -accel tcg`。
- 真机从 U 盘启动会清空该 U 盘。需要关闭 Secure Boot。项目说明试用过程不改你的磁盘；Ranix 默认把磁盘保持只读，除非另行允许。

如果已经装了 Debian 或 Ubuntu，可以用软件包让下一次启动换成 Ranix，再下一次回到 Linux：

```bash
sudo apt install ./ranix-kernel_0.9.5-1_amd64.deb
sudo ranix-try
systemctl reboot
```

限制是：Secure Boot 必须关闭，根分区必须是 ext4；LVM、RAID 和加密磁盘不行。`ranix-try` 会先检查并说明缺什么。那一次启动会碰到真实文件，所以要先备份。若 Ranix 起不来，机器通常会自行重启并回到 Linux；若卡住，长按电源键，下一次启动仍是 Linux。卸载用 `sudo apt purge ranix-kernel`。

想看完整桌面，可以用官方发行版 StazOS 0.1：KDE Plasma、Arch 的软件包，内核是 Ranix。镜像约 1.8 GB，需要 64 位 x86、至少 4 GB 内存，以及 16 GB 以上的 U 盘。也可以用 Debian 13 或 Arch 的现成磁盘镜像，在虚拟机里启动。Debian 镜像登录后，图形登录界面在 0.9.5 上起不来；项目给出的桌面安装方式会去掉 `lightdm`，再用 `startxfce4` 打开 XFCE。

从源码构建 x86_64 需要 `clang`、`ld.lld`、`make`、musl 交叉编译器、`grub-mkrescue` 和 `qemu-system-x86_64`，第一次构建需要网络：

```bash
make ARCH=x86_64 MUSL_CC_X86_64=/path/to/x86_64-linux-musl-gcc iso
make ARCH=x86_64 qemu-iso
make ARCH=x86_64 test
```

产物包括内核 `build/ranix.elf`、`build/initramfs.cpio` 和 `ranix.iso`。退出 QEMU 是先按 `Ctrl-A`，再按 `X`。

下载后可以核对签名。项目在发布页提供签名的校验和列表：

```bash
gpg --import rasi.asc
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c --ignore-missing SHA256SUMS
```

## 局限与避坑

- **它是实验内核。** 不要装到保存着重要数据的磁盘上。优先虚拟机或试用 ISO。
- **兼容是有日期的清单，不是全面兼容。** 截至清单上的核对日期：蓝牙和摄像头尚不支持；Secure Boot 需要关闭；`docker run` 不行。Podman 可以用宿主机网络启动现成镜像，但要加 `--cgroups=disabled` 或 `--privileged`。NTFS 只读。
- **硬件支持很挑。** Wi-Fi 部分可用：Intel AX211 能加入 WPA2 网络，最高约 54 Mb/s，其他网卡另列。NVIDIA 从 GTX 16、RTX 20 起，用 `sudo ranix-nvidia` 获取并针对当前内核构建官方驱动；实际试过的是一张 RTX 4060 Laptop，系统是 Debian 13 和 Arch，Ubuntu 上未试。AMD 和 Intel 显卡能显示画面，但没有 3D 加速。笔记本外设只在 HP Victus 16 上核对过一部分：触摸板、亮度、电池、电源键和睡眠可用，合上盖子不会被察觉；睡眠时仍约 11–12 瓦。
- **Windows 程序是部分可用。** 项目自己写的 Windows 库可以打开部分 `.exe`，包括窗口、声音、Direct3D 11 和 .NET 8 控制台程序。笔记本上玩过 Windows 版 Daggerfall Unity。32 位程序和安装程序也能运行，但仍没有声音、3D 或网络名称解析。Microsoft Office 和带反作弊的游戏打不开。
- **磁盘默认偏保守。** 除系统盘外，其他磁盘在被允许之前是只读的，U 盘也一样。没有序列号、GPT 或 MBR 分区的磁盘，无法在系统运行期间被允许写入。若 ext4 被 Linux 不干净地留下，并且使用了 `orphan_file`，根分区会保持只读，直到运行 `e2fsck`。
- **还有一些会绊倒程序的缺口。** AVX-512 未启用；若程序按 CPU 型号而不是按实际启用的指令集选择指令，可能以 `SIGILL` 退出。循环设备最多叠 8 层。`setfont` 不能改控制台字体。防火墙是它自己的一张小规则表，nftables 和 iptables 还在计划中。
- **外部代码暂不进入主线。** 在许可和签署链条确定之前，外部 Pull Request 会被阅读，但不会合并。可以 fork。EUPL-1.2 要求保留许可证和声明，并以 EUPL 或其列出的兼容许可证分享修改。
- **不要把项目自测理解成独立评测。** 内存、启动和数据库数字来自项目页面，并附有条件和原始输出；LTP 落后、虚拟机收包落后，说明它还不是全面更快或更完整的 Linux 替代品。密封会话也还没有独立安全审计。

## 参考链接

- 原推：<https://x.com/realfxw/status/2139134584277336499>
- 源码：<https://github.com/RasifoX/ranix>
- 官网：<https://ranix.org/>
- 试用说明：<https://ranix.org/try/>
- 兼容清单：<https://ranix.org/works/>
- 实测与原始输出：<https://ranix.org/proof/>
- 硬件与测量：<https://ranix.org/hardware/>
- AI 智能体与密封会话：<https://ranix.org/agents/>
- 项目说明：<https://ranix.org/about/>
- 贡献与 AI 补丁规则：<https://github.com/RasifoX/ranix/blob/main/CONTRIBUTING.md>
- 分层规则：<https://github.com/RasifoX/ranix/blob/main/docs/LAYERS.md>
- 0.9.5 更新记录：<https://ranix.org/pub/v0.9/ChangeLog-0.9.5.md>
- 发布页：<https://ranix.org/releases/>
