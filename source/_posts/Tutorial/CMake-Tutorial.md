---
title: CMake Tutorial
date: 2025-09-21 09:37:34
tags: [CMake]
index_img: https://github.com/Richard110206/Blog-image/blob/main/cover/CMake-Tutorial.png?raw=true
category: Tutorial
category_bar: true
description: CMake is a cross-platform build system that simplifies compiling code across different operating systems and compilers. This post offers a concise introduction to its core concepts and basic usage.
---

## 前言
&emsp;&emsp;当我们只需要编译一个cpp文件时，在macOS系统中可以直接**使用g++进行编译**，**运行生成的可执行文件**即可。（对应c语言的是gcc）
```bash
richard@RicharddeMacBook-Air 1 % touch hello.cpp
richard@RicharddeMacBook-Air 1 % vim hello.cpp
richard@RicharddeMacBook-Air 1 % g++ hello.cpp
richard@RicharddeMacBook-Air 1 % ls    
a.out		hello.cpp
richard@RicharddeMacBook-Air 1 % ./a.out 
hello world
```

&emsp;&emsp;我们平时在编写程序时**通常只有一个源文件**，所有的代码都写在这个文件中，直接编译即可；但是在实际的项目中，通常会有**多个模块**，而每个模块又由多个源文件、头文件、第三方库组成，这时候再去一个个的编译效率就会低很多，而构建所做的就是自动化完成编译、链接、打包的过程，我们平时使用的ide都内置了构建系统。

## 一、CMake
&emsp;&emsp; CMake 全称为 Cross Platform Make，从名字中就能看出来这是一款**跨平台**的构建工具，它是**不自带编译工具**的，是比 Makefile 更高层次的构建工具， 相当于一个 CMake 配置文件就可以自动生成 Makefile文件（或是对应操作系统的配置文件）

| 操作系统 | 常用编译器（C/C++） |
| ---- | ---- |
| Linux | `GCC（gcc/g++）`：开源且默认；</br>`Clang（clang/clang++）`：兼容性好。 |
| macOS | `Clang：Xcode` 内置；</br>`GCC`：可通过包管理器安装（非默认）。 |
| Windows | `MSVC（Microsoft Visual C++）`：VS内置；</br>`MinGW/GCC`：跨平台兼容。 |


### （一）、只有单个源文件的情况
我们在根目录添加文件`CMakeLists.txt`，内容如下：
```txt
cmake_minimum_required(VERSION 3.31)
project(untitled)

set(CMAKE_CXX_STANDARD 20)

add_executable(untitled main.cpp)
```
让我们来逐行解析一下这段文本
{%note info%}
-  `cmake_minimum_required(VERSION 3.31)`

用于指定 CMake 的**最低版本要求**

-  `project(untitled)` 

用于定义项目的名称

- `set(CMAKE_CXX_STANDARD 20)`

用于设置 **C++ 标准**

- `add_executable(untitled main.cpp)`

用于添加一个**可执行文件**，并**指定它的源文件**
{%endnote%}

{%note info%}
**CMake 语法小贴士**：
- 命令大小写不敏感（`PROJECT` 和 `project` 等价），但**约定俗成用小写**
- 命令参数之间用**空格**或**分号** `;` 分隔
- **行注释** 以 `#` 开头，可放在任何位置
- **块注释** 使用 `#[[ ... ]]` 形式（CMake 3.0+）

```txt
# 这是一个 CMakeLists.txt 文件
cmake_minimum_required(VERSION 3.10)

#[[
这是块注释
可以跨越多行
]]
project(untitled)
```
{%endnote%}

&emsp;&emsp;随后我们即可通过这个 `CMakeLists.txt` 文件生成目标平台下的原生工程，如Windows下的Visual Studio工程，macOS下的`Xcode`工程，Linux下的`Makefile`工程，这个过程在`cmake`中叫做配置（`config`）,这个过程本质上**解决了跨平台编译问题**。

{%note info%}
**CMake 工作流程回顾**：编写 `CMakeLists.txt` → 运行 `cmake` **配置**生成 Makefile（或其他构建文件）→ 运行 `make` **编译链接**生成可执行文件 → 运行程序。
两阶段的设计是 CMake 跨平台的关键：配置阶段处理平台差异，构建阶段执行实际的编译链接。
{%endnote%}

***

&emsp;&emsp;我们运行`cmake`，它会读取 `CMakeLists.txt` 配置文件，根据项目结构、编译选项等信息，自动生成适用于当前系统的`Makefile`（或其他构建系统文件）
```bash
richard@RicharddeMacBook-Air project % cmake .
-- The C compiler identification is AppleClang 17.0.0.17000013
-- The CXX compiler identification is AppleClang 17.0.0.17000013
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/cc - skipped
-- Detecting C compile features
-- Detecting C compile features - done
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++ - skipped
-- Detecting CXX compile features
-- Detecting CXX compile features - done
-- Configuring done (0.4s)
-- Generating done (0.0s)
-- Build files have been written to: /Users/richard/project
```

这时我们发现文件夹下多了很多文件：
```bash
richard@RicharddeMacBook-Air project % ls
cmake_install.cmake	CMakeFiles		hello.cpp
CMakeCache.txt		CMakeLists.txt		Makefile
```

再运行`make`，它会读取 `CMake` 生成的 `Makefile`，并按照规则：
- **编译**所有源代码文件（如 .cpp）为目标文件（.o）
- 将目标文件**链接成最终的可执行程序**（如你看到的 main）
- **处理依赖关系**（比如某个文件修改后，只重新编译受影响的部分）

```bash
richard@RicharddeMacBook-Air project % make
[ 50%] Building CXX object CMakeFiles/main.dir/hello.cpp.o
[100%] Linking CXX executable main
[100%] Built target main
```
我们再查看文件夹，发现多出了一个名为 `main`的可执行程序
```bash
richard@RicharddeMacBook-Air project % ls
cmake_install.cmake	CMakeLists.txt		Makefile
CMakeCache.txt		hello.cpp
CMakeFiles		main
```
这时我们再运行这个可执行文件就成功输出了：
```bash
richard@RicharddeMacBook-Air project % ./main
hello world
```


### （二）、工程中的应用(多文件)

我们先来学习一下头文件的使用方法。

#### 1.头文件保护
用于防止头文件被重复包含导致的编译错误
```cpp
#ifndef _UTILS_H_    // 唯一标识符，通常是"_文件名_H_"格式
#define _UTILS_H_    // 定义该标识符

// 头文件内容（声明、宏等）

#endif  // _UTILS_H_  // 结束条件编译
```

#### 2. 只放声明，不放定义
头文件的核心作用是声明接口，而非实现代码，否则可能导致 "多重定义" 错误。

✅ 允许的内容（声明）：
- 函数声明（`int add(int a, int b);`）
- 类 / 结构体声明（`class MyClass;` 或完整类定义，类内可包含函数声明）
- 变量声明（需加`extern`，如 `extern int global_var`;）
- 宏定义（`#define MAX 100`）
- 模板声明或定义（模板必须在头文件中实现，特殊情况）

❌ 不允许的内容（定义，除非有特殊处理）：
- 普通函数定义（除非用`inline`修饰）写在相应源文件中
- 非extern变量定义（如 `int global_var = 0`; 会导致重复定义）
- 可执行代码（如独立的`for`循环、`cout`语句等）

#### 3. 好处
- 编译速度
如果把实现都写在 `.h` 文件，任何修改这个文件，所有 `#include` 它的文件都要重新编译
- 代码组织
  - `.h` 文件：快速浏览类的结构和接口
  - `.cpp` 文件：看具体实现细节

#### CMake 应用

编写主函数：
```cpp
#include <iostream>
#include "test1.h"
#include "test2.h"

int main(){
std::cout<<"hello world"<<std::endl;
testfunc1();
testfunc2();
return 0;
}
```

头文件：
```cpp
#ifndef _TEST1_H
#define _TEST1_H

#include <iostream>

void testfunc1();

#endif /*_TEST1_H*/
```
对应的实现文件：
```test1.cpp
#include <iostream>
#include "test1.h"

void testfunc1(){
std::cout<<"this is testfunc1"<<std::endl;
}
```
文件夹下文件目录：
```bash
richard@RicharddeMacBook-Air project % ls
main.cpp	test1.cpp	test1.h		test2.cpp	test2.h
```
编写`CMakeLists.txt`，将源文件都包含在里面：
```txt
cmake_minimum_required(VERSION 3.10)

project(project)

add_executable(main main.cpp test1.cpp test2.cpp)
```
其余步骤与上文相同，运行结果如下：
```bash
richard@RicharddeMacBook-Air project % ./main
hello world
this is testfunc1
this is testfunc2
```

但是如果文件很多，我们在写`CMakeLists.txt`的时候，如果将每个源文件都写上去，效率显然很低，CMake 提供一种**更简便**的方法：
```txt
cmake_minimum_required(VERSION 3.10)

project(project)

aux_source_directory(. SRC_LIST)
# 将当前目录下的所有源文件添加到SRC_LIST中
add_executable(main ${SRC_LIST})
# 将SRC_LIST中的源文件编译成可执行文件main
```

{%note danger%}
`aux_source_directory` 有一个**重要缺陷**：它在 CMake 配置阶段只会扫描一次目录，之后新增或删除源文件时**不会自动感知**，必须手动重新运行 `cmake`。此外它无法控制文件顺序、无法排除特定文件。官方推荐在现代 CMake 中显式列出源文件，或使用 `file(GLOB)` 配合 `CONFIGURE_DEPENDS` 选项：
```txt
file(GLOB SRC_LIST CONFIGURE_DEPENDS *.cpp)
add_executable(main ${SRC_LIST})
```
{%endnote%}

### （三）、外部构建（Out-of-source Build）

&emsp;&emsp;在前面的示例中我们直接在项目根目录运行 `cmake .`，这会**污染源码目录**，让目录里充斥着 `CMakeCache.txt`、`CMakeFiles/`、`Makefile` 等大量构建产物，**不利于版本管理**也容易跟源文件混淆。

&emsp;&emsp;**外部构建**（Out-of-source Build）的标准做法是**新建一个独立的 `build` 目录**，所有构建产物都放在里面，源码目录保持干净：

```bash
richard@RicharddeMacBook-Air project % ls
CMakeLists.txt	hello.cpp

richard@RicharddeMacBook-Air project % mkdir build && cd build
richard@RicharddeMacBook-Air build % cmake ..
-- The CXX compiler identification is AppleClang 17.0.0.17000013
-- Configuring done (0.3s)
-- Generating done (0.0s)
-- Build files have been written to: /Users/richard/project/build

richard@RicharddeMacBook-Air build % make
[ 50%] Building CXX object CMakeFiles/main.dir/hello.cpp.o
[100%] Linking CXX executable main
[100%] Built target main

richard@RicharddeMacBook-Air build % ls
CMakeCache.txt	CMakeFiles	Makefile	cmake_install.cmake	main
```

{%note info%}
- `cmake ..` 中的 `..` 表示 `CMakeLists.txt` 在上一级目录
- 如果想**完全清理**构建，只需删除整个 `build` 目录即可，源码目录不受影响
- 建议把 `build/` 加入 `.gitignore`
{%endnote%}

&emsp;&emsp;**多步构建**还可以通过 `&&` 连接，一条命令搞定：
```bash
mkdir build && cd build && cmake .. && make
```

### （四）、多目录项目

&emsp;&emsp;实际工程中我们通常会把不同模块**分到不同的子目录**中，例如下面的目录结构：

```
project/
├── CMakeLists.txt
├── main.cpp
├── math/
│   ├── CMakeLists.txt
│   ├── add.cpp
│   ├── add.h
│   ├── sub.cpp
│   └── sub.h
└── utils/
    ├── CMakeLists.txt
    ├── print.cpp
    └── print.h
```

&emsp;&emsp;根目录的 `CMakeLists.txt` 通过 `add_subdirectory` 把子目录**纳入构建**：
```txt
cmake_minimum_required(VERSION 3.10)
project(project)

add_subdirectory(math)
add_subdirectory(utils)

add_executable(main main.cpp)
target_link_libraries(main math utils)
```

子目录 `math/CMakeLists.txt` 把源文件打包成一个**静态库**：
```txt
add_library(math STATIC add.cpp sub.cpp)
target_include_directories(math PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
```

子目录 `utils/CMakeLists.txt` 同理：
```txt
add_library(utils STATIC print.cpp)
target_include_directories(utils PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
```

{%note info%}
- `add_library(name STATIC ...)`：把源文件编译为**静态库**（`libmath.a` / `math.lib`）。若改为 `SHARED` 则为**动态库**（`libmath.so` / `math.dll`）
- `target_include_directories` 用来告诉 CMake 哪些目录含有该目标的头文件
- `PUBLIC` 关键字表示：该包含目录**对本目标生效**，同时也**传递给链接它的目标**（如 `main`）
{%endnote%}

### （五）、链接库

&emsp;&emsp;CMake 中的库分为**静态库**（Static Library）和**动态库**（Shared Library）两种：

| 类型 | 关键字 | 产物（Linux） | 特点 |
| ---- | ---- | ---- | ---- |
| 静态库 | `STATIC` | `libxxx.a` | 在**链接时**被拷贝进可执行文件，独立运行但体积大 |
| 动态库 | `SHARED` | `libxxx.so` | 在**运行时**动态加载，体积小但部署时需带上 `.so` 文件 |

```txt
# 静态库
add_library(my_static STATIC a.cpp b.cpp)

# 动态库
add_library(my_shared SHARED c.cpp d.cpp)

# 链接到可执行文件
add_executable(main main.cpp)
target_link_libraries(main my_static my_shared)
```

`target_link_libraries` 同样支持 `PUBLIC / PRIVATE / INTERFACE` 三种可见性：
- `PRIVATE`：仅当前目标使用，**不传递**给依赖它的目标
- `INTERFACE`：当前目标**不使用**，但传递给依赖它的目标
- `PUBLIC`：相当于 `PRIVATE + INTERFACE`，既自己用又传递

```txt
# main 需要用到 my_lib 的头文件，所以 PUBLIC 传递
target_link_libraries(main PUBLIC my_lib)

# main 内部用 my_lib，但不希望暴露给依赖 main 的目标
target_link_libraries(main PRIVATE my_lib)
```

{%note info%}
**静态库 vs 动态库如何选择？**
- **静态库**：适合**最终交付独立运行**的场景（如命令行工具、嵌入式），无需带一堆 `.so/.dll`
- **动态库**：适合**多处复用、需要热更新、运行时按需加载**的场景（如插件系统、游戏 Mod）
- **简单记忆**：库大且少 → 静态；库小且多 / 需要共享 → 动态
{%endnote%}

{%note danger%}
**初学者最易踩的坑**：`target_link_libraries` 中漏写 `PUBLIC/PRIVATE/INTERFACE` 时，CMake 会默认按旧式语法处理，可能造成依赖泄漏。**新项目务必显式写明可见性**。
{%endnote%}

#### 1. 指定产物输出路径

通过预定义宏可以控制可执行程序和库文件的输出位置：

```txt
# 设置可执行程序的输出路径（Linux 下的动态库默认有执行权限，也用这个宏）
set(EXECUTABLE_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/bin)

# 设置库文件的输出路径（静态库、动态库通用）
set(LIBRARY_OUTPUT_PATH ${PROJECT_SOURCE_DIR}/lib)
```

{%note info%}
若指定路径中的子目录不存在，CMake 会**自动创建**，无需手动 `mkdir`。这两个宏属于**目录级属性**，只对当前 `CMakeLists.txt` 中定义的目标生效。
{%endnote%}

#### 2. link_libraries vs target_link_libraries

CMake 提供了两个链接库的命令，作用域不同：

| 命令 | 作用域 | 推荐度 |
| ---- | ---- | ---- |
| `link_libraries(lib)` | **全局** —— 之后定义的所有目标都会链接 | ❌ 仅简单项目 |
| `target_link_libraries(target PRIVATE lib)` | **指定目标** —— 只影响该 target | ✅ 现代 CMake 推荐 |

```txt
# ❌ 旧风格（全局污染）
link_libraries(pthread)
add_executable(app1 main1.cpp)
add_executable(app2 main2.cpp)   # app2 也会被迫链接 pthread

# ✅ 新风格（精确控制）
add_executable(app1 main1.cpp)
target_link_libraries(app1 PRIVATE pthread)
```

#### 3. link_directories 指定库搜索路径

当库文件不在系统默认路径时，需要显式告诉 CMake 去哪里找：

```txt
# 全局生效
link_directories(${PROJECT_SOURCE_DIR}/lib)

# 现代 CMake 推荐写法（CMake 3.13+，针对特定目标）
target_link_directories(main PRIVATE ${PROJECT_SOURCE_DIR}/lib)
```

{%note info%}
**静态库 vs 动态库的加载差异**：
- **静态库** 在**链接阶段**就被拷贝进可执行文件，程序启动时静态库已加载到内存
- **动态库** 在**链接阶段**不会被打包进可执行文件，仅在程序运行并调用其函数时才加载到内存，因此**多个进程可共享同一个动态库**（所以动态库又叫共享库）
{%endnote%}

### （六）、使用第三方库（find_package）

&emsp;&emsp;实际项目里我们经常要使用第三方库，比如 OpenCV、Boost、OpenSSL 等。CMake 通过 `find_package` 来定位这些库：
```txt
cmake_minimum_required(VERSION 3.10)
project(opencv_demo)

set(CMAKE_CXX_STANDARD 17)

# 查找 OpenCV 库
find_package(OpenCV REQUIRED)

add_executable(main main.cpp)

# 链接 OpenCV 库（变量 OpenCV_LIBS 由 find_package 自动提供）
target_link_libraries(main ${OpenCV_LIBS})
```

{%note info%}
`find_package` 找到库后会自动设置一系列变量供我们使用，命名约定是 `<Package>_<PART>`：
- `OpenCV_FOUND`：是否找到
- `OpenCV_INCLUDE_DIRS`：头文件目录
- `OpenCV_LIBS`：需要链接的库
- `OpenCV_VERSION`：版本号
{%endnote%}

&emsp;&emsp;很多现代第三方库还提供 **Imported Target**，这是更优雅的写法（无需手写变量名）：
```txt
find_package(OpenCV REQUIRED)
add_executable(main main.cpp)
target_link_libraries(main opencv_core opencv_highgui opencv_imgproc)
# 等价写法：target_link_libraries(main PRIVATE OpenCV::OpenCV)
```

{%note info%}
**优先使用 Imported Target**：`OpenCV::OpenCV` 这种 `命名空间::目标名` 的写法是**现代 CMake 推荐**做法。它会**自动携带头文件目录、编译选项、传递依赖**，无需手动写 `target_include_directories`。旧式 `${OpenCV_LIBS}` 变量写法仍可用，但仅作为兼容方案保留。
{%endnote%}

&emsp;&emsp;如果 CMake 找不到库，可以通过以下方式指定路径：
```bash
# 通过 CLI 参数指定
cmake .. -DOpenCV_DIR=/usr/local/Cellar/opencv/4.10.0/lib/cmake/opencv4

# 或设置环境变量
export CMAKE_PREFIX_PATH=/usr/local
```

### （七）、变量操作与列表处理

#### 1. set 拼接变量

```txt
set(SRC_1 a.cpp b.cpp)
set(SRC_2 c.cpp d.cpp)
# 把 SRC_2 和临时字符串追加到 SRC_1（结果会覆盖 SRC_1 的原值）
set(SRC_1 ${SRC_1} ${SRC_2} main.cpp)
```

#### 2. list 命令详解

`list` 比 `set` 功能更强大，常用子命令：

```txt
set(SRC a.cpp b.cpp c.cpp main.cpp)

list(APPEND SRC d.cpp)                            # 追加元素
list(REMOVE_ITEM SRC main.cpp)                    # 移除指定元素（如把测试文件从库源文件中剔除）
list(LENGTH SRC LEN)                              # 获取列表长度
list(GET SRC 0 FIRST_ITEM)                        # 按索引取元素（支持负数，-1 为末尾）
list(FIND SRC b.cpp IDX)                          # 查找元素索引，未找到返回 -1
list(REVERSE SRC)                                 # 反转列表
list(SORT SRC)                                    # 排序
list(REMOVE_DUPLICATES SRC)                       # 去重
```

{%note info%}
**CMake 中的 list 本质是用分号 `;` 分隔的字符串**。`set(var a b c)` 和 `set(var "a;b;c")` 等价，直接打印 `${var}` 会得到 `abc`（无分隔符），但通过 `foreach` 遍历会得到三个独立元素。
{%endnote%}

#### 3. 字符串移除的常见应用

通过 `file(GLOB)` 搜索源文件后，可以用 `list(REMOVE_ITEM)` 排除不需要的文件：

```txt
file(GLOB SRC_LIST ${CMAKE_CURRENT_SOURCE_DIR}/*.cpp)
# 移除测试文件，只保留库源文件
list(REMOVE_ITEM SRC_LIST ${CMAKE_CURRENT_SOURCE_DIR}/test_main.cpp)
add_library(my_lib STATIC ${SRC_LIST})
```

### （八）、流程控制（条件判断与循环）

#### 1. 条件判断 if/elseif/else

```txt
if(<condition>)
    # commands
elseif(<condition>)
    # commands
else()
    # commands
endif()
```

**常用条件表达式**：

| 类型 | 示例 | 说明 |
| ---- | ---- | ---- |
| 常量 | `if(TRUE)` / `if(FALSE)` | `ON/YES/TRUE/Y/非零` 为真，`OFF/NO/FALSE/N/0/空串` 为假 |
| 逻辑 | `if(NOT A)`、`if(A AND B)`、`if(A OR B)` | 非、与、或 |
| 数值比较 | `A LESS B`、`GREATER`、`EQUAL`、`LESS_EQUAL`、`GREATER_EQUAL` | 数值大小 |
| 字符串比较 | `A STRLESS B`、`STREQUAL`、`STRLESS_EQUAL` 等 | 字典序比较 |
| 文件判断 | `if(EXISTS path)`、`IS_DIRECTORY`、`IS_SYMLINK`、`IS_ABSOLUTE` | 文件/路径判断 |
| 列表判断 | `if(item IN_LIST LIST_VAR)` | 元素是否在列表中（CMake 3.3+） |

```txt
if(WIN32)
    message(STATUS "Building on Windows")
elseif(APPLE)
    message(STATUS "Building on macOS")
elseif(UNIX)
    message(STATUS "Building on Linux")
endif()

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    add_definitions(-DDEBUG_MODE)
endif()
```

{%note info%}
**PATH_EQUAL vs STREQUAL（CMake 3.24+）**：比较路径时 `STREQUAL` 只做字符串比较，而 `PATH_EQUAL` 会自动规范化多余的分隔符 —— 例如 `/a//b///c` 和 `/a/b/c` 用 `STREQUAL` 比较为假，用 `PATH_EQUAL` 比较为真。
{%endnote%}

#### 2. foreach 循环

```txt
# 方式 1：遍历整数区间 [0, stop]
foreach(item RANGE 10)
    message(STATUS "item = ${item}")     # 0, 1, 2, ..., 10
endforeach()

# 方式 2：遍历区间 [start, stop]，可指定步长
foreach(item RANGE 0 20 2)
    message(STATUS "item = ${item}")     # 0, 2, 4, ..., 20
endforeach()

# 方式 3：遍历列表
set(SRC a.cpp b.cpp c.cpp)
foreach(f IN LISTS SRC)
    message(STATUS "file = ${f}")
endforeach()

# 方式 4：并行遍历多个列表（CMake 3.17+）
list(APPEND NAMES ace sabo luffy)
list(APPEND AGES 17 19 19)
foreach(name age IN ZIP_LISTS NAMES AGES)
    message(STATUS "${name} is ${age}")
endforeach()
```

#### 3. while 循环

```txt
set(COUNT 0)
while(${COUNT} LESS 5)
    message(STATUS "count = ${COUNT}")
    math(EXPR COUNT "${COUNT} + 1")     # 整数运算
endwhile()
```

{%note info%}
`math(EXPR VAR "expression")` 用于执行整数运算，结果存到 `VAR` 中。
{%endnote%}

### （九）、宏定义与编译选项

#### 1. add_definitions 添加预处理宏

相当于给编译器传递 `-D` 参数：

```txt
# 等价于 g++ -DDEBUG -DVERSION=2 ...
add_definitions(-DDEBUG)
add_definitions(-DVERSION=2)
```

{%note info%}
**现代 CMake 推荐**用 `target_compile_definitions` 替代全局的 `add_definitions`，避免污染其他目标：
```txt
target_compile_definitions(main PRIVATE DEBUG_MODE VERSION=2)
```
{%endnote%}

#### 2. add_compile_options 添加编译选项

```txt
# 全局添加警告选项
add_compile_options(-Wall -Wextra -Wpedantic)

# 现代 CMake：针对特定目标
target_compile_options(main PRIVATE -Wall -Wextra)
```

#### 3. 指定 C/C++ 标准的三种方式

```txt
# 方式 1：全局变量（影响所有 target）
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)     # 必须使用，不能降级
set(CMAKE_CXX_EXTENSIONS OFF)           # 关闭编译器扩展（如 GNU 扩展）

# 方式 2：执行 cmake 时通过 -D 参数
# cmake .. -DCMAKE_CXX_STANDARD=17

# 方式 3：现代 CMake，针对特定 target
target_compile_features(main PRIVATE cxx_std_17)
```

### （十）、常用变量与命令速查

#### 1. CMake 内置变量

| 变量 | 含义 |
| ---- | ---- |
| `CMAKE_SOURCE_DIR` | 项目根目录（最外层 `CMakeLists.txt` 所在目录） |
| `CMAKE_CURRENT_SOURCE_DIR` | 当前 `CMakeLists.txt` 所在目录 |
| `CMAKE_BINARY_DIR` | 构建目录（即运行 `cmake` 的目录） |
| `CMAKE_CXX_STANDARD` | C++ 标准版本（如 11、14、17、20） |
| `CMAKE_CXX_FLAGS` | 传递给 C++ 编译器的额外参数 |
| `CMAKE_BUILD_TYPE` | 构建类型：`Debug` / `Release` / `RelWithDebInfo` / `MinSizeRel` |
| `PROJECT_NAME` | 项目名称（由 `project()` 设置） |
| `CMAKE_INSTALL_PREFIX` | `make install` 时的安装路径 |

#### 2. 常用命令

```txt
# === 项目基础 ===
cmake_minimum_required(VERSION 3.10)    # 最低版本要求
project(myproject VERSION 1.0.0 LANGUAGES CXX C)  # 项目名/版本/语言

# === 变量 ===
set(MY_VAR "hello")                     # 设置普通变量
set(MY_LIST a b c)                      # 设置列表
list(APPEND MY_LIST d)                  # 向列表追加元素
message(STATUS "VAR = ${MY_VAR}")       # 打印消息

# === 目标 ===
add_executable(main main.cpp)           # 添加可执行文件目标
add_library(mylib STATIC a.cpp b.cpp)   # 添加静态库目标
add_library(mylib SHARED a.cpp)         # 添加动态库目标

# === 目标属性 ===
target_include_directories(main PUBLIC include/)
target_link_libraries(main PRIVATE mylib)
target_compile_features(main PRIVATE cxx_std_17)  # 等价于 set CXX_STANDARD
target_compile_options(main PRIVATE -Wall -Wextra)

# === 条件判断 ===
if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    add_definitions(-DDEBUG_MODE)
endif()

if(WIN32)
    message(STATUS "Building on Windows")
elseif(APPLE)
    message(STATUS "Building on macOS")
elseif(UNIX)
    message(STATUS "Building on Linux")
endif()

# === 子目录与文件 ===
add_subdirectory(math)                  # 进入子目录构建
file(GLOB SRC_LIST CONFIGURE_DEPENDS *.cpp)
aux_source_directory(. SRC_LIST)        # 不推荐，见上文

# === 安装规则 ===
install(TARGETS main DESTINATION bin)
install(FILES mylib.h DESTINATION include)
```

#### 3. 构建类型与优化

```bash
# Debug：含调试信息，无优化
cmake .. -DCMAKE_BUILD_TYPE=Debug

# Release：开启最高优化（-O3）
cmake .. -DCMAKE_BUILD_TYPE=Release

# 多配置生成器（如 Visual Studio、Xcode）在构建时选择
cmake --build . --config Release
```

{%note danger%}
**单配置生成器（如 Makefile、Ninja）的隐藏陷阱**：若不显式指定 `CMAKE_BUILD_TYPE`，默认值是**空字符串**，意味着**既没有调试信息也没有优化**，且不会被 cache，每次重新配置都会丢失。建议在 `CMakeLists.txt` 中设置默认值：
```txt
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release)
endif()
```
{%endnote%}

### （十一）、CMake CLI 常用命令

```bash
# === 配置阶段（生成构建文件） ===
cmake -S <源码目录> -B <构建目录>     # 现代写法，一步到位
cmake -S . -B build                    # 例如
cmake -B build -DCMAKE_BUILD_TYPE=Release  # 追加参数

# === 构建阶段（执行编译） ===
cmake --build build                    # 跨平台构建（自动调用 make/ninja/msbuild）
cmake --build build -j 8               # 并行编译（8 个并行任务）
cmake --build build --target main      # 只构建 main 这个目标
cmake --build build --clean-first      # 构建前先清理

# === 安装阶段 ===
cmake --install build                  # 安装到 CMAKE_INSTALL_PREFIX

# === 其他 ===
cmake --build build --verbose          # 显示完整编译命令（调试用）
ccmake build                           # 终端 UI 修改 CMake 缓存变量
```

{%note info%}
**为什么推荐 `cmake --build` 而不是直接 `make`？** 因为 `cmake --build` 是**跨平台**的 —— 它会自动调用当前生成器的构建工具（Linux 下是 `make`，Windows 下是 `msbuild`，安装了 Ninja 时是 `ninja`），让构建命令无需关心平台差异。这也是**前端 IDE**（CLion、VS Code）内部使用的方式。
{%endnote%}

### （十二）、最佳实践

{%note info%}
**1. 永远使用外部构建**
不要在源码目录直接运行 `cmake .`，养成 `mkdir build && cd build && cmake ..` 的习惯。

**2. 现代写法优先使用 target_* 系列命令**
旧风格的全局命令（`include_directories`、`add_definitions`、`link_libraries`）影响整个项目及其子目录，容易造成污染。现代 CMake 推荐使用带 `target_` 前缀的命令，作用域明确：
```txt
# ❌ 旧风格（全局生效）
include_directories(include/)

# ✅ 新风格（只对指定 target 生效）
target_include_directories(main PRIVATE include/)
```

**3. 显式指定 C++ 标准**
使用 `target_compile_features(main PRIVATE cxx_std_17)` 比全局 `set(CMAKE_CXX_STANDARD 17)` 更精确。

**4. 不要滥用 GLOB**
如果一定要用 `file(GLOB)`，务必加上 `CONFIGURE_DEPENDS`，否则新增文件不会触发重新配置。

**5. 保持 `CMakeLists.txt` 简洁**
复杂逻辑拆到子目录的 `CMakeLists.txt` 中，根目录只做顶层组织。
{%endnote%}

## 总结

&emsp;&emsp;CMake 的内容远不止于此（还有生成器表达式、自定义命令、测试集成 CTest、打包 CPack 等高级特性），但掌握本文的内容已经足以应付日常项目中的绝大多数构建场景。**核心知识点回顾**：

- `CMakeLists.txt` 是 CMake 的配置文件，描述如何构建项目
- 工作流程是 **`cmake`（配置）→ `make` / `cmake --build`（构建）→ 运行**
- 始终使用**外部构建**（独立的 `build` 目录）保持源码目录干净
- 多模块项目通过 `add_subdirectory` + `add_library` + `target_link_libraries` 组织
- 使用 `find_package` 引入第三方库
- 现代写法优先使用 `target_*` 系列命令，避免全局污染

&emsp;&emsp;更深入的内容推荐阅读官方文档：[CMake Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) 以及经典开源项目的 `CMakeLists.txt` 写法（如 [JSON for Modern C++](https://github.com/nlohmann/json)、[OpenCV](https://github.com/opencv/opencv)）。

## 参考资料

- [CMake 保姆级教程（上） — 爱编程的大丙](https://subingwen.cn/cmake/CMake-primer/)
- [CMake 保姆级教程（下） — 爱编程的大丙](https://subingwen.cn/cmake/CMake-advanced/)
- [CMake Official Tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
- [CMake Reference Documentation](https://cmake.org/cmake/help/latest/)