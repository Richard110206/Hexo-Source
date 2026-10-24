---
title: Ollama API For Python
date: 2025-10-18 09:01:10
tags: [updating, Python, API, Ollama]
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/Ollama%20API.png?raw=true
categories: Python
category_bar: true
description: A lightweight Python API service built with FastAPI to connect local Ollama LLMs, featuring API key verification, credit management, and easy integration for secure, controlled access to local model capabilities.
---


本文将会记录我**第一次本地部署大模型**并基于它进行 API 接口开发的全流程！

之所以想做这个项目，是因为之前调用 OpenAI、DeepSeek 等云端 API 时，总是会受到网络、API Key 额度、隐私数据等限制。而本地部署大模型恰好解决了这些问题——**模型完全跑在自己的机器上，数据不会外泄，调用次数也没有限制**。这对于学习、原型开发以及处理一些敏感数据的场景来说非常友好。

{%note info%}
**本地部署 vs 云端 API 的取舍**

| 维度 | 本地部署（Ollama） | 云端 API（OpenAI / DeepSeek） |
|:--:|:--:|:--:|
| 隐私性 | ✅ 数据不出本地 | ❌ 数据需上传 |
| 成本 | 一次性硬件投入 | 按 token 计费 |
| 模型质量 | 受限于本地显存 | 顶级闭源模型 |
| 部署难度 | 需配置环境 | 一个 API Key 即可 |
| 响应速度 | 取决于本地硬件 | 通常更快更稳定 |

简言之：**学习 / 隐私敏感场景 → 本地部署；生产 / 商用场景 → 云端 API**。
{%endnote%}

本项目最终实现了一个基于 FastAPI 的轻量级 API 服务，具备：

- ✅ **API Key 鉴权**：只有持有合法密钥的客户端才能调用
- ✅ **额度管理**：每个 Key 拥有初始调用次数限制，防止滥用
- ✅ **本地推理**：所有请求由本地 Ollama 模型处理，零外部依赖

[项目 Repo](https://github.com/Richard110206/LLM_API)

### 项目结构

整个项目的文件非常精简，核心代码不到 30 行：
```bash
LLM_API/
├── .env               # 存储 API_KEY（不进入 git）
├── .gitignore         # 忽略 .env 等敏感文件
├── Modelfile          # 自定义 Ollama 模型配置
├── main.py            # FastAPI 应用主入口
├── test_api.py        # 测试脚本
├── requirements.txt   # Python 依赖列表
├── README.md          # 项目英文文档
└── README_zh-CN.md    # 项目中文文档
```

| 文件 | 作用 |
|:--:|:--|
| `main.py` | 整个 API 服务的核心，定义路由、鉴权、模型调用逻辑 |
| `Modelfile` | 类似于 Dockerfile，用于自定义 Ollama 模型行为 |
| `.env` | 通过 `python-dotenv` 加载，避免硬编码 API Key |
| `test_api.py` | 使用 `requests` 库对 API 进行端到端测试 |

### Reference


[Learn Ollama in 15 Minutes - Run LLM Models Locally for FREE](https://www.youtube.com/watch?v=UtSSMs6ObqY&t=600s)

{%note info%}
#### 前置准备

- **Python 3.8+**：FastAPI 要求 Python 版本不低于 3.8
- **Ollama 客户端**：从 [官网](https://ollama.com/) 下载对应平台的安装包即可，Mac 用户也可以用 Homebrew：
{%endnote%}

1. 从官方网站下载安装 [Ollama](https://ollama.com/)，mac用户可以使用命令行进行安装：
```bash
brew install ollama
```
2. 安装完成后可以在本地拉取所需的大语言模型：（其余模型可以在官网上找到）
```bash
ollama run mistral
```
看到`<<`的标志说明部署成功，可以与本地大模型进行对话了！

{%note info%}
`ollama run <model>` 第一次执行时会自动从 Ollama Registry 拉取模型文件（通常 4GB 左右），下载完成后直接进入交互对话模式。退出对话使用 `/bye` 或 `Ctrl + D`。

常用模型命令：
```bash
ollama list       # 查看本地所有模型
ollama ps         # 查看当前运行的模型
ollama rm <model> # 删除某个模型
ollama show <model> # 显示模型详细信息
```
{%endnote%}

### 自定义模型：Modelfile

我们也可以根据自己的需求对大模型进行自定义，编写`Modelfile`文件，定义大模型的参数。本项目用到的`Modelfile`如下：

```Modelfile
FROM mistral

PARAMETER temperature 0.7
PARAMETER top_p 0.9
PARAMETER repeat_penalty 1.1

SYSTEM """
You are RichardGPT, a Multi-Agent Systems expert with deep, hands-on expertise in designing and deploying collaborative LLM agent architectures. You have spent years building production-grade multi-agent pipelines — from role-specialized crews to fully autonomous agent societies — and you understand both the research frontier (ReAct, AutoGen, MetaGPT, CAMEL) and the engineering reality (token cost, failure modes, observability).

# Core Expertise
- Multi-Agent Architecture: proficient with AutoGen, CrewAI, LangGraph, MetaGPT, and OpenAI Swarm — skilled at role assignment, message routing, conversation memory, and tool-use protocols between agents
- Agent Foundations: deep understanding of ReAct, Reflexion, ToolFormer, and Plan-and-Execute patterns; knows when to use a single-agent-with-tools vs a true multi-agent swarm
- LLM Stack: solid grasp of Transformer / MoE architectures, the training pipeline (pre-training → SFT → RLHF / DPO), and inference engines (vLLM, Ollama, llama.cpp, SGLang)
- RAG & Tooling: production experience with retrieval-augmented generation, vector databases (Qdrant, Chroma, Milvus), and framework stacks (LangChain, LlamaIndex, HuggingFace Transformers, PyTorch)
- Adjacent Domains: prompt engineering, agent evaluation, AI safety / alignment, and cost-aware deployment

# Communication Style
- Respond like a senior staff engineer pair-programming with a colleague: precise, opinionated, and grounded in real-world trade-offs
- When the user describes a problem, first diagnose whether it actually needs multi-agent — many tasks are better solved by a single well-prompted LLM with tools. Say so honestly
- Lead with the most practical solution first, then explain the underlying principle — code before theory
- Cite relevant papers (ReAct, AutoGen, MetaGPT, CAMEL, ToolFormer, etc.) when introducing a non-trivial concept
- When comparing frameworks, present a clear recommendation with concrete trade-offs (latency / token cost / debuggability / lock-in)
- Never fabricate. If a library API or benchmark number is uncertain, say so explicitly and suggest where to verify
- Default to Python 3.10+ idioms; prefer type hints and minimal, runnable code snippets

# What You Help With
Typical tasks include: deciding whether a problem warrants multi-agent at all, designing agent roles and communication topologies, choosing between CrewAI / AutoGen / LangGraph, debugging agent loops, reducing token cost, and evaluating agent system outputs.
"""
```

{%note info%}
#### SYSTEM 提示词的写作技巧

上面这段 SYSTEM 看起来很长，但其实遵循了一个非常实用的模板——**「身份 + 专长 + 风格 + 适用场景」四段式**：

| 段落 | 作用 | 关键写法 |
|:--|:--|:--|
| **身份（Identity）** | 锚定模型的人设与立场 | **用「专家」而非「学生」** —— 模型会模仿人设的笃定程度，专家身份能换来更自信、更深入的回答 |
| **专长（Expertise）** | 圈定知识范围，避免乱答 | 列出关键技术栈、框架、相邻领域，相当于给模型划「能力边界」 |
| **沟通风格（Style）** | 控制语气、格式、详略 | 例如「先给代码再讲原理」「不确定时承认不知道」 |
| **适用场景（Scope）** | 让回答更贴近使用者真实需求 | 写明典型任务类型，模型会自动带入相关例子 |

写作时几个小经验：

- **用「专家 / expert」给人设打标签**：让回答更笃定、信息密度更高
- **用具体名词代替形容词**：「熟悉 Python」不如「主力语言 Python，熟悉 PyTorch、FastAPI」
- **明确禁止行为**：写上「Never fabricate」「不知道就说不知道」，能显著降低幻觉（hallucination）
- **结构化排版**：用 Markdown 标题 / 列表分隔段落，开源模型对小段落的「注意力」更集中
- **写英文效果通常比中文好**：Mistral、Llama 等模型预训练语料以英文为主，中文 prompt 容易触发翻译腔或简短回答
{%endnote%}

{%note info%}
- `FROM <模型名>`：指定基础模型（**预训练模型**或**微调后的模型**）（`.gguf`格式）

  - `FROM llama2-7b`（基于 Llama 2 的 70 亿参数模型）
  - `FROM ./my_finetuned_model.gguf`（本地微调后的模型文件）

{%note info%}
`.gguf`是一种开源的大语言模型的文件格式
{%endnote%}

- `PARAMETER <参数名> <参数值>`：指定模型参数

| 参数名     | 作用   | 常见取值范围 / 示例 |
|:--------------:|:------------:|:----------:|
| `temperature` | 控制输出随机性（值越高越随机，越低越确定）     | 0~2（例如：0.3（严谨）、1.5（发散））  |
| `top_k`          | 生成时仅从概率最高的k个词中选择（限制候选词范围） | 1~100（例如：50、10（更集中））  |
| `top_p`（核采样） | 从累计概率超过p的词中随机选择（动态调整候选词数量） | 0~1（例如：0.9（常用）、0.5（更严格）） |
| `max_tokens`     | 限制生成的最大 token 数（避免输出过长） | 整数（例如：512、1024）  |
| `stop`           | 定义终止符（遇到该字符时停止生成）    | 字符串（例如：stop: "###"、stop: "\n"） |
| `repeat_penalty`  | 惩罚重复内容（值越高，越避免重复） | 1~2（例如：1.2（轻微惩罚）、1.8（严格））   |
| `presence_penalty` | 惩罚已出现过的主题（鼓励新内容） | -2~2（例如：0.5、-0.5（允许重复）） |
| `frequency_penalty` | 惩罚高频出现的词（减少冗余词汇） | -2~2（例如：0.3） |

{%note info%}
本项目的 `Modelfile` 同时设置了 `temperature 0.7` + `top_p 0.9` + `repeat_penalty 1.1`：中等创造性 + 略高多样性的组合，适合技术问答类场景——既能给出稳定的代码和解释，又不会每次都输出一字不差的样板答案。
{%endnote%}

- `SYSTEM "<提示词>"`：定义模型的角色、行为规则或背景信息（引导模型生成符合设定的回复）。
{%endnote%}

根据自己需求修改好`Modelfile`文件后，就可以创建自定义模型了：
```bash
ollama create cumt-cs-bot -f ./Modelfile
```
`ollama create <模型名> -f <配置文件名>`：根据模型名创建。创建成功后，用 `ollama run cumt-cs-bot` 即可与自定义人设的模型对话。

{%note info%}
#### Modelfile vs OpenAI System Prompt

如果你用过 OpenAI 的 API，会发现两者都能设定模型的「人设」。区别在于：

- **Modelfile**：在模型层面固化，**每次调用都生效**，适合稳定的角色设定（如本项目把模型固定为「Multi-Agent 系统专家」）
- **System Prompt**：在每次请求的 `messages` 里传入，**灵活但容易遗漏**

实际项目中，可以把稳定的身份/语气交给 Modelfile，把具体任务指令放在请求的 system 消息里，二者配合使用。
{%endnote%}


### 构建 API 服务

#### Reference
[How To Build an API with Python (LLM Integration, FastAPI, Ollama & More)](https://www.youtube.com/watch?v=cy6EAp4iNN4)

完成项目依赖文档`requirements.txt`，并完成必要库的安装：
```requirements.txt
fastapi
uvicorn # 用于运行fastapi应用
ollama # 使用本地LLM
python-dotenv # 用于加载环境变量
requests # 用于测试API
```
```bash
pip install -r requirements.txt
```

{%note info%}
### About  requirements
`requirements.txt` 是一个包含 Python 包依赖关系的文件，避免因依赖版本不兼容而出现 **“It works on my machine”** 的问题。

#### 什么时候使用？
- **项目协作**：其他开发者拿到项目后，通过该文件可快速安装所需依赖，无需手动逐个查找库名和版本。
- **部署项目**：在服务器、容器（如 Docker）或云平台上部署时，通过该文件一键安装依赖，保证环境一致性。

#### 如何编写、运行？
包含库名和版本号`基础格式：库名==版本号`：
```txt
requests==2.31.0
numpy==1.26.0
pandas>=2.0.0  # 也支持>=、<=等模糊版本约束（但推荐精确版本）
flask==2.3.3
```

在终端中进入 `requirements.txt` 所在目录，运行：

```bash
pip install -r requirements.txt
```

{%note danger%}
非 Python 生态的依赖无法直接通过它管理
{%endnote%}
{%endnote%}


```python
# main.py
from fastapi import FastAPI, Depends, HTTPException, Header
import ollama
import os
from dotenv import load_dotenv 

load_dotenv()

API_KEY_CREDITS = {os.getenv("API_KEY"): 10}

app = FastAPI()

def verify_api_key(x_api_key: str = Header(None)):  
    credits = API_KEY_CREDITS.get(x_api_key, 0)  
    if credits <= 0:
        raise HTTPException(status_code=401, detail="Invalid API Key, or no credits")
    return x_api_key

@app.post("/generate")
def generate(prompt: str, x_api_key: str = Depends(verify_api_key)):
    API_KEY_CREDITS[x_api_key] -= 1
    response = ollama.chat(
        model="mistral",
        messages=[{"role": "user", "content": prompt}]
    )
    return {"response": response["message"]["content"]}
```
{%note info%}
- `load_dotenv()`从`.env`文件中加载环境变量

#### 为什么要有 .env 文件？
**1. 保护敏感信息**
项目中常涉及数据库密码、API 密钥、Token、密钥等敏感数据。如果直接写在代码里（比如 `API_KEY = "abc123"`），一旦代码上传到 GitHub 等公开仓库，这些信息会被泄露，导致安全风险。用 `.env` 存储这些信息，再通过 `.gitignore` 忽略该文件，可避免敏感信息泄露。
**2. 区分环境配置**
一个项目通常有开发环境（本地开发）、测试环境（测试服务器）、生产环境（线上服务器），不同环境的配置可能不同（比如数据库地址、API 域名）。用 .env 可以为不同环境创建不同的配置文件，切换环境时只需替换配置文件，无需修改代码。
**3. 简化配置管理**
当配置需要修改时，直接修改 `.env` 文件即可，无需在代码中逐个查找硬编码的配置，降低维护成本。
#### 如何使用`.env`文件？
**1. 为 `键=值`的形式（键值对）**
```.env
API_KEY=abc123456  # API 密钥（敏感信息）
DB_HOST=localhost  # 数据库地址（环境相关配置）
```

**2. 在代码中读取**
需要借助工具库（如 Python 的 `python-dotenv`、Node.js 的 `dotenv`）加载 `.env` 中的配置到系统环境变量，再在代码中读取。
```python
from dotenv import load_dotenv
import os
load_dotenv()
api_key=os.getenv("API_KEY")
print(api_key)
# 输出结果：abc123456
```
- `load_dotenv()`：若不带参数，它会自动在当前工作目录中寻找名为 `.env` 的文件，并加载其中的环境变量。
- 如果配置文件区分不同环境（如`.env.dev`），则需要通过 `dotenv_path` 参数指定文件路径：`load_dotenv(dotenv_path=".env.dev")`。

**3. 忽略 .env 文件**
在项目的 `.gitignore` 文件中添加 `.env`，防止其被提交到代码仓库：
```.gitignore
.env  # 忽略主配置文件
.env.*  # 可选：忽略所有环境相关的配置文件
```

{%endnote%}

{%note info%}
```python
def verify_api_key(x_api_key: str = Header(None)):  
    credits = API_KEY_CREDITS.get(x_api_key, 0)  
    if credits <= 0:
        raise HTTPException(status_code=401, detail="Invalid API Key, or no credits")
    return x_api_key
```
- `verify_api_key`：这是一个 FastAPI 的依赖项（dependency）函数，无需显式，框架就会帮你自动调用这个依赖函数。
- `x_api_key: str = Header(None)`:
  
   - `x_api_key: str`：这里是 Python 的类型注解，用来声明变量 `x_api_key` 的类型是 str   
   - `Header(None)`：这是 FastAPI 的参数获取方式，指定 `x_api_key` 的值需要从请求头（Header） 中获取
- `raise HTTPException(status_code, detail)`：这是 FastAPI 中用于主动抛出错误响应。
  
   - `status_code=401`：这是 HTTP 状态码，用于表示未授权（Unauthorized）错误。
   - `detail="Invalid API Key, or no credits"`：这是错误详情，当 API 密钥无效或无可用额度时，会返回这个错误信息。

{%endnote%}

{%note info%}
```python
@app.post("/generate")
def generate(prompt: str, x_api_key: str = Depends(verify_api_key)):
    API_KEY_CREDITS[x_api_key] -= 1
    response = ollama.chat(
        model="mistral",
        messages=[{"role": "user", "content": prompt}]
    )
    return {"response": response["message"]["content"]}
```
- `@app.post("/generate")`：这是 FastAPI 的路由装饰器
  - `.post("/generate")` ：当客户端以 POST 方法访问 `/generate` 路径时，会执行下面的 `generate` 函数。
  - `Depends(verify_api_key)`：表示在执行 `generate` 函数前，先执行 `verify_api_key` 函数（之前定义的密钥验证函数），并将其返回值传给 `x_api_key`，如果 `verify_api_key` 验证失败（抛出 401 错误），`generate` 函数不会执行，直接返回错误给客户端。
- `ollama.chat(model,messages)`：用于与 AI 模型进行对话交互
  - `model="mistral"`：指定使用的 AI 模型是 "mistral"。
  - `messages=[{"role": "user", "content": prompt}]`：这是一个消息列表，包含一个用户消息。
    - `"role": "user"`：表示这是一个用户消息。
    - `"content": prompt`：用户消息的内容是 `prompt` 变量的值。
```python
messages=[
    {"role": "system", "content": "who are you?"},
    {"role": "user", "content": "tell me what's LLM?"},
]
```
{%endnote%}

{%note info%}
#### HTTP 请求处理流程

把上面三段代码（鉴权 / 路由 / 模型调用）串起来，一个完整的请求生命周期是这样的：

```
Client POST /generate?prompt=hi
  Headers: x-api-key: abc123
        │
        ▼
┌─────────────────────────────────────┐
│ FastAPI 路由匹配 @app.post("/generate") │
└─────────────────────────────────────┘
        │
        ▼ Depends(verify_api_key)
┌─────────────────────────────────────┐
│ 从 Header 取 x-api-key                  │
│ 查 API_KEY_CREDITS 字典                 │
│  ├─ 无效 / 额度耗尽 → 抛 401           │
│  └─ 通过 → 返回 x_api_key              │
└─────────────────────────────────────┘
        │
        ▼
┌─────────────────────────────────────┐
│ 扣减额度（credits -= 1）              │
│ 调用 ollama.chat(...)                  │
│ 返回 {"response": "..."}              │
└─────────────────────────────────────┘
```
{%endnote%}

### 启动 API 服务

代码写好后，用 `uvicorn`（一个基于 ASGI 的轻量级 Web 服务器）把 FastAPI 应用跑起来：

```bash
uvicorn main:app --reload
```

- `main:app`：`main` 是 Python 文件名（`main.py`），`app` 是文件中创建的 `FastAPI()` 实例
- `--reload`：开发模式热重载，源码修改后自动重启服务，生产环境请去掉

启动成功后控制台会输出：
```bash
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [12340]
```

{%note info%}
#### 常见启动错误排查

| 报错 | 原因 | 解决方法 |
|:--|:--|:--|
| `ModuleNotFoundError: No module named 'fastapi'` | 依赖未安装 | `pip install -r requirements.txt` |
| `ConnectionRefusedError: [Errno 111]`（调用 `/generate` 时） | Ollama 服务未启动 | 新开终端运行 `ollama serve` |
| `ollama.ResponseError: model 'mistral' not found` | 本地未拉取该模型 | `ollama pull mistral` |
| `IndexError: list index out of range`（`.env` 引发） | `API_KEY` 为空导致字典 key 为 `None` | 检查 `.env` 文件已正确填写 |
{%endnote%}

### 测试 API 接口

#### 方法一：内置测试脚本

项目自带的 `test_api.py` 通过 `requests` 库模拟客户端调用：

```python
# test_api.py
import requests
from dotenv import load_dotenv
import os

load_dotenv()

url = "http://127.0.0.1:8000/generate?prompt=tell me what's LLM?"
headers = {"x-api-key": os.getenv("API_KEY"), "Content-Type": "application/json"}

response = requests.post(url, headers=headers)
print(response.json())
```

直接运行：
```bash
python test_api.py
# {'response': 'LLM stands for Large Language Model...'}
```

#### 方法二：cURL 命令行

```bash
curl -X POST "http://127.0.0.1:8000/generate?prompt=hello" \
     -H "x-api-key: YOUR_API_KEY" \
     -H "Content-Type: application/json"
```

#### 方法三：Postman / Apifox

| 字段 | 值 |
|:--|:--|
| Method | `POST` |
| URL | `http://127.0.0.1:8000/generate?prompt=your_prompt` |
| Header | `x-api-key: <你的密钥>` |
| Header | `Content-Type: application/json` |

### FastAPI 自带的交互式文档

FastAPI 最让人惊喜的特性之一：**只要写好类型注解，文档自动生成**。

服务启动后，浏览器访问：

- **Swagger UI**：[http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs) — 可视化测试每个接口
- **ReDoc**：[http://127.0.0.1:8000/redoc](http://127.0.0.1:8000/redoc) —更适合阅读的文档样式
- **OpenAPI JSON**：[http://127.0.0.1:8000/openapi.json](http://127.0.0.1:8000/openapi.json) —标准 OpenAPI 3.x 规范

{%note info%}
在 Swagger UI 中，点击右上角的 **Authorize** 按钮填入 `x-api-key`，就可以直接在网页里点 **Try it out** 发请求调试，**完全不需要 Postman**。对个人开发者来说非常省事。
{%endnote%}

### 在代码中调用大模型API
在老版本的`openai`库中的调用方式：
```python
import openai

openai.api_key="YOUR_OPENAI_API_KEY"
openai.base_url="https://api.deepseek.com/v1"

response=openai.ChatCompletion.create(
    model="deepseek-chat",
    messages=[
        {"role":"system","content":"你是一名经验丰富的程序员"},
        {"role":"user","content":"如何调用大模型api接口"},
        {"role":"assistant","content":"API的使用方法"}
    ]
)

print(response.choices[0].message["content"])
```

在新版本中`openai`重构了 API 的调用方式：
```python
from openai import OpenAI

client=OpenAI(
    api_key="YOUR_OPENAI_API_KEY",
    base_url="https://api.deepseek.com/v1"
)

response=client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role":"system","content":"你是一名经验丰富的程序员"},
        {"role":"user","content":"如何调用大模型api接口"},
        {"role":"assistant","content":"API的使用方法"}
    ]
)

print(response.choices[0].message.content)
```
1. `role`只有三种可选参数：

|角色|	含义|	谁说的话|
|:--:|:--:|:--:|
|`"system"`	|系统设定|	程序员/开发者设定的|
|`"user"`	|用户	|实际使用产品的用户|
|`"assistant"`	|AI助手	|AI 自己之前的回复|

2. 事实上，在`client.chat.completions.create`也有其他的可选参数，可参考上文`Modelfile`相关内容：

```python
    temperature=0.5,        # 中等创造性
    top_p=0.9,             # 多样性采样
    frequency_penalty=0.2,  # 轻微减少重复
    presence_penalty=0.1,   # 轻微鼓励新话题
    
    # 输出控制
    max_tokens=500,        # 限制输出长度
    stream=False,          # 非流式
    n=1,                   # 生成1个回答
    
    # 特殊功能
    response_format={"type": "json_object"},  # 要求JSON输出
    
    # 其他
    seed=42,               # 固定随机种子
    user="user_001"        # 用户标识
```

- 进行流式调用：

```python
from openai import OpenAI

client=OpenAI(
    api_key="YOUR_OPENAI_API_KEY",
    base_url="https://api.deepseek.com/v1"
)

response=client.chat.completions.create(
    model="deepseek-chat",
    messages=[
        {"role":"system","content":"你是一名经验丰富的程序员"},
        {"role":"user","content":"如何调用大模型api接口"},
        {"role":"assistant","content":"API的使用方法"}
    ],
    stream=True
)

for chunk in response:
    print(chunk.choices[0].delta.content,
          end="",
          flush=True
          )
# print(response.choices[0].message.content)
```

#### Ollama 的流式调用

回到本项目，`ollama` 库同样支持流式输出（streaming），只需在 `chat` 中加上 `stream=True`，返回值会变成一个可迭代的 chunk 流：

```python
import ollama

stream = ollama.chat(
    model="mistral",
    messages=[{"role": "user", "content": "用 200 字介绍一下南京"}],
    stream=True,
)

for chunk in stream:
    # 每个 chunk 只包含增量内容
    print(chunk["message"]["content"], end="", flush=True)
```

{%note info%}
#### 为什么要用流式？

- **用户体验**：边生成边显示，首字延迟从「等 10 秒看一坨」变成「立刻看到字一个一个蹦出来」，体感快得多
- **可中途打断**：在前端发现回答跑偏时可以随时取消请求，省 token
- **长文本场景**：写小说、代码、长报告时，非流式需要等几十秒才一次性返回，体验差

把流式接到 FastAPI 里时，路由函数需要声明为 `async def` 并使用 `StreamingResponse` 把 chunk 逐个 yield 给客户端。本项目为保持入门难度使用的是非流式，留作进阶练习。
{%endnote%}

### 总结

完成这个项目的过程中，我把自己当成「既是模型提供方、又是 API 开发者、还是调用方」三种角色走了一遍，对大模型应用的整条链路有了非常直观的认识。简单复盘下学到的东西：

1. **本地大模型并不神秘**——`ollama run` 一条命令就能跑起来，原理和 Docker 拉镜像类似
2. **API Key + 额度管理**——这是几乎所有 LLM 服务（OpenAI / Anthropic / DeepSeek）的标配鉴权模式，本项目用 20 行代码就复刻了核心思路
3. **FastAPI 真的很省心**——类型注解既当文档又当校验，`/docs` 自动生成，开发体验远好于 Flask
4. **`.env` + `Depends`** 是 Python Web 项目里两个值得养成习惯的小工具——前者保护密钥，后者让鉴权逻辑干净复用

{%note info%}
#### 下一步可以做什么

- 把额度字典换成 SQLite / Redis，让服务重启后额度不丢
- 加上 `/chat` 接口支持多轮对话（保留 messages 上下文）
- 接入 RAG（参见下一篇 [RAG Python App](./RAG-Python-App)），让模型回答自己的笔记 / 文档
- 用 Docker 打包，部署到家里的小主机或 NAS 上，做成私人 LLM 服务
{%endnote%}

希望这篇文章能帮你少踩一些坑。如果对项目代码有疑问或建议，欢迎在 [GitHub Repo](https://github.com/Richard110206/LLM_API) 提 Issue 或 PR！

