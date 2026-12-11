---
title: frida在native层hook
published: 2026-08-25
description: frida在native层hook
image: ./cover.jpg
tags: [frida]
category: frida
draft: false
---





# frida native层重要API函数


## NativePointer
`NativePointer` 是 Frida 在 Native 层进行一切操作的**基石**。它是对一个 **64 位整数值**的封装，这个值既可以是一个内存地址（如 `0x7a8b004a90`），也可以是一个普通的整数（如函数的 `int` 参数）。`Interceptor.attach` 回调中的 `args` 和 `retval`，以及 `Module.findExportByName` 等 API 的返回值，本质上都是 `NativePointer`。

### 创建NativePointer
有几种主要方式可以获得一个 `NativePointer` 对象：
```js
// 方式一：构造函数（显式）
var p1 = new NativePointer("0x7a8b004a90"); 
// NativePointer解析过程: 字符串 → 解析十六进制 → 等价NativePointer(0x7a8b000000)

var p11 = new NativePointer(0x7a8b000000);
// NativePointer解析过程: 数字  → NativePointer(0x7a8b000000)

var p2 = new NativePointer(42);              // 从整数
// NativePointer解析过程: 数字  → NativePointer(0x2a)

var p3 = new NativePointer("0");            // 空指针
// NativePointer解析过程: 数字  -> NativePointer(0) 等价于空指针


// 方式二：ptr() 简写（最常用）
var p4 = ptr("0x7a8b004a90");
var p5 = ptr(42);

// 方式三：NULL 常量（等同于 ptr(0)）
var p6 = NULL;

// 方式四：从其他 Frida API 自动获取（最常见来源）
var openAddr = Module.findExportByName("libc.so", "open");   // 返回 NativePointer
var baseAddr = Process.findModuleByName("libnative.so").base; // 返回 NativePointer

```
无论传入何种形式，`NativePointer` 内部都会将其规范为 64 位整数表示。


### 地址用字符串传入的原因
既然 `ptr()` 支持数字，为什么示例里写成字符串 `"0x7a8b000000"`？
 因为 JS 的 `Number` 精度不够表示 64 位地址

JavaScript 的 `number` 是 **IEEE 754 双精度浮点**，只能**精确表示 ≤ 2⁵³** 的整数（约 9 千万亿）。而现代 64 位系统的地址可能超过 2⁵³，直接用数字字面量会**丢精度**：

```js
0x7a8b000000;              // 525670567936，这个值其实没超 2^53，能用
0xdeadbeefdeadbeef;        // ❌ 超过 2^53，精度丢失！
// 实际存储成 1.6061654425152324e+19 之类，低位被抹掉
```

用**字符串**传给 `ptr()`，可以**绕过 JS 数字精度限制**——`ptr()` 内部会用 `uint64` 精确解析，不经过 `number`：

```js
ptr("0xdeadbeefdeadbeef");   // ✅ 精确表示完整 64 位地址
ptr(0xdeadbeefdeadbeef);     // ⚠️ 先被 JS 转成不精确的 number，再解析 → 可能出错
```

**约定俗成**：Frida 社区、官方文档、示例代码里，**地址一律用十六进制字符串**，就是为了规避精度问题，也让代码更直观（一眼看出这是地址）。


### 算术与位运算：地址计算的核心
`NativePointer` 支持完整的地址算术，所有运算都**返回一个新的 `NativePointer`**，原对象不变。这是计算偏移、遍历数组、访问结构体字段的基础。
```js
var base = ptr("0x7a8b000000");

// 加法：计算偏移后的地址
var func = base.add(0x1A3C);          // → 0x7a8b001a3c

// 减法：计算两个地址的距离
var distance = func.sub(base);        // → 0x1A3C

// 按位与：地址对齐（如 4KB 页对齐）
var pageBase = ptr("0x7a8b001a3f").and(ptr("0xFFFFFFFFFFFFF000")); // → 0x7a8b001000

// 按位或 / 异或
var combined = ptr("0x100").or(ptr("0x0F"));   // → 0x10F
var flipped  = ptr("0xFF").xor(ptr("0x0F"));   // → 0xF0

// 移位
var pageIndex = ptr("0x7a8b001000").shr(12);   // → 0x7a8b001

// 按位取反
var mask = ptr(4095).not(); // → 0xFFFFFFFFFFFFF000
```
**关键特性**：`add / sub / and / or / xor / shr / shl / not` 全部在 Frida 内部以 **64 位整数**运算，不经过 JavaScript 的 `Number` 类型。因此，**即使地址超过 `2^53`，也不会丢失精度**。只有当你显式调用 `toInt32()`、`toUInt32()` 或 `Number()` 时，值才会落入 JavaScript `Number` 的精度范围。


### 比较与空指针判断
```js
var addr = ptr("0x7a8b001a3c");

addr.isNull();                              // false — 是否为 NULL
addr.equals(ptr("0x7a8b001a3c"));           // true  — 地址是否相等
addr.compare(ptr("0x7a8b002000"));          // -1   — 小于返回负数，相等返回 0，大于返回正数
```
`isNull()` 是判断指针是否有效的便捷方式，在检查 `Module.findExportByName` 等可能返回 `NULL` 的 API 结果时非常常用。


### 类型转换：与 JavaScript 数值空间交互
当你需要将 `NativePointer` 的值传入 JavaScript 逻辑（如比较大小、作为数组索引）时，需要显式转换：
```js
var p = ptr("0x7FFFFFFF");

p.toInt32();    //  2147483647 （有符号 32 位）
p.toUInt32();   //  2147483647 （无符号 32 位）
p.toString();   // "0x7fffffff" （十六进制字符串）
Number(p);      //  2147483647 （JavaScript Number，注意 >2^53 时丢精度）
```
对于 64 位有符号/无符号整数，`readS64()` / `readU64()` 返回的是 Frida 的 `Int64` / `UInt64` 对象，而非普通数字，以避免精度损失。

### 内存读写: NativePointer 实例方法
自 Frida 14 起，官方推荐使用 `NativePointer` 的**实例方法**进行内存读写，而非旧的 `Memory.readXxx(addr)` 静态方法。实例方法支持**链式调用**，在遍历结构体时尤其自然。

所有 `read*` 和 `write*` 方法都接受一个**可选的 `offset` 参数**，表示相对于当前指针的字节偏移。

#### 整数读写
```js
var p = ptr("0x1000");

// 8 位
p.readS8(offset?);   p.writeS8(value, offset?);
p.readU8(offset?);   p.writeU8(value, offset?);

// 16 位
p.readS16(offset?);  p.writeS16(value, offset?);
p.readU16(offset?);  p.writeU16(value, offset?);

// 32 位
p.readS32(offset?);  p.writeS32(value, offset?);
p.readU32(offset?);  p.writeU32(value, offset?);

// 64 位（返回 Int64 / UInt64 对象）
p.readS64(offset?);  p.writeS64(value, offset?);
p.readU64(offset?);  p.writeU64(value, offset?);
```
#### 浮点数读写

```javascript
p.readFloat(offset?);   p.writeFloat(value, offset?);
p.readDouble(offset?);  p.writeDouble(value, offset?);
```

#### 指针读写

```javascript
// 从当前地址读取一个指针值，返回新的 NativePointer
var nextPtr = p.readPointer(offset?);
// 将一个指针值写入当前地址
p.writePointer(value, offset?); // value 可以是 NativePointer 或数字

```
`readPointer()` 在解引用多级指针（如 `char**` 或链表节点）时必不可少。

#### 字符串读写

```javascript
// 读取
var utf8Str  = p.readUtf8String(maxLen?);    // 读取 UTF-8 字符串，直到 NULL 或 maxLen
var cStr     = p.readCString(maxLen?);       // 读取 C 风格字符串（ANSI）
var utf16Str = p.readUtf16String(maxLen?);   // 读取 UTF-16 字符串
// 写入（⚠️ 必须确保目标内存可写且足够大）
p.writeUtf8String(value);                     // 写入 UTF-8 字符串（含 NULL 终止符）
```

**写入字符串的陷阱**：`writeUtf8String` 会直接覆写目标地址处的内存。如果目标地址位于只读段（如 `.rodata`），或者新字符串比原缓冲区更长，会导致**进程崩溃或内存损坏**。安全做法是先用 `Memory.allocUtf8String()` 分配新内存，再替换指针，而非直接覆写原内存。

#### 字节数组读写

```js
// 读取指定长度的字节，返回 ArrayBuffer
var buf = p.readByteArray(length);
// 写入字节数组（接受 ArrayBuffer、Uint8Array 或普通数组）
p.writeByteArray([0x1F, 0x20, 0x03, 0xD5]);   // 例如写入 ARM64 NOP 指令
p.writeByteArray(byteArrayFromSomewhere, offset?);
```

这在 **内存 Patch** 场景中直接使用，例如修改指令字节时，常配合 `Memory.protect` 先修改页面保护属性。



### hexdump()
`hexdump()` 是 Frida 提供的一个便捷的全局函数，用于将内存或 `ArrayBuffer` 中的原始字节数据，格式化为人类可读的“十六进制 + ASCII”视图。它的作用类似于 Unix 命令行中的 `hexdump -C`，是逆向分析中查看未知数据结构、验证内存修改结果或快速定位加密缓冲区的最直接工具。
#### 函数签名与参数

根据 Frida 的类型定义，其完整签名如下：

```ts
declare function hexdump(
    target: ArrayBuffer | NativePointerValue,
    options?: HexdumpOptions
): string;
```

它接收两个参数，并**返回一个字符串**（而非直接打印），这意味着你可以将其赋值给变量、做进一步处理，或通过 `console.log()` 输出。

#### `target` (必需)

要转储的数据源。支持两种类型：

- **`NativePointer`**：这是最常用的形式。可以直接传入一个地址，Frida 会从该地址开始读取内存。
    
- **`ArrayBuffer`**：如果你已经通过 `Memory.readByteArray()` 或 `NativePointer.readByteArray()` 获取了原始字节缓冲区，可以直接传入。
    

#### `options` (可选)

一个配置对象，用于控制输出的细节。所有字段都是可选的，其含义与默认值如下：

|选项|类型|默认值|说明|
|---|---|---|---|
|**`address`**|`NativePointer`|`target` 的地址（如果是 `NativePointer`）或 `0`|**显示的基地址**。当你转储的是一个相对偏移的数据（如 `ArrayBuffer`）时，可以用此选项在输出中模拟一个逻辑地址。|
|**`offset`**|`number`|`0`|**从 `target` 的哪个字节开始转储**。用于跳过数据头部，直接查看感兴趣的部分。|
|**`length`**|`number`|未指定时，默认转储 **256 字节**|**限制转储的最大字节数**。这是控制输出量的关键选项。|
|**`header`**|`boolean`|`true`|是否在输出顶部包含一行标题（如 `0 1 2 ...`）。|
|**`ansi`**|`boolean`|`false`|是否使用 ANSI 转义码为输出着色，以提升可读性。在支持颜色的终端中效果更好。|

### 输出格式解析

`hexdump()` 的输出遵循经典的 `hexdump -C` 三列布局。每行通常包含 16 个字节，结构如下：


```text
00000000  48 65 6c 6c 6f 2c 20 46  72 69 64 61 21 00 00 00  |Hello, Frida!...|
```

- **第一列（地址偏移）**：8 位（或更多）十六进制数，表示当前行起始字节的地址。地址会基于 `options.address` 或 `target` 的实际地址计算。
    
- **第二列（十六进制字节）**：以空格分隔的十六进制字节对。中间（第 8 字节后）有一个额外的空格作为视觉分隔，便于快速定位。
    
- **第三列（ASCII 表示）**：用 `|` 包裹。可打印字符（`0x20` ~ `0x7e`）会直接显示，不可打印字符则显示为 `.`。这是快速识别字符串的“肉眼扫描”栏。






## Process
`Process` 是 Frida 在脚本中与目标进程进行整体交互的顶层入口。它提供的是进程级的元信息与全局视图。

### 核心属性
`Process` 上有一组只读属性，在脚本初始化阶段就应确认，它们直接决定后续地址计算、内存操作和脚本可移植性。

|属性|类型|含义与使用要点|
|---|---|---|
|**`Process.id`**|`number`|当前目标进程的 PID|
|**`Process.arch`**|`string`|CPU 架构：`"ia32"`、`"x64"`、`"arm"`、`"arm64"`|
|**`Process.platform`**|`string`|操作系统：`"windows"`、`"darwin"`、`"linux"`、`"qnx"`|
|**`Process.pageSize`**|`number`|虚拟内存页大小，通常 `4096`，但 **16 KB 页的新设备上为 `16384`**，不可硬编码|
|**`Process.pointerSize`**|`number`|指针宽度：`4`（32 位）或 `8`（64 位），**必须动态检查，不可假设**|
|**`Process.codeSigningPolicy`**|`string`|代码签名策略，Android 上通常为 `"optional"`|
|**`Process.isDebuggerAttached()`**|`boolean`|当前是否有调试器附加，**是方法，不是属性**|

`pageSize` 和 `pointerSize` 是最容易被硬编码的两个值。在 64 位 Android 上假设 `pointerSize = 8` 通常安全，但在分析 32 位兼容进程或新兴的 16 KB 页设备时，硬编码会直接导致偏移计算错误。


### 模块查询与枚举
`Process` 提供了一组围绕“模块”的查询方法，它们是后续调用 `Module` 实例方法（如 `findExportByName`）的前提。**`Process` 负责“找到模块”，`Module` 实例负责“在模块内找符号”**，这个分工在 Frida 17 之后更加明确。

#### 枚举所有模块：`enumerateModules()`
返回当前进程中所有已加载模块的 `Module[]` 数组。
```js
Process.enumerateModules().forEach(mod => {
    console.log(`${mod.name} @ ${mod.base} (size=${mod.size})`);
});
```

#### 按名称查找：`findModuleByName` /`getModuleByName`
这是 `Process` 中最常用的一对方法，二者的**唯一区别在于模块不存在时的行为**：

- **`findModuleByName(name)`**：找不到时返回 `null`，**不抛异常**。
    
- **`getModuleByName(name)`**：找不到时**直接抛异常**，脚本会在此中断。
    

```js
// 不确定模块是否存在时，用 find
const libc = Process.findModuleByName("libc.so");
if (libc !== null) {
    const openAddr = libc.findExportByName("open");
}
// 模块必然存在、缺失即是致命错误时，用 get
const nativeLib = Process.getModuleByName("libnative.so");
const base = nativeLib.base;   // 模块不存在时脚本在此终止，而非静默使用 null
```

**推荐原则**：绝大多数场景下**优先使用 `find*`**。用 `get*` 的前提是你已经通过其他手段确认模块存在，否则一个意外的 `TypeError` 会让整个 Hook 脚本失效。


#### 按地址反查模块：`findModuleByAddress` / `getModuleByAddress`
当你手头有一个 `NativePointer`，想知道它落在哪个模块的地址范围内时，使用这对方法。返回的是该模块的 `Module` 实例，语义与按名称查找一致（`find` 返回 `null`，`get` 抛异常）。

```javascript
function whereIs(p) {
    const mod = Process.findModuleByAddress(ptr(p));
    if (mod) {
        return `${mod.name}!+0x${ptr(p).sub(mod.base).toString(16)}`;
    }
    return "[unmapped]";
}
console.log(whereIs("0x7f8a2c1000"));
```

这是分析“这个神秘指针属于哪个库”的快捷手段，也是 `Module` 层面偏移计算的反向操作。


### 内存范围：地址空间视图

模块只覆盖了进程中**有文件映射的代码库**，而 `Process.enumerateRanges` 和 `findRangeByAddress` 提供的是**完整内存映射视图**，包括匿名映射、堆、栈等非模块区域。

#### `enumerateRanges(protection | specifier)`

枚举满足指定保护属性的内存范围。

**`protection` 字符串**使用三个位置表示 `rwx`，含义是 **“至少具备这些权限”**：

- `"r--"`：可读即可，不要求可写或可执行
    
- `"rw-"`：至少可读可写
    
- `"r-x"`：至少可读可执行（常用于定位代码段）
    
- `"---"`：所有范围，不做权限过滤
    

也可以传入 **`specifier` 对象**，同时控制权限过滤和相邻同权限范围的合并行为：

```js
const ranges = Process.enumerateRanges({
    protection: "rw-",
    coalesce: true   // 将相邻的同权限范围合并为较大的块
});
```

每个返回的 `RangeDetails` 至少包含：

- **`base`**：`NativePointer`，范围起始地址
    
- **`size`**：字节数
    
- **`protection`**：权限字符串
    
- **`file`**：可选对象，包含 `path`、`offset`、`size`，表示该范围来自文件映射
    

`coalesce` 的行为在不同调用路径下可能存在细微差异（例如通过 `Process.enumerateRanges` 与通过模块实例调用时默认行为不完全一致），需要合并范围时**显式传入 `specifier` 对象**比依赖默认值更可靠。

#### `enumerateMallocRanges()`

专门枚举由 **glibc 风格分配器**管理的堆内存块。当关注 `malloc`/`free` 产生的内存区域而非所有可写映射时，它比 `enumerateRanges("rw-")` 更精确。

#### 按地址查找范围：`findRangeByAddress` / `getRangeByAddress`

给定一个地址，返回包含它的 `RangeDetails`。`find` 返回 `null`，`get` 抛异常。在需要确认“这个地址是否可写”“它属于哪个文件映射或匿名段”时非常直接：

```js
const r = Process.findRangeByAddress(ptr("0x7f8a2c1000"));
if (r) {
    console.log(`protection=${r.protection}, file=${r.file ? r.file.path : "[anon]"}`);
}

```


### 线程操作
#### `enumerateThreads()`

返回进程中所有线程的数组。每个线程对象包含：

- **`id`**：系统级线程 ID
    
- **`name`**：线程名称（可能为空或平台相关）
    
- **`state`**：`"running"`、`"stopped"`、`"waiting"`、`"uninterruptible"`、`"halted"` 等
    
- **`context`**：该线程**保存的寄存器上下文**，包含 `pc`、`sp` 等字段
    

`context` 是 `enumerateThreads` 最有价值的部分之一。它允许你在不暂停进程的情况下，对每个线程做**快照式分析**，例如获取每个线程的回溯：

```js
Process.enumerateThreads().forEach(t => {
    console.log(`--- tid=${t.id} (${t.name}) state=${t.state}`);
    Thread.backtrace(t.context, Backtracer.ACCURATE)
        .map(DebugSymbol.fromAddress)
        .forEach(sym => console.log("  " + sym));
});
```

注意：`enumerateThreads` 返回的线程列表是**枚举时刻的快照**。线程可能在枚举与后续操作之间退出或新建，长时间遍历大量线程时需要考虑这种竞态。

#### `getCurrentThreadId()`

返回**当前执行 Frida 脚本的线程**的系统级 ID。当你需要在 `Interceptor` 回调或 `Stalker.follow` 中确认“我现在在哪个线程上”时，它是直接答案。与 `enumerateThreads` 不同，它不枚举所有线程，开销极低。



### 异常处理

`Process.setExceptionHandler(callback)` 安装一个**进程级的 Native 异常捕获器**。回调会在原进程的异常处理链之前被调用，给你一个用 JavaScript 观察甚至干预崩溃的机会。

回调接收一个 `details` 对象，关键字段包括：

- **`type`**：异常类型，如 `"access-violation"`、`"illegal-instruction"`、`"breakpoint"`、`"stack-overflow"`、`"arithmetic"` 等
    
- **`address`**：发生异常的指令地址
    
- **`memory`**：仅对访问违例类异常有意义，包含 `operation`（`"read"`/`"write"`/`"execute"`）和 `address`（被访问的内存地址）
    
- **`context`**：发生异常时的寄存器上下文
    


```js
Process.setExceptionHandler(details => {
    console.log(`[crash] type=${details.type} at ${details.address}`);
    if (details.memory) {
        console.log(`  memory ${details.memory.operation} @ ${details.memory.address}`);
    }
    return false;   // false 表示不吞掉异常，继续交给原进程处理链
});
```

返回 `true` 可以**吞掉异常并恢复执行**，但这是一种高危操作：恢复后的寄存器状态和内存状态可能已经处于不一致状态。仅在明确知道异常原因并手工修复了必要状态时才返回 `true`。


---

Process总结:`id`/`arch`/`pointerSize` 定义了坐标系的基本单位，`enumerateModules`/`findModuleByName`/`findModuleByAddress` 负责在代码库维度定位地址，`enumerateRanges`/`findRangeByAddress` 把视野扩展到全部内存映射，`enumerateThreads`/`getCurrentThreadId` 回答并发性问题，`setExceptionHandler` 则提供了最后的崩溃观测点。在 Frida 17 的重组之后，`Process` 在“模块定位”这一环节中的前置作用变得更加关键，掌握它的全局视图能力，是写出稳定、可移植 Frida 脚本的基础。





## Module
`Module` 负责在 Frida 中回答一个基础问题：**目标进程里有哪些代码模块（共享库、可执行体、框架），它们各自在哪里，里面有什么符号**。你从 `Process.enumerateModules()` 或 `Module.load()` 拿到的，是一个 `Module` 实例；而 `Module` 命名空间本身，则承载着全局查找、加载等静态操作。

理解 `Module` 的关键在于区分 **实例**（代表一个已加载的具体模块）与 **静态方法**（作用于整个进程的查找与加载）。同时，Frida 17 对 `Module` 的静态 API 做了破坏性重组，迁移意识直接影响脚本能否跑起来。

### 实例属性：模块的四个坐标

任何 `Module` 实例都携带四个只读属性，它们共同定位一个模块在进程地址空间中的位置与文件来源。[](https://rada.re/doc/frida/classes/Module.html#ensureInitialized)

| 属性         | 类型              | 含义                                                                        |
| ---------- | --------------- | ------------------------------------------------------------------------- |
| **`name`** | `string`        | 模块的规范名称，通常是文件名（如 `libnative.so`、`libc.so`），不包含路径                          |
| **`base`** | `NativePointer` | 模块映射到内存的起始地址，所有基于该模块的偏移计算都以此为锚点                                           |
| **`size`** | `number`        | 模块在内存中占用的字节数                                                              |
| **`path`** | `string`        | 模块在文件系统中的完整路径，可能因平台而异（Android 上常见 `/data/app/.../lib/arm64/libnative.so`） |

```javascript
const mod = Process.findModuleByName("libnative.so");
if (mod !== null) {
    console.log(mod.name);   // "libnative.so"
    console.log(mod.base);   // NativePointer，如 0x7a8b000000
    console.log(mod.size);   // 例如 0x1A000
    console.log(mod.path);   // "/data/app/.../lib/arm64/libnative.so"
}
```

这四个属性是后续所有“模块内偏移”计算的基础。例如，已知某函数在 `libnative.so` 内的文件偏移为 `0x1A3C`，其运行时地址就是 `mod.base.add(0x1A3C)`。


### 实例方法：在模块内部进行查找与枚举
实例方法作用于**当前这一个模块**，不会波及其他已加载的库。

#### 导出查找：findExportByName()/getExportByName()
`findExportByName` 与 `getExportByName`
这两个方法在实例上的语义是“在这个模块的 `.dynsym` 表中查找指定名称的导出”。
```js
const mod = Process.getModuleByName("libc.so");

// findExportByName：找不到返回 null，不抛异常
const openAddr = mod.findExportByName("open");
if (openAddr !== null) {
    console.log("open @", openAddr);
}

// getExportByName：找不到直接抛异常，适合“必须存在”的场景
const mallocAddr = mod.getExportByName("malloc");
```
**关键细节**：`findExportByName` / `getExportByName` 搜索的是 **`.dynsym`（动态符号表）**，而非 `.symtab`（静态符号表）。这意味着一个被 `strip` 过的库，只要其导出仍然保留在 `.dynsym` 中，依然可以通过名称找到；但仅供内部调用、未导出的函数，不会出现在这里。如果需要在 `.dynsym` 之外找符号，需要改用 `enumerateSymbols()`。


#### 枚举导出：`enumerateExports()`
返回该模块所有导出的详情数组。每个元素是一个 `ModuleExportDetails`，至少包含：

- **`type`**：导出类型（`"function"` 或 `"variable"`）
    
- **`name`**：导出名称
    
- **`address`**：该导出在内存中的绝对 `NativePointer`
```js
mod.enumerateExports().forEach(exp => {
    if (exp.type === "function") {
        console.log(`${exp.name} @ ${exp.address}`);
    }
});
```
当不确定导出函数的精确名称时，结合字符串过滤是最实用的做法：
```js
var mod = Process.findModuleByName("libcrypto.so");
mod.enumerateExports().forEach(value =>{
	if (value.name.includes("crypt")){
		console.log(`${value.name}: 0x${(value.address - mod.base).toString(16)}`);
	}
})
```

#### 枚举导入：`enumerateImports()`
导入表反映的是这个模块**依赖了外部哪些符号**。每个 `ModuleImportDetails` 包含 `type`、`name`、`module`（来源模块名）以及 `address`（该导入在 GOT/PLT 解析后的地址）等信息。这对于分析模块的依赖关系、定位外部函数调用链很有价值。

#### 枚举符号：`enumerateSymbols()`
与 `enumerateExports` 不同，`enumerateSymbols()` 枚举的是该模块的**完整符号表**，包括未导出的内部符号（前提是符号信息未被剥离）。返回的 `ModuleSymbolDetails` 同样包含 `name`、`address`、`type` 等字段。当 `findExportByName` 因为目标不是导出符号而失效时，`enumerateSymbols()` 是下一层查找手段。

#### 枚举内存范围：`enumerateRanges(protection)`
返回该模块在内存中占用的各个 `RangeDetails` 段，`protection` 参数用于按保护属性过滤（如 `"r-x"` 只返回可执行段，`"rw-"` 只返回可写数据段）。这在需要定位模块的代码段或数据段边界时使用。

### Frida 17 对静态 API 的重组

Frida 17 移除了 `Module` 上一批“以模块名为参数”的静态方法，并将它们按语义拆分到 **实例方法** 和 **新的静态全局查找方法** 中。这是 Module API 最需要留意的版本断层。

#### 被移除的静态方法（Frida 17 中不再存在）

以下方法在 Frida 17 中已被**完全移除**，调用会得到 `TypeError: not a function`：

- `Module.findBaseAddress(name)`
    
- `Module.getBaseAddress(name)`
    
- `Module.findExportByName(moduleName, exportName)`
    
- `Module.getExportByName(moduleName, exportName)`
    
- `Module.findSymbolByName(moduleName, symbolName)`
    
- `Module.getSymbolByName(moduleName, symbolName)`
    
- `Module.ensureInitialized(name)`（部分资料列为移除，需以实际版本为准）
    

#### 迁移路径
**路径一：先拿到模块实例，再调用实例方法。**
```js
// 旧版（Frida 16 及更早）
const addr = Module.findExportByName("libc.so", "open");

// 新版（Frida 17+）
const addr = Process.getModuleByName("libc.so").findExportByName("open");
// 或
const addr = Process.getModuleByName("libc.so").getExportByName("open");
```
基地址同理：
```js
// 旧版
const base = Module.findBaseAddress("libnative.so");

// 新版
const base = Process.findModuleByName("libnative.so")?.base;
// 或确定模块存在时
const base = Process.getModuleByName("libnative.so").base;
```

**路径二：使用新的全局查找静态方法。**
当 `moduleName` 原本是 `null`（即跨模块全局搜索）时，Frida 17 提供了专门的显式命名方法：
```js
// 旧版：Module.findExportByName(null, "open")
// 新版：
const openAddr = Module.findGlobalExportByName("open");   // 找不到返回 null
// 旧版：Module.getExportByName(null, "open")
// 新版：
const openAddr = Module.getGlobalExportByName("open");    // 找不到抛异常
```

命名规律是：**`find` 返回 `null`，`get` 抛异常**；**带 `Global` 的是跨模块搜索，不带 `Global` 的静态导出方法在 17 中已不存在**。

### 模块加载

`Module.load(path)` 接受一个文件系统路径，将指定的共享库加载进目标进程，并返回加载后的 `Module` 实例。如果目标已经加载，行为取决于平台（通常会返回已有的模块句柄，而不会重复映射）。

```js
const mod = Module.load("/data/local/tmp/helper.so");
const initAddr = mod.getExportByName("helper_init");
```

这是注入自定义 SO 或在运行时按需加载依赖库的标准入口。与之相对，**没有** `Module.unload()` 这样的公开 API——卸载模块涉及复杂的引用计数与析构安全问题，Frida 未将其暴露为常规操作。


### 底层机制与常见陷阱

**导出查找只触及 `.dynsym`。** `findExportByName` / `enumerateExports` 面对的是动态链接器可见的导出符号。一个函数如果在编译时未标记为导出（或位于可执行文件的内部符号表中），它们找不到它。遇到“明明有这个名字却搜不到”的情况，第一步是改用 `enumerateSymbols()`，第二步是用 `base.add(offset)` 直接按偏移访问。

**`Process` 与 `Module` 的分工。** `Process.enumerateModules()` 和 `Process.findModuleByName` / `getModuleByName` 负责“在进程的模块列表中定位一个模块”；`Module` 实例方法负责“在这个模块内部找符号”。静态的 `Module.findGlobalExportByName` 是一个特例，它绕过模块定位、直接在全局导出命名空间中搜索，代价是可能更慢，且结果可能来自你意料之外的库。

**“找不到”与“抛异常”的选择。** 不确定符号是否存在时用 `find*`；当你依赖某个符号必然存在、希望缺失时立即失败而不是静默拿到 `null` 时，用 `get*`。把 `getExportByName` 用在可能不存在的符号上，会让脚本因为一个未捕获异常而整个中断。

**枚举结果的字段并不完全统一。** `enumerateExports()` 返回的对象包含 `type` 和 `address`；`enumerateImports()` 额外包含 `module`（来源模块）；`enumerateSymbols()` 的字段随版本和平台可能略有差异。在使用具体字段前，打印一个样本对象确认实际结构。

**`Module.load` 的路径必须对目标进程可见。** 在 Android 上，`/data/local/tmp/` 对 `frida-server` 自身可读，但如果目标进程运行在受限的 SELinux 域中，该路径可能无法被它 `dlopen`。此时更可靠的做法是先将 SO 推送到目标可访问的应用私有目录，或在 Hook `dlopen` 的 `onEnter` 中配合注入。

---

`Module` 的用法可以归结为三条主线：**实例属性定坐标**（`base`/`size`/`path`），**实例方法向内看**（`findExportByName` / `enumerateExports` / `enumerateSymbols` / `enumerateImports`），**静态方法管全局与加载**（`findGlobalExportByName` / `getGlobalExportByName` / `Module.load`）。Frida 17 的迁移本质上是一次职责归位：把“在指定模块内查找”从静态方法挪到了实例上，把“全局查找”赋予了显式的 `Global` 命名。




## Memory
`Memory` 是 Frida 中负责**内存分配、保护属性修改、模式扫描与代码修补**的静态命名空间。它与 `NativePointer` 形成明确分工：**`NativePointer` 负责“对已有地址做读写”，`Memory` 负责“分配新内存、改变内存权限、在内存中搜索，以及安全地修改可执行代码”** 。Frida 17 之后，旧版中 `Memory.read*` / `Memory.write*` 这批静态读写方法已被移除，读写职责完全归入 `NativePointer` 实例方法，`Memory` 的边界因此变得更加清晰。


### 内存分配：`alloc` 与 `allocUtf8String`

#### `Memory.alloc(size)`

在目标进程的堆上分配 `size` 字节的内存，返回指向新内存的 `NativePointer`。这块内存**初始化为零**，默认具有读写权限。

```javascript
const buf = Memory.alloc(0x100);   // 分配 256 字节
buf.writeByteArray([0x41, 0x42]);  // 随后用 NativePointer 方法写入
```

#### `Memory.allocUtf8String(str)`

分配一块足以容纳给定 UTF-8 字符串**及其 NULL 终止符**的内存，写入字符串，并返回指针。它是“构造 C 字符串参数”的最直接方式。

```js
const fakePath = Memory.allocUtf8String("/tmp/fake_path");
```

#### 生命周期陷阱

`Memory.alloc` 和 `Memory.allocUtf8String` 返回的内存在 **JavaScript 侧垃圾回收时即被释放**。如果你把一个分配出来的指针交给 Native 函数，而 Native 侧在 JS 引用被回收之后仍然持有并使用它，就会发生 **use-after-free**。

Frida 官方最佳实践明确指出：`Memory.allocUtf8String()` 的返回值**必须被保持存活**，至少在整个函数调用期间，某些 API 设计下甚至需要更久。

**正确做法是在 `Interceptor` 的 `this` 上下文中持有引用**：


```js
Interceptor.attach(target, {
    onEnter(args) {
        this.newStr = Memory.allocUtf8String("/tmp/fake");  // 挂在 this 上
        args[0] = this.newStr;
    }
    // onLeave 阶段 this.newStr 仍然存活，原函数在此期间可安全使用
});
```

`this` 是每次调用独立的对象，即使发生递归调用，各次调用的分配也不会互相覆盖；这是 Frida 推荐的“让分配在函数调用期间保活”的标准模式。

**如果 Native 侧在函数返回后仍持有该指针**（例如函数把指针存入了全局结构体或异步队列），仅靠 `this` 保活还不够——你需要把指针存到一个**长期存活的 JavaScript 变量**（如模块级变量）中，或者在 Native 堆上用更持久的分配方式，而不是依赖 JS GC 管理的临时内存。



### 内存保护：`protect` 与 `queryProtection`

#### `Memory.protect(address, size, protection)`

修改指定内存区域的页保护属性。`protection` 是 `rwx` 三个位置的字符串，指定**目标权限**，返回布尔值表示是否成功。

```js
const ok = Memory.protect(targetAddr, size, "rwx");   // 同时可读、可写、可执行
```

`size` 不需要页对齐，Frida 会在内部处理包含该范围的整页。但需要注意：**修改的是包含该范围的所有页**，如果目标只占一页的一部分，整页的权限都会被改变。

**常见用途**：在直接向代码段写字节之前，先把代码页改为可写；或者在分析崩溃、绕过只读限制时临时放开权限。

**平台限制**：在 iOS 等启用了代码签名强制策略的平台上，对已签名的代码页调用 `protect` 将其改为可写/可执行可能导致 Frida 被系统终止，这不是 `protect` 本身失败，而是操作系统的安全策略拒绝。在 Android 上通常不存在这一限制，但对 `r-x` 代码段改为 `rwx` 仍可能触发某些完整性校验逻辑。

#### `Memory.queryProtection(address)`

Frida 16.2.1 引入的查询接口，返回指定地址所在页当前的保护属性字符串。它只读、不修改，适合在修改权限之前先确认现状。

```js
const current = Memory.queryProtection(codeAddr);
if (current === "r-x") {
    Memory.protect(codeAddr, 4, "rwx");
}
```


### 内存扫描：`scan` 与 `scanSync`

扫描是 `Memory` 中最常用于逆向定位的接口。二者接受相同的模式和范围，区别只在于**同步还是异步**。

#### 基本签名

```js
Memory.scan(address, size, pattern, callbacks)
Memory.scanSync(address, size, pattern) → MatchResult[]
```

`pattern` 是**以空格分隔的十六进制字节串**，支持 `??` 作为通配符，匹配任意单字节。

```js
const pattern = "65 69 67 68 74 6b 73 65 63 ?? 73 74 72 69 6e 67";
```

这等价于在内存中搜索“eightksec?string”形式的字节序列，`??` 处可以是任意字节。

#### `Memory.scan`（异步、回调式）

接受 `onMatch`、`onComplete`、`onError` 三个回调：

```js
Memory.scan(mod.base, mod.size, pattern, {
    onMatch(address, size) {
        console.log("match @", address, "size=", size);
    },
    onComplete() {
        console.log("scan done");
    },
    onError(reason) {
        console.log("scan failed:", reason);
    }
});
```

`scan` 在扫描大量内存时**不会阻塞 JavaScript 执行线程**，适合对整个模块或整个进程的可读段做大规模搜索。代价是你不能写 `const results = Memory.scan(...)` 来直接拿到结果，必须在回调中消费。

#### `Memory.scanSync`（同步、返回数组）

```js
const matches = Memory.scanSync(mod.base, mod.size, pattern);
matches.forEach(m => console.log(m.address, m.size));
```

返回的每一项包含 `address`（匹配的绝对地址）和 `size`（匹配字节数，与模式长度一致）。`scanSync` 写起来更直接，但会**阻塞**直到扫描完成；对极大范围使用时要意识到这一点。

#### 扫描的访问冲突风险

无论 `scan` 还是 `scanSync`，如果在扫描过程中目标内存区域的权限或映射状态发生变化，或者扫描范围跨越了不可读的页，都可能抛出访问冲突。最稳妥的做法是**基于 `Process.enumerateRanges("r--")` 枚举出的可读范围逐段扫描**，而不是把整个模块的 `base` 到 `base + size` 一把梭；模块中可能存在尚未映射或不可读的间隙。


### 内存复制：`copy` 与 `dup`

#### `Memory.copy(dst, src, n)`

等价于 C 的 `memcpy`：从 `src` 复制 `n` 字节到 `dst`。目标区域必须可写，源区域必须可读，且**两者不应重叠**（重叠场景应使用 `memmove` 语义，但 `Memory.copy` 不保证重叠安全）。

```js
Memory.copy(destBuf, sourcePtr, 0x40);
```

#### `Memory.dup(address, size)`

是 `Memory.alloc(size)` 后紧跟 `Memory.copy(新内存, address, size)` 的**简写**，返回新分配缓冲区的 `NativePointer`。它适合“把一段原始内存完整快照下来，之后再分析”的场景。

```js
const snapshot = Memory.dup(interestingAddr, 0x200);
// snapshot 是一份独立副本，原内存后续被修改不影响它
```

`dup` 返回的内存同样受 JavaScript GC 生命周期管理，需要长期保留时用 JS 变量持有引用。

### 代码修补：`Memory.patchCode`

这是 `Memory` 中**唯一为“修改可执行代码”设计的安全接口**。直接对代码段 `protect` 成 `rwx` 然后 `writeByteArray` 也能写入，但会绕过指令缓存刷新、可能破坏并发执行中的代码，`patchCode` 则处理了这些底层细节。

#### 签名与回调模式

```js
Memory.patchCode(address, size, apply)
```

`apply` 是一个回调，接收一个**可写的临时指针 `code`**。你在回调中用 Writer 把期望的机器码写入 `code`，返回后 Frida 负责将临时缓冲区安全地提交到目标地址，并在 ARM 等架构上**刷新指令缓存**。

```js
const codeAddr = mod.base.add(0x10428);
Memory.patchCode(codeAddr, 4, code => {
    const writer = new Arm64Writer(code, { pc: codeAddr });
    writer.putBytes([0x20, 0x00, 0x80, 0x52]);   // MOV W0, #1
    writer.flush();
});
```

#### 为什么不能直接写

在 ARM64 上，已写入的指令在被执行前需要**指令缓存同步**（`__builtin___clear_cache` 等）。直接 `writeByteArray` 到代码页后，CPU 可能仍然执行旧的缓存指令，导致补丁“看起来写入了但行为没变”。`patchCode` 内部会处理这一同步，同时避免在临时缓冲区与目标地址之间产生竞态。

**Writer 的选择必须匹配架构**：`Arm64Writer`、`ThumbWriter`、`X86Writer` 分别对应 ARM64、Thumb/ARM32、x86/x64。架构用 `Process.arch` 确认，不要硬编码。






## Interceptor
`Interceptor` 是 Frida 在 Native 层进行函数拦截与替换的核心模块。它的所有操作，本质上都是在函数入口处改写指令，将执行流短暂或永久地重定向到你的 JavaScript 回调中。根据你是想**观察/微调**原函数，还是**完全接管**原函数，`Interceptor` 提供了两条主要路径：`attach` 与 `replace`。

### 核心 API 

在深入细节之前，先明确 `Interceptor` 各个方法的分工：

| 方法                                               | 核心职责                            | 原函数是否执行           | 适用场景                    |
| ------------------------------------------------ | ------------------------------- | ----------------- | ----------------------- |
| **`Interceptor.attach(addr, callbacks)`**        | 在函数入口/出口安装监听器                   | **是**（默认）         | 观察参数、修改参数、篡改返回值、追踪调用    |
| **`Interceptor.replace(addr, replacement)`**     | 用新实现完全替换原函数                     | **否**（除非你手动调用原函数） | 彻底改变函数行为、Bypass 检测、禁用功能 |
| **`Interceptor.replaceFast(addr, replacement)`** | `replace` 的高性能版本                | **否**             | 对性能敏感的“热路径”函数替换         |
| **`Interceptor.revert(addr)`**                   | 撤销 `replace`（**不适用于 `attach`**） | —                 | 恢复被替换的原函数               |
| **`listener.detach()`**                          | 撤销单个 `attach` 监听器               | —                 | 停止观察而不影响其他 Hook         |
| **`Interceptor.detachAll()`**                    | 撤销当前脚本安装的所有监听器                  | —                 | 脚本卸载前的清理                |
| **`Interceptor.flush()`**                        | 强制立即激活挂起的 Hook 补丁               | —                 | 安装 Hook 后立即从 JS 调用目标函数时 |

一个关键区别是：`attach` **可以堆叠**（同一个函数上可以安装多个监听器），而 `replace` **不能堆叠**（一个函数只能被替换一次）。


### Interceptor.attach
`attach` 不会阻止原函数运行。它只是在函数即将执行（`onEnter`）和执行完毕即将返回（`onLeave`）时，给你插入逻辑的机会。
#### 基本骨架与 `this` 上下文:
```js
const listener = Interceptor.attach(addr, {
	onEnter: function(args){
		// args 是 NativePointer数组，对应函数的各个参数
	},
	onLeave: function(retval){
		// retval 是 NativePointer，代表返回值
	}
})
```
在 `onEnter` 和 `onLeave` 内部，`this` 是一个 **`InvocationContext`**，一些用法如下：

- **`this.returnAddress`**：函数将返回到的地址，即**调用者**的位置。
    
- **`this.context`**：完整的 CPU 寄存器集合（如 `this.context.x0`、`this.context.sp`）。
    
- **`this.threadId`**：操作系统线程 ID，多线程环境下定位调用来源时必需。
    
- **`this.depth`**：当前调用在被拦截函数内部的嵌套深度。
    
- **`this.errno` / `this.lastError`**：读写当前线程的 POSIX `errno` 或 Windows `GetLastError()`。
    
- **自定义属性**：**这是最关键的能力**。`this` 上的对象是**每次调用独立**的，你在 `onEnter` 中写入的属性，可以在 `onLeave` 中读取，即使发生递归调用也不会串数据。


#### 修改参数：直接赋值 `args[n]`

`onEnter` 的 `args` 是一个可写的数组。直接对元素赋值，即可改变传递给原函数的参数。
```js
Interceptor.attach(target, {
    onEnter(args) {
        // 将第一个整数参数从原始值改为 100
        args[0] = ptr(100);
    }
});
```

**处理字符串参数的陷阱**：如果参数是指向字符串的指针，**绝不能**直接对原指针调用 `writeUtf8String()`。原字符串可能位于只读段，或者新字符串比原字符串长，直接写入会造成缓冲区溢出并破坏相邻内存。正确做法是**分配新字符串，替换指针**：
```js
Interceptor.attach(target, {
    onEnter(args) {
        const newStr = Memory.allocUtf8String("/tmp/fake_path");
        this.newStr = newStr;          // 必须存活到函数调用结束
        args[0] = newStr;              // 替换指针，而非覆写原内存
    }
});
```
`Memory.allocUtf8String()` 返回的内存在 JavaScript 侧被垃圾回收时会被释放。因此，**必须用 `this.newStr` 持有引用**，否则 `onEnter` 执行完后分配的内存可能被回收，导致原函数访问到已释放内存。

#### 修改返回值：`retval.replace(x)`

在 `onLeave` 中，调用 `retval.replace(newValue)` 可以改变函数的返回值。
```js
Interceptor.attach(Module.findExportByName(null, "isDebuggerPresent"), {
    onLeave(retval) {
        retval.replace(0);   // 强制返回“未调试”
    }
});
```
对于指针/整数返回值，传入 `ptr()` 或直接传入数字均可。对于**浮点数返回值**，在 ARM64 上返回值通常位于 `v0`/`d0` 寄存器，`retval.replace()` 同样适用，但需要确保传入的数值类型与函数签名匹配，否则可能不会产生预期的寄存器写入。


### Interceptor.replace
`replace` 的语义与 `attach` 截然不同：**原函数体永远不会执行**，除非你在替换实现中通过保存的原始函数指针主动调用它。

必须使用 `NativeCallback` 并声明签名

`replace` 要求替换函数具有**与原函数完全一致的签名**。签名错误不会抛出 JavaScript 异常，而是直接导致 **段错误（segfault）** 。
```js
var target = Module.findExportByName("libguard.so", "native_is_rooted");

// 在替换之前，保存一个可调用原函数的句柄
var origIsRooted = new NativeFunction(target, "int", ["pointer"]);

Interceptor.replace(target, new NativeCallback(function(ctx){
	var real = origIsRooted(ctx);   // 可选：观察真实结果
	console.log("originalIsRooted result: " + real);
	return 0;         // 替换返回值：谎称未 root
}, "int", ["pointer"]));
```


### Interceptor.replaceFast
`replaceFast` 是 `replace` 的激进优化版本。它**不生成中间跳板（trampoline）**，而是直接将目标函数的入口指令改为跳转到你的替换函数，从而减少了间接跳转的开销。
代价是**灵活性丧失**：

- 一旦使用 `replaceFast`，**不能**再对同一目标使用 `attach`。
    
- 如果你想调用原函数，**必须**使用返回的 `original_function` 指针。再次通过原目标地址调用，会**重新进入你的替换函数**，造成无限递归。
    
它适合对**调用频率极高**的函数进行替换，并且你不需要在同一目标上组合监听器。


### 撤销与清理Interceptor
```js
// 1. 撤销单个 attach（最常用）
const listener = Interceptor.attach(target, { onEnter() { /* ... */ } });
listener.detach();

// 2. 撤销 replace（不适用于 attach）
Interceptor.revert(target);

// 3. 清理当前脚本安装的所有 attach 监听器
Interceptor.detachAll();
```


### 底层原理与性能警示

`Interceptor.attach` 和 `replace` 默认都基于 **inline hook（内联钩子）** ：Frida 覆盖目标函数开头的几条指令，写入一条跳转指令，将执行流引导到 Frida 生成的 **trampoline（跳板）** 中，跳板再负责调用你的回调并跳回原函数剩余部分。

这一机制带来两个实际后果：

**第一，Hook 存在被检测的可能。** 内联 Hook 必然修改目标函数的开头字节。如果目标应用在运行时对自身代码段做完整性校验（CRC/哈希），这些被改写的字节可能触发告警。对这种情况，`Interceptor` 本身不是“隐形”的，需要结合其他对抗手段（如绕过检测点、使用硬件断点等）。

**第二，性能开销取决于路径。** `attach` 涉及从 Native 到 JavaScript 的上下文切换，每次调用会有额外开销；`replace` 开销较低；`replaceFast` 开销最低，但牺牲了组合能力。在 Stalker 或大规模 Hook 的场景下，需要对这些开销有预期。






## NativeFunction
`NativeFunction` 是 Frida 中**从 JavaScript 主动调用 Native 代码**的桥梁。它的定位与 `Interceptor` 正好相反：`Interceptor` 是在 Native 代码执行时**被动拦截**，而 `NativeFunction` 是你**主动发起**一次对指定地址函数的调用，把参数从 JS 传入，把返回值带回 JS。

### 基本构造与类型系统

#### 构造函数签名

```js
new NativeFunction(address, returnType, argTypes[, options])
```

- **`address`**：函数的绝对地址，`NativePointer` 或可转换为指针的值。
    
- **`returnType`**：返回值类型字符串，如 `'int'`、`'pointer'`、`'void'`。
    
- **`argTypes`**：参数类型数组，顺序与函数签名一致。无参数时传 `[]`。
    
- **`options`**：可选对象，用于指定 ABI、调度策略和异常行为（详见后文）。


```js
const funcAddr = Process.getModuleByName("libtarget.so").getExportByName("decrypt");
const decrypt = new NativeFunction(funcAddr, 'pointer', ['pointer', 'int']);
```

#### 支持的类型

完整的类型集合如下：

```c
void, pointer, int, uint, long, ulong, char, uchar,
float, double,
int8, uint8, int16, uint16, int32, uint32, int64, uint64,
bool
```

**`pointer` 是使用频率最高的类型**。在 C 语义中，`char*`、`void*`、结构体指针、函数指针，在 `NativeFunction` 的签名里都声明为 `'pointer'`。**字符串不是原生类型**，它的参数和返回值都必须通过 `pointer` 加手动读写来处理。

#### 实际调用示例

```js
// 假设目标函数: int verify(const char* input, int len)
const verifyAddr = mod.getExportByName("verify");
const verify = new NativeFunction(verifyAddr, 'int', ['pointer', 'int']);
const input = Memory.allocUtf8String("test_payload");   // 分配 C 字符串
const result = verify(input, 11);
console.log("verify returned:", result);
```

这里 `Memory.allocUtf8String` 分配的内存在 JS 侧被 GC 回收时释放。如果 `verify` 是同步的、返回后不再持有 `input` 指针，那么调用期间 `input` 变量自然保活即可。但如果目标函数会把指针**存储到全局结构或异步队列**中，需要用长期存活的 JS 变量持有它，否则会触发 use-after-free。


### 结构体按值传递

`NativeFunction` 对结构体的支持分为两种截然不同的情况，混淆它们是逆向中非常常见的 bug 来源。

#### 真正的按值传递：用嵌套数组声明

如果 C 函数签名是 `void func(SomeStruct s)`（**按值**，不是指针），`argTypes` 中对应位置应传入一个**嵌套数组**，数组元素依次是结构体各字段的类型。

```js
// C: struct Point { int x; int y; };  void draw(Point p);
const draw = new NativeFunction(drawAddr, 'void', [['int', 'int']]);
draw([10, 20]);   // 直接传字面量，无需 Memory.alloc
```

嵌套可以任意深度。以 Cocoa 的 `CGRect` 为例，它由 `CGPoint` 和 `CGSize` 组成，每个又包含两个 `CGFloat`
```js
const CGFloat = Process.pointerSize === 8 ? 'double' : 'float';
const CGPoint = CGSize = [CGFloat, CGFloat];
const CGRect = [CGPoint, CGSize];
const strFromRect = new NativeFunction(
    Module.findGlobalExportByName('NSStringFromRect'),
    'pointer',
    [CGRect]
);
const result = strFromRect([[10, 10], [640, 480]]);
```

这种写法由 Frida **内部处理 ABI 调用约定和字段编码**，你不必计算结构体大小，也不必手动填充内存。对于小结构体（通常能放入寄存器的），这是唯一正确的按值传递方式。

#### 指针传递的误用：`Memory.alloc` 加 `pointer`

另一种常见写法是先 `Memory.alloc` 分配一块内存，手动填充字段，然后把指针作为 `pointer` 类型传入：

```js
const rect = Memory.alloc(32);
rect.writeDouble(10);      // 填充字段...
// 调用时 argTypes 写 ['pointer']，不是 [['double','double','double','double']]
```

**这传递的是结构体的地址，等价于 `&rect`，而不是按值传递**。如果目标函数签名确实是指针（`SomeStruct*`），这是正确的。但如果签名是按值而你在 `argTypes` 里写了 `'pointer'`，实际效果相当于把 `&rect` 的地址值当作结构体内容塞进了寄存器——**静默错误，通常导致崩溃或得到无意义的结果**。

一个直观的对照：

| 函数签名                   | `argTypes` 写法      | JS 调用方式         |
| ---------------------- | ------------------ | --------------- |
| `void f(Point p)`（按值）  | `[['int', 'int']]` | `f([10, 20])`   |
| `void f(Point* p)`（指针） | `['pointer']`      | `f(ptrToPoint)` |

**判断依据是 C 签名中有没有 `*`**，而不是结构体大小。

#### 大型返回值的特殊约定

当函数**按值返回**一个大于 `Process.pointerSize` 的结构体或 C++ 类时，ABI 通常要求调用者预先分配返回缓冲区，并将该缓冲区的指针作为**隐藏的第一个参数**传入。`NativeFunction` 的 `argTypes` 需要显式包含这个 `'pointer'`：

```js
// C++: LargeObject HandyClass::friendlyFunctionName();
const friendlyFunctionName = new NativeFunction(
    friendlyFunctionPtr, 'void', ['pointer', 'pointer']
);
const returnValue = Memory.alloc(sizeOfLargeObject);
friendlyFunctionName(returnValue, thisPtr);
```

这里 `returnType` 是 `'void'`，因为函数的“返回值”是通过第一个参数写入的，而不是通过返回寄存器。这是 C++ 逆向中调用返回大对象的成员函数时的标准模式。


### 生命周期

`NativeFunction` 本身是**从 JS 调用 Native** 的方向，它的生命周期相对简单：只要 JS 侧持有引用，调用期间参数缓冲区就会保持有效。不需要像 `NativeCallback` 那样担心“Native 侧在未来的某个时刻回调 JS”所需的长期保活。

**但有一个方向性混淆需要警惕**：如果你把一个 `NativeFunction` 对象当作参数传给某个 Native API（例如 `Interceptor.replace` 的替换函数），你传的是 **`NativeFunction` 对象本身吗？** 不是。`NativeFunction` 的可调用性只存在于 JS 侧；Native 代码需要的是一块**可执行代码的地址**。要在 Native 侧提供一个可被回调的函数，必须使用 `NativeCallback`，它返回的才是 `NativePointer` 形式的可调用 Native 函数地址。

```js
// NativeCallback：Native 侧 → JS 侧
const cb = new NativeCallback(function (x) {
    return x * 2;
}, 'int', ['int']);
// cb 是 NativePointer，可以交给 Native API
someNativeApiThatTakesCallback(cb);
// NativeFunction：JS 侧 → Native 侧
const fn = new NativeFunction(someAddr, 'int', ['int']);
fn(5);   // 在 JS 中主动调用
```
两者方向相反，不要混用。






## NativeCallback
`NativeCallback` 与 `NativeFunction` 的方向完全相反。`NativeFunction` 是**从 JS 主动呼叫 Native**；而 `NativeCallback` 是把一个 JavaScript 函数**包装成一块可执行的 Native 代码桩**，让 Native 侧在合适的时机**反过来调用你的 JS**。它返回的值是一个 `NativePointer`，指向这块由 libffi 生成的“闭包（closure）”代码。

这个机制是所有“Native 侧需要回调”场景的基石，典型用法包括 `Interceptor.replace` 的替换实现、向 Native API 注册回调（如 SSL keylog、排序比较器），以及 `ObjC` 方法实现的替换。


### 基本构造
```js
new NativeCallback(func, returnType, argTypes[, abi])
```
三个核心参数与 `NativeFunction` 完全同构：

- **`func`**：JavaScript 函数，当 Native 侧调用回调时执行。
    
- **`returnType`**：回调返回给 Native 调用者的类型字符串。
    
- **`argTypes`**：参数类型数组，顺序与 Native 侧调用时传递的参数严格对应。
    
- **`abi`**（可选）：调用约定，如 `"default"`、`"sysv"`、`"stdcall"`、`"thiscall"`、`"fastcall"`。绝大多数场景使用默认值即可，仅在 Windows 的 `stdcall`/`thiscall` 或特殊平台约定下才需要显式指定。
    
支持的类型集合与 `NativeFunction` 一致，包括 `void`、`pointer`、`int`、`uint`、`float`、`double`、`int8` ~ `int64`、`uint8` ~ `uint64`、`bool` 等。**`pointer` 仍然是使用频率最高的类型**，C 中的 `char*`、`void*`、结构体指针，在回调签名里都声明为 `'pointer'`。

```js
// 一个最简单的回调：Native 侧调用时传入一个 int，返回 int
const cb = new NativeCallback(function (x) {
    console.log("Native called back with:", x);
    return x * 2;
}, 'int', ['int']);
// cb 是一个 NativePointer，可以直接交给需要回调地址的 Native API
someNativeRegisterCallback(cb);
```

**签名错误是静默崩溃，不是异常。** 如果 `argTypes` 与 Native 侧实际传递的参数类型不匹配（例如 Native 传了 `double` 而你在 `argTypes` 里写了 `'int'`），回调可能在参数解析阶段就产生未定义行为，通常表现为崩溃或读到完全无意义的参数值。这与 `Interceptor.replace` 签名错误的后果一致——**不会给你一个 JS 异常，而是直接段错误**。


### 结构体按值传递

当 Native 侧的回调签名涉及**按值传递的结构体**时（例如 `void callback(SomeStruct s)`），`argTypes` 中对应位置必须使用**嵌套数组**，按字段顺序声明各字段类型。这与 `NativeFunction` 的规则完全相同，可以任意深度嵌套。

```js
// C: void register_draw_cb(void (*cb)(Point p));
// struct Point { int x; int y; };
const cb = new NativeCallback(function (point) {
    // point 在 JS 侧是一个数组 [x, y]
    console.log("x =", point[0], "y =", point[1]);
}, 'void', [['int', 'int']]);   // 按值结构体：嵌套数组
registerDrawCb(cb);
```

**对照：指针 vs 按值。** 如果 C 签名是 `void callback(Point* p)`，`argTypes` 应为 `['pointer']`，JS 侧收到的是一个 `NativePointer`，需要自行用 `readS32(0)`、`readS32(4)` 等解引用字段。**判断依据仍然是 C 签名中有没有 `*`**，而不是结构体大小。

对于**返回值是按值结构体**的情况，Frida 在较新版本中已经支持。在 `NativeCallback` 中，JS 函数需要返回一个**与结构体字段布局匹配的数组**。Frida 会遍历结构体（包括嵌套结构体），将各叶字段的字节复制到返回缓冲区。需要注意的是，早期版本对此路径的支持并不完整，曾出现未初始化栈数据被返回的回归问题，已在 17.9.9 前后修复；同时，当返回的数组长度与结构体字段数不匹配时，QuickJS 运行时会抛出异常而非静默失败。

```js
// C: Point make_point_cb();
const cb = new NativeCallback(function () {
    return [10, 20];   // 返回数组，对应 {int x; int y;}
}, ['int', 'int'], []);  // 返回类型为嵌套数组
```


### 生命周期与 GC
`NativeCallback` 返回的 `NativePointer` 背后是一块**由 libffi 分配的闭包内存**，其中包含了跳转到 JS 函数所需的上下文。**这块内存的生命周期受 JavaScript 垃圾回收器管理**：一旦 JS 侧不再持有对 `NativeCallback` 对象的引用，GC 可能在任意时刻回收它。

如果 Native 侧在你回收之后仍然持有并使用这个回调地址，就会发生 **use-after-free**，典型表现是回调触发时进程直接崩溃，或者跳转到随机地址。

Frida 官方在 14.0 版本发布说明中特别警告了这一点：不同 JS 运行时的 GC 实现存在差异，一个运行时中“碰巧没崩”的代码，在另一个更积极的 GC 下会立即爆炸。**必须确保在外部 Native 代码可能调用回调的整个期间，`NativeCallback` 对象保持存活**。

#### 保活策略

**短期回调（调用期间有效）**：如果 Native 只在一次同步调用过程中使用回调，函数返回后不再持有该指针，那么在调用期间用局部变量持有 `NativeCallback` 即可。

**长期回调（Native 侧持有指针直到未来某个时刻）**：必须将 `NativeCallback` 存到一个**长期存活的 JavaScript 变量**中，通常是模块级变量，或者挂载到一个不会被 GC 提前回收的全局对象上。

```js
// 危险：局部变量可能在 Native 回调触发前就被回收
function setup() {
    const cb = new NativeCallback(function () { /* ... */ }, 'void', []);
    registerCallback(cb);   // registerCallback 保存了指针，但 cb 本身可能被 GC
}
// 安全：长期持有引用
let persistentCallback;   // 模块级变量
function setup() {
    persistentCallback = new NativeCallback(function () { /* ... */ }, 'void', []);
    registerCallback(persistentCallback);
}
```

### `this` 上下文

当 `NativeCallback` 作为 `Interceptor.replace` 的替换实现时，JS 回调函数内部的 `this` 会被绑定到一个带有有用属性的对象上，**与 `Interceptor.attach` 回调中的 `this` 类似**。这意味着你可以在替换实现中访问到调用上下文信息（如 `this.returnAddress`、`this.threadId` 等）。

```js
Interceptor.replace(targetPtr, new NativeCallback(function (arg0) {
    console.log("called from thread:", this.threadId);
    return 0;
}, 'int', ['pointer']));
```

但在**非 `Interceptor.replace` 的纯 Native 回调场景**（例如向一个 C API 注册的比较器或事件处理器）中，`this` 的绑定行为可能不同，不应依赖它来获取调用上下文。需要线程或返回地址信息时，应通过参数或 `Process.getCurrentThreadId()` 等显式 API 获取。




## Java.vm
`Java.vm` 是 Frida Java Bridge 中直接封装底层 **`JavaVM *`** 对象的接口，它的职责不是用于日常的类 Hook，而是提供对 Java 虚拟机生命周期、线程附加状态和原始 JNI 环境的低层访问。下面从本质、属性、核心方法和实践要点逐层展开。

---

### 本质：`Java.vm` 是什么

在 `frida-java-bridge` 的 `Runtime` 初始化时，`vm` 被创建为 `new VM(api)`，其中 `api.vm` 来自底层通过 `JNI_GetCreatedJavaVMs` 获取到的 **`JavaVM *` 指针**。也就是说，`Java.vm` 在 JavaScript 侧就是一个对当前进程 JavaVM 的封装对象。

它的核心作用集中在三件事上：

- **线程管理**：把当前 JS 线程附加到 Java VM，或从 VM 分离；
- **环境获取**：拿到当前线程的 `JNIEnv *` 包装；
- **原始指针暴露**：通过 `handle` 给出底层 `JavaVM *`，用于与其他 Native 代码或 API 交互。

---

### 属性：`handle`

`Java.vm.handle` 返回底层的 **`JavaVM *`** 指针，类型为 `NativePointer`。这是 `Java.vm` 最基础的暴露面，用于需要直接操作 JavaVM 指针的场景，例如传递给其他 NativeFunction，或在更底层的 JNI 调用中作为参数。

需要注意，`handle` 是 JavaVM 指针，而不是 `JNIEnv *`；`JNIEnv *` 需要通过 `getEnv()` / `tryGetJniEnv()` 获取，且**因线程而异**。

---

### 核心方法

#### `Java.vm.getEnv()`

返回当前线程的 **`JNIEnv *` 包装对象**（`Env` 实例）。这是最常用的方法，通常出现在 **Hook Native 层 JNI 函数**的场景中：Native 函数签名中的第一个参数 `JNIEnv *` 虽然可以直接使用，但很多时候开发者更习惯通过 `Java.vm.getEnv()` 重新获取当前线程的 env，再调用 JNI 函数操作 `jstring` 等对象。

典型模式：
```javascript
Interceptor.attach(addr, {
    onEnter(args) {
        const env = Java.vm.getEnv();
        const str = env.getStringUtfChars(args[2], null).readCString();
        // ...
    }
});
```

**关键限制**：`getEnv()` 在**当前线程未附加到 Java VM**时无法返回有效的 `JNIEnv *`。在 Frida 的非 Java 回调线程上直接调用 `Java.vm.getEnv()` 时，常见错误就是 `VM::GetEnv failed: -2`，根本原因正是线程尚未附加。

#### `Java.vm.tryGetJniEnv()`

`tryGetJniEnv()` 是 `getEnv()` 的**非抛出版本**。当前线程未附加时，它不会直接抛出异常，而是返回 `null`（或等价失败信号），适合在不确定线程状态的代码路径中先探测再决定是否继续。

在需要稳健处理 Native 回调的脚本中，`tryGetJniEnv()` 通常比 `getEnv()` 更安全：
```javascript
const env = Java.vm.tryGetJniEnv();
if (env !== null) {
    // 安全执行 JNI 操作
}
```

#### `Java.vm.attachCurrentThread()`

将当前线程附加到 Java VM，使其后续能够获得有效的 `JNIEnv *`。这是解决 `GetEnv failed: -2` 的直接手段之一。

不过，**在现代 Frida 脚本中，并不推荐手动调用 `attachCurrentThread()` 来绕开 `Java.perform()`**。Frida 维护者明确建议：在 Java 相关操作中应使用 `Java.perform()`，由它负责线程附加与分离；手动 `attachCurrentThread()` 虽然在某些场景下“能用”，但不是 API 设计的预期用法。

#### `Java.vm.detachCurrentThread()`

将当前线程从 Java VM 分离。与 `attachCurrentThread()` 配对使用，用于手动管理线程附加生命周期的底层场景。日常脚本几乎不需要直接调用，因为 `Java.perform()` 内部会完成配对管理。

#### `Java.vm.perform(fn)` 与 `Java.perform(fn)`

`Java.vm.perform(fn)` 是 `Java.perform()` 在 VM 层面的对应实现。`Java.perform()` 的调度逻辑最终落到 `VM.perform()`：先检查当前线程是否已有缓存的 `JNIEnv`，若没有则调用 `JavaVM->GetEnv`；只有当前线程确实未附加时，才通过 `AttachCurrentThread` 完成附加，随后执行回调，并在适当时机分离。

因此，**绝大多数 Java 相关操作应该使用 `Java.perform()`**，而不是手动调用 `Java.vm.attachCurrentThread()` 或 `Java.vm.perform()`。

---

### 线程模型：为什么 `getEnv()` 会失败

`JNIEnv *` 是**线程局部**的：一个线程在调用 JNI 函数之前，必须先被附加到 Java VM。Frida 的 JS 脚本可能运行在并不天然附加到 Java VM 的线程上，尤其是在 Native Hook 的回调中。

`Java.perform()` 解决的就是这个问题：它保证回调执行时当前线程处于已附加状态。相比之下，在 `Java.perform()` 之外直接调用 `Java.vm.getEnv()`，如果当前线程没有现成的 `JNIEnv` 缓存，就会失败。

**正确模式**：
- 在 Java Hook 或需要 Java 环境的逻辑中，始终用 `Java.perform(() => { ... })` 包裹；
- 在 Native 回调中，优先使用回调参数中的 `JNIEnv *`（`args[0]`），或先用 `tryGetJniEnv()` 探测；
- 不要用 `attachCurrentThread()` 来“修复”所有 `GetEnv` 失败，而应先检查调用时机是否在 `Java.perform()` 之外。

---


---

### 实践注意点

**不要在 `Java.perform()` 之外调用依赖 Java 环境的 API。** `Java.vm.getEnv()`、`Java.enumerateLoadedClasses()` 等在没有有效线程附加时都会失败，表现为 `GetEnv failed: -2` 或类似错误。

**`getEnv()` 返回的 `Env` 对象不应跨线程缓存。** 它绑定到调用时的线程；跨线程使用会得到无效结果或崩溃。

**`handle` 是 `JavaVM *`，不是 `JNIEnv *`。** 需要 `JNIEnv *` 时使用 `getEnv()` / `tryGetJniEnv()`；需要传给需要 `JavaVM *` 的 Native 函数时使用 `handle`。

**在 Native 回调中操作 `jstring` 时，注意配对释放。** 如果使用 `getStringUtfChars` 获取字符串，必要时调用 `releaseStringUtfChars` 释放，避免 JNI 引用泄漏。

**`tryGetJniEnv()` 适合不确定线程状态的防御性场景**，而 `getEnv()` 适合已经确定线程处于附加状态（例如在 `Java.perform()` 内部）的代码路径。

---

`Java.vm` 的定位可以概括为：它是对 `JavaVM *` 的轻量封装，核心价值在于**线程附加状态管理**和**JNIEnv 获取**。日常 Frida Java Hook 应当以 `Java.perform()` 为入口；`Java.vm` 的直接方法更多出现在 Native 与 Java 交界处的底层操作中，使用时需要清楚当前线程是否已经附加到 Java VM。








# 常用方法

## 定位模块与列出符号信息

### 枚举模块与定位目标模块基址
具体参考上面的Process
枚举出进程中已加载模块的名字
```js
function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        console.log(mod.name);
    })
}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

setImmediate(main());
```

根据模块名字定位模块基址
```js
function hookNative(){
    var mod = Process.getModuleByName("libtry0.so");
    console.log(`${mod.name}: ${mod.base}`);
}
  
  

function main(){
    Java.perform(function(){
        hookNative();
    })
}

  
setImmediate(main());
```




### 枚举导入导出表符号信息
具体参考上面的Module
```js
function hookNative(){

    var mod = Process.getModuleByName("libtry0.so");

  

    mod.enumerateExports().forEach(exp =>{

        console.log(`export: type:${exp.type} name:${exp.name}`);

    });

    mod.enumerateImports().forEach(imp =>{

        console.log(`import: type:${imp.type} name:${imp.name}`);

    });

}

  
  
  
  

function main(){

    Java.perform(function(){

        hookNative();

    })

}

  

main();
```





## hook函数与地址计算

### 函数地址计算
函数地址计算分两种情况：
1. 函数为导出函数
```js
var mod = Process.getModuleByName("libtry0.so");
var funcAddr = mod.getExportByName("Java_com_example_try0_MainActivity_stringFromJNI");
```

2. 函数未导出
在ida中查看该函数的偏移，然后通过模块基址加上函数偏移得到实际函数地址
```js
var mod = Process.getModuleByName("libtry0.so");
var funcAddr = mod.base.add(0x20070); // 0x20070为函数偏移
```

特别注意：ARM Thumb 模式的地址修正（+1 规则）

在 32 位 ARM 架构（`armeabi-v7a`）下，如果目标函数是 **Thumb 指令集**，直接使用 `基址 + 偏移量` 会导致 Hook 失败或崩溃（`Error: unable to intercept function`）。

- 如果偏移量是**奇数**（例如 `0x1235`），说明已经是 Thumb 地址，可以直接用。
- 如果偏移量是**偶数**（例如 `0x1234`），需要**手动加 1** 来告诉 CPU 这是 Thumb 模式。




### hook函数常用方法

#### Interceptor.attach
具体用法参考上面写的Interceptor


#### Interceptor.replace
具体用法参考上面写的Interceptor




## hook参数读取与修改
具体参考上面写的NativePointer



## 主动调用so函数
具体参考上面的NativeFunction






# 进阶用法

## hook动态注册JNI函数
JNI函数的绑定有两种方式。静态注册依赖 `Java_包名_类名_方法名` 这种导出符号很容易hook到；动态注册则是在 `JNI_OnLoad` 里调用 `RegisterNatives(env, clazz, table, count)`，传入一个 `JNINativeMethod` 数组，每个元素包含 `name`（Java方法名）、`signature`（签名）和 `fnPtr`（Native函数地址）。这样做的好处是函数实现可以是 `static`（内部链接，无符号），Java类名也可以被混淆得面目全非，从而让静态分析无从下手。

但ART虚拟机必须拿到明文的 `name` 和 `signature` 来做字符串精确匹配查找，这个约束使得 `RegisterNatives` 成为一个**强制性的观测点**。无论混淆多深，调用发生时参数一定是明文可读的。

### 定位 `RegisterNatives` 的地址

`RegisterNatives` 并不是 `libart.so` 的导出符号，它通过 `JNIEnv` 函数表（一个函数指针数组）来调用。不同Android版本的 `JNIEnv` 表布局不同，直接硬编码槽位号（比如slot 215）并不跨版本稳定。更可靠的做法是**扫描 `libart.so` 的符号表**，按名称匹配：
```js
var registerNatives = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        if (!mod.name.includes("libart")){
            return;
        }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("RegisterNatives") && !sym.name.includes("CheckJNI")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                registerNatives = sym.address;
            }
        })
    })
}
  

function main(){
    Java.perform(function(){
        hookNative();
    })
}
```

输出结果
```js
libart.so: _ZN3art3JNIILb0EE15RegisterNativesEP7_JNIEnvP7_jclassPK15JNINativeMethodi @ 0x787d44c8a660
libart.so: _ZN3art3JNIILb1EE15RegisterNativesEP7_JNIEnvP7_jclassPK15JNINativeMethodi @ 0x787d44cf17a0
```
可以看到输出结果有两个(不同点在于b0和b1):
\_ZN3art3JNIILb0EE15RegisterNativesEP7_JNIEnvP7_jclassPK15JNINativeMethodi和
\_ZN3art3JNIILb1EE15RegisterNativesEP7_JNIEnvP7_jclassPK15JNINativeMethodi
区别在于 C++ 模板参数 `<false>` 与 `<true>`，它们分别对应着 ART 虚拟机中 **标准（非检查）模式** 和 **CheckJNI（检查）模式** 下的 `RegisterNatives` 实现。

在 ART 源码中，JNI 的实现大量使用了模板，其中 `RegisterNatives` 的两个版本正是由模板参数 `kEnableCheckJNI` 控制的。

- **`art::JNI<false>::RegisterNatives`**：代表**标准模式**。模板参数 `<false>` 表示**禁用** CheckJNI。这是 Android 系统在正常、非调试环境下运行时使用的版本，追求执行效率。
    
- **`art::JNI<true>::RegisterNatives`**：代表**CheckJNI 模式**。模板参数 `<true>` 表示**启用** CheckJNI。这是一个用于**调试和检查**的增强版本，它在执行注册逻辑前后，会加入大量额外的参数校验和错误检查。

- **Hook 的目标通常是 `JNI<false>`**：在绝大多数用户设备上，默认运行的是标准模式。

所以增加过滤条件不包含b1或者不包含b0，看实际情况两个都试试:
```js
var registerNatives = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        if (!mod.name.includes("libart")){
            return;
        }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("RegisterNatives") && !sym.name.includes("CheckJNI") && !sym.name.includes("b0")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                registerNatives = sym.address;
            }
        })
    })
}

function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```

匹配到的符号名通常是类似 `_ZN3art3JNI15RegisterNativesEP7_JNIEnvP7_jclassPK15JNINativeMethodi` 的C++ mangled name，或者其变体。`enumerateSymbols()` 能触及到 `enumerateExports()` 看不到的内部符号，这是定位ART内部函数的关键一步。


### Hook `RegisterNatives` 并打印相关信息
`RegisterNatives` 的C++签名在ART内部通常是：

```c
jint RegisterNatives(JNIEnv* env, jclass clazz, const JNINativeMethod* methods, jint nMethods)
```

在Frida的 `onEnter` 中，`args[2]` 是 `JNINativeMethod` 数组的指针，`args[3]` 是元素个数。每个 `JNINativeMethod` 在内存中占 **3个指针宽度**：第一个是指向 `name` 字符串的指针，第二个是指向 `signature` 字符串的指针，第三个是函数地址。

```js
var registerNatives = null; 

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        if (!mod.name.includes("libart")){
            return;
        }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("RegisterNatives") && !sym.name.includes("CheckJNI") && !sym.name.includes("b0")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                registerNatives = sym.address;
            }
        })
    })

    Interceptor.attach(registerNatives, {
        onEnter: function(args){
            let env = args[0];
            let clazz = args[1];
            let methodsPtr = args[2];
            let count = args[3].toInt32();

            // 获取Java类名
            let className = Java.vm.tryGetEnv().getClassName(clazz);
            console.log(`[+]RegisterNatives for class:${className}, count=${count};`);
            let structSize = Process.pointerSize * 3; // JNINativeMethod结构体的字节大小
            for (let i = 0; i < count; i++){
                // 解析结构体
                let entry = methodsPtr.add(i * structSize);
                let namePtr = entry.readPointer();
                let signaturePtr = entry.add(Process.pointerSize).readPointer();
                let fnPtr = entry.add(Process.pointerSize * 2).readPointer();

                // 读取方法名称与签名
                let name = namePtr.readCString();
                let signature = signaturePtr.readCString();
                // 获取所在模块
                let mod = Process.findModuleByAddress(fnPtr);
                console.log(` [${i}] ${name}${signature} -> mod: ${mod ? mod.name : "null"} @ 0x${(fnPtr - (mod ? mod.base : 0)).toString(16)}`);
            }
        },
        onLeave: function(retval){

        }
    })

}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```

这段脚本会输出类似：
```c
[+]RegisterNatives for class:com.gdufs.xman.MyApp, count=3;
 [0] initSN()V -> mod: libhoudini.so @ 0x8cc010
 [1] saveSN(Ljava/lang/String;)V -> mod: libhoudini.so @ 0x8cc020
 [2] work()V -> mod: libhoudini.so @ 0x8cc030
```

拿到 `fnPtr` 之后，你就可以直接对它调用 `Interceptor.attach` 来Hook具体的Native函数了。




## hook dlopen,dlsym

### dlopen
`dlopen`（及其 Android 扩展 `android_dlopen_ext`）是 Native 库加载的底层入口。Frida Hook 它的核心作用，就是**在动态链接器将 `.so` 文件映射到进程内存的关键时刻进行介入**，从而获得对 Native 代码执行流程的观测与控制权。它既是逆向分析时定位问题的主要手段，也是进行更深层次 Hook 与脱壳操作的“跳板”。

#### 关于dlopen存在的位置
`dlopen` 在 Android 源码中的位置并非单一文件，而是分布在 **Bionic** 库的两个核心目录中，其设计采用了**存根（Stub）** 与**实际实现**分离的机制。

##### `bionic/libdl/` (公共接口与存根)

这里提供了 `dlopen` 的**公共入口点和函数存根**，通常是开发者直接接触到的头文件所在位置。

- **文件路径**：`bionic/libdl/libdl.cpp` (新版本) 或 `bionic/libdl/libdl.c` (旧版本)。
    
- **作用**：这里定义的 `dlopen` 函数**只是空存根**，函数体直接返回 `0`，不做任何实际工作。它的存在是为了让其他程序能够链接到 `dlopen` 这个符号，而真正的功能会在运行时被动态链接器“劫持”并替换为真实的实现。
    

##### `bionic/linker/` (实际实现)

真正的加载逻辑位于 Android 的**动态链接器**中，这部分代码负责解析 ELF 文件、加载共享库并解析符号。

- **文件路径**：
    
    - **`bionic/linker/dlfcn.cpp`**：作为 `dlopen` 等函数的公共入口，会接收调用并锁定全局互斥锁，然后转入实际的加载流程。
        
    - **`bionic/linker/linker.cpp`**：这是**核心实现文件**。真正的 `dlopen` 逻辑（例如 `do_dlopen` 函数）就在这里，它负责调用 `find_library` 等函数来查找并映射目标共享库。
        
- **补充说明**：对于 Android 特有的 `android_dlopen_ext` 接口，其实现也位于 `bionic/linker/` 目录下的相关文件中。
    

简单来说，`bionic/libdl/` 下的文件提供了 `dlopen` 的**外壳**，而 `bionic/linker/` 下的文件才是其**内核**。这种设计实现了接口与实现的分离，是 Android 动态链接机制的一个关键特征。



#### 实际hook中有关dlopen的符号
- **`__loader_dlopen`**
这是 `linker64` 对外提供的**公共包装函数**。它是一个很好的 Hook 点，因为所有通过标准 `dlopen` 发起的调用都会先到这里。
- **`do_dlopen`**
这是链接器内部**真正执行加载逻辑的核心函数**。无论是 `dlopen` 还是 `android_dlopen_ext`，最终都会汇聚到这里。Hook 它是最底层、最全面的选择，能确保捕获所有加载请求，包括那些可能绕过 `__loader_dlopen` 的内部调用。
- **`dlopen_ext`**
这是 `android_dlopen_ext` 的内部实现，也是 `do_dlopen` 的上层封装。


这里采取 hook **`do_dlopen`**
```js
var do_dlopenAddr = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("do_dlopen")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                do_dlopenAddr = sym.address;
            }
            
        })
    })
    if (!do_dlopenAddr){
        return;
    }
    Interceptor.attach(do_dlopenAddr, {
        onEnter: function(args){
            console.log(args[0].readCString());
        },
        onLeave: function(retval){

        }
    })
}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();

```
这里只打印了dlopen so文件的名称。后续操作如绕过反调试，root检测等根据实际情况进行更改。通过frida hook dlopen可以检测到app在加载哪个so后闪退了（触发反调试，root检测等），然后根据对应的so分析并绕过检测。







### dlsym
`dlsym` 是 Linux/Android 系统中用于**动态查找符号地址**的核心函数。当一个程序（或它的某个 `.so` 库）需要调用另一个库（如 `libc.so`）里的函数，但又不想在编译时静态链接，它就会在运行时通过 `dlsym` 来获取该函数的实际内存地址。

**Frida Hook `dlsym` 的核心目的，就是监控、拦截甚至篡改这个“查找”过程**，其作用主要体现在以下几个方面：

1. **监控与追踪符号解析**：你可以通过 Hook `dlsym`，记录下目标 App 在运行时请求了哪些函数。这就像给程序的动态链接过程装了一个“监控探头”，能清晰地看到它依赖了哪些外部功能，对于理解程序行为非常有用。
    
2. **劫持函数调用 (Hijacking)**：这是最核心的攻防应用。你可以拦截 `dlsym` 的调用，当它试图查找某个关键函数（比如用于创建线程的 `pthread_create`）时，**让 `dlsym` 返回一个你伪造的函数地址**。这样，目标程序后续对这个函数的调用，就会不自觉地执行你指定的代码，从而实现对程序行为的控制。
    
3. **绕过反调试与检测**：许多安全加固方案会使用 `dlsym` 来动态获取函数地址，并检查其内容是否被篡改，以此作为反调试手段。通过 Hook `dlsym`，你可以**隐藏或伪装关键函数的真实地址**，帮助 Frida 脚本绕过这类检测。
    
4. **应对符号隐藏/混淆**：有些恶意或加固代码会使用自定义的、类似 `dlsym` 的解析器（resolver）来隐藏其真实调用的函数。通过分析或 Hook 这类自定义的解析过程，可以揭示被隐藏的 API 调用链

dlsym导出符号和dlopen类似，都分为linker实现层(`do_dlsym`)和公共接口(`dlsym`)，根据实际情况选择对应符号hook
这里采取hook `linker`库中的`dlsym_impl`，是`dlsym`的实际实现函数
```js
var do_dlsymAddr = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("__dl__Z10dlsym_implPvPKcS1_PKv")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                do_dlsymAddr = sym.address;
            }
            
        })
    })

    if (!do_dlsymAddr){
        return;
    }
    Interceptor.attach(do_dlsymAddr, {
        onEnter: function(args){
            this.symName = args[1].readCString();
        },
        onLeave: function(retval){
            let mod = Process.findModuleByAddress(retval);
            console.log(`${this.symName} from ${mod ? mod.name : "null"} @ 0x${mod ? (ptr(retval).sub(mod.base)) : 0}`);
        }
    })
}

function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```
打印了dlsym的传入参数符号名称和该符号来自的模块和偏移，后续根据实际情况进行调整。比如某个so文件通过dlsym 获取创建线程函数`pthread_create`，然后通过这个线程检测app运行环境，如果检测到app运行在frida环境下就终止app运行。这时我们可以通过hook dlsym过滤出获取`pthread_create`函数的请求，然后返回一个我们自己伪造的`fake_pthread_create`函数地址，最后绕过检测。






## 类和方法调用相关hook


### `art::JNI::FindClass`

**作用**：JNI 中用于查找 Java 类的函数。在动态注册流程或 Native 代码主动查找类时被调用。

**Hook 价值**：监控 Native 层正在查找哪些 Java 类，有助于理解 JNI 交互逻辑，也可作为定位 `RegisterNatives` 调用链的辅助上下文。

```js
var findClassAddr = null; 

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        if (!mod.name.includes("libart")){
            return;
        }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("FindClass") && sym.name.includes("JNI") && !sym.name.includes("CheckJNI") && !sym.name.includes("b0")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                findClassAddr = sym.address;
            }
        })
    })

    Interceptor.attach(findClassAddr, {
        onEnter: function(args){
            let className = args[1].readCString();
            console.log(`Find Class: ${className}`);
        },
        onLeave: function(retval){

        }
    })

}

function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```
(仅在mumu模拟器Android12版本下测试成功)



### `art::ArtMethod::Invoke`
**作用**：这是 ART 中**所有 Java 方法调用（包括 JNI 调用）的最终执行入口**。无论上层使用的是 `CallStaticVoidMethod` 还是 `CallObjectMethod` 等 JNI 函数，内部都会汇聚到 `ArtMethod::Invoke`。
 
**Hook 价值**：在 `Invoke` 处挂钩，相当于在**方法执行的总闸门**上安装了监控。通过解析传入的 `ArtMethod*` 参数，可以获取正在执行的方法信息；结合返回地址，还可以捕获执行结果。

**风险提示**：这是 ART 中调用频率最高的函数之一，Hook 它会产生**巨大的性能开销**和日志洪流。务必配合精确的过滤条件（如仅监控特定类的方法）使用，否则可能导致应用卡死或 ANR。

`ArtMethod::Invoke`函数原型大致如下（基于 AOSP 常见实现）
```c
void ArtMethod::Invoke(
	
    Thread* self,           // args[0]
    uint32_t* args,         // args[1]：参数数组（含 receiver）
    uint32_t args_size,     // args[2]
    JValue* result,         // args[3]：返回值存储位置
    const char* shorty      // args[4]
);
```
但在frida实际的hook参数中并不是这个顺序，因为`ArtMethod::Invoke`属于是类中的非静态函数，第一个参数默认是对象本身，所以实际`Interceptor.attach` hook到的`args`顺序因该是这样：
```c
	ArtMethod* thiz,         // args[0] 对象本身
    Thread* self,           // args[1]
    uint32_t* args,         // args[2]：参数数组（含 receiver）
    uint32_t args_size,     // args[3]
    JValue* result,         // args[4]：返回值存储位置
    const char* shorty      // args[5]
```

然后在我们hook到了`ArtMethod::Invoke`后我们可以通过`libart.so`提供的`ArtMethod::PrettyMethod`去解析ArtMethod结构体，得到对应函数的信息。
`ArtMethod::PrettyMethod`函数原型大致如下：
1. 非静态
```c
std::string ArtMethod::PrettyMethod(bool with_signature);
```
2. 静态
```c
static std::string ArtMethod::PrettyMethod(ArtMethod* artMethod, bool with_signature);
```
这里要注意的是函数返回值类型是`std::string`, 在主流 ABI（如 System V AMD64 与 MSVC x64）中，返回 `std::string` 的函数在底层会多出一个第一个传入参数，这是一个指向调用者分配的返回存储区的隐藏指针。

`std::string` 拥有**非平凡的拷贝构造函数与析构函数**，因此在 C++ ABI 中被归类为**非平凡类型（non-trivial type）**。对于这类返回类型，编译器不能像返回 `int` 那样简单地把它塞进寄存器，因为：

- 对象在构造、析构、异常栈展开期间**必须有明确的内存地址**。
    
- 返回值的构造与销毁责任不能简单通过寄存器位拷贝来完成。
    
因此，ABI 规定这类对象**通过“不可见引用”（invisible reference）传递或返回**，即在函数签名中替换为一个指针。
返回 `std::string` 这类类类型对象时，调用约定的核心变化在于：**返回值不再通过 `EAX/RAX` 寄存器直接带回，而是通过一个由调用者提供的"隐藏返回指针"来填充**。这个机制通常被称为 **sret（structure return）**。

而对于类的静态和非静态而言，非静态函数会将对象作为隐藏参数传入，而非静态函数则是显示声明了这个对象参数，所以两者本质一样的。
所以`ArtMethod::PrettyMethod`在底层上的传入参数顺序为：
```c
void PrettyMethod( std::string* output, ArtMethod* this_ptr, bool with_signature );
```
output存储`std::string`类型返回值字符串，`this_ptr`为调用的ArtMethod对象，`with_signature`表示是否包含签名。
我们在得到PrettyMethod的地址后，就可以`new NativeFunction`主动调用获取方法信息了

hook脚本如下:
```js
var methodInvokeAddr = null; 
var prettyMethodAddr = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        if (!mod.name.includes("libart")){
            return;
        }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("_ZN3art9ArtMethod6InvokeEPNS_6ThreadEPjjPNS_6JValueEPKc")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                methodInvokeAddr = sym.address;
            }
            if (sym.name.includes("_ZN3art9ArtMethod12PrettyMethodEPS0_b")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                prettyMethodAddr = sym.address;
            }
        })
    })

    var PrettyMethod = new NativeFunction(prettyMethodAddr, 'pointer', ['pointer', 'pointer', 'int']);

    Interceptor.attach(methodInvokeAddr, {
        onEnter: function(args){
            // C++ this 指针 这里是ArtMethod对象
            let artMethod = args[0];

            // ART Thread*
            let thread = args[1];

            // 方法参数
            let methodArgs = args[2];

            // 参数长度
            let argsSize = args[3].toUInt32();

            // 返回值
            let result = args[4];

            // Shorty 描述符
            let shorty = args[5];

			
            let output = Memory.alloc(24);
            PrettyMethod(output, artMethod, 1);
            let methodInfo = readStdString(output);
            // 过滤
            if (!methodInfo.includes("com.example")){
                return;
            }

            console.log("---------------Invoke-----------------");
            console.log("ArtMethod:", artMethod);
            console.log("Thread:", thread);
            console.log("Method Args:", methodArgs);
            console.log("Args Size:", argsSize);
            console.log("Result:", result);

            if (!shorty.isNull()) {
                console.log("Shorty:", shorty.readCString());
            }
        
            console.log(methodInfo);

        },
        onLeave: function(retval){

        }
    })


}

function readStdString(p) {
    let flag = p.readU8();

    if ((flag & 1) === 0) {
        let length = flag >> 1;
        return p.add(1).readUtf8String(length);
    }

    let length = p.add(8).readU64().toNumber();
    let data = p.add(16).readPointer();

    if (data.isNull() || length > 4096) {
        throw new Error("Invalid std::string");
    }

    return data.readUtf8String(length);
}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```
不同设备上`ArtMethod::Invoke`和`ArtMethod::PrettyMethod`符号信息可能不同，自行根据实际情况修改。
后续可通过实际情况打印参数和返回值。
(仅在mumu模拟器Android12版本下测试成功)





## 脱壳相关hook

### `art::DexFile::OpenCommon`
常用于hook脱去dex文件的整体加固。
在 Android ART 运行时加载 Dex 文件的过程中，`Open`、`OpenMemory` 与 `OpenCommon` 是三个位于 `libart.so` (或 Android 10+ 的 `libdexfile.so`) 中的核心 C++ 静态成员函数。它们共同构成了 Dex 文件从文件路径或内存映射解析为 `DexFile` 对象的完整调用链路。

根据入口不同，调用关系分为两条路径，但最终都汇聚于 `OpenCommon`：
```c
路径一（从文件加载）：
DexFile::Open(filename, ...) 
    └──> 内部完成文件映射 -> DexFile::OpenCommon(base, size, ...)
路径二（从内存加载）：
DexFile::OpenMemory(base, size, ...) 
    └──> 直接调用 -> DexFile::OpenCommon(base, size, ...)
```
无论是从磁盘文件还是内存加载，**`OpenCommon` 都是唯一真正负责实例化 `DexFile` 对象的出口**。

不同安卓版本的`OpenCommon`可能在不同的so文件中。
`OpenMemory` 的符号在 Android 10 及以上逐渐迁移至 `libdexfile.so`，且名称可能发生变化。Android10以下的版本则可能在`libart.so`中

```c
std::unique_ptr<DexFile> DexFile::OpenCommon(
    const uint8_t* base,            // [输入] Dex 文件在内存中的起始地址，同时也是文件头 (Header) 的指针。
    size_t size,                    // [输入] Dex 文件在内存中的总大小（字节数）。
    const std::string& location,    // [输入] Dex 文件的位置标识（通常为路径或描述），用于日志记录和错误提示。
    uint32_t location_checksum,     // [输入] location 字符串的校验和，用于验证位置信息的完整性。
    const OatDexFile* oat_dex_file, // [输入] 关联的 OatDexFile 对象指针。若不是从 OAT 文件加载，通常传入 kNoOatDexFile。
    bool verify,                    // [输入] 是否对 Dex 文件进行结构验证（如检查各数据区偏移量是否合法等）。
    bool verify_checksum,           // [输入] 是否验证 Dex 文件头的校验和（adler32）。
    std::string* error_msg,         // [输出] 错误信息输出参数。若函数执行失败，详细错误信息将写入此字符串。
    VerifyResult* verify_result     // [输出] 验证结果输出参数。用于返回详细状态（如 kVerifySucceeded, kVerifyFailed 等）。
)
```
根据上面hook `ArtMethod::Invoke`的经验，在实际`Interceptor.attach`的`onEnter`传入参数`args`中，`args[1]`为dex文件基址，`args[2]`为dex文件在内存中大小。根据这两个参数把文件dump到app数据目录下
hook脚本如下
```js

var openCommonAddr = null; 

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        // if (!mod.name.includes("libdexfile")){
        //     return;
        // }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("_ZN3art13DexFileLoader10OpenCommonEPKhmS2_mRKNSt3__112basic_stringIcNS3_11char_traitsIcEENS3_9allocatorIcEEEEjPKNS_10OatDexFileEbbPS9_NS3_10unique_ptrINS_16DexFileContainerENS3_14default_deleteISH_EEEEPNS0_12VerifyResultE")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                openCommonAddr = sym.address;
            }
        })
    })

    if (openCommonAddr === null){
        return;
    }

    Interceptor.attach(openCommonAddr, {
        onEnter: function(args){
            let dexBegin = args[1];
            let dexSize = args[2].toUInt32();
            let fileName = "/data/user/0/com.example.try0/dump_" + dexBegin.toString().replace("0x", "") + ".dex";
            console.log("dump file: " + fileName);
            let file = new File(fileName, "wb");
            file.write(dexBegin.readByteArray(dexSize));
            file.flush();
            file.close();
        },
        onLeave: function(retval){
        }
    })
    
}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```
(仅在mumu模拟器Android12版本下测试成功)




### `art::ClassLinker::DefineClass`
**作用**：将 DEX 文件中定义的类加载并链接到运行时中。

**Hook 价值**：同样是脱壳的重要切入点。在类被定义的时刻，可以获取到对应的 `DexFile` 对象，进而提取数据。对于使用自定义 ClassLoader 或加固壳的应用，Hook `DefineClass` 或更底层的 `ClassLinker::FindClass` 是绕过壳的类加载拦截、获取原始 DEX 的手段之一。

Android12下的方法原型，不同Android版本参数声明可能不同
```js
ObjPtr<mirror::Class> ClassLinker::DefineClass(Thread* self, //ART 内部指针
	const char* descriptor, // 描述符字符串，描述类信息
	size_t hash,            // 描述符的预先计算哈希值。
	Handle<mirror::ClassLoader> class_loader, //加载该类的 ClassLoader 的 Handle 包装
	const DexFile& dex_file,               // 该类定义所在的 DEX 文件引用。
	const dex::ClassDef& dex_class_def);   // DEX 中的 ClassDef 结构，是 dex_file 内该类定义的“目录项”
```
hook到DefineClass后通过参数`args[2]`(描述符字符串)过滤类，然后再解析参数`args[5]`(DexFile&对象引用)dump出dex文件。
在不同Android版本DexFile对象内存布局也可能不一样，所以我们无法直观的看到`args[5]`指向的内存中哪个是指向dex文件的指针。解决办法是逐个尝试，如果某个指针指向的内存符合dex文件结构（以`dex`魔术字节开头，文件大小等无异常），则认定该指针为dex文件指针, 指向dex文件在内存中的首地址。
```js
const MAX_DEX_SIZE = 128 * 1024 * 1024;
const SCAN_SIZE = 0x100;
var defineClassAddr = null; 

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("DefineClass") && sym.name.includes("ClassLinker")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                defineClassAddr = sym.address;
            }
        })
    })

    Interceptor.attach(defineClassAddr, {
        onEnter: function(args){
            let classInfo = args[2].readCString();
            if ((classInfo.indexOf("com/blackmanba") !== -1) || (classInfo.indexOf("com/example") !== -1)){
                console.log("------------------------");
                console.log(classInfo);
                let result = findDex(args[5]);
                let fileName = "/data/user/0/com.example.try0/dump_" + result.base.toString().replace("0x","") + ".dex";
                console.log("dump file: " + fileName);
                let file = new File(fileName, "wb");
                file.write(result.base.readByteArray(result.size));
                file.flush();
                file.close();
                console.log("--------------------------");
            }
        },
        onLeave: function(retval){

        }
    })
}

function validateDex(base) {
    try {
        const range = Process.findRangeByAddress(base);

        if (range === null || !range.protection.includes('r')) {
            return null;
        }

        if (base.add(0x70).compare(range.base.add(range.size)) > 0) {
            return null;
        }

        const magic = base.readCString(4);

        if (magic !== 'dex\n') {
            return null;
        }

        const size = base.add(0x20).readU32();
        const headerSize = base.add(0x24).readU32();
        const endianTag = base.add(0x28).readU32();

        if (size < 0x70 || size > MAX_DEX_SIZE) {
            return null;
        }

        if (headerSize < 0x70 || headerSize > size) {
            return null;
        }

        if (endianTag !== 0x12345678) {
            return null;
        }

        // Verify the full region is readable, even if it
        // crosses multiple memory mappings.
        let current = base;
        let remaining = size;

        while (remaining > 0) {
            const r = Process.findRangeByAddress(current);

            if (r === null || !r.protection.includes('r')) {
                return null;
            }

            const available = r.base.add(r.size)
                .sub(current).toUInt32();

            if (available === 0) {
                return null;
            }

            const step = Math.min(remaining, available);

            remaining -= step;
            current = current.add(step);
        }

        return size;

    } catch (e) {
        return null;
    }
}

function findDex(dexFile) {
    for (let offset = 0; offset < SCAN_SIZE;
         offset += Process.pointerSize) {

        try {
            const candidate = dexFile.add(offset).readPointer();

            if (candidate.isNull()) {
                continue;
            }

            const size = validateDex(candidate);

            if (size !== null) {
                return {
                    base: candidate,
                    size: size,
                    offset: offset
                };
            }
        } catch (e) {
            // Ignore unreadable candidates.
        }
    }

    return null;
}

function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```
(仅在mumu模拟器Android12版本下测试成功)









## 字符串相关hook


#### `art::JNI::NewStringUTF/GetStringUTFChars`
**作用**：一个是Native 代码通过 JNI 创建 Java `String` 对象的标准函数。另一个是从Java`String`对象引用中返回`const char*`类型字符串的标准函数。

**Hook 价值**：在**算法逆向**中极为常用。当 Native 层计算出签名、密钥或解密明文后，往往通过 `NewStringUTF` 回传给 Java 层。或者是利用`GetStringUTFChars`从java层获取关键字符串。Hook 该函数可以直接打印出这些敏感字符串，快速定位算法输出点。

```js
var newStringUTFAddr = null; 
var getStringUTFCharsAddr = null;

function hookNative(){
    Process.enumerateModules().forEach(mod =>{
        // if (!mod.name.includes("libdexfile")){
        //     return;
        // }
        mod.enumerateSymbols().forEach(sym =>{
            if (sym.name.includes("NewStringUTF") && !sym.name.includes("b0") && !sym.name.includes("CheckJNI") && !sym.name.includes("prev_bad_input_time")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                newStringUTFAddr = sym.address;
            }
            if (sym.name.includes("GetStringUTFChars") && !sym.name.includes("b0") && !sym.name.includes("CheckJNI")){
                console.log(`${mod.name}: ${sym.name} @ ${sym.address}`);
                getStringUTFCharsAddr = sym.address;
            }
        })
    })

    Interceptor.attach(newStringUTFAddr, {
        onEnter: function(args){
            console.log(`NewStringUTF: ${args[1].readUtf8String()}`);
        },
        onLeave: function(retval){

        }
    })

    Interceptor.attach(getStringUTFCharsAddr, {
        onEnter: function(args){
        },
        onLeave: function(retval){
            console.log(`GetStringUTFChars: ${retval.readUtf8String()}`)
        }
    })

    
}



function main(){
    Java.perform(function(){
        hookNative();
    })
}

main();
```




## 获取函数调用栈
`Thread.backtrace()` 是 Frida 中用于捕获 **当前线程 Native 调用栈** 的核心 API。它返回一组内存地址，这些地址代表了函数调用链上的返回地址。要获得可读的函数名或模块信息，通常需要配合 `DebugSymbol.fromAddress()` 或 `ModuleMap` 进行符号化解析。

###  基本语法与参数

```js
Thread.backtrace([context, backtracer])
```

| 参数                    | 说明                                                                               |
| --------------------- | -------------------------------------------------------------------------------- |
| **`context`** (可选)    | 一个 `CpuContext` 对象，通常传入 Interceptor 回调中的 `this.context`。如果不提供，默认从**当前执行位置**开始回溯。 |
| **`backtracer`** (可选) | 指定回溯算法，可选 `Backtracer.ACCURATE` 或 `Backtracer.FUZZY`。不填时默认为 `ACCURATE`。          |

**返回值**：一个 `NativePointer` 数组，数组中的每个指针都是一个调用栈帧的地址。**数组索引 0 是最近的调用者**，依次向外层回溯。

### 两种回溯器的选择

`backtracer` 参数的选择直接影响到回溯的准确性和完整性：

- **`Backtracer.ACCURATE`（精确模式）**：默认值。它基于**帧指针（Frame Pointer, FP）** 链进行遍历，结果通常更精确。但在编译器开启优化（如 `-O2`）省略帧指针时，可能会失效或产生截断。[](https://ask.csdn.net/questions/9024834#1)
    
- **`Backtracer.FUZZY`（模糊模式）**：**扫描整个栈内存**来寻找可能属于代码段的返回地址。它的优点是**兼容性更好**，在帧指针缺失时仍可能捕获到调用链，但结果**可能包含误报或无关的地址**。在一些示例中，为了获得“更全面的结果”，会选用 `FUZZY` 模式。
    

### 用法

`Thread.backtrace()` 返回的只是裸地址，必须将其转换为人类可读的信息才有实际价值。主要有两种方式：

#### 一：使用 `DebugSymbol.fromAddress()`

这是最直接的方式，能将地址解析为**模块名、函数名和偏移量**。

```js
const backtrace = Thread.backtrace(this.context, Backtracer.ACCURATE)
    .map(DebugSymbol.fromAddress)
    .join('\n');
console.log(backtrace);
```



#### 二：使用 `ModuleMap`

在某些平台（如 iOS）上，`DebugSymbol.fromAddress()` 可能表现不佳甚至导致崩溃。此时，可以退而求其次，仅将地址映射到其所属的**模块名**。

```js
const moduleMap = new ModuleMap();
const backtrace = Thread.backtrace(this.context, Backtracer.ACCURATE)
    .map(addr => moduleMap.get(addr)?.name || 'unknown')
    .join('\n\t');
```

这种方式的信息量较少（只有模块名），但胜在稳定。

### 示例
以下是一个 Hook Native 函数并打印其调用栈的典型脚本：

```js
// Hook 目标函数
const targetFunc = Module.getExportByName(null, 'target_function');
Interceptor.attach(targetFunc, {
    onEnter: function (args) {
        console.log("[*] target_function 被调用，调用栈：");
        
        // 1. 捕获调用栈地址
        const addresses = Thread.backtrace(this.context, Backtracer.ACCURATE);
        
        // 2. 符号化并格式化输出
        const stack = addresses.map(addr => {
            const symbol = DebugSymbol.fromAddress(addr);
            // 输出格式：地址 -> 模块名!函数名+偏移
            return `  ${addr} -> ${symbol.moduleName}!${symbol.name}+${symbol.offset}`;
        }).join('\n');
        
        console.log(stack);
    }
});
```


### 问题
在实际使用过程中感觉不够准确，不能有效打印调用栈。比如hook了`libart.so`导出函数`NewStringUTF`，使用此方法打印调用栈时并没有回溯到真实模块处，仅仅回溯到了自身`libart.so`层。










