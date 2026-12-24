---
title: "Hoshi Reader Desktop：开源原生跨平台日文竖排 EPUB 阅读与查词桌面端"
description: "基于 Rust + Tauri 的开源日文电子书桌面阅读器，支持竖排（縦書き）、Yomitan 词典弹窗查词、Anki 制卡与多端同步。"
date: 2026-12-24
tags:
  - x-bookmarks
  - japanese
  - rust
  - tauri
  - opensource
---

# Hoshi Reader Desktop：开源原生跨平台日文竖排 EPUB 阅读与查词桌面端

> 来源：X 收藏 [@iwinux 的推文](https://x.com/iwinux/status/2134470605953253619)（结合官方仓库 `Manhhao/Hoshi-Reader-Desktop` 文档整理）。

## 这是什么

[Hoshi Reader Desktop](https://github.com/Manhhao/Hoshi-Reader-Desktop) 是一款专为日语阅读与沉浸式学习（Immersion）打造的**开源原生桌面 EPUB 阅读器**，支持 **macOS（Apple Silicon）** 和 **Windows**，并能与 iOS / Android 移动端同步书架、阅读进度、书签、高亮与有声书。

过去日语学习社区在电脑上做“竖排阅读 + 即点查词 + 一键挖词进 Anki”，大多只能靠浏览器 PWA（如 ッツ Ebook Reader）配合浏览器插件勉强凑合；Hoshi Reader Desktop 把这套流程做成了一个开箱即用的跨平台原生应用。

## 为什么值得深入了解

对于正在通过读日文原版小说或轻小说学日语的开发者来说，工具链越顺手、摩擦力越低，越容易坚持每天读下去。同时从技术栈看，它也是一个很典型的 **Rust + Tauri + 自研词典引擎**桌面应用案例（原推还提到同社区的日漫自动 OCR 阅读器 Mokuro 也正在进行 Rust 重写 / RiiR，整个日语学习开源生态正从浏览器脚本全面迈向高性能原生应用）。

## 核心原理与关键细节

1. **原生排版与日语特化阅读**：同时支持**竖排（縦書き）**与横排（横書き），针对日文 EPUB 做了专门适配。
2. **内置高性能弹窗词典（支持 Yomitan 生态）**：底层借助作者开源的 Rust 词典库 `hoshidicts-rs`，直接兼容 **Yomitan 格式的释义词典、词频词典、声调（Pitch Accent）词典和汉字词典**，无需再依赖浏览器扩展。
3. **音频与有声书整合**：支持本地与远程音频源，并支持 **Sasayaki（有声书）** 与阅读数据统计。
4. **AnkiConnect 一键挖词（Mining）**：内置 AnkiConnect 对接，主要兼容日语学习圈流行的 [Lapis](https://github.com/donkuri/lapis) 卡片模板 Handlebars 字段，读到生词可连带例句与词典释义一键入库复习。
5. **跨平台云同步**：支持将书籍、书架、书签、高亮和 Sasayaki 与 iOS / Android 端同步（可通过 Google Drive 同步）。

## 怎么上手 / 实操建议

### 1. 直接安装预编译桌面端
- **macOS（15+，Apple Silicon）**：前往 [GitHub Releases](https://github.com/Manhhao/Hoshi-Reader-Desktop/releases) 下载 `.dmg` 安装；
- **Windows**：下载 `-setup.exe` 安装包。

### 2. 配置学习闭环
1. 导入常用的 Yomitan 格式日日/日中词典、词频表和 Pitch Accent 词典；
2. 导入合法获取的日文 EPUB 电子书，按习惯开启竖排（縦書き）；
3. 如果平时用 Anki 复习，在本地打开 Anki 并安装 AnkiConnect 插件，搭配 Lapis 模板即可实现“边读边点查 -> 一键制卡”。

### 3. 本地源码开发与构建（可选）

前置环境：Rust 1.88+、Node.js 22.12+、pnpm、CMake 3.24+ 及 C++23 编译器。

```bash
pnpm install
pnpm tauri dev

# 无签名打包发布版本
pnpm tauri build --no-sign --config '{"bundle":{"createUpdaterArtifacts":false}}'
```

## 局限与避坑

- **macOS 系统与芯片限制**：预编译包目前面向 **macOS 15+ 且仅 Apple Silicon**，老款 Intel Mac 或旧系统无法直接用官方 `.dmg`；Linux 桌面预编译包目前也尚未在 README 中列为官方下载项。
- **自行编译时启用 Google Drive 同步需自备 OAuth 凭据**：官方构建已内置配置，但如果你从源码自己打包并希望使用 Google Drive 同步，构建前需自行在 Google Cloud 创建项目并注入 `HOSHI_GOOGLE_CLIENT_ID` 与 `HOSHI_GOOGLE_CLIENT_SECRET` 环境变量。
- **词典需自行准备**：软件本身不捆绑受版权保护的日文词典文件，需自行导入开源或合规的 Yomitan 格式词典包。

## 参考链接

- 原推文：[@iwinux](https://x.com/iwinux/status/2134470605953253619)
- GitHub 仓库：[Manhhao/Hoshi-Reader-Desktop](https://github.com/Manhhao/Hoshi-Reader-Desktop)
- 底层词典引擎：[Manhhao/hoshidicts-rs](https://github.com/Manhhao/hoshidicts-rs)
- 推荐 Anki 模板：[donkuri/lapis](https://github.com/donkuri/lapis)
