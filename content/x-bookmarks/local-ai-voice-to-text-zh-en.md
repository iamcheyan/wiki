---
title: "零订阅费替代 Wispr Flow：voxtype + faster-whisper 本地极速中英混合语音输入方案"
description: "200 行 FastAPI 配合 RTX 3090 上的 large-v3-turbo，实现 0.3–0.8 秒往返延迟、自动防幻觉与 fcitx5 兼容的本地语音听写工作流。"
date: 2026-12-24
tags:
  - x-bookmarks
  - ai
  - speech-to-text
  - local-ai
  - productivity
---

# 零订阅费替代 Wispr Flow：voxtype + faster-whisper 本地极速中英混合语音输入方案

> 来源：X 收藏 [@zengjiajun_eth 的推文](https://x.com/zengjiajun_eth/status/2134867755807711588)（基于作者公开的完整配置与代码 [GitHub Gist](https://gist.github.com/zengjiajun0623/6ef383ac87d98ee7cb664822b40aee80) 整理）。

## 这是什么

这是一套完全免费、纯本地/局域网运行的**按键说话（Push-to-Talk）中英混合语音输入方案**，用来替代 Typeless、Wispr Flow 等按月订阅的云端 AI 语音输入法。整套方案由三块轻量化组件拼成：

1. **客户端（`voxtype`）**：桌面端守护进程，按快捷键录音，完成后通过局域网或 Tailscale 发送 WAV 音频，再把识别结果模拟按键输入到光标处；
2. **服务端（~200 行 FastAPI + `faster-whisper`）**：跑在家里带独显的主机上，暴露 OpenAI 兼容的 `/v1/audio/transcriptions` 接口，加载 `large-v3-turbo`（fp16）；
3. **后处理脚本（`voxtype-fix`）**：一小段 Perl 脚本，负责专有名词纠错（如把误识别的 `clock` 改回 `Claude`），并在输出前临时把 `fcitx5` 切到英文态防止拼音乱吃英文字母。

## 为什么值得深入了解

程序员和技术人日常说话大量夹杂中英文（“Actually 我觉得这个 pull request 的 latency 有点高”），很多开源本地模型要么把英文强行音译成中文，要么速度太慢（作者实测在 Intel 核显上用本地 `whisper.cpp` 转 6 秒音频就要 7–8 秒）。

这套方案把“轻客户端 + 局域网 GPU 盒”解耦开，并精准解决了中英混说、静音幻觉和 Linux 输入法打架三大工程细节。作者实测从桌面发到 RTX 3090 再返回文字的**端到端墙钟耗时**：

| 语音时长 | 端到端往返耗时 |
|---|---|
| 4.0 秒 | **0.29 秒** |
| 22 秒 | **0.48 秒** |
| 34 秒 | **0.79 秒** |

## 核心原理与关键细节

1. **模型选型权衡**：作者对比后指出，SenseVoice-small 虽然比 whisper-turbo 快 2–3 倍，但对英文词处理较差；**`large-v3-turbo` fp16 跑在 RTX 3090 上**是速度与中英混说准确率的甜点区。
2. **动态语种切换避免纯英文被翻译**：如果无脑强锁 `language=zh`，Whisper 会把整句纯英文翻译成中文。服务端先执行 `detect_language`，当检测到英文置信度 `>= 0.6` 时自动切到英文 Prompt 与 `en` 模式；否则走中英混说 Prompt（明确提示“英文保持英文原样，不要翻译成中文”并附带常用技术名词词表）。
3. **过滤 Whisper 经典静音幻觉**：开启 VAD（语音活动检测），并在代码里过滤掉 Whisper 在空白录音时复读 Prompt 或陷入重复词循环的常见幻觉。
4. **输入法冲突处理**：`voxtype` 通过模拟键盘敲字上屏，如果此时 Linux 桌面开着 `fcitx5` 拼音输入法，英文单词会被拼音候选框吃掉变成同音汉字。`voxtype-fix` 用 `fcitx5-remote` 检测当前状态，上屏前自动切到英文，打完再切回原输入法。

## 怎么上手 / 实操建议

### 1. 在 GPU 主机上启动转录服务

从作者 Gist 下载 `server.py`，安装依赖并启动：

```bash
pip install fastapi uvicorn faster-whisper python-multipart
uvicorn server:app --host 0.0.0.0 --port 8095
```

### 2. 配置客户端 `~/.config/voxtype/config.toml`

```toml
engine = "whisper"

[whisper]
mode = "remote"
remote_endpoint = "http://<你的GPU主机地址>:8095"
remote_model = "large-v3-turbo"
remote_timeout_secs = 15
language = "zh"
translate = false
initial_prompt = "以下是普通话的句子,中间夹杂English单词和句子,英文保持英文原样。"

[output]
mode = "type"
fallback_to_clipboard = true
type_delay_ms = 1

[output.post_process]
command = "<你的本地路径>/voxtype-fix"
```

### 3. 绑定快捷键与个人词表
- 在窗口管理器（如 Hyprland 或其他桌面）绑定 Push-to-Talk 快捷键；
- 在 `~/.config/voxtype/replacements.txt` 里按 `误识别词 => 正确词` 维护自己的专有名词替换表，同时把你高频提到的项目名、模型名塞进 `server.py` 的 Prompt 中，准确率会明显再上一截。

## 局限与避坑

- **需要一台常开的局域网/Tailscale GPU 机器**：如果全靠轻薄本核显本地跑，延迟会从不到 0.5 秒退化到数秒；好在任何兼容 OpenAI `/v1/audio/transcriptions` 的本地或内网服务都能无缝替换 `remote_endpoint`。
- **内网暴露安全**：示例 `server.py` 默认无鉴权，切勿直接把 `8095` 端口暴露在公网，应仅限局域网或通过 Tailscale 等加密组网访问。
- **桌面环境适配**：Gist 中的 `voxtype-fix` 针对 Linux + `fcitx5` 编写；如果你在 macOS 或 Windows 上复刻，客户端可换用支持自定义 OpenAI STT Endpoint 的本地听写工具，服务端 `server.py` 可原样复用。

## 参考链接

- 原推文：[@zengjiajun_eth](https://x.com/zengjiajun_eth/status/2134867755807711588)
- 完整代码与配置 Gist：[zengjiajun0623 / instant local dictation](https://gist.github.com/zengjiajun0623/6ef383ac87d98ee7cb664822b40aee80)
