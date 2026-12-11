---
title: frida简介,安装与命令使用
published: 2026-08-06
description: frida简介,安装与命令使用
image: ./cover.jpg
tags: [frida]
category: frida
draft: false
---



# frida简介
## 什么是frida
Frida 是一款开源的动态插桩工具，可以插入一些代码到原生App的内存空间去动态地监视和修改其行为，支持Windows、Mac、Linux、Android或者iOS，从安卓层面来讲，可以实现`Java`层和`Native`层`Hook`操作。
[项目地址](https://github.com/frida/frida)
[官网及使用文档](https://frida.re/)


## 相比于xposed优缺点

| 工具     | 优点                                  | 缺点                       |
| :----- | :---------------------------------- | :----------------------- |
| Xposed | 直接编写Java代码，Java层hook方便，可打包模块持久化hook | 环境配置繁琐，兼容性较差，难以Hook底层代码。 |
| Frida  | 配置简单，免重启hook。支持Java层和Native层的hook操作 | 持久化hook相对麻烦              |

## frida原理与组件

frida注入的原理就是找到目标进程,使用ptrace跟踪目标进程获取mmap，dlpoen，dlsym等函数库的偏移获取mmap在目标进程申请一段内存空间将在目标进程中找到存放frida-agent-32/64.so的空间启动执行各种操作由agent去实现

### 底层执行引擎

| 组件名称        | 功能描述                                                                                                                                                                                                                   |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| frida-gum   | 提供指令级 Hook、内存操作等底层能力的“执行引擎”。**Interceptor**提供了**inline-hook**的核心实现，还包含了代码跟踪模块**Stalker**，用于内存访问监控的**MemoryAccessMonitor**，以及符号查找、栈回溯实现、内存扫描、动态代码生成和重定位等功能                                                              |
| frida-gumjs | **桥接层**，将 **frida-gum**的底层能力封装为 JavaScript API。它将 `frida-gum` 的 C 语言 API 封装成一套完整的 **JavaScript 运行时 API**，让你可以用 JS 来调用 Gum 的所有能力。Frida 支持嵌入多种 JS 引擎，如 **V8** 或 **QuickJS**，`frida-gumjs` 负责将你的脚本代码在这些引擎中执行，并与 Gum 引擎交互。 |

### 编排与注入核心

| 组件名称            | 功能描述                                                                                                                                                           |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| frida-core      | fridahook的核心，具有进程注入、进程间通信、会话管理、脚本生命周期管理等功能，屏蔽部分底层的实现细节并给最终用户提供开箱即用的操作接口。包含了frida-server、frida-gadget、frida-agent、frida-helper、frida-inject等关键模块和组件，以及之间的互相通信底座 |
| 子组件frida-inject | 实际的注入器，负责将 agent 库加载到目标进程中。                                                                                                                                    |
| 子组件frida-helper | 辅助进程，用于处理一些需要特殊权限或隔离环境的操作。                                                                                                                                     |

### 运行时代理与部署形态

| 组件名称         | 功能描述                                                                                                                                      |
| ------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| frida-agent  | 真正被注入到目标进程内部的动态库（`.so`/`.dylib`/`.dll`）。它包含了 `frida-gumjs`，是**你的 Hook 脚本最终运行的地方**。                                                        |
| frida-server | 运行在目标设备（如 Android 手机）上的常驻后台进程。它通常需要 root 权限，负责监听来自 `frida-client` 的指令，并执行注入操作。                                                            |
| frida-gadget | 一个可以独立使用的共享库。与 `frida-agent` 需要被注入不同，`frida-gadget` 可以被**直接打包进 App**，或通过 `DYLD_INSERT_LIBRARIES` 等方式加载，使 App 自带 Frida 能力，无需额外的 server 进程。 |

### 用户交互入口 

| 组件名称         | 功能描述                                                                                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| frida-client | Frida 客户端-服务器架构中“主机”。负责把你的脚本注射入到目标程序中，并接收目标返回的日志。如将用户编写的JavaScript Hook 脚本发送到目标设备的frida-server上。目标进程中脚本的执行日志、返回的数据，都会通过 frida-client 回传并显示在你的终端或程序中。 |
| frida-tools  | frida-tools是一个独立的 Python 包，它包含了一系列命令行工具，是使用 frida-client 能力最直接、最常用的方式。frida-tools提供了覆盖不同任务的命令行工具，这个在后面介绍。                                            |


# frida安装
frida挺玄学的，不同版本可能会有不同的问题和效果，所以建议是利用conda创建多个python虚拟环境，每个环境装不同版本的frida，这样当某个版本的frida出现一些问题时可以换个frida版本试试。我自己是装了两个frida，一个是frida16.2.1, 另一个是frida17.16.4

首先安装好conda[conda - anaconda | Anaconda.org](https://anaconda.org/channels/anaconda/packages/conda/overview)
conda创建python虚拟环境（python版本建议在3.10 - 3.12之间）
```
conda create -n py_frida python=3.10 -y
```
激活py_frida环境
```
conda activate py_frida
```
安装对应版本的frida
```
pip install frida=16.2.1
```
然后根据frida版本安装对应的frida-tools
[讨论frida与frida-tools兼容版本-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-290581.htm)
```
pip install frida-tools=12.3.0
```
然后就安装成功了。



# frida常用命令


## frida-ls-devices
用于列出当前 Frida 可以连接的所有设备（本地、USB 连接的手机、远程主机等）。
```
# 直接列出所有可连接的设备
frida-ls-devices
```

## frida-ps
`frida-ps` 用于列出目标设备上的**运行中进程**或**已安装应用**。

| 参数                       | 用途                         | 典型场景                       |
| ------------------------ | -------------------------- | -------------------------- |
| **`-U`**                 | 指定 USB 连接的设备               | 绝大多数手机调试场景                 |
| **`-a, --applications`** | 仅列出**应用**（而非所有进程）          | 想查看当前打开了哪些 App             |
| **`-i, --installed`**    | 包含**所有已安装**的应用（需与 `-a` 连用） | **查找 App 的准确包名/Bundle ID** |
| **`-j, --json`**         | 以 **JSON** 格式输出，便于程序解析     | 编写自动化脚本时                   |
```
# 列出 USB 设备上所有正在运行的应用
frida-ps -Ua

# 查找目标 App 的精确包名（列出所有已安装应用）
frida-ps -Uai | grep 微信

# 列出所有进程（包括系统进程），并输出为 JSON
frida-ps -Uj
```

## frida-kill
`frida-kill` 用于通过 Frida 的通道**强制结束**目标设备上的指定进程。它需要配合 `frida-ps` 获取的 **PID** 或 **进程名** 来使用。

|参数|说明|
|---|---|
|**`-D <DEVICE-ID>`**|指定设备（ID 来自 `frida-ls-devices`）|
|**`-U`**|指定 USB 设备（常用）|
|**`<PID>` / `<进程名>`**|要终止的进程的 PID 或名称|

```
# 终止 USB 设备上 PID 为 5029 的进程
frida-kill -U 5029
# 通过设备 ID 终止指定进程（适合多设备场景）
frida-kill -D 1d07b5f6a7a72552aca8ab0e6b706f3f3958f63e 5029
# 终止 USB 设备上名为 com.example.app 的进程
frida-kill -U com.example.app
```


## frida
`frida` 命令是进行 Hook 的**核心入口**，它同时是一个 **REPL（交互式解释器）** 和 **脚本运行器**。所有复杂的 Hook 逻辑，最终都是通过这个命令注入到目标进程中的。

### 连接与模式选择：

| 注入模式     | 描述                                                      | 命令或参数                                    | 优点                                   | 主要用途                            |
| -------- | ------------------------------------------------------- | ---------------------------------------- | ------------------------------------ | ------------------------------- |
| Spawn模式  | 将启动App的权利交由Frida来控制，即使目标App已经启动，在使用Frida注入程序时还是会重新启动App | 在CLI模式中，Frida通过加上 -f 参数指定包名以spawn模式操作App | 适合于需要在App启动时即进行注入的场景，可以在App启动时即捕获其行为 | 当需要监控App从启动开始的所有行为时使用           |
| Attach模式 | 在目标App已经启动的情况下，Frida通过ptrace注入程序从而执行Hook的操作             | 在CLI模式中，如果不添加 -f 参数，则默认会通过attach模式注入App  | 适合于已经运行的App，不会重新启动App，对用户体验影响较小      | 在App已经启动，或者我们只关心特定时刻或特定功能的行为时使用 |

- **`-U`**：USB 设备。
    
- **`-f <package>`**：**Spawn 模式**，由 Frida 启动应用并注入。
    
- **`-n <name>` / `-p <pid>`**：**Attach 模式**，附加到已运行的进程。
    

### 脚本与执行控制：

- **`-l <file.js>`**：加载 JavaScript Hook 脚本。
    
- **`--no-pause`**：Spawn 后**立即恢复运行**，不暂停等待。(在高版本frida中默认为--no-pause模式)
    
- **`-e <code>`**：直接执行一行代码（One-liner）。
    

### 输出控制：

- **`-q`**：静默模式，只输出脚本结果，适合管道操作。
    
- **`-o <file> 或者 --output <file>`**：将会话输出记录到文件。
    

### 示例
```
# Spawn 模式：冷启动 App 并立即注入脚本，不暂停
frida -U -f com.example.app -l hook.js --no-pause #高版本frida默认启用--no-pause
# Attach 模式：附加到已运行的“微信”进程并加载脚本
frida -U -n "微信" -l hook.js
# 一行式 Hook（无需脚本文件）
frida -U -f com.example.app --no-pause -e "Java.perform(function() { ... })"
```


## frida REPL
当你通过frida成功注入后显示的交互界面就是frida REPL（交互式解释器）内部命令.
这些命令的核心作用是**控制 REPL 环境本身**（如管理脚本加载、切换运行状态、辅助调试），而不是在目标进程中执行 JavaScript 代码。

| 命令                          | 用途                                             | 使用场景与示例                                                                                                      |
| --------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **`%resume`**               | 恢复一个被 Spawn 模式暂停的进程。                           | 使用 `frida -f <package>` 启动应用后，Frida 默认会暂停进程。输入 `%resume` 让 App 继续运行。**警告**：应用如果暂停过久（如超过几秒），可能会被系统强制关闭。       |
| **`%load <script.js>`**     | 加载一个新的脚本到当前会话中，并重新加载 REPL 状态。                  | 在调试过程中，动态地注入另一段 Hook 代码或补丁，而无需重启整个会话。                                                                        |
| **`%reload`**               | 强制重新加载**所有**当前正在追踪的脚本。                         | 当你修改了通过 `-l` 加载的本地脚本文件后，使用此命令让修改**立即生效**，是实现“快速迭代”的核心循环命令。                                                   |
| **`%unload <script.js>`**   | 从当前会话中**移除**一个已加载的脚本。                          | 当你完成对某个特定脚本的调试后，用此命令清理环境，避免其 Hook 逻辑继续干扰后续操作。                                                                |
| **`%autoperform <on/off>`** | 切换是否自动将你在 REPL 中输入的代码用 `Java.performNow()` 包裹。 | 在 Android 平台上，Hook Java 层代码通常需要在 `Java.perform` 中执行。开启此模式（`%autoperform on`）后，你直接输入 `Java.use(...)` 等代码会更方便。 |
| **`%autoreload <on/off>`**  | 切换 `FileMonitor` 系统的自动重载功能。                    | 默认情况下，Frida 会监控脚本文件的变化并自动 `%reload`。如果你希望**手动控制重载时机**，可以将其关闭（`%autoreload off`）。                             |
| **`%time <expression>`**    | 测量并打印执行给定 JavaScript 表达式所耗费的时间。                | 用于快速的性能分析。例如，`%time Process.enumerateModules().length` 可以告诉你枚举模块需要多长时间。                                      |
| **`%exec <file.js>`**       | 在当前已加载脚本的上下文中，执行指定的文件。                         | 与 `%load` 不同，`%exec` 通常用于执行一些临时的、一次性的代码片段，而不会将其作为一个长期追踪的脚本。                                                  |
| **`%help`**                 | 打印所有可用的 REPL 命令列表。                             | 当你忘记某个命令的具体名称或用法时，随时可以输入 `%help` 来查看。                                                                        |

**退出 REPL**

- 要退出 Frida 的交互式会话，可以输入 **`exit`** 或 **`quit`**，或者使用快捷键 **`Ctrl+D`**。这会结束会话，但目标进程会继续运行（除非你是用 Spawn 模式启动并选择终止它）。
    

**Tab 补全 (Tab Completion)**

- Frida REPL 支持强大的上下文感知补全。当你输入 `%` 时，它会自动提示所有魔法命令。当你输入 `Process.` 时，它会实时从目标进程中获取属性列表进行补全，这极大地提升了编写脚本的效率




## frida-discover
`frida-discover` 是一个**辅助侦察工具**，它通过采样目标进程的执行流，来**发现哪些内部函数值得进一步追踪**。它通常与 `frida-trace` 配合使用：先用 `discover` 找到可疑函数，再用 `trace` 进行详细追踪。

其原理是基于 Stalker 引擎的动态插桩，通过采样线程执行流，找出进程中被频繁调用的函数，最终解析为可供 `frida-trace` 使用的符号列表。它的发现目标很明确——**内部函数（Internal Functions）**，尤其是那些**频繁调用（Frequently Called）** 的函数。

| 参数              | 说明            |
| --------------- | ------------- |
| **`-n <name>`** | 指定**进程名**进行发现 |
| **`-p <pid>`**  | 指定**PID**进行发现 |
| **`-U`**        | 指定 USB 设备     |

**实战示例**：

```bash
# 对 USB 设备上名为 "AppName" 的进程进行函数发现
frida-discover -U -n AppName
# 对指定 PID 的进程进行函数发现
frida-discover -U -p 1234
```

> 执行后，`frida-discover` 会在终端输出一个**按调用频率排序的函数列表**。列表中高频出现但你不熟悉的函数，就是下一步用 `frida-trace` 进行深入分析的重点目标。

不过frida-discover好像很容易导致应用程序崩溃，从而discover失败。


## frida-trace
`frida-trace` 是一个**侦察利器**，它能在**不手写 Hook 脚本**的情况下，自动生成追踪代码，快速了解程序调用了哪些函数。它会为匹配到的每个函数生成一个可编辑的 JavaScript 处理器文件。

|关键参数|用途|示例|
|---|---|---|
|**`-i <pattern>`**|按**函数名**包含追踪（支持通配符 `*`）|`-i "SSL_*"`|
|**`-I <module>`**|按**模块名**包含追踪|`-I "libnative.so"`|
|**`-x <pattern>`**|按函数名**排除**追踪（降噪）|`-x "malloc" -x "free"`|
|**`-a <module!offset>`**|按**模块+偏移**追踪（用于无导出符号）|`-a "libnative.so!0x4a1c"`|
|**`-j <class!method>`**|追踪 **Java** 方法|`-j 'javax.crypto.Cipher!$init'`|
|**`-m <pattern>`**|追踪 **Objective-C** 方法|`-m "-[NSURL *]"`|

```
# 追踪所有以 SSL_ 开头的原生函数
frida-trace -U -f com.example.app -i "SSL_*"
# 追踪 Java Cipher 类的所有方法
frida-trace -U -f com.example.app -j 'javax.crypto.Cipher!*'
# 追踪 libc 中的 open 函数
frida-trace -U -i "open" com.android.chrome
# 追踪所有函数，但排除 malloc 和 free 以减少噪音
frida-trace -U -f com.example.app -i "*" -x "malloc" -x "free"
```

`frida-trace` 生成的处理器脚本默认保存在当前目录的 `__handlers__` 文件夹中，你可以直接编辑它们来定制输出格式或添加更复杂的逻辑。frida-trace只是给了你一个模板，实际hook逻辑还得自己写。




