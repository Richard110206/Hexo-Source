---
title: Debugging and Profiling
date: 2026-04-01 22:10:12
tags:
  - Debugging
  - Profiling
category: Tutorial
category_bar: true
archive: true
---
> A golden rule in programming is that code does not do what you expect it to do, but what you tell it to do.

&emsp;&emsp;程序出 bug 是日常，而**调试**和**性能分析**就是定位问题与优化程序的两种核心手段：前者解决"程序为什么不对"，后者解决"程序为什么慢/为什么吃内存"。本篇参考 [MIT Missing Semester — Debugging and Profiling](https://missing.csail.mit.edu/2020/debugging/) 的脉络，整理从打印调试、调试器、专用工具到性能分析的完整工具链，以 C/C++ 在类 Unix 系统下的实践为主。

{% note info %}
**本篇组织**：第一章是日志与打印调试 → 第二章是调试器 LLDB/GDB → 第三章是专用工具（系统调用追踪、网络抓包、Sanitizers、Core Dump、静态分析）→ 第四章是性能分析（CPU / 内存 / 火焰图）→ 第五章是资源监控。
{% endnote %}

## 一、调试的前置准备：日志与打印

&emsp;&emsp;当我们遇到问题时，最朴素也最有效的两种手段是：

- 在适当的地方添加 `printf` / `cout` 打印语句
- 使用程序中的日志记录（logging）

&emsp;&emsp;相较于裸打印，**日志库**的优势在于：

- 能定向到不同的输出位置（控制台、文件、远程日志服务器）
- 能设置严重程度级别（`INFO`、`DEBUG`、`WARN`、`ERROR`、`FATAL`），并按级别过滤输出
- 支持对日志进行**结构化记录**（如 JSON），便于日后检索与统计
- 可以通过配置文件动态开关，不需要重新编译

{% note info %}
常见的 C++ 日志库：`spdlog`、`glog`、`log4cpp`；Python 中则使用内置 `logging` 模块。
{% endnote %}

{% note warning %}
**调试策略**：日志只能告诉我们"程序做了什么"。当问题**无法稳定复现**（如只在生产环境偶发）时，优先在关键路径上加上 `DEBUG` 级别的日志，下次出现时才有线索可查——这是 Missing Semester 反复强调的做法。
{% endnote %}

&emsp;&emsp;但日志只能告诉我们"程序做了什么"，要观察"程序正在做什么"——尤其是定位崩溃位置、检查变量值、跟踪调用栈——就需要**调试器（Debugger）**。

## 二、调试器：LLDB / GDB

&emsp;&emsp;调试器允许我们在程序执行时与之交互，主要能力包括：

- 在到达某一行时停止执行（断点）
- 逐条执行单个指令（单步）
- 检查、修改变量的值
- 查看调用栈（backtrace）
- 满足条件时停止执行（条件断点）

### （一）编译时带调试信息

&emsp;&emsp;如果我们修改了源程序，必须退出 LLDB/GDB，**重新编译一次**程序再进行调试——原窗口里运行的是旧的二进制文件，无法直接用于新版本的程序。

```bash
vim debug.cpp
g++ -g -O0 -o account_debug debug.cpp
```

- `-g`：**核心调试参数**，向可执行文件中嵌入调试信息（行号、变量名、函数名等）。没有它，LLDB/GDB 无法定位源码位置；
- `-O0`：关闭优化。开启优化（`-O2`、`-O3`）后，变量可能被优化掉、语句顺序被打乱，调试时会出现"变量值不可用""单步乱跳"等现象；
- `-o account_debug`：指定输出文件名（省略则默认 `a.out`）；
- `debug.cpp`：待编译的源文件。

{% note warning %}
开启 `-O2` 及以上优化时，编译器可能：
1. 把变量直接放进寄存器，导致 `print` 显示 `<optimized out>`；
2. 内联函数或重排指令，导致单步执行顺序与源码不一致。

调试时建议始终使用 `-O0 -g`。
{% endnote %}

### （二）启动调试器

```bash
lldb ./account_debug
```

&emsp;&emsp;由于我使用的是 macOS，这里用系统自带的 **LLDB** 演示（Linux 下用 GDB，命令大致相同，文末附有对照表）。

### （三）基础流程：运行、断点、继续

- `run`（简写 `r`）：从 `main` 函数开始重新启动程序
  - 没有断点：完整运行到底
  - 有断点：运行到断点停止

```bash
(lldb) target create "./account_debug"
Current executable set to '/Users/richard/test/account_debug' (arm64).
(lldb) r
Process 8236 launched: '/Users/richard/test/account_debug' (arm64)
ID: 1, Name: Alice, Balance: 1000.5
ID: 2, Name: Bob, Balance: 500.2
Process 8236 exited with status = 0 (0x00000000) 
```

- `breakpoint set --file debug.cpp --line 25`（简写 `b debug.cpp:25`）：在指定文件的某行设断点
- `continue`（简写 `c`）：从暂停处"一直运行"，直到遇到下一个暂停条件（**断点 / 程序结束 / 崩溃**）

```bash
(lldb) b debug.cpp:25
Breakpoint 1: where = account_debug`main + 444 at debug.cpp:27:5, address = 0x00000001000006a4
(lldb) r
Process 42021 launched: '/Users/richard/test/account_debug' (arm64)
ID: 1, Name: Alice, Balance: 1000.5
ID: 2, Name: Bob, Balance: 500.2
Process 42021 stopped
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
    frame #0: 0x00000001000006a4 account_debug`main at debug.cpp:27:5
Target 0: (account_debug) stopped.
(lldb) p accountList.size()
(std::vector<Account>::size_type) 2
(lldb) c
Process 42021 resuming
Process 42021 exited with status = 0 (0x00000000) 
```

### （四）查看变量与表达式

- `frame variable`（简写 `fr v`）：打印当前栈帧中**所有可见变量**的完整值

```bash
(lldb) frame variable
(std::vector<Account>) accountList = size=2 {
  [0] = (accountId = 1, userName = "Alice", accountBalance = 1000.5)
  [1] = (accountId = 2, userName = "Bob", accountBalance = 500.19999999999999)
}
```

- `print <expr>`（简写 `p`）：打印单个表达式（可调用函数、做运算）

```bash
(lldb) p accountList[0].accountBalance
(double) 1000.5
(lldb) p accountList.size() + 1
(unsigned long) 3
```

- `expression <expr>`（简写 `expr` / `e`）：**修改变量值**，用于在不重启程序的前提下尝试不同的输入

```bash
(lldb) expr accountList[0].accountBalance = 0.0
(double) $0 = 0
(lldb) p accountList[0].accountBalance
(double) 0
```

{% note info %}
**修改内存中的值后无需重编译**——这正是调试器最强大的地方。可以快速验证"如果把 balance 改成 0，程序会走哪个分支"。
{% endnote %}

### （五）单步执行

| 命令 | 简写 | 含义 |
| --- | --- | --- |
| `step` | `s` | **单步进入**：执行一行，若是函数调用则进入函数体 |
| `next` | `n` | **单步跳过**：执行一行，把函数调用整体当作一步 |
| `finish` | `f` | **单步跳出**：执行到当前函数返回 |
| `until <line>` | `u` | 执行到指定行（常用于跳出循环） |
| `stepi` | `si` | 单条机器指令（汇编级） |
| `nexti` | `ni` | 同上，但跳过 call 指令 |

```bash
(lldb) n
Process 42021 stopped
* thread #1, stop reason = step over
    frame #0: account_debug`main at debug.cpp:28:5
```

{% note info %}
**记忆口诀**：`step` = 进入函数（深入）；`next` = 跳过函数（横向）；`finish` = 跳出函数（返回）。
{% endnote %}

### （六）调用栈

- `thread backtrace`（简写 `bt`）：打印当前线程的调用栈，**定位崩溃点必备**

```bash
(lldb) bt
* thread #1, queue = 'com.apple.main-thread', stop reason = breakpoint 1.1
  * frame #0: 0x00000001000006a4 account_debug`main at debug.cpp:27:5
    frame #1: 0x0000000183ef0273 dyld`start + 1807
```

- `frame select 2`（简写 `f 2`）：切换到第 2 号栈帧
- `up` / `down`：向栈底 / 栈顶移动一帧

### （七）断点管理

- `breakpoint list`（简写 `br l`）：查看所有已设置的断点

```bash
(lldb) br l
Current breakpoints:
1: file = 'debug.cpp', line = 15, exact_match = 0, locations = 1
  1.1: where = account_debug`main + 24 at debug.cpp:16:26, address = account_debug[0x0000000100000500], unresolved, hit count = 0 

2: file = 'debug.cpp', line = 25, exact_match = 0, locations = 1
  2.1: where = account_debug`main + 444 at debug.cpp:27:5, address = account_debug[0x00000001000006a4], unresolved, hit count = 0 
```

- `breakpoint delete 1`（简写 `br del 1`）：移除编号为 1 的断点

```bash
(lldb) br del 1
1 breakpoints deleted; 0 breakpoint locations disabled.
```

- `breakpoint disable 1` / `breakpoint enable 1`：临时禁用 / 启用，不删除

#### 条件断点

&emsp;&emsp;只在某个条件成立时才停下，对"循环到第 N 次出错""特定输入才崩溃"的场景极其有用：

```bash
(lldb) b debug.cpp:27
Breakpoint 1: ...
(lldb) breakpoint modify --condition 'i == 100' 1
# 或一行写完：
(lldb) b debug.cpp:27 -c 'i == 100'
```

{% note info %}
**条件断点的威力**：在循环中第 100 万次迭代才出错时，没有条件断点意味着手动 `continue` 100 万次——而加上 `-c 'i == 1000000'`，一次到位。
{% endnote %}

#### 函数断点

&emsp;&emsp;不指定文件行号，按**符号名**下断点（包括所有重载）：

```bash
(lldb) b Account::deposit
(lldb) b foo                 # 全局函数 foo
(lldb) rbreak ^Account::     # 正则匹配所有以 Account:: 开头的函数
```

#### 观察点（Watchpoint）

&emsp;&emsp;断点关注的是"**执行流到达某点**"，观察点关注的是"**某个变量被修改**"——排查"数据怎么被改坏了"时几乎是唯一手段：

```bash
(lldb) watchpoint set variable accountList[0].accountBalance
Watchpoint created: Watchpoint 1: addr = ... size = 8 ...
New value: 1000.5

(lldb) c
Process 42021 resuming
Process 42021 stopped
* thread #1: stop reason = watchpoint 1
    old value: 1000.5
    new value: 0
```

### （八）LLDB ↔ GDB 命令对照表

| 操作 | LLDB | GDB |
| --- | --- | --- |
| 运行 | `run` / `r` | `run` / `r` |
| 继续 | `continue` / `c` | `continue` / `c` |
| 单步进入 | `step` / `s` | `step` / `s` |
| 单步跳过 | `next` / `n` | `next` / `n` |
| 单步跳出 | `finish` / `f` | `finish` / `fin` |
| 打印变量 | `frame variable` / `fr v` | `info locals` |
| 打印表达式 | `print` / `p` | `print` / `p` |
| 修改变量 | `expression` / `e` | `set var` |
| 调用栈 | `thread backtrace` / `bt` | `backtrace` / `bt` |
| 设断点 | `breakpoint set` / `b` | `break` / `b` |
| 列出断点 | `breakpoint list` / `br l` | `info breakpoints` / `i b` |
| 条件断点 | `b file:line -c 'cond'` | `b file:line if cond` |
| 观察点 | `watchpoint set variable` | `watch` |
| 附着到进程 | `process attach --pid PID` | `attach PID` |

## 三、专用调试工具

&emsp;&emsp;调试器解决"逻辑错误"，但有些问题——**内存越界、用后释放、竞态条件**——光靠断点很难复现。下面是几类专门工具：

### （一）系统调用追踪：strace / ltrace / dtrace

&emsp;&emsp;当程序行为异常但又看不出哪儿错时，先看看它**对系统做了什么**——打开了哪些文件、连接了哪个地址、读了什么：

```bash
# Linux：追踪系统调用
strace -f -e trace=openat,connect,read ./account_debug

# 追踪库函数调用
ltrace ./account_debug

# macOS：使用 dtrace（需要 root）
sudo dtrace -n 'syscall::open:entry { @[copyinstr(arg0)] = count() }'
```

{% note info %}
`strace` 的常用参数：
- `-f`：追踪子进程
- `-e trace=...`：只看某类调用（`open`、`network`、`file` 等）
- `-p PID`：附着到正在运行的进程
- `-c`：统计每个调用的次数和耗时
- `-y`：把 fd 显示为对应文件路径
{% endnote %}

### （二）网络抓包：tcpdump / Wireshark

&emsp;&emsp;"为什么连不上服务器""为什么对方收不到我的包"——这类问题最直接的办法是**抓包**：

```bash
# 抓 80 端口的包并打印 ASCII
sudo tcpdump -i any -n -A 'port 80'

# 抓到文件，再用 Wireshark 打开看
sudo tcpdump -i any -w out.pcap 'host example.com and port 443'
wireshark out.pcap
```

{% note warning %}
`tcpdump` 不解析协议、不显示包内容；想看 HTTP / TLS 报文细节，把数据导成 `.pcap` 后用 **Wireshark** 打开。
{% endnote %}

### （三）Valgrind：内存错误检测

&emsp;&emsp;Valgrind 是 Linux 上的内存调试神器，能在**不重编译**程序的情况下检查：

- 读写未初始化内存
- 读写已释放内存（use-after-free）
- 内存泄漏（definitely lost / indirectly lost）
- 非法读写（heap buffer overflow）

```bash
valgrind --leak-check=full --show-leak-kinds=all ./account_debug
```

输出示例：

```
==12345== HEAP SUMMARY:
==12345==     in use at exit: 72 bytes in 1 blocks
==12345==   total heap usage: 5 allocs, 4 frees, 73,224 bytes allocated
==12345== 
==12345== 72 bytes in 1 blocks are definitely lost in loss record 1 of 1
==12345==    at 0x4848899: malloc (vg_replace_malloc.c:431)
==12345==    by 0x401156: createAccount (debug.cpp:12)
==12345==    by 0x4011D4: main (debug.cpp:30)
```

{% note warning %}
Valgrind 会让程序慢 **20~50 倍**，不适合测试性能。要用它做性能分析，请用 `callgrind` 子工具，再用 `KCachegrind` 查看调用图。
{% endnote %}

### （四）Sanitizers：编译期注入的轻量检查

&emsp;&emsp;由 GCC/Clang 内置，比 Valgrind 快一个数量级（仅 2x 左右减速），是现代 C/C++ 项目的主流选择：

| 工具 | 编译参数 | 检测内容 |
| --- | --- | --- |
| AddressSanitizer | `-fsanitize=address` | 堆/栈/全局越界、use-after-free、double-free |
| UndefinedBehaviorSanitizer | `-fsanitize=undefined` | 整数溢出、空指针解引用、除零等 |
| ThreadSanitizer | `-fsanitize=thread` | 数据竞争（data race） |
| MemorySanitizer | `-fsanitize=memory` | 读取未初始化内存 |
| LeakSanitizer | `-fsanitize=leak` | 内存泄漏（通常随 ASan 一起启用） |

```bash
g++ -g -O1 -fsanitize=address,undefined -fno-omit-frame-pointer \
    -o account_asan debug.cpp
./account_asan
```

崩溃时的报错非常直观：

```
==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x603000000034
READ of size 4 at 0x603000000034 thread T0
    #0 0x4011a0 in main debug.cpp:28:15
    #1 0x7f... in __libc_start_main ...
```

{% note info %}
建议在 CI / 单元测试中始终开启 `-fsanitize=address,undefined` 编译一份，跑完测试再回归到正常构建。
{% endnote %}

### （五）Core Dump：崩溃后的事后分析

&emsp;&emsp;程序崩溃时，操作系统可以把当时的内存映像写到磁盘（**core 文件**），再用调试器加载分析：

```bash
# 开启 core dump（Linux）
ulimit -c unlimited

./account_debug
# Segmentation fault (core dumped)

lldb ./account_debug -c core
# 或 gdb：gdb ./account_debug core
(lldb) bt   # 直接看到崩溃栈
```

{% note info %}
**生产环境必备**：守护进程崩溃后通常不会停在原地等待调试。开 core dump 后，每次崩溃都会留下"现场快照"，事后用 `bt` 一目了然。
{% endnote %}

### （六）静态分析：在运行前就发现问题

&emsp;&emsp;调试器是运行时工具，但**很多 bug 不用跑就能发现**——这是静态分析的舞台：

| 语言 | 工具 | 用途 |
| --- | --- | --- |
| C / C++ | `clang-tidy`、`cppcheck` | 未初始化变量、内存泄漏、风格问题 |
| C / C++ | `clang --analyze` | 编译器级别的静态检查 |
| Python | `pyflakes`、`pylint` | 未使用变量、导入错误 |
| Python | `mypy` | 类型检查 |
| Shell | `shellcheck` | shell 脚本反模式 |
| Rust | `cargo clippy` | Rust 官方 lint |

```bash
# C++ 静态检查
clang-tidy debug.cpp -- -std=c++20

# Shell 脚本检查
shellcheck deploy.sh

# Python 类型检查
mypy server.py
```

{% note info %}
**Missing Semester 的建议**：把静态分析集成进编辑器（保存即跑）和 CI（PR 检查），可以消灭一大类低级错误，调试器留给那些静态分析抓不到的逻辑问题。
{% endnote %}

## 四、性能分析 Profiling

&emsp;&emsp;调试解决**正确性**问题，性能分析解决**效率**问题。Profiling 的核心目标是回答两个问题：

1. **时间都花在哪了？** → CPU profiling
2. **内存都被谁占了？** → Memory / heap profiling

{% note warning %}
**不要凭直觉优化**：人类对程序性能的直觉非常差。先用 profiler 找出真正的热点，再动手——否则你大概率优化了一个无关紧要的地方。Missing Semester 给出的真实例子：程序员以为瓶颈是网络，profiler 一看，时间花在编译正则上。
{% endnote %}

### （一）CPU 分析：perf（Linux）

&emsp;&emsp;`perf` 是 Linux 上的瑞士军刀，基于硬件性能计数器（PMU），开销极小：

```bash
# 统计程序整体开销（不采样具体函数）
perf stat ./account_debug

# 采样 CPU 热点，记录到 perf.data
perf record -F 99 -g -- ./account_debug

# 查看报告（终端交互）
perf report

# 输出文本报告
perf report --stdio
```

输出示例（`perf report`）：

```
  35.21%  account_debug  account_debug  [.] Account::computeInterest
  18.40%  libc-2.31.so   libc-2.31.so   [.] __printf_l
  12.05%  account_debug  account_debug  [.] std::vector<...>::_M_emplace_back_aux
   ...
```

#### 火焰图（FlameGraph）

&emsp;&emsp;`perf report` 是文本，调用层级深时不好读。**火焰图**把采样结果画成一张横向柱状图：每行是一个栈，柱子越宽代表这个函数占用 CPU 越多。

```bash
# 1. 采样
perf record -F 99 -g -- ./account_debug
# 2. 折叠调用栈
perf script | ~/FlameGraph/stackcollapse-perf.pl > out.folded
# 3. 生成 SVG
~/FlameGraph/flamegraph.pl out.folded > flame.svg
```

打开 `flame.svg`（浏览器即可），鼠标悬停能看到函数名 + 采样占比，点击可放大某一子树。

{% note info %}
macOS 上对应工具是 **Instruments**（Xcode 自带），其中的 *Time Profiler* 模板与 `perf record` 等价，并自带可视化调用树。
{% endnote %}

### （二）时间分析：time / gprof

&emsp;&emsp;最朴素的时间分析是 `time` 命令：

```bash
$ /usr/bin/time -v ./account_debug
        Command being timed: "./account_debug"
        User time (seconds): 12.34      # 用户态 CPU 时间
        System time (seconds): 0.45     # 内核态 CPU 时间
        Elapsed (wall clock) time: 13.2 # 实际墙钟时间
        Maximum resident set size (kbytes): 24576   # 峰值内存
```

{% note info %}
**怎么读这三个时间**：
- `real` ≈ `user + sys`：CPU 是瓶颈；
- `real` > `user + sys`：程序**等待 I/O 或被阻塞**（网络、磁盘、sleep）；
- `real` < `user + sys`：程序跑在了**多核**上。
{% endnote %}

如果需要**函数级**的时间分布，可以用 `gprof`：

```bash
# 1. 编译时插桩
g++ -pg -o account_pg debug.cpp
# 2. 运行（生成 gmon.out）
./account_pg
# 3. 查看报告
gprof account_pg gmon.out > report.txt
```

### （三）内存分析：Massif / jemalloc / heaptrack

&emsp;&emsp;程序越来越占内存？需要追踪堆的**增长曲线**：

```bash
# Valgrind 的 Massif 工具：采样堆使用情况
valgrind --tool=massif ./account_debug
ms_print massif.out.12345          # 文本直方图

# Linux 上更轻量的现代替代
heaptrack ./account_debug
heaptrack_print heaptrack.account_debug.12345.gz > report.txt
```

`heaptrack` 会列出：

- 分配最多字节函数的 top-N
- 分配次数最多的函数的 top-N
- 堆内存随时间的变化曲线

### （四）性能分析的一般流程

&emsp;&emsp;拿到一份 profiling 数据后，建议遵循 **Measure → Locate → Hypothesize → Fix → Re-measure** 的循环：

1. **先测，不要猜**：用 `time` / `perf stat` 确认程序到底是 CPU-bound 还是 I/O-bound；
2. **找热点**：用 `perf record` 或火焰图找出占比 top-3 的函数；
3. **形成假设**：为什么这个函数慢？算法复杂度？缓存不友好？锁竞争？
4. **改一处再测一处**：每次只改一个变量，重新采样对比；
5. **检查回归**：优化后跑完整测试集，避免引入正确性问题。

{% note warning %}
两条常见反模式：
- **过早优化**：在没测量之前凭直觉改代码，常常优化了无关紧要的地方；
- **微优化**：在 99% 时间都不在的函数里抠一行汇编，不如先重构数据结构。
{% endnote %}

## 五、资源监控

&emsp;&emsp;调试和性能分析之外，日常还需要**实时观察**系统状态——CPU 占用、内存、磁盘 I/O、网络。Missing Semester 推荐这几个工具：

| 工具 | 用途 |
| --- | --- |
| `top` / `htop` | 实时进程列表，按 CPU/内存排序（`htop` 彩色更直观） |
| `iotop` | 哪个进程在读写磁盘 |
| `iftop` / `nethogs` | 网络流量按进程 / 按连接 |
| `dstat` / `vmstat` | 综合 CPU/磁盘/网络/内存 |
| `glances` | 一站式系统监控（curses + Web UI） |
| `netstat` / `ss` | 当前网络连接、监听端口 |

```bash
# 找出占用 CPU 最高的进程
htop            # 按 P 排 CPU、按 M 排内存

# 看哪个端口被监听
ss -tlnp        # -t TCP、-l listening、-n 不解析端口名、-p 显示进程

# 综合监控
dstat -tcdnym   # time + cpu + disk + net + mem 一起看
```

{% note info %}
**定位"线上卡顿"的标准动作**：先 `htop` 看是不是某进程占满 CPU → 不行就 `iotop` 看是不是磁盘 I/O 撑满 → 再不行就 `ss` / `iftop` 看是不是网络阻塞。一套下来通常就能锁定瓶颈。
{% endnote %}

## 六、参考

- [MIT Missing Semester — Debugging and Profiling](https://missing.csail.mit.edu/2020/debugging/)
- [LLDB Tutorial — LLVM 官方文档](https://lldb.llvm.org/use/tutorial.html)
- [GDB Documentation](https://www.sourceware.org/gdb/documentation/)
- [AddressSanitizer — GCC 手册](https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html)
- [perf Wiki — Linux 内核文档](https://perf.wiki.kernel.org/)
- [FlameGraph — Brendan Gregg](https://github.com/brendangregg/FlameGraph)
- [Valgrind 用户手册](https://valgrind.org/docs/manual/manual.html)
