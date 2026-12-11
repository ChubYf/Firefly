---
title: 安卓加载so流程
published: 2026-11-12
description: 安卓加载so流程
image: ./cover.jpg
tags: [安卓系统知识]
category: 安卓系统知识
draft: false
---



# 整体流程
```c
【Java层】
├─ System.loadLibrary(libName)
│  └─ ClassLoader.findLibrary() → DexPathList 搜索App lib目录 / 系统目录
│     └─ 输出：绝对路径 / 降级soname libxxx.so
└─ System.load(absPath)
   └─ load0（强制绝对路径校验 + writable文件检查）
        ↓
【ART层】
nativeLoad → JavaVMExt::LoadNativeLibrary
    - 缓存判断、ClassLoader隔离
    - 调用 android_dlopen_ext
        ↓
【Bionic Linker】
android_dlopen_ext → dlopen_ext → do_dlopen
    ├─ 参数校验、获取调用方namespace、APEX/asan路径转换
    └─ find_library
        └─ find_library_internal
            ├─ find_loaded_library：查linker全局缓存
            └─ load_library
                ├─ open_library 打开文件
                ├─ ElfReader：Read/Verify ELF头、ProgramHeader
                ├─ Reserve地址空间、LoadSegments映射段
                └─ soinfo_alloc，填充soinfo
            └─ soinfo_link_image：加载依赖、符号重定位
        ↓
    CallConstructors
        ├─ CallFunction（.init）
        └─ CallArray（.init_array）
        ↓
【ART收尾】
dlsym 查找 JNI_OnLoad 并执行
```

![](assets/Pasted%20image%2020261211204952.png)
图片来自:[[总结]app启动流程和so加载流程-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-286564-1.htm)


# java层入口

## System.loadLibrary/load
加载so的入口有两条，都是在Java层中调用
1. `System.loadLibrary("xxx")`：按名字找 so（前提是APK 内置）
2. `System.load("/data/xxx/libxxx.so")`：直接给绝对路径

安卓源码位置`libcore/ojluni/src/main/java/java/lang/System.java`(Android12+)
旧版（Android11 及更早）：`libcore/luni/src/main/java/java/lang/System.java`

```java
@CallerSensitive
public static void loadLibrary(String libname) {
    Runtime.getRuntime().loadLibrary0(Reflection.getCallerClass(), libname);
}
```

```java
@CallerSensitive
public static void load(String filename) {
	Runtime.getRuntime().load0(Reflection.getCallerClass(), filename);
}
```
两者都采用 `Reflection.getCallerClass()` 获取**调用者 Class**，传给 Runtime 的 `loadLibrary0` / `load0`进行下一步加载。




## Runtime.loadLibrary0

**Runtime.java 同目录：** `libcore/ojluni/src/main/java/java/lang/Runtime.java` 
```java
void loadLibrary0(Class<?> fromClass, String libname) {
	ClassLoader classLoader = ClassLoader.getClassLoader(fromClass);
	loadLibrary0(classLoader, fromClass, libname);
}
```
从调用者Class中获取类加载器`ClassLoader`，传给同类的`loadLibrary0`重载版本

**真正的加载逻辑**，同步方法，防止并发加载同库出问题。
```java
private synchronized void loadLibrary0(ClassLoader loader, Class<?> callerClass, String libname) {
    // 库名不能包含路径分隔符
    if (libname.indexOf((int)File.separatorChar) != -1) {
        throw new UnsatisfiedLinkError(
"Directory separator should not appear in library name: " + libname);
    }
    String libraryName = libname;

    // ClassLoader不为空，且不是BootClassLoader
    if (loader != null && !(loader instanceof BootClassLoader)) {
        // 调用ClassLoader的findLibrary查找so路径
        String filename = loader.findLibrary(libraryName);
        // PathClassLoader / DelegateLastClassLoader 查找失败时，改用soname交给动态链接器尝试加载
        if (filename == null &&
                (loader.getClass() == PathClassLoader.class ||
                 loader.getClass() == DelegateLastClassLoader.class)) {
            filename = System.mapLibraryName(libraryName);
        }
        // 仍然找不到库文件，抛出异常
        if (filename == null) {
            throw new UnsatisfiedLinkError(loader + " couldn't find \"" +
                                            System.mapLibraryName(libraryName) + "\"");
        }
        // 调用native方法加载so
        String error = nativeLoad(filename, loader);
        if (error != null) {
            throw new UnsatisfiedLinkError(error);
        }
        return;
    }

    // loader是BootClassLoader或者loader为null的分支
    getLibPaths();
    // 拼接标准so名称 libxxx.so
    String filename = System.mapLibraryName(libraryName);
    // 调用native加载，传入callerClass
    String error = nativeLoad(filename, loader, callerClass);
    if (error != null) {
        throw new UnsatisfiedLinkError(error);
    }
}
```

可以看到，`Runtime#loadLibrary0(...)` 主要分为 ClassLoader 为非空与为空两种情况。

**先看 ClassLoader 非空的情况：**

- 2.2.1 调用`ClassLoader#findLibrary(libraryName)`查询动态库的绝对路径，这个方法我后文再说。
- 2.2.2 调用`nativeLoad(【绝对路径】)`加载动态库

**再看下 ClassLoader 为空的情况（一般不会）：**

`libcore/ojluni/src/main/java/java/lang/System.java`
```java
-> 2.3.1 
public static native String mapLibraryName(String libname);
```

`libcore/ojluni/src/main/native/System.c`
```java
JNIEXPORT jstring JNICALL System_mapLibraryName(JNIEnv *env, jclass ign, jstring libname) {     
	1、libname 拼接 JNI_LIB_PREFIX（lib） 前缀     
	2、libname 拼接 JNI_LIB_SUFFIX（.so） 后缀 
}
```

`libcore/ojluni/src/main/native/jvm_md.h`
```c
#define JNI_LIB_PREFIX "lib" 
#define JNI_LIB_SUFFIX ".so"
```

`libcore/ojluni/src/main/java/java/lang/Runtime.java`
```java
-> 2.3.2（已简化，源码基于 DCL 单例） 
private String[] getLibPaths() {     
	String javaLibraryPath = System.getProperty("java.library.path");     
	String[] paths = javaLibraryPath.split(":");     
	return paths; 
}
```

- 2.3.1 调用 native 方法`System.mapLibraryName()`，拼接 lib 前缀与.so 后缀
- 2.3.2 调用`System.getProperty("java.library.path")`获取系统 so 库存储路径
- 2.3.3 遍历每个 so 库存储路径，拼接除动态库的绝对路径，调用`nativeLoad(【绝对路径】)`加载动态库

> 关于 `System.getProperty("java.library.path")` 的源码分析，可以看这一篇文章：[《NDK | 带你探究 getProperty() 获取系统属性原理》https://link.juejin.cn/?target=https%3A%2F%2Fwww.jianshu.com%2Fp%2Fb3f670a4094c](https://link.juejin.cn?target=https%3A%2F%2Fwww.jianshu.com%2Fp%2Fb3f670a4094c "https://www.jianshu.com/p/b3f670a4094c")：
> 
> 1、`"java.library.path"`这个属性是由运行环境管理的；
> 
> 2、对于 64 位系统，返回的是`"/system/lib64" 、 "/vendor/lib64"`；
> 
> 3、对于 32 位系统，返回的是`"/system/lib" 、 "/vendor/lib"`。

可以看到，对于 ClassLoader 非空和为空两种情况，其实最后都需要调用`nativeLoad(【绝对路径】)`加载动态库，这其实和`Runtime#load0(...)`的逻辑一致。





## Runtime.load0
`libcore/ojluni/src/main/java/java/lang/Runtime.java`
```java
/**
 * 【同步私有方法】加载指定绝对路径的 native 动态库文件
 * 核心逻辑：Android 平台对可写动态库文件的安全校验 + 调用 native 层完成 so 加载
 * @param fromClass 发起加载动作的 Class 对象，用于归属校验、类加载器传递
 * @param filename so 库的绝对路径
 */
synchronized void load0(Class<?> fromClass, String filename) {
    /*
    // 旧版安全管理器校验，Android 高版本已废弃 SecurityManager，代码被注释
    SecurityManager security = System.getSecurityManager();
    if (security != null) {
        security.checkLink(filename);
    }
    */

    // 根据传入路径构造 File 对象
    File file = new File(filename);
    // 校验：必须传入绝对路径，相对路径直接抛出 UnsatisfiedLinkError
    if (!(file.isAbsolute())) {
        throw new UnsatisfiedLinkError(
            "Expecting an absolute path of the library: " + filename);
    }
    // 空指针保护：文件路径不能为 null
    if (filename == null) {
        throw new NullPointerException("filename == null");
    }

    // 获取当前进程的 uid
    int uid = Os.getuid();
    /**
     * 安全规则判断：
     * 当 uid 不是 root(0)、1000(system)、2000(shell)，
     * 并且文件所在文件系统不是只读、同时这个 so 文件自身可写
     * → 属于【不安全动态代码加载】风险场景
     * Android 新策略：禁止加载可写的 so（防止被篡改后注入恶意代码）
     */
    if (uid != 0 && uid != 1000 && uid != 2000
        && !file.toPath().getFileSystem().isReadOnly() && file.canWrite()) {
        // 打印警告日志：当前仅告警，后续 Android 版本会直接抛异常阻断加载
        System.logW("Attempt to load writable file: " + filename
                + ". This will throw on a future Android version"
                + ". Current sdk version: " + VMRuntime.getSdkVersion());

        // 如果开启了只读动态代码加载告警埋点，向系统统计日志上报这条风险记录
        if (VMRuntime.isReadOnlyDynamicCodeLoadWwLogEnabled()) {
            LibcoreStatsLog.writeRuntimeUnsafeDclReported(
                    uid,
                    fromClass.getPackageName(),
                    file.getName());
        }

        /**
         * 多开关 + SDK版本判断：
         * 满足全部条件时，直接抛出 UnsatisfiedLinkError 拒绝加载可写so
         * 触发阈值：SDK >= CINNAMON_BUN，并且两个阻断开关都打开
         */
        if (VMRuntime.isReadOnlyDynamicCodeLoadThrowExceptionEnabled()
                && VMRuntime.isThrowErrorForWritableDclEnabled()
                && VMRuntime.getSdkVersion() >= VersionCodes.CINNAMON_BUN) {
            throw new UnsatisfiedLinkError(
              "Attempt to load writable file: " + filename);
        }
    }

    // 调用 native 方法，真正执行 so 加载；返回 null 代表成功，返回字符串为错误信息
    String error = nativeLoad(filename, fromClass.getClassLoader(), fromClass);
    // nativeLoad 返回错误信息，包装为 UnsatisfiedLinkError 抛出
    if (error != null) {
        throw new UnsatisfiedLinkError(error);
    }
}
```
可以看到，`Runtime#load0(...)`的逻辑比较简单：

- 1.1 确保参数`filename`是一个绝对路径
- 1.2 调用`nativeLoad(【绝对路径】)`加载动态库



## ClassLoader.findLibrary
补充对`Runtime.loadLibrary0`中使用类加载器ClassLoader查找so路径的过程。
这里以`PathClassLoader`为例分析，因为一般apk加载so用的就是`PathClassLoader`。像热加载，加壳代码这些用的是`DexClassLoader`加载。

`PathClassLoader`
```java
public class PathClassLoader extends BaseDexClassLoader {
    public PathClassLoader(String dexPath, ClassLoader parent) {
        super(dexPath, null, null, parent);
    }

    public PathClassLoader(String dexPath, String librarySearchPath, ClassLoader parent) {
        super(dexPath, null, librarySearchPath, parent);
    }
}
```

`BaseDexClassLoader`
```java
public class BaseDexClassLoader extends ClassLoader {
    public BaseDexClassLoader(String dexPath, File optimizedDirectory, String librarySearchPath, ClassLoader parent, boolean isTrusted) {
        super(parent);
        this.pathList = new DexPathList(this, dexPath, librarySearchPath, null, isTrusted);
    }

    public String findLibrary(String name) {
        return pathList.findLibrary(name);
    }

    ...
}
```
PathClassLoader 没用重写`findLibrary()`，所以主要的逻辑还是在 BaseDexClassLoader 中，最终是委派给 **DexPathList** 处理的：

`libcore/dalvik/src/main/java/dalvik/system/DexPathList.java`
```java
public String findLibrary(String libraryName) {
    1、拼接 lib 前缀与.so 后缀
    String fileName = System.mapLibraryName(libraryName);
    2、遍历 nativeLibraryPathElements 路径
    for (NativeLibraryElement element : nativeLibraryPathElements) {
        3、搜索目标 so 库
        String path = element.findNativeLibrary(fileName);
        if (path != null) {
            return path;
        }
    }
    return null;
}
```

可以看到，`DexPathList#findLibrary(...)`主要分为 3 个步骤：

- 1、拼接 lib 前缀与.so 后缀
- 2、遍历`nativeLibraryPathElements`路径
- 3、搜索目标 so 库，如果存在，返回拼接后的绝对路径

其中`nativeLibraryPathElements`路径由两部分组成：

- 1、app 目录下的 so 库路径（`/data/app/[packagename]/lib/arm64`）
- 2、系统 so 库存储路径（`/system/lib64、/vendor/lib64`）





## java层总结
目前为止调用栈如下：
```java
System.load(libPath) 
	-> Runtime.load0(libPath) 
		-> nativeLoad(libPath) 
	
System.loadLibrary(libName) 
	-> Runtime.loadLibrary0(libNane) 
		-> ClassLoader#findLibrary(libName)-> DexPathList#findLibrary(libName) 
		-> nativeLoad(libPath)

```

流程图如下
![](assets/Pasted%20image%2020261128152109.png)
![](assets/Pasted%20image%2020261128155006.png)
图片来自：[NDK | 说说 so 库从加载到卸载的全过程在这篇文章里，我将带你建立对 so 库从加载进内存到卸载整个过程的理解。另 - 掘金](https://juejin.cn/post/6892793299427491854?f_link_type=f_linkinlinenote&flow_extra=eyJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowLCJkb2NfaWQiOiI5MTcyZGUzMjRmMmFkNjc5LTU2Y2U1ZGYzZWZlNTliN2UifQ%3D%3D#heading-0)






# ART Runtime 层
经过前面的分析，取到 so 库的绝对路径之后，最终是调用 native 方法`nativeLoad(...)`加载 so 库，相关源码如下：
## nativeLoad
`libcore/ojluni/src/main/java/java/lang/Runtime.java`
```java
private static native String nativeLoad(String filename, ClassLoader loader);
```

`libcore/ojluni/src/main/java/java/lang/Runtime.c`
```java
Runtime_nativeLoad(JNIEnv* env, jclass ignored, jstring javaFilename, jobject javaLoader) { 
    return JVM_NativeLoad(env, javaFilename, javaLoader); 
}
```

最终调用到：java_vm_ext.cc
`art/runtime/jni/java_vm_ext.cc`
简化代码：
```java
共享库列表
std::unique_ptr<Libraries> libraries_;

已简化
bool JavaVMExt::LoadNativeLibrary(JNIEnv* env,
                                  const std::string& path,
                                  jobject class_loader,
                                  std::string* error_msg) {
    SharedLibrary* library;
    Thread* self = Thread::Current();

    1、检查是否已经加载过
    library = libraries_->Get(path);

    2、已经加载过，跳过
    if (library != nullptr) {
        ...
        return true;
    }

    3、调用 dlopen 打开 so 库
    void* handle = dlopen(path,RTLD_NOW);

    4、创建共享库
    std::unique_ptr<SharedLibrary> new_library(
        new SharedLibrary(env,
                          self,
                          path,
                          handle,
                          needs_native_bridge,
                          关注点：共享库中持有 ClassLoader（卸载 so 库时用到）
                          class_loader,
                          class_loader_allocator));

    5、将共享库记录到 libraries_ 表中
    libraries_->Put(path, library);

    6、调用 so 库中的 JNI_OnLoad 方法
    void* sym = dlsym(library,"JNI_OnLoad");
    typedef int (*JNI_OnLoadFn)(JavaVM*, void*);
    JNI_OnLoadFn jni_on_load = reinterpret_cast<JNI_OnLoadFn>(sym);
    int version = (*jni_on_load)(this, nullptr);

    return true
}


```
上面的代码已经非常简化了，主要关注以下几点：

- 1、检查是否已经加载过（`libraries_`记录了已经加载过的 so 库）；
- 2、如果已经加载过，跳过；
- 3、调用`dlopen`打开 so 库；
- 4、创建共享库`SharedLibrary`，这个就是 so 库的内存表示，需要注意的是，SharedLibrary 和 ClassLoader 是有关联的（SharedLibrary 持有了 ClassLoader），这一点在卸载 so 库的时候会用到；
- 5、将共享库记录到`libraries_`表中；
- 6、调用 so 库中的`JNI_OnLoad`方法，返回值是`jint`类型，告诉虚拟机此 so 库使用的 JNI版本

  





# linker动态链接
承接上一步`nativeLoad`中调用的`dlopen`函数（关键的加载so到内存的过程）。
`dlopen`来自linker: `bionic/linker/linker.cpp`，其中相关的函数`dlsym`(查找符号)也同样重要。
下面一步步解析`dlopen`和其调用的函数
![](assets/Pasted%20image%2020261128165259.png)

## dlopen、do_dlopen
**`dlopen` 是对外标准 API（包装层）；`do_dlopen` 是 linker 内部真正干活的核心实现函数**
源码位置分别在：`bionic/linker/dlfcn.cpp` / `bionic/linker/linker.cpp`
```c
dlopen() → dlopen_ext() → do_dlopen()
android_dlopen_ext() → __loader_android_dlopen_ext → dlopen_ext → do_dlopen()
```

`dlopen`: 源码位置`bionic/libdl/libdl.cpp`
```c
void* dlopen(const char* filename, int flags) {
  ScopedPthreadMutexLocker locker(&gDlMutex);
  soinfo* result = do_dlopen(filename, flags);
  if (result == NULL) {
    __bionic_format_dlerror("dlopen failed", linker_get_error_buffer());
    return NULL;
  }
  return result;
}
```
可以看到`dlopen`确实是个对外api包装，实际逻辑转接到`do_dlopen`进行。


`do_dlopen`: 源码位置`bionic/linker/linker.cpp`
简化版代码
```c
soinfo* do_dlopen(const char* name, int flags, const android_dlextinfo* extinfo, const void* caller_addr) {
  // 校验加载标志
  if ((flags & ~(RTLD_NOW|RTLD_LAZY|RTLD_LOCAL|RTLD_GLOBAL|RTLD_NODELETE|RTLD_NOLOAD)) != 0) {
    DL_ERR("invalid flags to dlopen: %x", flags);
    return nullptr;
  }

  // 根据调用地址自动获取命名空间，extinfo可覆盖
  soinfo* caller = find_containing_library(caller_addr);
  android_namespace_t* ns = get_caller_namespace(caller);
  if (extinfo && (extinfo->flags & ANDROID_DLEXT_USE_NAMESPACE)) {
    ns = extinfo->library_namespace;
  }

  // 查找/加载库，依赖递归加载、mmap、重定位都在find_library
  soinfo* si = find_library(ns, name, flags, extinfo, caller);
  if (si != nullptr) {
    si->call_constructors(); // 执行ELF初始化
  }
  return si;
}
```
 关键要点
 
1. **`find_library` 才是真正做：搜索、缓存判断、ELF 映射、依赖加载、relocation** 的地方；`do_dlopen` 是它的上层调度外壳
2. **命名空间 namespace**：App、系统库、apex 隔离，是 Android linker 安全机制，`caller_addr` 用来自动归属；`ANDROID_DLEXT_USE_NAMESPACE` 可以手动指定
3. **`call_constructors()`**：ELF 原生初始化；**JNI_OnLoad 不属于 linker 的职责，是 ART 拿到 handle 之后自己 dlsym + 调用，具体在上面的nativeLoad中有体现**
4. 入参 `name` 二义性：
    - 绝对路径：直接打开该文件
    - soname：在当前 namespace 的搜索路径列表里查找



## find_library_internal
继续跟进`find_library`  -> `find_library_internal`（都在`bionic/linker/linker.cpp`中）
简化后的代码：
`find_library`
```c
static soinfo* find_library(const char* name) {
  soinfo* si = find_library_internal(name);
  if (si != NULL) {
    si->ref_count++;
  }
  return si;
}
```
`find_library_internal`
```c
static soinfo* find_library_internal(const char* name) {
  if (name == NULL) {
    return somain;
  }

  soinfo* si = find_loaded_library(name);
  if (si != NULL) {
    if (si->flags & FLAG_LINKED) {
      return si;
    }
    DL_ERR("OOPS: recursive link to \"%s\"", si->name);
    return NULL;
  }

  TRACE("[ '%s' has not been loaded yet.  Locating...]", name);
  si = load_library(name);
  if (si == NULL) {
    return NULL;
  }

  // At this point we know that whatever is loaded @ base is a valid ELF
  // shared library whose segments are properly mapped in.
  TRACE("[ init_library base=0x%08x sz=0x%08x name='%s' ]",
        si->base, si->size, si->name);

  if (!soinfo_link_image(si)) {
    munmap(reinterpret_cast<void*>(si->base), si->size);
    soinfo_free(si);
    return NULL;
  }

  return si;
}
```

find_library_internal 首先通过 find_loaded_library_by_name 函数判断目标 SO 是否已经加载，如果已经加载则直接返回对应的soinfo指针，没有加载的话则调用 load_library 继续加载流程，下面看 load_library 函数。


## load_library

```c
static soinfo* load_library(const char* name, int dlflags, const Android_dlextinfo* extinfo) {
    int fd = -1;
    ...
    // Open the file.
    fd = open_library(name);                // 打开 SO 文件，获得文件描述符 fd
 
    ElfReader elf_reader(name, fd);         // 创建 ElfReader 对象
    ...
    // Read the ELF header and load the segments.
    if (!elf_reader.Load(extinfo)) {        // 使用 ElfReader 的 Load 方法，完成 SO 装载
        return NULL;
    }
 
    soinfo* si = soinfo_alloc(SEARCH_NAME(name), &file_stat);  // 为 SO 分配新的 soinfo 结构
    if (si == NULL) {
        return NULL;
    }
    si->base = elf_reader.load_start();  // 根据装载结果，更新 soinfo 的成员变量
    si->size = elf_reader.load_size();
    si->load_bias = elf_reader.load_bias();
    si->phnum = elf_reader.phdr_count();
    si->phdr = elf_reader.loaded_phdr();
    ...
    if (!soinfo_link_image(si, extinfo)) {  // 调用 soinfo_link_image 完成 SO 的链接过程
      soinfo_free(si);
      return NULL;
    }
    return si;
}
```
这个就是最主要的函数了

- 装载，通过ElfReader对象的load方法将SO文件装载到内存
- 分配soinfo，调用soinfo_alloc函数为so分配新的soinfo结果，并且按照装载结果更新到成员变量
- 调用soinfo_link_image完成so的装载
**总的来说，步骤就是先检测so是否加载，再映射（根据elf格式）把so的各段映射到内存中，再创建soinfo实例，再加载依赖库，重定位和符号解析，最后就是初始化函数调用 （.init_array / __init）**

**​** 
soinfo结构体是加载so文件时非常重要的一个结构体，核心作用是描述并管理一个已加载的共享库（.so）的各种信息
```c
//typedef struct soinfo
size_t plt_rela_count; //typedef struct soinfo
{
    soinfo* next; //指向下一个soinfo结构体的指针
    char* soname; //so文件的文件名
    char* filename; //共享库的路径
    void* base; //so文件加载到内存后的基地址
    size_t size; //so文件的大小
    ElfW(Sym)* symtab; //指向符号表的指针，符号表中包含了函数，变量的等
    const char* strtab; //指向字符串表的部分，储存符号名称
    size_t symtab_size; //符号表大小，linker用它来遍历符号表
    unitptr_t* plt_got; //指向全局偏移表（GOT）或者过程链接表（PLT）的指针
    ElfW(Rela)* plt_rela; //指向重定位表（或重定位表条目）的指针。
    size_t plt_rela_count; //PLT 重定位条目的数量
    unsigned int flags; //标记so库的状态，是否已经完成初始化，库是否可执行
    soinfo* linked_list; //指向另一个soinfo结构体的指针，可以连接多个库
    ElfW(Dyn)* dynamic; //指向elf文件的动态段，包含了so文件的动态信息，哈希表，字符串表，重定位表等
    uintptr_t load_bias; //so文件加载的偏移量，帮助linker确定so文件的实际位置
}
```
​


## CallConstructors

在编译 SO 时，可以通过链接选项`-init`或是给函数添加属性`**__attribute__((constructor))**`来指定 SO 的初始化函数，这些初始化函数在 SO 装载链接后便会被调用，再之后才会将 SO 的 soinfo 指针返回给 dl_open 的调用者。SO 层面的保护手段，有两个介入点, 一个是 jni_onload, 另一个就是初始化函数，比如反调试、脱壳等，逆向分析时经常需要动态调试分析这些初始化函数

**​**  
**前面说了在完成so的装载之后，返回刚刚加载的so的info，在将soinfo返回到其他模块使用之前，最后还要调用soinfo的成员函数**CallConstructors
```c
void soinfo::CallConstructors() {
  //如果已经调用过，则直接返回
  if (constructors_called) {
    return;
  }
  // 调用依赖 SO 的 Constructors 函数
  get_children().for_each([] (soinfo* si) {
    si->CallConstructors();
  });
  // 调用 init_func
  CallFunction("DT_INIT", init_func);
  // 调用 init_array 中的函数
  CallArray("DT_INIT_ARRAY", init_array, init_array_count, false);
}
```


## init/init_array
 init 和 init_array函数
这两个函数是so文件在被加载或者卸载时自动执行的函数，用于初始化的操作，其中init函数优先于init_array函数。作为so层加载很早的函数，可以通过实现hook他来绕过一些关键的检测点





# 卸载so库

JDK 没有提供直接卸载 so 库的方法，而是 **在ClassLoader 卸载时跟随卸载**，具体触发的地方在虚拟机堆执行垃圾回收的源码：

```java
collector::GcType Heap::CollectGarbageInternal(collector::GcType gc_type,
                                               GcCause gc_cause,
                                               bool clear_soft_references) {
    ...
    soa.Vm()->UnloadNativeLibraries();
}
```
这里我们只关注与共享库有关的代码，最终调用到：java_vm_ext.cc
```java
void UnloadNativeLibraries(){
    1、遍历共享库列表 libraries_
    for (auto it = libraries_.begin(); it != libraries_.end(); ) {
        SharedLibrary* const library = it->second;
        
        2、检查关联的 ClassLoader 是否卸载（unload）
        const jweak class_loader = library->GetClassLoader();
        if (class_loader != nullptr && self->IsJWeakCleared(class_loader)) {
        
            3、记录需要卸载的共享库
            unload_libraries.push_back(library);
            it = libraries_.erase(it);
        } else {
            ++it;
        }
    }
    4、遍历需要卸载的共享库，执行 JNI_OnUnloadFn()
    typedef void (*JNI_OnUnloadFn)(JavaVM*, void*);
    for (auto library : unload_libraries) {
        void* const sym = dlsym(library, "JNI_OnUnload")
        JNI_OnUnloadFn jni_on_unload = reinterpret_cast<JNI_OnUnloadFn>(sym);
        jni_on_unload(self->GetJniEnv()->GetVm(), nullptr);
        
        5、回收内存
        delete library;
    }
}
```
上面的代码已经非常简化了，主要关注以下几点：

1、遍历共享库列表libraries_
2、检查关联的 ClassLoader 是否卸载（unload）
3、记录需要卸载的共享库
4、遍历需要卸载的共享库，执行JNI_OnUnload()，返回值是void
5、回收内存




# 参考和学习文章
[NDK | 说说 so 库从加载到卸载的全过程在这篇文章里，我将带你建立对 so 库从加载进内存到卸载整个过程的理解。另 - 掘金](https://juejin.cn/post/6892793299427491854?f_link_type=f_linkinlinenote&flow_extra=eyJpbmxpbmVfZGlzcGxheV9wb3NpdGlvbiI6MCwiZG9jX3Bvc2l0aW9uIjowLCJkb2NfaWQiOiI5MTcyZGUzMjRmMmFkNjc5LTU2Y2U1ZGYzZWZlNTliN2UifQ%3D%3D#heading-0)
[so加载详细流程解析 · 先知社区](https://xz.aliyun.com/news/18243)
[[总结]app启动流程和so加载流程-Android安全-看雪安全社区｜专业技术交流与安全研究论坛](https://bbs.kanxue.com/thread-286564-1.htm)

