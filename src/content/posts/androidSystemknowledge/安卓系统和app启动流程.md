---
title: 安卓系统和app启动流程
published: 2026-11-20
description: 安卓系统和app启动流程
image: ./cover.jpg
tags: [安卓系统知识]
category: 安卓系统知识
draft: false
---



# 安卓系统初期启动流程
![](assets/Pasted%20image%2020261210104438.png)

![](assets/Pasted%20image%2020261210090707.png)
图片来自：[[总结]app启动流程和so加载流程-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-286564-1.htm)


## 启动顺序

| 步骤  | 阶段                   | 作用                                                   |
| --- | -------------------- | ---------------------------------------------------- |
| 1   | **Boot Loader**      | 开机后最先运行的小程序，负责检查硬件、加载内核                              |
| 2   | **idle 进程**          | 内核启动后的 0 号进程，CPU 空闲时就运行它                             |
| 3   | **init 进程**          | 1 号进程，用户空间的第一个进程，所有进程的祖先                             |
| 4   | **init.rc**          | init 读取的配置文件，里面写明了要启动哪些服务                            |
| 5   | **app_process**      | 启动 Java 运行环境的入口程序                                    |
| 6   | **Zygote 进程**        | 由 app_process 演变而来，是所有 App 进程的“母体”，会预加载系统资源          |
| 7   | **system_server 进程** | 由 Zygote 通过 fork 复制出来，系统核心服务（如 AMS、WMS、PMS）都在这个进程里运行 |


## BootLoader
BootLoader（引导加载程序），是**芯片上电之后跑起来的第一段软件**

### 核心职责

1. **硬件最小初始化** 初始化时钟、DDR 内存、串口、存储（eMMC/UFS）等，让内存可用，才能跑后面大程序。
2. **选择并加载内核** 从分区（boot 分区 /vendor_boot 分区）读取 kernel + ramdisk，放到内存指定位置，然后跳转到内核入口。
3. **开机模式判断** 检测按键组合：进入 Fastboot、Recovery、正常 Android 启动。
    - Fastboot：BootLoader 自带协议，电脑可以刷分区、解锁 bootloader。
    - Recovery：引导进入恢复分区，做清除数据、升级。
4. **校验镜像（AVB / 签名校验）** Android Verified Boot：校验 boot、vbmeta 等镜像签名。没通过就拒绝启动，防止篡改；解锁后这个校验会放宽。
5. **传递启动参数给内核** 命令行 cmdline：内核参数、设备树 dtb，内核拿到后决定驱动、分区、selinux 等配置。




## idle进程
Linux 内核 idle 线程
- **PID：0**，属于内核线程，不是用户态程序，不是 `init`，不是 App。
- 每个 CPU 核心都有一条独立的 idle 线程。
- **唯一目标**：运行队列没有就绪任务时，调度器切到 idle。

### idle任务
循环 `cpu_idle_loop`：

1. 检查有没有任务就绪；有任务就退出 idle，切走。
2. 没有任务，走 `cpuidle` 框架，选合适的休眠等级（C 态）。
3. 执行休眠指令（ARM：`WFI` / `WFE`；x86：`HLT`），CPU 暂停执行、降功耗。
4. 中断、定时器、新任务到来，CPU 被唤醒，回到调度器挑选任务。




## init进程
`init` 是 Linux 用户空间第一个进程，**PID = 1**，Android 里程序路径一般是 `/system/bin/init`。
内核启动完成、挂载基础文件系统之后，内核会主动执行它；在 idle（PID 0 内核线程）之后、所有普通用户进程之前。

### 核心职责

1. **解析init.rc 启动脚本** 按顺序挂载分区、设置文件权限、配置 SELinux、加载系统属性。
2. **启动并托管系统守护进程** 启动 `ueventd`、`logd`、`servicemanager`、`app_process(zygote)`、`vold`、`netd` 等。 它会 `wait` 子进程，回收僵尸进程；脚本里可以配置 `restart`，进程崩溃自动拉起。
3. **处理设备热事件、属性、控制消息** 接收属性设置、服务控制指令（`setprop`、`start/stop` 服务）。
4. **管理关机、重启流程** 系统关机最终由 init 协调各个服务退出，再通知内核。





## app_process
`app_process` 是 **/system/bin/app_process**，是一个 native 可执行程序（不是 App 进程本身），作用是启动 ART 运行时、加载 Java 类，是 Zygote、普通 App 进程、system_server 共同的起点程序。


源码：`frameworks/base/cmds/app_process/app_main.cpp`

- 入口：`main()`，创建 `AppRuntime`（继承 `AndroidRuntime`）；
- 内部流程：初始化 ART 虚拟机、加载指定 Java 主类；
- 两种主要模式由参数区分：
    - `--zygote`：启动 `ZygoteInit` → Zygote 孵化进程；带上 `--start-system-server` 时 Zygote 后续会 fork 出 `system_server`；
    - 非 zygote 模式：启动 `RuntimeInit`，再进到你指定的 Java `main`，可以手动跑一段 Java 程序（常用在 adb shell 里）。





## Zygote进程
Zygote 是 Android 的**应用孵化进程**，由 `init` 启动，源头是 `app_process`。

### 基础信息

- 启动：`init` 解析 rc，执行 `/system/bin/app_process --zygote`，跑 `ZygoteInit`；之后进程名被修改为 `zygote`（还有 `zygote64`、`app_zygote` 等变体）
- 本质：普通用户态进程，不是内核线程
- 位置：在 `init` 之后、`system_server` 和所有 App 进程之前


### 两大核心工作

1. **预加载（preload）** 在 fork 之前提前加载：常用 Java 类、资源、ART 运行时、系统库。 fork 时子进程可以 COW（写时复制）共享这部分内存，加快 App 启动、减少内存占用。
2. **监听 Socket，接收孵化请求，fork 子进程**
    - 监听 LocalSocket（UDS），接收 AMS 的 fork 命令；
    - `fork()` 创建子进程：
        - 子进程：脱离 Zygote 的监听循环，继续执行目标入口：
            - 一条分支：`SystemServer.main()` → `system_server`
            - 另一条分支：`ActivityThread.main()` → App 进程，随后 `attachApplication` Binder 上报 AMS
        - 父 Zygote：继续循环，等待下一次 fork 请求
    - 新版还有 USAP：预先 fork 一批空闲进程池，进一步降低冷启动耗时。




## system_server
`system_server` 是 Android 里承载绝大部分 Java 框架系统服务的进程，是 Zygote fork 出来的。

### 启动来源

- Zygote 启动时带参数 `app_process --zygote --start-system-server`；
- Zygote 在合适时机主动 `fork`，子进程走 `SystemServer.main()`；
- 它不是独立 `exec` 新程序，继承 Zygote 预加载好的类、库，COW 共享内存。


### 核心流程 `SystemServer.java`

1. 准备运行环境、设置线程优先级、调度策略；
2. 启动一系列 native 服务（比如 `servicemanager` 很早就起来，不在这里）；
3. 启动**核心 Java 系统服务**：
    - `ActivityManagerService`（AMS）
    - `ActivityTaskManagerService`（ATMS）
    - `PackageManagerService`（PMS）
    - `WindowManagerService`（WMS）
    - `PowerManagerService`、`NotificationManagerService`、`InputManagerService`、`AppOpsService` 等；
4. 服务注册到 `ServiceManager`（Binder），App 后续可以通过 `getSystemService` 获取代理；
5. 最后通知 AMS：系统准备就绪，启动 Launcher（桌面）。


### 一些重要的Service

#### ServiceManager
它不是业务服务，是 **Binder 的注册与查询中心**，独立进程，不属于system_server，早期由init拉起。

- 启动很早，init 拉起；
- 对外暴露唯一 Binder 接口：`addService`、`getService`；
- 所有系统服务（AMS、ATMS、PMS、WMS 等）启动完成后，调用 `addService` 把自己注册进去；
- App / 其他进程想拿到某个服务的 Binder 代理，就调用 `getService`；
- 没有组件调度、进程管理能力，只做 “名字 → Binder 引用” 映射表。


#### ActivityManagerService

跑在 `system_server`，Java 服务，IActivityManager。

- 核心：**进程管理 + 三大组件（Service、Broadcast、ContentProvider）+ 稳定性策略**；
- 负责：判断是否需要创建 App 进程、通知 Zygote fork；接收 App 的 `attachApplication`、保存 `ApplicationThread`；管理 Service 启停、广播分发、Provider 访问；计算进程 adj（OOM 优先级）、杀进程、ANR 监控、后台限制；
- 配合 ATMS：ATMS 管 Activity 任务栈，需要进程时调用 AMS；AMS 拿到 App 的 Binder 回调，配合完成 Activity 生命周期调度；
- 对外：App 通过 `ActivityManager` 代理 Binder 通信。


#### ActivityTaskManagerService

Android 10 拆分出来，同样在 `system_server`，IActivityTaskManager，和窗口体系更近。

- 核心：**Activity、Task、任务栈、显示容器、多窗口、启动流程主体**；
- 负责：解析 `startActivity` 的 Intent，判断任务栈归属、分屏、自由窗口、启动模式；管理 `ActivityStack`、Task、Display；决定这个 Activity 该放到哪个任务；
- 边界：它本身不创建进程；没有对应进程时，请求 AMS 去创建；
- 点击图标启动 App，现在请求优先走到 ATMS。


#### PackageManagerService

system_server，IPackageManager。

- 核心：**APK / 应用包元数据总管**；
- 开机时扫描解析所有 APK 的 `AndroidManifest.xml`，缓存包名、组件、权限、签名、版本；
- 能力：安装、卸载、更新应用；查询应用信息、组件信息；权限声明校验；签名校验；
- 很多流程依赖它：ATMS 启动 Activity 前要校验这个 Activity 是否存在、是否导出；权限校验也要查 PMS。


#### WindowManagerService

system_server，IWindowManager，窗口管理。

- 核心：**窗口的组织、Z 序、焦点、窗口策略、动画、输入路由**；
- 管理所有窗口：Activity 的 DecorView、弹窗、状态栏、输入法窗口；决定窗口大小、层级、能不能显示；权限拦截（比如危险悬浮窗）；
- 和 ATMS 深度协同：ATMS 管理 Task / Activity 逻辑，WMS 管理这些 Activity 对应的窗口；最后把图层信息交给 SurfaceFlinger 合成；
- 输入事件由 InputManagerService 给到 WMS，WMS 决定发给哪个窗口。


#### else
![](assets/Pasted%20image%2020261210171818.png)
图片来自[[原创]Android漏洞之战（11）——整体加壳原理和脱壳技巧详解-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-273293-1.htm#msg_header_h3_0)




## Launcher
Launcher 就是**安卓的桌面应用**，属于普通系统预置 App。

### 基础信息

- AOSP 原生包名一般是 `com.android.launcher3`，厂商会改成自己定制桌面；
- 进程来源：Zygote fork 出来，流程和普通 App 一致：`ActivityThread.main()` → `attachApplication` 向 AMS 注册；
- 启动时机：`system_server` 里各项核心服务就绪之后，AMS 主动启动 Launcher，作为开机最后一步。


### 核心职责

1. **桌面 UI 展示** 加载应用图标、文件夹、小组件、壁纸、快捷方式，管理桌面布局。
2. **App 启动发起入口** 点击图标 → Launcher 构造 `Intent(MAIN + LAUNCHER)` → Binder 调用 ATMS 的 `startActivity`。 Launcher 只负责发请求；**创建进程、调度 Activity 是 ATMS + AMS + Zygote 的工作**。
3. **监听应用变更** 接收安装、卸载、更新应用广播，向 PMS 查询应用列表，刷新图标。
4. **管理快捷方式、拖拽、长按菜单、任务跳转**。






# app启动流程
## app启动方式

### 冷启动
当启动应用时，后台没有该应用的进程，这时系统会重新创建一个新的进程分配给该应用，然后再根据启动的参数，启动对应的进程组件，这个启动方式就是冷启动。



### 热启动
当启动应用时，后台已有该应用的进程（例：按back键、home键，应用虽然会退出，但是该应用的进程是依然会保留在后台，可进入任务列表查看），所以在已有进程的情况下，这种启动会从已有的进程中来启动对应的进程组件，这个方式叫热启动。



## 启动架构图
总体启动流程图
![](assets/Pasted%20image%2020261210085033.png)

system_server，zygote，app进程通信过程:
```
Launcher.startActivity → Binder → ATMS/AMS
        ↓
ATMS 判断：进程不存在 → AMS 通过 Socket 通知 Zygote fork App 进程
        ↓
App 进程启动 → ActivityThread.main() → 创建 Looper、ActivityThread、ApplicationThread
        ↓
App → AMS：attachApplication(mAppThread)   // App 主动上报
        ↓
AMS 内部 attachApplicationLocked
        ├─→ 【请求 1】 IApplicationThread.bindApplication(...)
        │      App 侧：Binder 线程 → H.BIND_APPLICATION → handleBindApplication
        │           → LoadedApk、makeApplication、attachBaseContext、Provider、Application.onCreate
        │
        └─→ ATMS 走到 realStartActivityLocked
               → 【请求 2】 IApplicationThread.scheduleTransaction(ClientTransaction)
                      内含 LaunchActivityItem + ResumeActivityItem
                      App 侧：Binder 线程 → H.EXECUTE_TRANSACTION → TransactionExecutor
                             → handleLaunchActivity → performLaunchActivity → Activity.onCreate
                             → 自动补齐 onStart
                             → handleResumeActivity → onResume → wm.addView → makeVisible 界面展示

```
![](assets/Pasted%20image%2020261211205410.png)


(1)点击桌面APP图标时，Launcher的startActivity()方法，通过Binder通信，调用system_server进程中AMS服务的startActivity方法，发起启动请求
(2)system_server进程接收到请求后，向Zygote进程发送创建进程的请求
(3)Zygote进程fork出App进程，并执行ActivityThread的main方法，创建ActivityThread线程，初始化MainLooper，主线程Handler，同时初始化ApplicationThread用于和AMS通信交互
(4)App进程，通过Binder向sytem_server进程发起attachApplication请求，这里实际上就是APP进程通过Binder调用sytem_server进程中AMS的attachApplication方法,AMS的attachApplication方法的作用是将ApplicationThread对象与AMS绑定
(5)system_server进程在收到attachApplication的请求，进行一些准备工作后，再通过binder IPC向App进程发送handleBindApplication请求（初始化Application并调用onCreate方法）和scheduleLaunchActivity请求（创建启动Activity）
(6)App进程的binder线程（ApplicationThread）在收到请求后，通过handler向主线程发送BIND_APPLICATION和LAUNCH_ACTIVITY消息，这里注意的是AMS和主线程并不直接通信，而是AMS和主线程的内部类ApplicationThread通过Binder通信，ApplicationThread再和主线程通过Handler消息交互。
(7)主线程在收到Message后，创建Application并调用onCreate方法，再通过反射机制创建目标Activity，并回调Activity.onCreate()等方法
(8)到此，App便正式启动，开始进入Activity生命周期，执行完onCreate/onStart/onResume方法，UI渲染后显示APP主界面


## 核心组件解释



### ActivityThread
`ActivityThread` 是 App 进程的**主线程环境载体**，`main()` 是 App 框架入口；它不是 `Thread` 子类，是一个管理主线程 Looper、组件、消息调度的大管家。

#### 启动流程

Zygote fork 出新 App 进程 → 执行 `ActivityThread.main()`

```
public static void main(String[] args) {
    Looper.prepareMainLooper();
    ActivityThread thread = new ActivityThread();
    thread.attach(false); // 关键：里面调用 attachApplication(mAppThread)
    Looper.loop();
}
```

1. 初始化主线程 `Looper`；
2. 创建 `ActivityThread` 实例，同时新建内部成员 `mAppThread = new ApplicationThread()`；
3. `attach`：拿到 AMS 的 Binder 代理，把 `ApplicationThread` 传给 AMS 注册报到；
4. 进入 `Looper.loop()`，主线程消息循环，持续接收任务。

#### 内部核心成员

- **`H mH`**：主线程 Handler。`ApplicationThread` 在 Binder 线程收到 AMS 远程调用后，不直接执行业务，发消息给 `mH`，切到主线程执行生命周期（新版走 `ClientTransaction` 机制，本质思路一致）。
- **`mAppThread`（ApplicationThread）**：内部 Binder Stub，AMS 回调 App 的通道。
- **`mActivities`、`mServices`、`mLocalProviders`**：保存当前进程里已经运行的四大组件记录。
- **`mInitialApplication`**：当前进程的 `Application` 对象。
- **`Instrumentation`**：组件创建的回调拦截点。

#### 主要职责

1. **App 进程框架初始化**：加载 `LoadedApk`、类加载器、资源、Application，执行 `Application.onCreate`。
2. **调度四大组件生命周期**：`handleLaunchActivity`、`handlePauseActivity`、`handleServiceArgs`、广播分发等，是 `onCreate` / `onResume` 真正执行的地方。
3. **主线程消息调度**：所有组件生命周期、配置变更、内存回调都排队在主线程消息队列。
4. **和系统双向对接**
    - 向外：通过 AMS 代理（旧 ActivityManagerProxy）发起请求；
    - 向内：通过 `ApplicationThread` 接收 AMS 指令，再交给主线程处理。





### ApplicationThread
`ApplicationThread` 是 `ActivityThread` 的**内部私有类**，是 `IApplicationThread.Stub`（Binder 服务端），跑在 App 进程里；**它本身不是线程**，是 Binder 接收载体，Binder 事务由 Binder 线程池接收，再转发给主线程执行生命周期逻辑。

#### 基础定位

- 代码位置：`ActivityThread.java`
    
    ```
    private class ApplicationThread extends IApplicationThread.Stub
    ```
    
- 创建时机：`ActivityThread.main()` → 实例化 `mAppThread = new ApplicationThread()`
- 上报时机：`ActivityThread.attach()`，通过 `attachApplication(mAppThread)` 把这个 Binder 对象传给 AMS；AMS 拿到之后，在 system_server 侧得到 `IApplicationThread` 代理（旧叫 `ApplicationThreadProxy`），以后用来回调 App。

#### 核心作用

AMS、ATMS 需要通知 App 执行组件生命周期时，调用这个代理：

- `scheduleLaunchActivity`：启动 Activity
- `schedulePauseActivity`、`scheduleStopActivity`：暂停、停止 Activity
- `scheduleBindApplication`：绑定 Application（`Application.onCreate`）
- `scheduleService`、`scheduleReceiver`：调度 Service、广播等
- 新版很多封装成 `scheduleTransaction`，走 ClientTransaction 统一事务分发

流程细节：

1. Binder 驱动把事务派发到 App 的 Binder 线程；
2. `ApplicationThread` 的 `onTransact` 收到调用；
3. 不直接在 Binder 线程执行业务，而是发消息给 `ActivityThread` 的主线程 Handler；
4. 主线程（UI 线程）再执行 `onCreate` / `onPause` 等生命周期。






# 通过源码理解app启动流程


## 1.Launcher发起启动请求


### Launcher点击事件处理
当用户点击应用图标时，Launcher作为系统桌面应用，通过`startActivity()`启动目标应用：
**源码位置**： `packages/apps/Launcher3/src/com/android/launcher3/Launcher.java`
```java
// Launcher.java
public void onClick(View v) {
    Object tag = v.getTag();
    if (tag instanceof ShortcutInfo) {
        // 点击的是应用图标
        ShortcutInfo shortcut = (ShortcutInfo) tag;
        Intent intent = shortcut.getIntent();
        startActivitySafely(v, intent, shortcut);
    }
}

public boolean startActivitySafely(View v, Intent intent, Object item) {
    // 添加NEW_TASK标志
    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
    try {
        startActivity(intent, optsBundle);
        return true;
    } catch (ActivityNotFoundException|SecurityException e) {
        // 异常处理
    }
    return false;
}

```
这里的Intent包含关键信息：`component = com.example.app/.MainActivity`

### Activity启动调用链

**源码位置**： `frameworks/base/core/java/android/app/Activity.java`
```java
// Activity.java
public void startActivity(Intent intent, @Nullable Bundle options) {
    if (options != null) {
        startActivityForResult(intent, -1, options);
    } else {
        startActivityForResult(intent, -1);
    }
}

public void startActivityForResult(@RequiresPermission Intent intent, int requestCode,
        @Nullable Bundle options) {
    if (mParent == null) {
        options = transferSpringboardActivityOptions(options);
        // 关键调用：通过Instrumentation启动Activity
        Instrumentation.ActivityResult ar =
            mInstrumentation.execStartActivity(
                this, mMainThread.getApplicationThread(), mToken, this,
                intent, requestCode, options);
        // ... 处理结果
    }
}

```
`Activity.startActivity` 最终交给 `Instrumentation.execStartActivity`，通过 Binder 调用系统服务，完成 Activity 跨进程启动调度。



### Instrumentation跨进程调用
**源码位置**： `frameworks/base/core/java/android/app/Instrumentation.java`
```java
// Instrumentation.java
public ActivityResult execStartActivity(
        Context who, IBinder contextThread, IBinder token, Activity target,
        Intent intent, int requestCode, Bundle options) {
    IApplicationThread whoThread = (IApplicationThread) contextThread;
    
    try {
        intent.migrateExtraStreamToClipData();
        intent.prepareToLeaveProcess(who);
        // 关键：通过ActivityTaskManager跨进程调用
        int result = ActivityTaskManager.getService()
            .startActivity(whoThread, who.getBasePackageName(), intent,
                    intent.resolveTypeIfNeeded(who.getContentResolver()),
                    token, target != null ? target.mEmbeddedID : null,
                    requestCode, 0, null, options);
        checkStartActivityResult(result, intent);
    } catch (RemoteException e) {
        throw new RuntimeException("Failure from system", e);
    }
    return null;
}

```
`Instrumentation` 做 Intent 预处理，然后通过 Binder 调用 ATMS，把启动请求交给系统服务处理。






## 2.系统服务处理与进程创建


### ActivityTaskManagerService处理
**源码位置**： `frameworks/base/services/core/java/com/android/server/wm/ActivityTaskManagerService.java`
```java
// ActivityTaskManagerService.java
@Override
public final int startActivity(IApplicationThread caller, String callingPackage,
        Intent intent, String resolvedType, IBinder resultTo, String resultWho, int requestCode,
        int startFlags, ProfilerInfo profilerInfo, Bundle bOptions) {
    return startActivityAsUser(caller, callingPackage, intent, resolvedType, resultTo,
            resultWho, requestCode, startFlags, profilerInfo, bOptions,
            UserHandle.getCallingUserId());
}

private int startActivityAsUser(...) {
    // 权限检查
    enforceNotIsolatedCaller("startActivity");
    userId = mActivityStartController.checkTargetUser(userId, validateIncomingUser,
            Binder.getCallingPid(), Binder.getCallingUid(), "startActivityAsUser");

    // 使用ActivityStarter处理启动逻辑
    return mActivityStartController.obtainStarter(intent, "startActivityAsUser")
            .setCaller(caller)
            .setCallingPackage(callingPackage)
            .setResolvedType(resolvedType)
            .setResultTo(resultTo)
            .setResultWho(resultWho)
            .setRequestCode(requestCode)
            .setStartFlags(startFlags)
            .setProfilerInfo(profilerInfo)
            .setActivityOptions(bOptions)
            .setUserId(userId)
            .execute();
}
```
ATMS 的 `startActivity` 转发到 `startActivityAsUser`，做完权限、用户校验后交给 `ActivityStarter` 执行 Activity 启动逻辑。



###  ActivityStarter执行启动

**源码位置**： `frameworks/base/services/core/java/com/android/server/wm/ActivityStarter.java`
```java
// ActivityStarter.java
int execute() {
    try {
        if (mRequest.activityInfo == null) {
            // 解析Intent，获取ActivityInfo
            mRequest.resolveActivity(mSupervisor);
        }
        
        int res;
        synchronized (mService.mGlobalLock) {
            // 权限检查
            res = validateTargetActivity();
            if (res != START_SUCCESS) {
                return res;
            }
            
            // 执行启动
            res = executeRequest(mRequest);
        }
        return res;
    } finally {
        onExecutionComplete();
    }
}

private int executeRequest(Request request) {
    // 创建ActivityRecord
    final ActivityRecord r = new ActivityRecord(...);
    
    // 检查目标进程
    final boolean forceNewProcess = (mLaunchFlags & FLAG_ACTIVITY_NEW_TASK) != 0;
    ProcessRecord app = mService.getProcessRecordLocked(r.processName, r.appInfo.uid);
    
    if (app != null && app.hasThread()) {
        // 进程已存在，直接启动Activity
        try {
            mService.startActivityInPackage(...);
        } catch (RemoteException e) {
            throw e.rethrowFromSystemServer();
        }
    } else {
        // 进程不存在，需要创建新进程
        mService.startProcessAsync(r, knownToBeDead, knownToBeDead,
                "activity", r.intent.getComponent());
    }
    return START_SUCCESS;
}

```
ActivityStarter 先解析 Intent、校验目标 Activity，再判断目标进程是否存在：存在则直接启动 Activity，不存在就异步创建新进程。



### 进程创建流程

**源码位置**： `frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java`
```java
// ActivityManagerService.java
final ProcessRecord startProcessLocked(ProcessRecord app, String hostingType,
        String hostingNameStr, boolean disableHiddenApiChecks,
        boolean disableTestApiChecks, String abiOverride) {
    long startTime = SystemClock.uptimeMillis();
    
    // 准备启动参数
    String entryPoint = "android.app.ActivityThread";
    
    // 调用Process.start
    return startProcessLocked(hostingType, entryPoint, app, uid, gids,
            runtimeFlags, zygotePolicyFlags, mountExternal, seInfo, requiredAbi,
            instructionSet, invokeWith, startTime);
}

private ProcessRecord startProcessLocked(...) {
    final ProcessStartResult startResult;
    if (hostingType.equals("webview_service")) {
        // 启动WebView进程
        startResult = startWebView(entryPoint, ...);
    } else {
        // 通过Zygote进程fork新进程
        startResult = Process.start(entryPoint,
                app.processName, uid, uid, gids, runtimeFlags, mountExternal,
                app.info.targetSdkVersion, seInfo, requiredAbi, instructionSet,
                app.info.dataDir, invokeWith, app.info.packageName,
                new String[] {PROC_START_SEQ_IDENT + app.startSeq});
    }
    
    // 记录进程信息
    app.setPid(startResult.pid);
    app.usingWrapper = startResult.usingWrapper;
    app.startSeq = startResult.startSeq;
    mProcessNames.put(app.processName, app.uid, app);
    
    return app;
}

```
AMS 的 `startProcessLocked` 准备入口 `ActivityThread`，区分 WebView 场景，其余通过 `Process.start` 向 Zygote 请求 fork 出新 App 进程并记录 PID。




## 3.Zygote进程孵化

### Zygote处理fork请求
**源码位置**： `frameworks/base/core/java/com/android/internal/os/ZygoteServer.java`
```java
// ZygoteServer.java
Runnable runSelectLoop(String abiList) {
    while (true) {
        // 监听Socket连接
        ZygoteConnection connection = peers.get(i);
        final Runnable command = connection.processOneCommand(this);
        
        if (command != null) {
            return command;
        }
    }
}

```
**源码位置**： `frameworks/base/core/java/com/android/internal/os/ZygoteConnection.java`
```java
// ZygoteConnection.java
Runnable processOneCommand(ZygoteServer zygoteServer) {
    String args[];
    Arguments parsedArgs = null;
    FileDescriptor[] descriptors;

    try {
        // 读取启动参数
        args = readArgumentList();
        descriptors = mSocket.getAncillaryFileDescriptors();
    } catch (IOException ex) {
        throw new IllegalStateException("IOException on command socket", ex);
    }

    // 解析参数
    parsedArgs = new Arguments(args);
    
    // fork子进程
    pid = Zygote.forkAndSpecialize(parsedArgs.uid, parsedArgs.gid, parsedArgs.gids,
            parsedArgs.runtimeFlags, rlimits, parsedArgs.mountExternal, parsedArgs.seInfo,
            parsedArgs.niceName, fdsToClose, fdsToIgnore, parsedArgs.startChildZygote,
            parsedArgs.instructionSet, parsedArgs.appDataDir);

    if (pid == 0) {
        // 在子进程中
        zygoteServer.setForkChild();
        zygoteServer.closeServerSocket();
        IoUtils.closeQuietly(serverPipeFd);
        serverPipeFd = null;
        
        // 处理子进程
        return handleChildProc(parsedArgs, descriptors, childPipeFd,
                parsedArgs.startChildZygote);
    } else {
        // 在父进程(Zygote)中
        return handleParentProc(pid, descriptors, serverPipeFd, parsedArgs);
    }
}

```
`runSelectLoop` 持续监听 socket，收到 system_server 的启动请求后读取并解析参数，`forkAndSpecialize` 复制出子进程，子进程（`pid == 0`）关闭 Zygote 的 socket 并进入 `handleChildProc` 完成初始化，父进程（`pid != 0`）记录子进程 pid 并继续监听下一个请求。


### 子进程初始化
**源码位置**： `frameworks/base/core/java/com/android/internal/os/ZygoteInit.java`
```java
// ZygoteInit.java
private static Runnable handleChildProc(Arguments parsedArgs, FileDescriptor[] descriptors,
        FileDescriptor pipeFd, boolean isZygote) {
    // 关闭Zygote的Socket
    closeServerSocket();
    
    if (parsedArgs.mRuntimeFlags != 0) {
        Zygote.setAppProcessName(parsedArgs, TAG);
    }
    
    if (parsedArgs.mInvokeWith != null) {
        // 使用包装器启动
        WrapperInit.execApplication(parsedArgs.mInvokeWith,
                parsedArgs.mAppDataDir, parsedArgs.mNiceName, parsedArgs.mTargetSdkVersion,
                VMRuntime.getCurrentInstructionSet(),
                pipeFd, parsedArgs.mRemainingArgs);
    } else {
        if (!isZygote) {
            // 正常应用进程启动
            return ZygoteInit.zygoteInit(parsedArgs.mTargetSdkVersion,
                    parsedArgs.mRemainingArgs, null);
        } else {
            // Zygote进程启动
            return ZygoteInit.childZygoteInit(parsedArgs.mRemainingArgs);
        }
    }
    return null;
}

public static final Runnable zygoteInit(int targetSdkVersion, String[] argv, 
        ClassLoader classLoader) {
    // 通用初始化
    RuntimeInit.commonInit();
    // 原生Zygote初始化
    ZygoteInit.nativeZygoteInit();
    // 应用初始化
    return RuntimeInit.applicationInit(targetSdkVersion, argv, classLoader);
}

```
Zygote fork 出子进程后关闭服务端 Socket，做区分分支，普通 App 进程依次执行通用初始化、native 初始化，最后调用 `applicationInit` 反射运行 `ActivityThread.main`。



## 4.应用进程初始化

### ActivityThread主线程初始化
**源码位置**： `frameworks/base/core/java/android/app/ActivityThread.java`
```java
// ActivityThread.java
public static void main(String[] args) {
    Trace.traceBegin(Trace.TRACE_TAG_ACTIVITY_MANAGER, "ActivityThreadMain");
    
    // 初始化主线程Looper
    Looper.prepareMainLooper();
    
    // 创建ActivityThread实例
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);
    
    if (sMainThreadHandler == null) {
        sMainThreadHandler = thread.getHandler();
    }
    
    // 开始消息循环
    Looper.loop();
    
    throw new RuntimeException("Main thread loop unexpectedly exited");
}

private void attach(boolean system, long startSeq) {
    sCurrentActivityThread = this;
    mSystemThread = system;
    if (!system) {
        // 应用进程attach到系统服务
        final IActivityManager mgr = ActivityManager.getService();
        try {
            mgr.attachApplication(mAppThread, startSeq);
        } catch (RemoteException ex) {
            throw ex.rethrowFromSystemServer();
        }
    } else {
        // 系统进程初始化
        // ...
    }
}

```
`ActivityThread.main` 初始化主线程 Looper、创建实例并调用 `attach`，App 进程通过 Binder 向 AMS 上报 `ApplicationThread`，随后开启主线程消息循环。



### ApplicationThread Binder接口
**源码位置**： `frameworks/base/core/java/android/app/ActivityThread.java`
```java
// ActivityThread.java - ApplicationThread内部类
private class ApplicationThread extends IApplicationThread.Stub {
    @Override
    public final void bindApplication(String processName, ApplicationInfo appInfo,
            List<ProviderInfo> providers, ComponentName instrumentationName,
            ProfilerInfo profilerInfo, Bundle instrumentationArgs,
            IInstrumentationWatcher instrumentationWatcher,
            IUiAutomationConnection instrumentationUiConnection, int debugMode,
            boolean enableBinderTracking, boolean trackAllocation,
            boolean isRestrictedBackupMode, boolean persistent, Configuration config,
            CompatibilityInfo compatInfo, Map services, Bundle coreSettings,
            String buildSerial, AutofillOptions autofillOptions,
            ContentCaptureOptions contentCaptureOptions, long[] disabledCompatChanges) {
        
        // 发送BIND_APPLICATION消息到主线程
        sendMessage(H.BIND_APPLICATION, data);
    }
}

```
ApplicationThread时ActivityThread的内部类。

传入的参数是系统传给 App 的进程基础信息：进程名、`ApplicationInfo`、ContentProvider 列表、Instrumentation 信息、配置、兼容参数、调试标记等，是初始化 App 运行环境需要的全部数据。

App 进程执行 `attachApplication` 报到之后，AMS 校验完成，通过 Binder 远程调用这个 `bindApplication` 方法。 调用发起方在 `system_server` 的 AMS，执行线程是 App 进程里的 **Binder 线程池线程，不是主线程**。
把收到的数据打包，发送一条标识为 `BIND_APPLICATION` 的消息，交给 `ActivityThread` 内部主线程 Handler `H`，投递到主线程 `MessageQueue`。






###  处理BIND_APPLICATION消息
```java

private void handleBindApplication(AppBindData data) {
    // ========== ① 进程身份 ==========
    mBoundApplication = data;                          // 保存 system_server 传来的应用信息
    Process.setArgV0(data.processName);                // 设置进程名（ps 里看到的就是它）
    DdmHandleAppName.setAppName(data.processName, ...);

    // ========== ② 配置与资源 ==========
    mConfiguration = data.config;                      // 屏幕、语言等配置
    LocaleList.setDefault(data.config.getLocales());   // 设置语言
    mResourcesManager.applyConfigurationToResources(data.config, data.compatInfo);

    // ========== ③ 构建应用运行环境 ==========
    // LoadedApk：记录 apk 路径、类加载器、资源等
    data.info = getPackageInfo(data.appInfo, mCompatibilityInfo, ...);

    // Application 对应的 ContextImpl
    ContextImpl appContext = ContextImpl.createAppContext(this, data.info);

    // Instrumentation：所有生命周期回调的“中间人”
    mInstrumentation = new Instrumentation();

    // ========== ④ 创建 Application ==========
    Application app = data.info.makeApplicationInner(
            data.restrictedBackupMode, null);           // 反射创建 Application 并 attachBaseContext
    mInitialApplication = app;

    // ========== ⑤ 安装 ContentProvider ==========
    if (!data.restrictedBackupMode && !ArrayUtils.isEmpty(data.providers)) {
        installContentProviders(app, data.providers);  // 创建 Provider，并 publish 给 AMS
    }

    // ========== ⑥ 生命周期回调 ==========
    mInstrumentation.onCreate(data.instrumentationArgs);
    mInstrumentation.callApplicationOnCreate(app);     // → Application.onCreate()

    // ========== ⑦ 通知 system_server：绑定完成 ==========
    ActivityManager.getService()
            .finishAttachApplication(mStartSeq, timestampApplicationOnCreateNs);

    // ⑧ 注册 Binder 异常回调、内存统计回调等（省略）
}
```
AMS 远程调用 `ApplicationThread.bindApplication` → 发 `BIND_APPLICATION` 消息切主线程 → `handleBindApplication` 搭建 App 环境、Application、Provider，完成进程绑定，等待启动 Activity。





## 5.Activity实例化与显示


### 调度Activity启动
**源码位置**： `frameworks/base/services/core/java/com/android/server/wm/ActivityStackSupervisor.java`
```java
// ActivityStackSupervisor.java
final boolean realStartActivityLocked(ActivityRecord r, WindowProcessController proc,
        boolean andResume, boolean checkConfig) throws RemoteException {
    
    // 创建启动事务
    final ClientTransaction clientTransaction = ClientTransaction.obtain(
            proc.getThread(), r.appToken);
    
    // 添加LaunchActivityItem回调
    clientTransaction.addCallback(LaunchActivityItem.obtain(new Intent(r.intent),
            System.identityHashCode(r), r.info,
            mergedConfiguration.getGlobalConfiguration(),
            mergedConfiguration.getOverrideConfiguration(), r.compat,
            r.launchedFromPackage, task.voiceInteractor, proc.getReportedProcState(),
            r.icicle, r.persistentState, results, newIntents,
            dc.isNextTransitionForward(), proc.createProfilerInfoIfNeeded(),
            r.assistToken, r.createFixedRotationAdjustmentsIfNeeded()));
    
    // 设置生命周期状态
    final ActivityLifecycleItem lifecycleItem;
    if (andResume) {
        lifecycleItem = ResumeActivityItem.obtain(dc.isNextTransitionForward());
    } else {
        lifecycleItem = PauseActivityItem.obtain();
    }
    clientTransaction.setLifecycleStateRequest(lifecycleItem);
    
    // 调度事务
    mService.getLifecycleManager().scheduleTransaction(clientTransaction);
    
    return true;
}

```
ATMS 组装包含 `LaunchActivityItem` 和对应生命周期项的 `ClientTransaction`，发送给目标 App 进程，驱动 Activity 创建与生命周期流转。




### 处理LAUNCH_ACTIVITY事务
```java
// LaunchActivityItem.java
@Override
public void execute(ClientTransactionHandler client, IBinder token,
        PendingTransactionActions pendingActions) {
    // 创建ActivityClientRecord
    ActivityClientRecord r = new ActivityClientRecord(token, mIntent, mIdent, mInfo,
            mOverrideConfig, mCompatInfo, mReferrer, mVoiceInteractor, mState, mPersistentState,
            mPendingResults, mPendingNewIntents, mIsForward,
            mProfilerInfo, client, mAssistToken, mFixedRotationAdjustments);
    
    // 调用ActivityThread处理启动
    client.handleLaunchActivity(r, pendingActions, null /* customIntent */);
}

```
`LaunchActivityItem` 是客户端事务回调项：

1. `execute` 在 App 进程的 `ApplicationThread` 收到 `ClientTransaction` 后被回调执行；
2. 用系统传下来的参数构造 `ActivityClientRecord`，作为 App 侧代表这个 Activity 的记录；
3. `client` 就是 `ActivityThread`，调用它的 `handleLaunchActivity`，进入 Activity 在 App 端的创建流程。



### ActivityThread处理启动
```java
// ActivityThread.java
@Override
public Activity handleLaunchActivity(ActivityClientRecord r,
        PendingTransactionActions pendingActions, Intent customIntent) {
    
    // 初始化WindowManager等
    WindowManagerGlobal.initialize();
    
    // 执行Activity启动
    final Activity a = performLaunchActivity(r, customIntent);
    
    if (a != null) {
        // 处理Resume
        handleResumeActivity(r.token, false, r.isForward,
                !r.activity.mFinished && !r.startsNotResumed, r.lastProcessedSeq, reason);
    }
    
    return a;
}

private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    // 获取ActivityInfo
    ActivityInfo aInfo = r.activityInfo;
    if (r.packageInfo == null) {
        r.packageInfo = getPackageInfo(aInfo.applicationInfo, r.compatInfo,
                Context.CONTEXT_INCLUDE_CODE);
    }
    
    ComponentName component = r.intent.getComponent();
    if (component == null) {
        component = r.intent.resolveActivity(
            mInitialApplication.getPackageManager());
        r.intent.setComponent(component);
    }
    
    // 创建Activity实例
    Activity activity = null;
    try {
        java.lang.ClassLoader cl = appContext.getClassLoader();
        activity = mInstrumentation.newActivity(
                cl, component.getClassName(), r.intent);
    } catch (Exception e) {
        // 异常处理
    }
    
    try {
        // 创建Application（如果尚未创建）
        Application app = r.packageInfo.makeApplication(false, mInstrumentation);
        
        if (activity != null) {
            // 创建Context
            Context appContext = createBaseContextForActivity(r, activity);
            CharSequence title = r.activityInfo.loadLabel(appContext.getPackageManager());
            Configuration config = new Configuration(mCompatConfiguration);
            
            // 调用activity.attach()
            activity.attach(appContext, this, getInstrumentation(), r.token,
                    r.ident, app, r.intent, r.activityInfo, title, r.parent,
                    r.embeddedID, r.lastNonConfigurationInstances, config,
                    r.referrer, r.voiceInteractor, window, r.configCallback,
                    r.assistToken);
            
            // 设置主题
            int theme = r.activityInfo.getThemeResource();
            if (theme != 0) {
                activity.setTheme(theme);
            }
            
            // 调用onCreate()
            if (r.isPersistable()) {
                mInstrumentation.callActivityOnCreate(activity, r.state, r.persistentState);
            } else {
                mInstrumentation.callActivityOnCreate(activity, r.state);
            }
        }
        
        r.setState(ON_CREATE);
    } catch (SuperNotCalledException e) {
        throw e;
    } catch (Exception e) {
        // 异常处理
    }
    
    return activity;
}

```
这一段是 App 进程里 Activity 实例创建、`onCreate` 执行的核心，跑在主线程：

 `handleLaunchActivity`分步拆解

1. `WindowManagerGlobal.initialize()`：初始化窗口管理相关基础。
2. 调用 `performLaunchActivity`，真正去实例化 Activity、执行 `onCreate`。
3. 如果 Activity 创建成功，继续调用 `handleResumeActivity`，往 `onStart`、`onResume` 走。
4. 返回这个 Activity 对象。

 `performLaunchActivity` 分步拆解

1. **拿到包信息**`r.packageInfo` 就是 `LoadedApk`，里面包含类加载器、资源、Application 信息。
2. **解析 ComponentName** 从 Intent 拿到要启动的 Activity 组件类名。
3. **反射 new 出 Activity 对象**
    
    ```java
    activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
    ```
    
    使用 App 的 `ClassLoader` 加载目标 Activity 类并实例化。
    
4. **保证 Application 存在**`makeApplication`：如果 Application 还没创建，就创建；前面冷启动流程一般已经建好，这里是兜底。
5. **创建 Activity 专属 Context，执行 `attach`**`createBaseContextForActivity` 生成 Activity 的 Context；`activity.attach` 把 `ActivityThread`、token、Application、窗口等环境绑定到这个 Activity 上，之后 Activity 才能使用 `this`、`getWindow` 等。
6. **设置主题** 读取 AndroidManifest 里配置的 theme。
7. **回调 `onCreate`** 通过 `Instrumentation` 调用 `callActivityOnCreate`，走到我们写的 `Activity.onCreate()`。 带持久化状态的分支会同时传入 `persistentState`。
8. 标记状态为 `ON_CREATE`，返回 Activity。


总结:
ATMS → `realStartActivityLocked` 打包 `ClientTransaction` → `LaunchActivityItem.execute` → `handleLaunchActivity` → `performLaunchActivity` → 反射创建 Activity、`attach`、`onCreate` → 接着 `handleResumeActivity` 继续 `onStart` / `onResume`。




### 处理Resume和界面显示
```java
// ActivityThread.java
@Override
public void handleResumeActivity(IBinder token, boolean finalStateRequest, boolean isForward,
        boolean shouldSendCompatFakeFocus, String reason) {
    
    // 最终执行onResume()
    final ActivityClientRecord r = performResumeActivity(token, finalStateRequest, reason);
    
    if (r.activity != null) {
        final Activity a = r.activity;
        
        if (r.window == null && !a.mFinished && willBeVisible) {
            // 获取Window
            r.window = r.activity.getWindow();
            View decor = r.window.getDecorView();
            decor.setVisibility(View.INVISIBLE);
            
            // 获取ViewManager（通常是WindowManager）
            ViewManager wm = a.getWindowManager();
            WindowManager.LayoutParams l = r.window.getAttributes();
            a.mDecor = decor;
            l.type = WindowManager.LayoutParams.TYPE_BASE_APPLICATION;
            l.softInputMode |= forwardBit;
            
            if (a.mVisibleFromClient) {
                if (!a.mWindowAdded) {
                    a.mWindowAdded = true;
                    // 关键：将DecorView添加到WindowManager
                    wm.addView(decor, l);
                } else {
                    a.onWindowAttributesChanged(l);
                }
            }
        }
        
        // 使界面可见
        if (!r.activity.mFinished && willBeVisible && r.activity.mDecor != null && !r.hideForNow) {
            if (r.activity.mVisibleFromClient) {
                // 调用makeVisible()，实际显示界面
                r.activity.makeVisible();
            }
        }
    }
}

```
`handleResumeActivity` 是主线程收到 Resume 事务后的处理函数，核心两件事：执行 `onResume`、把 DecorView 提交给 WindowManager 完成窗口显示。





## 6.界面绘制流程

###  ViewRootImpl 与界面绘制

源码位置：`frameworks/base/core/java/android/view/ViewRootImpl.java`

```java
// ViewRootImpl.java
public void setView(View view, WindowManager.LayoutParams attrs, View panelParentView) {
    synchronized (this) {
        if (mView == null) {
            mView = view;
            
            // 请求布局
            requestLayout();
            
            // 添加窗口到WindowManagerService
            res = mWindowSession.addToDisplay(mWindow, mSeq, mWindowAttributes,
                    getHostVisibility(), mDisplay.getDisplayId(), mTmpFrame,
                    mAttachInfo.mContentInsets, mAttachInfo.mStableInsets,
                    mAttachInfo.mOutsets, mAttachInfo.mDisplayCutout, mInputChannel,
                    mTempInsets);
        }
    }
}

@Override
public void requestLayout() {
    if (!mHandlingLayoutInLayoutRequest) {
        checkThread();
        mLayoutRequested = true;
        // 安排遍历（测量、布局、绘制）
        scheduleTraversals();
    }
}

void scheduleTraversals() {
    if (!mTraversalScheduled) {
        mTraversalScheduled = true;
        // 发送同步屏障，确保UI操作优先执行
        mTraversalBarrier = mHandler.getLooper().getQueue().postSyncBarrier();
        // 使用Choreographer安排下一帧的回调
        mChoreographer.postCallback(
                Choreographer.CALLBACK_TRAVERSAL, mTraversalRunnable, null);
    }
}

final class TraversalRunnable implements Runnable {
    @Override
    public void run() {
        doTraversal();
    }
}

void doTraversal() {
    if (mTraversalScheduled) {
        mTraversalScheduled = false;
        // 移除同步屏障
        mHandler.getLooper().getQueue().removeSyncBarrier(mTraversalBarrier);
        
        // 执行完整的UI遍历
        performTraversals();
    }
}

private void performTraversals() {
    // 测量阶段
    performMeasure(childWidthMeasureSpec, childHeightMeasureSpec);
    
    // 布局阶段  
    performLayout(lp, desiredWindowWidth, desiredWindowHeight);
    
    // 绘制阶段
    performDraw();
}
```


1. **`setView`**：`wm.addView` 内部最终调用，保存 DecorView，发起 `requestLayout`，同时通过 `mWindowSession` 跨进程向 WMS 注册窗口。
2. **`requestLayout`**：校验必须在主线程，标记需要布局，调用 `scheduleTraversals`。
3. **`scheduleTraversals`**：往消息队列插入同步屏障，保证 UI 绘制优先；通过 `Choreographer` 绑定屏幕垂直同步信号（VSYNC），等到下一帧再执行遍历。
4. **`TraversalRunnable` + `doTraversal`**：VSYNC 到来后执行，先移除同步屏障，再执行 `performTraversals`。
5. **`performTraversals`**：一次完整 UI 树遍历：测量 → 布局 → 绘制。

---

### 完整的绘制流程

```java
// ViewRootImpl.java
private void performTraversals() {
    final View host = mView;
    
    // 1. 测量
    if (layoutRequested) {
        windowSizeMayChange |= measureHierarchy(host, lp, res,
                desiredWindowWidth, desiredWindowHeight);
    }
    
    // 2. 布局
    if (didLayout) {
        performLayout(lp, mWidth, mHeight);
    }
    
    // 3. 绘制
    if (!cancelDraw && !newSurface) {
        if (mPendingTransitions != null && mPendingTransitions.size() > 0) {
            for (int i = 0; i < mPendingTransitions.size(); ++i) {
                mPendingTransitions.get(i).startChangingAnimations();
            }
            mPendingTransitions.clear();
        }
        
        performDraw();
    }
}

private void performMeasure(int childWidthMeasureSpec, int childHeightMeasureSpec) {
    if (mView != null) {
        Trace.traceBegin(Trace.TRACE_TAG_VIEW, "measure");
        try {
            // 调用View的measure方法
            mView.measure(childWidthMeasureSpec, childHeightMeasureSpec);
        } finally {
            Trace.traceEnd(Trace.TRACE_TAG_VIEW);
        }
    }
}

private void performLayout(WindowManager.LayoutParams lp, int desiredWindowWidth,
        int desiredWindowHeight) {
    final View host = mView;
    Trace.traceBegin(Trace.TRACE_TAG_VIEW, "layout");
    try {
        // 调用View的layout方法
        host.layout(0, 0, host.getMeasuredWidth(), host.getMeasuredHeight());
    } finally {
        Trace.traceEnd(Trace.TRACE_TAG_VIEW);
    }
}

private void performDraw() {
    if (mAttachInfo.mDisplayState == Display.STATE_OFF && !mReportNextDraw) {
        return;
    }
    
    final boolean fullRedrawNeeded = mFullRedrawNeeded;
    mFullRedrawNeeded = false;
    
    // 开始绘制
    boolean canUseAsync = draw(fullRedrawNeeded);
    
    if (usingAsyncReport && !runnableAdded) {
        mAttachInfo.mViewRootImpl.addFrameCommitCallbackIfNeeded();
    }
}

private boolean draw(boolean fullRedrawNeeded) {
    Surface surface = mSurface;
    if (!surface.isValid()) {
        return false;
    }
    
    if (!drawSoftware(surface, mAttachInfo, xOffset, yOffset,
            scalingRequired, dirty, surfaceInsets)) {
        return false;
    }
    
    return true;
}

private boolean drawSoftware(Surface surface, AttachInfo attachInfo, int xoff, int yoff,
        boolean scalingRequired, Rect dirty, Rect surfaceInsets) {
    
    final Canvas canvas;
    try {
        // 锁定Canvas进行绘制
        canvas = mSurface.lockCanvas(dirty);
    } catch (Surface.OutOfResourcesException e) {
        return false;
    } catch (IllegalArgumentException e) {
        return false;
    }
    
    try {
        // 实际的绘制操作
        mView.draw(canvas);
    } finally {
        try {
            // 解锁并提交Canvas
            surface.unlockCanvasAndPost(canvas);
        } catch (IllegalArgumentException e) {
            // 异常处理
        }
    }
    return true;
}
```

三步核心流程

1. **Measure（测量）** `performMeasure` → `View.measure`，自上而下递归计算每个 View 的 `measuredWidth / measuredHeight`，配合 `MeasureSpec`。
2. **Layout（布局）** `performLayout` → `View.layout`，根据测量得到的尺寸，确定每个 View 在父容器中的位置（left、top、right、bottom）。
3. **Draw（绘制）** `performDraw` → `draw` → `drawSoftware`：拿到 `Surface` 的 `Canvas`，调用 `mView.draw(canvas)` 递归绘制整个 View 树；绘制完成后 `unlockCanvasAndPost` 把缓冲区提交给 SurfaceFlinger 合成显示。

> 补充：新版支持硬件加速绘制，不一定走 `drawSoftware` 软件绘制分支。

---








# 学习和参考文章

[Android应用启动流程一次看透_android startinstrumentation-CSDN博客](https://blog.csdn.net/zhuxingchong/article/details/117931317)
[总结app启动流程和so加载流程-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-286564-1.htm)
[原创 一分钟看完Android 应用启动流程-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-284686.htm)
[原创Android漏洞之战（11）——整体加壳原理和脱壳技巧详解-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-273293.htm)
[从源码解析Android应用启动全流程：从点击图标到Activity渲染的深度剖析-腾讯云开发者社区-腾讯云](https://cloud.tencent.com/developer/article/2543840)
[Android应用启动流程源码级解析_android启动流程-CSDN博客](https://blog.csdn.net/csdn_silent/article/details/152607755)
