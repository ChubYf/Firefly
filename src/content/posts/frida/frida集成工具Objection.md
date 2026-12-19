---
title: frida集成工具Objection
published: 2026-09-05
description: frida集成工具Objection
image: ./cover.jpg
tags: [frida]
category: frida
draft: false
---



# 简介
objection是基于frida的命令行hook集合工具, 可以让你不写代码, 敲几句命令就可以对java函数的高颗粒度hook, 还支持RPC调用。可以实现诸如内存搜索、类和模块搜索、方法hook打印参数返回值调用栈等常用功能，是一个非常方便的，逆向必备、内存漫游神器。

# 环境配置
前提先安装好frida-和frida-tools
然后直接
```c
pip install objection
```
就ok了



# objection命令

## help命令解析1
### 连接与通信相关

这一组选项决定了 objection 如何与设备上的 Frida 服务端通信。默认情况下，objection 通过 **USB** 连接设备。
**`-N, --network`**  
强制使用 **TCP 网络连接**，而不是 USB。这是远程调试或设备通过 Wi-Fi 连接的场景下的关键选项。单独使用 `-N` 时，objection 会连接默认的 `127.0.0.1:27042`。

**`-h, --host TEXT`** （默认：`127.0.0.1`）  
指定 Frida 服务端所在的主机 IP 地址。**仅在配合 `-N` 时生效**。例如，如果 `frida-server` 在远程设备的 `192.168.1.100` 上监听，则需要使用 `-N -h 192.168.1.100`。

**`-P, --port INTEGER`** （默认：`27042`）  
指定 Frida 服务端的监听端口。同样**仅在网络模式（`-N`）下使用**。如果 `frida-server` 是通过 `-l` 参数自定义端口启动的（例如 `frida-server -l 0.0.0.0:12307`），则需要在此处匹配该端口。

**`-ah, --api-host TEXT`** （默认：`127.0.0.1`）与 **`-ap, --api-port INTEGER`** （默认：`8888`）  
这两个选项用于 objection 内置的 **API 服务器** 模式（对应 `objection api` 子命令）。它们指定 API 服务器**监听**的地址和端口，而不是用于连接 Frida。如果你希望以无头模式启动 objection 并通过 HTTP 接口远程控制它，才需要调整这两个值。

**`-L, --local`**  
使用**本地连接**，专门用于连接 **iOS 模拟器**中运行的进程。模拟器进程与 objection 在同一台主机上，因此不需要经过 USB 或网络设备发现流程。

---

### 目标指定相关

**`-n, --name TEXT`**  
指定要附加的**进程名称或 Bundle Identifier**。在 Android 上通常是包名（如 `com.example.app`），在 iOS 上是 Bundle ID。这是附加到已经运行的进程时最常用的方式。

**`-S, --serial TEXT`**  
当**多台设备**同时连接时，通过设备序列号（serial）指定目标设备。序列号可以通过 `adb devices`（Android）或 `frida-ls-devices` 获取。不指定时，objection 默认与第一台可用设备通信。

**`-f, --foremost`**  
附加到**当前位于前台的应用程序**。这个选项在两种场景下特别有用：(1) 你已经在设备上手动打开了目标应用，不想再去查找包名；(2) 使用**已打好 Frida Gadget 补丁的 APK** 时，由于该 APK 没有可供 objection 通过 `-n` 识别的标准 Frida 服务端，`-f` 提供了一种直接附加到 Gadget 进程的方式。

**`--uid TEXT`**  
**仅限 Android**。以指定的 Linux UID 运行注入的 Frida agent。在某些需要匹配目标应用文件系统权限，或访问特定用户数据目录的场景下可能用到。

---

### 启动与调试控制

**`-s, --spawn`**  
以 **Spawn 模式**启动目标。objection 会先创建目标进程并使其**暂停在入口点**，完成注入后再恢复运行。这与默认的“附加到已运行进程”模式相对。Spawn 模式的优势在于**不会错过应用启动早期（如 `Application.onCreate()` 或 `main()` 之前）执行的逻辑**，对绕过启动阶段的检测或 Hook 早期初始化代码至关重要。

**`-p, --no-pause`**  
与 `-s` 配合使用。Spawn 模式默认会暂停目标，等待你完成注入和准备后再手动恢复。加上 `-p` 后，注入完成后会**立即自动恢复目标运行**，适合那些不需要交互式准备、希望应用全速启动的自动化场景。

**`-d, --debug`**  
启用 objection 自身的**详细调试输出**。它会在堆栈跟踪中包含 agent 的 source map 等信息，主要用于排查 objection 或注入脚本本身的问题，而不是调试目标应用。

**`--debugger`**  
启用 **Chrome 调试端口**。这通常是为了让开发者工具（Chrome DevTools）能够连接到 objection 注入的 JavaScript 运行时，从而对 Frida agent 的 JavaScript 代码进行断点调试和性能分析。

## help命令解析2
这些是 objection 的子命令，各自承担不同的职责：有的负责**准备目标**（补丁、签名），有的负责**建立交互会话**（start、run、api），还有的负责**辅助操作**（version）。

---

### `start`：启动交互式 REPL 会话

这是 objection 最核心的日常使用入口。`start` 会附加（或 spawn）目标应用，并进入一个**交互式 REPL（读取-求值-输出循环）**，你可以在其中逐条输入 objection 的内置命令（如 `android sslpinning disable`、`ios keychain dump` 等）。

与 `explore` 的关系：两者都进入 REPL，但 `start` 是较新的语法，且支持在会话启动时进行**早期插桩**（early instrumentation）。

**关键参数（`start` 子命令自身）**：

| 参数                               | 作用                                                                                                                                                       |
| :------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`--startup-command "<cmd>"`**  | REPL 出现后立即执行一条 objection 命令，然后进入交互模式。例如 `objection -n com.example start --startup-command "android sslpinning disable"`。<br>`--startup-command`可用`-s` 替代 |
| **`--startup-script <file.js>`** | REPL 出现后立即加载并执行一个 Frida JavaScript 脚本，适合自动化绕过逻辑。<br>--startup-command可用-S 替代。跟上面区别在于一个大写一个小写                                                             |
| **`--enable-api`**               | 在启动 REPL 的同时，也开启 HTTP API 服务器，实现“手动 + 自动化”混合操作                                                                                                           |

**典型场景**：

*   **已 Root设备，附加到运行中的应用**：`objection -n "Telegram" start`
*   **Spawn 模式，注入后暂停等你准备**：`objection -s -n "com.myapp" start`（进入 REPL 后应用才恢复运行）
*   **Spawn 模式，注入后立即恢复**：`objection -s -p -n "com.myapp" start`
*   **使用已打好 Gadget 补丁的应用**：`objection -n Gadget start` 或 `objection -f start`

---

### `run`：执行单条命令后退出

`run` 是 objection 的**非交互模式**。它附加到目标后，执行**一条**指定的 objection 命令，打印结果，然后立即退出，**不进入 REPL**。这非常适合脚本化、批量处理或 CI/CD 流水线。

**基本语法**：

```bash
objection -g <pkg> run "<command>"
```

**示例**：

```bash
# 列出所有已加载的类，然后退出
objection -g com.example.app run "android hooking list classes"

# 导出 Keychain，然后退出
objection -g com.example.app run "ios keychain dump"
```

`run` 也支持 `--startup-command` 和 `--startup-script`，用于在目标命令执行前进行必要的早期准备。但需要注意，`run` 的设计目标是“**执行一条命令**”，复杂逻辑（多条命令的序列）更适合通过 `start` + `--startup-script` 或 API 模式来完成。

---

### `api`：无头模式 API 服务器

`api` 以**完全无头**的方式启动 objection，不提供 REPL，只开启 HTTP API 服务器。它专为**远程控制、自动化编排、与其他工具（如 Burp Suite 插件、自定义脚本）集成**而设计。

**启动方式**：

```bash
# 使用默认 127.0.0.1:8888
objection -g com.example.app api

# 自定义 API 监听地址和端口
objection --api-host 0.0.0.0 --api-port 9000 -g com.example.app api
```

**两种 API 模式**：

| 模式 | 端点 | 说明 |
| :--- | :--- | :--- |
| **RPC 模式** | `/rpc/invoke/<method>` | 调用 Frida agent 暴露的 RPC 方法。无参数用 GET，有参数用 POST（`Content-Type: application/json`） |
| **脚本模式** | `/script/runonce` | 向目标进程注入并执行任意 Frida JavaScript。只接受 POST，`Content-Type: text/javascript`，body 为完整脚本 |

**示例**（列出 Android 应用中的 Activity）：

```bash
curl -s -X POST "http://127.0.0.1:8888/rpc/invoke/androidHookingListActivities" \
  -H "Content-Type: application/json" -d '{}'
```

---

### `patchapk`：为 APK 注入 Frida Gadget

`patchapk` 将 `frida-gadget.so` 嵌入一个 Android APK，使其在**非 Root 设备**上启动时自动加载 Gadget，从而让 objection/Frida 能够附加。它本质上是对 `apktool`、`zipalign`、`apksigner` 等一系列工具的封装自动化。

**核心流程**（以 `--source` 为例）：

1.  通过 adb 检测目标设备架构（或由 `--architecture` 手动指定）。
2.  解包 APK。
3.  在 smali 代码中注入 `System.loadLibrary("gadget")`（如果 INTERNET 权限不存在则添加）。
4.  将对应架构的 `frida-gadget.so` 放入 `lib/<arch>/`。
5.  重新打包、zipalign、签名，生成 `<原名>.objection.apk`。

**最简用法**：

```bash
objection patchapk --source app-release.apk
```

**常用参数**：

| 参数                              | 作用                                                        |
| :------------------------------ | :-------------------------------------------------------- |
| **`-s, --source <apk>`**        | 指定待补丁的 APK 文件                                             |
| **`-a, --architecture <arch>`** | 手动指定架构（`arm64-v8a`、`armeabi-v7a`、`x86`、`x86_64`），不连接设备时必填 |
| **`--skip-signing`**            | 跳过签名步骤，适合后续统一签名（如处理 split APK）                            |
| **`--network-security-config`** | 注入一个宽松的网络安全配置，便于代理抓包                                      |
| **`--enable-debug`**            | 使补丁后的应用可调试                                                |

补丁完成并安装后，通常使用 `objection -n Gadget start` 或 `objection -f start` 来连接。

---

### `patchipa`：为 IPA 注入 Frida Gadget

`patchipa` 是 `patchapk` 的 iOS 对应物，向 IPA 文件中注入 `FridaGadget.dylib`，用于**非越狱设备**上的动态分析。

**关键约束**：iOS 的代码签名机制比 Android 严格得多。注入 Gadget 后，**必须提供有效的代码签名身份**，否则补丁后的 IPA 无法安装到设备上。

**基本用法**：

```bash
objection patchipa --source target.ipa \
  --codesign-signature "Apple Development: test@example.com"
```

`--codesign-signature` 指定用于重签的证书标识（可以是完整的签名身份字符串，也可以是证书的十六进制标识符）。

补丁并安装后，同样以 `objection -n Gadget start` 连接 Gadget 进程。

---

### `signapk`：对 APK 进行 Zipalign 与签名

`signapk` 是一个独立工具命令，对 APK 执行 **zipalign**（优化对齐）并使用 **objection 自带的调试密钥**进行签名，使其可以被 Android 系统安装。

**典型使用场景**：

*   使用 `patchapk --skip-signing` 跳过了签名，之后单独补签。
*   处理 **split APK / App Bundle**：`patchapk` 只处理 base APK，之后需要手动对各个 split config APK 逐个运行 `signapk`。

**用法**：

```bash
objection signapk app.objection.apk
# 或批量签名多个 split APK
objection signapk split_config.en.apk split_config.xxhdpi.apk
```

需要注意，`signapk` 使用的是 **objection 内置的通用调试密钥**，**不能用于发布到应用商店**，仅适合测试环境侧载安装。

---

### `version`：打印版本信息

最简单的子命令，输出当前安装的 objection 版本号，然后退出。

```bash
objection version
```

适合在脚本中做版本检查，或在排查兼容性问题时快速确认环境。

---





## 注入命令
1. attach注入
```c
objection -n com.example.try0 start
```
2. spawn注入
```c
 objection -n com.example.try0 -s -p start
```




## 命令查询
在objection进入REPL交互后
```c
-   help：不知道当前命令的效果是什么，在当前命令前加help比如:help env，回车之后会出现当前命令的解释信息
-   按空格：不知道输入什么就按空格，会有提示出来
-   jobs：可以进行多项hook
-   日志：objection的日志文件生成在 C:\Users\Administrator\.objection
```





# 常用指令

## 内存

### 查看内存中加载的所有库
```c
memory list modules (--json <localfilepath>) //后者参数是将运行结果导出成json文件
```

![](assets/Pasted%20image%2020261114151057.png)



### 查看指定库的导出函数
```c
memory list exports <module name> (--json <localfilepath>)
```

![](assets/Pasted%20image%2020261114151325.png)


### 内存dump
```c
memory dump all <localfilepath>  
memory dump from_base <base_address> <size_to_dump> <localfilepath>
```
`memory dump from_base` 的语法是 `<起始地址> <字节数> <本地路径>`。官方帮助特别提示：**有效的起始地址和大小应该参考 `memory list modules` 的输出**
![](assets/Pasted%20image%2020261114153835.png)


### 内存搜索
Objection 支持两种搜索模式。一种是字符串搜索，另一种是字节模式搜索。
```c
memory search "<pattern eg: 41 41 41 ?? 41>" --offsets-only //只获取字符串的偏移量  
memory search "<pattern eg: 41 41 41 ?? 41>" --string 
memory search "64 65 78 0a 30 33 35 00" // 字节模式搜索
memory search "password" --string // 字符串模式搜索
memory search "test" --string --offsets-only 
```
`--string`例子如下：
![](assets/Pasted%20image%2020261114154118.png)
`--offsets-only`例子如下(需要将字符串转化为十六进制)
![](assets/Pasted%20image%2020261114154254.png)


### 内存写
```c
memory write "<address>" "<pattern eg: 41 41 41 41>" (--string)
```
用于在运行时篡改数据，验证某个值是否真正参与了校验逻辑。

```bash
memory write 0x130b4060 "99999999999" --string
```

这里有一个容易被忽略的细节：**用 `--string` 写入时，默认不会自动添加字符串终止符**。如果你把 `"11111111"` 改写成 `"123456"`，但原位置后续字节仍然保留了旧字符串的尾部，目标程序读到的可能不是你预期的新值。稳妥的做法是显式写入完整的字节序列，包含终止符 `00`：

```bash
memory write 0xc9354450 "31 32 33 34 35 36 00"
```

上面这条命令写入的字节对应 `"123456\0"`，可以避免残留数据干扰。


### 内存读
拿到地址后，用 `memory read` 查看该位置的实际内容
```bash
memory read --size 32 0x7f8a3c2a18
```
`--size` 指定读取的字节数。加上 `--hexdump` 会以十六进制 + ASCII 并排的形式呈现，便于识别字符串和结构：
```bash
memory read --hexdump --size 64 0x7f8a3c2a18
```


### 内存堆搜索示例
用于在 Java 堆中定位**已经存在的、特定类的对象实例**，是分析运行时对象状态、提取内存中敏感数据的关键手段。
与 `memory search` 在原始内存字节中盲目搜索字符串不同，`android heap search instances` 利用 Frida 的 `Java.choose` 机制，在堆上扫描指定 Java 类的所有**存活实例**。
```bash
android heap search instances <class> (eg: com.example.test)
android heap search instances <完全限定类名>
```

![](assets/Pasted%20image%2020261114161709.png)



### 调用实例方法
1. 直接调用（`android heap execute`）
```bash
android heap execute <Hashcode> <methodname>
```
这是最直接的方式，适用于**无参数**或**参数类型简单**（如字符串、整数）的方法。
![](assets/Pasted%20image%2020261114163045.png)
 
 2. 进入编辑器环境（`android heap evaluate`）
当方法需要**构造复杂参数**（如自定义对象、嵌套结构），或者你想在调用前后执行额外的逻辑（如拼接返回值、循环调用）时，`heap execute` 的参数传递能力就不够了。这时需要使用 `android heap evaluate`
```bash
android heap evaluate <Handle>
```
执行后，Objection 会进入一个**迷你 JS 编辑器**。在这个环境中，你可以通过预置的 **`clazz`** 变量直接引用你定位到的那个实例，然后执行任意 Frida 兼容的 JavaScript 代码

![](assets/Pasted%20image%2020261114163550.png)



## hook

### 列出所有已加载的activties/classloader...
可通过`android hooking list`查看具体可以list的内容
![](assets/Pasted%20image%2020261114164310.png)

###  搜索类/方法

```bash
android hooking search <name> //name可以全类名(或者方法)，也可以是部分关键字
```

![](assets/Pasted%20image%2020261114165951.png)


### hook类的所有方法(不包括构造方法)

```bash
android hooking watch class <classname> (--dump-args)(--dump-backtrace)(--dump-return)
```
- `--dump-args`：hook方法的参数并打印
- `--dump-backtrace`：hook方法的调用栈并打印
- `--dump-return`：hook方法的返回值并打印


### hook类的指定方法(包括重载方法)

```bash
android hooking watch class_method <classname.method> (--dump-args)(--dump-backtrace)(--dump-return)  
//如果是构造方法，则method的值即为$init
```



### hook 单个重载方法(需指定参数类型)

```bash
android hooking watch class_method <classname.method> "paramterTypes" (--dump-args)(--dump-backtrace)(--dump-return)
```


### 查看hook列表

```
jobs list
```


### 取消hook

```bash
jobs kill
```


### 附加hook

在某些app hook时， 需要在启动时hook，为了避免错过hook时机，采用附加模式，在objection 启动时就注入app。（也可以不这么做，而是先hook后启动程序）
```bash
objection -g <packageName> explore --startup-command <"xxx">
```


### 设置方法返回值（仅限Boolean类型）
```bash
android hooking set return_value "<fully qualified class method>" "<optional overload>" (eg: "com.example.test.doLogin") <true/false>
```



### 为指定类中的各个方法生成hook代码
```bash
android hooking generate simple <classname>
```
不过生成的只是大致框架，没有详细的内部方法实现，这些还得靠自己写。


### 为指定类生成hook代码
```bash
android hooking generate class <classname>
```
这个比较详细



## 启动Activity或Service
```bash
android intent launch_activity <activity_class>  
android intent launch_service <service_class>
```
如果应用的启动权限没有设置好，就可以达到Activity绕过的效果，比如说不用登陆就可以进入某些界面！！！


## 关闭 ssl 效验
```bash
android sslpinning disable
```


## 关闭 root 检测

```bash
android root disable
```

## 显示 app 相关环境变量

```bash
env
```
可以看到缓存目录（cacheDirectory）以及安装后应用所在目录（packageCodePath）等。



## 指令解释
```bash
help <command>
```




# todo