---
title: RAG Python App
date: 2025-11-16 12:57:21
tags: [updating, Python, RAG]
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/RAG%20Python%20App.png?raw=true
category: Python
category_bar: true
description: This Production-Ready RAG Python app lets you deploy locally with ease. Try out RAG functionalities firsthand and enjoy a smooth experience!
---

## 项目背景

项目代码参考了 [Tech with Tim 的 Production-Grade RAG 教程](https://www.youtube.com/watch?v=AUQJ9eeP-Ls&t=4425s)，并在原版基础上做了一些本地化改造：

- 把 OpenAI 的嵌入模型换成 [SiliconFlow](https://siliconflow.cn) 上的 `BAAI/bge-m3`（国内可直连、免费额度充足）
- 把 OpenAI 的 LLM 换成 [DeepSeek](https://www.deepseek.com/) 的 `deepseek-chat`
- 配套调整了向量维度（1024）、prompt 模板等

改造后的代码已开源在 GitHub：[ProductionRAGPythonApp](https://github.com/Richard110206/ProductionRAGPythonApp)，欢迎 PR！

但对我个人来说，**跑起来只是起点，更重要的是借助这份代码完整搞懂 RAG 的核心思想**——从 PDF 怎么变成向量、向量怎么存进数据库、检索出来的内容怎么拼成 LLM 的提示词，到最终怎么打包成可交互的 Web 应用。这篇博客就是我整理出来的学习笔记。

项目的环境配置与启动方法请直接参考仓库 README，本篇主要聚焦**为什么这样写**和**每个库在干什么**。

## 环境配置：用 uv 管理 Python 项目

#### (1) 安装 uv

```bash
pip install uv
```

也可以用官方推荐的安装方式（无需先有 Python）：

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

#### (2) uv 是什么？为什么要用它？

{%note info%}
**uv 是什么？**

[uv](https://github.com/astral-sh/uv) 是 Rust 写的下一代 Python 包管理器，由 [Ruff](https://github.com/astral-sh/ruff) 同一团队出品。它可以理解为 **pip + virtualenv + pyenv + poetry 的"全家桶"替代品**，目标是把上面这一堆工具的所有功能用一个二进制实现，并且快上一个数量级（10~100 倍）。

简单来说：装它一个，你就不用再纠结"该用 pip 还是 poetry 还是 conda"了。
{%endnote%}

来看下主流工具的对比：

| 工具 | 速度 | 依赖解析 | 锁文件 | 虚拟环境 | Python 版本管理 | 项目管理 |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| `pip` | 慢 | 弱（无完整解析） | ❌ | ❌ | ❌ | ❌ |
| `pip-tools` | 慢 | 强 | ✅ | ❌ | ❌ | ❌ |
| `poetry` | 中 | 强 | ✅ | ✅ | ❌ | ✅ |
| `conda` | 慢 | 中 | 部分 | ✅ | ✅ | 部分 |
| **`uv`** | **极快** | **强** | **✅** | **✅** | **✅** | **✅** |

uv 的核心优势：

1. **快得离谱**：得益于 Rust + 全局缓存，第一次安装本项目的依赖大约 10 秒，之后几乎瞬时
2. **自带 Python 版本管理**：不再需要 `pyenv install 3.12`，`uv` 会按需自动下载
3. **一份 `pyproject.toml` + `uv.lock` 走天下**：跨机器、跨平台复现一致的环境

#### (3) 用 uv 初始化项目

```bash
# 在空目录下初始化（注意末尾的 "." 表示当前目录）
uv init .
```

执行后会在当前目录生成以下文件：

```
.
├── main.py            # 入口脚本（一个 hello world 示例）
├── .gitignore         # 自动生成的 Python 项目忽略规则
├── pyproject.toml     # 项目元信息 + 依赖声明（核心文件）
├── .python-version    # 锁定项目使用的 Python 版本
└── README.md          # 项目说明
```

逐个看一下它们的职责：

- **`pyproject.toml`**：项目的"身份证 + 货物清单"。声明项目名称、版本、Python 版本要求、第三方依赖。`uv add`、`uv sync`、甚至 `pip install .` 都会读这个文件
- **`.python-version`**：仅一行内容（如 `3.13`）。`uv` 进入目录时会自动切换到这个版本，相当于隐式的 `pyenv local`
- **`.gitignore`**：自动忽略 `.venv/`、`__pycache__/`、`.env` 等，省得手写
- **`uv.lock`**（首次 `uv sync` 后生成）：精确锁住**每个依赖（包括间接依赖）的具体版本和文件 hash**，是跨机器复现的"定海神针"

{%note warning%}
**`pyproject.toml` vs `uv.lock` 的区别（容易混淆）**

- `pyproject.toml`：你写的"愿望清单"，比如 `fastapi>=0.116.1`（"我要 0.116.1 或更新的"）
- `uv.lock`：uv 实际安装的"购物小票"，比如 `fastapi==0.116.3`（"我这台机器上最终装的是 0.116.3"）

`pyproject.toml` 是给人看的、可宽可窄；`uv.lock` 是给机器看的、必须精确。**两个文件都应该提交进 git**——前者告诉协作者"项目需要什么"，后者保证"我们装的东西完全一样"。
{%endnote%}

#### (4) 用 uv 添加依赖

```bash
uv add fastapi llama-index-core llama-index-readers-file \
       python-dotenv qdrant-client uvicorn streamlit openai inngest
```

`uv add` 会做三件事：

1. 把这些包**追加到 `pyproject.toml` 的 `dependencies` 列表**
2. 解析依赖树、下载并安装到 `.venv/`（如果还没有虚拟环境就自动创建一个）
3. 更新 `uv.lock`，记录精确版本

最终的 `pyproject.toml` 看起来像这样：

```toml
[project]
name = "ragproductionapp"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
requires-python = ">=3.13"
dependencies = [
    "fastapi>=0.116.1",
    "inngest>=0.5.6",
    "llama-index-core>=0.14.0",
    "llama-index-readers-file>=0.5.4",
    "openai>=1.107.0",
    "python-dotenv>=1.1.1",
    "qdrant-client>=1.15.1",
    "streamlit>=1.49.1",
    "uvicorn>=0.35.0",
]
```

#### (5) uv 的虚拟环境管理

虚拟环境（virtual environment）是 Python 的"项目级沙盒"——每个项目有独立的 `site-packages`，A 项目用 `numpy 1.x`、B 项目用 `numpy 2.x` 互不干扰。这是 Python 工程化的基本盘。

uv 创建和管理虚拟环境的几种方式：

```bash
# 方式 1：sync（推荐）
# 读取 pyproject.toml + uv.lock，自动创建 .venv 并安装全部依赖
# 这是从 github 克隆项目后的"第一步"
uv sync

# 方式 2：手动创建虚拟环境
uv venv                  # 创建 .venv/（默认在当前目录）
uv venv --python 3.12    # 指定 Python 版本（uv 会自动下载 3.12）

# 激活虚拟环境（激活后 python/pip 都指向 .venv）
source .venv/bin/activate    # Linux / macOS
.venv\Scripts\activate       # Windows (Git Bash / PowerShell)
# 退出：deactivate
```

{%fold into@`uv run` 和 "激活虚拟环境" 该用哪个？%}
两种方式都能让命令在虚拟环境内执行，但有微妙差别：

```bash
# 方式 A：先激活，再直接跑命令
source .venv/bin/activate
python main.py              # 此时 python 是 .venv 里的
streamlit run app.py

# 方式 B：用 uv run 一次性触发（不用先激活）
uv run python main.py
uv run streamlit run app.py
```

**推荐用方式 B**，原因：

1. **不需要记得 activate**：少一个心智负担
2. **强制环境一致**：`uv run` 会先检查 `.venv` 是否和 `uv.lock` 同步，不同步会自动 `uv sync`
3. **CI / 部署友好**：脚本里直接写 `uv run xxx`，跨机器行为一致

激活虚拟环境更适合需要"长时间泡在 shell 里调试"的场景，比如反复 `python -i` 交互。
{%endfold%}

#### (6) 常用 uv 命令速查

```bash
uv init .                  # 在当前目录初始化项目
uv add <pkg>               # 添加依赖（自动写入 pyproject.toml + 安装）
uv add --dev <pkg>         # 添加开发依赖（pytest、ruff 等）
uv remove <pkg>            # 移除依赖
uv sync                    # 根据 pyproject.toml + uv.lock 同步环境
uv lock                    # 只更新 lock 文件，不实际安装
uv run <cmd>               # 在项目虚拟环境中执行命令（推荐方式）
uv venv                    # 创建 .venv 虚拟环境
uv pip list                # 兼容 pip 风格：列出已安装的包
uv tree                    # 可视化依赖树
uv python install 3.12     # 安装指定 Python 版本
uv python list             # 列出可用 Python 版本
```

## 启动项目所需的服务

本项目依赖 **4 个独立运行的服务**，启动顺序很重要（后面的服务依赖前面的）：

| 服务 | 端口 | 作用 | 启动方式 |
|:--|:--|:--|:--|
| **Qdrant** | 6333 | 向量数据库，存 chunk 的向量 | Docker |
| **FastAPI** | 8000 | 后端 API + 挂载 Inngest 函数 | `uv run uvicorn main:app` |
| **Inngest** | 8288 | 工作流引擎，调度异步任务 | `npx inngest-cli` |
| **Streamlit** | 8501 | 前端 UI，用户交互界面 | `uv run streamlit run` |

#### (1) 启动 Qdrant 向量数据库

```bash
# macOS / Linux
docker run -d --name qdrantRagDb \
  -p 6333:6333 \
  -v "./qdrant_storage:/qdrant/storage" \
  qdrant/qdrant

# Windows (PowerShell / Git Bash) 必须用 $(pwd)
docker run -d --name qdrantRagDb \
  -p 6333:6333 \
  -v "$(pwd)/qdrant_storage:/qdrant/storage" \
  qdrant/qdrant
```

{%note warning%}
**Windows 用户注意**：路径必须用 `"$(pwd)/qdrant_storage"`，不能用 `"./qdrant_storage"`。Docker Desktop 在 Windows 上对相对路径的解析和 Linux 不同，`$(pwd)` 会展开成当前目录的绝对路径，避免歧义。

启动前请先打开 **Docker Desktop**（从开始菜单启动，等右下角图标变绿即可）。
{%endnote%}

#### (2) 启动 FastAPI 后端

```bash
uv run uvicorn main:app
```

成功启动会看到：

```
INFO:     Started server process [20305]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
```

- `main:app` 的含义：从 `main.py` 文件中读取名为 `app` 的对象（即 `FastAPI()` 实例）
- 开发时建议加 `--reload`：`uv run uvicorn main:app --reload`，修改代码自动重启

#### (3) 启动 Inngest dev server

Inngest 负责调度"长任务"（PDF 入库、问答生成），需要单独起一个 dev server：

```bash
npx inngest-cli@latest dev -u http://127.0.0.1:8000/api/inngest --no-discovery
```

参数解释：

- `npx`：临时下载并执行 npm 包，不用全局安装
- `-u http://127.0.0.1:8000/api/inngest`：告诉 Inngest 去这个地址"拉取"我们注册的函数（就是 FastAPI 的端点）
- `--no-discovery`：跳过自动发现，只用我们显式指定的 URL

启动后控制台会显示：

```
Inngest Dev Server online at 0.0.0.0:8288, visible at the following URLs:
 - http://127.0.0.1:8288 (http://localhost:8288)
```

浏览器打开 `http://localhost:8288/runs` 就是 Inngest 的可视化控制台——每次 PDF 入库或问答的执行记录都在这里，**这是排查问题的第一现场**。

#### (4) 启动 Streamlit 前端

```bash
uv run streamlit run streamlit_app.py
```

浏览器会自动打开 `http://localhost:8501`，这就是我们和 RAG 系统对话的入口。

## RAG 基本原理与代码详解

在学习代码之前，我们先建立对 **RAG** 的整体认知。RAG 全称 **Retrieval-Augmented Generation**，即"**检索增强生成**"，是构建个人/企业知识库问答系统的核心技术。

### 为什么需要 RAG？

当前主流大模型（ChatGPT、Gemini、DeepSeek、Claude 等）都是**通用型**的——它们在海量公开语料上预训练，但**对你的私有数据一无所知**。比如：

- "学校南门每晚几点关门？"
- "矿大宿舍的报修电话是多少？"
- "公司今年的 Q3 销售目标完成率？"

通用模型要么胡编（幻觉），要么直接说"不知道"。

{%fold into@RAG 相较于"直接把文件传给大模型"的优势？%}
ChatGPT、Kimi、DeepSeek 现在都支持上传文件直接问答，看起来 RAG 似乎"多余"。但实际上，RAG 在以下场景更有优势：

1. **身份的转变**：从"使用者"变为"创造者"。你可以把 RAG 嵌入自己的产品，做成面向特定人群的 AI 助手
2. **解决幻觉问题**：通过精准控制检索结果 + 要求引用来源，可以构建可信的 AI 应用，这是企业级场景的刚需
3. **应对海量文档**：当知识库包含**成千上万**份文档时（远超模型上下文窗口），文件上传功能根本无法工作，必须靠 RAG 的"先检索再生成"模式
4. **数据隐私**：敏感数据可以保留在本地向量库，每次只把相关 chunk 喂给模型，而不是整份文档上传
5. **成本控制**：RAG 每次只发送 Top-K 个 chunk（几千 token），而上传整份 PDF 可能是几十万 token——长期使用成本天差地别
6. **技术集成的核心**：RAG 是把向量数据库、嵌入模型、LLM 这些 AI 核心组件串联起来的"胶水"。学懂 RAG，等于打通了现代 AI 应用开发的核心技术栈。
{%endfold%}

RAG 的工作流程分为三个阶段：**索引阶段**（提前把文档处理成可检索的形式）→ **检索阶段**（用户提问时找出最相关的内容）→ **生成阶段**（把找到的内容交给 LLM 作答）。下面按这三个阶段讲解原理，并把对应的项目代码直接贴在原理下面——**原理讲到哪，代码跟到哪**，省去在"原理"和"代码"两章之间来回翻的麻烦。

{%note info%}
**贯穿全项目的数据类型（`custom_types.py`）**

在进入三个阶段之前，先认识贯穿全项目的几个 Pydantic 数据模型——它们是各阶段之间传递数据的"容器"：

```python
import pydantic

# 入库步骤之间传递：分块后的文本 + 源文件标识
class RAGChunkAndSrc(pydantic.BaseModel):
    chunks: list[str]
    source_id: str = None

# 入库完成后的返回：实际写入了多少条向量
class RAGUpsertResult(pydantic.BaseModel):
    ingested: int

# 检索步骤的返回：找到的上下文 + 涉及的文件列表
class RAGSearchResult(pydantic.BaseModel):
    contexts: list[str]
    sources: list[str]

# 最终返回给用户的完整结果
class RAQQueryResult(pydantic.BaseModel):
    answer: str
    sources: list[str]
    num_contexts: int
```

[Pydantic](https://docs.pydantic.dev/) 是 Python 生态最流行的数据验证库，相对于原生 `dataclass` 有几个优势：

- **运行时类型校验**：传错类型（比如把字符串塞进 `list[str]`）会立刻报错，而不是等到运行一半才崩
- **自动序列化**：`.model_dump()` 转 dict、`.model_dump_json()` 转 JSON，对接 API 极方便
- **Inngest 集成**：本项目里 `PydanticSerializer()` 让 Inngest 步骤之间可以传递这些对象
{%endnote%}

### (一) 索引阶段（Ingestion）：把 PDF 变成可检索的向量

在用户提问**之前**，需要先把文档处理成"方便快速查找"的形式。索引阶段是一条四步流水线：**加载 → 分块 → 向量化 → 入库**，对应的核心代码是 `data_loader.py`（前三步）和 `vector_db.py` 的 `upsert`（第四步）。

#### (1) 原理：四步流水线

1. **加载数据**：读取 PDF、Word、TXT、HTML、数据库记录等格式的文档
2. **分块（Chunking）**：把长文档切成更小、语义完整的"文本块"。切太大检索精度差，切太小上下文丢失
3. **向量化（Embedding）**：用嵌入模型把每个文本块转换成一串数字（向量）。**语义相近的文本，向量在数学空间中距离也更近**——这是 RAG 的数学基础
4. **入库（Upsert）**：把向量 + 原文 + 元数据（文件名等）一起写入向量数据库

#### (2) 代码：`data_loader.py` 的加载与分块

```python
from openai import OpenAI                                       # 官方 openai 库（兼容国内服务）
from llama_index.readers.file import PDFReader                  # PDF 解析器
from llama_index.core.node_parser import SentenceSplitter       # 文本分块器
from dotenv import load_dotenv
import os

# 把 .env 文件里的变量加载到 os.environ
load_dotenv()

# 初始化 OpenAI 兼容客户端（这里实际指向 SiliconFlow）
client = OpenAI(
    base_url=os.getenv("EMBEDDING_BASE_URL"),                   # 例如 https://api.siliconflow.cn/v1
    api_key=os.getenv("EMBEDDING_API_KEY")
)

EMBED_MODEL = os.getenv("EMBED_MODEL")                          # 例如 BAAI/bge-m3
EMBED_DIM = 1024                                                # 必须与所选模型输出维度一致

# 创建分块器：每块约 1000 token，相邻块重叠 200 token
splitter = SentenceSplitter(chunk_size=1000, chunk_overlap=200)


def load_and_chunk_pdf(path: str):
    """读取 PDF 并切分成文本块"""
    # PDFReader 把每页解析成 Document 对象（.text 属性是页面文本）
    docs = PDFReader().load_data(file=path)
    # 过滤掉空文本页（避免空 chunk 浪费 embedding 配额）
    texts = [d.text for d in docs if getattr(d, "text", None)]

    # 对每一页的文本调用 splitter 切分，汇总所有 chunk
    chunks = []
    for t in texts:
        chunks.extend(splitter.split_text(t))
    return chunks
```

对应原理的第 1、2 步：`PDFReader().load_data()` 完成加载，`SentenceSplitter` 完成分块。

**`SentenceSplitter` 的两个关键参数**：

- **`chunk_size=1000`**：每个文本块约 1000 个 token（≈ 750 个英文单词 / ≈ 1500 个汉字）。这是经过实践验证的"甜点值"——太短会让语义碎片化，太长会引入无关噪声、检索精度下降
- **`chunk_overlap=200`**：相邻块之间**重叠 200 token**，避免关键信息被切到块边界而丢失上下文

{%fold into@为什么不直接按字符切分？%}
按字符（比如每 1000 字一刀）会有两个致命问题：

1. **语义断裂**：一句话可能从中间被截断，检索出来的 chunk 上下文不完整，LLM 看不懂
2. **指代丢失**：例如 "它" "该方案" 这类代词的指代对象可能在另一个 chunk 里，单独看一个 chunk 等于没看

`SentenceSplitter` 的策略是：

- 优先**按句子边界**切分（找 `.`、`。`、`!`、`?` 等终结符）
- 再在 token 数上聚合到接近 `chunk_size`
- 最后通过 `chunk_overlap` 把每块的尾部"借"给下一块的头部

这样最大程度保留了语义完整性。
{%endfold%}

#### (3) 代码：`embed_texts` 向量化

对应原理的第 3 步——把文本块批量转换成向量：

```python
def embed_texts(texts: list[str]) -> list[list[float]]:
    """把一批文本批量转成向量"""
    response = client.embeddings.create(
        model=EMBED_MODEL,
        input=texts,                                           # 一次性传入整个 list（关键优化）
    )
    # response.data 是按 input 顺序对应的 Embedding 对象列表
    return [item.embedding for item in response.data]
```

几个关键点：

- **批量调用**：这里**一次性传入整个 list**，比循环调用 `embed_texts(chunk)` 快得多——前者只走一次网络往返，后者要 N 次。对于 100 页的 PDF（约 200 个 chunk），这个差异可能是 **30 秒 vs 3 分钟**。不过要注意 API 对单次请求的 token 数有上限（SiliconFlow 一般是 500K tokens/请求），超大文档需要自己分批
- **"伪 OpenAI"用法**：用的是官方 `openai` 库，但传入的是 SiliconFlow 的 `base_url` 和 key——这是因为 **SiliconFlow 兼容了 OpenAI 的接口规范**，代码可以零改动迁移。同理，DeepSeek、Moonshot、智谱、零一万物等国内主流服务也都兼容此协议。**学会一套 OpenAI SDK 用法，等于学会了所有国内主流大模型 API**
- **`EMBED_DIM = 1024` 必须与模型严格匹配**，详见下面的警告

{%note warning%}
**新手最容易踩的坑**：换 embedding 模型时只改了 `EMBED_MODEL` 没改 `EMBED_DIM`。

- 如果换成 OpenAI 的 `text-embedding-3-small`（1536 维），却忘了改这里的 `1024`
- Qdrant 在创建 collection 时虽然不会立即报错（它不知道实际向量多长）
- 但第一次写入向量时会因为**维度不匹配**直接报错

更麻烦的是：**一旦 collection 创建成功，维度就锁死了**。要换维度必须删掉 collection 重建。

常用模型的维度速查：

| 模型 | 维度 |
|:--|:--:|
| BAAI/bge-m3 | 1024 |
| BAAI/bge-large-zh-v1.5 | 1024 |
| OpenAI text-embedding-3-small | 1536 |
| OpenAI text-embedding-3-large | 3072 |
| Cohere embed-multilingual-v3 | 1024 |
{%endnote%}

#### (4) 代码：`vector_db.py` 的 `upsert` 入库

对应原理的第 4 步——把向量 + 原文 + 元数据写入 Qdrant。`vector_db.py` 封装了与 [Qdrant](https://qdrant.tech/) 向量数据库的交互，是一个极简的 DAO（Data Access Object）层，只暴露 `upsert`（写入）和 `search`（检索）两个方法：

```python
from qdrant_client import QdrantClient
from qdrant_client.models import VectorParams, Distance, PointStruct


class QdrantStorage:
    """Qdrant 向量数据库的简易封装"""

    def __init__(self, url="http://localhost:6333", collection="docs", dim=1024):
        # 连接到 Qdrant 服务（我们用 Docker 跑在本机 6333 端口）
        self.client = QdrantClient(url=url, timeout=30)
        self.collection = collection

        # 懒加载：首次使用时检查 collection 是否存在，不存在就创建
        if not self.client.collection_exists(self.collection):
            self.client.create_collection(
                collection_name=self.collection,
                vectors_config=VectorParams(
                    size=dim,                                # 向量维度（必须与 embedding 模型一致）
                    distance=Distance.COSINE                 # 距离度量（详见下文）
                ),
            )

    def upsert(self, ids, vectors, payloads):
        """批量写入向量"""
        # 把三个并行 list 组装成 Qdrant 的 PointStruct 对象
        points = [
            PointStruct(id=ids[i], vector=vectors[i], payload=payloads[i])
            for i in range(len(ids))
        ]
        # upsert = update + insert：ID 存在就更新，不存在就插入
        self.client.upsert(self.collection, points=points)
```

**Qdrant 的数据组织**：层级是 `Collection → Point → Vector + Payload`，可以类比关系数据库：

| Qdrant 概念 | 关系数据库类比 | 本项目里是什么 |
|:--|:--|:--|
| **Collection** | 表（Table） | `docs`（所有 PDF 的 chunk 都存这一张"表"） |
| **Point** | 行（Row） | 一个文本块 |
| **Vector** | 一个特殊的高维列 | 1024 维浮点数 |
| **Payload** | 其他字段 | `{"source": "report.pdf", "text": "..."}` |
| **ID** | 主键 | `uuid5` 生成的确定性 UUID |

`__init__` 中的 `collection_exists` 检查 + `create_collection` 是典型的**懒加载初始化**——首次写入时自动建表，避免手动 DDL 操作。

**距离度量为什么选 `Distance.COSINE`**：Qdrant 支持三种距离度量：

| 度量 | 公式 | 含义 | 适用场景 |
|:--|:--|:--|:--|
| `COSINE` | 1 - (a·b) / (\|a\|·\|b\|) | 余弦相似度（**忽略向量长度**） | **文本语义检索（首选）** |
| `DOT` | -a·b | 负点积（受向量长度影响） | 已归一化的向量 |
| `EUCLID` | ‖a-b‖ | 欧氏距离（几何距离） | 图像特征、声纹 |

文本向量化后，我们关心的是"**方向是否一致**"（语义相似），而不是"**模长是否接近**"（向量长度往往受文本长度影响，无关语义）。所以余弦距离是文本检索的事实标准。

{%fold into@三种距离的本质区别（数学直觉）%}
假设有两个向量：

- A = [1, 0]（"猫"）
- B = [2, 0]（"猫猫猫"，重复三次但语义没变）
- C = [0, 1]（"狗"）

直觉上：A 和 B 应该"非常相似"（都讲猫），A 和 C 应该"不相似"（猫 vs 狗）。

- **余弦距离**：A vs B = 0（完全重合），A vs C = 1（正交）✅ 符合直觉
- **欧氏距离**：A vs B = 1，A vs C = √2 ≈ 1.41 ❌ B 因为"长度更长"被推远了
- **点积**：A·B = 2，A·C = 0 ❌ 同样受长度干扰

文本场景下，"猫"和"猫猫猫"应该被认为语义相同——所以余弦距离胜出。
{%endfold%}

#### (5) 代码：`main.py` 的入库编排 `rag_ingest_pdf`

上面三段代码是"零件"，还需要一个"总装车间"把它们串起来。`main.py` 是整个 RAG 应用的"指挥中心"——它把 FastAPI（Web 框架）与 [Inngest](https://www.inngest.com/)（无服务器工作流引擎）结合，把 **PDF 入库**与**问答检索**这两个耗时任务封装为可观测、可重试、可限流的异步函数。

{%note info%}
**为什么需要 Inngest？**

PDF 解析、分块、向量化、写库是一个**可能耗时几十秒甚至几分钟**的长任务。如果直接放在 HTTP 请求里同步处理：

- 前端 HTTP 客户端会先超时
- 一旦中途失败（比如网络抖动），整个流程要重来
- 多用户同时上传时无法排队

Inngest 通过"**事件触发 + 步骤函数**"的模型解决了这些问题：

- **事件驱动**：业务代码只 `send` 一个事件，Inngest 负责调度
- **步骤化（step）**：每个步骤独立持久化，失败时**只重试失败的那一步**
- **可观测**：在 `localhost:8288/runs` 控制台可以看到每一步的状态和输出
- **限流**：`throttle` + `rate_limit` 防止恶意刷接口
{%endnote%}

先是全局初始化部分：

```python
import logging
from fastapi import FastAPI
import inngest
import inngest.fast_api
from inngest.experimental import ai
from dotenv import load_dotenv
import uuid
import os
import datetime

# 从同目录的其他文件导入业务函数和数据类型
from data_loader import load_and_chunk_pdf, embed_texts
from vector_db import QdrantStorage
from custom_types import RAQQueryResult, RAGSearchResult, RAGUpsertResult, RAGChunkAndSrc

# 加载 .env 文件中的环境变量（API Key、Base URL 等）
load_dotenv()

# 创建 Inngest 客户端，这是与 Inngest dev server 通信的"信使"
inngest_client = inngest.Inngest(
    app_id="rag_app",                                          # 应用唯一标识，前端必须用同样的 ID
    logger=logging.getLogger("uvicorn"),                       # 复用 uvicorn 的日志器
    is_production=False,                                       # 开发模式，连接本地 dev server
    api_base_url="http://localhost:8288",                      # Inngest dev server 地址
    serializer=inngest.PydanticSerializer()                    # 让步骤之间可以传递 Pydantic 模型
)
```

然后是入库函数 `rag_ingest_pdf`，它订阅 `rag/ingest_pdf` 事件，由前端上传 PDF 后触发。注意它内部的两步正好对应本节的原理：步骤 1 对应"加载 + 分块"，步骤 2 对应"向量化 + 入库"：

```python
@inngest_client.create_function(
    fn_id="RAG: Ingest PDF",                                   # 函数唯一 ID（控制台里显示用）
    trigger=inngest.TriggerEvent(event="rag/ingest_pdf"),      # 监听这个事件名
    # 双重限流，下面详述
    throttle=inngest.Throttle(
        limit=2,
        period=datetime.timedelta(minutes=1)
    ),
    rate_limit=inngest.RateLimit(
        limit=1,
        period=datetime.timedelta(hours=4),
        key="event.data.source_id",                            # 按"文件名"维度限流
    ),
)
async def rag_ingest_pdf(ctx: inngest.Context):
    # —— 步骤 1：读取 PDF 并分块 ——（对应原理第 1、2 步）
    def _load(ctx):
        pdf_path = ctx.event.data["pdf_path"]                  # 从事件 payload 取 PDF 路径
        source_id = ctx.event.data.get("source_id", pdf_path)  # 默认用文件路径作为 source_id
        chunks = load_and_chunk_pdf(pdf_path)                  # 调用 data_loader 解析 + 分块
        return RAGChunkAndSrc(chunks=chunks, source_id=source_id)

    # —— 步骤 2：向量化 + 写入 Qdrant ——（对应原理第 3、4 步）
    def _upsert(chunks_and_src):
        chunks = chunks_and_src.chunks
        source_id = chunks_and_src.source_id
        vecs = embed_texts(chunks)                             # 批量 embedding（一次 API 调用）

        # 用 uuid5 生成"确定性 ID"：相同 source_id + 相同索引 → 相同 UUID
        # 这样重复入库时是"覆盖"而不是"重复插入"
        ids = [str(uuid.uuid5(uuid.NAMESPACE_URL, f"{source_id}:{i}"))
               for i in range(len(chunks))]

        # 每个 chunk 的元数据：source 是文件名，text 是原文（检索时要取出来给 LLM）
        payloads = [{"source": source_id, "text": chunks[i]}
                    for i in range(len(chunks))]

        QdrantStorage().upsert(ids, vecs, payloads)            # 写入向量数据库
        return RAGUpsertResult(ingested=len(chunks))

    # 用 ctx.step.run 把上面两个函数注册成"Inngest 步骤"
    # 失败时只重试当前步骤，不会重做前面的步骤
    chunks_and_src = await ctx.step.run(
        "load-and-chunk",
        lambda: _load(ctx),
        output_type=RAGChunkAndSrc                             # 声明输出类型，便于序列化
    )
    ingested = await ctx.step.run(
        "embed-and-upsert",
        lambda: _upsert(chunks_and_src),
        output_type=RAGUpsertResult
    )
    return ingested.model_dump()                               # 返回 dict 给调用方
```

两个限流策略协同工作：

- **`throttle`**：全局维度，**每分钟最多触发 2 次**（防止短时间刷量）
- **`rate_limit`**：按 `source_id`（即文件名）维度，**每 4 小时同一文件最多入库 1 次**（避免重复 embedding 烧 API 额度）

{%note warning%}
**关于 ID 生成的细节**

这里用了 `uuid5`（基于命名空间 + 字符串的**确定性** UUID），而不是 `uuid4`（随机）：

- `uuid4()`：每次调用都生成新的随机 ID，重复入库会**产生重复向量**
- `uuid5(NAMESPACE, "report.pdf:0")`：相同输入永远得到相同 ID，触发 Qdrant 的**幂等 upsert**（同 ID 覆盖）

这个细节在生产环境非常重要——没有它，用户重传同一份文件会让数据库膨胀好几倍。
{%endnote%}

### (二) 检索阶段（Retrieval）：找出最相关的 K 个 chunk

用户提问时，系统需要从数据库中找出**最相关的 K 个 chunk**：

1. **查询向量化**：用**与索引阶段相同的**嵌入模型，把用户问题也变成向量（注意：必须用同一个模型，否则两个向量不在同一个空间）
2. **相似度搜索**：在向量数据库中，计算查询向量与所有 chunk 向量的距离（通常用余弦相似度），找出最近的几个
3. **返回 Top-K**：取出最相关的 K 个 chunk（K 一般取 3~5），作为回答的依据

#### (1) 代码：`main.py` 中的检索步骤 `_search`

检索阶段的"总调度"在 `main.py` 的 `rag_query_pdf_ai` 函数里（完整代码见下一节），短短几行完成了检索全流程：

```python
    # —— 步骤 1：检索相关 chunk ——
    def _search(question, top_k=5):
        # 用同一个 embedding 模型把问题变成向量
        query_vec = embed_texts([question])[0]
        store = QdrantStorage()
        found = store.search(query_vec, top_k)                 # 返回 {"contexts": [...], "sources": [...]}
        return RAGSearchResult(contexts=found["contexts"], sources=found["sources"])
```

对应原理的三步：`embed_texts([question])` 用**与入库时相同的模型**把问题向量化（原理第 1 步）；`store.search(...)` 完成相似度搜索（原理第 2 步）；`top_k` 参数控制取回几个（原理第 3 步）。

#### (2) 代码：`vector_db.py` 的 `search` 方法

检索的底层实现在 `QdrantStorage.search`——把查询向量送进 Qdrant，取回最相似的 Top-K 个 chunk：

```python
    def search(self, query_vector, top_k: int = 5):
        """相似度检索"""
        results = self.client.search(
            collection_name=self.collection,
            query_vector=query_vector,                        # 查询向量（已经 embedding 过的问题）
            with_payload=True,                                # 同时返回 payload（含原文）
            limit=top_k                                       # 只取前 top_k 个最相似的
        )
        contexts = []                                         # 收集原文（要拼到 prompt 里）
        sources = set()                                       # 收集文件名（用 set 自动去重）

        for r in results:
            payload = getattr(r, "payload", None) or {}
            text = payload.get("text", "")
            source = payload.get("source", "")
            if text:
                contexts.append(text)
                sources.add(source)

        return {"contexts": contexts, "sources": list(sources)}
```

几个细节：

- **`with_payload=True`**：检索时不只要"排在第几"，还要把 payload（chunk 原文 + 文件名）一起带回来——原文要拼进 prompt，文件名要作为引用来源展示
- **`limit=top_k`**：Qdrant 内部按余弦距离排序后只返回前 K 个，避免全量传输

#### (3) `search` 中的去重技巧

```python
sources = set()
for r in results:
    ...
    sources.add(source)
```

Top-K 检索返回的 K 个 chunk 可能**全部来自同一个文件**（比如只上传了一份 PDF 时）。用 `set()` 对 `source` 去重，最终只返回涉及的**文件列表**——这就是为什么前端能展示"答案引用自哪些 PDF"。

#### (4) 为什么不用 llama-index 的高层封装？

{%fold into@为什么不用 llama-index 的 VectorStoreIndex 一行搞定？%}
直接用 `llama_index.VectorStoreIndex` 当然更"省事"：

```python
# 用高层封装的"魔法版" RAG
index = VectorStoreIndex.from_documents(documents)
query_engine = index.as_query_engine()
answer = query_engine.query("宿舍报修电话是多少？")
```

三行代码就能跑。但本项目故意选择**手写底层的 Qdrant 调用**，目的是让学习者清楚地看到：

1. 每个 chunk 的 ID、向量、payload 是如何对应的
2. `top_k`、`distance` 等参数对检索结果的实际影响
3. 哪些字段最终被拼进 LLM 的 prompt

理解了这一层，再用上层框架时才不会被"魔法"困住——出了问题知道从哪查。这就是"先学原理、再用工具"的思路。
{%endfold%}

### (三) 生成阶段（Generation）：让 LLM 开卷答题

把检索到的 chunk 拼进 prompt，让 LLM 基于这些"开卷资料"生成回答：

1. **拼接提示词**：把检索到的 chunks 按固定模板拼成 context，加上 system 指令（"只基于 context 回答"）和用户问题
2. **调用 LLM**：把整个 prompt 发给大模型，让它"开卷答题"
3. **返回答案**：LLM 的回答返回给用户，同时附上引用的源文件（sources）

#### (1) 代码：`main.py` 的问答函数 `rag_query_pdf_ai`

这个函数订阅 `rag/query_pdf_ai` 事件，把检索阶段和生成阶段串成一条链：

```python
@inngest_client.create_function(
    fn_id="RAG: Query PDF",
    trigger=inngest.TriggerEvent(event="rag/query_pdf_ai")
)
async def rag_query_pdf_ai(ctx: inngest.Context):
    # —— 步骤 1：检索相关 chunk ——（检索阶段，上一节已详解）
    def _search(question, top_k=5):
        # 用同一个 embedding 模型把问题变成向量
        query_vec = embed_texts([question])[0]
        store = QdrantStorage()
        found = store.search(query_vec, top_k)                 # 返回 {"contexts": [...], "sources": [...]}
        return RAGSearchResult(contexts=found["contexts"], sources=found["sources"])

    # 从事件 payload 取出问题与 top_k 参数
    question = ctx.event.data["question"]
    top_k = int(ctx.event.data.get("top_k", 5))

    found = await ctx.step.run(
        "embed-and-search",
        lambda: _search(question, top_k),
        output_type=RAGSearchResult
    )

    # —— 步骤 2：拼接 Prompt ——（对应原理第 1 步）
    # 把检索到的 chunks 拼成项目符号列表，方便 LLM 阅读引用
    context_block = "\n\n".join(f"- {c}" for c in found.contexts)
    user_content = (
        "Use the following context to answer the question.\n\n"
        f"Context:\n{context_block}\n\n"
        f"Question: {question}\n"
        "Answer concisely using the context above."            # 明确要求"只用 context 回答"
    )

    # —— 步骤 3：调用 LLM 生成答案 ——（对应原理第 2、3 步）
    # 用 OpenAI 兼容 adapter，可以无缝接入 DeepSeek、Moonshot 等国内服务
    adapter = ai.openai.Adapter(
        auth_key=os.getenv("LLM_API_KEY"),
        base_url=os.getenv("LLM_BASE_URL"),                    # 例如 https://api.deepseek.com/v1
        model=os.getenv("LLM_MODEL")                           # 例如 deepseek-chat
    )

    res = await ctx.step.ai.infer(                             # Inngest 内置的 LLM 调用步骤
        "llm-answer",
        adapter=adapter,
        body={
            "max_tokens": 1024,                                # 限制回答长度，省钱
            "temperature": 0.2,                                # 低温 → 回答更"贴合上下文"，少自由发挥
            "messages": [
                {"role": "system",
                 "content": "You answer questions using only the provided context."},
                {"role": "user", "content": user_content}
            ]
        }
    )

    # 从 OpenAI 格式的响应里取出文本（choices[0].message.content 是固定结构）
    answer = res["choices"][0]["message"]["content"].strip()
    return {"answer": answer, "sources": found.sources, "num_contexts": len(found.contexts)}
```

#### (2) 生成阶段的关键工程细节

1. **Prompt 模板**：用 `"\n\n".join(f"- {c}" ...)` 把 chunks 拼成项目符号列表，并明确要求"Answer concisely using the context above"——这是抑制 LLM 幻觉的关键
2. **`temperature=0.2`**：低温采样让回答更"贴合上下文"，减少自由发挥（写诗、创作才需要 `temperature > 0.7`）
3. **`ctx.step.ai.infer`**：Inngest 内置的 LLM 调用步骤，可以像普通 step 一样被追踪、重试、查看 token 用量
4. **`ai.openai.Adapter`**：通过兼容 OpenAI 协议的 adapter，可以无缝接入 DeepSeek、SiliconFlow、Moonshot 等国内服务，**业务代码零改动**

{%note info%}
**`top_k` 的取值建议**

`top_k` 决定从向量数据库**检索多少个 chunk 喂给 LLM**：

- `top_k=3~5`：适合**事实型问答**（"X 的定义是什么？"），context 干扰少、token 省钱
- `top_k=10+`：适合**对比型 / 综述型问答**（"A、B、C 三种方案的差异？"），需要更多上下文综合

但要注意：`top_k` 越大，prompt 越长，**信息淹没**和**token 成本**都会上升，并不总是越准。新手建议从 5 开始试。
{%endnote%}

#### (3) 代码：FastAPI 挂载

后端的最后一步，把两个 Inngest 函数注册到 FastAPI：

```python
app = FastAPI()

# 把 Inngest 函数注册到 FastAPI 的 /api/inngest 端点
# Inngest dev server 会主动轮询这个端点，拉取待执行的任务
inngest.fast_api.serve(app, inngest_client, [rag_ingest_pdf, rag_query_pdf_ai])
```

这两行就把两个 Inngest 函数挂载到了 FastAPI 的 `/api/inngest` 路由，整个后端的"骨架"就立起来了。

### (四) 前端 `streamlit_app.py`：用户交互界面

[Streamlit](https://streamlit.io/) 是 Python 的"Web UI 速成框架"，**几十行代码就能搭出可交互的 Web 界面**，完全不用写 HTML/CSS/JS。本项目用它实现了 PDF 上传和问答两个核心交互——前者触发索引阶段，后者触发检索 + 生成阶段。

#### (1) 初始化与 Inngest 客户端

```python
import asyncio
from pathlib import Path
import time

import streamlit as st
import inngest
from dotenv import load_dotenv
import os
import requests
import json

load_dotenv()

# 配置 Streamlit 页面（标题、图标、布局）
st.set_page_config(page_title="RAG Ingest PDF", page_icon="📄", layout="centered")


# @st.cache_resource 让这个对象"只创建一次"并缓存
# 避免每次 Streamlit 重跑（每次交互都会重跑整个脚本）都重建 Inngest 客户端
@st.cache_resource
def get_inngest_client() -> inngest.Inngest:
    return inngest.Inngest(app_id="rag_app", is_production=False)
```

{%note info%}
**Streamlit 的执行模型（重要）**

Streamlit 的脚本有个反直觉的特性：**每次用户交互（点按钮、输入文字、上传文件）都会从头到尾重跑一遍整个脚本**。

这就是为什么 `@st.cache_resource` 这么重要——它让 Inngest 客户端、数据库连接等"昂贵对象"只创建一次，后续重跑直接复用缓存。不加的话，每点一次按钮就重建一次连接，很快就会资源耗尽。
{%endnote%}

#### (2) PDF 上传与事件触发（触发索引阶段）

```python
def save_uploaded_pdf(file) -> Path:
    """把 Streamlit 上传的文件保存到本地 uploads/ 目录"""
    uploads_dir = Path("uploads")
    uploads_dir.mkdir(parents=True, exist_ok=True)             # 目录不存在就创建
    file_path = uploads_dir / file.name
    file_bytes = file.getbuffer()                              # 取出文件的二进制内容
    file_path.write_bytes(file_bytes)
    return file_path


async def send_rag_ingest_event(pdf_path: Path) -> None:
    """发送 rag/ingest_pdf 事件给 Inngest"""
    client = get_inngest_client()
    await client.send(
        inngest.Event(
            name="rag/ingest_pdf",
            data={
                "pdf_path": str(pdf_path.resolve()),          # 传绝对路径
                "source_id": pdf_path.name,                   # 文件名作为唯一标识
            },
        )
    )


# —— UI 部分 ——
st.title("Upload a PDF to Ingest")
uploaded = st.file_uploader("Choose a PDF", type=["pdf"], accept_multiple_files=False)

if uploaded is not None:
    with st.spinner("Uploading and triggering ingestion..."):
        path = save_uploaded_pdf(uploaded)                     # 1. 存到本地
        asyncio.run(send_rag_ingest_event(path))              # 2. 发事件通知后端
        time.sleep(0.3)                                       # 3. 给点反馈时间
    st.success(f"Triggered ingestion for: {path.name}")
```

这里有一个**关键设计**：Streamlit 把 PDF 保存到本地 `uploads/` 目录，**然后只把"文件路径"作为事件 data 发给 Inngest**，而不是把整个 PDF 字节流塞进事件。这样做的好处：

- **事件 payload 不会过大**（PDF 可能几十 MB，事件系统不适合扛这种负载）
- 后端函数可以**按需重新读取**文件（重试时也不用重新传）
- 多个 worker 可以**共享访问**同一份文件

#### (3) 提交问题与异步等待（触发检索 + 生成阶段）

```python
async def send_rag_query_event(question: str, top_k: int):
    """发送问答事件，返回 event_id（后续轮询用）"""
    client = get_inngest_client()
    result = await client.send(
        inngest.Event(
            name="rag/query_pdf_ai",
            data={"question": question, "top_k": top_k},
        )
    )
    # client.send 返回的是列表，result[0] 就是这次事件的 ID
    return result[0]


def _inngest_api_base() -> str:
    """Inngest dev server 的基础 URL（可通过环境变量配置）"""
    return os.getenv("INNGEST_API_BASE", "http://127.0.0.1:8288")


def fetch_runs(event_id: str) -> list[dict]:
    """查询某个事件触发的所有函数运行"""
    url = f"{_inngest_api_base()}/v1/events/{event_id}/runs"
    resp = requests.get(url)
    if resp.status_code != 200:
        st.error(f"API request failed with status code: {resp.status_code}")
        return []
    if not resp.text:
        st.error("API returned empty response")
        return []
    try:
        data = resp.json()
        return data.get("data", [])
    except json.JSONDecodeError as e:
        st.error(f"Failed to parse JSON response: {e}")
        return []
```

#### (4) 轮询 Inngest API 获取结果

Inngest 是**异步**的：发送事件后，函数不会立即返回结果。前端需要**轮询** `/v1/events/{event_id}/runs` 接口，直到状态变成 Completed：

```python
def wait_for_run_output(event_id, timeout_s=120.0, poll_interval_s=0.5):
    """阻塞等待函数执行完成，返回 output"""
    start = time.time()
    last_status = None
    while True:
        runs = fetch_runs(event_id)
        if runs:
            run = runs[0]
            status = run.get("status")
            last_status = status or last_status

            # 完成态：返回结果
            if status in ("Completed", "Succeeded", "Success", "Finished"):
                return run.get("output") or {}

            # 失败态：抛异常
            if status in ("Failed", "Cancelled"):
                raise RuntimeError(f"Function run {status}")

        # 超时保护：避免无限等待
        if time.time() - start > timeout_s:
            raise TimeoutError(f"Timed out (last status: {last_status})")

        time.sleep(poll_interval_s)                            # 0.5 秒后再查
```

这段代码体现了**长任务异步化的标准模式**：

1. **超时保护**（`timeout_s=120`）：避免网络抖动时前端无限卡死
2. **轮询间隔**（`poll_interval_s=0.5`）：高频但不过载，平衡响应速度与 API 压力
3. **显式处理终止态**：Completed / Failed / Cancelled 都要明确响应

#### (5) Streamlit 表单 UI

```python
st.divider()
st.title("Ask a question about your PDFs")

# st.form 让多个输入控件"一次性提交"，避免每输入一个字符就触发重跑
with st.form("rag_query_form"):
    question = st.text_input("Your question")
    top_k = st.number_input(
        "How many chunks to retrieve",
        min_value=1, max_value=20, value=5, step=1
    )
    submitted = st.form_submit_button("Ask")

    if submitted and question.strip():
        with st.spinner("Sending event and generating answer..."):
            # 1. 发送事件，拿到 event_id
            event_id = asyncio.run(send_rag_query_event(question.strip(), int(top_k)))
            # 2. 阻塞等待结果（最长 120 秒）
            try:
                output = wait_for_run_output(event_id)
                answer = output.get("answer", "")
                sources = output.get("sources", [])

                st.subheader("Answer")
                st.write(answer or "(No answer)")
            except Exception as e:
                st.error(f"Error occurred while waiting for response: {str(e)}")
```

## 完整调用链回顾

至此，整个 RAG 应用的数据流就完全串起来了。**入库**与**问答**是两条独立的链路：

### 入库链路（PDF → 向量数据库）

1. 用户在 Streamlit 上传一份 PDF
2. `save_uploaded_pdf()` 把文件保存到本地 `uploads/` 目录（实际文件落地）
3. `send_rag_ingest_event()` 发送 `rag/ingest_pdf` 事件给 Inngest（事件只带文件路径，不带字节）
4. Inngest 调度 `main.rag_ingest_pdf` 函数，分两步执行：
   - **Step 1 load-and-chunk**：`data_loader.load_and_chunk_pdf()` 用 `PDFReader` 解析 + `SentenceSplitter` 切块
   - **Step 2 embed-and-upsert**：`data_loader.embed_texts()` 把每个 chunk 转成 1024 维向量，`QdrantStorage().upsert()` 写入 Qdrant

### 问答链路（问题 → 答案）

1. 用户在 Streamlit 输入问题 + `top_k`
2. `send_rag_query_event()` 发送 `rag/query_pdf_ai` 事件给 Inngest，返回 `event_id`
3. Inngest 调度 `main.rag_query_pdf_ai` 函数，分两步执行：
   - **Step 1 embed-and-search**：`embed_texts([问题])` 把问题转成查询向量，`QdrantStorage.search()` 取回 Top-K 个 chunks
   - **Step 2 llm-answer**：拼接 System + Context + Question，通过 OpenAI 兼容 adapter 调用 DeepSeek，返回 `answer + sources`
4. Streamlit 轮询 `/v1/events/{id}/runs`，等 `status == Completed` 后取出 output，展示 `answer + sources`

### 五个文件职责一览

| 文件 | 职责 | 关键技术 |
|:--|:--|:--|
| `main.py` | 工作流编排 | FastAPI + Inngest + Pydantic |
| `data_loader.py` | PDF → 向量 | llama-index + OpenAI SDK |
| `vector_db.py` | 向量存取 | Qdrant + 余弦相似度 |
| `streamlit_app.py` | 用户交互 | Streamlit + 异步轮询 |
| `custom_types.py` | 类型定义 | Pydantic BaseModel |

写到这里，整个项目从 PDF 上传到问答输出的全流程就梳理完了。在这之后可以尝试替换 embedding 模型、加入 rerank（重排序）、改造为多模态 RAG、或者把 Inngest 换成 Celery——这些都建立在对当前架构的理解之上。

如果遇到看不懂的代码，**直接去 Inngest 控制台（`localhost:8288/runs`）看实际运行日志**，里面的 step 输入输出都很清晰，比反复读代码更直接。

## 进阶：如何评估与提升 RAG 效果

项目跑起来只是起点。一个常见的困惑是——**怎么知道我的 RAG 系统答得好不好？** 改了一个参数（比如 `chunk_size`、`top_k`、换了个 embedding 模型），到底是变好了还是变差了？没有量化指标就只能靠感觉调参，而感觉往往是错的。

这一节聊聊 RAG 的评估指标体系，以及最关键的指标——**召回率（Recall）**——怎么提升。

#### (1) RAG 的核心评估指标：RAG 三元组

业界主流框架是 TruLens 提出的 **RAG Triad（RAG 三元组）**，从三个维度评估：

| 指标 | 评估什么 | 关注环节 |
|:--|:--|:--|
| **Context Recall**（上下文召回率） | 该检索到的相关内容有没有漏掉 | 检索阶段 |
| **Context Precision**（上下文精确率） | 检索出来的内容有多少是真正相关的 | 检索阶段 |
| **Faithfulness**（忠实度） | 答案是不是真的基于检索到的内容（防幻觉） | 生成阶段 |
| **Answer Relevancy**（答案相关性） | 答案有没有真正回答用户的问题 | 生成阶段 |

四个指标对应 RAG 的两大环节（检索 + 生成），覆盖了"找得全、找得准、答得真、答得对"四个维度。

#### (2) 召回率（Recall）：最致命的指标

#### 直观理解

**召回率 = 找回来的相关内容 / 应该被找回来的全部相关内容**

举个例子：

```
用户问："宿舍报修电话是多少？"
假设知识库里有 10 个 chunk 都和这个问题相关

系统检索 Top-5，结果：
  ✓ chunk_42   相关
  ✓ chunk_187  相关
  ✓ chunk_203  相关
  ✓ chunk_88   相关
  ✗ chunk_555  无关（噪声）

→ Context Recall    = 4 / 10 = 40%   （10 个相关 chunk 漏了 6 个）
→ Context Precision = 4 / 5  = 80%   （5 个检索结果里 4 个有用）
```

#### 为什么 Recall 比 Precision 更关键

RAG 场景下，**召回率往往比精确率更要命**：

- **Recall 低** → LLM 根本看不到关键信息 → **答错或不知道**（用户直接感知）
- **Precision 低** → 检索结果混入无关内容 → LLM 大多能自行忽略 → **答案还是对的**

一句话总结：**Recall 决定下限，Precision 影响上限**。所以优化 RAG 通常先攻 Recall。

{%fold into@Recall 和 Precision 的数学定义%}

$$
\text{Recall} = \frac{|\{\text{相关 chunk}\} \cap \{\text{检索 chunk}\}|}{|\{\text{相关 chunk}\}|}
$$

$$
\text{Precision} = \frac{|\{\text{相关 chunk}\} \cap \{\text{检索 chunk}\}|}{|\{\text{检索 chunk}\}|}
$$

分子相同（都是"找对的部分"），分母不同：

- Recall 的分母是"应该找到的总量"——衡量**覆盖率**
- Precision 的分母是"实际返回的总量"——衡量**准确率**
{%endfold%}

#### (3) 如何评估：用 Ragas 框架

#### Step 1：准备评估数据集（最关键）

需要一份 **Golden Dataset（金标准数据集）**，每条样本包含：

```json
{
  "question": "宿舍报修电话是多少？",
  "ground_truth": "宿舍报修电话是 0516-XXXXXXX",
  "ground_truth_contexts": ["chunk_42", "chunk_187", "chunk_203"]
}
```

获取途径有三种：

| 方法 | 质量 | 成本 |
|:--|:--:|:--|
| 人工标注（自己读 PDF 写问答对） | 高 | 慢 |
| LLM 自动生成（让 DeepSeek 读 chunk 反向出题） | 中 | 快 |
| 真实用户日志抽样 | 高 | 取决于是否有线上流量 |

{%note info%}
**LLM 反向出题的小技巧**

把每个 chunk 喂给 DeepSeek，让它"扮演出题人"，根据这段内容出 2~3 个问题和答案。这样 200 个 chunk 就能批量生成 400~600 条评估样本，性价比极高。

注意要抽查质量——LLM 出的题偶尔会过于简单或脱离 chunk 重点。
{%endnote%}

#### Step 2：主流评估框架对比

| 框架 | 特点 | 安装 |
|:--|:--|:--|
| **[Ragas](https://github.com/explodinggradients/ragas)** | 最主流，社区大 | `pip install ragas` |
| **[DeepEval](https://github.com/confident-ai/deepeval)** | 类 pytest 风格，CI 友好 | `pip install deepeval` |
| **[TruLens](https://www.trulens.org/)** | 三元组提出者，可视化好 | `pip install trulens` |

#### Step 3：Ragas 评估代码示例

```python
from datasets import Dataset
from ragas import evaluate
from ragas.metrics import (
    context_precision,
    context_recall,
    faithfulness,
    answer_relevancy,
)

# 你的 RAG 系统跑完后，把四个字段凑成数据集
# question / ground_truth 来自金标准
# answer / contexts 来自你的 RAG 系统
eval_data = Dataset.from_dict({
    "question":              ["宿舍报修电话是多少？"],
    "answer":                ["报修电话是 0516-XXXX"],          # 你的 RAG 给出的答案
    "contexts":              [["...检索到的 chunk 原文..."]],   # 你的 RAG 检索到的内容
    "ground_truth":          ["0516-XXXXXXX"],                 # 金标准答案
    "ground_truth_contexts": [["...标准相关 chunk..."]]         # 金标准相关 chunk
})

# 一行跑评估
results = evaluate(
    eval_data,
    metrics=[context_precision, context_recall, faithfulness, answer_relevancy]
)
print(results)
# {'context_precision': 0.85,
#  'context_recall':    0.80,
#  'faithfulness':      0.92,
#  'answer_relevancy':  0.88}
```

Ragas 本质上是 **LLM-as-a-Judge（用大模型当裁判）**——让一个强模型（如 GPT-4）来判断你的 RAG 答得好不好。所以评估本身也要花 API 钱。

#### (4) 指标达到多少算"好"

根据 Ragas 官方和生产实践：

| 指标 | 及格 | 不错 | 优秀 | 备注 |
|:--|:--:|:--:|:--:|:--|
| **Context Recall** | 0.7 | 0.8+ | 0.9+ | 最关键，太低就查检索 |
| **Context Precision** | 0.6 | 0.75+ | 0.85+ | |
| **Faithfulness** | 0.7 | 0.85+ | 0.95+ | 医疗/法律必须 > 0.95 |
| **Answer Relevancy** | 0.7 | 0.8+ | 0.9+ | |

{%note warning%}
**不要硬比较绝对值**

评估结果强依赖"裁判 LLM"和金标准数据集的质量。同样的 RAG 系统，用 GPT-4 和用 DeepSeek 当裁判，分数可能差 0.1 以上。

**正确用法是看相对变化**：基线版本跑一次，改完代码再跑一次，对比分数升降。
{%endnote%}

#### (5) 提升召回率的 9 种方法

按性价比从高到低排序：

#### ① 重排序（Rerank）⭐⭐⭐⭐⭐ 最立竿见影

两阶段检索：**阶段 1** 用向量检索召回 Top-50（高召回、低精度），**阶段 2** 用 Cross-Encoder 精排取 Top-5（高精度），最后拼 prompt 给 LLM。

**为什么有效**：

- 向量检索用的是 **Bi-Encoder**（问题和文档分别编码再算相似度），快但精度有限
- Cross-Encoder 把问题和文档**拼在一起**送模型，精度高但慢
- 两阶段组合 = **又快又准**

主流 Rerank 模型：

| 模型 | 类型 | 备注 |
|:--|:--|:--|
| **BAAI/bge-reranker-v2-m3** | 开源 | 多语言、推荐 |
| **Cohere Rerank** | 商业 API | 效果稳，按调用收费 |
| **Jina Reranker** | 开源 | 也不错 |

#### ② 混合检索（BM25 + 向量）⭐⭐⭐⭐⭐

用户问题同时走两路检索——**向量检索**抓语义相似、**BM25** 抓关键词精确匹配，然后用 **RRF（Reciprocal Rank Fusion）** 算法融合两路结果。

两者互补：

- **向量检索**：擅长语义相似（"小猫" → 能匹配"猫咪"）
- **BM25**：擅长关键词精确匹配（产品代号 `SKU-12345`、人名、专有名词）

融合算法常用 **RRF（Reciprocal Rank Fusion）**。生产环境通常能提升 Recall 10~30%。

#### ③ 查询改写（Query Rewriting）⭐⭐⭐⭐

用户的问题往往表达模糊、太短、缺关键词。三种主流方法：

**Multi-Query（多查询改写）**

让 LLM 把一个问题改写成多个等价问题，分别检索后合并：

```
原问题："怎么报修？"
   ↓ LLM 改写
- "宿舍设施坏了怎么联系后勤？"
- "学生公寓维修申请流程"
- "报修电话号码"
   ↓ 三路检索 + 去重
```

**HyDE（Hypothetical Document Embeddings）** ⭐ 强推

让 LLM 先**编一个"假答案"**，再用假答案去检索：

```
用户问题："宿舍报修电话"
   ↓ LLM 生成假答案
"宿舍报修电话是 0516-XXXX，工作时间 8:00-20:00..."
   ↓ 用假答案做 embedding 去检索
（假答案和真 chunk 在向量空间更接近，比短问题直接检索效果好）
```

**Step-back Prompting**

把具体问题改成更抽象的高阶问题：

```
原问题："2024 年 Q3 苹果手机销量？"
Step-back："苹果手机近年销量趋势？"
```

#### ④ 优化分块策略 ⭐⭐⭐⭐

| 策略 | 适用场景 | 说明 |
|:--|:--|:--|
| **语义分块（Semantic Chunking）** | 通用 | 按句子相似度切，避免语义断裂 |
| **父子分块（Small-to-Big）** | 长文档 | 用小 chunk 检索，返回大 chunk 给 LLM |
| **递归分块（Recursive）** | 结构化文档 | 段落 → 句子 → 字符层层降级 |
| **按结构分块** | Markdown/PDF | 按标题/章节切，保留层级 |

调参经验：

- `chunk_size`：500~1500 token 之间试
- `chunk_overlap`：`chunk_size` 的 10~20%

#### ⑤ 换更强的嵌入模型 ⭐⭐⭐

中文场景主流模型（MTEB 排行榜）：

| 模型 | 维度 | 备注 |
|:--|:--:|:--|
| BAAI/bge-m3 | 1024 | 本项目在用，多语言强 |
| BAAI/bge-large-zh-v1.5 | 1024 | 中文专精 |
| Aliyun/gte-Qwen2 | 多种 | 阿里出品 |
| OpenAI text-embedding-3-large | 3072 | 闭源，效果稳 |

{%note warning%}
**换模型要重建整个向量库**

不同 embedding 模型的向量空间不兼容。换模型意味着：

1. 修改 `EMBED_MODEL` 和 `EMBED_DIM`
2. **删除 Qdrant 的 collection 重建**（维度变了）
3. 重新跑所有 PDF 的入库流程
{%endnote%}

#### ⑥ 调整 top_k ⭐⭐⭐

- 太小（k=3）：召回率低，漏相关 chunk
- 太大（k=50）：噪声多、prompt 长、token 贵
- **推荐搭配**：`top_k=20` 召回 + rerank 取 `top_5`

#### ⑦ 元数据过滤 ⭐⭐⭐

先按元数据粗筛，再做向量检索：

```python
# 只在 2024 年的 PDF 里检索
results = store.search(
    query_vec,
    top_k=10,
    filter={"source": {"$contains": "2024"}}
)
```

避免无关文档污染检索结果。

#### ⑧ Multi-Vector Index ⭐⭐

每个 chunk 存多个向量：

- 原文向量（细节匹配）
- 摘要向量（LLM 生成的摘要，做大意匹配）
- 假设问题向量（LLM 反向生成"这个 chunk 能回答什么问题"）

检索时多路并行，代表方案是 LangChain 的 **Multi-Vector Retriever**。

#### ⑨ 数据清洗 ⭐⭐

垃圾进、垃圾出。常见清理项：

- 去 HTML 标签、页眉页脚
- 修复 OCR 错误（PDF 扫描件）
- 去除重复段落
- 表格转 Markdown（PDF 表格直接当文本会乱）

#### (6) 给本项目的优化建议

按现有架构改造，**性价比最高的两个升级**：

#### 升级 A：加 Rerank（半天工作量）

在 `main.py` 的 `rag_query_pdf_ai` 里，把 `top_k` 从 5 调到 20，然后在 `vector_db.search` 之后加一个 rerank 步骤：

```python
# main.py 改造伪代码
def _search_and_rerank(question, top_k=5):
    query_vec = embed_texts([question])[0]

    # 阶段 1：先召回 top_20（高召回）
    store = QdrantStorage()
    candidates = store.search(query_vec, top_k=20)

    # 阶段 2：用 bge-reranker 精排，取 top_5
    reranker_client = OpenAI(
        base_url=os.getenv("EMBEDDING_BASE_URL"),
        api_key=os.getenv("EMBEDDING_API_KEY")
    )
    # 调用 rerank API（SiliconFlow 兼容）
    pairs = [[question, c] for c in candidates["contexts"]]
    scores = reranker_client.embeddings.create(
        model="BAAI/bge-reranker-v2-m3",
        input=pairs
    ).data
    # 按 score 排序，取前 top_k 个
    ranked = sorted(zip(candidates["contexts"], scores),
                    key=lambda x: x[1].embedding[0], reverse=True)[:top_k]

    return RAGSearchResult(
        contexts=[c for c, _ in ranked],
        sources=candidates["sources"]
    )
```

预期 Recall 提升 15~25%。

#### 升级 B：加 Multi-Query（一天工作量）

让 DeepSeek 把用户问题改写成 3 个版本，三路检索合并去重：

```python
def _expand_query(question: str, n: int = 3) -> list[str]:
    """让 LLM 把一个问题改写成 n 个等价问题"""
    client = OpenAI(base_url=os.getenv("LLM_BASE_URL"),
                    api_key=os.getenv("LLM_API_KEY"))
    resp = client.chat.completions.create(
        model=os.getenv("LLM_MODEL"),
        messages=[
            {"role": "system",
             "content": f"把用户问题改写成 {n} 个语义等价、表达不同的版本，每行一个。"},
            {"role": "user", "content": question}
        ]
    )
    return resp.choices[0].message.content.strip().split("\n")

def _multi_query_search(question, top_k=5):
    # 三路检索
    all_chunks = []
    for q in _expand_query(question):
        vec = embed_texts([q])[0]
        result = QdrantStorage().search(vec, top_k=top_k)
        all_chunks.extend(result["contexts"])

    # 简单去重（实际可基于内容 hash）
    unique = list(dict.fromkeys(all_chunks))
    return unique[:top_k]
```

预期 Recall 提升 10~20%。

这两个改造加上后，再集成 Ragas 跑一下评估集，每次改完对比分数，调参时心里就有数了。

