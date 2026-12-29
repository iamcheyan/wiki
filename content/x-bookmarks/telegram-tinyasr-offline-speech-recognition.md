---
title: "Telegram TinyASR：单语言包约 30–38 MiB 的 Rust 离线端侧语音识别"
description: "TinyASR 是 Telegram Android 集成的开源离线语音识别库，用 Rust 运行按语言分包的 INT4 量化模型，在手机、电脑和浏览器中提供实时转写与录音精校。"
date: 2026-12-29
tags:
  - x-bookmarks
  - ai
  - asr
  - speech-recognition
  - on-device-ai
  - rust
  - telegram
  - webassembly
---

# Telegram TinyASR：单语言包约 30–38 MiB 的 Rust 离线端侧语音识别

> 来源：X 收藏 [@0xLogicrw 的推文](https://x.com/0xLogicrw/status/2137478195167609279)，结合作者回复、[dkaraush/tinyasr](https://github.com/dkaraush/tinyasr) 源码与 [TelegramMessenger/TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) 模型文档整理，核对于 2026-12-29。

## 这是什么

TinyASR 是一套轻量级的端侧自动语音识别（ASR）引擎和配套模型。它已经作为子模块集成到 Telegram 官方 Android 客户端中，用于离线听写和本地语音消息转写。引擎用 Rust 编写，Cargo 依赖为空，提供 Rust、C 和 WebAssembly 三种接入方式，可以在手机、桌面电脑和浏览器里完全离线运行。下载好模型后，识别过程不需要上传音频，也不需要调用云端 API。

它没有把所有语言放进一个统一的大模型，而是把 75 种语言及文字变体拆成 38 个语言包。每个包约 6000 万参数，gzip 压缩后的下载体积约为 30–38 MiB，加载后约占 40–46 MB 内存。应用只需要下载用户实际使用的语言包。例如：

| 语言包 | 覆盖语言 |
|---|---|
| `zh.tzf.gz` | 中文 |
| `ja.tzf.gz` | 日语 |
| `yue.tzf.gz` | 粤语 |
| `en-ru-uk.tzf.gz` | 英语、俄语、乌克兰语 |
| `fr-de.tzf.gz` | 法语、德语 |

识别模型之外还有三个辅助模型：语言检测模型 `tinylid`（约 4 MiB，支持 78 种语言）、可选的分段模型 `tinypar`（约 700 KB），以及用于判断哪些片段是人声的 Silero VAD。

截至 2026-12-29，仓库的 Cargo 版本为 `0.1.0`，库及其模型格式的接口版本为 10。代码和模型采用 **GPL-3.0-or-later**，并附带应用商店分发的额外许可。

## 为什么值得深入了解

**它展示了一种面向移动端的取舍。** 通用语音大模型覆盖面广，但下载体积和内存占用较大。TinyASR 把容量用在一个或少数几个语言上，让每个语言包的下载量不到 Whisper Small（约 488 MB）的十分之一。对于聊天应用、输入法、字幕工具和注重隐私的本地助手，这种按需分发的方式很实用。

**它是一套可以直接嵌入产品的完整流水线。** 除了把声音转成文字，它还处理了语音活动检测、说话结束判断、标点、大小写、词级时间戳、长文本分段和专有名词偏置。开发者不需要另外拼装多个推理框架。

**训练到部署的链路基本公开。** Hugging Face 同时提供量化后的运行模型、float32 检查点，以及基于 icefall 的训练、微调、量化感知训练和导出示例。想针对特定口音或领域术语调整模型的人，可以沿着官方流程做下去。

## 核心原理与关键细节

### 按语言分包与 4 位量化

现有语言包分为两代架构：较早的语言包使用 Zipformer，较新的使用 Zapformer v10。较新的训练配方主要采用 TDT + LSTM 解码，引擎同时保留了 RNN-T 解码路径；Zapformer 与 Zipformer2 共用 TZF 权重格式、前端特征提取、SIMD 计算内核以及 TDT + LSTM 解码器。转导器按音频帧逐步输出文字单元，很适合流式输入。

压缩主要来自量化感知训练（QAT）。官方训练流程是：

1. 用 float32 训练或微调模型。
2. 对学习率衰减末期的最近 3–5 个检查点做权重平均。
3. 进行一段较短的 QAT。大部分权重以每 64 个为一组做 INT4 量化，解码器、joiner 和 embedding 使用 8 位。
4. 导出为 `.tzf` 文件，再进行 gzip 压缩。

运行时权重仍然以量化形式保存在内存中，因此内存占用也能维持在较低水平。从磁盘加载时，引擎逐个张量读取模型，避免原始文件和打包后的模型同时占用内存。加载时还会检查文件，损坏或不兼容的模型会返回错误。

### 从音频到文字

识别输入必须是 **16 kHz、单声道、取值范围为 [-1, 1] 的浮点 PCM**。引擎先提取 80 维对数梅尔滤波器组特征（窗口 25 ms，步长 10 ms），再交给编码器和解码器。Silero VAD 同时判断语音和静音。

输出带有标点和时间信息。中文按单个汉字给出时间戳，每个输出单元还带有 `join` 标记，表示它前面是否需要省略空格。启用 `tinypar` 后，较长的文本（官方说明为超过 300 个字符）会自动分行和分段。

### 实时流式识别与二次精校

同一套权重支持两种运行模式：

- **实时会话（`Session`）**：流式分支持续处理音频并立即输出文字。尚未结束的句子会在短暂停顿时、或积累约 0.32 秒新音频后，用完整上下文重新解码；设备较慢时会降低重新解码的频率。带有结束检测头的模型会判断说话者是否已经说完，然后把这句话确定为最终结果。没有该检测头的模型在 1.6 秒静音后结束句子。
- **录音转写（`Transcription`）**：只运行完整上下文的精校分支。引擎按说话停顿切分片段，单个片段最长 20 秒；在 20 秒处强制切开时，会保留到最后一个句末标点或最长停顿，其余部分与下一片段一起重新解码。音频缓冲区是滑动窗口，即使处理数小时的录音，这部分内存也只有约 2–3 MiB。

完整上下文解码默认使用宽度为 4 的束搜索，设为 1 则使用最快的贪心解码；实时流式文字始终使用贪心解码。中低端设备可以开启 `low_cpu`，减少实时会话的重复计算。

实时会话通过四类事件返回结果：

| 事件 | 含义 |
|---|---|
| `Partial` | 尚未确定的文字，应替换界面上之前显示的临时文字 |
| `Commit` | 已确定的文字，追加到结果中 |
| `Replace` | 启用分段模型后，结束会话时用分段后的内容替换整个会话的结果 |
| `Eou` | 停顿处的诊断事件，给出说话者已经结束当前语句的概率 |

### 语言检测与上下文偏置

每次识别只能指定一种语言。即使某个语言包只支持一种语言，也必须显式传入语言代码；传入空值或 `en,ru` 这样的列表会报错。语言未知时，先用 `tinylid` 判断一次。`tinylid` 使用约 4 MiB 的 4 位 Whisper-tiny 编码器，接上 VAD 后只分析人声，并只看音频的前 30 秒。

应用还可以提供聊天标题、简介、媒体说明或一组短语，让束搜索更倾向于识别其中的人名和专有名词。引擎会利用模型自身的词表过滤掉常见词，把其余候选短语编译成 Aho-Corasick 自动机，在解码过程中给匹配的路径加分。

### 跨平台性能优化

引擎内置针对 ARM（i8mm、dotprod、NEON）、x86_64（AVX-512 VNNI、AVX-VNNI、AVX2、AVX）和 WebAssembly 的 SIMD 内核。宿主可以启用内置线程池，也可以传入自己的并行执行器；不同线程数得到的计算结果一致。默认只使用调用线程，因此需要显式设置线程数才能并行。

官方 README 给出的完整上下文模式（beam=4）速度约为：三星 Galaxy Z Fold7 上 48 倍实时，Apple M5 Pro 四线程上 155 倍实时，同一台 M5 Pro 的 Chrome 浏览器四线程超过 90 倍实时。这里的 48 倍实时是指处理一段音频所需时间约为音频时长的 1/48。

### 准确率

以下数据来自项目自己的基准页面，使用完整上下文模式、beam=4。中文和日语使用字符错误率（CER，%），越低越好。

| 测试集 | TinyASR | Whisper Small | Whisper Large v3 | Apple Speech | Qwen3-ASR 0.6B |
|---|---:|---:|---:|---:|---:|
| 简体中文 FLEURS | 9.97 | 13.10 | 8.05 | 9.20 | 6.96 |
| 简体中文 Common Voice 17 | 13.11 | 23.97 | 17.41 | 12.18 | 6.96 |
| 简体中文 AISHELL-1 | 5.57 | 11.33 | 5.86 | 4.60 | 2.87 |
| 日语 FLEURS | 7.71 | 12.57 | 4.64 | 6.18 | 8.19 |
| 日语 Common Voice 17 | 15.13 | 26.82 | 14.72 | 14.60 | 18.95 |
| 日语 ReazonSpeech | 12.36 | 31.24 | 16.16 | 22.33 | 28.05 |

TinyASR 在上表各项中都优于 Whisper Small，与体积大得多的模型相比则互有胜负。据原推引用的项目方自测，TinyASR 与 Whisper Large v3 共同参与的 197 个子测试里，前者有 141 项错误率更低。

## 怎么上手/实操

### 先在浏览器中体验

打开 [TinyASR 在线演示](https://dkaraush.github.io/tinyasr/web/)，选择语言包即可试用。演示通过 WebAssembly 在浏览器本地运行。仓库中已包含构建好的 WebAssembly 文件；需要重新构建时，安装 `wasm32-unknown-unknown` 目标并运行 `web/build.sh`。多线程版本还需要 nightly Rust 和 `rust-src`。

### 下载模型并编译 C 库

完整 Git 仓库包含全部语言包，体积超过 1 GB。只想集成到自己的项目时，可以从 Hugging Face 单独下载需要的语言包；如果已经克隆了完整仓库，所需文件都在 `models/` 中。

```bash
git clone https://github.com/dkaraush/tinyasr.git
cd tinyasr
cargo build --release --features c-api
# 静态库：target/release/libtinyasr.a
# 头文件：include/tinyasr.h、include/tinylid.h
```

单独下载模型：

```bash
hf download TelegramMessenger/TinyASR models/zh.tzf.gz --local-dir .
```

引擎读取的是解压后的模型文件，宿主程序需要先解压。在仓库根目录执行：

```bash
gzip -dk models/zh.tzf.gz
gzip -dk models/silero_vad.onnx.gz
gzip -dk models/tinypar.tpar.gz
```

### 用 Rust 转写录音

下面的示例位于仓库内的 `examples/transcribe.rs`。它读取 16 kHz 单声道小端浮点 PCM，并逐段输出带时间戳的文字。

```rust
use std::fs;
use std::io::{self, Read};
use tinyasr::{Models, Transcription};

fn join(words: &[tinyasr::Word]) -> String {
    let mut out = String::new();
    for (i, w) in words.iter().enumerate() {
        if i > 0 && !w.join {
            out.push(' ');
        }
        out.push_str(&w.text);
    }
    out
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let args: Vec<String> = std::env::args().collect();
    if args.len() != 3 {
        return Err("usage: transcribe <model.tzf> <lang> < audio.f32".into());
    }
    let mut models = Models::load_file(&args[1], "models/silero_vad.onnx")?;
    models.set_threads(4);
    let para = fs::read("models/tinypar.tpar")?;
    models.set_para(Some(&para))?;

    let mut tr = Transcription::new(&models, &args[2], 4)?;
    let mut stdin = io::stdin().lock();
    let mut buf = vec![0u8; 16000 * 4];
    let mut rest: Vec<u8> = Vec::new();

    let emit = |words: Vec<tinyasr::Word>| {
        if let (Some(first), Some(last)) = (words.first(), words.last()) {
            println!("[{:.2} - {:.2}] {}", first.start, last.end, join(&words));
        }
    };

    loop {
        let n = stdin.read(&mut buf)?;
        if n == 0 {
            break;
        }
        rest.extend_from_slice(&buf[..n]);
        let usable = rest.len() / 4 * 4;
        let pcm: Vec<f32> = rest[..usable]
            .chunks_exact(4)
            .map(|b| f32::from_le_bytes([b[0], b[1], b[2], b[3]]))
            .collect();
        rest.drain(..usable);
        tr.push(&pcm);
        for words in tr.by_ref() {
            emit(words);
        }
    }
    tr.finish();
    for words in tr {
        emit(words);
    }
    Ok(())
}
```

在仓库根目录编译，用 FFmpeg 转换音频后运行：

```bash
cargo build --release --example transcribe
ffmpeg -i input.mp3 -ac 1 -ar 16000 -f f32le - \
  | ./target/release/examples/transcribe models/zh.tzf zh
```

转写日语时，解压并改用 `models/ja.tzf`，语言参数改为 `ja`。

### 接入实时听写

实时场景使用 `Session`。下面的函数片段假设 `models` 已加载，`mic_chunks` 是麦克风提供的 16 kHz 单声道音频分块。

```rust
use tinyasr::{Event, Models, Options, Session};

fn handle(event: Event) {
    match event {
        Event::Commit(words) => { /* 追加已确定的文字 */ }
        Event::Partial { open, tail } => { /* 刷新临时文字：open 接 tail */ }
        Event::Replace(words) => { /* 替换全部已确定文字 */ }
        Event::Eou { at, p } => { /* 说话结束的诊断信息 */ }
    }
}

fn listen(models: &Models, mic_chunks: &[Vec<f32>]) {
    let options = Options { beam: 4, low_cpu: false, ..Default::default() };
    let mut session = Session::new(models, "zh", options).unwrap();
    session.set_context_phrases(&["Telegram", "WebAssembly"], 1.5);

    for chunk in mic_chunks {
        for event in session.push(chunk) {
            handle(event);
        }
    }
    for event in session.finish() {
        handle(event);
    }
}
```

上面的事件处理仅为示意。语言变化后，应结束当前会话并创建新会话。

C 接口的调用顺序相同：`tinyasr_load_file` 加载模型，`tinyasr_file_new` 或 `tinyasr_session_new` 创建识别对象，推送音频，结束后继续取回剩余结果，最后释放对象。C 接口返回的是由对象持有的 UTF-8 JSON 字符串，只在该对象下一次调用前有效，需要保存时请及时复制。

### 微调自己的语言包

微调需要 Linux、NVIDIA CUDA、匹配版本的 PyTorch、torchaudio 和 k2，以及 icefall。训练数据是单声道 16 kHz 音频，转写文本需要保留大小写和标点：

```json
{"audio": "audio/001.wav", "text": "Hello, world!", "id": "001"}
```

用 `train/prepare_cuts.py` 分别准备训练集和验证集，再下载对应的 float32 检查点。微调现有语言包时必须保留原来的分词器和语言顺序。40 个检查点中，30 个是原始 float32 权重；另外 10 个（包括中文 `zh` 和日语 `ja`）是由量化模型反量化得到的 `model.dequantized.safetensors`，微调时要加 `--partial-init`。完成后再次进行 QAT 和导出，并分别检查流式和完整上下文两种模式。

## 局限与避坑

- **每次只识别一种语言。** 同一个语言包即使包含多种语言，一次识别也只能指定一种。句子内部频繁切换语言时，效果可能不佳；可以根据情况先分段，再分别检测语言。
- **语言检测有边界。** 如果实际语种不在候选列表中，`tinylid_detect` 仍会返回候选中最可能的一个，只是置信度较低。因此应检查返回的概率，并提供让用户手动选择语言的入口。
- **并非所有语言都最准确。** 官方简体中文的 5 项测试中，TinyASR 都落后于 Apple Speech 和 Qwen3-ASR 0.6B。如果更看重中文准确率、且设备资源充足，可以对比更大的模型。上述性能和准确率均来自项目方，建议用自己的录音复测。
- **不同文档中的速度数值不一致。** 截至 2026-12-29，GitHub README 写的是 Galaxy Z Fold7 约 48 倍实时，而 Hugging Face 模型卡写的是约 39 倍实时。速度会随版本、设备和线程配置变化。
- **内存数字要分开看。** 2–3 MiB 只指长录音转写的音频缓冲区；模型本身加载后仍需要约 40–46 MB 内存，额外加载语言检测和分段模型还会增加占用。
- **注意下载和解压。** 直接把 `.tzf.gz` 交给 `tinyasr_load` 不行。常见的 MP3、M4A 或 44.1/48 kHz 录音也要先转成 16 kHz 单声道浮点数据。
- **线程越多不一定越快。** 官方建议使用最快的一组核心。Android 上可把调用线程绑定到大核；大小核混用往往会被慢核拖累。同一个模型可以被多个会话共享，但单个 C 对象不是线程安全的；线程和分段设置要在没有活动会话时修改。
- **需要较新的 Rust 工具链。** 项目使用 Rust 2024 edition，当前源码的 SIMD 内核在安全函数上使用了 `#[target_feature]`。实测 Rust 1.85.1 无法编译，需要升级编译器。
- **发布前确认许可证。** GPL-3.0-or-later 同样覆盖模型文件。应用商店附加许可只解决应用商店条款与 GPL 的部分冲突，其他 GPL 义务仍然存在，包括向接收者提供相应源代码。闭源商业应用集成前应仔细评估。Silero VAD 使用 MIT 许可证；训练数据主要为 YODAS v3。

## 参考链接

- 原推：[@0xLogicrw 介绍 Telegram TinyASR](https://x.com/0xLogicrw/status/2137478195167609279)
- GitHub 仓库：<https://github.com/dkaraush/tinyasr>
- Hugging Face 模型与检查点：<https://huggingface.co/TelegramMessenger/TinyASR>
- 在线演示：<https://dkaraush.github.io/tinyasr/web/>
- 完整基准测试：<https://dkaraush.github.io/tinyasr/benchmark.html>
- C 接口说明：<https://github.com/dkaraush/tinyasr/blob/main/include/tinyasr.h>
- 语言检测接口：<https://github.com/dkaraush/tinyasr/blob/main/include/tinylid.h>
- 训练与微调文档：<https://huggingface.co/TelegramMessenger/TinyASR/blob/main/train/README.md>
- Telegram Android 中的集成：<https://github.com/TelegramMessenger/Telegram-Android/tree/master/TMessagesProj/jni/tinyasr>
