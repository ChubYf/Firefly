---
title: frida在java层hook
published: 2026-08-18
description: frida在java层hook
image: ./cover.jpg
tags: [frida]
category: frida
draft: false
---


# 前置知识

## frida的java桥(frida-java-bridge)
我们的hook脚本是通过javascript写的，而我们的app运行在安卓虚拟机里(ART/Dalvik)，运行时执行的代码是java的类和方法，那么frida是怎么连接这两者的呢，答案是frida-java-bridge。

它本质上是一套用 JavaScript 编写的绑定层，架设在你的 JS 脚本与目标进程的 Java 运行时（ART/Dalvik 或标准 JVM）之间。通过它，你可以像操作普通 JS 对象一样，动态地**查找、调用、替换和创建** Java 类与方法，而无需关心底层的 JNI 和运行时细节



## frida-java-bridge提供的Java api
`frida-java-bridge` 提供的 Java API 围绕一个核心的全局对象 `Java` 展开。按功能领域可以清晰地划分为几个组别，从环境控制到底层 JNI 操作，构成了一个完整的运行时操控工具箱。

###  环境控制与执行上下文

这类 API 负责与 Java 运行时建立连接，确保你的脚本能在一个正确的上下文中操作 Java 对象。

- **`Java.perform(fn)`**：**最核心的入口函数**。Frida 的 JS 脚本运行在一个独立线程上，并未附着到 Java 虚拟机。`Java.perform(fn)` 的作用是将当前线程**附加到目标的 Java VM**，然后执行你传入的回调函数 `fn`。几乎所有对 Java 类的操作都必须包裹在此回调内，否则会触发线程未附着的错误。

- **`Java.available`**：一个布尔值，用于检测当前进程是否加载了 Java 运行时（ART/Dalvik 或 JVM）。这是使用任何其他 Java API 的前提，如果不为 `true`，其他调用可能导致崩溃。

- **`Java.performNow(fn)`**：与 `perform` 类似，但行为更严格。如果 Java VM 尚未就绪，`perform` 会等待，而 `performNow` 会立即抛出错误，适用于你确信 VM 已就绪或希望快速失败的场景。
    
- **`Java.scheduleOnMainThread(fn)`**：将 `fn` 调度到 Android 的**主线程（UI 线程）** 上执行。当需要操作 UI 或调用某些要求在主线程运行的方法时，此 API 是必需的。
    
- **`Java.isMainThread()`**：返回当前执行线程是否为主线程。
    
- **`Java.androidVersion`**：返回当前 Android 系统的版本号字符串。


###  类操作与类型系统

这类 API 负责获取、创建和转换 Java 类与对象。

- **`Java.use(className)`**：获取指定类的 **Wrapper（包装器）** 对象。这个 Wrapper 是你与该类交互的句柄，可以用来访问静态方法、字段，或替换方法实现。但它**不是类的实例**。
    
- **`Java.cast(handle, klass)`**：将一个底层的 Java 对象句柄（`handle`）转换为指定类（`klass`，由 `Java.use` 获得）的 Wrapper。当你从字段或返回值中得到一个 `Object` 引用，但需要调用其特定类型的方法或者打印/修改其特定类型的信息时使用，如将返回值获取的`Object`引用转化成数组输出。
    
- **`Java.array(type, values)`**：创建 Java 数组。`type` 参数是数组的**组件类型**（如 `"int"` 或 `"java.lang.String"`），而非数组类型本身。
    
- **`Java.retain(obj)`**：创建一个**全局 JNI 引用**，防止 Java 对象在你于 JS 侧使用完毕前被垃圾回收（GC）。这对于需要跨较长时间持有对象的场景至关重要。
    
- **`Java.registerClass(spec)`**：**动态注册一个全新的 Java 类**。你提供一个规范对象（`spec`），描述类名、实现的接口、继承的父类、字段和方法。Frida 会在内部生成 DEX 字节码并加载，然后将你指定的 JS 函数绑定为对应 Java 方法的原生实现。


### 实例搜索与枚举

这类 API 用于发现和操作内存中已经存在的对象实例或已加载的类。

- **`Java.choose(className, callbacks)`**：扫描 Java 堆，**枚举所有指定类的活跃实例**。`callbacks` 对象包含 `onMatch(instance)`（对每个实例调用）和 `onComplete()`（枚举完成时调用）。在 `onMatch` 中返回 `"stop"` 可以提前终止枚举。
    
- **`Java.enumerateLoadedClasses(callbacks)`**：异步枚举当前所有已加载的 Java 类。`callbacks` 包含 `onMatch(className)` 和 `onComplete()`。
    
- **`Java.enumerateLoadedClassesSync()`**：上述 API 的**同步版本**，直接返回一个包含所有已加载类名的数组。


### ClassLoader类加载器与动态加载

对于插件化或加固应用，类可能由不同的 ClassLoader 加载，这些 API 提供了应对能力。

- **`Java.enumerateClassLoaders(callbacks)` / `Java.enumerateClassLoadersSync()`**：枚举运行时中所有活跃的 `ClassLoader` 实例。
    
- **`Java.classFactory`**：当前默认使用的 `ClassFactory`，它绑定到主 `ClassLoader`。通过修改其 `loader` 属性可以全局切换类加载器。
    
- **`Java.ClassFactory.get(loader)`**：为特定的 `ClassLoader` **创建一个独立的 `ClassFactory`**。这是比全局切换更安全的方式，可以避免不同类加载器环境之间的干扰。



### 动态代码加载与底层控制

这类 API 提供了加载外部 DEX 或进行底层 JNI 调用的能力。

- **`Java.openClassFile(filePath)`**：打开一个外部的 **DEX 文件**，并可以随后加载其中的类，常用于动态注入额外的代码逻辑。
    
- **`Java.vm`**：暴露底层的 `JavaVM` 对象，允许你直接调用 JNI 函数进行更底层的操作。



### 性能与调试

- **`Java.deoptimizeEverything()`**：强制 Android ART 运行时**关闭所有 JIT 编译**，回退到纯解释执行模式。这会使 Hook 更可靠（因为避免了 JIT 内联导致的问题），但会**极大地降低性能**，仅应作为最后手段。
    
- **`Java.deoptimizeBootImage()`**：仅对 boot image 中的方法关闭 JIT，影响范围比 `deoptimizeEverything` 小。
    
- **`Java.backtrace()`**：用于获取当前的 Java 调用栈信息，便于调试。
    
- **`WeakRef.bind(value, fn)` / `WeakRef.unbind(id)`**：用于监控 JS 侧对象的垃圾回收时机，在构建语言绑定时可能有用。




## 类包装器Wrapper
`Java.use()` 返回的 **Wrapper（包装器）** 是你与一个 Java 类交互的核心句柄。它本质上是 Frida 在 JavaScript 侧构建的一个**动态代理（Proxy）对象**，它并不持有 Java 对象实例，而是封装了对底层 Java 类的引用和反射能力.


### Wrapper 的本质：一个动态代理

当你调用 `Java.use("com.example.Target")` 时，Frida 并没有立即将整个类的所有方法都暴露出来。相反，它通过 JavaScript 的 `Proxy` 机制创建了一个轻量级的代理对象。

- **懒加载（Lazy Resolution）**：只有当你首次访问某个属性（如 `Target.methodA`）时，代理的 `get` 陷阱才会被触发，进而调用内部的 `$find` 方法去目标类中查找该方法，并构建对应的“方法分发器”。这种设计使得 Wrapper 的初始化非常高效。
    
- **双面性**：同一个 Wrapper 既可以作为**类级别的操作入口**（用于访问静态成员、Hook 方法、创建实例），其产生的**实例对象**也继承了类似的代理能力，用于操作具体的对象状态。


### 核心内置属性与方法

Wrapper 上有一系列以 `$` 开头的内置属性和方法，它们是 Frida 提供的“元操作”接口。

| 成员                         | 类型       | 描述                                                        |
| -------------------------- | -------- | --------------------------------------------------------- |
| **`$className`**           | String   | 获取该 Wrapper 对应的完整 Java 类名字符串。                             |
| **`class`**                | Wrapper  | 返回代表 `java.lang.Class` 的 Wrapper，可用于进一步反射操作。              |
| **`$ownMembers`**          | Array    | 返回一个包含该类自身所有成员（方法和字段）名称的数组，是解决名称冲突的利器。                    |
| **`$super`**               | Wrapper  | 获取父类的 Wrapper，常用于在动态创建类或 Hook 时调用父类方法（非虚分派）。              |
| **`$new(...)`**            | Function | **创建并初始化**一个新实例，等价于 Java 的 `new` 关键字。                     |
| **`$alloc()`**             | Function | **仅分配**内存但不调用构造函数，返回一个“未初始化”的实例。                          |
| **`$init(...)`**           | Function | 代表**构造函数**。既可以用于**Hook**构造过程，也可以在 `$alloc()` 后手动调用以完成初始化。 |
| **`$dispose()`**           | Function | 显式释放该 Wrapper（或其实例）所占用的底层资源，加速垃圾回收。                       |
| **`$isSameObject(other)`** | Function | 判断两个 Wrapper 是否指向**同一个**底层 Java 对象。                       |


### 方法操作：Hook 与调用的基石
Wrapper 将 Java 方法暴露为它的属性。当你访问 `Wrapper.methodName` 时，得到的是一个**方法分发器（Method Dispatcher）**，它管理着该方法的所有重载版本。

- **`.implementation`**：这是实现 Hook 的核心属性。为其赋值一个 JS 函数即可替换原方法逻辑；赋值为 `null` 则撤销 Hook。
    
- **`.overload(...)`**：当方法存在重载时，必须通过此方法指定参数类型来定位具体的版本，例如 `Wrapper.method.overload('java.lang.String', 'int')`。（可以让frida直接运行报错，报错信息包含了可能要重载的类型，我们可以根据这个复制粘贴补充)
    
- **`.overloads`**：一个数组，包含该方法的所有重载版本，便于批量 Hook。
    
- **`.call(thisObj, ...args)`** / **`.apply(thisObj, args)`**：在**保持原方法逻辑不变**的情况下，以指定的 `this` 上下文主动调用该方法。常用于在 Hook 中调用原始实现。(等价于this.methodName(args))



### 实例创建：`$new`、`$alloc` 与 `$init` 的区别

这是最容易混淆的一组概念，它们对应实例化过程的不同阶段。

- **`$new(...)`**：**一步到位**。它相当于 Java 的 `new` 关键字，内部会先分配内存，然后自动调用对应的 `$init` 完成初始化，最终返回一个可直接使用的实例。
    
- **`$alloc()`**：**只分配，不初始化**。它仅分配对象内存，但**不会**调用构造函数，返回一个所有字段均为默认值的“裸”实例。
    
- **`$init(...)`**：**构造函数本身**。它的主要用途是 **Hook 构造过程**（通过设置 `.implementation`）。你也可以在 `$alloc()` 之后手动调用 `Wrapper.$init.call(instance, ...)` 来完成初始化，这给了你拆分实例化步骤的灵活性。
    


### 字段访问的特殊规则

通过 Wrapper 访问 Java 字段时，行为与普通 JS 属性不同。

- **字段也是 Wrapper**：直接访问 `instance.fieldName` 得到的是一个**字段的包装对象**，而非字段的值。
    
- **必须使用 `.value`**：要读取或修改字段的实际值，必须操作该包装对象的 `.value` 属性。
    
```javascript
    // 读取
    var token = instance.authToken.value;
    // 写入
    instance.authToken.value = "new_token";
```
    
- **静态字段**：通过类 Wrapper 直接访问，同样需要使用 `.value`：`Wrapper.STATIC_FIELD.value`。


### 名称冲突与反射逃生舱

- **名称冲突**：如果 Java 类中同时存在同名的**字段**和**方法**（如 `name` 和 `name()`），Frida 会在其中一个名称后添加下划线（如 `name_`）来消除歧义。你可以通过 `Wrapper.$ownMembers` 来查明实际的访问器名称。

- **反射逃生舱**：Wrapper 是构建在反射之上的便捷层。如果遇到无法直接访问的成员，可以**完全绕过 Wrapper**，直接使用 Java 反射 API。例如，通过 `Java.cast(Wrapper.class, ClassWrapper)` 获取 `Class` 对象，然后调用 `getDeclaredFields()` / `getDeclaredMethods()`，并配合 `setAccessible(true)` 来访问私有成员。


### 动态创建类的 Wrapper

`Java.registerClass(spec)` 在运行时创建一个全新的 Java 类，并返回该类的 Wrapper。这个 Wrapper 同样遵循上述所有规则，并且有一些额外特性：

- **构造函数**：在 `spec` 中使用 `$init` 来定义构造函数，支持多个重载。
    
- **父类调用**：如果 `spec` 指定了 `superClass`，在方法实现中可以通过 `this.$super.methodName(...)` 来调用父类方法。
    
- **字段与常量**：`spec` 中定义的字段，在 JS 实现中通过 `this.fieldName.value` 访问。
    








# 基本hook方法
## hook框架模板
当需要编写多个hook函数时推荐这么写
```js
function hook(){

}

function main(){
	Java.perform(function(){
		hook();
	});
}
setImmediate(main);
```
如果只是简单的测试一个hook函数可以直接Java.perform()包裹代码
```js
Java.perform(function(){

});
```


## hook非静态方法

例如目标类的方法：
假设类为"com.example.User"
```java
public String getInfo(String name, int age)
```

Hook：

```javascript
Java.perform(function () {
    var User = Java.use("com.example.User");

    User.getInfo.implementation = function (name, age) {
        console.log("[getInfo] name = " + name);
        console.log("[getInfo] age  = " + age);
        // 调用原始实现 (可以选择不调用原始方法，具体看情况)
        var result = this.getInfo(name,age); //或者getInfo.call(this, name, age);

        console.log("[getInfo] result = " + result);
        return result; // 可以自定义返回值，具体看情况
    };
});
```



## hook静态方法
其实hook非静态和静态方法是一样的，两者主要的差异在主动调用上。

目标：
类com.dodonew.online.util.Utils
```java
public static String md5(String input)
```
hook:
```javascript
Java.perform(function () {
    var Utils = Java.use("com.dodonew.online.util.Utils");
    Utils.md5.implementation = function (input) {
        console.log("[md5] input = " + input);
        
        // 静态方法调用原始实现时，可将类包装器作为 receiver
        // 调用原始实现 (可以选择不调用原始方法，具体看情况)
        var result = this.md5(input); //或者md5.call(Utils, input);

        console.log("[md5] result = " + result);
        return result; // 可以自定义返回值，具体看情况
    };
});
```




## hook重载方法

Java 类型名称必须与真实签名一致：
假设目标类为com.example.User
有两个重载方法: test(String str, int num, boolean v)和test(String str)
hook test(String str, int num, boolean v)
```javascript
Java.perform(function(){
	// 目标类: User, 方法:test
	var User = Java.use("com.example.User")
	var method = User.test.overload("java.lang.String","int","boolean");
	method.implementation = function(str, num, bool){
		console.log("str: " + str + "num: " + num + "bool: " + boolean);
	}
});
```
hook test(String str)
```JavaScript
Java.perform(function(){
	// 目标类: User, 方法:test
	var User = Java.use("com.example.User")
	var method = User.test.overload("java.lang.String");
	method.implementation = function(str){
		console.log("str: " + str);
	}
});
```
常见类型：

|Java 类型|Frida 类型|
|---|---|
|`boolean`|`"boolean"`|
|`byte`|`"byte"`|
|`char`|`"char"`|
|`short`|`"short"`|
|`int`|`"int"`|
|`long`|`"long"`|
|`float`|`"float"`|
|`double`|`"double"`|
|`String`|`"java.lang.String"`|
|`Object`|`"java.lang.Object"`|
|`byte[]`|`"[B"`|
|`int[]`|`"[I"`|
|`String[]`|`"[Ljava.lang.String;"`|
|自定义类|`"com.example.User"`|

二维数组：
```text
byte[][]   → [[B
int[][]    → [[I
String[][] → [[Ljava.lang.String;
```

小技巧：
可以先不写.overload让frida报错，然后根据报错信息提供的不同方法签名选择复制粘贴到代码中




## hook构造函数
`$init`表示构造函数
```js
Java.perform(function(){
    var User = Java.use("com.example.User");
    //修改类的构造函数的实现，$init表示构造函数
    User.$init.overload('java.lang.String').implementation = function(str){
        console.log(str);
        str = "test";
        this.$init(str);
    }
});

```




## hook内部类
比如在com.example.User类中包含一个内部类innerClass
用$拼接该内部类名字获取类包装器Wrapper
```js

Java.perform(function(){
	//内部类
	var innerClass = Java.use("com.example.User$innerClass");
	console.log(innerClass);
	innerClass.$init.implementation = function(){
		console.log("eeeeeeee");
	}

});


```



## hook匿名类
匿名类通常类似：
```text
com.example.User$1
com.example.User$2
com.example.User$3
```
跟内部类同理
```js
Java.perform(function(){
	var User1 = Java.use("com.example.User$1");
	console.log(User1);
	User1.$init.implementation = function(){
		console.log("eeeeeeee");
	}

});
```




## 主动调用
分为静态方法和非静态方法两种情况

### 静态方法
假如有一个类com.example.User和一个静态方法public static String test(String str);
通过类名直接调用该方法
```js
Java.perform(function(){
	var User = Java.use("com.example.User");
	var result = User.test("test");
	console.log("result: " + result);
});
```


### 非静态方法
假如有一个类com.example.User和一个静态方法public String test(String str);
需要通过类包装器使用`$new`创建该类的对象后再调用方法。
```js
Java.perform(function(){
	var User = Java.use("com.example.User");
	var user = User.$new(); //看情况传入构造函数的参数
	var result = user.test("test");
	console.log("result: " + result);
});
```




## 获取和修改字段
字段通过 `.value` 读取和写入。

###  实例字段
需要通过类对象读取和修改
假设：
```java
private String username;
private int level;
```

Hook 中读取：
```javascript
Java.perform(function () {
    var User = Java.use("com.example.User");

    User.printInfo.implementation = function () {
        console.log("[username] " + this.username.value);
        console.log("[level] " + this.level.value);

        return this.printInfo();
    };
});
```

修改：
```javascript
this.username.value = "FridaUser";
this.level.value = 100;
```


### 静态字段
可以直接通过类名读取和修改
假设：
```java
public static boolean DEBUG;
public static String API_HOST;
```

```javascript
Java.perform(function () {
    var Config = Java.use("com.example.Config");

    console.log("[DEBUG] " + Config.DEBUG.value);
    console.log("[API_HOST] " + Config.API_HOST.value);

    Config.DEBUG.value = true;
    Config.API_HOST.value = "https://debug.example.com";
});
```

---

### 字段名和方法名冲突

如果 Java 类中同时存在：
```java
String name;
String name();
```
使用下划线区分字段：
```javascript
console.log(instance._name.value);
```








# 进阶使用1-(常见用法)

## 枚举所有已加载类
使用Java.enumerateLoadedClasses/Java.enumerateLoadedClassesSync异步枚举当前所有已加载的 Java 类
```js
function hook(){
    Java.enumerateLoadedClasses({
        onMatch: function(name){
            // 过滤类名
            if (name.indexOf("com.example.try0.MainActivity") != -1){
                console.log(name);
                var clazz = Java.use(name);
                var methods = clazz.class.getDeclaredMethods();
                console.log(methods);
            }
        },
        onComplete: function(){}
    })
}
function main(){
    Java.perform(function(){
        hook();
    });
}
setImmediate(main);
```



## 获取当前已存在的类对象示例
`Java.choose()` 会扫描 Java 堆，寻找目标类当前存活的实例。
```js

function hook(){
    Java.choose("com.example.try0.MainActivity",{
        onMatch: function(instance){
            console.log("instance: " + instance);
            // 通过已有实例主动调用方法
            var result = instance.stringFromJNI();
            console.log("result: " + result);
        },
        onComplete: function(){
        }
    })
}


function main(){
    Java.perform(function(){
        hook();
    });
}

setImmediate(main);
```



## 反射枚举方法并hook
获取类包装器Wrapper的`.class`属性返回代表 java.lang.Class的 Wrapper，然后通过反射`getDeclaredMethods`获取所有方法。
```js
function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity");
    var methods = MainActivity.class.getDeclaredMethods();
    for (let i = 0; i < methods.length; i++){
        var methodName = methods[i].getName();
        console.log(methodName);
        for (let j = 0; j < MainActivity[methodName].overloads.length; j++){
            MainActivity[methodName].implementation = function(){
                for (let k = 0; k < arguments.length; k++){
                    console.log(arguments[k]);
               }
                return this[methodName].apply(this, arguments);
            }
        }
    }
}

function main(){
    Java.perform(function(){
        hook();
    });
}

setImmediate(main);

```





## 反射枚举字段读取和修改
通过`getDeclaredFields`反射获取字段并打印字段名字
```javascript
function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity");
    var fields = MainActivity.class.getDeclaredFields();
    for (let i = 0; i < fields.length; i++){
        console.log("fields[" + i + "]: " + fields[i].toString);
    }
}
function main(){
    Java.perform(function(){
        hook();
    });
}
setImmediate(main);
```

读取某个私有字段的值：
```javascript
Java.perform(function () {
    Java.choose("com.example.try0.MainActivity", {
        onMatch: function (instance) {
            const clazz = instance.getClass();
            const field = clazz.getDeclaredField("secret");

            field.setAccessible(true); // 将属性修改为可读写

            const value = field.get(instance);
            console.log("secret: " + value);
        },

        onComplete: function () {
        }
    });
});
```

修改：
```javascript
field.set(instance, "new-value");
```

 反射枚举对象字段和值
```js
 function dumpObjectFields(instance){
	 let clazz = instance.getClass();
	 console.log("\nclass: " + clazz.getName());
	 let fields = clazz.getDeclaredFields();
	 for (let i = 0; i < fields.length; i++){
		 let field = fields[i];
		 try{
			 field.setAccessible(true);
			 let value = field.get(instance);
			 console.log("   " + field.getName() + " = " + value); 
		 }catch (error){
			 console.log("   " + field.getName() + " error: " + error);
		 }
	 }
 }
```




## hook接口实现类
在Frida中，**接口（Interface）或抽象类本身定义的方法通常没有具体实现，无法直接Hook**。实际运行时，被调用的是其具体实现类中重写（Override）的方法。因此，核心策略是：**找到实际执行逻辑的实现类，然后Hook该类中的对应方法**。

1.如果已知接口实现类名，直接通过该类名hook即可。
2.如果实现类是静态编译的，但类名被混淆，可以遍历当前已加载的所有类，找出实现了目标接口的类。
```js
Java.perform(function () {
    var targetInterfaceName = "com.example.MyInterface";

    Java.enumerateLoadedClasses({
        onMatch: function (className) {
            try {
                var clazz = Java.use(className).class;
                var interfaces = clazz.getInterfaces();
                for (var i = 0; i < interfaces.length; i++) {
                    if (interfaces[i].getName() === targetInterfaceName) {
                        console.log("[+] 找到实现类: " + className);
                        // 在这里可以进一步Hook该实现类的方法
                        var ImplClass = Java.use(className);
                        // ... hook逻辑 ...
                    }
                }
            } catch (e) { /* 忽略无法加载的类 */ }
        },
        onComplete: function () {}
    });
});
```




## 循环定时hook
因为dex加固或者其他原因，有些类可能加载的比较晚，那么一开始hook的时候就会报错显示没有找到类。
我们可以循环hook，直到找到目标类的时候再停止循环。使用javascript原生的`setInterval`和`clearInterval`实现。
```js

function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity$2");
    console.log("find class");
    clearInterval(hookInterval);    // 清除循环
    MainActivity.onClick.overload('android.view.View').implementation = function(view){
        return this.onClick(view);
    }
}
function main(){
    Java.perform(function(){
        hook();
    });
    //com.example.try0.MainActivity$2.onClick
}

  
var hookInterval = setInterval(main, 300);// 每300毫秒hook一次
main();
```





## 处理自定义CLassLoader
有些应用使用插件框架、动态 DEX、加固壳或自定义 `ClassLoader`。此时：
```javascript
Java.use("com.example.DynamicClass");
```
可能报错：
```text
java.lang.ClassNotFoundException
```
Frida 可以枚举 ClassLoader，并使用特定加载器创建 `ClassFactory`。

```javascript
  
function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity");
    Java.enumerateClassLoaders({
        onMatch: function(loader){
            try{
                var factory = Java.ClassFactory.get(loader);
                var MainActivity = factory.use("com.example.try0.MainActivity");
                console.log("find class loader: " + loader);
                console.log("find class: " + MainActivity);
            }
            catch (error){
            }
        },
        onComplete: function(){
        }
    })

}
function main(){
    Java.perform(function(){
        hook();
    });
}

setImmediate(main);
```
也可以修改默认类加载器：
```javascript
Java.classFactory.loader = loader;

var MainActivity = Java.use(
    "com.example.try0.MainActivity"
);
```

但全局修改默认 loader 可能影响其他 Hook，因此更建议：

```javascript
var factory = Java.ClassFactory.get(loader);
var MainActivity = factory.use("com.example.try0.MainActivity");
```




## 将实例保存到 Hook 外部
普通 Java 对象包装器不适合直接长期保存在 Hook 外部。需要使用 `Java.retain()`：
```javascript
let savedInstance = null;

Java.perform(function () {
    var MainActivity = Java.use("com.example.MainActivity");
    MainActivity.onResume.implementation = function () {
        savedInstance = Java.retain(this);
        console.log("MainActivity retained");
        return this.onResume();
    };
});
```

之后主动调用：

```javascript
function callSavedInstance() {
    Java.perform(function () {
        if (savedInstance === null) {
            console.log("Instance not captured");
            return;
        }
        savedInstance.testMethod();
    });
}
```

完整代码
```js
let savedInstance = null;

function saveInstance(){
    var MainActivity = Java.use("com.example.MainActivity");
    MainActivity.onResume.implementation = function () {
        savedInstance = Java.retain(this);
        console.log("MainActivity retained");
        return this.onResume();
    };
}

function callSavedInstance() {
	if (savedInstance === null) {
		console.log("Instance not captured");
		return;
	}
	savedInstance.testMethod();
}

function main(){
	Java.perform(function(){
		saveInstance();
		callSavedInstance();
	});
}

setImmediate(main);
```



## 打印java调用栈
两种方法。
- 1.使用`Java.backtrace()`
Frida 官方提供 `Java.backtrace()` 获取当前线程 Java 调用栈。
```js
function printBacktrace(){
    var trace = Java.backtrace({limit: 30}); // 栈深度固定为 30
    console.log(
        trace.frames.map(function (frame) {
            return frame.className +
                "." +
                frame.methodName +
                "(" +
                frame.fileName +
                ":" +
                frame.lineNumber +
                ")";
        }).join("\n")
    );
}

function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity$2");
    MainActivity.onClick.overload('android.view.View').implementation = function(view){
        printBacktrace();
        return this.onClick(view);
    }
}

function main(){
    Java.perform(function(){
        hook();
    });
    //com.example.try0.MainActivity$2.onClick
}

setImmediate(main);
```

- 2.使用Android Log
```js
function printStackTrace(){
    var Log = Java.use("android.util.Log");
    var Exception = Java.use("java.lang.Exception");
    var stack = Log.getStackTraceString(Exception.$new());
    console.log(stack);
}

function hook(){
    var MainActivity = Java.use("com.example.try0.MainActivity$2");
    MainActivity.onClick.overload('android.view.View').implementation = function(view){
        printStackTrace();
        return this.onClick(view);
    }
}

function main(){
    Java.perform(function(){
        hook();
    });
    //com.example.try0.MainActivity$2.onClick
}

setImmediate(main);
```






# 进阶使用2-(数据类型处理)

## 处理字符串

### Java String转化为JavaScript字符串
一般frida会帮我们进行处理。从hook处获得的java string直接打印即可。

### 创建java字符串
直接传JavaScript字符串也行，frida会帮我们处理。
```js
var JString = Java.use("java.lang.String");
var value = JString.$new("test");
```
指定字符编码
```js
var Charset = Java.use("java.nio.charset.StandardCharsets");

var JString = Java.use("java.lang.String");

var text = JString.$new(byteArray,Charset.UTF_8.value);
```



## 处理byte\[]

### 创建byte\[]
Frida 提供 `Java.array(type, elements)` 创建 Java 数组。
```js
var bytes = Java.array("byte", [0x01, 0x02, 0x03, 0x04]);
```
Java 的 `byte` 是有符号类型，范围是：`-128`到`127
对于大于127的值可转换:
```js
function toSignedByte(value){
	value &= 0xff;
	return value > 127 ? value - 256 : value;
}
```

### byte\[]转16进制
```js
function bytesToHex(bytes){
	if (bytes === null){
		return null;
	}
	var result = [];
	for (let i = 0; i < bytes.length; i++){
		var value = bytes[i] & 0xff;
		result.push( ("0" + value.toString(16)).slice(-2) );
	}
	return result.join("");
}
```

### 16进制转byte\[]
```js
function hexToBytes(hex){
	hex = hex.replace(/\s+/g, "");

    if (hex.length % 2 !== 0) {
        throw new Error("Invalid hex length");
    }

    const values = [];

    for (let i = 0; i < hex.length; i += 2) {
        let value = parseInt(hex.substring(i, i + 2), 16);

        if (value > 127) {
            value -= 256;
        }

        values.push(value);
    }

    return Java.array("byte", values);
}
```



## 处理List
打印List
```js
function printJavaList(){
	if (list === null) {
        console.log("list = null");
        return;
    }
    var size = list.size();
    console.log("list size= " + size);
    for (let i = 0; i < size; i++){
	    console.log("list[" + i + "] = " + list.get(i));
    }
}

```
创建Java List
```js
var ArrayList = Java.use("java.util.ArrayList");
var List = ArrayList.$new();
List.add("1");
List.add("2");
```



## 处理Map

### 通过Java.cast强转成HashMap(推荐)
这种方法比较快而且要写的代码少。
```js
function printJavaMap(map){
	var HashMap = Java.use("java.utils.HashMap");
	console.log(Java.cast(map, HashMap).toString());	
}
```


### 使用迭代器
```js
function printJavaMap(map) {
    var iterator = map.entrySet().iterator();

    while (iterator.hasNext()) {
        var entry = iterator.next();

        console.log(
            entry.getKey() +
            " = " +
            entry.getValue()
        );
    }
}
```




## 处理对象数组
```javascript
var JString = Java.use("java.lang.String");

var array = Java.array("java.lang.String", [JString.$new("one"), JString.$new("two")]);
```

很多情况下也可以直接传 JavaScript 字符串：

```javascript
const array = Java.array("java.lang.String" ,["one", "two"]);
```




## Java.cast()类型转换
当变量的声明类型是父类或接口，但实际对象是子类时，可以使用 `Java.cast()`转换。
比如上面提到的Java Map类型在实际上是HashMap，只不过变量声明类型是它的接口Map





# 常见错误及处理
## 1. `ClassNotFoundException`

原因：

- 类还没有加载；
    
- 类名错误；
    
- 被混淆；
    
- 使用了自定义 ClassLoader；
    
- 类位于动态 DEX 中。
    

处理：

```javascript
Java.enumerateLoadedClasses()
Java.enumerateClassLoaders()
Java.enumerateMethods()
```

---

## 2. `has more than one overload`

示例：

```text
Error: method has more than one overload
```
有多个重载方法，根据frida报错提供的重载类型进行选择。


---

## 3 .`argument types do not match`

原因通常是：

- 把 `int` 写成了 `java.lang.Integer`；
    
- 把 `byte[]` 写成了 `byte`；
    
- 实际参数是接口或父类；
    
- 数组签名错误；
    
- 构造函数重载选错。
    

先打印方法反射信息：

```javascript
console.log(
    Target.class.getDeclaredMethods()
);
```

---

## 4. 返回值类型不兼容

错误示例：

```javascript
// Java 方法返回 int
method.implementation = function () {
    return "100";
};
```

正确：

```javascript
return 100;
```

对象返回值必须是 Java 对象：

```javascript
return User.$new();
```

而不是普通 JavaScript 对象：

```javascript
// 错误
return {
    name: "Alice"
};
```

---

## 5. Hook 没有触发

可能原因：

1. Hook 了错误重载；
    
2. 类由其他 ClassLoader 加载；
    
3. 方法没有执行；
    
4. 方法被内联或优化；
    
5. Hook 时机过晚；
    
6. 实际调用的是父类或子类方法；
    
7. 实际执行的是 Native 方法。
    

极少数 ART 优化场景中，可尝试：

```javascript
Java.perform(function () {
    Java.deoptimizeEverything();

    // 安装 Hook
});
```

`Java.deoptimizeEverything()` 会强制 VM 更多地通过解释器执行，以降低优化绕过方法 Hook 的可能，但会显著影响性能，不应默认开启。






