---
title: MiniCPM5 换机部署手册（Ollama + Pi）
description: 下载并校验 Q2_K 和 Q4_K_M，配置本地推理与 Pi Agent，参考 HX90 上的速度和 token 用量。
---

按此手册可在新电脑下载 MiniCPM5-15B-A2.5B、尝试 Ollama 导入，并通过 Pi Agent 调用。命令以 Linux/macOS 为主，Windows 建议 WSL2 Ubuntu。模型放在 SSD。

## 1. 量化选择与本机实测

| 量化 | 文件大小 | llama.cpp CPU 输出速度 | Pi 短答耗时 |
|---|---:|---:|---:|
| Q2_K | 6.01 GB | 26.18 tokens/s | 1.47 秒 |
| Q4_K_M | 9.11 GB | 21.45 tokens/s | 1.84 秒 |

HX90 Ryzen 9 5900HX、8 线程、llama.cpp b12847 CPU，基准为 256 输入/64 输出 token、各三轮。Pi 算术测试两模型都答对 17+19+23=59，每次 111 输入、8 输出、共 119 tokens。建议先用 Q4_K_M，速度/内存优先则选 Q2_K。两量化对“施錠”均答对，读作 せじょう（sejō），意思是上锁。本机 Qwen3 4B 曾误读该词。新机器性能会随硬件及运行时变化。

## 2. 下载与官方资料

- [MiniCPM5 GGUF（Hugging Face）](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF)
- [ModelScope 镜像](https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B-GGUF)
- [官方 llama.cpp 指南](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/llama_cpp.md)
- [官方 Ollama 指南](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/ollama.md)
- [官方 Agent 工具调用指南](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/tool_usage.md)
- [Ollama 安装](https://ollama.com/download) · [GGUF 导入](https://docs.ollama.com/import) · [Modelfile](https://docs.ollama.com/modelfile)
- [llama.cpp b12847](https://github.com/ggml-org/llama.cpp/releases/tag/b12847) · [Pi Agent](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent)

## 3. 安装与下载模型

安装 Git、CMake、C/C++ 编译器、Python、Ollama 和 Pi。GPU 用户先安装驱动并确认 nvidia-smi 或 rocminfo 能识别设备。然后执行：

```bash
mkdir -p ~/models/minicpm5
cd ~/models/minicpm5
python -m pip install -U huggingface_hub
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q4_K_M.gguf --local-dir .
```

Q2_K 下载命令：

```bash
hf download openbmb/MiniCPM5-15B-A2.5B-GGUF MiniCPM5-15B-A2.5B-Q2_K.gguf --local-dir .
```

网络不通时从 ModelScope 页面下载同名文件。检查文件及 SHA-256：

```bash
ls -lh ~/models/minicpm5/*.gguf
sha256sum ~/models/minicpm5/*.gguf
```

macOS 用 shasum -a 256。HX90 文件指纹：Q2_K 为 6186be417446b32757d4e8d53198bf5066ed06385dc1e4ade529cd810a00aab1，Q4_K_M 为 658e7b698a9ad0a7bd061b9a676a48c5c6acc0cf8bb98e327d6b3c8b306cf523。若官方 LFS 元数据不同，以官方为准。

## 4. Ollama 导入和运行

安装后桌面版通常会启动服务；否则单独终端运行 ollama serve。新终端创建 Modelfile。请把 FROM 行替换为模型的绝对路径：

```bash
cat > ~/models/minicpm5/Modelfile <<'EOF'
FROM /home/你的用户名/models/minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf
PARAMETER num_ctx 8192
PARAMETER temperature 0.7
EOF
ollama create minicpm5:q4_k_m -f ~/models/minicpm5/Modelfile
ollama run minicpm5:q4_k_m
```

macOS 路径通常以 /Users/用户名 开头。进入交互后测试“请解释日语词语施錠的读音和意思，并给一个例句”。HTTP 测试：

```bash
curl http://localhost:11434/api/chat -d '{"model":"minicpm5:q4_k_m","messages":[{"role":"user","content":"请将17、19、23相加，只输出算式和结果。"}],"stream":false}'
```

Q2_K 请另建 Modelfile-Q2，把 FROM 换成 Q2_K 文件，然后运行 ollama create minicpm5:q2_k -f ~/models/minicpm5/Modelfile-Q2。

若出现 unknown architecture 或 minicpm5_moe 不认识，记录 ollama --version 和报错，转用下一节。官方仓库列出 Ollama 部署方式，但 HX90 已实测确认的是 llama.cpp b12847，不能保证所有 Ollama 版本均兼容。

## 5. llama.cpp 备用运行方式

官方说明要求 b12847 或更新版本。CPU 编译：

```bash
git clone https://github.com/ggml-org/llama.cpp.git
cd llama.cpp
git checkout b12847
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target llama-server -j
```

NVIDIA CUDA 构建时，配置命令加入 -DGGML_CUDA=ON。启动 Q4_K_M：

```bash
./build/bin/llama-server \
  -m ~/models/minicpm5/MiniCPM5-15B-A2.5B-Q4_K_M.gguf \
  -a MiniCPM5-15B-A2.5B --host 127.0.0.1 --port 8080 \
  -c 8192 -t 8 --min-p 0 --jinja
```

8 线程按 CPU 调整，上下文可按内存调低至 4096。官方 GPU 示例还用 -ngl 99 -fa on，先确认驱动与后端。检查服务并请求：

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{"model":"MiniCPM5-15B-A2.5B","messages":[{"role":"user","content":"17+19+23=?"}],"max_tokens":128,"min_p":0}'
```

## 6. Pi Agent 配置

HX90 上已验证 Pi 通过 llama.cpp OpenAI-compatible API 调用。服务运行时，在 ~/.pi/agent/models.json 的 providers 对象中合并以下 provider，保留其他已有项：

```json
{
  "llama-local": {
    "name": "llama.cpp local",
    "baseUrl": "http://127.0.0.1:8080/v1",
    "api": "openai-completions",
    "apiKey": "local",
    "models": [{
      "id": "MiniCPM5-15B-A2.5B",
      "name": "MiniCPM5 Q4_K_M",
      "contextWindow": 8192,
      "maxTokens": 2048,
      "reasoning": false,
      "input": ["text"]
    }]
  }
}
```

调用：

```bash
pi --model llama-local/MiniCPM5-15B-A2.5B
pi --model llama-local/MiniCPM5-15B-A2.5B -p '请将17、19、23相加，只输出算式和结果。'
```

Pi 会显示会话用量。HX90 短算式为 111 输入、8 输出、119 总 tokens。提示和系统上下文变化会改变 token 数。

若 Ollama 已能正常运行模型，可尝试 Pi 的 Ollama provider，服务地址通常为 http://127.0.0.1:11434，模型 ID 为 minicpm5:q4_k_m。Pi 的 provider 协议字段请按 Pi 当前文档的 Ollama 示例填写。先验证 Ollama CLI，再接 Pi，方便定位问题。

## 7. 速度参考及排错

| 模型 | 记录 | 备注 |
|---|---|---|
| MiniCPM5 Q2_K | 输入 104.15 / 输出 26.18 tokens/s | llama.cpp CPU，8 线程 |
| MiniCPM5 Q4_K_M | 输入 82.59 / 输出 21.45 tokens/s | 同条件 |
| Qwen3 4B | 输出约 14.17 tokens/s | Ollama CPU，施錠读音错误 |
| Qwen3 4B 基础版 | 输出约 14.06 tokens/s | 回答触及 96-token 上限而截断 |
| Qwen4-35B-A3B IQ2_XS | 输出约 31.81 tokens/s | 旧记录，条件不同，仅参考 |
| Qwen3 Coder Next | 施錠答对 | 远程 Magpie，非本地测速 |

Qwen3-30B-A3B-Instruct 曾因 远程服务返回 HTTP 402。未知架构优先使用 b12847 或更新 llama.cpp；内存紧张时改 Q2_K、降低上下文；端口确认 Ollama 为 11434、llama.cpp 示例为 8080；Pi 地址需带 /v1。

## 8. 换机操作顺序

1. 安装 Git、CMake、编译器、Ollama、Pi，检查版本。
2. 下载 Q4_K_M，核对大小与 SHA-256。
3. 创建 Ollama 模型，先做算术和施錠测试。
4. Ollama 若报架构错误，编译 llama.cpp b12847，curl 验证。
5. 配置 Pi provider 并查看 token 用量。
6. 记录新电脑硬件、后端和 tokens/s，再与 HX90 实测比较。

本机数据整理截至 2026-12-10。上游命令或兼容性可能更新，执行时参考上述官方链接。
