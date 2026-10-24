---
title: OSLab
date: 2026-07-18 13:36:04
tags:
  - Review
  - Operating System
  - Lab
math: true
category: Review
description: Review of 20 OS labs — shell, system calls, processes, synchronization, and physical/virtual memory — explained through the OS design philosophy.
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/OSLab.jpeg?raw=true
---

## 写在前面：操作系统的设计哲学

操作系统本质上是一门"资源调度"的工程学 —— 在有限的硬件资源上，让多个程序**看似独占、互相隔离、且公平共享**。

理解下面三个设计原则，OSLab 中所有机制的设计动机就清晰了：

{% note primary %}
**原则一：特权级隔离**

x86 CPU 把运行状态分为**用户态（Ring 3）**和**内核态（Ring 0）**。用户程序运行在用户态，不能直接执行特权指令、不能直接访问硬件。任何特权操作（I/O、进程管理、内存分配）都必须通过**系统调用**陷入内核，由内核代为执行。

这是隔离错误和恶意代码的第一道防线 —— 单个程序的崩溃或越权，不会带垮整个系统。
{% endnote %}

{% note primary %}
**原则二：抽象即间接**

操作系统用三层抽象隐藏硬件细节：

- **进程抽象** —— 每个进程"感觉"自己独占 CPU，实际是分时复用
- **虚拟内存** —— 每个进程"感觉"自己有完整 4GB 地址空间，实际通过页表映射到物理内存
- **统一文件接口** —— 所有 I/O 资源（普通文件、设备、管道、socket）都通过 `open/read/write/close` 操作

抽象的代价是性能，收益是上层代码的简洁与可移植。
{% endnote %}

{% note primary %}
**原则三：中断驱动**

CPU 平时执行用户代码，"事件"发生时跳去处理，处理完返回。事件来源有三类：

- **硬件中断** —— 键盘、硬盘、定时器等硬件主动通知 CPU
- **软件中断** —— 程序主动触发（如 `int $0x80` 触发系统调用）
- **异常** —— CPU 执行时遇到问题（除零、缺页、非法指令）

整个系统的运转可以抽象为「用户代码 + 中断处理 + 调度」的无限循环。
{% endnote %}

### 20 个实验的全景

{% note info %}
带着这张表往下读，每个实验都能定位它在解决什么问题：

| 模块 | 涉及实验 | 核心问题 |
| --- | --- | --- |
| 命令解释 | Lab3 | Shell 脚本设计与 Unix 哲学 |
| 系统调用机制 | Lab4, 10, 12, 19 | 用户态 / 内核态的受控通信 |
| 进程管理 | Lab5, 6, 7/8 | 创建、加载、调度、状态追踪 |
| 同步互斥 | Lab9, 13 | 多进程协作与资源竞争 |
| 物理内存 | Lab10, 11, 12 | 物理页分配与地址映射 |
| 虚拟内存 | Lab11, 13 | 地址翻译与共享内存 |
| 内存换页 | Lab14 | 物理内存不足时的置换策略 |
| 动态分配 | Lab15, 16 | `malloc` 底层数据结构 |
| 设备驱动 | Lab17, 18 | 中断驱动的字符设备 |
| 文件系统 | Lab19, 20 | 数据的持久化组织 |
{% endnote %}

### 阅读说明

每个 Lab 按统一结构组织：

- **实验目标** —— 这个实验要做什么、解决什么问题
- **机制详解** —— 核心原理与代码解析
- **进阶话题** —— 源码层面的深度内容（可选）
- **一句话带走** —— 用 note 标签包裹的精炼总结

只想快速过一遍的读者，看每个 Lab 开头和结尾的 note 标签即可。

---

#### Lab3 Shell 程序设计

Shell（外壳）这个名字本身就说明它是包在内核外的一层 —— 早期只是命令解释器，后来演变成 **命令语言 + 命令解释器 + 程序设计语言** 三合一的工具。

它最核心的特点：**解释型执行**，逐行读取并执行。这跟 C 语言"编译—链接—执行"完全不同 —— shell 脚本不需要编译，跑一行是一行，所以脚本里语法错误可能要等运行到那一行才报错。

{% note primary %}
**Shell 的设计哲学**

Shell 把每条命令看作一个"值"：每条命令都有两个产物 —— **stdout**（可被反引号 / `$()` 捕获塞回变量）和**退出码**（可被 `$?`、`if`、`&&`、`||` 判断真假）。

Shell 的所有语法特性（`$`、`` ` ` ``、`[ ]`、`&&`、`||`、`return`）都是这两个产物的派生。理解这一点，写脚本就是组合这些"命令值"。
{% endnote %}

##### 1. echo 与命令替换

```bash
# shell1.sh
echo hello world
echo `echo command`
```

- `echo` 是回显语句，往标准输出打印
- 反引号 `` `cmd` `` 是 **命令替换（Command Substitution）**：先执行反引号里的命令，再把 stdout 塞回当前位置。这里嵌套了一层 echo，最终输出 `command`
- 现代写法推荐 `$(cmd)`，可读性更好，且支持嵌套：`$(echo $(date))`

##### 2. 变量系统 —— shell 最反直觉的设计

{% note warning %}
**shell 变量的两个核心坑**

1. **所有变量本质上都是字符串** —— 即使 `a=1`，存储的也是字符 `'1'`，需要做算术时（如 `let`）才临时转成数字
2. **赋值时 `=` 两边不能有空格** —— `a = 1` 会被 shell 解析成"运行命令 a，传参 `=` 和 `1`"，而不是赋值。这是新手最常见的报错来源
{% endnote %}

shell 变量分三类：

| 类型        | 示例                          | 含义                                                     |
| ----------- | ----------------------------- | -------------------------------------------------------- |
| 用户自定义  | `a=1`、`b="hello world"`      | 自己起名，引用时加 `$`                                   |
| 位置变量    | `$0` `$1` ... `$9`            | `$0` 是脚本文件名本身，`$1`~`$9` 是命令行参数            |
| 特殊变量    | `$#` `$?` `$$` `$!` `$*` `$-` | Shell 预定义，用户不能改                                 |

特殊变量里最关键的两个：

- **`$#`**：传给脚本的参数个数（不计脚本名 `$0`）
- **`$?`**：**上一条命令的退出码（exit status）**。0 表示成功，非 0 表示失败

`$?` 这个机制把"命令执行结果"和"控制流判断"绑在了一起。函数返回值、错误处理、`&&`/`||` 短路、`if` 条件……全部依赖退出码。

```bash
# shell5.sh
echo  $#
echo  $?
```

##### 3. let 与算术运算

```bash
# shell2.sh
let k=$1+$2
echo $k
```

`let` 强制把变量当整数运算：

```bash
let k=$1+$2     # 算术：./s.sh 3 4 → k=7
k=$1+$2         # 字符串：./s.sh 3 4 → k="3+4"
```

不加 `let` 时 shell 只会做字符串拼接。除了 `let`，还有 `$((...))`、`expr`、`declare -i` 等几种算术写法。

##### 4. 测试语句 `[ ]` —— 它其实是个命令

```bash
if [ -f $1 ]; then ... fi
```

{% note info %}
**`[ ]` 不是语法关键字，而是一个命令**

中括号等价于 `test` 命令，它的退出码就是测试结果。所以中括号**两边必须有空格** —— 因为 `[` 是命令名，`-f`、`$1`、`]` 是它的参数，参数之间需要空格分隔。

这个设计是 shell 一切皆命令哲学的体现：连条件判断都是命令。
{% endnote %}

常见的测试符：

| 类别     | 操作符                                              |
| -------- | --------------------------------------------------- |
| 文件测试 | `-f`（普通文件）、`-d`（目录）、`-e`（存在）、`-r`/`-w`/`-x`（权限） |
| 数值比较 | `-lt`、`-gt`、`-eq`、`-ne`、`-le`、`-ge`             |
| 字符串   | `=`、`!=`、`-z`（空）、`-n`（非空）                 |

注意 **数值比较不能用 `<` `>`** —— 那会被解释成 IO 重定向。

##### 5. 控制流

**条件 if**：

```bash
# shell6.sh —— 判断文件是否存在
if [ -f $1 ]
then echo File exist.
else echo Can not find file.
fi
```

`fi` 是 `if` 反过来写 —— shell 用"反向关键字"标记块结束：`if...fi`、`case...esac`、`do...done`。

**开关 case**：

```bash
# shell7.sh —— 判断参数个数
case $# in
0)  echo 0 argument ;;
1)  echo 1 argument ;;
2)  echo 2 arguments ;;
*)  echo more than 2 arguments ;;
esac
```

每个分支以 `)` 结尾，命令表以 `;;` 结束（类似 C 的 break），`*` 是通配符兜底。

**循环 while / for / until**：

```bash
# shell8.sh —— while
i=0
while [ $i -lt 6 ]; do
    echo $i
    let i=$i+1
done

# shell9.sh —— for
for i in 0 1 2 3 4 5; do
    echo $i
done
```

`while` 是条件真时循环，`until` 是条件假时循环（语义反过来）。`for` 遍历值表。

##### 6. 函数与返回值 —— 另一个反直觉

```bash
# shell11.sh
function Mul() {
    let i=$1*$2
    return $i
}
Mul  $1  $2
a=$?
echo  $a
```

{% note warning %}
**shell 函数返回值的核心规则**

`return` 返回的是**退出码**（0~255 的整数），**不是函数值**。它只能通过 `$?` 读取，且 `$?` 会被下一条命令立即覆盖。

```bash
a=Mul 2 3      # ❌ 把字符串 "Mul 2 3" 赋给 a，不是函数返回值
Mul 2 3
a=$?           # ✅ 必须调用后立即取
```

想"返回字符串或任意值"，标准做法是用**命令替换捕获 stdout**：

```bash
get_name() { echo "alice"; }
name=$(get_name)    # name="alice"
```

这就是为什么 shell 里 `echo` 既是给用户看的输出，又是函数返回值载体 —— 一物两用，全靠反引号 / `$()` 区分。
{% endnote %}

##### 7. read —— 从标准输入读

```bash
# shell10.sh
echo please input data
read a
echo $a
```

`read` 从 stdin 读一行赋值给变量。这是 shell 脚本和用户交互最简单的方式，也是管道里"接收上一条命令输出"的常用工具。

##### 综合：双重循环打印三角形

```bash
# shell12.sh
i=1
while [ $i -lt 6 ]; do
    j=0
    str=""
    while [ $j -lt $i ]; do
        str="$str `echo a`"      # 字符串拼接：原 str + 反引号输出
        let j=$j+1
    done
    echo $str
    let i=$i+1
done
```

外层控制行数，内层控制每行字符数。`str="$str ..."` 是 shell 里典型的字符串累加写法 —— 双引号里 `$str` 会展开，效果就是 `str = 旧str + 新字符`。

输出：

```text
a
a a
a a a
a a a a
```

{% note primary %}
**一句话带走**

> Shell 是包在内核外的命令解释器，把人类命令翻译成系统调用。其设计核心是 **"命令即值"** —— 每条命令产出 stdout（可捕获）和退出码（可判断），shell 所有语法都是这两个产物的派生。
{% endnote %}

---

#### Lab4 系统调用

系统调用（System Call）是用户态程序请求内核服务的**唯一受控通道**。用户程序运行在用户态（Ring 3），不能直接执行特权指令；任何需要 I/O、进程管理、内存分配的操作，都必须通过 `int $0x80` 软中断陷入内核态（Ring 0），由内核代为执行。

{% note primary %}
**系统调用的本质**

是用户态 / 内核态之间的一道"受控检查站" —— 内核借此审计每一次特权操作，限制单个程序的能力边界，保证错误或恶意代码不会带垮整个系统。
{% endnote %}

Linux 0.11 用 `int $0x80` 这条指令触发一个软中断。

- **硬中断**：硬件发来的信号
- **软中断**：**程序自己故意触发的中断**

x86 CPU 有一张表叫 **IDT（中断描述符表）**，共 **256 项（0~255）**，每一项对应一个中断 / 异常的处理地址。

{% note info %}
**Linux 对 IDT 256 项的分配约定**

| 编号范围 | 用途 |
| --- | --- |
| 0~31 | CPU 异常（除零、缺页、调试等）|
| 32~47 | 硬件中断（键盘、硬盘、网卡）|
| **128 (0x80)** | **留给系统调用专用** |
{% endnote %}

CPU 收到中断后的处理链路：

1. 从用户态切换到内核态
2. 根据中断描述符表（IDT）找到 0x80 对应的处理函数 —— 就是 `_system_call`
3. `_system_call` 根据调用号（放在 EAX 寄存器中）查表跳转到对应的内核函数
4. 内核函数执行完毕后，通过 `iret` 指令返回用户态

``` asm
; 假设用户调用 max(100, 200)
movl $87, %eax        ; EAX = 系统调用号 __NR_max = 87
movl $100, %ebx       ; EBX = 第一个参数
movl $200, %ecx       ; ECX = 第二个参数
int $0x80             ; 触发软中断，进入内核态
; 返回值在 EAX 中
```

{% note primary %}
**EAX 寄存器一职两用**

调用前 EAX 装系统调用号（"我要哪个服务"），调用后装返回值（"服务结果"）。这是 32 位 x86 Linux 的固定约定 —— 一寄存器两用，省了一个传参槽位。
{% endnote %}

| 文件      | 改了什么     | 作用      |
| -------------------------- | ---------------- | ---------------------|
| include/unistd.h:164       | #define __NR_max 87      | 分配系统调用号，用户程序和内核都需要它 |
| kernel/system_call.s:72    | nr_system_calls = 88  | 增加系统调用总数，用于越界检查         |
| include/linux/sys.h:90,180 | 声明 sys_max()，并在 sys_call_table[] 末尾添加 sys_max | 建立调用号到函数的映射      |
| kernel/sys.c:354           | 实现 sys_max() 函数 | 真正执行的系统调用逻辑                 |

这 5 处改动里藏着系统调用的整个生命周期 —— **分配身份（调用号）→ 设边界（总数）→ 建表（函数指针表）→ 实现（内核函数）→ 包装（用户接口）**。

{% note info %}
**可扩展性的设计根本**

新增系统调用不需要改 `_system_call` 一行代码，只在 `sys_call_table` 末尾追加函数指针即可 —— 这就是 Linux 系统调用机制能从最初的几十个扩展到今天数百个的根本原因。
{% endnote %}

下面把两个最关键的环节展开讲。

##### `_syscall2` 宏 —— 用户态的"系统调用生成器"

`include/unistd.h` 里定义了 `_syscall0` / `_syscall1` / `_syscall2` / `_syscall3` 四个宏，分别对应 0~3 个参数的系统调用。它们的作用是：**用宏批量生成"用户态调用函数"**，让你在 C 里像调普通函数一样 `max(100, 200)`，实际编译后是一段嵌入汇编。

`_syscall2(int, max, int, a, int, b)` 展开后大致长这样：

```c
int max(int a, int b) {
    long __res;
    __asm__ volatile ("int $0x80"
        : "=a" (__res)                              // 输出：用 EAX 接返回值
        : "0"  (__NR_max),                          // 输入：复用 EAX，存调用号 87
          "b"  ((long)(a)),                         // 输入：EBX ← 参数 1
          "c"  ((long)(b)));                        // 输入：ECX ← 参数 2
    if (__res >= 0)
        return (int) __res;
    errno = -__res;
    return -1;
}
```

**GCC 内联汇编语法**拆解：

```c
__asm__ volatile (
    "汇编指令模板"
    : 输出操作数约束     // 模板里的 %0、%1...
    : 输入操作数约束     // 复用输出位用 "0"
    : clobber 列表       // 告诉 GCC 哪些寄存器被改了
);
```

约束字母是 GCC 约定的"寄存器别名"：

| 约束 | 寄存器 | 在系统调用里的角色           |
| ---- | ------ | ---------------------------- |
| `"a"` | EAX   | 调用号（输入）+ 返回值（输出）|
| `"b"` | EBX   | 第 1 个参数                  |
| `"c"` | ECX   | 第 2 个参数                  |
| `"d"` | EDX   | 第 3 个参数                  |
| `"S"` | ESI   | 第 4 个参数（Linux 0.11 没用）|
| `"D"` | EDI   | 第 5 个参数（Linux 0.11 没用）|

`"0" (__NR_max)` 里的 `"0"` 表示**复用第 0 个输出操作数**的寄存器（也就是 EAX）。所以 EAX 在 `int $0x80` 之前装调用号，之后装返回值 —— 一寄存器两用。

`__NR_##name` 里的 `##` 是 **C 预处理 token 拼接符**，`_syscall2(int, max, ...)` 会把 `max` 拼成 `__NR_max`，正好对应 `unistd.h` 第 164 行的 `#define __NR_max 87`。

**返回值处理的小细节**：返回值 `< 0` 表示内核返回了**负的错误码**（比如 `-EINVAL`），宏会把它取反存入 `errno`，再返回 `-1`。这是 POSIX 系统调用的统一约定 —— 调用者看返回值是不是 `-1` 决定要不要查 `errno`。

##### `_system_call` —— 内核态总入口的 5 个阶段

用户一执行 `int $0x80`，CPU 切到内核态，跳到 IDT[0x80] 指向的 `_system_call`（在 `kernel/system_call.s:102`）。这段汇编是所有系统调用的**唯一入口**，可以拆成 5 个阶段：

```asm
_system_call:
    cmpl $nr_system_calls-1,%eax       # ① 越界检查
    ja bad_sys_call
    push %ds; push %es; push %fs       # ② 现场保护
    pushl %edx; pushl %ecx; pushl %ebx
    movl $0x10,%edx; mov %dx,%ds       #    切到内核数据段
    mov %dx,%es
    movl $0x17,%edx; mov %dx,%fs       #    fs 指向用户数据段
    call *_sys_call_table(,%eax,4)     # ③ 跳转到具体内核函数
    pushl %eax                         # ④ 保存返回值，准备调度
    movl _current,%eax
    cmpl $0,state(%eax); jne reschedule
    cmpl $0,counter(%eax); je reschedule
ret_from_sys_call:                     # ⑤ 信号处理 + 恢复现场
    ... do_signal ...
    popl %eax; popl %ebx; popl %ecx; popl %edx
    pop %fs; pop %es; pop %ds
    iret
```

**① 越界检查 —— 防御性编程**

`cmpl $nr_system_calls-1,%eax` 确保调用号在 `[0, 87]` 范围内。如果用户传个 `999` 进来，`call *_sys_call_table(,%eax,4)` 就会跳到表外读野指针，内核直接崩。所以**第一步永远是校验**，超出范围就跳 `bad_sys_call` 返回 `-ENOSYS`。

**② 现场保护 —— 切段寄存器是关键**

压栈顺序很有讲究：

```
段寄存器: ds es fs           ← 用户态的段
通用寄存器: edx ecx ebx      ← 用户传来的参数
```

为什么压这两组？

- **段寄存器**：用户态 `ds/es` 指向用户数据段（RPL=3），内核要用 `ds/es` 访问内核数据，必须先换。`movl $0x10, %edx; mov %dx, %ds` 把 `ds` 设成 `0x10` —— 这是 GDT 中**内核数据段**的选择子。
- **`fs = 0x17` 是 Linux 0.11 的特色**：内核数据段在 `0x10`，用户数据段在 `0x17`（LDT 中）。内核想读用户传来的指针（比如 `read(fd, buf, n)` 的 `buf`），必须用 `fs` 段跨越特权级访问 —— 因为 `ds/es` 已经指向内核了，用户空间的地址用 `ds` 是读不到的。
- **通用寄存器**：因为马上要 `call` C 函数 `sys_max(int, int)`，C 函数按调用约定从栈上取参数，所以必须把 EBX、ECX、EDX 中的参数压栈。压栈顺序 `edx → ecx → ebx` 对应 C 的"参数从右到左入栈"约定（`sys_max(max1, max2)` 中 `max2` 在高地址、`max1` 在低地址）。

**③ 间接跳转 —— `call *_sys_call_table(,%eax,4)`**

这是 AT&T 汇编的**基址+变址寻址**语法，等价于 Intel 语法的 `call [sys_call_table + eax*4]`。展开看就是：

```
跳转目标地址 = sys_call_table 起始地址 + EAX × 4
```

`× 4` 因为每个函数指针是 4 字节（32 位）。EAX = 87（`__NR_max`），所以跳到 `sys_call_table[87]`，那里存的就是 `sys_max` 的地址 —— 这就是**调用号到函数的映射**。

这种设计的好处是：**新增系统调用不需要改 `_system_call` 一行代码**，只在 `sys_call_table` 末尾追加函数指针即可。这就是为什么 Lab4 的 5 处改动里，3 处都是"加一行"，不动核心逻辑。

**④ ⑤ 调度与信号 —— 顺便做家务**

跳回来后并不立即返回，而是检查：

- **是否需要重新调度**：如果当前进程 `state != 0`（被阻塞了）或者时间片 `counter == 0` 用完了，就跳 `reschedule` → `_schedule` 让出 CPU。系统调用是进入内核的"自然时机"，顺手做调度，避免额外中断开销。
- **信号处理**：检查 `current->signal` 位图，如果有信号待处理（比如子进程发来的 SIGCHLD），调用 `do_signal()`。Linux 把信号投递时机也定在系统调用返回前 —— 所以 `read()` 卡住时被信号打断会返回 `-EINTR`。
- **恢复现场**：按入栈的反顺序弹出寄存器，最后 `iret` 把 CPU 状态、CS、EIP、EFLAGS、SS、ESP 全部恢复到用户态，把 EAX 里的返回值留给用户程序。

##### 一个反直觉点：为什么用寄存器传参而不是栈？

C 函数调用约定是**参数从右到左压栈**，但系统调用却**用寄存器传参**（EBX/ECX/EDX）。

{% note warning %}
**为什么不能用栈传参**

`int $0x80` 切到内核态时，CPU **自动切换到内核栈**（从 TSS 读取 `esp0`）。**用户栈和内核栈是两段隔离的内存**，用户栈上的参数内核根本访问不到。

只有**寄存器**是"跨特权级能保留"的载体 —— 它们是 CPU 内部的物理资源，不属于任何地址空间，特权级切换时值不丢。

所以 Linux 0.11 系统调用最多 6 个参数（EAX 装调用号，剩 EBX/ECX/EDX/ESI/EDI/EBP），**这是 x86 通用寄存器数量的硬限制**。
{% endnote %}

寄存器与栈的对比（一张表看清两者区别）：

| 特性     | CPU 寄存器                                      | 栈（内存）                                           |
| -------- | ----------------------------------------------- | ---------------------------------------------------- |
| 物理位置 | CPU 片内                                        | 外部内存 DDR                                         |
| 容量     | 极小，单寄存器 64 位，总共几百位                | 极大，进程栈通常 8MB 起步                            |
| 寻址方式 | 硬件直接命名寻址，无地址                        | 虚拟内存地址 + MMU 地址翻译                          |
| 特权隔离 | 不属于用户 / 内核任何地址空间，特权切换数据保留 | 分用户栈、内核栈，MMU 做权限隔离，跨特权不能直接访问 |
| 访问速度 | 纳秒级，最快                                    | 比寄存器慢几十～上百倍                               |
| 硬件保护 | 无内存越界保护，只能靠软件规范                  | 有保护页、页权限、越界触发异常                       |

**fd（文件描述符）**：Linux 下一切皆文件 —— 普通文件、socket、终端、管道都是。每个进程打开的文件都分配一个整数 ID（0=stdin、1=stdout、2=stderr、3+ 是程序自己打开的）。这就是为什么 `read(0, ...)` 读键盘、`write(1, ...)` 写屏幕都用同一个 `read/write` 系统调用。

{% note info %}
**调试技巧：条件断点**

直接在 `_system_call` 设断点会立刻被命中 —— Linux 启动时 `init/main.c` 自己就调了大量系统调用（`fork()`、`write()`、`execve()` 全是 `int $0x80`）。

**通用解法**：把断点改为条件断点 `$eax==87`，只有 EAX = 87（`__NR_max`）时才中断。换其他调用号即可定位任意系统调用。
{% endnote %}

{% note primary %}
**一句话带走**

> 系统调用 = 用户程序通过 `int $0x80` 主动陷入内核请求服务。**调用号在 EAX，参数在 EBX/ECX/EDX，结果回 EAX**。整个机制是"特权级切换 + 寄存器传参 + sys_call_table 跳转"的精密组合。
{% endnote %}

[【Linux系统调用】](https://mp.weixin.qq.com/s/FsS2u10yMcGHcA8_QG-p0A)

---

#### Lab5 调用 fork 函数创建子进程

fork 是 Unix/Linux 最天才的设计之一：**一次调用，两次返回**。父进程调用一次 fork，进入内核态，出来时变成了两个几乎一模一样的进程 —— 父进程拿到子进程的 PID（>0），子进程拿到 0。

{% note primary %}
**fork 的本质**

不是"创建一个空进程"，而是**把当前进程整个复制一份** —— 代码、内存、打开的文件、当前执行位置全都一样。这就是为什么子进程能从 `fork()` 调用处"继续"执行 —— 它的指令指针 EIP 和父进程返回时一模一样。

这是 Linux 实现并发的最基本原语。
{% endnote %}

```c
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>

int main(int argc, char *argv[]) {
    int pid;
    printf("PID:%d parent process start.\n", getpid());

    pid = fork();
    if (pid == -1) { perror("fork error"); return 1; }

    if (pid != 0) {
        // 父进程分支：pid 是子进程 PID
        printf("PID:%d parent process continue.\n", getpid());
    } else {
        // 子进程分支：pid == 0
        printf("PID:%d child process start.\n", getpid());
        return 0;
    }
    printf("PID:%d parent process exit.\n", getpid());
    return 0;
}
```

这两条分支后续会执行完全不同的代码 —— 这是 Linux 实现并发的最基本原语。

##### fork 不"创建"子进程，而是"复制"父进程

这是理解 fork 的关键。看 `kernel/fork.c` 的 `copy_process` 函数第 103 行：

```c
*p = *current;     // 一行代码把父进程的整个 PCB 复制给子进程
```

`*current` 是父进程的 `task_struct`（进程控制块），里面有 PID、寄存器、打开的文件、信号处理、当前目录、优先级……**所有进程上下文**。一行赋值就全过去了。

所以 fork 后子进程：
- 继承父进程的优先级、tty、打开的文件描述符
- 继承父进程的当前工作目录、环境变量
- 寄存器值、栈内容、PC（EIP）都和父进程**完全一样**

这就是为什么子进程"从 fork 调用处继续执行" —— 它的 EIP 和父进程返回时一模一样，看起来就像 fork 这个 C 函数刚刚返回了一样。

##### 子进程 fork 返回 0 的真正原因

父子进程返回到同一个 EIP、同样的栈帧，**为什么一个拿到 PID 一个拿到 0**？秘密在 `copy_process` 第 125 行：

```c
p->tss.eax = 0;     // 子进程的 EAX 寄存器被强制设为 0
```

`p->tss.eax` 是子进程 TSS（任务状态段）里保存的 EAX 值。等子进程被调度上 CPU 时，硬件会从 TSS 加载寄存器，EAX 就是 0。

而父进程的 EAX 是 fork 系统调用的返回值 —— `copy_process` 返回 `last_pid`（子进程 PID），`_system_call` 把它塞进父进程的 EAX。所以 C 代码里 `pid` 看到的值就是 EAX 的值。

```
父进程:  fork → 内核 → copy_process 返回 last_pid → EAX = last_pid → C 看到 pid > 0
子进程:  诞生时 EAX 被设为 0                       → 被调度上 CPU → C 看到 pid == 0
```

{% note primary %}
**"两次返回"的全部秘密**

同一个返回点，不同的 EAX —— 这就是 fork 看似神奇、实则朴素的实现：**父进程 EAX 装子进程 PID，子进程 EAX 被强制设为 0**。C 代码看到的"返回值"实际就是 EAX 寄存器的值。
{% endnote %}

##### copy_process 的 6 个工作

| 步骤 | 代码                       | 作用                                    |
| ---- | -------------------------- | --------------------------------------- |
| ①    | `get_free_page()`          | 申请 4KB 物理页作为子进程 PCB + 内核栈  |
| ②    | `*p = *current;`           | 复制父进程整个 task_struct              |
| ③    | `p->pid = last_pid;` 等    | 改子进程独有字段（pid、father、时间）   |
| ④    | `p->tss.eax = 0;` 一组 TSS 设置 | 把栈上保存的寄存器值塞进 TSS            |
| ⑤    | `copy_mem(nr, p)`          | 设置 LDT + 复制页表（COW）              |
| ⑥    | `set_tss_desc / set_ldt_desc` | 在 GDT 中登记新进程的 TSS、LDT 描述符   |

第 ② 步是"复制父进程"，第 ③④ 步是"修改成子进程"，第 ⑤⑥ 步是"安装到内核数据结构"。

##### 每个进程 64MB 线性地址空间 —— Linux 0.11 的段式隔离

`copy_mem` 里有一行很关键的代码：

```c
new_data_base = new_code_base = nr * 0x4000000;     // nr × 64MB
```

`0x4000000 = 64MB`。**Linux 0.11 把整个 4GB 线性地址空间切成 64 个 64MB 的槽位**，每个进程占一格：

| 任务号 | 线性地址范围       |
| ------ | ------------------ |
| 0      | 0 ~ 64MB           |
| 1      | 64MB ~ 128MB       |
| 2      | 128MB ~ 192MB      |
| ...    | ...                |
| 63     | 4032MB ~ 4096MB    |

进程之间通过 **LDT（局部描述符表）** 隔离 —— 每个进程有自己的 LDT，把"线性地址 0 开始的 64MB"映射到自己的物理页。这是 Linux 0.11 **段式内存管理**的特点，现代 Linux（2.6 之后）改成纯页式了，段基址全设为 0。

##### 写时复制（COW）—— fork 不真正复制内存

`copy_mem` 调用 `copy_page_tables` 复制父进程的页表，但**不复制物理页**。新页表项和旧页表项指向同一物理页，且都被标记为**只读**。

- 父子进程都只读这页 → 没事，共享就共享
- 任一方写 → MMU 触发缺页异常 → 内核分配新页、复制内容、把两个页表项都改成可写

{% note info %}
**Copy-on-Write 的工程价值**

COW 是 fork 之所以能"几乎瞬间完成"的关键 —— fork 后子进程通常马上 `execve` 加载新程序，根本不会写大多数页，真正复制的只有少数。

这种"**乐观策略**"在系统设计中很常见：先假设不会冲突，冲突了再补救。代价是写时多一次缺页异常，收益是 fork 速度提升几个数量级。
{% endnote %}

##### TSS（任务状态段）—— 硬件上下文切换

`p->tss.eip`、`p->tss.esp`、`p->tss.eax`... 这些字段构成 x86 的 **TSS 数据结构**。Linux 0.11 用 **硬件任务切换**：

- `ltr` 指令加载某个 TSS 选择子到 TR 寄存器
- CPU 切换任务时**自动**从新 TSS 加载所有寄存器，**自动**把当前寄存器存回旧 TSS
- 内核要做的就是 `jmp TSS选择子:0`，剩下硬件处理

这是 80386 设计的任务切换机制。现代 Linux 改用**软件切换**（保存/恢复寄存器到内核栈），因为硬件切换在流水线 CPU 上反而更慢，且 TSS 切换不能像软件切换那样细粒度优化。

##### 子进程诞生时的状态：先锁定，再就绪

注意这两行（第 104 行和第 166 行）：

```c
p->state = TASK_UNINTERRUPTIBLE;     // 刚出生：不可中断等待
...
p->state = TASK_RUNNING;             // 全部初始化完：就绪
```

为什么先 UNINTERRUPTIBLE？因为初始化过程中如果有人尝试给子进程发信号或者调度它，会读到半成品 PCB，发生竞争条件。所以**先把状态锁死，全部安装好再切到 RUNNING**。这种"先锁定再开放"是并发编程的标准模式。

##### wait(NULL) —— 父进程阻塞等子进程退出

不加 wait：父子进程并发跑，输出顺序随机：

```text
PID:18 parent process start.
PID:18 parent process continue.       ← 父先跑完
PID:18 parent process exit.
PID:19 child process start.            ← 子后跑（也可能插队）
PID:19 child process exit.
```

加 `wait(NULL)` 后：父进程调用 wait 时**阻塞**，让出 CPU，等子进程退出收到 SIGCHLD 才被唤醒。所以子进程先跑完，父进程再继续。

`wait` 的本质：
- 把当前进程状态改成 `TASK_INTERRUPTIBLE`
- 调用 `schedule()` 让出 CPU
- 子进程退出时内核 `wake_up` 父进程

**它解决了"僵尸进程"问题** —— 子进程退出后 PCB 不会立即释放，要等父进程 `wait` 来收尸。父进程不 wait，子进程就一直是 ZOMBIE 状态，PID 和 task_struct 永久占用。所以 wait 不只是"等"，更是"收尸"。

##### fork 不立即触发调度

报告里观察到："从 fork 系统调用返回之前，并没有执行进程调度 reschedule 函数，所以父进程会继续运行。"

这是 Linux 0.11 的策略：fork 后**不强制切换**到子进程，父进程继续在时间片里跑，子进程进就绪队列等下次调度。其他 Unix 变体（比如 BSD）的做法相反 —— fork 后立刻调度子进程先跑，因为子进程通常马上 `execve`，可以提前释放共享页。

##### 进程状态机

Lab5 里出现的几种状态可以串成一张图：

```
   ┌──────────┐ schedule    ┌──────────┐
   │ RUNNING  │ ──────────> │ READY    │
   │ (运行)   │ <────────── │ (就绪)   │
   └──────────┘             └──────────┘
        │ sleep_on/wake_up       ▲
        ▼                        │
   ┌────────────────────┐        │
   │ INTERRUPTIBLE      │ wake_up│
   │ UNINTERRUPTIBLE    │ ───────┘
   │ (阻塞)             │
   └────────────────────┘
        │ exit
        ▼
   ┌──────────┐
   │ ZOMBIE   │  ← 等 wait() 收尸
   └──────────┘
```

- `schedule`：就绪 ↔ 运行（被选中 / 被换下）
- `sleep_on`：运行 → 阻塞（主动让出 CPU）
- `wake_up`：阻塞 → 就绪（被唤醒）
- `exit`：运行 → 僵死（等父进程收尸）

##### fork 炸弹 —— 滥用 fork 的极端例子

```bash
fork_bomb() {
    fork_bomb | fork_bomb &
}; fork_bomb
```

shell 函数递归 + 管道 + 后台运行 = **指数级进程增长**：1 → 2 → 4 → 8 → 16...

{% note danger %}
**fork 炸弹的危害与防护**

瞬间耗尽进程表（NR_TASKS 限制）、物理内存、PID 空间，系统卡死只能强制重启。

现代 Linux 的防护：在 `fork` 系统调用里检查 `current->rlim[RLIMIT_NPROC].rlim_cur`，超出用户配额就直接返回 `-EAGAIN`，从源头掐断。`/etc/security/limits.conf` 里的 `nproc` 就是这个配额的设置入口。
{% endnote %}

{% note primary %}
**一句话带走**

> `fork()` 把当前进程**整个复制**成两个，父进程返回子进程 PID（>0），子进程返回 0。秘密在 `p->tss.eax = 0` —— 子进程诞生时 EAX 被强制设为 0，C 代码看到的"返回值"就是它。配合 COW，fork 几乎瞬间完成。
{% endnote %}

---

##### 附录：实验用到的命令

```bash
gcc main.c -o app     # 编译
chmod +x app          # 添加可执行权限
sync                  # 把缓存里的脏数据写回硬盘（Bochs 里编辑文件后必做，否则关机丢失）
./app                 # 运行
```

`space` 是 Bochs 里的删除键（不是 Backspace）。

vi 编辑器在**命令模式（默认）**：按 `x` 删字符、`dd` 删整行、`dw` 删单词；

---

#### Lab6 调用 execve 函数加载执行一个新程序

fork 和 execve 是 Unix 进程模型的"双胞胎" —— 一个负责**复制执行流**，一个负责**替换程序内容**。看下面两个小程序就明白：

```c
// new.c —— 被加载的程序
int main(int argc, char *argv[]) {
    printf("PID:%d new process.\n", getpid());
    return 0;
}

// old.c —— 调用 execve 的程序
int main(int argc, char *argv[]) {
    printf("PID:%d old process start.\n", getpid());
    execve("new", NULL, NULL);
    printf("PID:%d old process exit.\n", getpid());   // ← 永远不会执行
    return 0;
}
```

运行 `./old` 的输出：

```text
PID:18 old process start.
PID:18 new process.        ← 同一个 PID！
```

{% note primary %}
**execve 的本质**

**不创建新进程，只换程序的"灵魂"** —— PID 不变、task_struct 还是同一个、文件描述符还在，但代码段被新程序覆盖，CPU 从新程序入口开始执行。

两个反直觉观察：(1) PID 没变（不是新进程）；(2) "old process exit" 没打印（旧代码已不存在）。
{% endnote %}

##### fork vs execve：分工明确的"双步设计"

| 维度       | fork                       | execve                          |
| ---------- | -------------------------- | ------------------------------- |
| 做什么     | 复制当前进程               | 替换当前进程的程序              |
| PID        | **新分配**                 | **保持不变**                    |
| 地址空间   | 复制父进程（COW）          | **丢弃**，加载新程序            |
| task_struct | 整个复制                  | 大部分保留，少数字段改          |
| 返回       | **两次**（父>0，子=0）     | **零次成功 / 一次失败**         |
| 文件描述符 | 继承                       | 保留（除 close_on_exec 标记的） |

为什么要拆成两步？因为**这俩功能组合起来威力巨大**：
- shell 想执行 `ls | grep foo`，先 `fork`，子进程里把 stdout 重定向到管道，再 `execve("ls")`
- fork 之后、execve 之前这段"窗口期"可以任意修改进程属性（fd、信号、环境变量）
- 这些修改会被 execve 保留下来，成为新程序的"启动配置"

这就是 shell 实现管道、重定向、环境变量传递的根本机制 —— 称为 **fork-execve 模式**。

##### execve 的"一次调用，零次返回"

fork 是"两次返回"（父子各一次），execve 正好相反 —— **成功时不返回**：

```c
execve("new", NULL, NULL);
// 如果 new 加载成功，下面这行永远到不了
printf("never reached");
```

{% note warning %}
**execve 的非对称语义**

- **失败** → 返回 -1，程序继续往下跑
- **成功** → **永不返回**，因为旧代码段已被新代码覆盖，CPU 已跳到新程序入口

所以 execve 后面写什么代码都白搭 —— 只有失败时才会执行到。这是 POSIX 系统调用里唯一"成功不返回"的特殊设计。
{% endnote %}

##### do_execve 的 8 个步骤

`fs/exec.c:285` 的 `do_execve` 是 execve 系统调用的核心实现，可以拆成 8 步：

| 步骤 | 关键代码                                | 作用                                       |
| ---- | --------------------------------------- | ------------------------------------------ |
| ①    | `inode = namei(filename)`               | 通过路径名拿到文件的 inode                 |
| ②    | `S_ISREG(inode->i_mode)` + 权限检查      | 必须是普通文件且有执行权限                 |
| ③    | `ex = *((struct exec *) bh->b_data)`     | 读文件头，判断 magic number 是 ZMAGIC      |
| ④    | `copy_strings(envc, envp, page, ...)`    | 把 argv、envp 字符串拷到参数页             |
| ⑤    | `free_page_tables(...)`                  | **彻底释放原程序的页表**                   |
| ⑥    | `change_ldt(ex.a_text, page)`            | 改 LDT：新代码段/数据段基址、限长          |
| ⑦    | `create_tables(p, argc, envc)`           | 在新栈上建立 argv、envp 指针表             |
| ⑧    | `eip[0] = ex.a_entry`                    | **把返回用户态的 EIP 改成新程序入口**      |

第 ⑤ 步是关键 —— `free_page_tables` 把原程序的所有用户页释放掉，**这就是为什么"old process exit" 永远执行不到**：那些 printf 指令所在的物理页已经被释放，CPU 根本读不到了。

##### "point of no return" —— 无返回点

源码里有句非常直白的注释：

```c
/* OK, This is the point of no return */
if (current->executable)
    iput(current->executable);
current->executable = inode;
```

注释下面的代码释放原页表、清空信号处理、改 LDT —— **一旦执行到这里就回不去了**。

这是软件设计中"提交点"（commit point）的经典例子：
- 提交点之前：所有错误都能撤销，回到 execve 调用方返回 `-Exxx`
- 提交点之后：成功路径，任何"错误"都只能让进程自己退出，不能撤销

为什么必须有无返回点？因为内核要做大量破坏性操作（释放原页表），这些操作不可逆。把它集中在一处，前面做"可逆检查"，后面做"不可逆提交"，是处理复杂状态变更的标准模式。

##### `eip[0] = ex.a_entry` —— "魔法"的实现

最精彩的是这一句：

```c
eip[0] = ex.a_entry;     /* eip, magic happens :-) */
eip[3] = p;              /* stack pointer */
```

`eip` 是 `do_execve` 的参数，实际上指向 **`_system_call` 栈帧上保存的 EIP**（中断进入内核时硬件自动压栈的）。修改它意味着：等系统调用结束 `iret` 返回用户态时，CPU 跳到 `ex.a_entry`（新程序入口）而不是原程序的"execve 调用之后那条指令"。

同样 `eip[3] = p` 改的是保存的 ESP，让用户态栈指向新程序的栈顶（上面摆好了 argv 和 envp）。

所以"魔法"是这样发生的：
1. 用户态调用 `execve` → `int $0x80` 进内核
2. CPU 把用户态 EIP、CS、EFLAGS、ESP、SS 压到内核栈
3. `do_execve` 修改这些压栈值（EIP、ESP）
4. `iret` 弹栈 → CPU 自动跳到新的 EIP、加载新的 ESP
5. 用户态从新程序入口开始执行，**完全不知道自己是被 execve 过来的**

整个过程中 PID 没变、task_struct 还是同一个、文件描述符还在 —— 所以新程序看起来像是"继承了壳，换了灵魂"。

##### `#!` 脚本解释器机制

`do_execve` 检查文件头前两个字节：

```c
if ((bh->b_data[0] == '#') && (bh->b_data[1] == '!') && (!sh_bang)) {
    // 这是脚本文件，解析解释器路径
}
```

这就是为什么 Linux 脚本能"直接执行"：
- `./script.sh` 第一行是 `#!/bin/sh`
- 内核发现 `#!` 后，**不直接执行这个文件**，而是改成执行 `/bin/sh`，把 `script.sh` 作为参数传给它
- 等价于自动帮你执行 `/bin/sh script.sh`

所以脚本的"可执行"是内核帮你做的"重写"，**不需要脚本本身有可执行格式**。Python、Bash、Perl、Node 脚本能直接跑，全靠这俩字节。

##### change_ldt —— 新的内存布局

`change_ldt` 把进程的 LDT 改成新程序的内存布局：

```
进程的 64MB 线性地址空间（Lab5 讲过）：
┌────────────────────────────────────────┐
│ 代码段 (a_text)                        │ ← LDT[1] 代码段描述符
├────────────────────────────────────────┤
│ 数据段 (a_data)                        │
├────────────────────────────────────────┤
│ BSS 段 (a_bss，未初始化全局变量)        │ ← LDT[2] 数据段描述符
├────────────────────────────────────────┤
│ 参数和环境页（argv、envp）              │
├────────────────────────────────────────┤
│ 堆栈（向低地址生长）                    │ ← create_tables 后 ESP 指向这里
└────────────────────────────────────────┘
```

a.out 格式（Linux 0.11 用的可执行文件格式）的 4 个核心字段：`a_text`（代码段长度）、`a_data`（数据段长度）、`a_bss`（BSS 段长度）、`a_entry`（程序入口地址）。`do_execve` 根据 these 字段重新构建进程的地址空间。

##### 调试技巧：用文件大小做条件断点

报告里给出的条件断点：

```
$eax==11 && current!=0 && current->executable->i_size==文件大小
```

- `$eax==11`：调用号 11 = `__NR_execve`
- `current->executable->i_size==文件大小`：当前进程正在执行的程序文件大小

{% note info %}
**多条件断点的通用模式**

为什么需要第三个条件？因为 Linux 0.11 启动时 `init/main.c` 自己也调 `execve` 加载 `/bin/sh` 等。靠调用号过滤不够，**还要看是哪个程序触发的**。文件大小是个简单粗暴但有效的过滤条件。

这是调试内核系统调用的通用技巧 —— **调用号 + 进程上下文 + 资源信息**，组合起来才能精确锁定你想跟踪的那一次调用。
{% endnote %}

{% note primary %}
**一句话带走**

> `execve()` 把当前进程的程序内容**整个替换**成新程序 —— PID 不变，但代码、数据、栈全换。成功永不返回（旧代码已不存在）。配合 fork 形成 **fork-execve 模式**，是 shell 实现管道、重定向、环境变量传递的基础。
{% endnote %}

---

#### Lab7/8 修改 Linux 内核、应用程序任务

这两个任务合起来做一件事：**给 Linux 0.11 加进程状态日志系统**，把进程从"创建到结束"全过程的状态转换记录到 `process.log`，然后量化分析调度算法。

{% note primary %}
**实验的核心价值**

把"看不见的调度"变成"可读的日志" —— 通过追踪进程在就绪 / 运行 / 阻塞 / 结束之间的状态转换，直观理解调度算法如何决定谁先跑、谁后跑。

工具是 `RECORD_TASK_STATE` 宏 + 一个内核态能用的"printf" —— `fprintk`。
{% endnote %}

##### 反直觉点 1：内核里不能直接 `write()`

`printf` 是用户态的库函数，最终走 `write()` 系统调用进内核。但**内核自己不能调 `write()`**。

{% note warning %}
**两个根本原因**

1. **递归地狱** —— `write()` 自己就是系统调用，触发 `int $0x80` 进内核。如果内核在执行系统调用时再触发系统调用，会破坏 `_system_call` 的栈帧和现场保护逻辑
2. **用户态约定** —— `write()` 默认操作的是当前进程的 `filp[]` 数组、当前进程的用户态缓冲区。内核态下"当前进程"的概念模糊，参数传递约定也不一样
{% endnote %}

所以必须自己写一个 `fprintk` —— **绕过系统调用入口，直接调用 `_sys_write` 或 `_file_write` 这个 C 函数本身**。

##### 反直觉点 2：就绪 ≠ 运行

{% note danger %}
**最容易混淆的概念**

PCB 里 `state == TASK_RUNNING` 这个值，**同时表示"就绪"和"运行"两个概念**。任意时刻只有一个进程在 CPU 上跑（`current` 指针指向的那个），其他 `TASK_RUNNING` 状态的都在就绪队列里。

"运行态"是由 `current` 指针**隐式表示**的，没有专门的 state 值。

为什么这么设计？**性能** —— 加一个 `TASK_READY` 状态，每次调度都要改两次 state（旧进程 RUNNING→READY，新进程 READY→RUNNING），cache line 频繁失效。

代价：日志记录需要靠**位置语义**区分就绪和运行 —— 唤醒点记 `TS_READY`，被 schedule 选中点才记 `TS_RUNNING`。
{% endnote %}

##### 15 处插入点 —— 状态机的全部边

要在内核代码 15 个特定位置插入 `RECORD_TASK_STATE`，对应进程状态机的每一条"边"：

| 文件           | 触发位置                            | 状态转换         |
| -------------- | ----------------------------------- | ---------------- |
| `fork.c`       | `copy_process` 主体内               | → CREATE         |
| `fork.c`       | `copy_process` 末尾                 | CREATE → READY   |
| `sched.c` × 多处 | `sleep_on`、`interruptible_sleep_on` | RUNNING → WAIT |
| `sched.c` × 多处 | `wake_up`                          | WAIT → READY     |
| `sched.c`      | `schedule` 末尾选中 next 时         | READY → **RUNNING** |
| `exit.c`       | `do_exit`                           | RUNNING → STOPPED |
| `exit.c`       | `sys_waitpid` 阻塞时                | RUNNING → WAIT   |

{% note info %}
**最关键的规则**

唤醒（`wake_up`）只是改状态为 `TASK_RUNNING` 并加入就绪队列，**不等于立即运行**。真正记 `TS_RUNNING` 的只有一处 —— `schedule()` 函数末尾被选中的那个 `next` 进程。
{% endnote %}

##### Linux 0.11 调度算法 —— counter 反馈机制

```c
// schedule 核心循环
while (1) {
    c = -1; next = 0;
    for (p = &LAST_TASK; p > &FIRST_TASK; --p)
        if (*p && (*p)->state == TASK_RUNNING && (*p)->counter > c)
            c = (*p)->counter, next = p - FIRST_TASK;
    if (c) break;
    // 所有就绪进程的 counter 都是 0，重新计算
    for (p = &LAST_TASK; p > &FIRST_TASK; --p)
        if (*p) (*p)->counter = ((*p)->counter >> 1) + (*p)->priority;
}
```

{% note primary %}
**`counter >> 1` 的精妙设计**

阻塞进程的 counter 没被消耗（一直在累积），重新计算时 `counter/2` 保留了之前没用完的时间片。

**结果**：IO 密集型进程（经常阻塞）counter 会越积越多，优先级变高；CPU 密集型进程（一直跑）counter 用得快，优先级变低。

这是一种**自动适应的反馈机制** —— 不需要手动设置优先级，进程的行为模式自己决定调度倾向。IO 密集型优先，因为它们用 CPU 时间短、需要快速响应（如键盘输入）。
{% endnote %}

##### 时钟中断驱动调度

`do_timer` 第 550 行：

```c
if ((--current->counter) > 0) return;     // 时间片没用完
current->counter = 0;
schedule();                               // 用完了，调度
```

每 10ms 一次时钟中断（jiffies +1），当前进程 counter -1，减到 0 触发 `schedule()` 让出 CPU。**counter 的单位是"10ms 时钟节拍"**。

##### 量化分析的 KPI

```
平均周转时间 = Σ(完成时间 - 到达时间) / 进程数
平均等待时间 = Σ(周转时间 - 实际运行时间) / 进程数
吞吐率       = 进程数 / 总时间
```

通过修改 priority 和时间片大小可以观察：

- 时间片太短 → 频繁调度，上下文切换开销大，吞吐率下降
- 时间片太长 → 响应延迟，交互体验差
- 优先级差大 → 高优先级饿死低优先级

{% note primary %}
**一句话带走**

> Lab7/8 给内核装"日志系统"，把进程状态变化记录到文件。两个核心坑：(1) 内核不能调 `write()`，必须自己写 `fprintk`；(2) PCB 里就绪和运行是同一个状态值，区分靠"是否被 schedule 选中"。调度算法用 `counter` 反馈机制自动偏向 IO 密集型进程。
{% endnote %}

---

#### Lab9 信号量与生产者—消费者问题

Dijkstra 在 1965 年提出信号量（Semaphore），用一个**整型变量 + 一个等待队列**解决进程同步/互斥问题。Lab9 给 Linux 0.11 加 4 个系统调用（`sem_open / sem_wait / sem_post / sem_unlink`），用它们解决经典的生产者—消费者问题。

{% note primary %}
**信号量的本质**

一个整数 `value` + 一个等待队列。`value >= 0` 表示可用资源数；`value < 0` 时，`|value|` 表示有多少进程在等待。

整个机制就建立在"value 这个整数的符号语义"上。
{% endnote %}

##### P/V 操作 —— Dijkstra 的荷兰语命名

`sem_wait` 是 **P 操作**（proberen，荷兰语"测试"），`sem_post` 是 **V 操作**（verhogen，"增加"）：

```c
int sys_sem_wait(sem_t* sem) {
    cli();                          // ① 关中断（原子性保证）
    sem->value--;                   // ② 资源 -1
    if (sem->value < 0) {           // ③ 没资源了
        wait_task(current, sem);    //    加入等待队列
        current->state = TASK_UNINTERRUPTIBLE;
        schedule();                 //    让出 CPU
    }
    sti();
    return 0;
}

int sys_sem_post(sem_t* sem) {
    cli();
    sem->value++;
    if (sem->value <= 0 && sem->wait != NULL) {   // 还有进程在等
        first = sem->wait;
        p = first->task;
        p->state = TASK_RUNNING;    // 唤醒队首进程
        sem->wait = first->next;
        free(first);
    }
    sti();
    return 0;
}
```

{% note info %}
**P 操作的优雅**

P 操作里 `value--` **不管结果怎样都先减**。减完看符号：≥0 说明拿到资源继续跑，<0 说明没资源要排队。一个操作两个含义。

V 操作里 `value <= 0` 才唤醒：如果 `value > 0` 说明根本没人在等，加完资源直接返回就行。`value <= 0` 说明有进程在排队（之前 P 把 value 减成负数了），必须唤醒一个。
{% endnote %}

##### `cli/sti` —— 单核时代的原子性保证

`cli` = clear interrupt flags（关中断），`sti` = set interrupt flags（开中断）。

{% note warning %}
**为什么 P/V 必须关中断**

`sem->value--` 在 C 层面不是原子的，编译后是多条汇编：

```asm
movl sem->value, %eax    ; 读
decl %eax                ; 减
movl %eax, sem->value    ; 写
```

如果中间发生时钟中断 → schedule → 另一个进程也来 P 操作 → **两个进程都通过了 `value--`，但 value 只减了 1**。这就是经典的竞态条件。

Linux 0.11 是单核系统，**关中断**就能保证这段代码不被打断，等价于"原子操作"。但**多核系统下关中断没用**（另一个核照样跑），必须用 `lock` 前缀、CAS、自旋锁。
{% endnote %}

##### 三个信号量协同 —— empty/full/mutex

```c
sem_t* empty  = sem_open("empty",  BUFFER_SIZE);   // 空槽位数
sem_t* full   = sem_open("full",   0);              // 满槽位数
sem_t* mutex  = sem_open("mutex",  1);              // 缓冲区互斥锁
```

**生产者**：

```c
sem_wait(empty);        // ① 申请空位（满了就等）
sem_wait(mutex);        // ② 申请缓冲区互斥锁
// ... 写缓冲区 ...
sem_post(mutex);        // ③ 释放锁
sem_post(full);         // ④ 通知消费者有新产品
```

##### 反直觉点：顺序绝对不能换

{% note danger %}
**死锁的诞生**

如果把生产者代码改成 `sem_wait(mutex); sem_wait(empty);`，假设缓冲区满了：

```
1. 生产者 P(mutex) → mutex = 0 ✓（拿到锁）
2. 生产者 P(empty) → empty = -1 ✗（阻塞，等消费者拿产品）
3. 消费者 P(full)  → full = N-1 ✓
4. 消费者 P(mutex) → mutex = -1 ✗（阻塞，等生产者放锁）
```

**生产者拿 mutex 等 empty，消费者拿不到 mutex 等 mutex —— 经典死锁**。

正确顺序必须**先 P 同步信号量（empty/full），再 P 互斥信号量（mutex）**。这样阻塞的时候不会占着 mutex，别人还能进缓冲区。

这破坏了死锁四条件中的"持有并等待"。
{% endnote %}

##### `get_fs_byte` —— 跨用户/内核空间读字符串

`sys_sem_open` 拿到用户传来的字符串指针 `name`，但**不能直接 `*name`** —— 用户空间的指针在内核态访问范围之外。

```c
char* get_name(const char* user_name) {
    static char kernel_name[16];
    int i = 0;
    char temp;
    while ((temp = get_fs_byte(user_name + i)) != '\0') {
        kernel_name[i] = temp;     // 逐字节从用户空间拷到内核空间
        i++;
    }
    return kernel_name;
}
```

{% note info %}
**fs 段前缀访问**

这就是 Lab4 讲的"`fs = 0x17` 是 Linux 0.11 的特色"的具体应用 —— 内核通过 fs 段寄存器读用户数据。`get_fs_byte` 内部用 `fs:` 段前缀访问地址。

返回 `static char kernel_name[16]` 是因为局部变量会被回收 —— `static` 让它的生命周期变成整个程序。代价是**函数不可重入**，但在关中断保护下用是安全的。
{% endnote %}

##### 共享内存 vs 其他 IPC 对比

| IPC 方式    | 速度   | 容量  | 同步需求       |
| ----------- | ------ | ----- | -------------- |
| 文件        | 慢     | 大    | 需信号量/锁    |
| 管道（pipe）| 中     | 小    | 内核自动阻塞   |
| 信号        | 快     | 极小  | 不传数据，只通知|
| 信号量      | 快     | 无    | 自身就是同步   |
| 共享内存    | **最快** | 大  | **必须配信号量**|

{% note primary %}
**一句话带走**

> 信号量 = 整数 value + 等待队列。P 操作 `value--`（< 0 就排队），V 操作 `value++`（<= 0 就唤醒一个）。生产者—消费者三件套：`empty`（空位数）、`full`（满位数）、`mutex`（互斥锁）—— **顺序绝不能换**，否则死锁。
{% endnote %}

---

#### Lab10 分配和释放物理页

物理内存管理的核心数据结构是 `mm/memory.c:188` 的一个**字节数组**：

```c
static unsigned char mem_map[ PAGING_PAGES ] = {0,};
```

每个字节代表一个物理页（4KB），值是**引用计数**：0 表示空闲，>0 表示被引用的次数。

{% note primary %}
**mem_map 的本质**

不是布尔型的"占用 / 空闲"标志，而是**引用计数** —— 支持多个进程共享同一物理页（COW、共享内存、文件缓存页全靠它）。
{% endnote %}

##### 物理内存的三层划分

```
0 ─────────────── LOW_MEM (1MB) ───── HIGH_MEMORY ────── 16MB+
│   内核 + BIOS        │   分页管理区        │  不可用
│   不参与 mem_map     │   mem_map[] 覆盖    │
└─────────────────────┴────────────────────┴──────────
```

- **0 ~ 1MB**：留给内核代码、BIOS 数据，**不参与分页管理**，物理地址 = 线性地址
- **1MB ~ HIGH_MEMORY**：主内存区，所有进程的物理页从这里分
- **HIGH_MEMORY 以上**：硬件限制（早期 PC 最多 16MB）

##### `get_free_page` —— 反向扫描的智慧

```c
unsigned long get_free_page(void) {
    __asm__(
        "std ; repne ; scasb\n\t"        // 反向扫描
        "jne 1f\n\t"                     // 全部非0，没空闲页
        "movb $1, 1(%%edi)\n\t"          // mem_map[该位置] = 1
        ...
        :"=a" (__res)
        :"0" (0), "i" (LOW_MEM), "c" (PAGING_PAGES), "D" (mem_map+PAGING_PAGES-1)
    );
    return __res;
}
```

{% note info %}
**为什么反向扫描？**

`%4` 操作数 `"D" (mem_map+PAGING_PAGES-1)` 把 EDI 指向 `mem_map` 的**最后一个字节**。`std` 设置方向标志让 `scasb` 后 EDI 自动递减，扫描方向是**从尾到头**。

**反碎片策略**：高地址页先被消耗，低地址页尽量留空。当需要连续多个物理页时，低地址区域更可能保留连续的大块。

`get_free_page` 第一次被调用时返回的是**物理页框号最大的那个** —— 报告里调试时观察到这个现象，原因就是反向扫描。
{% endnote %}

##### `free_page` —— 引用计数减 1，不是置 0

```c
void free_page(unsigned long addr) {
    unsigned long page_num = MAP_NR(addr);
    if (mem_map[page_num] > 0) {
        mem_map[page_num]--;        // ← 不是 =0，是 --
    }
}
```

为什么不直接置 0？因为**多个进程可能共享同一物理页** —— 这就是 Lab5 讲的 COW 机制：

- fork 后父子进程共享页，`mem_map` 引用计数 = 2
- 父进程写 → 触发缺页 → 内核新分配一页 → 父进程 `mem_map` 减 1 → 引用计数 = 1
- 子进程退出 → `free_page` → 引用计数 = 0 → 页真正回归空闲池

##### x86 字符串指令 —— `rep / scasb / stosl` 硬件加速

| 指令            | 作用                                                |
| --------------- | --------------------------------------------------- |
| `std`           | DF = 1（方向标志置位），EDI 自动递减                |
| `repne scasb`   | 循环比较 AL 与 `[EDI]`，不等就继续（每次 EDI ±= 1） |
| `rep stosl`     | 循环把 EAX 写入 `[EDI]`（每次 EDI ±= 4）            |

这相当于 C 里的 `for` 循环，但**完全在 CPU 微码里执行**，比手写循环快得多。Linux 0.11 大量用这种字符串指令做内存操作。

{% note primary %}
**一句话带走**

> 物理内存管理的核心是 `mem_map[]` 字节数组 —— 每字节代表一个 4KB 物理页，值是**引用计数**（不是布尔标志）。`get_free_page` 反向扫描找空闲页（反碎片），`free_page` 引用计数减 1（支持 COW 共享）。
{% endnote %}

---

#### Lab11 跟踪逻辑地址、线性地址、物理地址的映射

这是整个 OS 实验里最核心的章节之一 —— Linux 0.11 内存管理的全部精华。从一段简单的死循环程序开始：

```c
int i = 1;
int main() {
    while(i != 0) { }     // 死循环
    return 0;
}
```

变量 `i` 在编译后落在某个内存地址。从源代码到 CPU 真正访问那块物理内存，**要经过两次地址翻译**：段机制 + 页机制。

{% note primary %}
**三种地址 —— 别再混淆**

| 地址     | 形式               | 谁产生的                |
| -------- | ------------------ | ----------------------- |
| 逻辑地址 | `段选择符:段内偏移` | 程序里写的、汇编里看到的 |
| 线性地址 | 32 位无符号整数    | 段机制翻译逻辑地址后得到 |
| 物理地址 | 32 位硬件地址      | 页机制翻译线性地址后得到 |

现代 Linux 几乎不用段机制（段基址全设为 0），所以线性地址 = 逻辑地址的偏移部分。但 **Linux 0.11 充分利用段机制做进程隔离**，必须老老实实走完两层翻译。
{% endnote %}

##### 段选择符 —— 16 位的"路标"

`DS` 寄存器存的是段选择符（16 位）：

```
┌─────────────────┬─────┬───────┐
│   Index (13位)  │ TI  │  RPL  │
└─────────────────┴─────┴───────┘
```

`DS = 0x0017` 二进制是 `0000000000010111`：

- **Index = 2**：在 LDT（TI=1）里找第 3 个段描述符
- **TI = 1**：用 LDT（不是 GDT）。每个进程有自己的 LDT
- **RPL = 3**：请求特权级 3（用户态），CPU 据此做权限检查

##### 段描述符 —— 8 字节的"段说明书"

GDT/LDT 是**段描述符的数组**，每项 8 字节。LDT[2]（数据段描述符）的内容是 `0x00003fff 0x10c0f300`，按位拼出**段基址 = 0x10000000**。

这就是为什么 ds:0x3004 的线性地址 = `0x10000000 + 0x3004 = 0x10003004`。

##### LDT 怎么找到 —— 套娃式查表

```
LDTR 寄存器(0x68)  →  GDT[13]  →  LDT 物理基址 0x00f9d2d0  →  LDT[2]  →  段基址 0x10000000
```

x86 设计要求 LDT 自己也要"被一个段描述符描述"，**LDTR 寄存器本质是 GDT 中的一个选择子**。

##### 二级页表 —— 32 位拆三段

```
┌──────────┬──────────┬─────────────┐
│ 高10位    │ 中10位    │ 低12位       │
│ 页目录号  │ 页表号    │ 页内偏移     │
└──────────┴──────────┴─────────────┘
```

`0x10003004` = `0001 0000 0000 0000 0011 0000 0000 0100`：

```
0001000000 = 64      ← 页目录号
0000001100 = 3        ← 页表号
000000000100 = 4     ← 页内偏移
```

{% note info %}
**二级页表的精妙**

- **12 位偏移**：页大小 4KB = 2^12
- **10 位页表索引**：一张页表 1024 项 = 2^10
- **10 位目录索引**：一个页目录 1024 项 = 2^10
- 总寻址：2^10 × 2^10 × 2^12 = 4GB ✓

**节省内存**：不用的页表项不需要存在内存里。一级页表要 4MB / 进程，二级只用 68KB（1 个页目录 + 16 个页表，对 64MB 进程）。
{% endnote %}

##### 翻译流程 —— 三次内存访问

```
1. CR3 寄存器 = 页目录物理地址（这里是 0）
2. 读 页目录[64]      → 得到页表物理地址 0x00faa000
3. 读 页表[3]         → 得到物理页地址 0x00fa7000
4. 物理地址 = 0x00fa7000 + 4 = 0x00fa7004
```

**每次访存实际上 CPU 要访问 3 次内存**。为加速，x86 引入了 **TLB（Translation Lookaside Buffer）** —— 缓存"线性地址 → 物理地址"的映射。

##### 分段隔离 + 共享物理页

fork 出子进程后观察：

| 进程        | 逻辑地址（i） | 段基址     | 线性地址   |
| ----------- | ------------- | ---------- | ---------- |
| 父进程 PID 6 | `ds:0x3004`   | 0x10000000 | 0x10003004 |
| 子进程 PID 7 | `ds:0x3004`   | 0x14000000 | 0x14003004 |

**父子进程逻辑地址相同**（源代码一样），但 fork 时 `copy_mem` 给子进程分配了新段基址 `nr * 0x4000000`，所以段机制完成了**进程隔离**。

但**物理地址相同**！因为 fork 时 `copy_page_tables` 只复制页表项，两份页表项指向同一个物理页 —— 这就是 COW 在二级页表层面的具体表现。

{% note primary %}
**内核的恒等映射**

`boot/head.s` 启动时把全部 16MB 物理内存映射到**线性地址相同的物理地址**（identity mapping）：

```
线性地址 0x0 → 物理地址 0x0
线性地址 0x1000 → 物理地址 0x1000
```

内核代码这样设置后，自己访问任何物理地址都直接用线性地址，省去翻译成本。内核段基址 = 0，所以内核态的逻辑地址偏移 == 线性地址 == 物理地址。
{% endnote %}

{% note primary %}
**一句话带走**

> 三种地址：逻辑（段选择符:偏移）→ 线性（段机制翻译后）→ 物理（页机制翻译后）。段机制用 GDT/LDT 做进程隔离，页机制用二级页表（10+10+12 位）做虚拟内存映射。Linux 0.11 同时用两种机制，现代 Linux 段基址全设 0，只用页机制。
{% endnote %}

---

#### Lab12 输出应用程序进程的页目录和页表

Lab11 是从外部观察地址翻译，Lab12 是**自己写代码遍历二级页表**，把页目录和页表的内容打印出来。核心就是一个系统调用 `sys_table_mapping`，写双重循环遍历整个页表结构。

{% note primary %}
**实验的工程价值**

把隐藏的数据结构可视化 —— Lab11 是用 Bochs 调试器手动一个个查（痛苦），Lab12 是写代码自动遍历整个页表（高效）。

这是系统调试的标准模式 —— **当你看不清一个数据结构时，写个工具打印它**。Linux 后来发明的 `/proc` 文件系统就是这个思路的极致版本。
{% endnote %}

##### 双重循环 —— 二级页表的标准遍历

```c
int sys_table_mapping() {
    unsigned long index_of_dir, index_of_table;
    unsigned long entry;
    unsigned long page_table_base;
    unsigned long page_dir_base = 0;          // CR3 = 0，页目录在物理地址 0

    for (index_of_dir = 0; index_of_dir < 1024; index_of_dir++) {
        entry = ((unsigned long *)page_dir_base)[index_of_dir];
        if (!(entry & 1)) continue;           // 跳过无效的 PDE（P 位 = 0）

        page_table_base = 0xFFFFF000 & entry; // 取页表物理地址（清低 12 位属性）

        for (index_of_table = 0; index_of_table < 1024; index_of_table++) {
            entry = ((unsigned long *)page_table_base)[index_of_table];
            if (!(entry & 1)) continue;       // 跳过无效的 PTE
            // 打印 ...
        }
    }
}
```

外层 1024 次循环遍历**页目录项（PDE）**，每个有效的 PDE 指向一张页表。内层 1024 次循环遍历那张页表的所有**页表项（PTE）**。

##### P 位 —— "在内存中"标志

{% note info %}
**PDE/PTE 的最低位（bit 0）**

是 P（Present）标志：
- P = 1：该页/页表在物理内存中，可以访问
- P = 0：不在内存中（被换出到 swap、或未分配）→ 访问会触发缺页异常

P 位是**按需调页**（demand paging）的基础 —— 操作系统可以把暂时不用的页换出，PTE 的 P 位置 0，访问时触发异常由内核处理。
{% endnote %}

##### 物理地址直接当指针用 —— 内核恒等映射的便利

```c
entry = ((unsigned long *)page_table_base)[index_of_table];
```

`page_table_base` 是**页表的物理地址**，但代码直接把它当 C 指针解引用。这在用户态会崩溃，在 Linux 0.11 内核态却可以：

{% note primary %}
**内核段基址 = 0 + 内核恒等映射**

→ 物理地址 = 线性地址 = 逻辑地址偏移

所以内核代码里的指针既可以是"逻辑地址"（编译器视角），又可以直接拿物理地址来用。这个特性是 Lab11 讲的恒等映射的具体应用。

用户态没有这个特权 —— 用户段基址 = `nr * 0x4000000`，且没有恒等映射。
{% endnote %}

##### PDE 高 20 位 = 页表物理地址

```c
page_table_base = 0xFFFFF000 & entry;
```

PDE 是 32 位，**低 12 位是属性位**（P、R/W、U/S、A、D 等），高 20 位才是页表地址。因为页表必须页对齐（4KB 边界），低 12 位总是 0，可以腾出来存属性。

`0xFFFFF000` 的二进制是 20 个 1 后跟 12 个 0 —— 用 AND 把低 12 位清零，保留高 20 位地址。

##### 线性地址反向计算

```c
LA = (index_of_dir << 22) | (index_of_table << 12)
```

Lab11 讲的"线性地址三段拆分"的反向操作：

```
线性地址 32 位 = [页目录号:10][页表号:10][页内偏移:12]
                  ↓             ↓           ↓
                  index_of_dir  index_of_table  0（页起始）
```

{% note primary %}
**一句话带走**

> Lab12 = 给内核加一个系统调用遍历二级页表。核心模式：双重循环 + `P 位`过滤无效项 + `0xFFFFF000 & entry` 取物理地址（清属性位）+ 内核恒等映射让物理地址可直接当指针用。等价于手写一个简版的 `/proc/pid/pagemap`。
{% endnote %}

---

#### Lab13 共享内存解决生产者—消费者问题

Lab9 用文件做共享缓冲区（多消费者通过 `filebuffer.txt` 通信），慢且繁琐。Lab13 用**共享物理页**重写这个方案 —— 生产者和消费者把**同一个物理页**映射到各自的线性地址空间，通过指针直接读写，速度比文件 I/O 快几个数量级。

{% note primary %}
**共享内存的本质**

多个进程的页表项指向同一个物理页框 —— Lab11 讲的"两个线性地址映射到同一物理页"的工程实现。靠 `mem_map` 维护引用计数。
{% endnote %}

##### `shmget` —— 共享页的"分配或复用"

```c
int vector[20] = {0};          // 全局映射表：key → 物理页地址

int sys_shmget(int key, int size) {
    if (vector[key] != 0)      // 已存在
        return vector[key];

    if (size > 4096) return -EINVAL;

    int free = get_free_page();
    if (!free) return -ENOMEM;

    vector[key] = free;        // 记录 key → 物理页地址
    return vector[key];
}
```

第一次调用 `shmget(5, 4096)`：分配新页。第二次调用 `shmget(5, 4096)`（来自另一个进程）：发现 `vector[5]` 已存在，**直接返回已有地址** —— 这就是"共享"的来源。

##### `shmat` —— 把物理页"贴"到当前进程的地址空间

```c
void* sys_shmat(int shmid, const void *shmaddr) {
    if (!shmid) return NULL;
    put_page(shmid, current->start_code + current->brk);
    return (void*)current->brk;
}
```

`put_page(物理地址, 线性地址)` 修改当前进程的页表，把那个物理页映射到指定的线性地址。

{% note info %}
**关键设计：返回的是"线性地址"，不是物理地址**

- 进程 A 调用 `shmat` 拿到指针 `0x10003000`
- 进程 B 调用 `shmat` 拿到指针 `0x14003000`（不同的线性地址）
- 但两个指针指向**同一个物理页**

共享内存的本质就是多个进程的页表项指向同一个物理页框。
{% endnote %}

##### Bug 修复 —— "trying to free free page"

报告里提到一个真实 bug：程序运行到最后会报错 `trying to free free page`。

{% note danger %}
**引用计数没维护的死锁场景**

1. 生产者 `shmget(5, 4096)` → 分配物理页 P，`mem_map[P] = 1`
2. 消费者 `shmget(5, 4096)` → `vector[5]` 已存在，**直接返回 P，但 `mem_map[P]` 没动**（还是 1）
3. 生产者退出 → `free_page(P)` → `mem_map[P] = 0` → 页回归空闲池
4. 消费者退出 → `free_page(P)` → `mem_map[P]` 已经是 0 → panic！

**修复**：在 `shmget` 复用已有页时，`mem_map[page]++`：

```c
if (vector[key] != 0) {
    mem_map[(vector[key] - LOW_MEM) >> 12]++;   // ← 引用计数 +1
    return vector[key];
}
```

这个 bug 揭示了**共享资源管理的核心原则**：分配一次，引用计数 +1；释放时 -1，归零才真正回收。
{% endnote %}

##### IPC 方式速度对比

| IPC 方式    | 速度   | 容量  | 同步需求       |
| ----------- | ------ | ----- | -------------- |
| 文件        | 慢     | 大    | 需信号量/锁    |
| 管道（pipe）| 中     | 小    | 内核自动阻塞   |
| 信号        | 快     | 极小  | 不传数据，只通知|
| 信号量      | 快     | 无    | 自身就是同步   |
| 共享内存    | **最快** | 大  | **必须配信号量**|

{% note warning %}
**共享内存是最快的 IPC，但也是最危险的**

没有内核同步保护，多个进程并发读写共享内存会数据竞争。Lab13 必须配 Lab9 的信号量（empty/full/mutex）才能正确工作，**共享内存 + 信号量**是经典组合。
{% endnote %}

{% note primary %}
**一句话带走**

> 共享内存 = 多个进程的页表项指向同一物理页。`shmget` 分配/复用，`shmat` 映射到当前进程。**核心坑**：复用时必须 `mem_map[page]++` 维护引用计数，否则释放时报"trying to free free page"。
{% endnote %}

---

#### Lab14 页面置换算法

物理内存有限，进程访问的虚拟页远多于物理页时，内核必须把暂时不用的页换出（swap out）到硬盘 —— 这就是**页面置换**。Lab14 用 Windows 控制台程序模拟这个算法，重点对比 OPT、FIFO、LRU、LFU、CLOCK 五种策略。

##### 五种算法的本质对比

| 算法 | 决策依据       | 优点           | 缺点                          |
| ---- | -------------- | -------------- | ----------------------------- |
| OPT  | 未来最远才用   | **理论最优**   | 无法预知未来，仅作基准        |
| FIFO | 进入内存的顺序 | 实现最简单     | Belady 异常，性能差           |
| LRU  | 过去最久未访问 | 接近 OPT       | 实现开销大（时间戳或链表）    |
| LFU  | 过去访问次数少 | 适合热点数据   | 历史包袱（旧热点清不掉）      |
| CLOCK| 引用位近似 LRU | 硬件友好，快   | LRU 的粗糙近似                |

##### OPT —— 淘汰"未来最远才用"的页

```c
int DistanceOpt(int *BlockofMemory, int *PageNumofRef, int j, int i, int PageNumRefCount) {
    int k;
    for (k = i + 1; k < PageNumRefCount; k++)
        if (BlockofMemory[j] == PageNumofRef[k])
            return k;                  // 找到下次访问的位置
    return PageNumRefCount;            // 永远不再访问，距离最大
}
```

{% note warning %}
**OPT 无法实现**

因为操作系统不可能知道未来访问序列。它的价值是作为**理论上限** —— 评估其他算法时，用 OPT 的缺页率作为基准，看你的算法离最优还差多少。
{% endnote %}

##### FIFO —— 最简单但有 Belady 异常

```c
ReplacePage = BlockofMemory[ReplaceIndex];
BlockofMemory[ReplaceIndex] = PageNumofRef[i];
ReplaceIndex = (ReplaceIndex + 1) % BlockCount;     // 循环递增
```

FIFO 就一个指针 `ReplaceIndex`，每次缺页换出**最早进来的页**。

{% note danger %}
**Belady 异常**

FIFO 算法有个反直觉现象 —— **增加物理块数反而可能让缺页率上升**。比如引用串 `1,2,3,4,1,2,5,1,2,3,4,5`：
- 3 个物理块：缺页 9 次
- 4 个物理块：缺页 **10 次**（更多！）

这是因为 FIFO 没考虑局部性 —— 最早进来的页可能正是马上要用的。LRU 和 OPT 不会有 Belady 异常（它们属于"栈算法"）。
{% endnote %}

##### LRU —— 看过去，淘汰最久未访问

```c
int *last_use = (int*)malloc(BlockCount * sizeof(int));

for (i = 0; i < PageNumRefCount; i++) {
    int cur = PageNumofRef[i];
    if (!PageInBlockofMemory(cur, BlockofMemory, BlockCount)) {
        // 缺页：找 last_use 最小的（最久未访问）
        int min_time = last_use[0], del_idx = 0;
        for (j = 1; j < BlockCount; j++) {
            if (last_use[j] < min_time) {
                min_time = last_use[j];
                del_idx = j;
            }
        }
        BlockofMemory[del_idx] = cur;
        last_use[del_idx] = i;
    } else {
        // 命中：更新该页的最后访问时间
        for (j = 0; j < BlockCount; j++)
            if (BlockofMemory[j] == cur) {
                last_use[j] = i;
                break;
            }
    }
}
```

{% note info %}
**局部性原理 —— LRU 有效的基础**

- **时间局部性**：刚访问过的数据，短期内很可能再次访问（循环、计数器）
- **空间局部性**：访问某地址后，很可能访问其邻近地址（数组、指令顺序执行）

LRU 利用了时间局部性 —— 保留最近访问的页，淘汰老的。这就是为什么 LRU 的实际表现接近 OPT。
{% endnote %}

##### CLOCK —— LRU 的硬件友好近似

CLOCK 算法（也叫"第二次机会"）：

1. 所有页组织成**循环链表**，指针指向"下一个候选淘汰页"
2. 每页有 **1 位引用位（R）**，硬件在页被访问时自动置 1
3. 缺页时，从指针位置开始扫描：
   - R = 1：清零 R，给"第二次机会"，指针前进
   - R = 0：淘汰这一页

{% note primary %}
**CLOCK 的工程价值**

**只用 1 位就近似实现了 LRU**，硬件成本极低 —— x86 页表项的 A 位（Accessed）就是给这个用的。

Linux 内核不用精确 LRU，而是用 **Active/Inactive 链表 + 第二次机会（类似 CLOCK）**，因为它**够好且开销低**。
{% endnote %}

##### 同引用串下的缺页率对比

实验引用串 `{7,0,1,2,0,3,0,4,2,3,0,1,1,7,0,1,0,3}`，结果大致：

| 算法 | 缺页次数 | 缺页率 |
| ---- | -------- | ------ |
| OPT  | 7        | 0.389  |
| LRU  | 8        | 0.444  |
| FIFO | 10       | 0.556  |

**OPT < LRU < FIFO** —— LRU 只比 OPT 多 1 次缺页，证明局部性原理在实战中确实有效。

{% note primary %}
**一句话带走**

> 页面置换 = 物理内存不够时，按某种策略把页换到硬盘。**OPT 是理论上限**（无法实现），**LRU 是工程最优**（基于局部性），**CLOCK 是硬件友好的 LRU 近似**。FIFO 有 Belady 异常（加内存反而更糟），生产环境不用。
{% endnote %}

---

#### Lab15 动态内存分配——边界标识法

边界标识法（Boundary Tag）是 C 的 `malloc` / `free` 怎么实现的一种方案 —— 每个内存块在头部和尾部都加边界标识，让 O(1) 时间找到邻居块、合并空闲块。

{% note primary %}
**核心数据结构**

一个字节数组 `mem_map[]` 管物理页（Lab10），但 `malloc` 要管**任意大小**的字节块。边界标识法是字节级内存管理的基础方案。
{% endnote %}

##### 内存块的结构 —— 头部 + 尾部双重标识

```c
typedef struct Bound {
    struct Bound * preLink;     // 头部前驱指针（双向链表）
    struct Bound * upLink;      // 尾部 → 头部指针（定位块首）
    int tag;                    // 0=空闲，1=占用
    int size;                   // 可用空间大小（不含头尾）
    struct Bound * nextLink;    // 头部后继指针
} *Space;

#define FOOT_LOC(p) ((p) + (p->size) - 1)   // 给定头指针算尾指针
```

{% note info %}
**为什么要"双重标识"？**

- 头部的 `preLink/nextLink` 让空闲块组成**双向链表**，O(1) 删除任意节点
- 尾部的 `upLink` 让给一个块的尾部，O(1) 找到它的头部 —— 这是回收时检查"左邻居"的关键
- 头尾都有 `tag` —— 给一个块的任意一端，O(1) 判断它和邻居是不是空闲
{% endnote %}

##### 分配算法 —— 首次适应

```c
Space allocBoundTag(Space *pav, int size) {
    Space p = *pav;
    for (; p != NULL && p->size < size && p->nextLink != *pav; p = p->nextLink) ;
    if (p == NULL || p->size < size) return NULL;

    *pav = p->nextLink;
    if (p->size - size > ALLOC_MIN_SIZE) {
        p->size -= size;
        Space foot = FOOT_LOC(p);
        foot->upLink = p;  foot->tag = 0;
        p = foot + 1;
        p->size = size;
        foot = FOOT_LOC(p);
        p->tag = foot->tag = 1;
    }
    return p;
}
```

##### 三种分配策略对比

| 策略             | 找块规则                       | 优点               | 缺点                       |
| ---------------- | ------------------------------ | ------------------ | -------------------------- |
| **首次适应**     | 第一个够大的                   | 速度快             | 低地址容易聚集小碎片       |
| **循环首次适应** | 从上次位置继续找（绕一圈）     | 分配均匀，速度快   | 可能缺少大块连续空间       |
| **最佳适应**     | 找**最小的且够大**的           | 大块保留完整       | 慢（要遍历完），小碎片多   |

##### 回收算法 —— 四种合并情况

```
情况 1：左右都占用 → 直接插入空闲链表
情况 2：左空右占用 → 和左邻居合并
情况 3：左占用右空 → 和右邻居合并
情况 4：左右都空   → 三块合一
```

{% note info %}
**怎么找左右邻居？**

- **右邻居的头**：`FOOT_LOC(p) + 1`（当前块尾部的下一字节就是右邻居的头）
- **左邻居的尾**：`p - 1`（当前块头部的前一字节就是左邻居的尾）
- 知道左邻居的尾，通过 `upLink` 找到左邻居的头

这就是边界标识法的威力 —— **O(1) 时间定位邻居，O(1) 时间合并**。
{% endnote %}

{% note danger %}
**合并右块的常见 bug**

1. **漏算头部**：合并时只算 `p->size + right->size`，忘了右块还有头部和尾部的开销（共 +2 个 struct Bound），导致后续访问越界
2. **顺序错误**：先合并指针，再摘除链表节点，导致链表节点指向已经被覆盖的内存

边界标识法的代码看起来直观，但每一步指针操作都涉及多个字段，**很容易漏一个**。
{% endnote %}

{% note primary %}
**一句话带走**

> 边界标识法 = 每个内存块头尾都有标识符，构成双向链表。分配用首次适应，回收检查左右邻居的 tag 决定合并策略（4 种情况）。O(1) 找邻居，O(1) 合并 —— 这是现代 `malloc` 的基础思想。
{% endnote %}

---

#### Lab16 动态内存分配——伙伴系统

边界标识法用双向链表管任意大小的块，灵活但容易碎片。**伙伴系统换思路：所有块大小必须是 2 的幂**，用规则化结构换取高效合并。

{% note primary %}
**伙伴系统的天才设计**

通过限制块大小为 2 的幂（1, 2, 4, 8, 16, ... 字节），用**异或运算** O(1) 找到伙伴地址 —— 不需要边界标识，靠地址本身的数学结构。
{% endnote %}

##### 核心数据结构 —— FreeList 数组

```c
typedef struct _Node {
    struct _Node *llink;
    int bflag;          // 0=空闲，1=占用
    int bsize;          // 块大小（2 的幂次 k）
    struct _Node *rlink;
} Node;

typedef struct HeadNode {
    int nodesize;       // 该链表里块的大小（2^k）
    Node *first;        // 链表头指针
} FreeList[M+1];        // 数组：每个槽对应一个大小
```

`FreeList` 是 **M+1 个链表的数组**，第 k 个链表专门装大小为 `2^k` 的空闲块。

##### 伙伴的概念 —— 用异或算地址

```
buddy_addr = block_addr XOR block_size
```

为什么？因为伙伴是父块对半切出来的，**两者的地址只在第 k 位不同**（k = log2(size)）。

```
父块地址 0x1000，大小 256（2^8）
切两半：
  伙伴 A：0x1000 ~ 0x10FF（第 8 位 = 0）
  伙伴 B：0x1100 ~ 0x11FF（第 8 位 = 1）

A 的伙伴 = 0x1000 XOR 0x100 = 0x1100  ✓
B 的伙伴 = 0x1100 XOR 0x100 = 0x1000  ✓
```

##### 回收算法 —— 递归合并到不能合并

```c
void Reclaim(FreeList *pav, Node* *p) {
    Node* b = buddy(*p);                  // 算出伙伴地址
    if (b 在对应大小的空闲链表中) {
        从链表里删掉 b;
        *p = min(b, *p);
        (*p)->bsize++;
        Reclaim(pav, p);                  // 递归：再检查新块的伙伴
    } else {
        把 *p 插入 avail[(*p)->bsize];
    }
}
```

{% note info %}
**伙伴系统的优势**

只要伙伴是空闲的就一路合并，所以**永远不会产生外部碎片** —— 释放后能合并的都合并了。
{% endnote %}

##### 内部碎片 —— 伙伴系统的代价

| 请求 | 分配 | 浪费 | 利用率 |
| ---- | ---- | ---- | ------ |
| 1B   | 2B   | 1B   | 50%    |
| 5B   | 8B   | 3B   | 62.5%  |
| 17B  | 32B  | 15B  | 53%    |
| 65B  | 128B | 63B  | 51%    |

{% note warning %}
**伙伴系统的代价**

最坏情况：请求 `2^k + 1` 字节，分配 `2^(k+1)` 字节，**利用率不到 50%**。

伙伴系统用**最多 50% 的内部碎片**换**零外部碎片 + 快速合并**。对内核级别的页分配这是划算的，对小对象（几十字节）的 malloc 就不划算。
{% endnote %}

##### Linux 内核至今仍是主力

```c
// include/linux/mmzone.h
struct free_area {
    struct list_head free_list[MIGRATE_TYPES];
    unsigned long nr_free;
};

struct zone {
    struct free_area free_area[MAX_ORDER];       // 11 个 order（0~10）
};
```

`MAX_ORDER = 11`，意味着一个 zone 内最大支持 `2^10 = 1024` 页 = 4MB 的连续分配。

{% note primary %}
**Linux 坚持用伙伴系统的原因**

1. **物理页本来就是 4KB 整数倍**，2 的幂大小天然契合
2. **能快速分配大块连续物理内存**（DMA、网络缓冲需要）
3. **合并算法 O(1) + 简单**，是热路径性能保证

现代 glibc 的 `malloc` 用分层策略：小对象用 fastbin，大对象用边界标识法，超大对象用 mmap。**内核用伙伴系统，用户态 malloc 在伙伴系统之上** —— 没有一刀切的银弹。
{% endnote %}

{% note primary %}
**一句话带走**

> 伙伴系统 = 所有块大小必须是 2 的幂。伙伴地址用 `addr XOR size` 直接算出（不需要边界标识）。释放时递归合并到不能合并，**零外部碎片**，代价是最多 50% 内部碎片。Linux 内核至今用它管物理页。
{% endnote %}

---

#### Lab17 字符显示的控制

按 A 键屏幕上显示 "a" —— 看起来天经地义，背后其实经过了 **键盘硬件 → 中断 → 内核队列 → 显存** 一整条流水线。Lab17 就是把这个流水线彻底拆开。

##### tty 的三队列架构 —— 字符流的三个驿站

```
                 键盘中断
                    │
                    ▼
              ┌──────────┐
              │  read_q   │  ← 原始扫描码（按下的物理键）
              └──────────┘
                    │ copy_to_cooked
                    │ (处理退格、回车、Ctrl 等编辑键)
                    ▼
              ┌──────────┐
              │ secondary │  ← 处理过的字符（cooked，给应用读）
              └──────────┘
                    │ read 系统调用
                    │ (Shell 进程被唤醒)
                    ▼
              ┌──────────┐
              │ write_q   │  ← 要输出的字符（应用 write）
              └──────────┘
                    │ con_write
                    ▼
                显存 0xB8000
```

{% note info %}
**为什么分三个队列？**

因为生产者和消费者速度不一样 —— 键盘输入可能瞬间多个键，应用还没读；应用 write 也可能比屏幕刷新快。三队列分层缓冲，中间还能做字符处理（行编辑、Ctrl 组合）。
{% endnote %}

##### 键盘中断处理 —— 从硬件到 ASCII 的完整旅程

```
按 A 键
   ↓ 键盘控制器发 IRQ 1
   ↓ CPU 跳到 IDT[33] → keyboard_interrupt
   ↓
   读 0x60 端口拿到扫描码 0x1E    ← A 键的物理编号
   ↓
   查 key_map[0x1E] = 0x61         ← 'a' 的 ASCII
   ↓
   put_queue 把 0x61 放进 read_q
   ↓
   调 do_tty_interrupt → copy_to_cooked
   ↓
   从 read_q 读 0x61 → 放进 secondary
   ↓
   wake_up 唤醒阻塞在 secondary 上的 Shell 进程
   ↓ iret
   ↓
   Shell 进程恢复执行
   ↓ Shell 调 read(0, buf, n)
   ↓
   从 secondary 取字符到用户缓冲区
   ↓ Shell 调 write(1, buf, n) 把它打印出来
   ↓
   字符放进 write_q
   ↓ con_write
   ↓
   写入显存 0xB8000 → 屏幕显示 'a'
```

##### 扫描码 vs ASCII —— 硬件和软件的分层

```
扫描码（scancode）   = 键盘硬件对每个物理键的编号
ASCII（ascii）       = 字符编码
key_map[128]         = 扫描码 → ASCII 的映射表
```

A 键的扫描码是 0x1E，但 ASCII 'a' 是 0x61。**键盘不知道你按的是大写还是小写** —— 它只报告"按下了 0x1E 这个键"，大小写转换由内核做（看 Shift 状态、CapsLock 状态）。

##### 显存 —— 字符显示的最终归宿

VGA 文本模式下，**显存从 0xB8000 开始**，每个字符占 2 字节：

```
0xB8000:  ┌────────┬────────┬────────┬────────┬ ...
          │  'H'   │ 0x07   │  'i'   │ 0x07   │
          └────────┴────────┴────────┴────────┴ ...
           字符     属性      字符     属性
```

属性字节低 4 位是前景色，高 4 位是背景色 + 闪烁位。`0x07` = 黑底白字。

{% note primary %}
**终端文字"瞬间出现"的真相**

`con_write` 的工作就是：**从 write_q 取字符，按位置写入 0xB8000 起的显存**。CPU 写完，显示器下一个刷新周期就能看到 —— **没有"画图"过程，显存就是屏幕**。
{% endnote %}

##### Lab17 的实验：F12 切换字符替换

实验要求：按 F12 让屏幕上所有字母数字变成 `*`，再按一次恢复。

```c
int judge = 0;          // 全局开关

// 在 copy_to_cooked 里拦截 F12 按键
GETCH(tty->read_q, c);
if (c == 'L') {           // F12 的 ASCII 是 'L'（76）
    judge = !judge;
    continue;
}

// 在 con_write 里替换字符
if (judge && (isalpha(c) || isdigit(c))) {
    c = '*';
}
```

{% note info %}
**钩子点选择的工程价值**

为什么钩子加在 `copy_to_cooked` 和 `con_write`？因为这两个地方是**字符流的"汇聚点"** —— 所有键盘输入都会经过前者，所有输出都会经过后者。

**好的钩子点要在唯一汇聚处** —— 不会漏掉某些路径。这是流水线设计的额外好处：便于审计和扩展。

同样的机制是真实系统的关键功能：
- **密码输入**：终端关 echo，密码不显示
- **行模式 vs 原始模式**：行模式下回车才送数据，原始模式每个键立即送
- **Tab 补全**：拦截 Tab 键，触发补全逻辑
- **Ctrl+C 中断**：拦截 Ctrl+C，发送 SIGINT 信号
{% endnote %}

{% note primary %}
**一句话带走**

> 按 A 显示 a 的完整链路：键盘硬件 → IRQ 1 中断 → keyboard_interrupt 读扫描码 → key_map 转 ASCII → 进 read_q → copy_to_cooked 进 secondary → 唤醒 Shell → Shell read 拿字符 → write 进 write_q → con_write 写显存 0xB8000 → 屏幕显示。三队列（read_q / secondary / write_q）分层缓冲。
{% endnote %}

---

#### Lab18 实现贪吃蛇游戏

Lab17 在字符流水线上加钩子改字符显示，Lab18 把这个思路推到极致 —— **在内核里直接写一个游戏**。贪吃蛇从屏幕左上角出发，按 WASD 控制方向，吃食物长大，撞自己就死。

{% note primary %}
**实验的综合价值**

一个不到 200 行的内核态游戏，串联了 OS 课程的全部内容：中断系统、进程调度、tty 队列、显存管理、时钟中断、全局变量。**这就是为什么很多 OS 课程把它作为期末综合实验**。
{% endnote %}

##### 键盘输入异步通知游戏 —— 生产者-消费者

```c
int fflag = 0;          // 玩家1状态：0=正常模式，1=游戏开始，2-5=WASD方向
int fflag2 = 0;         // 玩家2状态：2-5=方向键
```

游戏用**两个全局变量**驱动整个状态机。键盘中断异步修改它们，游戏主循环每一步读取最新值决定方向。

| 按键       | 设置值    | 含义         |
| ---------- | --------- | ------------ |
| 'q'        | fflag = 1 | 启动游戏     |
| 'w'        | fflag = 2 | 蛇 1 向上    |
| 's'        | fflag = 3 | 蛇 1 向下    |
| 'a'        | fflag = 4 | 蛇 1 向左    |
| 'd'        | fflag = 5 | 蛇 1 向右    |

{% note info %}
**事件驱动游戏架构的最简版**

键盘是**异步事件源**，游戏循环是**同步消费者**。游戏循环每帧（一次 `snake_delay` 周期）检查一次方向标志，应用最新值。

现代游戏用 SDL、GLFW 监听事件 → 写入事件队列，主循环每帧从队列取事件，更新游戏状态。Lab18 把队列简化成单个变量，但思路完全一样。
{% endnote %}

##### 游戏循环 —— Game Loop 模式

```c
while (!game_end_flag) {
    update_direction_from_fflag();   // 1. 读输入
    erase_snake(0); erase_snake(1);  // 2. 擦除旧画面
    move_snake(0, now_dir1);         // 3. 更新逻辑（移动 + 碰撞检测）
    move_snake(1, now_dir2);
    check_head_collision();
    draw_foods();                    // 4. 绘制新画面
    draw_all_snakes();
    if (game_over1 && game_over2) break;
    snake_delay();                   // 5. 延时控制帧率
}
```

这是**所有游戏的标准循环模式**，从 Pong（1972）到 Cyberpunk 2077 都是这个结构。

##### "画图"的本质 —— 直接改显存

```c
void draw_char(int x, int y, char ch, int color) {
    unsigned short *vram = (unsigned short *)0xB8000;
    vram[y * 80 + x] = (color << 8) | ch;
}

draw_char(10, 5, '+', 0x0A);    // 蛇头（绿色）
draw_char(11, 5, '*', 0x0A);    // 蛇身
draw_char(20, 10, '#', 0x0C);   // 食物（红色）
```

**没有"画图"过程** —— 写内存就是画图。这就是为什么字符终端能做到几乎零延迟显示。

##### jiffies —— 内核计时器

```c
void snake_delay() {
    unsigned long end = jiffies + speed;
    while (jiffies < end) ;                  // 忙等待
}
```

`jiffies` 是个全局变量，每次时钟中断（10ms 一次）+1。

{% note warning %}
**忙等待（busy wait）的代价**

游戏循环期间 CPU 100% 占用。`while (jiffies < end)` 没有让出 CPU，其他进程完全没法运行。

现代内核用 `schedule_timeout()` 让出 CPU，等定时器到期再唤醒。Linux 0.11 内核态游戏简化处理 —— 反正就是教学，玩一局也就几十秒。
{% endnote %}

{% note danger %}
**为什么真实系统不会在内核里写游戏？**

1. **稳定性**：游戏 bug 会直接 panic 整个系统
2. **多用户**：内核态游戏占用所有用户的资源
3. **可移植性**：每个 OS 都要重新实现
4. **安全性**：游戏代码有内核权限，能读所有数据

正确架构是 **用户态游戏 + 内核提供 API**（sys_read 读键盘、sys_write 写终端、ioctl 控制终端模式）。这就是 Unix 哲学 —— **内核只提供机制，策略在用户态**。
{% endnote %}

{% note primary %}
**一句话带走**

> Lab18 = 在内核态写贪吃蛇。**用全局变量 fflag 跨中断和循环传递状态**，键盘中断异步写、游戏循环每帧读。游戏循环标准模式：读输入 → 擦旧 → 移动 → 画新 → 延时。综合应用了中断、调度、tty、显存、时钟全部子系统。
{% endnote %}

---

#### Lab19 proc 文件系统的实现

`/proc` 是 Linux 一个**特殊的目录**：里面的文件不在硬盘上，每次 read 时由内核**动态生成**。比如 `cat /proc/psinfo` 显示当前所有进程信息 —— 这些数据来自内核的 `task[]` 数组，不是磁盘文件。

{% note primary %}
**procfs 的本质**

文件接口下的"伪装" —— 用户态看到的是普通文件（open/read/close），内核态实际是动态生成数据。这是 Unix **"一切皆文件"哲学**的极致体现。
{% endnote %}

##### 加新文件类型 —— stat.h 的扩展

```c
// include/sys/stat.h
#define S_IFREG  0100000   // 普通文件
#define S_IFDIR  0040000   // 目录
#define S_IFBLK  0060000   // 块设备
#define S_IFCHR  0020000   // 字符设备
#define S_IFIFO  0010000   // 管道
#define S_IFPROC 0030000   // ← 新加：proc 文件
```

##### sys_read 的路由 —— 加一个 if 分支

```c
int sys_read(unsigned int fd, char *buf, int count) {
    struct file *file = current->filp[fd];
    struct inode *inode = file->f_inode;

    if (S_ISCHR(inode->i_mode))      return char_read(...);
    if (S_ISBLK(inode->i_mode))      return block_read(...);
    if (S_ISDIR(inode->i_mode))      return -EISDIR;
    if (S_ISPROC(inode->i_mode))     return psread(...);   // ← 新加
    return file_read(...);
}
```

{% note info %}
**"虚拟文件系统"的实现方式**

不是新建一套独立的系统调用，而是**在现有的 sys_read 里加分支** —— 每种特殊文件类型有自己的 read 函数。
{% endnote %}

##### psread 函数 —— 内核状态的"格式化输出器"

```c
int psread(int dev, char *buf, int count, off_t *f_pos) {
    int i, j = 0;

    if (!(*f_pos)) {                   // ← 第一次读（f_pos=0），生成内容
        memset(psbuffer, 0, SIZE);

        // 表头
        addTitle("pid", &j);
        addTitle("state", &j);
        addTitle("father", &j);
        addTitle("counter", &j);
        addTitle("start_time", &j);
        psbuffer[j++] = '\n';

        // 遍历所有进程
        for (i = 0; i < NR_TASKS; i++) {
            struct task_struct *p = task[i];
            if (p == NULL) continue;
            itoa(p->pid, &j);
            itoa(p->state, &j);
            itoa(p->father, &j);
            itoa(p->counter, &j);
            itoa(p->start_time, &j);
            psbuffer[j++] = '\n';
        }
    }

    // 把 psbuffer 的内容拷到用户空间 buf
    for (i = 0; i < count; i++, (*f_pos)++) {
        if (psbuffer[*f_pos] == '\0') break;
        put_fs_byte(psbuffer[*f_pos], &buf[i]);
    }
    return i;
}
```

##### `f_pos` 文件位置指针 —— 为什么需要它

{% note info %}
**f_pos 的双重作用**

1. **作为"是否首次调用"的标志**：第一次进入 `psread` 时 `f_pos = 0`，触发缓冲区生成。后续调用 `f_pos != 0`，跳过生成步骤，直接从缓冲区拷数据
2. **记录读取位置**：read 后 `f_pos += 字节数`，下次接着读

`cat` 命令会循环 read 直到返回 0：

```c
while ((nread = read(fd, buf, 512)) > 0) {
    write(1, buf, nread);
}
```

如果每次都重新生成 psbuffer，`f_pos` 永远不前进，cat 就死循环了。
{% endnote %}

##### `put_fs_byte` —— 跨用户/内核空间写字节

```c
put_fs_byte(psbuffer[*f_pos], &buf[i]);
```

`buf` 是用户空间的指针，内核不能直接 `buf[i] = ...`。必须通过 `put_fs_byte` 用 fs 段前缀写入 —— 这就是 Lab4 讲的"`fs = 0x17` 是 Linux 0.11 的特色"的应用。

##### 现代 Linux 的 procfs

Lab19 的 procfs 只是个玩具 —— 单一文件 `psinfo`，写死格式。现代 Linux 的 `/proc` 远超想象：

| 文件                    | 内容                              |
| ----------------------- | --------------------------------- |
| `/proc/cpuinfo`         | CPU 信息                          |
| `/proc/meminfo`         | 内存使用                          |
| `/proc/loadavg`         | 系统负载                          |
| `/proc/version`         | 内核版本                          |
| `/proc/pid/stat`        | 单个进程状态                      |
| `/proc/pid/maps`        | 进程内存映射                      |
| `/proc/sys/net/...`     | **可写** —— 调整内核参数          |

{% note primary %}
**procfs 的设计精髓**

把内核数据用文件接口暴露，让所有文件工具都能用 —— **不需要专门的系统调用，不需要新的工具集**。

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward   # 开启 IP 转发
```

这就是为什么 `/dev/null`、`/dev/zero`、`/dev/random` 都是文件 —— 它们读的内容不同，但接口完全一样。**接口复用** 是 Unix 哲学的核心。
{% endnote %}

{% note primary %}
**一句话带走**

> procfs = 用文件接口暴露内核状态。机制：加新文件类型 S_IFPROC，在 sys_read 里加分支调用 psread。psread 用 f_pos 判断是否首次调用（首次才生成数据），用 put_fs_byte 跨用户/内核空间写字节。Linux 后来发明的 `/proc/sys/` 可写文件让用户态能配置内核参数。
{% endnote %}

---

#### Lab20 打印输出 MINIX 1.0 文件系统的目录树

最后一个实验把视角拉到**最底层**：直接读硬盘镜像文件 `harddisk.img`，按 MINIX 1.0 文件系统格式解析，打印出完整的目录树。这不是在 Linux 0.11 里跑代码，而是**用 Windows 程序从外部剖析一个 MINIX 文件系统镜像**。

{% note primary %}
**实验的工程价值**

等于把整个文件系统的数据结构从零开始重新实现一遍 —— 不依赖任何内核 API，纯字节级解析。走完之后，"文件系统神秘感"就消失了。
{% endnote %}

##### MINIX 1.0 文件系统的磁盘布局

```
┌─────────┬─────────┬─────────────────┬─────────────────┬─────────────┬─────────────┐
│ 引导块  │ 超级块  │ i 节点位图块    │ 逻辑块位图块    │ i 节点块    │ 数据块      │
│ (1块)   │ (1块)   │ (s_imap_blocks) │ (s_zmap_blocks) │ (若干)      │ (其余)      │
└─────────┴─────────┴─────────────────┴─────────────────┴─────────────┴─────────────┘
逻辑块号:  0         1                 2..                    ..                  ..
```

| 区域         | 内容                                           |
| ------------ | ---------------------------------------------- |
| **引导块**   | 启动时 BIOS 加载的引导程序                     |
| **超级块**   | 文件系统元数据（节点数、块数、魔数等）         |
| **i 节点位图** | 哪些 inode 已分配（1 位 / inode）              |
| **逻辑块位图** | 哪些数据块已分配（1 位 / 块）                  |
| **i 节点块** | 所有 inode 的实际数据                          |
| **数据块**   | 文件和目录的实际内容                           |

##### 超级块 —— 文件系统的"身份证"

```c
struct super_block {
    unsigned short s_ninodes;        // i 节点总数
    unsigned short s_nzones;         // 逻辑块总数
    unsigned short s_imap_blocks;    // i 节点位图占几块
    unsigned short s_zmap_blocks;    // 逻辑块位图占几块
    unsigned short s_firstdatazone;  // 第一个数据块号
    unsigned short s_log_zone_size;  // log(块大小/逻辑块)
    unsigned long  s_max_size;       // 最大文件大小
    unsigned short s_magic;          // 魔数（标识文件系统类型）
};
```

##### i 节点 —— 文件的元数据 + 分级寻址

```c
struct d_inode {
    unsigned short i_mode;       // 文件类型 + 权限
    unsigned short i_uid;        // 所有者
    unsigned long  i_size;       // 文件大小（字节）
    unsigned long  i_time;       // 修改时间
    unsigned char  i_gid;        // 组
    unsigned char  i_nlinks;     // 硬链接数
    unsigned short i_zone[9];    // 数据块号（核心！）
};
```

`i_zone[9]` 是 MINIX 文件系统寻址的核心：

```
i_zone[0] ~ i_zone[6]: 直接块（7 个，每块 1KB = 7KB 直接寻址）
i_zone[7]:             一次间接块（指向一块，那块装 256 个块号 = 256KB）
i_zone[8]:             二次间接块（指向一块，那块装 256 个一次间接块号 = 64MB）
```

{% note info %}
**分级寻址的工程权衡**

- 小文件（< 7KB）用直接块，访问快
- 中文件（< 256KB）用一次间接
- 大文件（< 64MB）用二次间接

如果全用直接块：每文件最多 7KB。如果全用间接块：小文件也要多读一次磁盘，慢 10 倍。**分级是速度和灵活性的折衷**。

现代 ext4 用 "extents"（区段）取代这种设计 —— 一个 extent 描述"连续 N 个块"，对大文件更高效。
{% endnote %}

##### 目录的本质 —— 一个特殊文件

```c
struct dir_entry {
    unsigned short inode;     // inode 号
    char name[14];            // 文件名（最长 14 字符）
};
```

**目录在 MINIX 里就是"装着 dir_entry 数组的普通文件"**。目录的内容是 32 字节一项的目录项，每项是 `(inode 号, 文件名)`。

{% note warning %}
**14 字符文件名限制**

文件名长度限制 14 字符是 MINIX 1.0 的硬限制 —— 这就是为什么早期 Unix 文件名都很短。MINIX 2.0 扩展到 30 字符，ext2 到 255 字符。
{% endnote %}

##### 递归打印目录树 —— DFS 遍历

```c
void print_inode(unsigned short id, int tab_count, const char* name) {
    if (!is_inode_valid(id)) return;

    struct d_inode inode;
    get_inode(id, &inode);
    tab_count++;
    unsigned short mode = inode.i_mode >> 12;     // 高 4 位是文件类型

    if (mode == 4) {                              // 目录文件
        for (i = 0; i < tab_count; i++) printf("\t");
        printf("%s\n", name);

        for (m = 0; m < 7; m++) {                 // 遍历 i_zone[0..6] 直接块
            if (inode.i_zone[m] == 0) continue;
            get_partition_logical_block(inode.i_zone[m]);

            for (n = 0; n < 64; n++) {            // 每块 64 个目录项
                memcpy(&dir, &logical_block[n * 16], 16);
                if (n == 0 || n == 1) continue;   // 跳过 . 和 ..
                if (dir.inode == 0) break;
                print_inode(dir.inode, tab_count, dir.name);    // 递归
            }
        }
    } else if (mode == 8) {                       // 普通文件
        for (i = 0; i < tab_count; i++) printf("\t");
        printf("%s\n", name);
    }
}
```

##### 一次完整的"打开文件"过程

`cat /usr/root/hello.c` 在 MINIX 1.0 上的完整流程：

```
1. 从根 inode 1 开始
2. 读 inode 1 的 i_zone[0]，找到根目录数据块
3. 在根目录里找 "usr" → 得到 inode 号 N1
4. 读 inode N1，找到 /usr 的数据块
5. 在 /usr 里找 "root" → inode 号 N2
6. 读 inode N2，找 /usr/root 的数据块
7. 在 /usr/root 里找 "hello.c" → inode 号 N3
8. 读 inode N3，根据 i_zone[] 读文件内容
```

{% note info %}
**路径解析的开销**

每一层路径解析都要读 2 次磁盘（inode + 数据块）。3 层路径 = 6 次磁盘 I/O。

这就是为什么路径越深越慢 —— **dentry cache（目录项缓存）** 就是为缓解这个发明的。
{% endnote %}

##### 从 MINIX 到 ext4 —— 演化路径

| 版本      | 关键改进                                     |
| --------- | -------------------------------------------- |
| ext       | 把 MINIX 的限制放宽（更大文件、更长文件名）  |
| ext2      | 引入预留块组、ACL、扩展属性                 |
| ext3      | 加日志（journal）—— 崩溃后能快速恢复          |
| ext4      | extents（连续块）、延迟分配、大文件支持      |

{% note primary %}
**文件系统本质的简洁性**

再复杂的文件系统，底层都是"用某种结构把磁盘切成块、用某种方式把文件映射到块"。MINIX 1.0 的核心数据结构（超级块 + 位图 + inode + 数据块）30 年没变 —— ext4、XFS、Btrfs、ZFS 都能用这套框架理解，差别只在每个组件的设计选择。

Lab20 学到的所有概念都能直接套用到 ext4 上 —— 区别只在细节（extent 取代 i_zone、日志机制、动态 inode 等）。
{% endnote %}

{% note primary %}
**一句话带走**

> MINIX 1.0 文件系统 = 引导块 + 超级块 + inode 位图 + 块位图 + inode 表 + 数据块。inode 用 `i_zone[9]` 做分级寻址（7 直接 + 1 间接 + 1 二次间接，支持最大 64MB 文件）。目录本质是"装 dir_entry 数组的特殊文件"。递归遍历目录树 = DFS。核心数据结构 30 年没变，现代 ext4 仍是其变体。
{% endnote %}

---

## 总结：从 Lab3 到 Lab20 的全景

20 个实验串起操作系统的全部核心模块：

| 模块             | 对应实验                                 |
| ---------------- | ---------------------------------------- |
| **Shell 与命令** | Lab3                                     |
| **系统调用**     | Lab4、Lab9、Lab10、Lab12、Lab13、Lab19   |
| **进程管理**     | Lab5、Lab6、Lab7/8                       |
| **进程同步**     | Lab9、Lab13                              |
| **物理内存**     | Lab10、Lab11、Lab12                      |
| **虚拟内存**     | Lab11、Lab13                             |
| **页面置换**     | Lab14                                    |
| **动态分配**     | Lab15（边界标识）、Lab16（伙伴系统）     |
| **设备管理**     | Lab17（tty/键盘/显示）、Lab18（综合）    |
| **文件系统**     | Lab19（procfs）、Lab20（MINIX 1.0）      |

Lab18 是**综合应用**（在内核里写游戏，把前面所有概念用一遍），Lab19~20 是**深入底层**（看文件系统是怎么一砖一瓦搭起来的）。

走完这 20 个实验，从用户敲键盘到屏幕显示一个字符、从 `cat /etc/passwd` 到磁盘数据返回，**每一个环节你都能讲清楚**。这就是操作系统的全貌。
