---
title: Linux 安装 Ollama 并运行 MiniCPM5：从下载到第一次对话
description: 在 Ubuntu 或 Debian 下载并校验 Q4_K_M，启动 Ollama、导入 GGUF，再用中文对话和 API 检查模型与生成速度。
---

这篇教程以使用 systemd 的 Ubuntu 或 Debian 为例。目标是在终端输入一句中文，让 MiniCPM5-15B-A2.5B 回答，再查看每秒生成的 token 数。CPU 可以运行。下文选择 Q4_K_M，权重约 8.49 GiB；建议准备 16 GB 或更多内存，初次运行使用 4096 上下文。下载文件和 Ollama 导入副本可能各占一份磁盘空间，建议预留 22 GiB。

**版本兼容性。** OpenBMB 记录，Ollama 官方版截至 0.40.19，内置引擎仍无法识别 minicpm5_moe。安装新版本后，以第 4 步能实际生成回答为准。若遇到该报错，第 6 步可以复用同一份权重。本文的 Ollama 路线依据上游文档整理；HX90 实测通过的引擎是 llama.cpp b12847。[OpenBMB 的 Ollama 部署指南](https://github.com/OpenBMB/MiniCPM/blob/main/docs/deployment/minicpm5-15b-a2.5b/ollama.md)

## 1. 安装 Ollama

在 Ubuntu 或 Debian 终端执行以下命令。安装脚本取自 Ollama 官网。[Linux 安装说明](https://docs.ollama.com/linux)

~~~bash
sudo apt update
sudo apt install -y curl ca-certificates zstd jq
mkdir -p "$HOME/models/minicpm5"
cd "$HOME/models/minicpm5"
curl -fL https://ollama.com/install.sh -o install-ollama.sh && sh install-ollama.sh
~~~

## 2. 启动服务并确认版本

~~~bash
sudo systemctl enable --now ollama
curl -fsS http://127.0.0.1:11434/api/version
~~~

看到包含 version 的 JSON 即可继续。若连接被拒绝，用下面两条命令查看启动错误。在没有 systemd 的 Linux 环境中，可在单独的终端运行 ollama serve，保持它打开，在第二个终端继续。

~~~bash
systemctl status ollama --no-pager
journalctl -u ollama -n 40 --no-pager
~~~

**NixOS 用户**可跳过 apt 和安装脚本，在目标主机的 NixOS 模块里设置 **services.ollama.enable = true;**，按该主机原有流程重建并切换配置，然后执行相同的版本查询。后续需要的命令行工具可通过以下方式进入临时环境。

~~~bash
nix shell nixpkgs#curl nixpkgs#jq nixpkgs#coreutils
~~~

## 3. 下载并核对官方 Q4_K_M 文件

在同一个终端执行。下载中断时重新运行 curl 行即可续传。已经从旧电脑复制同名文件的读者，可以直接执行校验。[官方 GGUF 文件页](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF/blob/main/MiniCPM5-15B-A2.5B-Q4_K_M.gguf) · [ModelScope 镜像](https://www.modelscope.cn/models/OpenBMB/MiniCPM5-15B-A2.5B-GGUF)

~~~bash
mkdir -p "$HOME/models/minicpm5"
cd "$HOME/models/minicpm5"
file=MiniCPM5-15B-A2.5B-Q4_K_M.gguf
curl -fL --retry 3 -C - -o "$file" "https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B-GGUF/resolve/main/$file"
echo "658e7b698a9ad0a7bd061b9a676a48c5c6acc0cf8bb98e327d6b3c8b306cf523  $file" | sha256sum -c -
~~~

输出文件名及 **OK** 后再导入。上游文件大小为 9,115,883,936 字节。

## 4. 导入 Ollama 并进行第一次对话

保持 Modelfile 与 GGUF 在同一目录。下面使用 OpenBMB 的基本聊天模板，给模型取一个本地名称 minicpm5:q4_k_m。

~~~bash
cd "$HOME/models/minicpm5"
cat > Modelfile-q4 <<'EOF'
FROM ./MiniCPM5-15B-A2.5B-Q4_K_M.gguf
TEMPLATE """{{- if .Messages -}}
{{- range .Messages -}}
<|im_start|>{{ .Role }}
{{ .Content }}<|im_end|>
{{ end -}}
<|im_start|>assistant
{{ end -}}"""
PARAMETER stop "<|im_end|>"
PARAMETER stop "</s>"
PARAMETER temperature 1.0
PARAMETER top_p 0.95
PARAMETER num_ctx 4096
EOF
ollama create minicpm5:q4_k_m -f Modelfile-q4
ollama run minicpm5:q4_k_m '日语「施錠」怎么读？用中文解释它的意思。'
~~~

终端开始输出文字时，模型就已完成加载。这道题的正确读音是 **せじょう（sejō）**，意思是**上锁**。运行下面的命令可以连续提问，输入 /bye 退出。在另一个终端运行 ollama ps，可以查看加载状态和 CPU/GPU 使用情况。

~~~bash
ollama run minicpm5:q4_k_m
~~~

## 5. 用 API 查看回答和 tokens/s

关闭流式响应后，Ollama 会在同一份 JSON 里返回完整回答和统计值。生成耗时以纳秒计，下面的命令会换算为每秒生成的 token 数。[Ollama Chat API](https://docs.ollama.com/api/chat)

~~~bash
curl -fsS http://127.0.0.1:11434/api/chat -H 'Content-Type: application/json' -d '{
  "model":"minicpm5:q4_k_m",
  "messages":[{"role":"user","content":"用中文写三句话，解释为什么出门前要锁门。"}],
  "stream":false
}' | jq '{answer: .message.content, input_tokens: .prompt_eval_count, output_tokens: .eval_count, tokens_per_second: (if (.eval_duration // 0) > 0 then (.eval_count * 1e9 / .eval_duration) else null end)}'
~~~

input_tokens 是处理的提示 token 数，output_tokens 是生成的 token 数。对比两台电脑时，先各预热一次，再使用相同的量化、上下文和问题重复测量，并记录 ollama ps 显示的后端。

## 6. 遇到 unknown model architecture 时继续运行

如果导入成功，但运行时报 unknown model architecture: minicpm5_moe，可按第 1 步更新 Ollama，重启服务，再试一次。若可安装的最新版仍报同样的错误，保留 GGUF。下列 Ubuntu/Debian 命令会编译支持这个架构的独立 llama.cpp 服务，监听本机 8080 端口。[llama.cpp b12847 发布页](https://github.com/ggml-org/llama.cpp/releases/tag/b12847)

~~~bash
sudo apt install -y git cmake build-essential libssl-dev libcurl4-openssl-dev
cd "$HOME/models/minicpm5"
git clone --depth 1 --branch b12847 https://github.com/ggml-org/llama.cpp.git llama-b12847
cmake -S llama-b12847 -B llama-b12847/build -DCMAKE_BUILD_TYPE=Release
cmake --build llama-b12847/build --target llama-server -j 4
./llama-b12847/build/bin/llama-server -m ./MiniCPM5-15B-A2.5B-Q4_K_M.gguf -a minicpm5 --host 127.0.0.1 --port 8080 -ngl 0 -c 4096 --min-p 0 --jinja --reasoning off
~~~

保留服务终端，在另一个终端发送请求。返回回答和 usage 表示推理成功。下次开机只需回到模型目录，再执行上一段的最后一行。

~~~bash
curl -fsS http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' -d '{"model":"minicpm5","messages":[{"role":"user","content":"17+19+23 等于多少？"}],"max_tokens":128}' | jq '{answer: .choices[0].message.content, usage}'
~~~

如需接入 Pi Agent 或比较两种量化在 HX90 上的速度，见 [[ai-agent/minicpm5-ollama-pi|MiniCPM5 换机部署手册（Ollama + Pi）]]。
