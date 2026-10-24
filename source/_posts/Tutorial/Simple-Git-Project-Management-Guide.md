---
title: Simple Git Project Management Guide
date: 2025-07-13 11:16:13
tags: [Git]
index_img: https://raw.githubusercontent.com/Richard110206/blog-image/main/cover/Simple-Git-Project-Management-Guide.png
category: Tutorial
category_bar: true
description: A simple guide to manage your Git project.
---



`Git` 是一个**分布式**版本控制系统(`Vision Control Systems`)，它允许多个人在同一项目上工作。通过` Git`，我们可以记录项目的每一次更改，并且可以将代码推送到 `GitHub`，方便以后查看和分享（多人的协作开发）。以下是`Git`进行代码版本管理的基本操作：

## 基本操作
### 1、在本地初始化git仓库
打开命令行工具（`Windows` 用户可以使用 `PowerShell`，`Mac` 和 `Linux` 用户可以使用终端`terminal`），确保你进入了项目文件夹（命令：`cd path`），然后输入以下命令来初始化 `Git` 仓库：
```bash
git init
```

 **解释：**`git init`会在当前文件夹中创建一个新的**Git仓库**（`.git`目录），这个目录里存储着管理当前目录内容所需要的仓库数据。现在，你的项目文件夹已经开始被 Git 追踪，之后的每一次文件修改都可以通过 Git 来记录。
 
 - 使用`git status`命令可以查看当前**仓库的状态**，包括哪些文件被修改了，哪些文件被添加到暂存区了，哪些文件还没有被跟踪等。

```bash
$ git status
# on branch master
#
# Initial commit
#
nothing to commit (creat/copy files and use "git add" to track)
```

### 2、添加文件到暂存区
暂存区是一个**准备提交的区域**，只有在将文件添加到暂存区后，才能将它们提交到本地仓库中。
```bash
git add .
```

**解释**:`git add.`会将当前文件夹下的所有文件添加到暂存区。这意味着 Git 现在知道这些文件已经被修改，并准备将它们保存到版本历史中。

### 3、提交文件到本地仓库
暂存区中的文件提交到本地仓库。输入以下命令：
```bash
git commit -m "feat: "
```
**解释：**`git commit -m` 命令用于提交更改到本地仓库，并且 `-m` 参数后面跟着的是你为此次提交**添加的描述信息**，也就是提交信息（`commit message`）。提交信息是对此次提交所做更改的**简短描述**，它帮助团队成员或其他查看项目历史的人理解每次提交的目的或内容。

- `git log`可以查看以往仓库中**提交的日志**，包括什么人在什么时候进行了提交或合并，以及操作前后有什么差别。

```bash
richard@RicharddeMacBook-Air leetcode % git log
commit 03748e1b5410364249cb10d78ae72f443682dc24 (HEAD -> main)
Author: Richard110206 <lqx3222482537@qq.com>
Date:   Sun Aug 17 23:28:22 2025 +0800

    First Commit
```

- `git diff`可以查看**当前工作目录和暂存区之间的差异**。“+”表示添加的行，"-"表示删除的行，"~"表示修改的行。

这些是*特定的*标签或标识符来说明提交的类型：
 - `feat`: 表示**新功能的增加**（`feature`）
 - `fix`: 表示**修复了一个`bug`**
 - `docs`: 表示**文档更新**
 - `refactor`: 表示**代码重构**（既不是修复bug也不是添加新功能）
 - `style`: **改进代码格式但不影响逻辑**
 - `test`: **添加或修正测试用例**

### 4. 创建远程仓库
前往 `GitHub`，创建一个**新的远程仓库**，并命名，注意：不要勾选“初始化仓库”，因为我们已经在本地初始化了仓库。

### 5. 关联本地仓库
在命令行中，输入以下命令来将本地仓库和 GitHub 的远程仓库**关联**起来：
- 若是通过`SSH`方式连接远程仓库：
```bash
$ git remote add origin git@github.com:用户名/仓库名.git
```
- 若是通过`HTTPS`方式连接远程仓库：
```bash
git remote set-url origin https://令牌@github.com/用户名/远程仓库名`
```

### 6、推送代码到 GitHub
最后一步，我们将本地仓库中的更改**推送**到 `GitHub` 上的远程仓库：
```bash
git push -u origin main
```
**解释：**`git push` 命令会将本地仓库中的代码上传到 `GitHub` 的远程仓库。`-u` 参数会将本地的 `main` 分支与远程仓库的 `main` 分支关联起来，确保以后每次推送都不需要重复指定分支。

## 从远程仓库获取
`git clone`可以**获取远程仓库的代码到本地**
- 若是通过`SSH`方式连接远程仓库：
```bash
git clone git@github.com:用户名/仓库名.git
```
- 若是通过`HTTPS`方式连接远程仓库：
```bash
git clone https://github.com/用户名/仓库名.git
```
当前本地仓库的`main`分支和`Github`仓库的`main`分支在内容上是完全相同的。

`git pull`可以从远程仓库分支**获取最新的代码到本地**，这样只要在本地进行提交再`push`给远程仓库，就可以与其他开发者同时在同一个分支中进行作业，而如果两个人同时修改了同意部分的源代码，`push`时就很容易**发生冲突**，因此建议**更频繁的进行**`push`和`pull`操作！

|操作|`git clone`|`git pull`|
|----|----|----|
|**用途**|首次下载远程仓库到本地|更新本地已有代码|
|**执行前提**|本地没有仓库时使用|	必须在已有`Git`仓库的目录内执行|
|**操作内容**|下载完整仓库、自动创建远程跟踪分支|获取远程最新变更`git fetch`<br> 自动合并到当前分支`git merge`|

![关键操作图解](https://xflops.sjtu.edu.cn/hpc-start-guide/primer/attachments/20241106195404.png)

***

### 快照
`VCS` 通过一系列快照跟踪文件夹及其内容的更改，其中每个快照都封装了顶级目录中文件/文件夹的完整状态，其还维护元数据，例如每个快照的创建者、与每个快照相关的消息等等。

`Git` 将某个顶级目录中文件和文件夹集合的历史记录建模为一系列快照。文件/文件夹的树模型：
```bash
<root> (tree)
|
+- foo (tree)
|  |
|  + bar.txt (blob, contents = "hello world")
|
+- baz.txt (blob, contents = "git is wonderful")
```
### 关联快照
{% note warning %}不知你是否有过疑惑。如果我和我的伙伴并行共同完成一个项目的两个特性应该如何处理？是将他的那部分完成后让我在复制到我的版本上吗？显然那样做太过麻烦！{%endnote%}

在`Git`中，历史记录是快照的**有向无环图** (`DAG`)。这意味着`Git `中的每个快照都指向一组“父级”，即它之前的快照。它是一组父级，而不是单个父级（线性历史记录中的情况），因为快照可能源自多个父级，例如，由于合并（合并）两个并行的开发分支。`Git` 将这些快照称为“提交”。可视化提交历史记录可能如下所示：
```bash
o <-- o <-- o <-- o
            ^
             \
              --- o <-- o
 ```
` o`s代表单个提交（快照），理解为提交的文件（夹）
 ```bash
 o <-- o <-- o <-- o <---- o
            ^            /
             \          v
              --- o <-- o
  ```
这里意味着并行开发项目的两个功能，并进行合并，创建了一个包含两个功能的快照，`Git`会自行合并处理两个快照，若出现冲突无法解决时，则需要人工进行调整！
***
### 分支
- `git branch`可以将分支名列表显示，同时可以确认当前所在的分支
```bash
$ git branch
* main
```
分支`main`左上角带有星号`*`表示这是我们当前所在的分支，也就是说我们正在`main`分支下进行开发，同时没有其他分支名，表示本地仓库只存在main一个分支。（以往`Git`默认分支是`master`，但现在改为了`main`）

- `git checkout -b`创建并切换到新的分支

```bash
$ git checkout -b feature-A
```
可以创建并切换到新的分支`feature-A`

```bash
$ git branch feature-A
$ git checkout feature-A
```
实际上，连续执行以上两条命令也能收到相同的的效果。

```bash
$ git branch
* feature-A
  main
```
这时再来查看我们的分支，就会发现我们正处在`feature-A`分支下，但我们在正常开发、执行`git add`命令并进行`commit`时，代码就会提交至`feature-A`分支，我们称为“**培育分支**”，这样我们就能在不相互影响的情况下同时进行多个功能的开发！

- `git merge`可以**将分支合并**，如上文`feature-A`是典型的**特性分支**，能集中实现单一特性，且除此之外不进行任何作业，在日常开发中往往会创建数个特性分支，同时在保留一个可以随时发布软件的稳定分支。通常使用`main`作为**主干分支**（也就是特性分支的原点和合并的终点）。
首先切换到`main`分支：
```bash
$ git checkout main
```
然后合并分支，为了在历史记录中明确记录下本次分支合并，我们需要创建合并并提交。
```bash
$ git merge --no-ff feature-A
```

- `git log --graph`**以图表形式查看分支合并历史**
- 
***

### 回溯历史版本
当我们在开发时遇到：
- 尝试新功能但效果不好，想回到之前状态
- 发布后发现有严重问题难以修复，需要回滚到上一个版本
- 找回被删除的文件或代码
- 合并分支时冲突出错

这时我们就可以考虑**回溯版本**！

先获取想要**回滚到的那个版本的 commit hash**：
```bash
git log --oneline
```
`--oneline`参数可以将提交历史以简洁的一行进行显示，便于查找哈希值


```bash
Legion@LAPTOP-THUPDMQ0 MINGW64 /e/Hexo-backup (main)
$ git log --oneline
5a9dcd9 (HEAD -> main, origin/main) test
53397ae feat
54d31f5 feat
808d171 feat
79e81c0 feat
e485ebb feat
8836ac9 修改文件名
400f3e4 增加life-musings内容
08de0b5 添加.gitignore忽略DS_Store文件
13f5287 Initial commit of hexo source files
```


`git reset`**回溯历史版本**，我们只要**提供目标时间点的哈希值**，就可以完全恢复至当时该时间点的状态。

```bash
git reset --hard <hash>
```
回溯完，强制**推送至远程仓库**：
```bash
git push -f origin main
```
  
{% note warning %}如果我上线测试时突然发现了一个`bug`，而我不知道他是他是何时产生的应该怎么办呢？{%endnote%}

`Git`也会提供相应的二分历史记录查找！

## Git Bundle：离线传输与无权限协作

`Git` 的分布式设计让每个仓库都是完整的，但仓库之间的同步通常依赖网络（push / fetch）。当网络不存在或权限不足时——隔离内网、无 push 权限的贡献者、U 盘摆渡、离线备份——`git bundle` 提供了官方的离线传输方案：**把 refs 和打包后的对象装进一个文件，对方可以像对待远程仓库一样 clone / fetch 它**。

前文已介绍 Git 的基本操作、快照模型与分支，本节补充这块离线场景下的知识。文中所有命令与输出均在 Git 2.52 上实际验证。

### 1、Git Bundle 是什么

**Git Bundle 是一个单文件归档，同时携带"引用（refs）"和这些引用背后"打包的对象（packfile）"**。它可以被 `git clone`、`git fetch`、`git pull` 直接当作远程仓库使用。

几个关键认识：

1. **`.bundle` 文件的本质**：一段人类可读的文本头部 + 一个二进制 packfile。头部声明"我有哪些 ref、我假定你已有哪几个提交"，packfile 部分则是标准的 Git 对象包。它不是通用压缩格式，Git 之外的解压工具无法读取。

2. **能保存什么**：分支与标签指向的 commit / tree / blob / tag 对象，即**完整的提交历史和每一次提交的精确内容**。相应地，它**不保存**：工作区文件、暂存区、`config`（含 remote 定义）、hooks、`.gitignore` 规则本身、LFS 大文件内容、子模块仓库本体。

3. **与 ZIP 的区别**：ZIP 只是某一时刻工作目录的普通压缩，没有版本概念；bundle 是"版本库的切片"，保留 DAG 结构、提交者身份、时间戳、签名，接收方合并时与网络 fetch 完全等价。

4. **与仓库的关系**：可以把 bundle 理解为一个**只读的、单文件的迷你远程仓库**。它不能被直接 commit 或 push，但可以从中 fetch；接收方的 `merge` / `cherry-pick` / `rebase` 照常工作。

5. **典型场景**：
   - 无 push 权限的贡献者向维护者交付提交（第 4 小节的主角）；
   - 物理隔离网络之间的代码摆渡（U 盘 / 光盘）；
   - 离线环境初始化仓库：先传 bundle，再 `git clone <bundle>`；
   - 单文件备份：定期 `--all` 打包整个仓库的引用可达历史；
   - 慢速链路下的提速分发（Git ≥ 2.38 实验性的 `git clone --bundle-uri=<url>` 即基于此）。

### 2、底层原理

> 前置知识：前文《快照》《关联快照》两节已介绍 Git 快照模型（blob / tree / commit 与提交 DAG），此处直接使用。

#### 2.1 一个 bundle 的真实字节结构

下面是实验中一个增量 bundle 的文本头部（`head -n 4 a-work.bundle` 的真实输出）：

```text
# v2 git bundle
-43425d8bda43987a3fed8f06abe5f58456157f52 init: base commit
01138fb2bd367f4686c641ae11e57c1e8dd592ff refs/heads/main

```

格式如下（v2，由 Git 官方 `git-bundle(5)` 文档定义）：

```text
a-work.bundle
├── # v2 git bundle               # 签名与版本
├── -<sha> <oneline>              # 前置依赖（Prerequisites，可选，可多行）
├── <sha> <refname>               # 引用列表（refs）
├── （空行，头部结束）
└── packfile 二进制数据            # 对象包，占据文件其余全部
```

- 签名行固定为 `# v2 git bundle`；使用 SHA-256 仓库或对象过滤时会生成 `# v3 git bundle`，v3 在签名后多出 `@object-format=sha256`、`@filter=...` 等能力行；
- **前置依赖行以 `-` 开头**：表示"接收方必须已经拥有该对象"，注释部分是打包时该提交的一行摘要；
- **引用行**：与 `git ls-remote` 的输出同构，是 bundle 对外暴露的"广播"；
- 空行之后全部是 packfile 字节流。

#### 2.2 对象如何保存：bundle 就是"固化的一次 fetch 会话"

回忆网络传输时发生的事情：服务端广播自己的 refs，客户端声明自己有哪些提交（have），服务端据此算出**缺失对象集合**，打成一个 packfile 发过来。

`git bundle create` 做的是同一件事，只是把结果冻结成文件：

1. 参数被原样交给 `git rev-list` 语义解释（所以一切 rev-list 语法——分支名、`A..B` 范围、`--all`、`--since`——都可用）；
2. 正向引用可达、负向引用不可达的对象集合被 `git pack-objects` 压缩成**一个** packfile；
3. 被排除在外的历史边界上的提交被写入头部，成为前置依赖。

因此：**blob、tree、commit 在 bundle 中以 packfile 压缩格式原样存放，字节不变，SHA 不变**。`git bundle unbundle` / `git fetch <bundle>` 时由 `git index-pack` 解包入库——与网络 fetch 的收包路径完全相同。

#### 2.3 为什么 bundle 能"无损保留"提交历史

因为 Git 对象是**内容寻址**的：commit 对象的内容包含了父提交 SHA、作者、提交者、时间戳、提交信息，以及指向根 tree 的指针。bundle 传输的是对象本身而不是"补丁描述"，所以接收方拿到的提交 SHA 与发送方完全一致：

- `git log` 看到的作者 / 提交者 / 时间戳 / GPG 签名全部一致；
- `git merge-base`、`git cherry-pick`、`git rebase` 可以直接工作，就像刚执行过一次 `git fetch`；
- 这也是 bundle 与 `format-patch` 的本质区别：后者传输的是"如何重建提交的说明"，接收方重新生成提交，SHA 会改变（详见第 6 小节对比）。

#### 2.4 完整 bundle 与增量 bundle

区别只在一处：**头部是否存在前置依赖行**。

用前文的实验仓库示意（沿用《关联快照》中的 `o <-- o` 提交图记法）：

```text
完整 bundle：git bundle create full.bundle main
    [43425d8] <-- [2150e85] <-- [01138fb]      三个提交全部打包，无前置依赖

增量 bundle：git bundle create incr.bundle origin/main..main
    (43425d8) <-- [2150e85] <-- [01138fb]      只打包后两个提交
      ↑
      前置依赖：接收方仓库必须已拥有此提交

记法：[x] 打包进 bundle；(x) 前置依赖，接收方需自备
```

- `git bundle create full.bundle main`：打包 `main` 可达的**全部**对象。无前置依赖（`git bundle verify` 会提示 `The bundle records a complete history.`），拿到任何机器都能直接 clone；
- `git bundle create incr.bundle origin/main..main`：只打包 `origin/main` 不包含、而 `main` 新增的对象。`origin/main` 的 tip 成为前置依赖，**接收方必须已拥有该提交**。

一个直观的体积感受（本实验仓库）：2 个提交的增量 bundle 约 0.4 KB，包含全部引用的完整 bundle 约 1.2 KB——packfile 压缩 + 增量裁剪使 bundle 通常远小于 `.git` 目录。

#### 2.5 前置依赖（Prerequisites）的含义

前置依赖行声明的是契约：**"我假定你的仓库里已经有这些提交；否则我的 packfile 对你不完整"**。`git bundle verify` 在接收方仓库中逐个检查这些 SHA 是否存在，缺失则拒绝并报错：

```text
error: Repository lacks these prerequisite commits:
error: 43425d8bda43987a3fed8f06abe5f58456157f52
```

注意它检查的是**对象存在性**（按 SHA），与对方把这些提交放在哪个分支、哪个 ref 上无关。这解释了第 5 小节"增量 bundle 可移植性"问题的根源。

### 3、常用命令

#### 3.1 `git bundle create` —— 打包

```bash
git bundle create [-q | --quiet | --progress] [--version=<version>] <file> <git-rev-list-args>
```

- **功能**：按 rev-list 参数选定对象与引用，写入单文件；
- **参数要点**：
  - `<git-rev-list-args>` 支持 rev-list 全部语法：`main`（整个分支）、`A..B`（范围）、`v1.0`（tag）、`--all`（全部引用，含 `refs/remotes/*` 与 `HEAD`）、`--since="2 weeks"` 等；
  - `-q` 抑制进度输出；
- **执行结果**：交互终端中显示 `Enumerating objects … / Counting objects … / Writing objects …` 进度（与 push/fetch 打包时相同，源自 `pack-objects`）；重定向或脚本环境下**静默完成、无任何输出**（实测 Git 2.52），成功与否只能靠退出码与后续 `verify` 确认；
- **使用场景**：见第 1 小节场景列表；
- **注意事项**：
  - 同名文件会被**静默覆盖**（已实测）；
  - 只打 tag 的 bundle（如 `git bundle create v.bundle v1.0`）**无法直接被 `git clone` 检出**——clone 需要一个 `refs/heads/*` 分支来确定 HEAD，实测报 `fatal: your current branch 'main' does not have any commits yet`。tag-only bundle 应通过 `git fetch` 导入（见 3.6）；
  - `--all` 会把 `refs/remotes/origin/*`、`HEAD` 一并写入，通常无害；若只想传本地分支，显式列出分支名。

#### 3.2 `git bundle verify` —— 验证

```bash
git bundle verify [-q | --quiet] <file>
```

- **功能**：检查 bundle 格式合法，且**当前仓库**拥有全部前置依赖；
- **必须在仓库内执行**（它要查的是"当前仓库是否满足依赖"）；
- **执行结果**（依赖满足）：

  ```text
  The bundle contains this ref:
  01138fb2bd367f4686c641ae11e57c1e8dd592ff refs/heads/main
  The bundle requires this ref:
  43425d8bda43987a3fed8f06abe5f58456157f52
  The bundle uses this hash algorithm: sha1
  a-work.bundle is okay
  ```

  依赖缺失时输出 `Repository lacks these prerequisite commits` 并以非零码退出；
- **使用场景**：接收方在导入前的第一道工序；
- **注意事项**：它只验证依赖存在性，**不预测合并是否冲突**，也不修改仓库。

#### 3.3 `git bundle list-heads` —— 列出引用

```bash
git bundle list-heads <file> [<refname>…]
```

- **功能**：列出 bundle 中的引用，语义与 `git ls-remote` 相同；只读文件头部，**无需在仓库中执行**（已实测）；
- **执行结果**：

  ```text
  01138fb2bd367f4686c641ae11e57c1e8dd592ff refs/heads/main
  ```

- **使用场景**：导入前确认"对方到底传了哪些分支 / tag"。

#### 3.4 `git bundle unbundle` —— 解包

```bash
git bundle unbundle <file>
```

- **功能**：把对象交给 `git index-pack` 存入仓库，然后**打印**（而非创建）bundle 中的引用，格式同 `git fetch` 写往 `FETCH_HEAD` 的内容；
- **执行结果**（实测）：

  ```text
  fa4dffa073bb0f2a256082d3c230d5036976ae19 refs/heads/main
  ```

- **使用场景**：只想要对象入库、引用自己按需处理的场景；
- **注意事项**：**它不创建任何分支 / tag / 远程跟踪 ref**。日常导入应优先用 `git fetch <file> <refspec>`（3.6），unbundle 属于底层操作。

#### 3.5 `git clone <bundle>` —— 从 bundle 克隆

```bash
git clone <file> [目录名]
git clone repo.bundle restored
```

- **功能**：把 bundle 当作远程仓库完成首次克隆；
- **执行结果**：与普通 clone 一致，历史完整恢复（实测 `git log` 与源仓库一致）；
- **注意事项**（重要）：
  - **bundle 中需要有 `refs/heads/*` 分支**才能确定检出目标（tag-only 会失败，见 3.1）；
  - clone 后 `origin` 会被指向 **bundle 文件路径**（实测 `git remote -v` 显示 `... complete.bundle (fetch)`）。接入真实远程前需要改指：

    ```bash
    git remote set-url origin git@github.com:用户名/仓库名.git
    ```

  - 只有完整 bundle 适合作为 clone 源；增量 bundle 因前置依赖通常无法独立克隆。

#### 3.6 `git fetch <bundle>` —— 从 bundle 增量导入（最常用）

```bash
git fetch <file> <refspec>
git fetch a-work.bundle main:alice-main          # bundle 的 main → 本地分支 alice-main
git fetch a-work.bundle 'refs/heads/*:refs/remotes/alice/*'   # 通配导入为远程跟踪分支
git pull a-work.bundle main                      # fetch + merge，一步到位
```

- **功能**：像从远程 fetch 一样导入对象并按 refspec 建立引用，是**更新已有仓库**的标准姿势；
- **执行结果**（实测）：

  ```text
  From ../a-work.bundle
   * [new branch]      main       -> alice-main
  ```

- **注意事项**：
  - 若 bundle 头部没有 `HEAD` 引用，**不带 refspec 的裸 `git fetch <bundle>` 会失败**（实测：`fatal: couldn't find remote ref HEAD`），因此养成显式写 refspec 的习惯；
  - tag-only bundle 用 `git fetch v1.0.bundle 'refs/tags/*:refs/tags/*'` 导入（实测成功）。

### 4、实战：开发者 A → 开发者 B 的离线协作

场景：A、B 共同开发一个 GitHub 项目。A 已 clone、已 commit，但**没有 push 权限**；B 有 push 权限，负责把 A 的成果合入并推送。全程可用 U 盘 / 邮件附件 / 网盘中转 `.bundle` 文件。

全流程总览：

```text
【A 打包】 git log origin/main..main 确认提交
        → git bundle create a-work.bundle origin/main..main
        → git bundle verify / list-heads 自检
        │
        │  .bundle 文件经 U 盘 / 邮件 / 网盘物理传输
        ▼
【B 导入】 git bundle verify a-work.bundle      前置依赖是否满足
        → git fetch a-work.bundle main:alice-main
        → merge-base / diff 检查提交关系
        → merge 或 cherry-pick 合入 main
        → git push --dry-run origin main 预演确认
        → git push origin main
```

#### 4.1 开发者 A：打包交付

**① 确认自己的提交**——先同步远程引用，再看本地领先多少：

```bash
git fetch origin                 # 无 push 权限不影响 fetch
git status -sb                   # 输出 ## main...origin/main [ahead 2]
git log --oneline origin/main..main   # 列出待交付的提交
```

实测输出：

```text
## main...origin/main [ahead 2]
01138fb feat: update app.txt
2150e85 feat: add app.txt
```

**② 生成 bundle**。两种取法：

```bash
# 增量：只含 origin/main 之后的新提交（推荐，体积最小）
git bundle create a-work.bundle origin/main..main

# 完整：含 main 全部历史（首次交付或对方仓库状态不明时更稳妥）
git bundle create a-work.bundle main
```

**③ 发送前自检**：

```bash
git bundle verify a-work.bundle      # 应输出 "... is okay"
git bundle list-heads a-work.bundle  # 确认引用与预期一致
```

**④ 发送**：bundle 是普通单文件，U 盘、邮件附件、内网共享皆可。建议文件名带上作者与日期（`alice-2026-10-10.bundle`），多轮交付时不易混淆。

#### 4.2 开发者 B：验证、导入、合并、推送

**① 验证**（必须在 B 自己的仓库中执行）：

```bash
cd 项目目录
git bundle verify /path/to/a-work.bundle
```

若报 `Repository lacks these prerequisite commits`，说明 B 的仓库缺少 bundle 假设的基线——先 `git fetch origin` 更新；仍失败则请 A 改发完整 bundle（`git bundle create x.bundle main`）。

**② 查看包含的提交**：

```bash
git bundle list-heads /path/to/a-work.bundle
```

**③ 导入到独立分支**——刻意**不直接动 main**，给检查留出空间：

```bash
git fetch /path/to/a-work.bundle main:alice-main
```

**④ 检查分支与提交关系**：

```bash
git log --oneline --graph --all          # 直观查看 alice-main 与 main 的关系
git merge-base main alice-main           # 共同祖先；等于 main 的 tip 则可快进
git log --oneline main..alice-main       # A 比我多的提交
git diff main...alice-main               # A 的净改动（三点 diff：自共同祖先起）
```

实测的分叉视图（B 的 main 在 base，alice-main 领先两个提交）：

```text
* 01138fb (alice-main) feat: update app.txt
* 2150e85 feat: add app.txt
* 43425d8 (HEAD -> main, origin/main) init: base commit
```

**⑤ 合并或 cherry-pick**：

```bash
# 方式一：整体合并（保留 A 的提交 SHA 与顺序）
git checkout main
git merge --no-ff alice-main -m "merge: Alice's offline work"

# 方式二：只挑部分提交（SHA 可从 git log main..alice-main 获得）
git cherry-pick <sha1> <sha2>
```

`merge` 保留 A 的原始 SHA 与作者身份；`cherry-pick` 灵活但会生成新 SHA（作者保留，提交者变为 B）。

**⑥ 推送到 GitHub**：

```bash
git push --dry-run origin main    # 先预演：确认只有预期提交将被上传
git log --oneline origin/main..main   # 逐条核对即将推送的提交
git push origin main
```

实测推送输出：

```text
To .../origin.git
   43425d8..01138fb  main -> main
```

推送后可清理临时引用：`git branch -D alice-main`。

#### 4.3 三个安全问题

**如何确保不覆盖 B 已有的工作？**
`merge` / `cherry-pick` / `fetch` 本身都是只增不改的操作，真正的风险只在 push。规程：改动只进入 `alice-main` 临时分支 → 在 main 上以 merge 方式合入（冲突当场解决，历史双方都保留）→ push 前用 `--dry-run` 与 `git log origin/main..main` 双重核对。绝不在协作仓库上使用 `git push -f`。

**如何避免错误地推送分支？**
永远使用**显式 refspec**（`git push origin main`），不依赖 `push.default` 的隐式行为；多分支仓库中先 `git log origin/main..main` 看清"将要推什么"。若确需覆盖远端（例如 B 本地做过 rebase），用 `git push --force-with-lease origin main`，它在远端被他人更新过时拒绝执行，是强制推送的安全形态。

**A、B 的提交历史分叉了怎么办？**
分叉指 B 的 main 已含 A 没有的提交，同时 A 的 bundle 又基于旧基线。实测场景与处理：

```bash
git fetch a2.bundle main:from-a
git log --oneline --graph --all     # 观察到两条分叉线
git merge-base main from-a          # 共同祖先停在旧 base（如 43425d8）
```

实测图形：

```text
* f4a9217 (from-a) feat: A's work on old base
| * 1657300 (HEAD -> main) feat: B's own work
| * fa4dffa fix: improve app.txt
|/
* 43425d8 init: base commit
```

两种收敛方式：

```bash
# 方式一：merge —— 产生合并提交，双方 SHA 均保留（推荐，实测通过）
git merge --no-ff from-a -m "merge: A's bundle work"

# 方式二：rebase —— 把 A 的提交重放到 B 的 main 顶端，历史线性但 A 的 SHA 改写
git rebase main from-a && git merge --ff-only main   # 在 from-a 分支上操作
```

选择依据：这些提交尚未出现在 GitHub 上、SHA 没有被他人引用，两种方式都安全；若追求可追溯用 merge，追求线性历史用 rebase。冲突处理与日常 merge / rebase 完全一致。

### 5、进阶用法

**1. 完整 bundle（备份 / 全新环境初始化）**

```bash
git bundle create repo.bundle --all    # 全部引用（分支 + tag + HEAD + 远程跟踪 ref）
git bundle create main.bundle main     # 仅 main 的全部历史，无前置依赖
```

无前置依赖的 bundle 可在任何机器 `git clone`，这是它适合做备份单元的原因。

**2. 增量 bundle（多轮离线交付）**

```bash
git fetch origin                        # 先更新基准，避免打包过期的范围
git bundle create incr.bundle origin/main..main
```

下一轮交付前，A 应先 `git fetch origin` 拿到 B 已合入的结果，新的增量范围才不会越来越臃肿（实测第二轮 bundle 仅含新提交，依赖指向 A 刚 fetch 到的 `origin/main`）。

**3. 指定分支或 tag**

```bash
git bundle create f.bundle feature-x v2.0        # 一个分支 + 一个 tag
git bundle create f.bundle refs/heads/feature-x  # 用完整 ref 名更精确
```

**4. 只传特定范围的提交**

```bash
git bundle create r.bundle main~5..main          # 最近 5 个提交
git bundle create r.bundle 43425d8..main         # 按共同祖先 SHA
git bundle create r.bundle --since="2.weeks" main  # 按时间（rev-list 语义）
```

范围端点中被排除一侧的 tip 会自动成为前置依赖。

**5. 用 bundle 更新已有仓库**
就是 3.6 的 fetch / pull：`git fetch new.bundle main:alice-main`。也可以把 bundle 注册成固定 remote（文件路径可作 URL）：`git remote add offline /path/x.bundle`，之后 `git fetch offline`——换新 bundle 时覆盖同一路径文件即可。

**6. 验证前置依赖**
`git bundle verify <file>` 是唯一权威手段：依赖满足时列出 `requires this ref` 并输出 `is okay`；不满足时点名缺失的提交并以非零码退出。批量归档场景应在接收端脚本里以退出码做闸门。

**7. 为什么增量 bundle 不能保证在任意仓库使用？**
前置依赖按 **SHA** 匹配。以下接收方都会验证失败：浅克隆（`--depth`，历史被截断）、经历过 rebase / filter-branch / reclone 的仓库（SHA 已改写）、或干脆是另一个项目。这不是 bug 而是契约——依赖行的存在就是声明"只保证在拥有这些提交的仓库中可用"。补救：请发送方扩大范围（如直接 `main` 全量）或改发完整 bundle。

### 6、与 Patch / Archive / ZIP 的对比

| 维度 | Git Bundle | Git Patch（format-patch / am） | Git Archive | ZIP / tar |
|------|-----------|-------------------------------|-------------|-----------|
| 保存的内容 | refs + packfile（对象库切片） | 提交的差异文本（邮件格式） | 某次提交的目录内容 | 任意文件的字节压缩 |
| 含提交历史 | ✅ 完整 DAG | ⚠️ 提交信息保留，但按"重放"重建 | ❌ 仅单个快照 | ❌ 无版本概念 |
| 保留提交身份 | ✅ SHA、作者、提交者、签名逐位一致 | ⚠️ 作者保留，提交者与 SHA 改变 | ❌ | ❌ |
| 离线传输 | ✅ 单文件，U 盘 / 邮件 | ✅ 纯文本，可直接贴邮件正文 | ✅ | ✅ |
| 可恢复仓库 | ✅ clone / fetch 即得完整仓库 | ⚠️ 逐个 am 重建，无分支 / ref 语义 | ❌ 只能得到工作区 | ❌ |
| 增量传输 | ✅ 范围语法原生支持 | ✅ 每提交一个补丁 | ❌ | ❌ |
| 典型场景 | 无权限 / 隔离网络交付、单文件备份 | 邮件列表工作流（如内核）、逐提交评审 | 发布源码快照 | 日常文件压缩 |

经验法则：**要"仓库对仓库"的等价传输用 bundle；要"人对人"的逐提交评审用 patch；要给别人编译用 archive/zip。**

### 7、边界与注意事项

1. **未 commit 的修改**：不包含。bundle 只打包 refs 可达的对象；工作区与暂存区的改动尚不是对象。交付前先 commit，或用 `git stash` / `git diff` 另行处理。
2. **`.gitignore` 忽略的文件**：不包含。忽略规则使这些文件从未被跟踪、不存在于对象库中；`.gitignore` 文件本身若被跟踪则会随历史打包。
3. **Git LFS 对象**：**内容不包含**。LFS 在仓库里只存指针文件（普通 blob，会进 bundle），真实大文件在 LFS 存储服务或 `.git/lfs/objects` 中。离线场景需发送方 `git lfs fetch --all` 后另行打包 `.git/lfs/objects`，接收方解包到对应位置。
4. **Submodule**：父仓库中的 gitlink（子模块的 commit SHA 记录）会随 tree 对象打包，但**子模块仓库的对象不包含在 bundle 里**。离线接收方无法仅凭父仓库 bundle 还原子模块，需单独为每个子模块制 bundle，或联机执行 `git submodule update --init`。
5. **远程仓库权限配置**：不包含。remote 定义、凭据、分支保护、hooks、`config` 都留在各自仓库中；bundle 只是数据 + 引用。clone 自 bundle 的仓库需自行 `git remote set-url origin <真实地址>`。
6. **GitHub Issues / Pull Requests**：不包含。它们存储在 GitHub 的数据库而非 Git 对象库，任何 Git 层面的传输（push、bundle、patch）都不会带走；需要迁移时应使用 GitHub 的导出工具。
7. **是否适合长期备份**：适合作为**定期全量**备份——`git bundle create backup.bundle --all` 产出的单文件可离线存放、可随时 clone 复活整个仓库。但要注意：bundle 只含 refs 可达对象（悬空提交、被删分支、`refs/stash` 这类特殊 ref 之外的状态不保证）；增量 bundle 链必须**按序保存、一个不缺**，且依赖 SHA 永不改变。稳妥策略是"增量日常 + 每隔一段时间一个独立完整的全量点"。

**参考**：[git-bundle(1) 官方文档](https://git-scm.com/docs/git-bundle) · [Git Book — Bundle 传输协议与 packfile 内部机制](https://git-scm.com/book/en/v2/Git-Internals-Packfiles)

## 总结
至此，你学会了如何通过 `Git` 管理项目的版本历史，最终将项目代码推送到 `GitHub`。整个过程包括了从初始化仓库、添加文件、提交文件到推送到远程仓库的完整步骤。通过这些操作，你便已经具备了基本的版本控制能力。

封面来源：[Git Explained in 100 Seconds](https://www.youtube.com/watch?v=hwP7WQkmECE)

