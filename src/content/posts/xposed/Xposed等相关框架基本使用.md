---
title: Xposed等相关框架基本使用
published: 2026-11-21
description: Xposed等相关框架基本使用
image: ./cover.jpg
tags: [Xposed]
category: Xposed
draft: false
---

# Xposed简介
## Xposed是什么
Xposed 是一个 Android 系统级 Hook 框架，由 rovo89 开发，可在已 Root 的设备上通过拦截系统 API 来修改应用与系统行为，无需修改 APK 或刷入定制 ROM。原版 Xposed **早已停止维护**，最高只支持 Android 8（Oreo）。





## Xposed的发展
主线：**原版 Xposed → EdXposed → LSPosed → Vector**，API 保持向下兼容，模块写法基本不变。

| 名称       | 注入基础              | 注入模式    | 地址                                                                                 | 支持版本     | 状态      |
| -------- | ----------------- | ------- | ---------------------------------------------------------------------------------- | -------- | ------- |
| Xposed   | 替换app_process     | 全局      | https://github.com/rovo89/Xposed                                                   | 2.3- 8.1 | 停止      |
| EDXposed | Riru              | 全局      | https://github.com/ElderDrivers/EdXposed                                           | 8.0-10   | 淘汰      |
| LSPosed  | Zygisk            | LSPlant | https://github.com/LSPosed/LSPosed                                                 | 8.1-14   | 14(已归档) |
| Vector   | Zygisk/ZygiskNext | 作用域     | [JingMatrix/Vector: Modern Xposed Framework](https://github.com/JingMatrix/Vector) | 持续更新     | 活跃维护    |
###  Xposed

- **2012-03-31**：rovo89 在 XDA 发布初代 Xposed，最初基于 **Dalvik（Android 2.3 Gingerbread）**，原理：替换 `/system/bin/app_process`，修改 system 分区，全局注入所有进程
    - 优点：不用改 APK、不用刷完整 ROM，靠模块修改 APP 运行逻辑；很快诞生 GravityBox 等经典模块
- **2014 Android 5.0 Lollipop**：Google 从 Dalvik 切换为 ART，原版 Xposed 直接失效，rovo89 花很久重构 ART 版本，中间很长一段时间没有可用 XP 框架
- **2017.10**：Android 7.0/7.1 Nougat 官方版放出
- **2017-12-17**：原版最终稳定版 **v89**，支持 Android 8.0/8.1 Oreo
- **2018-01-29**：v90-beta3（Oreo Beta），这是原版最后一个预览版；**从此不再更新**，官方不支持 Android 9 及以上
- 缺点：修改 system 分区、全局注入，OTA 升级容易砖机；痕迹明显；rovo89 后续不再维护，仓库归档


### EdXposed

原版停更之后社区第一个大规模继任方案：

- 依赖：**Riru**（Magisk 模块，Zygote 注入），Systemless，不再修改 system 分区
- Hook 引擎二选一：**YAHFA / SandHook**
- 支持：Android 9 ~ Android 11
- 缺点：依然是**全局注入**（和原版 XP 一样，所有进程加载模块）、性能差、容易系统卡顿、稳定性一般；Riru 本身后来被 Magisk 官方废弃
- 现状：早已归档淘汰，现在基本没人用

### LSPosed

EdXposed 的重构升级版：

- 自研 Hook 引擎：**LSPlant**（解决 SandHook/YAHFA 各种 ART 兼容性 bug）
- 早期同时支持 Riru；后面主推 **Zygisk（Magisk 内置）**，Riru 版本逐渐废弃
- 革命性特性：**作用域 Scope**，模块只注入勾选 APP，隔离、性能、隐藏性大幅提升
- 支持范围：Android 8.1 ~ Android 14；最后稳定版 v1.9.2（2023-10）
- **2024-01-08**：开发团队因社区网络攻击、人身攻击宣布停更，GitHub 仓库归档只读

> 重点：**你写的 Xposed 模块代码，就是面向 LSPosed 这套 API**，和原版 XP 兼容

### Vector

LSPosed 归档后的社区主力分叉，2026 年正式改名 Vector：

- 底层：依然基于 LSPlant + Zygisk / ZygiskNext（KernelSU）
- 支持：Android 8.1 ~ Android 17，持续跟进新版 ART
- 兼容：**传统 Xposed API 完全兼容**，老模块大多直接跑；同时新增 libxposed 新 API
- 定位：Android15+ 想要跑 XP 模块，只能选 Vector





## Xposed及相关框架原理

### Xposed
替换系统 `app_process`，劫持 Android Zygote 进程；APP 启动时，框架可以拦截任意 Java 函数，改参数、改返回值、替换执行逻辑。（框架本身不带功能，功能全部靠模块--也就是我们自己写的xposed模块，xposed模块相当于一个小app）
```
┌─────────────────────────────────────────────────────────────┐
│ init (内核启动第一个用户进程)                                │
└───────────────────────┬─────────────────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────┐
│ 🟦 原生 app_process 被替换成 Xposed 改造版 app_process       │
│   ├─ 先启动 ART / Dalvik VM                                 │
│   ├─ 🟨 加载 XposedBridge.jar（Java层）                      │
│   │    ├─ 读取所有模块 xposed_init，实例化模块入口           │
│   │    └─ 注册 JNI 接口，对接原版Native Hook（改ArtMethod入口）│
│   └─ 继续启动 Zygote 主逻辑                                  │
└───────────────────────┬─────────────────────────────────────┘
                        ▼ fork() 克隆进程
┌─────────────────────────────────────────────────────────────┐
│ Zygote 子进程（App进程，自动继承Bridge，全局）               │
│   ├─ ClassLoader加载App Dex → 触发 IXposedHookLoadPackage   │
│   ├─ 🟩🟨 你的模块：findAndHookMethod → XposedBridge.hookMethod │
│   └─ Native层：修改 ArtMethod.entry_point 跳板劫持方法       │
└─────────────────────────────────────────────────────────────┘
```

#### 注入方式
原生 `app_process` 是 Zygote 的入口程序；Xposed 提供一个**包装版 app_process**：

1. 系统启动，运行 Xposed 改造后的 `app_process`
2. 先启动自己的 **XposedBridge**（Java 层核心）
3. 再继续执行原本 Zygote 的初始化逻辑
4. **Zygote 每 fork 一个新进程，子进程自动带上 XposedBridge**（全局注入，所有进程都加载模块）
XposedBridge就是提供给我们去实现模块功能的接口。


#### Dalvik/ART时期hook方法
- Dalvik 是解释器，方法信息存在 `DexMethod`（libdex.so的结构体）。 Xposed 修改方法结构体里的 **入口指针**，把目标方法执行流劫持到自己的 trampoline（跳板）函数。 执行顺序： `原方法调用 → trampoline（Xposed）→ beforeHookedMethod → [可选调用原方法] → afterHookedMethod`

- ART 是 AOT 预编译，Dex → Oat（机器码）。 原版 XP 的 ART Hook：修改 `ArtMethod` 结构体的两个关键字段：
	- `entry_point_from_quick_compiled_code_`：机器码入口 把入口指向跳板，实现劫持。 
	- 缺点：ART 内部结构是 Google 私有，Android 9 一改 `ArtMethod` 布局，原版直接失效。


#### XposedBridge
XposedBridge 是 Xposed 的 Java 层中间层、API 规范层，是模块开发者唯一直接与Xposed交互的部分；它对上给模块提供 API，对下通过 JNI 调用底层 Native Hook 引擎（原版 XP/ SandHook/YAHFA/LSPlant）。

```
模块（模块开发者写的APK） ←→ XposedBridge（Java API、回调分发、模块加载） ←→ Native底层Hook引擎
```





### EdXposed
EdXposed = **Riru（Zygote 注入） + XposedBridge（兼容原版 XP 上层 API） + 二选一 Hook 后端：YAHFA / SandHook**，是原版 Xposed 停更之后、LSPosed 之前的过渡方案

```
┌─────────────────────────────────────────────────────────────┐
│ init                                                         │
└───────────────────────┬─────────────────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────┐
│ 🟦 app_process (原生Zygote，不替换)                           │
│   └─ 🟩 Riru（Magisk模块，Native）                           │
│       └─ inline hook libart!forkAndSpecialize                │
└───────────────────────┬─────────────────────────────────────┘
                        ▼ fork触发，Riru拦截回调
┌─────────────────────────────────────────────────────────────┐
│ 新建App子进程                                                │
│   ├─ 🟩 Riru 注入 EdXposed Native Runtime（SandHook/YAHFA）  │
│   ├─ 🟨 加载兼容版 XposedBridge（重新实现，API兼容）         │
│   │    └─ 加载模块、分发 handleLoadPackage 回调              │
│   ├─ 🟩🟨 模块调用 findAndHookMethod                          │
│   └─ Native：SandHook(改ArtMethod入口) / YAHFA(替换vtable替身) │
└─────────────────────────────────────────────────────────────┘
```
#### 注入方式
通过Magisk模块Riru注入
Riru 的本质：在 Zygote 早期阶段，**inline hook libart 的 `forkAndSpecialize`**，拿到 fork 新 App 进程的回调机会，把 EdXposed 的 native 库和 Bridge 注入进去。

- EdXposed 虽然有应用列表，**早期版本默认全局注入所有进程**（和原版 XP 一样的通病）；后面才增加可选的白名单 Scope，但底层模型依然是 Riru 全局劫持 fork；
- Riru 是 inline hook libart 的 native 函数，依赖内存里修改机器码跳板；后面 Magisk 官方废弃 Riru 路线，转向 Zygisk；
- 不碰 system 分区，刷机风险比原版 Xposed 低很多。


#### 底层hook后端
- YAHFA（Yet Another Hook Framework for ART）
	YAHFA 思路：**动态生成 Dex 替身方法**，替换目标类的方法表里面的 ArtMethod 指针。
- SandHook（asLody）
	SandHook 思路：**硬编码 ArtMethod 结构体偏移，直接修改 entry_point_from_quick_compiled_code_ 入口指针**（和原版 Xposed ART 版思路同源）


#### 上层:XposedBridge
直接复用原版 Xposed 的 Bridge API






### LSPosed
LSPosed 分为早期 Riru 版与主流 **Zygisk 版**，现在大多只用 Zygisk 版；上层 API 和原版 Xposed / EdXposed 完全兼容，底层注入模型、Hook 引擎全部重做。

Zygisk = **Zygote + Magisk**，是 Magisk v24.0 起内置的 **Zygote 注入框架**，用来在 App 进程 fork 出来之前，把模块代码注入进去，替代老旧 Riru

LSPosed = Zygisk（注入底座） + LSPlant（Native Hook 引擎） + 兼容版 XposedBridge（Java 调度层）

```
┌─────────────────────────────────────────────────────────────┐
│ init                                                         │
└───────────────────────┬─────────────────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────┐
│ 🟦 app_process (原生Zygote，不修改)                          │
│   └─ 🟩 Zygisk（Magisk内置Native）                           │
│       └─ Hook forkAndSpecialize，拿到fork回调                │
└───────────────────────┬─────────────────────────────────────┘
                        ▼
┌─────────────────────────────────────────────────────────────┐
│ Zygisk 判断：当前目标进程 是否在模块【Scope作用域】列表？     │
├───────────────┬──────────────────────────────────────────────┤
│ ❌不在Scope    │ ✅在Scope                                    │
│ 直接放行，不注入 │ 🟩注入 LSPlant(Native Hook引擎)               │
│ 无Bridge、无模块│ 🟨加载LSPosed兼容XposedBridge                 │
│               │    ├─读取模块、xposed_init、实例化模块           │
│               │    └─分发 handleLoadPackage                   │
│               │ 🟩🟨模块 findAndHookMethod                   │
│               │ 🟩LSPlant：替换ArtMethod（替身Method方案）      │
└───────────────┴──────────────────────────────────────────────┘
```



#### 注入方式
Zygsik注入。Zygisk 是 Magisk v24+ 自带的 Zygote 注入框架，替代 Riru。

1. Zygote 启动时，Magisk 把 Zygisk 的 so 注入 Zygote；
2. Zygisk inline hook `forkAndSpecialize` / `forkSystemServer`，拦截每一次创建新进程的事件；
3. **最重要区别于 Riru：在 fork 子进程之前就做 Scope 判断**
    - 当前进程不在任意模块的作用域列表 → 直接放行，**不做任何注入，子进程干净无 LSPosed 代码**
    - 在作用域列表 → 才允许把 LSPosed 的 native runtime 注入刚 fork 出来的子进程

与Riru区别：fork 全部注入，Scope 只是上层 Bridge 里的过滤； Zygisk+LSPosed：fork 阶段就决定要不要注入，不在 Scope 零开销。


#### hook方法
Native Hook: LSPlant。
LSPlant 是 LSPosed 自研的 ART Hook 引擎，用来替代 SandHook / YAHFA。 SandHook 的做法：硬编码 `ArtMethod` 结构体偏移，原地修改入口指针；Android 版本一变偏移直接失效。 LSPlant 的方案：**ArtMethod 替换法（method replacement）**

1. 在 ART Runtime 内部新建一个替身 ArtMethod（trampoline 跳板方法）；
2. 替身方法内部包含 JNI 回调逻辑，用来通知上层 XposedBridge；
3. 修改目标类的方法表（vtable/itable/direct method table），把原来指向原 ArtMethod 的指针替换成替身；
4. 保留原 ArtMethod 的引用，供 `param.callOriginal()` 调用原逻辑。

与YAHFA区别：
- **YAHFA**：运行时动态生成 Dex，造出一个替身 Java 方法，拿到替身 ArtMethod，替换目标类 vtable 里的指针；依赖 DexMaker，有 Dex 加载开销，Android12 ART 大改后基本失效。
- **LSPlant**：直接在 ART Runtime 内部新建替身 ArtMethod（不生成 Dex 文件），替换目标类方法表指针；原生对接 ART，不依赖 DexMaker，规避 ART 内联、AOT 带来的大量问题，适配 Android12~14。

 LSPlant 优势：

- 不依赖硬编码 `ArtMethod` 内部字段偏移，适配 Android 8.1 ~ Android14；
- 兼容静态方法、实例方法、构造方法；
- SELinux enforcing 下稳定；
- 规避了 YAHFA 动态生成 Dex 带来的性能开销与 ART 优化问题。

局限：被 ART 完全内联、部分系统关键私有方法、某些被 Runtime 特殊保护的方法无法 Hook。


#### 兼容实现的XposedBridge
不是直接用 rovo89 的原版 XposedBridge.jar，是LSPosed团队重新实现的一套，API 签名完全对齐，兼容Xposed api用法。





### Vector
Vector 是 LSPosed 的持续维护分支，底层 Hook 引擎依然是 LSPlant，注入模型沿用 Zygisk 按需 Scope 注入；最大升级是跟进 Android15+ ART、新增 libxposed 新 API，同时兼容传统 Xposed API。


#### 注入方式
原版 LSPosed 只适配 Magisk 内置 Zygisk；Vector 同时支持两套注入底座：

1. **Magisk Zygisk**（传统路线）
2. **KernelSU + ZygiskNext / NeoZygisk**（KernelSU 环境，现在很多新机型用这个）

注入逻辑和原版 LSPosed 一致：



#### hook方式
依旧是LSPosed的LSPlant
Vector 没有换掉 LSPlant，而是持续维护、适配新版 ART（Android15、16、17..)



#### 上层api
 双API兼容

1. **传统兼容 API（`de.robv.android.xposed.*`）** 完全保留， Xposed 模块（`IXposedHookLoadPackage`、`findAndHookMethod`）**无需修改直接跑**，上层调用链路不变： 模块 → Bridge → JNI → LSPlant
2. **新增 libxposed 现代 API（API101/102）** 一套全新原生优先 API，面向新开发模块：
    - 支持热重载模块
    - 更好的进程隔离、用户隔离
    - 减少 Java 层 Bridge 开销，部分能力直接 Native 侧调用
    - 新模块可以选择用 libxposed，老模块继续走传统 Xposed API，两套并行共存

> 注意：libxposed 是可选新规范，不是强制替换旧 API。




由于我只有已root的android12手机，所以使用LSPosed进行学习。


# LSPosed学习

## 环境准备
Andorid Studio, 已root的Android手机，在手机上已安装Magisk和LSPosed。


## 前置准备工作
首先在Android Studio中新建空项目，不需要任何Activity。

### 库和依赖引入
我们需要引入Xposed的库，不过它并没有上传到MavenCentral上，所以我们需要在`settings.gradle.kts`里修改一下
```
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://api.xposed.info/") //添加这一行即可
        }
    }
}

```
之后，进入我们**app目录下的build.gradle.kts**，引入xposed的依赖
```
dependencies {
    // LSPosed 官方接口，只编译期依赖，不打进APK
    compileOnly 'de.robv.android.xposed:api:82'
    // compileOnly 'de.robv.android.xposed:api:82:sources'// 不要导入源码，这会导致idea无法索引文件，从而让语法提示失效
}
```
需要注意的是`// compileOnly 'de.robv.android.xposed:api:82:sources'//` **不要导入源码，这会导致idea无法索引文件，从而让语法提示失效**。 `api-82-sources.jar` 只包含 `.java` 源文件，用于在 IDE 中查看实现，所以不导入不影响程序编译和运行，唯一可能的影响是点击 Xposed 类时看不到源码；如果对此有需要，可以在 Android Studio 的 **External Libraries** 中选中 `de.robv.android.xposed:api:82`，通过 **Choose Sources** 手动附加 `api-82-sources.jar`。





### 模块作用域文件设置
两种作用域：1.推荐作用域（写在 APK 里，开发者预设）和 2.用户实际作用域（LSP 框架数据库保存）
legacy 老模块和新版 modern 模块: legacy老模块兼容Xposed api。modern模块是LSPosed自研模块，不再兼容原版Xposed。
这里使用legacy老模块。


#### 方式1：推荐作用域
推荐作用域：只是给用户安装模块的作用域建议。
具体操作：
1. 我们要在`./app/src/main/res/values`目录下创建`arrays.xml`，填入下面的内容：
```xml
<resources>  
    <string-array name="xposedscope" >  
        <!-- 这里填写模块的作用域应用的包名，可以填多个。 -->  
        <item>ceui.lisa.pixiv</item>  
        <item>com.xjs.ehviewer</item>  
        <item>com.picacomic.fregata</item>  
    </string-array>
</resources>
```

2. 之后在`AndroidManifest.xml` 的 `<application>` 内添加 meta
```xml
<meta-data  
    android:name="xposedscope"  
    android:resource="@array/xposedscope"/>
```





#### 方式2：固定作用域
固定作用域：强制模块安装在指定作用域中。
legacy模块并没有强制锁定作用域能力，用户一定能改。固定作用域运用在modern模块中。




### 声明模块
作用：让 LSPosed 识别出我们当前写的app是一个 Xposed 模块并读取关键重要信息。
在`app/src/main/AndroidManifest.xml`配置：
```xml
<application
	....>				
	<!-- 是否为Xposed模块 （核心，缺了LSPosed无法识别出app是否没模块）--> 
	<meta-data 
		android:name="xposedmodule" 
		android:value="true"/> 
	
	<!-- 模块的简介（在框架中显示）不影响模块加载 --> 
	<meta-data 
		android:name="xposeddescription" 
		android:value="我是Xposed模块简介" /> 
	
	<!-- 模块最低支持的Api版本 一般填54即可 --> 
	<meta-data 
		android:name="xposedminversion" 
		android:value="54"/> 
	
	
	<!-- 模块作用域 （可选但推荐）--> 
	<meta-data 
		android:name="xposedscope" 
		android:resource="@array/xposedscope"/>

</application>
	
```

然后在`src/main`目录下创建一个文件夹名叫`assets`，并且创建一个文件叫`xposed_init`，**注意，它没有后缀名！！**。  
接着我们需要创建一个入口类，名叫`MainHook`（或者随便你想取什么名字都行），创建好后回到我们的`xposed_init`里并用文本文件的方式打开它，输入我们刚刚创建的类的完整路径。
```
com.chuby.XposedStudy.MainHook
```




### 包管理器安装与启动选项

#### 包管理器安装
Android Studio 默认安装方式：`adb install`快速静默安装，**不会完整触发系统包变更广播**。
PackageManager（pm）安装：走系统标准安装流程，安装完成后系统发出包更新广播。
LSPosed Manager 就是靠监听包管理器广播，扫描新 APK、读取 `AndroidManifest` 的 `xposedmodule` 标记。
选择LSPosed Manager保证系统感知到新安装 APP，LSPosed 能正常识别模块。

- 具体操作：在Run那里编辑一下启动配置，勾选`Always install with package manager`



#### 启动选项
LSP 模块**本质是一个被 Zygote 注入的代码库，本身不需要运行界面**。默认配置中app启动选项为Activity界面，如果我们点run编译运行后会自动启动我们的模块app，但是我们并没有写Activity界面，这样就会报错。所以我们应该将启动选项设置为空。

- 具体操作：依旧是在Run那里将`Launch Options`改成`Nothing`







## Xposed api解析
官方api参考文档：[Xposed Framework API](https://api.xposed.info/reference/packages.html)


### 入口接口: IXposedMod
`IXposedMod` 是 **Xposed / LSPosed API 里的标记接口（Marker Interface）**
 **它是空接口，没有任何方法，不能直接 implement；只用来做类型标记，框架识别到它的子接口，就认为这是一个 Xposed 模块入口类**

继承关系（所有模块入口都间接继承 IXposedMod）

```
IXposedMod（标记基接口）
├─ IXposedHookZygoteInit        // Zygote 初始化回调
├─ IXposedHookLoadPackage       // 最常用：App 加载回调
└─ IXposedHookInitPackageResources // App 资源初始化回调
```



模块必须在 `assets/xposed_init` 里写入口类全名（每行一个），并实现下面接口之一或多个：

| 接口                                | 回调方法                                                    | 触发时机                     | 关键参数                            |
| --------------------------------- | ------------------------------------------------------- | ------------------------ | ------------------------------- |
| `IXposedMod`                      | —（标记接口）                                                 | —                        | 所有入口的父接口                        |
| `IXposedHookZygoteInit`           | `handleZygoteInit(StartupParam)`                        | Zygote 启动，**最早**，每个进程都会走 | `param.modulePath`＝模块 APK 路径    |
| `IXposedHookLoadPackage`          | `handleLoadPackage(LoadPackageParam)`                   | 每个应用进程加载时（**最常用**）       | 见下                              |
| `IXposedHookInitPackageResources` | `handleInitPackageResources(InitPackageResourcesParam)` | 应用 Resources 初始化时        | `packageName`、`res`(XResources) |

`LoadPackageParam` 字段
```
lpparam.packageName      // 包名
lpparam.processName      // 进程名，多进程判断用（如 com.x:push）
lpparam.classLoader      // ★ Hook 应用类必须用它，别用 getClassLoader()
lpparam.appInfo          // ApplicationInfo
lpparam.isFirstApplication // 是否该进程首个 Application
```


#### IXposedHookLoadPackage

```
void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable;
```

- 时机：目标 APP 进程加载类之后、`Application.onCreate()` **之前**回调
- `lpparam`：`packageName` / `processName` / `classLoader` / `appInfo`
- 用途：Hook APP 内 Java 方法，业务 Hook 全部写在这里
- 注意：LSPosed 是**作用域注入**，只会回调你勾选的目标包；原版 Xposed 是所有进程都会回调

#### IXposedHookZygoteInit

```
void initZygote(StartupParam startupParam) throws Throwable;
```

- 时机：Zygote 进程启动极早期，所有 APP fork 出来之前
- 此时只有 Android Framework 类可用，**没有应用 ClassLoader**
- 用途：全局系统级 Hook、提前替换系统类、初始化全局变量
- 注意：LSPosed 中一般不推荐滥用，容易全局污染、大范围崩溃

#### IXposedHookInitPackageResources

```
void handleInitPackageResources(XC_InitPackageResources.InitPackageResourcesParam resparam) throws Throwable;
```

- 时机：APP 资源（layout/string/drawable）加载阶段
- 用途：**资源替换**（替换图片、文字、布局），配合 `XResources`
- 现在资源 Hook 兼容性差，很多新版 Android/LSPosed 场景下失效





### hook核心: XposedBridge
`XposedBridge`（全类名：`de.robv.android.xposed.XposedBridge`）是 **Xposed API 的总入口类，Java 层和 Native 层的桥梁**，模块开发者几乎所有 Hook 能力都经由它暴露；LSPosed / EdXposed 都是**兼容实现这套 API**，底层换成 LSPlant/Riru，但上层 `XposedBridge` 接口不变。

|API|说明|
|---|---|
|`hookMethod(Member, XC_MethodHook)` → `Unhook`|Hook 单个 `Method`/`Constructor`（最底层，其他都封装它）|
|`hookAllMethods(Class, String name, cb)` → `Set<Unhook>`|Hook **所有同名重载**，抗混淆/抗版本差异首选|
|`hookAllConstructors(Class, cb)` → `Set<Unhook>`|Hook 全部构造函数|
|`unhookMethod(Member, cb)`|解除指定回调|
|`invokeOriginalMethod(Member, thisObject, args)`|主动调原方法（**不会触发 hook，防递归**）；static 传 `null`|
|`log(String)` / `log(Throwable)`|写 Xposed/LSPosed 日志（比 logcat 好找）|
|`getXposedVersion()` / `XPOSED_BRIDGE_VERSION`|框架 API 版本（原版 89，LSPosed ≥90）|

```java
public final class XposedBridge {
    // JNI 原生方法，真正去修改 ART 方法的底层入口
    private static native XC_MethodHook.Unhook hookMethodNative(Member method, XC_MethodHook callback);

    // 【最常用】Hook 单个方法/构造
    public static XC_MethodHook.Unhook hookMethod(Member hookMethod, XC_MethodHook callback)

    // Hook 同名所有方法（重载）
    public static Set<XC_MethodHook.Unhook> hookAllMethods(Class<?> hookClass, String methodName, XC_MethodHook callback)

    // Hook 全部构造函数
    public static Set<XC_MethodHook.Unhook> hookAllConstructors(Class<?> hookClass, XC_MethodHook callback)

    // 绕过 Hook，直接调用原始方法（非常重要！）
    public static Object invokeOriginalMethod(Member method, Object thisObject, Object[] args) throws Throwable

    // 日志，tag=Xposed，同时写入 logcat + 调试文件
    public static void log(String text)
    public static void log(Throwable t)

    // 获取框架版本号
    public static int getXposedVersion()
}

```

**限制**：不能 hook 字段、抽象/接口无实现方法；极短方法可能被 ART 内联导致「hook 了但没生效」；同一方法挂多个 callback 会**叠加**执行。


####  hookMethod

```java
public static XC_MethodHook.Unhook hookMethod(Member hookMethod, XC_MethodHook callback)
```

- **作用**：Hook 单个 Method/Constructor（`Member`是 Method、Constructor 父类），是最底层 Hook 入口，`hookAllMethods/hookAllConstructors`内部最终调用它
- 参数
    - `hookMethod`：反射拿到的`Method`或`Constructor`对象
    - `callback`：`XC_MethodHook`回调，包含`beforeHookedMethod`、`afterHookedMethod`
- 返回：`XC_MethodHook.Unhook`，调用`unhook()`可以取消这个 Hook
- 底层流程：Java 层注册回调 → 调用 native `hookMethodNative` → 虚拟机替换方法入口为`xposedCallHandler` → 方法被调用时回调`handleHookedMethod`，进入 before/after
- 示例
```java
Method m = TextView.class.getDeclaredMethod("setText", CharSequence.class);
XposedBridge.hookMethod(m, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) {
        // 调用原方法前执行
        param.setResult("拦截替换");
    }
    @Override
    protected void afterHookedMethod(MethodHookParam param) {
        // 原方法执行后执行
    }
});
```



#### hookAllMethods

```java
public static Set<XC_MethodHook.Unhook> hookAllMethods(Class<?> hookClass, String methodName, XC_MethodHook callback)
```

- **作用**：Hook 类下**所有同名方法（重载）**，比如多个参数版本的`test()`
- 返回：Unhook 集合，循环 unhook 全部取消
- 风险：ROM 定制、重载多时容易误 Hook，慎用

#### hookAllConstructors

```java
public static Set<XC_MethodHook.Unhook> hookAllConstructors(Class<?> hookClass, XC_MethodHook callback)
```

- **作用**：Hook 一个类**全部构造方法**，适合拦截对象实例化
- 注意：构造方法没有名字，全部归类为`<init>`

#### invokeOriginalMethod

```java
public static Object invokeOriginalMethod(Member method, Object thisObject, Object[] args) throws Throwable
```

- **重点**：**调用被 Hook 前原始方法**，和`Method.invoke()`本质区别：
    - `Method.invoke()`：会再次触发 Hook 回调（循环递归）
    - `invokeOriginalMethod()`：绕过 Hook，直接走原始函数逻辑
- 典型场景：在 before 里修改参数，再主动调用原方法

```java
// param.invokeOriginalMethod() 底层就是封装这个函数
Object ret = XposedBridge.invokeOriginalMethod(method, obj, new Object[]{"参数"});
```



#### log

```java
public static void log(String text)
public static void log(Throwable t)
```

- 输出日志，同时写入：`/data/xposed/debug.log` + logcat，Xposed Installer 日志面板可直接查看，模块调试首选

```java
XposedBridge.log("hook成功");
```

#### getXposedVersion

```java
public static int getXposedVersion()
```

- 获取框架版本号（原版 Xposed、EdXposed、LSPosed 都兼容），用于版本判断，废弃字段`XPOSED_BRIDGE_VERSION`不再推荐使用

#### 常量 BOOTCLASSLOADER

```java
public static final ClassLoader BOOTCLASSLOADER
```

- 系统 Boot 类加载器，用来加载 framework 系统类（如`android.os.*`），**不能加载 App 自己的类**

#### 私有 Native 底层函数
理解原理用，不直接调用
```java
private static native void hookMethodNative(Member method, Class<?> declaredClass, int slot, Object additionalInfo);
```

- JNI 入口，真正修改虚拟机函数指针的地方：修改 ART/Dalvik 方法的`nativeFunc`，指向 Xposed 统一处理函数`xposedCallHandler`
- `handleHookedMethod`：Java 层统一分发入口，native 触发后，在这里遍历该方法注册的所有`XC_MethodHook`回调，执行 before/after









### Xposed重要回调函数
 `XCallback` → **XC_MethodHook** → **XC_MethodReplacement**

`XC_MethodReplacement` 是 `XC_MethodHook` 的**子类封装**，专门用来一键替换整个方法逻辑
继承关系图
```
Object
└── XCallback（回调基类，优先级管理）
    └── XC_MethodHook（普通方法钩子）
        └── XC_MethodReplacement（方法全替换钩子）
```


#### XC_MethodHook
```java
public abstract class XC_MethodHook extends XCallback {
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {}
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {}
}
```

-  beforeHookedMethod（方法执行前回调）
 时机：**原方法还没执行**  
 能力：
1. 读取、修改入参 `param.args`
2. `param.setResult(xxx)`：**直接截断原方法，不执行原逻辑，返回你指定的值**
3. `param.setThrowable(throwable)`：让本次调用直接抛出异常
4. 打印日志、条件判断
 一旦调用 `setResult` / `setThrowable`，原方法不会执行，也不会进入 after


- afterHookedMethod（方法执行后回调）
时机：**原方法正常跑完 / 抛出异常之后**
能力：
1. `param.getResult()`：拿到原方法返回值（可以修改返回值，再次 setResult 覆盖）
2. `param.throwable`：判断原方法是否抛异常，可捕获、替换异常
3. 读取执行后的对象状态
 如果 before 里调用了 setResult 截断，**after 依然会执行**
示例：
```java
XposedHelpers.findAndHookMethod(
    TextView.class,
    "setText",
    CharSequence.class,
    new XC_MethodHook() {
        @Override
        protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
            // 获取原始参数
            CharSequence oldText = (CharSequence) param.args[0];
            XposedBridge.log("原始setText参数：" + oldText);

            // 修改参数
            param.args[0] = "被Hook替换的文字";
        }
    }
);
```





#### XC_MethodReplacement
```java
public abstract class XC_MethodReplacement extends XC_MethodHook {
    protected abstract Object replaceHookedMethod(MethodHookParam param) throws Throwable;
}
```
- 本质：封装好的**完全替换**，等价于 before 里直接 setResult
- 内部逻辑：自动在 before 执行 `replaceHookedMethod` 的返回值，截断原方法
- 适合：直接替换整个方法逻辑，不需要原方法执行

```java
new XC_MethodReplacement() {
    @Override
    protected Object replaceHookedMethod(MethodHookParam param) throws Throwable {
        return "固定返回值";
    }
}
```
不适合：需要先执行原方法、再修改返回值的场景，这种直接用普通 XC_MethodHook




#### MethodHookParam用法
`MethodHookParam` 是 `XC_MethodHook` 两个回调（`beforeHookedMethod` / `afterHookedMethod`）里唯一的上下文对象，承载**本次方法调用的全部信息**，用来读 / 改参数、对象、返回值、异常。


##### param.thisObject

- 含义：**调用这个方法的实例对象**
- 静态方法：`thisObject == null`（静态方法不属于实例）
- 用法：读取 / 修改实例的字段、调用它的其他方法

```
// 实例方法：拿到调用者对象
TextView tv = (TextView) param.thisObject;
// 静态方法不要访问 thisObject，会 NPE
```

##### param.args

- 类型：`Object[]`，**方法入参数组**，下标从 0 开始
- 基础类型自动装箱：`int → Integer`、`boolean → Boolean`
- 可读、直接修改：`param.args[0] = xxx`

```
// 读取第一个参数
String oldArg = (String) param.args[0];
// 修改参数
param.args[0] = "新参数";
```

> 注意：数组长度固定，**不能新增 / 删除参数**，只能替换已有元素。

##### param.method

- 类型：`Member`（Method / Constructor），当前被 hook 的方法
- 一般用于日志打印，很少手动 invoke（禁止直接 invoke，会递归 hook）


##### param.setResult

> before 和 after 效果不一样

- 在 **beforeHookedMethod** 调用：**截断原方法，原方法不再执行**，直接把 result 返回给调用方
- 在 **afterHookedMethod** 调用：原方法已经跑完，**覆盖最终返回值**

```
// before：拦截，不跑原方法
param.setResult(false);
// after：原方法跑完，修改返回结果
param.setResult("篡改后的返回值");
```

##### param.getResult

- 只能在 **afterHookedMethod** 使用
- 拿到**原方法执行完的返回值**
- 如果 before 里已经 setResult 截断，getResult 拿到的就是你 set 的值

```
String originRet = (String) param.getResult();
```

##### param.setThrowable

- 给本次调用设置异常
- before 中调用：直接抛出异常，原方法不执行
- after 中调用：覆盖原方法抛出的异常；传`null`代表吃掉异常

```
// 主动抛出异常
param.setThrowable(new Exception("hook拦截抛出异常"));
// after里吃掉原本的异常
param.setThrowable(null);
```

##### param.getThrowable

- after 中使用，获取原方法抛出的异常
- 返回 null：原方法正常执行，没有抛异常

```
if (param.getThrowable() != null) {
    XposedBridge.log("原方法异常：" + param.getThrowable().getMessage());
}
```

##### param.callOriginalMethod

等价底层：`XposedBridge.invokeOriginalMethod`

- 作用：**绕过 hook，直接调用原始方法**，不会触发 before/after 回调，不会死递归
- 一般只用在 before 里：改参数 → 手动调用原方法 → 拿到结果再处理

```
// 修改参数
param.args[0] = 999;
// 手动执行原方法
Object ret = param.callOriginalMethod();
// 再修改返回值
param.setResult(ret);
```

禁止：`param.method.invoke(param.thisObject, param.args)`，会递归触发 hook，死循环。




### XposedHelpers解析

#### 查找类/方法/构造器/字段

##### findClass
```java
public static Class<?> findClass(String className, ClassLoader classLoader)
```

- 作用：用指定 ClassLoader 加载目标类，**找不到直接抛异常**（`XposedHelpers.ClassNotFoundError`）
- 示例：

```java
Class<?> cls = XposedHelpers.findClass("com.xxx.Test", lpparam.classLoader);
```

> 必须传目标 App 的 ClassLoader（`lpparam.classLoader`），不要用系统 ClassLoader 去加载 App 类。



##### findMethod / findMethodExact

```java
// 模糊匹配（自动匹配参数类型，不推荐重载多的场景）
public static Method findMethod(Class<?> clazz, String methodName, Object... parameterTypes)
// 精确匹配参数类型，推荐
public static Method findMethodExact(Class<?> clazz, String methodName, Object... parameterTypes)
```

##### findConstructorExact / findConstructorExactIfExists

```java
Constructor<?> ctor = findConstructorExact(clazz, String.class, int.class);
```

##### findField / findFieldIfExists

```java
Field field = XposedHelpers.findField(clazz, "mSecret");
```

- 自动 `setAccessible(true)`，不用自己写反射放开权限





#### hook系列
#####  findAndHookMethod

```java
public static XC_MethodHook.Unhook findAndHookMethod(String className, ClassLoader classLoader,
        String methodName, Object... parameterTypesAndCallback)
```

- 内部流程：`findMethodExact` → `XposedBridge.hookMethod()`
- 参数规则：前面是参数类型，**最后一个参数必须是 XC_MethodHook / XC_MethodReplacement**
- 返回：`Unhook`，调用 `unhook()` 取消 Hook

```java
XposedHelpers.findAndHookMethod("com.xxx.Utils", lpparam.classLoader,
        "getInfo", String.class, new XC_MethodHook() {
            @Override
            protected void beforeHookedMethod(MethodHookParam param) {
            }
        });
```

##### findAndHookConstructor

Hook 构造方法 `<init>`

```java
XposedHelpers.findAndHookConstructor("com.xxx.User", lpparam.classLoader,
        String.class, int.class, new XC_MethodHook() {
            @Override
            protected void afterHookedMethod(MethodHookParam param) {
                XposedBridge.log("对象实例化：" + param.thisObject);
            }
        });
```

>  对比：`XposedBridge.hookMethod` 是底层原始 API；`findAndHookMethod` = 查找 + Hook 封装。





#### 调用方法/实例化对象
> 用来**主动调用目标方法**，自动反射、自动放开权限，调用依然会触发 Hook 回调

```java
// 实例方法
Object ret = XposedHelpers.callMethod(obj, "test", "arg1", 123);
// 静态方法
Object ret = XposedHelpers.callStaticMethod(clazz, "staticTest", "aaa");
```

重要区分：
- `callMethod()`：正常调用，**会触发 Hook**
- `param.callOriginalMethod()`：绕过 Hook，直接原始方法，不会递归


实例化对象：
```java
Object obj = XposedHelpers.newInstance(clazz, "name", 18);
```




#### 读写/附加字段
分：实例字段、静态字段；内置基础类型版本（int/boolean/String/Object）
```java
// 实例字段
String str = (String) XposedHelpers.getObjectField(obj, "mStr");
XposedHelpers.setObjectField(obj, "mStr", "newVal");

int num = XposedHelpers.getIntField(obj, "mNum");
XposedHelpers.setIntField(obj, "mNum", 999);

// 静态字段
boolean flag = XposedHelpers.getStaticBooleanField(clazz, "sFlag");
XposedHelpers.setStaticBooleanField(clazz, "sFlag", true);
```

 附加字段：
 不是类原生字段，**动态附加 K-V 到对象 / 类上**，自己存数据，不污染原类结构
```java
// 给实例附加数据
XposedHelpers.setAdditionalInstanceField(obj, "tag", "my_data");
Object tag = XposedHelpers.getAdditionalInstanceField(obj, "tag");

// 给类附加静态数据
XposedHelpers.setAdditionalStaticField(clazz, "key", 123);
```
典型场景：在 before 存数据，after 读取，跨回调传递变量。




### 资源hook
Xposed 资源 Hook（IXposedHookInitPackageResources）
**资源 Hook 专门拦截 App 资源加载（字符串、图片、颜色、布局），和 Java 方法 Hook（IXposedHookLoadPackage）是两套独立回调**

入口接口：`IXposedHookInitPackageResources` 
回调时机：**App 资源初始化阶段（早于 Activity、布局 Inflate），每个 App 进程加载资源时触发一次** 核心对象：`XResources`（继承 Android 原生`Resources`，增加替换能力） 
参数：`XC_InitPackageResources.InitPackageResourcesParam resparam`

```java
public interface IXposedHookInitPackageResources extends IXposedHook {
     void handleInitPackageResources(InitPackageResourcesParam resparam) throws Throwable;
}
```

#### resparam 成员

- `resparam.packageName`：目标包名，用来过滤
- `resparam.res`：`XResources`，资源替换核心对象

#### XResources 核心 API

#####  setReplacement
静态资源直接替换，最常用
两种重载：
```java
// 方式1：包名 + 资源类型 + 资源名 + 替换值
resparam.res.setReplacement(String pkg, String type, String name, Object replacement);
// 方式2：直接传资源ID
resparam.res.setReplacement(int resId, Object replacement);
```
type 可选：`string` / `drawable` / `mipmap` / `color` / `dimen` / `integer`

示例：
```java
// 替换字符串
resparam.res.setReplacement("com.target.app", "string", "app_name", "我被替换了");
// 替换颜色
resparam.res.setReplacement("com.target.app", "color", "colorAccent", 0xFFFF0000);
// 替换图片（DrawableLoader动态加载）
resparam.res.setReplacement("com.target.app", "mipmap", "ic_logo", new XResources.DrawableLoader() {
    @Override
    public Drawable newDrawable(XResources res, int id) {
        return new ColorDrawable(Color.GREEN);
    }
});
```

##### hookLayout
布局 Hook，XC_LayoutInflated
> 不是替换整个 xml，是**布局被 Inflate 解析完成后，给你 View 树，用来修改控件**

```java
resparam.res.hookLayout(
    "com.target.app",
    "layout",
    "activity_main",
    new XC_LayoutInflated() {
        @Override
        public void handleLayoutInflated(LayoutInflatedParam liparam) throws Throwable {
            // liparam.view = 根View
            ViewGroup root = (ViewGroup) liparam.view;
            // 查找控件修改
            TextView tv = root.findViewById(liparam.res.getIdentifier("tv_text", "id", "com.target.app"));
            if(tv != null) tv.setText("布局修改");
        }
    }
);
```

`LayoutInflatedParam`：

- `liparam.view`：布局根 View
- `liparam.resNames`：资源信息
- `liparam.variant`：布局变体（横竖屏、夜间模式等）

> 重点：hookLayout 是**布局解析完之后回调**，不是修改 xml 源码；适合改控件属性、隐藏按钮、改文字。

##### XModuleResources
把模块内资源转发给目标 App
如果想用**模块自己的图片 / 布局**替换目标 App 资源：

1. 同时实现 `IXposedHookZygoteInit`，拿到 `modulePath`
2. `XModuleResources.createInstance` 包装模块资源

```java
public class Main implements IXposedHookZygoteInit, IXposedHookInitPackageResources {
    private String modulePath;
    @Override
    public void initZygote(StartupParam startupParam) {
        modulePath = startupParam.modulePath;
    }
    @Override
    public void handleInitPackageResources(InitPackageResourcesParam resparam) {
        if (!resparam.packageName.equals("com.target.app")) return;
        XModuleResources modRes = XModuleResources.createInstance(modulePath, resparam.res);
        // 用模块R.drawable.my_icon替换目标app的图标
        resparam.res.setReplacement("com.target.app", "mipmap", "ic_launcher", modRes.fwd(R.drawable.my_icon));
    }
}
```

##### setSystemWideReplacement
全局系统资源替换
> 作用于整个系统，不是单个 App，一般用来改 SystemUI、framework 资源，**不要在 handleInitPackageResources 里用**，在`initZygote`里使用

```
XResources.setSystemWideReplacement("android", "drawable", "ic_menu", ...);
```

#### 示例

```java
import de.robv.android.xposed.IXposedHookInitPackageResources;
import de.robv.android.xposed.XC_InitPackageResources.InitPackageResourcesParam;
import de.robv.android.xposed.XC_LayoutInflated;
import de.robv.android.xposed.XResources;
import android.graphics.Color;
import android.graphics.drawable.ColorDrawable;

public class ResourceHook implements IXposedHookInitPackageResources {
    @Override
    public void handleInitPackageResources(InitPackageResourcesParam resparam) throws Throwable {
        // 过滤目标包
        if (!resparam.packageName.equals("com.target.app")) return;

        // 1.替换字符串
        resparam.res.setReplacement("com.target.app", "string", "tip_text", "资源Hook成功");

        // 2.替换图片
        resparam.res.setReplacement("com.target.app", "drawable", "bg", new XResources.DrawableLoader() {
            @Override
            public Drawable newDrawable(XResources res, int id) {
                return new ColorDrawable(Color.BLUE);
            }
        });

        // 3.hook布局，修改控件
        resparam.res.hookLayout("com.target.app", "layout", "activity_main", new XC_LayoutInflated() {
            @Override
            public void handleLayoutInflated(LayoutInflatedParam liparam) {
                View v = liparam.view.findViewById(
                    liparam.res.getIdentifier("btn_ok", "id", "com.target.app")
                );
                if(v != null) v.setVisibility(View.GONE);
            }
        });
    }
}
```

#### 资源 Hook 和 方法 Hook区别


|项目|IXposedHookInitPackageResources（资源 Hook）|IXposedHookLoadPackage（Java 方法 Hook）|
|---|---|---|
|时机|资源初始化，很早|类加载|
|能干什么|替换 string/drawable/color；布局 inflate 后修改 View 树|Hook 方法、改参数、拦截逻辑|
|限制|不能直接调用 Java 业务方法；**不能在里面做 XposedHelpers.findAndHookMethod**|可以 Hook 资源相关方法（如 setContentView）|
|典型场景|改 APP 名字、图标、颜色、隐藏原生控件|点击事件、业务逻辑拦截|

> 搭配方案：**资源 Hook 改 UI 静态资源 + 方法 Hook 控制动态逻辑**






### 常用杂项

#### AndroidAppHelper 

包：`de.robv.android.xposed.AndroidAppHelper`

> 定位：**Zygote 阶段、过早的回调里拿不到 Context / Application 时的工具** 适用时机：`IXposedHookZygoteInit`、非常早的 Hook，此时还没走到 `handleLoadPackage`，类刚孵化、App 还没创建自己的 Application。

##### currentApplication()

```
public static Application currentApplication()
```

- 返回：**当前进程的 Application 对象**
- 注意：
    - 进程还没 `attach`、Application 还没创建完成时，返回 `null`
    - Zygote 孵化早期谨慎使用，会 null；在 `handleLoadPackage` 里基本稳
    - 拿到 Application 就能拿到 `Context`：`Context ctx = app.getApplicationContext();`
- 典型场景：很早的方法 Hook 里拿 Context，不用等别的回调。

##### currentApplicationInfo()

```
public static ApplicationInfo currentApplicationInfo()
```

- 返回：当前进程的 `ApplicationInfo`（包信息、flags、源目录、权限等）
- 优势：**比拿 Application 更稳**，很多时候 Application 还没构造，但 ApplicationInfo 已经就绪。

##### currentPackageName()

```
public static String currentPackageName()
```

- 返回当前进程包名字符串
- 等价 `currentApplicationInfo().packageName`，封装好，少写代码
- 坑：Zygote 刚 fork 瞬间，有可能还没设置包名，返回 null

##### currentProcessName()

```
public static String currentProcessName()
```

- 返回当前进程名（区分多进程, 比如 `com.xxx:push`、`com.xxx:web`）
- 重要:`lpparam.processName` 是包加载回调给你的；**如果在一个独立的 XC_MethodHook 回调内部，没有 lpparam 参数，就用这个 API 判断进程**

```
// 示例：在beforeHookedMethod里判断多进程
String procName = AndroidAppHelper.currentProcessName();
if (!procName.equals("com.target.app")) return;
```



---

#### XCallback.Param

`MethodHookParam`、`LayoutInflatedParam` 都继承自 `XCallback.Param`，所以这两个方法**所有回调参数都能用**。

```
// 存入
void setObjectExtra(String key, Object obj);
// 取出
Object getObjectExtra(String key);
```

作用：**同一次方法调用上下文，多个回调之间传递自定义数据**


##### 典型使用场景

同一个方法挂载多个独立 `XC_MethodHook` 回调，或者你想在 before 存值、after 读取：

```java
new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) {
        String rawInput = (String) param.args[0];
        // 把数据挂到本次调用上下文
        param.setObjectExtra("raw_input", rawInput);
    }
};

new XC_MethodHook() {
    @Override
    protected void afterHookedMethod(MethodHookParam param) {
        // 取出before存的数据
        String saved = (String) param.getObjectExtra("raw_input");
        XposedBridge.log("before保存的值：" + saved);
    }
};
```


1. **生命周期 = 单次方法调用**，方法调用结束，这个附加数据自动丢弃，不会污染下一次调用
2. 线程安全：每次调用是独立 param，互不干扰
3. 只能传 Object，基础类型要装箱；key 是字符串，自己命名避免冲突
4. 不要存超大对象，容易内存抖动

> 替代方案对比： 不要用静态全局变量存！多线程并发调用会串数据；`setObjectExtra` 是本次调用私有存储，是正确方案。

---

##### XCallback.priority

`XCallback` 是 `XC_MethodHook`、`XC_LayoutInflated`、`XC_FieldHook` 的父类。

```
public int priority;
```

- 含义：**同一个目标（同一个方法 / 同一个布局）注册多个回调时，控制执行顺序**
- 默认值：`PRIORITY_DEFAULT = 50`
- 规则：
    - priority **数值越大，before 越先执行**
    - after 是逆序执行：priority 越大，after 越晚执行
- 常量：
    
    ```
    XCallback.PRIORITY_LOWEST  = -100
    XCallback.PRIORITY_DEFAULT= 50
    XCallback.PRIORITY_HIGHEST= 100
    ```
    

示例：

```java
XC_MethodHook hookHigh = new XC_MethodHook() {
    @Override protected void beforeHookedMethod(MethodHookParam param) {}
};
hookHigh.priority = XCallback.PRIORITY_HIGHEST; // 最先跑before

XC_MethodHook hookLow = new XC_MethodHook() {
    @Override protected void beforeHookedMethod(MethodHookParam param) {}
};
hookLow.priority = XCallback.PRIORITY_LOWEST; // 最后跑before
```

执行顺序（before）：高优先级 → 默认 → 低优先级 after 顺序反过来：低优先级 after → 默认 → 高优先级 after

> 业务用处：
> 
> - 高优先级：先拦截、先修改参数、先 setResult 截断（截断后后面所有 before 依然会执行！）
> - 低优先级：后置读取、日志统计，不抢先修改 模块之间 Hook 冲突时，优先级是调控手段之一。





## 常用hook方法


### hook/替换普通方法
hook普通方法可以通过jadx打开目标apk，然后右键方法选择复制为Xposed片段能一键生成hook代码。
一般使用`XposedHelpers.findAndHookMethod`进行hook。
hook方法使用 `XC_MethodHook`回调
```java
public class MainHook implements IXposedHookLoadPackage {  
  
    @Override  
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable {  
        if (!lpparam.packageName.equals("com.example.androiddemo")){  
            return;  
        }  
        XposedHelpers.findAndHookMethod("com.github.lastingyang.androiddemo.Activity.LoginActivity", lpparam.classLoader, "a", "java.lang.String", "java.lang.String", new XC_MethodHook() {  
            @Override  
            protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
                super.afterHookedMethod(param);  
                param.setResult("chuby");  
            }  
        });  
  
  
    }  
}
```
替换方法使用`XC_MethodReplacement`
```java
public class MainHook implements IXposedHookLoadPackage {  
  
    @Override  
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable {  
        if (!lpparam.packageName.equals("com.example.androiddemo")){  
            return;  
        }  
        XposedHelpers.findAndHookMethod("com.github.lastingyang.androiddemo.Activity.LoginActivity", lpparam.classLoader, "a", "java.lang.String", "java.lang.String", new XC_MethodReplacement() {  
            @Override  
            protected Object replaceHookedMethod(MethodHookParam param) throws Throwable {  
                return "chuby";  
            }  
        });  
  
  
    }  
}
```




### hook构造函数
跟hook普通方法类似，只需把`XposedHelpers.findAndHookMethod`改为`XposedHelpers.findAndHookConstructor`即可

无参构造函数
```java
XposedHelpers.findAndHookConstructor("com.zj.wuaipojie.Demo", classLoader, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);
    }
    @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        super.afterHookedMethod(param);
    }
});
```
有参构造函数
```java
XposedHelpers.findAndHookConstructor("com.zj.wuaipojie.Demo", classLoader, String.class, new XC_MethodHook() {
    @Override
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {
        super.beforeHookedMethod(param);
    }
    @Override
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {
        super.afterHookedMethod(param);
    }
});

```




### hook变量
静态变量
```java
final Class clazz = XposedHelpers.findClass("类名", classLoader);  
XposedHelpers.setStaticIntField(clazz, "变量名", 999);

```
实例变量
```java
final Class clazz = XposedHelpers.findClass("类名", classLoader);  
XposedBridge.hookAllConstructors(clazz, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        //param.thisObject获取当前所属的对象
        Object ob = param.thisObject;  
        XposedHelpers.setIntField(ob,"变量名",9999);  
    }  
});

```



### 主动调用
静态方法:
```java
Class clazz = XposedHelpers.findClass("类名",lpparam.classLoader);
XposedHelpers.callStaticMethod(clazz,"方法名",参数(非必须));
```
实例方法:
```java
Class clazz = XposedHelpers.findClass("类名",lpparam.classLoader);
XposedHelpers.callMethod(clazz.newInstance(),"方法名",参数(非必须));

```


### hook加固apk
```java
  
public class MainHook implements IXposedHookLoadPackage {  
  
    @Override  
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable {  
        if (!lpparam.packageName.equals("com.example.try0")){  
            return;  
        }  
        XposedHelpers.findAndHookMethod(Application.class, "attach", Context.class, new XC_MethodHook() {  
            @Override  
            protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
                super.afterHookedMethod(param);  
                Context context = (Context) param.args[0];  
                ClassLoader classLoader = context.getClassLoader();  
                XposedBridge.log(classLoader.toString());  
  
                // hook被加固的方法  
                try{  
                    Class<?> targetClass = XposedHelpers.findClass("com.example.try0.MainActivity", classLoader);  
                    XposedHelpers.findAndHookMethod(targetClass, "stringFromJNI", new XC_MethodHook() {  
                        @Override  
                        protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
                            super.afterHookedMethod(param);  
                            Toast.makeText(context, "hook StringFromJNI success", Toast.LENGTH_SHORT).show();  
                        }  
                    });  
                } catch (Exception e) {  
                    XposedBridge.log("cant find method: " + e);  
                }  
            }  
        });  
  
    }  
}
```





### hook multiDex方法
某些 App 对应的APK中可能是多dex的形式，以下是如何hook某一dex中的函数的代码：
```java
XposedHelpers.findAndHookMethod(Application.class, "attach", Context.class, new XC_MethodHook() {  
	@Override  
	protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
	  
	ClassLoader cl = ((Context)param.args[0]).getClassLoader();  
	Class<?> hookclass = null;  
	  
	try {  
		hookclass = cl.loadClass("类名");  
	}catch (Exception e){  
		XposedBridge.log("未找到类" + e.toString());  
		return;  
	}  
	  
	XposedHelpers.findAndHookMethod(hookclass, "方法名", new XC_MethodHook() {  
		@Override  
		protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
		//do something  
	}  
	@Override  
	protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
		//do something  
	}  
	});  
}  
});
```




### 遍历类下的所有方法
首先需要 Hook loadClass() 方法获取反射得到的类，然后通过类的 getDeclaredMethods() 方法获取到类中的所有函数，接着就可以对目标函数进行 Hook。
```java
XposedHelpers.findAndHookMethod(ClassLoader.class, "loadClass", String.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);
        //获取反射得到的类
        Class clazz = (Class) param.getResult();  
        String clazzName = clazz.getName();  
        //如果类名是目标类 
        if(clazzName.contains("类名")){  
            Method[] mds = clazz.getDeclaredMethods();  
            for(int i =0;i<mds.length;i++){  
                //获取方法的修饰符(pulic, static, final等) 
                int mod = mds[i].getModifiers(); 
                //去除抽象、native、接口方法  
                if(!Modifier.isAbstract(mod)  && !Modifier.isNative(mod)  &&!Modifier.isAbstract(mod)){  
                    XposedBridge.hookMethod(mds[i], new XC_MethodHook() {  
                        @Override  
                        protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
                            super.beforeHookedMethod(param);
                            //do something
                        }  
                    });  
                }  
  
           }  
        }  
  
    }  
});
```



### 其他用法
字符串赋值定位:
```java
XposedHelpers.findAndHookMethod("android.widget.TextView", lpparam.classLoader, "setText", CharSequence.class, new XC_MethodHook() {  
    @Override  
    protected void beforeHookedMethod(MethodHookParam param) throws Throwable {  
        super.beforeHookedMethod(param);  
        Log.d("zj2595",param.args[0].toString());  
		if(param.args[0].equals("已过期")){  
		    printStackTrace();  
		}
    }  
});
private static void printStackTrace() {  
    Throwable ex = new Throwable();  
    StackTraceElement[] stackElements = ex.getStackTrace();  
    for (int i = 0; i < stackElements.length; i++) {  
        StackTraceElement element = stackElements[i];  
        Log.d("zj2595","at " + element.getClassName() + "." + element.getMethodName() + "(" + element.getFileName() + ":" + element.getLineNumber() + ")");  
    }  
}
```

点击事件监听:
```java
Class clazz = XposedHelpers.findClass("android.view.View", lpparam.classLoader);
XposedBridge.hookAllMethods(clazz, "performClick", new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        Object listenerInfoObject = XposedHelpers.getObjectField(param.thisObject, "mListenerInfo");  
        Object mOnClickListenerObject = XposedHelpers.getObjectField(listenerInfoObject, "mOnClickListener");  
        String callbackType = mOnClickListenerObject.getClass().getName();  
        Log.d("zj2595",callbackType);  
    }  
});

```

改写布局:
```java
XposedHelpers.findAndHookMethod("com.zj.wuaipojie.ui.ChallengeSixth", lpparam.classLoader,  
        "onCreate", Bundle.class, new XC_MethodHook() {  
    @Override  
    protected void afterHookedMethod(MethodHookParam param) throws Throwable {  
        super.afterHookedMethod(param);  
        View img = (View)XposedHelpers.callMethod(param.thisObject,  
                "findViewById", 0x7f0800de);  
        img.setVisibility(View.GONE);  
  
    }  
});

```






## 快速hook工具
[SimpleHook](https://github.com/littleWhiteDuck/SimpleHook)
[HookNext](https://github.com/littleWhiteDuck/HookNextHome/)







# 参考
参考和学习文章：

[Xposed模块开发入门保姆级教程 - 狐言狐语和仙贝的魔法学习记录](https://blog.ketal.icu/cn/Xposed%E6%A8%A1%E5%9D%97%E5%BC%80%E5%8F%91%E5%85%A5%E9%97%A8%E4%BF%9D%E5%A7%86%E7%BA%A7%E6%95%99%E7%A8%8B/)
正己安卓逆向[吾爱破解安卓逆向0基础入门教程-导航帖（2025-10） - 吾爱破解 - 52pojie.cn](https://www.52pojie.cn/forum.php?mod=viewthread&tid=408645&extra=page%3D1%26filter%3Dtypeid%26typeid%3D236)
https://gal2xy.github.io/2024/07/29/Xposed/Xposed%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91/