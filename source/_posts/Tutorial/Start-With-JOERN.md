---
title: Start With JOERN
date: 2026-01-16 23:02:22
tags:
  - Joern
  - Code Analysis
archive: true
categories:
  - Tutorial
---


### Joern的安装

可以使用[官方文档](https://docs.joern.io/installation/)进行安装，也可以看这个教程：[Joern安装与使用](https://blog.csdn.net/wtmdnm_/article/details/134492512?ops_request_misc=elastic_search_misc&request_id=629aef199295f22d9476f49483435e76&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~top_click~default-2-134492512-null-null.142^v102^pc_search_result_base2&utm_term=joern&spm=1018.2226.3001.4187)，但是安装Joern的时候等待时间太长，总是超时，于是使用了在[Joern官网](https://github.com/joernio/joern/releases/)下载压缩包的方式进行安装！

#### 前置检查

Joern 是基于 JVM（Java 虚拟机）运行的工具，对 Java 版本有明确要求（推荐 JDK /17），如果 Java 版本不达标或未安装，执行`./joern`时会直接报错。打开WSL终端执行以下命令检查：
```bash
java -version
```
- 若输出`openjdk version 17.x.x`等符合要求的版本，可继续；
- 若提示`command not found`，先执行以下命令安装 JDK 17：

```bash
# 1. 添加Java 17软件源
sudo add-apt-repository ppa:openjdk-r/ppa -y
sudo apt update

# 2. 安装OpenJDK 17 JDK（编译工具）
sudo apt install openjdk-17-jdk -y

# 3. 安装OpenJDK 17 JRE（运行时环境）
sudo apt install openjdk-17-jre-headless -y

# 4. 手动创建java命令软链接（解决"command not found"）
sudo rm -f /usr/bin/java  # 删除旧链接（若有）
sudo ln -s /usr/lib/jvm/java-17-openjdk-amd64/bin/java /usr/bin/java
```
```bash
# 5. 配置环境变量
sudo nano ~/.bashrc
# 在文件末尾添加以下内容（保存：Ctrl+O→回车→Ctrl+X）
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

```bash
# 6. 生效环境变量并验证
source ~/.bashrc
java -version  # 应显示17.x.x
javac -version # 应显示17.x.x
```

#### 正式安装

先进入[Joern发行版官网](https://github.com/joernio/joern/releases/)，下载`joern-cli.zip`，
```bash
# 1. 创建joern目录（已存在则无影响）
mkdir -p ~/joern
# 2. 复制Windows下载的压缩包到WSL的joern目录（请确认压缩包文件名与下载的一致）
cp /mnt/c/Downloads/joern-cli.zip ~/joern/
# 3. 进入joern目录
cd ~/joern
# 4. 解压压缩包（文件名需与下载的joern-cli.zip完全一致）
unzip joern-cli.zip
# 5. 进入解压后的核心目录
cd ~/joern/joern-cli
# 6. 启动Joern
./joern
```

{%note info%}
- 开头的`/`：表示「绝对路径」（从根目录开始）
- 结尾的`/`：表示「这是一个目录，不是文件」
- 既无开头也无结尾的`/`：表示「相对路径」（相对于当前目录）（既可以是文件也可以是目录）
{%endnote%}

若成功启动，会进入 Joern 的交互终端（出现`joern>` 提示符）看到这样的界面就代表安装完成了！

```bash
richard_11_02_06@LAPTOP-THUPDMQ0:~$ joern

     ██╗ ██████╗ ███████╗██████╗ ███╗   ██╗
     ██║██╔═══██╗██╔════╝██╔══██╗████╗  ██║
     ██║██║   ██║█████╗  ██████╔╝██╔██╗ ██║
██   ██║██║   ██║██╔══╝  ██╔══██╗██║╚██╗██║
╚█████╔╝╚██████╔╝███████╗██║  ██║██║ ╚████║
 ╚════╝  ╚═════╝ ╚══════╝╚═╝  ╚═╝╚═╝  ╚═══╝
Version: 4.0.464
Type `help` to begin


joern>
```

如果想在任意目录直接输入joern就能启动可以将 joern 加入系统环境变量：
```bash
运行
# 1. 编辑bash配置文件
nano ~/.bashrc

# 2. 在文件末尾添加这一行（指定joern脚本的绝对路径）
export PATH="$HOME/joern/joern-cli:$PATH"

# 3. 按Ctrl+O保存，按Ctrl+X退出nano编辑器

# 4. 使配置立即生效
source ~/.bashrc

# 5. 验证：任意目录输入joern即可启动
joern
```

### 快速开始

我们先提供一段可供检测的C++源代码：

```c++
#include <iostream>
#include <cstring>
#include <fstream>
#include <string>

// 全局变量
const int BUF_SIZE = 10;
char global_buf[BUF_SIZE];

// 简单类定义
class FileHandler {
private:
    std::string filename;
    std::fstream file;

public:
    // 构造函数
    FileHandler(const std::string& fname) : filename(fname) {}

    // 成员函数：打开文件（潜在空指针/权限风险）
    bool openFile(std::ios_base::openmode mode = std::ios_base::in) {
        file.open(filename.c_str(), mode);
        if (!file.is_open()) {
            std::cerr << "Failed to open file: " << filename << std::endl;
            return false;
        }
        return true;
    }

    // 成员函数：读取文件内容（潜在缓冲区风险）
    void readToBuffer(char* buf, int size) {
        if (buf == nullptr || size <= 0) {
            std::cerr << "Invalid buffer or size" << std::endl;
            return;
        }
        file.read(buf, size);
    }

    // 析构函数
    ~FileHandler() {
        if (file.is_open()) {
            file.close();
        }
    }
};

// 普通函数：字符串拷贝（典型缓冲区溢出风险）
void copyString(const char* input) {
    // 风险点：未检查input长度，可能超出global_buf容量
    strcpy(global_buf, input);
    std::cout << "Copied string: " << global_buf << std::endl;
}

// 主函数
int main(int argc, char* argv[]) {
    // 1. 简单条件判断+命令行参数处理
    if (argc < 2) {
        std::cerr << "Usage: " << argv[0] << " <input_string> [filename]" << std::endl;
        return 1;
    }

    // 2. 调用有风险的字符串拷贝函数
    copyString(argv[1]);

    // 3. 类实例化+文件操作
    if (argc >= 3) {
        FileHandler fh(argv[2]);
        if (fh.openFile()) {
            char local_buf[BUF_SIZE];
            fh.readToBuffer(local_buf, BUF_SIZE);
            std::cout << "Read from file: " << local_buf << std::endl;
        }
    }

    // 4. 空指针操作（潜在崩溃风险）
    char* null_ptr = nullptr;
    if (argc == 4) {
        // 风险点：解引用空指针
        *null_ptr = 'a';
    }

    return 0;
}
```

同样我们可以先使用`help`指令来查看系统级的一些指令：

```bash
joern> help
val res12: Helper = Welcome to the interactive help system. Below you find
a table of all available top-level commands. To get
more detailed help on a specific command, just type

`help.<command>`.

Try `help.importCode` to begin with.
┌────────────────┬────────────────────────────────────────────────┬─────────────────────────┐
│command         │description                                     │example                  │
├────────────────┼────────────────────────────────────────────────┼─────────────────────────┤
│close           │Close project by name                           │close(projectName)       │
│cpg             │CPG of the active project                       │cpg.method.l             │
│delete          │Close and remove project from disk              │delete(projectName)      │
│exit            │Exit the REPL                                   │                         │
│importCode      │Create new project from code                    │importCode("example.jar")│
│importCpg       │Create new project from existing CPG            │importCpg("cpg.bin.zip") │
│open            │Open project by name                            │open("projectName")      │
│openForInputPath│Open project for input path                     │                         │
│project         │Currently active project                        │project                  │
│run             │Run analyzer on active CPG                      │run.securityprofile      │
│save            │Write all changes to disk                       │save                     │
│switchWorkspace │Close current workspace and open a different one│                         │
│workspace       │Access to the workspace directory               │workspace                │
└────────────────┴────────────────────────────────────────────────┴─────────────────────────┘
```

使用`cpg.`+`Tab`来查看`cpg`相关 API 操作：

```bash
joern> cpg.
!=                          close                       hashCode                    ne                   ##                          closureBinding              help                        nn                   #>                          comment                     helpVerbose                 notify                #>>                         configFile                  id                          notifyAll             #|                          continue                    identifier                  parameter             #|^                         controlStructure            ids                         ret                    ->                          cpg                         ifBlock                     runtimeChecked       ==                          declaration                 imports                     switchBlock           all                         dependency                  isInstanceOf                synchronized         annotation                  doBlock                     jumpLabel                   tag                   annotationLiteral           dotCallGraph                jumpTarget                  tagNodePair           annotationParameter         dotTypeHierarchy            keyValuePair                templateDom           annotationParameterAssign   elseBlock                   literal                     throws               argument                    ensuring                    local                       toString             arithmetic                  eq                          member                      tryBlock             arrayAccess                 equals                      metaData                    typ                   arrayInitializer            expression                  method                      typeArgument         asInstanceOf                fieldAccess                 methodParameterIn           typeDecl             assignment                  fieldIdentifier             methodParameterOut          typeParameter         astNode                     file                        methodRef                   typeRef               binding                     finding                     methodRefWithName           unknown               block                       forBlock                    methodReturn                wait                 break                       formatted                   modifier                    whileBlock           call                        getClass                    moduleVariables             wrappedCpg           callRepr                    goto                        namespace                   →                     cfgNode                     graph                       namespaceBlock
```



这里我使用的是wsl2，我们可以将待检测的源代码放在windows中，在`joern`中导入代码进行检测：

```bash
joern> val cpg=importCode("/mnt/e/test-project/test_1/")
Using generator for language: NEWC: CCpgGenerator
Creating project `test_11` for code at `/mnt/e/test-project/test_1/`
=======================================================================================================
Invoking CPG generator in a separate process. Note that the new process will consume additional memory.
If you are importing a large codebase (and/or running into memory issues), please try the following:
1) exit joern
2) invoke the frontend: /home/richard_11_02_06/joern/joern-cli/c2cpg.sh -J-Xmx3970m /mnt/e/test-project/test_1/ --output /home/richard_11_02_06/joern/joern-cli/workspace/test_11/cpg.bin.zip
3) start joern, import the cpg: `importCpg("path/to/cpg")`
=======================================================================================================

moving cpg.bin.zip to cpg.bin because it is already a database file
Creating working copy of CPG to be safe
Loading base CPG from: /home/richard_11_02_06/joern/joern-cli/workspace/test_11/cpg.bin.tmp
Code successfully imported. You can now query it using `cpg`.
For an overview of all imported code, type `workspace`.
Adding default overlays to base CPG
The graph has been modified. You may want to use the `save` command to persist changes to disk.  All changes will also be saved collectively on exit
The graph has been modified. You may want to use the `save` command to persist changes to disk.  All changes will also be saved collectively on exit
val cpg: io.shiftleft.codepropertygraph.generated.Cpg = Cpg[Graph[463 nodes]]
```

事实上这里使用的都是Scala语法，我们可以将Scala代码直接放在这里运行！ 

- `cpg.method.l.size`：获取函数数量

```bash
joern> println(s"代码中函数总数：${cpg.method.l.size}")
代码中函数总数：31
```

- `cpg.method.name.l.foreach`：查看所有函数名

```bash
joern> cpg.method.name.l.foreach(name => println(s"函数名：$name"))
函数名：FileHandler
函数名：openFile
函数名：readToBuffer
函数名：~FileHandler
函数名：<global>
函数名：copyString
函数名：main
函数名：<global>
函数名：close
函数名：<operator>.shiftLeft
函数名：<operator>.addressOf
函数名：<operator>.logicalNot
函数名：<operator>.indirectFieldAccess
函数名：<operator>.lessThan
函数名：strcpy
函数名：is_open
函数名：<operator>.indirectIndexAccess
函数名：<operator>.fieldAccess
函数名：<operator>.indirection
函数名：c_str
函数名：<operator>.lessEqualsThan
函数名：read
函数名：<operator>.alloc
函数名：FileHandler
函数名：open
函数名：<operator>.logicalOr
函数名：<operator>.equals
函数名：<operator>.greaterEqualsThan
函数名：openFile
函数名：<operator>.arrayInitializer
函数名：<operator>.assignment
```

- `cpg.file.l`：查询并列出代码属性图（CPG）中所有 File 类型节点

```bash
joern> cpg.file.l
val res7: List[io.shiftleft.codepropertygraph.generated.nodes.File] = List(
  File(
    code = "<empty>",
    columnNumber = None,
    content = "<empty>",
    hash = None,
    lineNumber = None,
    name = "test_1/test_1.cpp",
    offset = None,
    offsetEnd = None,
    order = 0
  ),
  File(
    code = "<empty>",
    columnNumber = None,
    content = "<empty>",
    hash = None,
    lineNumber = None,
    name = "<includes>",
    offset = None,
    offsetEnd = None,
    order = 1
  ),
  File(
    code = "<empty>",
    columnNumber = None,
    content = "<empty>",
    hash = None,
    lineNumber = None,
    name = "<unknown>",
    offset = None,
    offsetEnd = None,
    order = 0
  )
)
```

### 节点查询进阶

&emsp;&emsp;Joern 的 CPG 是一个融合了 **AST（抽象语法树）、CFG（控制流图）、DDG（数据依赖图）、PDG（程序依赖图）、CG（调用图）** 的多层图结构。掌握不同节点类型的查询是开展深度分析的基础。

{%note primary%}
**为什么 CPG 比单一 IR 更好用？**
传统静态分析往往要在 AST、CFG、DDG 之间来回切换，而 Joern 把它们压缩进同一张图，因此你可以在一行查询中混用「结构 + 控制流 + 数据流」三类语义。例如 `cpg.call.name("strcpy").inAst.isControlStructure` 就同时利用了 AST 和 CFG 两个维度。
{%endnote%}

#### 查询函数调用节点（Call）

`cpg.call.l` 返回代码中所有函数调用节点，常用于排查危险函数、统计 API 使用情况：

```bash
joern> cpg.call.name.l
val res8: List[String] = List(
  <operator>.assignment, <operator>.lessThan, strcpy, operator.fieldAccess,
  c_str, open, is_open, operator.logicalOr, read, std::ios_base::in, ...
)
```

如果只关心用户代码中的「危险函数」，可以加上 `name` 过滤：

```bash
joern> cpg.call.name("strcpy|strcat|sprintf|gets|system|popen").l
```

{%note info%}
**常用过滤写法**
- `cpg.call.name("strcpy")` — 精确匹配
- `cpg.call.name("strcpy.*")` — 正则前缀匹配
- `cpg.call.nameNot("<operator>.*")` — 排除所有内部运算符，只看真实 API
- `.lineNumber.l` — 只取行号
- `.file.name.l` — 只取所在文件
{%endnote%}

#### 查询字面量、局部变量与类型

```bash
# 查询所有字符串字面量（常用于查找硬编码口令、URL、IP）
joern> cpg.literal.code(".*\".*\".*").code.l

# 列出所有局部变量
joern> cpg.local.name.l

# 列出所有用户自定义类型
joern> cpg.typeDecl.name.l
```

例如，我们可以用一行查询快速发现代码里所有的「魔术字符串」：

```bash
joern> cpg.literal.where(_.code(".*\".*\"")).map(l => (l.lineNumber, l.code)).l
```

#### 查询 AST 子树（按方法/行号定位）

```bash
# 查看 main 函数完整 AST
joern> cpg.method.name("main").ast.l

# 查看第 167 行（strcpy 那一行）的 AST 节点
joern> cpg.method.name("copyString").ast.isCall.lineNumber(167).l
```

### 漏洞模式检测实战

&emsp;&emsp;Joern 真正强大的地方在于「**用一段查询表达一类漏洞**」。下面我们用同一份 C++ 代码，演示四类常见的检测场景。

{%note warning%}
**先理解「漏洞 ≠ 误报」**
下列查询返回的是「**疑似风险点**」，是否真正可利用还需要结合可达性、约束条件人工确认。一个良好的工作流是：**模式匹配先粗筛 → 数据流再精筛 → 人工终审**。
{%endnote%}

#### 案例一：检测危险函数调用（缓冲区溢出风险点）

`strcpy` 不检查长度，是经典的缓冲区溢出源头。我们可以这样定位：

```bash
joern> cpg.call.name("strcpy").map(c =>
  (c.method.name, c.lineNumber, c.code, c.argument.code.l)
).l
```

输出示例：
```
List((copyString, 167, strcpy(global_buf, input), List(global_buf, input)))
```

可以直接得出：**`copyString` 函数第 167 行调用了 `strcpy`，写入目标是 `global_buf`，数据来源是 `input` 参数**——这就是一个潜在溢出点。

#### 案例二：检测空指针解引用

示例代码中存在典型空指针解引用（`*null_ptr = 'a'`），我们可以通过「**赋值运算符的左侧为解引用操作**」来定位：

```bash
joern> cpg.call.name("<operator>.assignment")
       .where(_.argument(1).isCall.name("<operator>.indirection"))
       .map(c => (c.method.name, c.lineNumber, c.code)).l
```

如果想进一步追溯 `null_ptr` 是否真的可能为 `NULL`，可以结合数据流分析（见下一节）。

#### 案例三：检测未检查返回值的文件操作

`file.open()` 失败后必须检查 `is_open()`，我们可以反向查找「**调用了 open 但同函数内没有 is_open 判断**」的位置：

```bash
joern> cpg.call.name("open").whereNot(_.method.call.name("is_open"))
       .map(c => (c.method.name, c.lineNumber)).l
```

#### 案例四：批量检测——使用 Joern 内置 Security Profile

Joern 自带一个开箱即用的安全分析器 `run.securityprofile`，会对当前 CPG 跑一遍内置规则集：

```bash
joern> run.securityprofile
```

跑完后通过 `cpg.finding.l` 查看所有发现项：

```bash
joern> cpg.finding.map(f => (f.kinds.headOption, f.file.name.headOption, f.lineNumber)).l
```

### 数据流分析（Source → Sink）

&emsp;&emsp;数据流分析是 Joern 的核心能力之一，用于回答「**污点数据能否从某处流到危险点**」这种典型安全问题。

{%note info%}
**核心三要素（污点分析模型）**
- **Source（源）**：不可信数据进入程序的位置，如 `argv`、`read()`、`recv()`、配置文件读取等
- **Sink（汇）**：危险操作发生的位置，如 `strcpy`、`system`、`sql.execute`、`free` 等
- **Flow（流）**：数据从 Source 到 Sink 的传播路径，包括赋值、传参、运算等
{%endnote%}

#### 一个完整的污点分析示例

针对示例代码，我们想知道：**`argv[1]`（外部输入）能否流到 `strcpy` 的第二个参数？** 如果能，就构成了一条「命令行参数 → 缓冲区溢出」的攻击链。

```scala
// 1. 定义 source：所有 main 函数的 argv 取下标操作
val source = cpg.method.name("main").ast.isCall
              .name("<operator>.indirectIndexAccess")
              .where(_.argument(2).code("1"))

// 2. 定义 sink：strcpy 的第二个参数
val sink = cpg.call.name("strcpy").argument(2)

// 3. 跑可达性分析
sink.reachableByFlows(source).p
```

输出会以路径列表的形式给出，每一步都标注所在文件、行号和代码片段：

```
________________________________________________________________________________________
| nodeType   | tracked | lineNumber | method      | file              | code                |
|=======================================================================================|
| Call       | argv[1] | 179        | main        | test_1/test_1.cpp | argv[ 1 ]           |
| Call       | argv[1] | 179        | main        | test_1/test_1.cpp | copyString( argv[1] |
| MethodRef | input   | 164        | copyString | test_1/test_1.cpp | void copyString(...)|
| Call       | input   | 167        | copyString | test_1/test_1.cpp | strcpy(..., input)  |
```

这就完整还原了「`main` 接收 `argv[1]` → 传给 `copyString` → 落入 `strcpy` 写入 `global_buf`」的危险路径。

{%note info%}
**关键 API 速查**
- `reachableBy(source)` — 返回 bool，能否到达
- `reachableByFlows(source)` — 返回完整路径
- `.p` / `.p-lg` — pretty-print，前者精简后者详细
- `.l` — 转 List，方便后续 Scala 处理
{%endnote%}

### 控制流与调用图分析

#### 调用图（Call Graph）：谁调用了危险函数？

```bash
# 查找所有直接调用 strcpy 的 caller
joern> cpg.method.name("strcpy").caller.name.l
# 反过来：strcpy 调用了什么（库函数链）
joern> cpg.method.name("strcpy").callee.name.l
```

#### 控制流：定位 if/while 的条件分支

```bash
# 列出所有 if 分支的条件表达式
joern> cpg.controlStructure.isIf.condition.code.l
```

示例代码会返回 `argc < 2`、`argc >= 3`、`argc == 4` 三个判断——结合前面的空指针解引用可以发现：`*null_ptr = 'a'` 仅在 `argc == 4` 时执行，这有助于评估漏洞的可达性。

### 查询结果导出与脚本化

&emsp;&emsp;交互式 REPL 适合探索，但实际工程中往往需要批量扫描、生成报告。Joern 提供了几种脚本化方式。

{%note success%}
**何时用哪种方式？**
- **REPL**：探索阶段、临时调试、规则原型验证
- **`.sc` 脚本 + `joern --script`**：CI/CD 流水线、批量扫描多个项目
- **`joern-parse` + `joern-scan`**：复用官方规则库，做「一键体检」
- **`importCpg`**：CPG 已生成、需要多次查询的大项目（节省前端解析时间）
{%endnote%}

#### 方式一：将查询写入 `.sc` 脚本，命令行批量执行

在 `joern-cli/` 目录下新建 `scan.sc`：

```scala
// scan.sc
@main def exec(inputPath: String) = {
  loadCpg(inputPath)
  val dangerous = cpg.call.name("strcpy|strcat|sprintf|gets|system|popen")
    .map(c => Map(
      "func"  -> c.method.name.headOption.getOrElse(""),
      "line"  -> c.lineNumber.getOrElse(-1),
      "code"  -> c.code,
      "file"  -> c.file.name.headOption.getOrElse("")
    )).l

  import java.io.PrintWriter
  new PrintWriter("report.json") {
    write(ujson.write(dangerous, indent = 2))
    close()
  }
  println(s"[+] Found ${dangerous.size} suspicious calls, saved to report.json")
}
```

命令行执行：

```bash
./joern --script scan.sc --param inputPath=/mnt/e/test-project/test_1/
```

#### 方式二：使用 `joern-parse` + `joern-scan`

```bash
# 仅生成 CPG（不进入 REPL）
./joern-parse /mnt/e/test-project/test_1/ --output cpg.bin

# 用官方规则库扫描
./joern-scan --cpg cpg.bin
```

`joern-scan` 自带一个**漏洞规则包**（位于 `joern-cli/joern-cli/src/main/resources/bundles`），可以直接复用。

#### 方式三：交互式会话保存结果

REPL 中可以直接用 Scala 写文件：

```bash
joern> import java.io._
joern> val pw = new PrintWriter("findings.txt")
joern> cpg.call.name("strcpy").foreach(c =>
         pw.println(s"${c.file.name.headOption} : ${c.lineNumber} : ${c.code}"))
joern> pw.close()
```

### 完整案例：仿真实 CVE 的检测脚本

&emsp;&emsp;我们以「命令注入」为例，模拟一次真实漏洞挖掘。假设要找的漏洞模式是：**外部输入流向 `system/popen/exec*` 等命令执行函数**。我们可以写一段通用查询：

```scala
val sources = cpg.method.name("main").ast.isCall
                .name("<operator>.indirectIndexAccess")  // argv[i]
val sinks   = cpg.call.name("system|popen|execl.*|execv.*")

val flows = sinks.reachableByFlows(sources).l
println(s"[+] 命令注入路径数：${flows.size}")
flows.foreach(_.p)
```

把这段代码套到任意 C/C++ 项目上，就能快速筛出一批疑似命令注入的位置，再人工复核即可。

{%note primary%}
**举一反三：替换 Source/Sink 即可复用模板**

| 漏洞类型 | Source 示例 | Sink 示例 |
| --- | --- | --- |
| 命令注入 | `argv`、`getenv`、`fgets` | `system`、`popen`、`execl*` |
| SQL 注入 | HTTP 参数、表单字段 | `mysql_query`、`sqlite_exec` |
| 路径穿越 | 用户输入字符串 | `open`、`fopen`、`ifstream` 构造 |
| 释放后使用 | `free(p)` 的实参 | 对 `p` 的后续解引用 |
| 整数溢出 | `atoi`、`strtol` | 内存分配函数 `malloc`、`new[]` |
{%endnote%}

{%note info%}
**Joern 官方维护的漏洞模式库（建议参考）**
- [Queries](https://queries.joern.io/) — 在线漏洞查询库，覆盖 CWE-78/89/120/416 等常见类别
- [joern-scan built-in bundles](https://github.com/joernio/joern/tree/main/joern-cli/joern-cli/src/main/resources/bundles) — 可直接复用的规则脚本
{%endnote%}

### 工作区与项目管理

&emsp;&emsp;Joern 用 workspace 管理多个项目，常用命令如下：

```bash
# 查看当前 workspace 下所有已导入项目
joern> workspace

# 切换激活的项目
joern> open("test_11")

# 关闭但不删除
joern> close("test_11")

# 关闭并从磁盘删除（谨慎使用）
joern> delete("test_11")

# 保存对 CPG 的修改（添加 overlay 后建议执行）
joern> save
```

每次 `importCode` 都会在 `~/joern/joern-cli/workspace/<projectName>/` 下生成 `cpg.bin`，再次进入时无需重新解析。

{%note danger%}
**`delete` 不可恢复！**
`delete("xxx")` 会**同时关闭项目并删除磁盘上的 CPG 文件**，包括所有 overlay 和已保存的查询结果。生产环境请优先使用 `close`，确认无用再 `delete`。
{%endnote%}

### 常见问题与技巧

{%note warning%}
**踩坑速查表**
1. **导入大项目 OOM**：先用 `c2cpg.sh -J-Xmx8g ...` 单独生成 CPG，再用 `importCpg` 加载，避免 REPL 内存压力。
2. **路径含空格/中文**：Scala 字符串中需要转义，或使用三重引号 `"""/mnt/e/my project/"""`。
3. **查询速度慢**：先用 `.name(...)`、`.lineNumber(...)` 等高选择性条件缩窄范围，再做 `.reachableByFlows`。
4. **修改默认 JXmx**：编辑 `joern`/`joern.bat` 启动脚本里的 `JAVA_OPTS`。
5. **多语言支持**：`importCode` 会自动识别语言；若识别失败可显式指定，如 `importCode("path/to/py", "python")`。
{%endnote%}

