# jsvm_types.h

## 概述

提供JSVM-API类型定义。<br> 通过API接口为开发者提供独立、标准、完整的JavaScript引擎能力， 包括管理引擎生命周期、编译运行JS代码、实现JS/C++跨语言调用、拍摄快照等。

**库：** libjsvm.so

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

**相关模块：** [JSVM](capi-arkts-jsvm.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [JSVM_CallbackStruct](capi-jsvm-jsvm-callbackstruct.md) | JSVM_CallbackStruct | 用户提供的native回调函数的指针和数据，这些函数通过JSVM-API接口暴露给JavaScript。 |
| [JSVM_HeapStatistics](capi-jsvm-jsvm-heapstatistics.md) | JSVM_HeapStatistics | 用于保存有关JavaScript堆内存使用情况的统计信息。 |
| [JSVM_InitOptions](capi-jsvm-jsvm-initoptions.md) | JSVM_InitOptions | 初始化选项，用于初始化JavaScript虚拟机。 |
| [JSVM_CreateVMOptions](capi-jsvm-jsvm-createvmoptions.md) | JSVM_CreateVMOptions | 创建JavaScript虚拟机的选项。 |
| [JSVM_VMInfo](capi-jsvm-jsvm-vminfo.md) | JSVM_VMInfo | JavaScript虚拟机信息。 |
| [JSVM_PropertyDescriptor](capi-jsvm-jsvm-propertydescriptor.md) | JSVM_PropertyDescriptor | 属性描述符。 |
| [JSVM_ExtendedErrorInfo](capi-jsvm-jsvm-extendederrorinfo.md) | JSVM_ExtendedErrorInfo | 扩展的异常信息。 |
| [JSVM_TypeTag](capi-jsvm-jsvm-typetag.md) | JSVM_TypeTag | 类型标记，存储为两个无符号64位整数的128位值。 作为一个UUID，通过它，JavaScript对象可以是"tagged"， 以确保它们的类型保持不变。 |
| [JSVM_PropertyHandlerConfigurationStruct](capi-jsvm-jsvm-propertyhandlerconfigurationstruct.md) | JSVM_PropertyHandlerConfigurationStruct | 当执行对象的getter、setter、deleter和enumerator操作时，该结构体中对应的函数回调将会触发。 |
| [JSVM_ScriptOrigin](capi-jsvm-jsvm-scriptorigin.md) | JSVM_ScriptOrigin | 某段JavaScript代码的原始信息，如sourceMap路径、源文件名、源文件中的起始行/列号等。 |
| [JSVM_CompileOptions](capi-jsvm-jsvm-compileoptions.md) | JSVM_CompileOptions | 对应JSVM的编译选项，包含内容和ID。 |
| [JSVM_CodeCache](capi-jsvm-jsvm-codecache.md) | JSVM_CodeCache | 对应JSVM代码缓存的地址与大小。 |
| [JSVM_CompileProfile](capi-jsvm-jsvm-compileprofile.md) | JSVM_CompileProfile | 与JSVM_COMPILE_COMPILE_PROFILE一起传递的编译采样文件 |
| [JSVM_PropertyHandler](capi-jsvm-jsvm-propertyhandler.md) | JSVM_PropertyHandler | 包含将class作为函数进行调用时所触发的回调函数的函数指针和 访问实例对象属性时触发的回调函数的函数指针集。 |
| [JSVM_DefineClassOptions](capi-jsvm-jsvm-defineclassoptions.md) | JSVM_DefineClassOptions | 定义Class的选项。 |
| [JSVM_VM\_\_\*](capi-jsvm-jsvm-vm--8h.md) | JSVM_VM | 表示JavaScript虚拟机实例。 |
| [JSVM_VMScope\_\_\*](capi-jsvm-jsvm-vmscope--8h.md) | JSVM_VMScope | 表示JavaScript虚拟机作用域。 |
| [JSVM_EnvScope\_\_\*](capi-jsvm-jsvm-envscope--8h.md) | JSVM_EnvScope | 表示用于控制附加到当前虚拟机实例的环境。只有当线程通过 OH_JSVM_OpenEnvScope进入该环境的JSVM_EnvScope后，该环境才 对线程的虚拟机实例可用。 |
| [JSVM_Script\_\_\*](capi-jsvm-jsvm-script--8h.md) | JSVM_Script | 表示一段JavaScript代码。 |
| [JSVM_Env\_\_\*](capi-jsvm-jsvm-env--8h.md) | JSVM_Env | 表示虚拟机特定状态的上下文环境，需要在调用native函数时作为参数传递， 并且传递给后续任何的JSVM-API嵌套调用。 |
| [JSVM_CpuProfiler\_\_\*](capi-jsvm-jsvm-cpuprofiler--8h.md) | JSVM_CpuProfiler | 表示一个JavaScript CPU时间性能分析器。 |
| [JSVM_Value\_\_\*](capi-jsvm-jsvm-value--8h.md) | JSVM_Value | 表示JavaScript值。 |
| [JSVM_Data\_\_\*](capi-jsvm-jsvm-data--8h.md) | JSVM_Data | 表示一个 JavaScript Data。 |
| [JSVM_Ref\_\_\*](capi-jsvm-jsvm-ref--8h.md) | JSVM_Ref | 表示JavaScript值的引用。 |
| [JSVM_HandleScope\_\_\*](capi-jsvm-jsvm-handlescope--8h.md) | JSVM_HandleScope | 表示JavaScript值的作用域，用于控制和修改在特定范围内创建的对象的生命周期。 通常，JSVM-API值是在JSVM_HandleScope的上下文中创建的。当从JavaScript调用native方法时， 将存在默认JSVM_HandleScope。如果用户没有显式创建新的JSVM_HandleScope，将在默认 JSVM_HandleScope中创建JSVM-API值。对于native方法执行之外的任何代码调用（例如，在libuv回调调用期间）， 模块需要在调用任何可能导致创建JavaScript值的函数之前创建一个作用域。JSVM_HandleScope是使用 OH_JSVM_OpenHandleScope创建的，并使用OH_JSVM_CloseHandleScope销毁的。 关闭作用域代表向GC指示在JSVM_HandleScope作用域的生命周期内创建的所有JSVM_Value将不再从当前堆的栈帧中引用。 |
| [JSVM_EscapableHandleScope\_\_\*](capi-jsvm-jsvm-escapablehandlescope--8h.md) | JSVM_EscapableHandleScope | 表示一种特殊类型的handle scope，用于将在特定handle scope内创建的值返回到父作用域。 |
| [JSVM_CallbackInfo\_\_\*](capi-jsvm-jsvm-callbackinfo--8h.md) | JSVM_CallbackInfo | 表示传递给回调函数的不透明数据类型。可用于获取调用该函数的上下文的附加信息。 |
| [JSVM_Deferred\_\_\*](capi-jsvm-jsvm-deferred--8h.md) | JSVM_Deferred | 表示Promise延迟对象。 |
| [JSVM_DeserializeResult\_\_\*](capi-jsvm-jsvm-deserializeresult--8h.md) | JSVM_DeserializeResult | 与JSVM_COMPILE_BACKGROUND_DESERIALIZE_RESULT一起传递的后台反序列化结果。 |
| [JSVM_CallbackStruct\*](capi-jsvm-jsvm-callbackstruct8h.md) | JSVM_Callback | 用户提供的native函数的函数指针类型，这些函数通过JSVM-API接口暴露给JavaScript。 |
| [JSVM_PropertyHandlerConfigurationStruct\*](capi-jsvm-jsvm-propertyhandlerconfigurationstruct8h.md) | JSVM_PropertyHandlerCfg | 包含属性监听回调的结构的指针类型。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [JSVM_PropertyAttributes](#jsvm_propertyattributes) | JSVM_PropertyAttributes | 用于控制JavaScript对象属性的行为。 |
| [JSVM_ValueType](#jsvm_valuetype) | JSVM_ValueType | 描述JSVM_Value的类型。 |
| [JSVM_TypedarrayType](#jsvm_typedarraytype) | JSVM_TypedarrayType | 描述Typedarray的类型。 |
| [JSVM_Status](#jsvm_status) | JSVM_Status | 表示JSVM-API调用成功或失败的完整状态码。 |
| [JSVM_KeyCollectionMode](#jsvm_keycollectionmode) | JSVM_KeyCollectionMode | 限制查找属性的范围。 |
| [JSVM_KeyFilter](#jsvm_keyfilter) | JSVM_KeyFilter | 属性过滤器，可以通过使用or来构造一个复合过滤器。 |
| [JSVM_KeyConversion](#jsvm_keyconversion) | JSVM_KeyConversion | 键转换选项。 |
| [JSVM_MemoryPressureLevel](#jsvm_memorypressurelevel) | JSVM_MemoryPressureLevel | 内存压力水平。 |
| [JSVM_CompileMode](#jsvm_compilemode) | JSVM_CompileMode | 编译模式。 |
| [JSVM_CompileOptionId](#jsvm_compileoptionid) | JSVM_CompileOptionId | JSVM编译选项ID。 |
| [JSVM_RegExpFlags](#jsvm_regexpflags) | JSVM_RegExpFlags | 正则表达式标志位。它们可以用来启用一组标志。 |
| [JSVM_InitializedFlag](#jsvm_initializedflag) | JSVM_InitializedFlag | 初始化方式的标志位。 |
| [JSVM_WasmOptLevel](#jsvm_wasmoptlevel) | JSVM_WasmOptLevel | WebAssembly 函数优化等级。 |
| [JSVM_CacheType](#jsvm_cachetype) | JSVM_CacheType | 缓存类型。 |
| [JSVM_MicrotaskPolicy](#jsvm_microtaskpolicy) | JSVM_MicrotaskPolicy | JSVM 微任务执行策略。 |
| [JSVM_TraceCategory](#jsvm_tracecategory) | JSVM_TraceCategory | JSVM 内部 Trace 事件的类别。 |
| [JSVM_CBTriggerTimeForGC](#jsvm_cbtriggertimeforgc) | JSVM_CBTriggerTimeForGC | 触发回调函数的时机。 |
| [JSVM_GCType](#jsvm_gctype) | JSVM_GCType | GC类型。 |
| [JSVM_GCCallbackFlags](#jsvm_gccallbackflags) | JSVM_GCCallbackFlags | GC回调函数标记。 |
| [JSVM_PromiseRejectEvent](#jsvm_promiserejectevent) | JSVM_PromiseRejectEvent | promise-reject事件。 |
| [JSVM_MessageErrorLevel](#jsvm_messageerrorlevel) | JSVM_MessageErrorLevel | message的报错级别。 |
| [JSVM_DefineClassOptionsId](#jsvm_defineclassoptionsid) | JSVM_DefineClassOptionsId | 定义Class的选项ID。 |
| [JSVM_DebugOption](#jsvm_debugoption) | JSVM_DebugOption | 调试选项。 |

### 宏定义

| 名称 | 描述 |
| -- | -- |
| JSVM_CDECL \_\_cdecl | 为不同平台统一函数约定调用（Calling Convention）的宏。<br> 如果在 Windows 上，JSVM_CDECL 宏会被展开为 \_\_cdecl。 \_\_cdecl是 C/C++ 语言在 x86 架构上的默认调用约定。它的主要特点是：参数从右到左压入栈、调用者 (caller) 负责清理栈。 虽然 \_\_cdecl 是默认的，但在 Windows API 编程中，还存在其他CC，如 \_\_stdcall（被调用者清理栈，Win32 API常用）和 \_\_fastcall（部分参数用寄存器传递）。 通过显式指定\_\_cdecl，确保即使项目全局编译设置被修改为其他约定，被这个宏修饰的函数依然可以保持 \_\_cdecl 约定，从而避免不匹配问题。<br> 在大多数非 Windows 系统（如遵循 System V ABI 的 Linux/macOS）上，通常只有一种标准的调用约定，无须指定JSVM_CDECL。<br>**起始版本：** 11 |

### 函数

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [typedef void (JSVM_CDECL\* JSVM_Finalize)(JSVM_Env env, void\* finalizeData, void\* finalizeHint)](#jsvm_finalize) | JSVM_Finalize | 函数指针类型，当native类型对象或数据与JS对象被关联时，传入该指针。该函数将会 在关联的JS对象被GC回收时被调用，用以执行native的清理动作。 |
| [typedef void(JSVM_CDECL\* JSVM_FinalizeArrayBuffer)(JSVM_Env env, void\* finalizeData, void\* finalizeHint, bool copied)](#jsvm_finalizearraybuffer) | JSVM_FinalizeArrayBuffer | 用于从外部内存创建的 ArrayBuffer 的 Finalize 回调函数指针类型。<br> 与 JSVM_Finalize 类似，但包含一个 copied 参数，用于指示引擎是否将外部数据拷贝到内部缓冲区 （true）或使用了零拷贝方式（false）。当 copied 为 true 时，引擎不持有对原始外部数据的引用， 调用方可在 API 调用返回后立即释放。当 copied 为 false 时，finalizeData 指向引擎正在释放 的原始外部内存，回调函数应对其进行释放。 |
| [typedef bool (JSVM_CDECL\* JSVM_OutputStream)(const char\* data, int size, void\* streamData)](#jsvm_outputstream) | JSVM_OutputStream | 输出流回调的函数指针类型。参数data是指输出的数据指针。参数size是指输出的数据大小。 空数据指针指示流的结尾。参数streamData是指与回调一起传递给API函数的指针，该API函数向输出流生成数据。 |
| [typedef void (JSVM_CDECL\* JSVM_HandlerForGC)(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void\* data)](#jsvm_handlerforgc) | JSVM_HandlerForGC | GC回调的函数指针类型。 |
| [typedef void (JSVM_CDECL\* JSVM_HandlerForOOMError)(const char\* location, const char\* detail, bool isHeapOOM)](#jsvm_handlerforoomerror) | JSVM_HandlerForOOMError | OOM-Error回调的函数指针类型。 |
| [typedef void (JSVM_CDECL\* JSVM_HandlerForFatalError)(const char\* location, const char\* message)](#jsvm_handlerforfatalerror) | JSVM_HandlerForFatalError | Fatal-Error回调的函数指针类型。 |
| [typedef void (JSVM_CDECL\* JSVM_HandlerForPromiseReject)(JSVM_Env env, JSVM_PromiseRejectEvent rejectEvent, JSVM_Value rejectInfo)](#jsvm_handlerforpromisereject) | JSVM_HandlerForPromiseReject | Promise-Reject回调的函数指针类型。 |
| [typedef void (JSVM_CDECL\* JSVM_HandlerForHeapThreshold)(JSVM_VM vm, uint64_t threshold, void\* data)](#jsvm_handlerforheapthreshold) | JSVM_HandlerForHeapThreshold | 堆阈值回调的函数指针类型。 |

### 变量

| 名称 | 描述 |
| -- | -- |
| uint16_t char16_t | 为uint16_t创建一个别名——char16_t<br> 这段代码的核心目的是确保 char16_t 这个类型在所有目标编译环境中都可用，即使在一些不支持它的旧环境里。 char16_t 是 C++11 标准中引入的一个新的基本数据类型，专门用于存储16位字符，通常用来表示UTF-16编码的字符。<br> 如果编译器本身不认识char16_t，手动创建一个底层实现是16位无符号的整数类型。 前置生效条件为：当前编译器——非C++编译器编译 \|\| 是微软Visual C++编译器且版本早于Visual Studio 2015（不含）。<br>**起始版本：** 11<br>**系统能力：** SystemCapability.ArkCompiler.JSVM<br><!--Device-uint16_t char16_t--><!--Device-uint16_t char16_t-End--> |
| JSVM_CallbackStruct\* JSVM_Callback | 用户提供的native函数的函数指针类型，这些函数通过JSVM-API接口暴露给JavaScript。<br>**起始版本：** 11<br>**系统能力：** SystemCapability.ArkCompiler.JSVM<br><!--Device-JSVM_CallbackStruct* JSVM_Callback--><!--Device-JSVM_CallbackStruct* JSVM_Callback-End--> |
| JSVM_PropertyHandlerConfigurationStruct\* JSVM_PropertyHandlerCfg | 包含属性监听回调的结构的指针类型。<br>**起始版本：** 12<br>**系统能力：** SystemCapability.ArkCompiler.JSVM<br><!--Device-JSVM_PropertyHandlerConfigurationStruct* JSVM_PropertyHandlerCfg--><!--Device-JSVM_PropertyHandlerConfigurationStruct* JSVM_PropertyHandlerCfg-End--> |
| typedef uint16_t char16_t | 为uint16_t创建一个别名——char16_t<br> 这段代码的核心目的是确保 char16_t 这个类型在所有目标编译环境中都可用，即使在一些不支持它的旧环境里。 char16_t 是 C++11 标准中引入的一个新的基本数据类型，专门用于存储16位字符，通常用来表示UTF-16编码的字符。<br> 如果编译器本身不认识char16_t，手动创建一个底层实现是16位无符号的整数类型。 前置生效条件为：当前编译器——非C++编译器编译 \|\| 是微软Visual C++编译器且版本早于Visual Studio 2015（不含）。<br>**起始版本：** 11<br>**系统能力：** SystemCapability.ArkCompiler.JSVM<br><!--Device-typedef uint16_t char16_t--><!--Device-typedef uint16_t char16_t-End--> |

## 枚举类型说明

### JSVM_PropertyAttributes

```c
enum JSVM_PropertyAttributes
```

**描述：**

用于控制JavaScript对象属性的行为。

<!--Device-enum JSVM_PropertyAttributes--><!--Device-enum JSVM_PropertyAttributes-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_DEFAULT = 0 | 没有在属性上设置显式属性。<br><!--Device-JSVM_DEFAULT = 0--><!--Device-JSVM_DEFAULT = 0-End--> |
| JSVM_WRITABLE = 1 << 0 | 该属性是可写的。<br><!--Device-JSVM_WRITABLE = 1 << 0--><!--Device-JSVM_WRITABLE = 1 << 0-End--> |
| JSVM_ENUMERABLE = 1 << 1 | 该属性是可枚举的。<br><!--Device-JSVM_ENUMERABLE = 1 << 1--><!--Device-JSVM_ENUMERABLE = 1 << 1-End--> |
| JSVM_CONFIGURABLE = 1 << 2 | 该属性是可配置的。<br><!--Device-JSVM_CONFIGURABLE = 1 << 2--><!--Device-JSVM_CONFIGURABLE = 1 << 2-End--> |
| JSVM_NO_RECEIVER_CHECK = 1 << 3 | 用于标记本地方法的接收器无需进行检查。 如果未设置 JSVM_NO_RECEIVER_CHECK，则该方法仅接受定义类的实例作为接收器， 否则会向 JSVM 抛出异常“类型错误：非法调用”。<br><!--Device-JSVM_NO_RECEIVER_CHECK = 1 << 3--><!--Device-JSVM_NO_RECEIVER_CHECK = 1 << 3-End--> |
| JSVM_STATIC = 1 << 10 | 该属性将被定义为类的静态属性，而不是默认的实例属性。这仅由OH_JSVM_DefineClass使用。<br><!--Device-JSVM_STATIC = 1 << 10--><!--Device-JSVM_STATIC = 1 << 10-End--> |
| JSVM_DEFAULT_METHOD = JSVM_WRITABLE \| JSVM_CONFIGURABLE | 就像JS类中的方法一样，该属性是可配置和可写的，但不可枚举。<br><!--Device-JSVM_DEFAULT_METHOD = JSVM_WRITABLE \| JSVM_CONFIGURABLE--><!--Device-JSVM_DEFAULT_METHOD = JSVM_WRITABLE \| JSVM_CONFIGURABLE-End--> |
| JSVM_METHOD_NO_RECEIVER_CHECK = JSVM_DEFAULT_METHOD \| JSVM_NO_RECEIVER_CHECK | 无需检查接收者的类方法。<br><!--Device-JSVM_METHOD_NO_RECEIVER_CHECK = JSVM_DEFAULT_METHOD \| JSVM_NO_RECEIVER_CHECK--><!--Device-JSVM_METHOD_NO_RECEIVER_CHECK = JSVM_DEFAULT_METHOD \| JSVM_NO_RECEIVER_CHECK-End--> |
| JSVM_DEFAULT_JSPROPERTY = JSVM_WRITABLE \| JSVM_ENUMERABLE \| JSVM_CONFIGURABLE | 就像JavaScript中通过赋值设置的属性一样，属性是可写、可枚举和可配置的。<br><!--Device-JSVM_DEFAULT_JSPROPERTY = JSVM_WRITABLE \| JSVM_ENUMERABLE \| JSVM_CONFIGURABLE--><!--Device-JSVM_DEFAULT_JSPROPERTY = JSVM_WRITABLE \| JSVM_ENUMERABLE \| JSVM_CONFIGURABLE-End--> |
| JSVM_JSPROPERTY_NO_RECEIVER_CHECK = JSVM_DEFAULT_JSPROPERTY \| JSVM_NO_RECEIVER_CHECK | 无需检查接收者的对象属性。<br><!--Device-JSVM_JSPROPERTY_NO_RECEIVER_CHECK = JSVM_DEFAULT_JSPROPERTY \| JSVM_NO_RECEIVER_CHECK--><!--Device-JSVM_JSPROPERTY_NO_RECEIVER_CHECK = JSVM_DEFAULT_JSPROPERTY \| JSVM_NO_RECEIVER_CHECK-End--> |

### JSVM_ValueType

```c
enum JSVM_ValueType
```

**描述：**

描述JSVM_Value的类型。

<!--Device-enum JSVM_ValueType--><!--Device-enum JSVM_ValueType-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_UNDEFINED | 未定义类型。<br><!--Device-JSVM_UNDEFINED--><!--Device-JSVM_UNDEFINED-End--> |
| JSVM_NULL | Null类型。<br><!--Device-JSVM_NULL--><!--Device-JSVM_NULL-End--> |
| JSVM_BOOLEAN | 布尔类型。<br><!--Device-JSVM_BOOLEAN--><!--Device-JSVM_BOOLEAN-End--> |
| JSVM_NUMBER | 数字类型。<br><!--Device-JSVM_NUMBER--><!--Device-JSVM_NUMBER-End--> |
| JSVM_STRING | 字符串类型。<br><!--Device-JSVM_STRING--><!--Device-JSVM_STRING-End--> |
| JSVM_SYMBOL | 符号类型。<br><!--Device-JSVM_SYMBOL--><!--Device-JSVM_SYMBOL-End--> |
| JSVM_OBJECT | 对象类型。<br><!--Device-JSVM_OBJECT--><!--Device-JSVM_OBJECT-End--> |
| JSVM_FUNCTION | 函数类型。<br><!--Device-JSVM_FUNCTION--><!--Device-JSVM_FUNCTION-End--> |
| JSVM_EXTERNAL | 外部类型。<br><!--Device-JSVM_EXTERNAL--><!--Device-JSVM_EXTERNAL-End--> |
| JSVM_BIGINT | bigint类型。<br><!--Device-JSVM_BIGINT--><!--Device-JSVM_BIGINT-End--> |

### JSVM_TypedarrayType

```c
enum JSVM_TypedarrayType
```

**描述：**

描述Typedarray的类型。

<!--Device-enum JSVM_TypedarrayType--><!--Device-enum JSVM_TypedarrayType-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_INT8_ARRAY | int8类型。<br><!--Device-JSVM_INT8_ARRAY--><!--Device-JSVM_INT8_ARRAY-End--> |
| JSVM_UINT8_ARRAY | uint8类型。<br><!--Device-JSVM_UINT8_ARRAY--><!--Device-JSVM_UINT8_ARRAY-End--> |
| JSVM_UINT8_CLAMPED_ARRAY | uint8固定类型。<br><!--Device-JSVM_UINT8_CLAMPED_ARRAY--><!--Device-JSVM_UINT8_CLAMPED_ARRAY-End--> |
| JSVM_INT16_ARRAY | int16类型。<br><!--Device-JSVM_INT16_ARRAY--><!--Device-JSVM_INT16_ARRAY-End--> |
| JSVM_UINT16_ARRAY | uint16类型。<br><!--Device-JSVM_UINT16_ARRAY--><!--Device-JSVM_UINT16_ARRAY-End--> |
| JSVM_INT32_ARRAY | int32类型。<br><!--Device-JSVM_INT32_ARRAY--><!--Device-JSVM_INT32_ARRAY-End--> |
| JSVM_UINT32_ARRAY | uint32类型。<br><!--Device-JSVM_UINT32_ARRAY--><!--Device-JSVM_UINT32_ARRAY-End--> |
| JSVM_FLOAT32_ARRAY | float32类型。<br><!--Device-JSVM_FLOAT32_ARRAY--><!--Device-JSVM_FLOAT32_ARRAY-End--> |
| JSVM_FLOAT64_ARRAY | float64类型。<br><!--Device-JSVM_FLOAT64_ARRAY--><!--Device-JSVM_FLOAT64_ARRAY-End--> |
| JSVM_BIGINT64_ARRAY | bigint64类型。<br><!--Device-JSVM_BIGINT64_ARRAY--><!--Device-JSVM_BIGINT64_ARRAY-End--> |
| JSVM_BIGUINT64_ARRAY | biguint64类型。<br><!--Device-JSVM_BIGUINT64_ARRAY--><!--Device-JSVM_BIGUINT64_ARRAY-End--> |

### JSVM_Status

```c
enum JSVM_Status
```

**描述：**

表示JSVM-API调用成功或失败的完整状态码。

<!--Device-enum JSVM_Status--><!--Device-enum JSVM_Status-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_OK | 成功状态。<br><!--Device-JSVM_OK--><!--Device-JSVM_OK-End--> |
| JSVM_INVALID_ARG | 无效参数状态。<br><!--Device-JSVM_INVALID_ARG--><!--Device-JSVM_INVALID_ARG-End--> |
| JSVM_OBJECT_EXPECTED | 期待传入对象类型。<br><!--Device-JSVM_OBJECT_EXPECTED--><!--Device-JSVM_OBJECT_EXPECTED-End--> |
| JSVM_STRING_EXPECTED | 期望传入字符串类型。<br><!--Device-JSVM_STRING_EXPECTED--><!--Device-JSVM_STRING_EXPECTED-End--> |
| JSVM_NAME_EXPECTED | 期望传入名字类型。<br><!--Device-JSVM_NAME_EXPECTED--><!--Device-JSVM_NAME_EXPECTED-End--> |
| JSVM_FUNCTION_EXPECTED | 期待传入函数类型。<br><!--Device-JSVM_FUNCTION_EXPECTED--><!--Device-JSVM_FUNCTION_EXPECTED-End--> |
| JSVM_NUMBER_EXPECTED | 期待传入数字类型。<br><!--Device-JSVM_NUMBER_EXPECTED--><!--Device-JSVM_NUMBER_EXPECTED-End--> |
| JSVM_BOOLEAN_EXPECTED | 期待传入布尔类型。<br><!--Device-JSVM_BOOLEAN_EXPECTED--><!--Device-JSVM_BOOLEAN_EXPECTED-End--> |
| JSVM_ARRAY_EXPECTED | 期待传入数组类型。<br><!--Device-JSVM_ARRAY_EXPECTED--><!--Device-JSVM_ARRAY_EXPECTED-End--> |
| JSVM_GENERIC_FAILURE | 通用失败状态。<br><!--Device-JSVM_GENERIC_FAILURE--><!--Device-JSVM_GENERIC_FAILURE-End--> |
| JSVM_PENDING_EXCEPTION | 挂起异常状态。<br><!--Device-JSVM_PENDING_EXCEPTION--><!--Device-JSVM_PENDING_EXCEPTION-End--> |
| JSVM_CANCELLED | 取消状态。<br><!--Device-JSVM_CANCELLED--><!--Device-JSVM_CANCELLED-End--> |
| JSVM_ESCAPE_CALLED_TWICE | 转义调用了两次。<br><!--Device-JSVM_ESCAPE_CALLED_TWICE--><!--Device-JSVM_ESCAPE_CALLED_TWICE-End--> |
| JSVM_HANDLE_SCOPE_MISMATCH | 句柄作用域不匹配。<br><!--Device-JSVM_HANDLE_SCOPE_MISMATCH--><!--Device-JSVM_HANDLE_SCOPE_MISMATCH-End--> |
| JSVM_CALLBACK_SCOPE_MISMATCH | 回调作用域不匹配。<br><!--Device-JSVM_CALLBACK_SCOPE_MISMATCH--><!--Device-JSVM_CALLBACK_SCOPE_MISMATCH-End--> |
| JSVM_QUEUE_FULL | 队列满。<br><!--Device-JSVM_QUEUE_FULL--><!--Device-JSVM_QUEUE_FULL-End--> |
| JSVM_CLOSING | 关闭中。<br><!--Device-JSVM_CLOSING--><!--Device-JSVM_CLOSING-End--> |
| JSVM_BIGINT_EXPECTED | 期望传入Bigint类型。<br><!--Device-JSVM_BIGINT_EXPECTED--><!--Device-JSVM_BIGINT_EXPECTED-End--> |
| JSVM_DATE_EXPECTED | 期望传入日期类型。<br><!--Device-JSVM_DATE_EXPECTED--><!--Device-JSVM_DATE_EXPECTED-End--> |
| JSVM_ARRAYBUFFER_EXPECTED | 期望传入ArrayBuffer类型。<br><!--Device-JSVM_ARRAYBUFFER_EXPECTED--><!--Device-JSVM_ARRAYBUFFER_EXPECTED-End--> |
| JSVM_DETACHABLE_ARRAYBUFFER_EXPECTED | 可分离的数组缓冲区预期状态。<br><!--Device-JSVM_DETACHABLE_ARRAYBUFFER_EXPECTED--><!--Device-JSVM_DETACHABLE_ARRAYBUFFER_EXPECTED-End--> |
| JSVM_WOULD_DEADLOCK | 将死锁状态。<br><!--Device-JSVM_WOULD_DEADLOCK--><!--Device-JSVM_WOULD_DEADLOCK-End--> |
| JSVM_NO_EXTERNAL_BUFFERS_ALLOWED | 不允许外部缓冲区。<br><!--Device-JSVM_NO_EXTERNAL_BUFFERS_ALLOWED--><!--Device-JSVM_NO_EXTERNAL_BUFFERS_ALLOWED-End--> |
| JSVM_CANNOT_RUN_JS | 不能执行JS。<br><!--Device-JSVM_CANNOT_RUN_JS--><!--Device-JSVM_CANNOT_RUN_JS-End--> |
| JSVM_INVALID_TYPE | 传入的参数为非法类型。<br>**起始版本：** 18<br><!--Device-JSVM_INVALID_TYPE--><!--Device-JSVM_INVALID_TYPE-End--> |
| JSVM_JIT_MODE_EXPECTED | 无 JIT 权限。<br>**起始版本：** 18<br><!--Device-JSVM_JIT_MODE_EXPECTED--><!--Device-JSVM_JIT_MODE_EXPECTED-End--> |

### JSVM_KeyCollectionMode

```c
enum JSVM_KeyCollectionMode
```

**描述：**

限制查找属性的范围。

<!--Device-enum JSVM_KeyCollectionMode--><!--Device-enum JSVM_KeyCollectionMode-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_KEY_INCLUDE_PROTOTYPES | 也包含对象原型链上的属性。<br><!--Device-JSVM_KEY_INCLUDE_PROTOTYPES--><!--Device-JSVM_KEY_INCLUDE_PROTOTYPES-End--> |
| JSVM_KEY_OWN_ONLY | 仅包含对象自身属性。<br><!--Device-JSVM_KEY_OWN_ONLY--><!--Device-JSVM_KEY_OWN_ONLY-End--> |

### JSVM_KeyFilter

```c
enum JSVM_KeyFilter
```

**描述：**

属性过滤器，可以通过使用or来构造一个复合过滤器。

<!--Device-enum JSVM_KeyFilter--><!--Device-enum JSVM_KeyFilter-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_KEY_ALL_PROPERTIES = 0 | 所有属性的键。<br><!--Device-JSVM_KEY_ALL_PROPERTIES = 0--><!--Device-JSVM_KEY_ALL_PROPERTIES = 0-End--> |
| JSVM_KEY_WRITABLE = 1 | 可写的键。<br><!--Device-JSVM_KEY_WRITABLE = 1--><!--Device-JSVM_KEY_WRITABLE = 1-End--> |
| JSVM_KEY_ENUMERABLE = 1 << 1 | 可枚举的键。<br><!--Device-JSVM_KEY_ENUMERABLE = 1 << 1--><!--Device-JSVM_KEY_ENUMERABLE = 1 << 1-End--> |
| JSVM_KEY_CONFIGURABLE = 1 << 2 | 可配置的键。<br><!--Device-JSVM_KEY_CONFIGURABLE = 1 << 2--><!--Device-JSVM_KEY_CONFIGURABLE = 1 << 2-End--> |
| JSVM_KEY_SKIP_STRINGS = 1 << 3 | 排除字符串类型的键。<br><!--Device-JSVM_KEY_SKIP_STRINGS = 1 << 3--><!--Device-JSVM_KEY_SKIP_STRINGS = 1 << 3-End--> |
| JSVM_KEY_SKIP_SYMBOLS = 1 << 4 | 排除符号类型的键。<br><!--Device-JSVM_KEY_SKIP_SYMBOLS = 1 << 4--><!--Device-JSVM_KEY_SKIP_SYMBOLS = 1 << 4-End--> |

### JSVM_KeyConversion

```c
enum JSVM_KeyConversion
```

**描述：**

键转换选项。

<!--Device-enum JSVM_KeyConversion--><!--Device-enum JSVM_KeyConversion-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_KEY_KEEP_NUMBERS | 将返回整数索引的数字。<br><!--Device-JSVM_KEY_KEEP_NUMBERS--><!--Device-JSVM_KEY_KEEP_NUMBERS-End--> |
| JSVM_KEY_NUMBERS_TO_STRINGS | 将整数索引转换为字符串。<br><!--Device-JSVM_KEY_NUMBERS_TO_STRINGS--><!--Device-JSVM_KEY_NUMBERS_TO_STRINGS-End--> |

### JSVM_MemoryPressureLevel

```c
enum JSVM_MemoryPressureLevel
```

**描述：**

内存压力水平。

<!--Device-enum JSVM_MemoryPressureLevel--><!--Device-enum JSVM_MemoryPressureLevel-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

| 枚举项 | 描述 |
| -- | -- |
| JSVM_MEMORY_PRESSURE_LEVEL_NONE | 无压力。<br><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_NONE--><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_NONE-End--> |
| JSVM_MEMORY_PRESSURE_LEVEL_MODERATE | 中等压力。<br><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_MODERATE--><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_MODERATE-End--> |
| JSVM_MEMORY_PRESSURE_LEVEL_CRITICAL | 临界压力。<br><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_CRITICAL--><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_CRITICAL-End--> |
| JSVM_MEMORY_PRESSURE_LEVEL_LOW_MEMORY | 通知系统内存不足，立即触发垃圾回收。<br>**起始版本：** 22<br><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_LOW_MEMORY--><!--Device-JSVM_MEMORY_PRESSURE_LEVEL_LOW_MEMORY-End--> |

### JSVM_CompileMode

```c
enum JSVM_CompileMode
```

**描述：**

编译模式。

<!--Device-enum JSVM_CompileMode--><!--Device-enum JSVM_CompileMode-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_COMPILE_MODE_DEFAULT | 默认编译模式。<br><!--Device-JSVM_COMPILE_MODE_DEFAULT--><!--Device-JSVM_COMPILE_MODE_DEFAULT-End--> |
| JSVM_COMPILE_MODE_CONSUME_CODE_CACHE | 使用代码缓存的模式。<br><!--Device-JSVM_COMPILE_MODE_CONSUME_CODE_CACHE--><!--Device-JSVM_COMPILE_MODE_CONSUME_CODE_CACHE-End--> |
| JSVM_COMPILE_MODE_EAGER_COMPILE | 激进编译模式。<br><!--Device-JSVM_COMPILE_MODE_EAGER_COMPILE--><!--Device-JSVM_COMPILE_MODE_EAGER_COMPILE-End--> |
| JSVM_COMPILE_MODE_PRODUCE_COMPILE_PROFILE | 生成编译依赖的模式。<br><!--Device-JSVM_COMPILE_MODE_PRODUCE_COMPILE_PROFILE--><!--Device-JSVM_COMPILE_MODE_PRODUCE_COMPILE_PROFILE-End--> |
| JSVM_COMPILE_MODE_CONSUME_COMPILE_PROFILE | 使用编译依赖的模式。<br><!--Device-JSVM_COMPILE_MODE_CONSUME_COMPILE_PROFILE--><!--Device-JSVM_COMPILE_MODE_CONSUME_COMPILE_PROFILE-End--> |

### JSVM_CompileOptionId

```c
enum JSVM_CompileOptionId
```

**描述：**

JSVM编译选项ID。

<!--Device-enum JSVM_CompileOptionId--><!--Device-enum JSVM_CompileOptionId-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_COMPILE_MODE | JSVM编译模式。<br><!--Device-JSVM_COMPILE_MODE--><!--Device-JSVM_COMPILE_MODE-End--> |
| JSVM_COMPILE_CODE_CACHE | JSVM代码缓存。<br><!--Device-JSVM_COMPILE_CODE_CACHE--><!--Device-JSVM_COMPILE_CODE_CACHE-End--> |
| JSVM_COMPILE_SCRIPT_ORIGIN | JSVM脚本来源。<br><!--Device-JSVM_COMPILE_SCRIPT_ORIGIN--><!--Device-JSVM_COMPILE_SCRIPT_ORIGIN-End--> |
| JSVM_COMPILE_COMPILE_PROFILE | JSVM编译依赖。<br><!--Device-JSVM_COMPILE_COMPILE_PROFILE--><!--Device-JSVM_COMPILE_COMPILE_PROFILE-End--> |
| JSVM_COMPILE_ENABLE_SOURCE_MAP | JSVM的 Source Map 的使能情况。<br><!--Device-JSVM_COMPILE_ENABLE_SOURCE_MAP--><!--Device-JSVM_COMPILE_ENABLE_SOURCE_MAP-End--> |
| JSVM_COMPILE_BACKGROUND_DESERIALIZE_RESULT | JSVM脚本的后台反序列化结果。<br>**起始版本：** 24<br><!--Device-JSVM_COMPILE_BACKGROUND_DESERIALIZE_RESULT--><!--Device-JSVM_COMPILE_BACKGROUND_DESERIALIZE_RESULT-End--> |
| JSVM_COMPILE_CODE_CACHE_REJECTED | JSVM字节码缓存是否被拒绝。<br>**起始版本：** 24<br><!--Device-JSVM_COMPILE_CODE_CACHE_REJECTED--><!--Device-JSVM_COMPILE_CODE_CACHE_REJECTED-End--> |

### JSVM_RegExpFlags

```c
enum JSVM_RegExpFlags
```

**描述：**

正则表达式标志位。它们可以用来启用一组标志。

<!--Device-enum JSVM_RegExpFlags--><!--Device-enum JSVM_RegExpFlags-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_REGEXP_NONE = 0 | None模式。<br><!--Device-JSVM_REGEXP_NONE = 0--><!--Device-JSVM_REGEXP_NONE = 0-End--> |
| JSVM_REGEXP_GLOBAL = 1 << 0 | Global模式。<br><!--Device-JSVM_REGEXP_GLOBAL = 1 << 0--><!--Device-JSVM_REGEXP_GLOBAL = 1 << 0-End--> |
| JSVM_REGEXP_IGNORE_CASE = 1 << 1 | Ignore Case模式。<br><!--Device-JSVM_REGEXP_IGNORE_CASE = 1 << 1--><!--Device-JSVM_REGEXP_IGNORE_CASE = 1 << 1-End--> |
| JSVM_REGEXP_MULTILINE = 1 << 2 | Multiline模式。<br><!--Device-JSVM_REGEXP_MULTILINE = 1 << 2--><!--Device-JSVM_REGEXP_MULTILINE = 1 << 2-End--> |
| JSVM_REGEXP_STICKY = 1 << 3 | Sticky模式。<br><!--Device-JSVM_REGEXP_STICKY = 1 << 3--><!--Device-JSVM_REGEXP_STICKY = 1 << 3-End--> |
| JSVM_REGEXP_UNICODE = 1 << 4 | Unicode模式。<br><!--Device-JSVM_REGEXP_UNICODE = 1 << 4--><!--Device-JSVM_REGEXP_UNICODE = 1 << 4-End--> |
| JSVM_REGEXP_DOT_ALL = 1 << 5 | dotAll模式。<br><!--Device-JSVM_REGEXP_DOT_ALL = 1 << 5--><!--Device-JSVM_REGEXP_DOT_ALL = 1 << 5-End--> |
| JSVM_REGEXP_LINEAR = 1 << 6 | Linear模式。<br><!--Device-JSVM_REGEXP_LINEAR = 1 << 6--><!--Device-JSVM_REGEXP_LINEAR = 1 << 6-End--> |
| JSVM_REGEXP_HAS_INDICES = 1 << 7 | Has Indices模式。<br><!--Device-JSVM_REGEXP_HAS_INDICES = 1 << 7--><!--Device-JSVM_REGEXP_HAS_INDICES = 1 << 7-End--> |
| JSVM_REGEXP_UNICODE_SETS = 1 << 8 | Unicode Sets模式。<br><!--Device-JSVM_REGEXP_UNICODE_SETS = 1 << 8--><!--Device-JSVM_REGEXP_UNICODE_SETS = 1 << 8-End--> |

### JSVM_InitializedFlag

```c
enum JSVM_InitializedFlag
```

**描述：**

初始化方式的标志位。

<!--Device-enum JSVM_InitializedFlag--><!--Device-enum JSVM_InitializedFlag-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_ZERO_INITIALIZED | 初始化为0。<br><!--Device-JSVM_ZERO_INITIALIZED--><!--Device-JSVM_ZERO_INITIALIZED-End--> |
| JSVM_UNINITIALIZED | 不做初始化。<br><!--Device-JSVM_UNINITIALIZED--><!--Device-JSVM_UNINITIALIZED-End--> |

### JSVM_WasmOptLevel

```c
enum JSVM_WasmOptLevel
```

**描述：**

WebAssembly 函数优化等级。

<!--Device-enum JSVM_WasmOptLevel--><!--Device-enum JSVM_WasmOptLevel-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_WASM_OPT_BASELINE = 10 | baseline 优化等级。<br><!--Device-JSVM_WASM_OPT_BASELINE = 10--><!--Device-JSVM_WASM_OPT_BASELINE = 10-End--> |
| JSVM_WASM_OPT_HIGH = 20 | 高优化等级。<br><!--Device-JSVM_WASM_OPT_HIGH = 20--><!--Device-JSVM_WASM_OPT_HIGH = 20-End--> |

### JSVM_CacheType

```c
enum JSVM_CacheType
```

**描述：**

缓存类型。

<!--Device-enum JSVM_CacheType--><!--Device-enum JSVM_CacheType-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| JSVM_CACHE_TYPE_JS | JS 缓存, 由接口 OH_JSVM_CreateCodeCache 生成。<br><!--Device-JSVM_CACHE_TYPE_JS--><!--Device-JSVM_CACHE_TYPE_JS-End--> |
| JSVM_CACHE_TYPE_WASM | WebAssembly 缓存, 由接口 OH_JSVM_CreateWasmCache 生成。<br><!--Device-JSVM_CACHE_TYPE_WASM--><!--Device-JSVM_CACHE_TYPE_WASM-End--> |

### JSVM_MicrotaskPolicy

```c
enum JSVM_MicrotaskPolicy
```

**描述：**

JSVM 微任务执行策略。

<!--Device-enum JSVM_MicrotaskPolicy--><!--Device-enum JSVM_MicrotaskPolicy-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_MICROTASK_EXPLICIT = 0 | 调用 OH_JSVM_PerformMicrotaskCheckpoint 方法后微任务执行。<br><!--Device-JSVM_MICROTASK_EXPLICIT = 0--><!--Device-JSVM_MICROTASK_EXPLICIT = 0-End--> |
| JSVM_MICROTASK_AUTO | JS 调用栈为 0 时自动执行微任务。 默认模式。<br><!--Device-JSVM_MICROTASK_AUTO--><!--Device-JSVM_MICROTASK_AUTO-End--> |

### JSVM_TraceCategory

```c
enum JSVM_TraceCategory
```

**描述：**

JSVM 内部 Trace 事件的类别。

<!--Device-enum JSVM_TraceCategory--><!--Device-enum JSVM_TraceCategory-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_TRACE_VM | 采集 JSVM 主要接口调用, 例如执行 js 脚本。<br><!--Device-JSVM_TRACE_VM--><!--Device-JSVM_TRACE_VM-End--> |
| JSVM_TRACE_COMPILE | 采集编译相关的接口调用, 例如后台编译。<br><!--Device-JSVM_TRACE_COMPILE--><!--Device-JSVM_TRACE_COMPILE-End--> |
| JSVM_TRACE_EXECUTE | 采集与运行状态相关的接口调用, 例如中断与微任务。<br><!--Device-JSVM_TRACE_EXECUTE--><!--Device-JSVM_TRACE_EXECUTE-End--> |
| JSVM_TRACE_RUNTIME | 采集外部函数调用相关信息。<br><!--Device-JSVM_TRACE_RUNTIME--><!--Device-JSVM_TRACE_RUNTIME-End--> |
| JSVM_TRACE_STACK_TRACE | 采集 JSVM 中堆栈相关信息。<br><!--Device-JSVM_TRACE_STACK_TRACE--><!--Device-JSVM_TRACE_STACK_TRACE-End--> |
| JSVM_TRACE_WASM | 采集主要的 WASM 相关接口调用, 例如编译与实例化 WASM 模块。<br><!--Device-JSVM_TRACE_WASM--><!--Device-JSVM_TRACE_WASM-End--> |
| JSVM_TRACE_WASM_DETAILED | 采集更多更细节的 WASM 相关接口调用，例如后台编译、跳板编译。<br><!--Device-JSVM_TRACE_WASM_DETAILED--><!--Device-JSVM_TRACE_WASM_DETAILED-End--> |

### JSVM_CBTriggerTimeForGC

```c
enum JSVM_CBTriggerTimeForGC
```

**描述：**

触发回调函数的时机。

<!--Device-enum JSVM_CBTriggerTimeForGC--><!--Device-enum JSVM_CBTriggerTimeForGC-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_CB_TRIGGER_BEFORE_GC | 在GC之前触发回调函数。<br><!--Device-JSVM_CB_TRIGGER_BEFORE_GC--><!--Device-JSVM_CB_TRIGGER_BEFORE_GC-End--> |
| JSVM_CB_TRIGGER_AFTER_GC | 在GC之后触发回调函数。<br><!--Device-JSVM_CB_TRIGGER_AFTER_GC--><!--Device-JSVM_CB_TRIGGER_AFTER_GC-End--> |

### JSVM_GCType

```c
enum JSVM_GCType
```

**描述：**

GC类型。

<!--Device-enum JSVM_GCType--><!--Device-enum JSVM_GCType-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_GC_TYPE_SCAVENGE = 1 << 0 | GC算法为Scavenge。<br><!--Device-JSVM_GC_TYPE_SCAVENGE = 1 << 0--><!--Device-JSVM_GC_TYPE_SCAVENGE = 1 << 0-End--> |
| JSVM_GC_TYPE_MINOR_MARK_COMPACT = 1 << 1 | GC算法为Minor-Mark-Compact。<br><!--Device-JSVM_GC_TYPE_MINOR_MARK_COMPACT = 1 << 1--><!--Device-JSVM_GC_TYPE_MINOR_MARK_COMPACT = 1 << 1-End--> |
| JSVM_GC_TYPE_MARK_SWEEP_COMPACT = 1 << 2 | GC算法为Mark-Sweep-Compact。<br><!--Device-JSVM_GC_TYPE_MARK_SWEEP_COMPACT = 1 << 2--><!--Device-JSVM_GC_TYPE_MARK_SWEEP_COMPACT = 1 << 2-End--> |
| JSVM_GC_TYPE_INCREMENTAL_MARKING = 1 << 3 | GC算法为Incremental-Marking。<br><!--Device-JSVM_GC_TYPE_INCREMENTAL_MARKING = 1 << 3--><!--Device-JSVM_GC_TYPE_INCREMENTAL_MARKING = 1 << 3-End--> |
| JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS = 1 << 4 | GC算法为Weak-Callbacks。<br><!--Device-JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS = 1 << 4--><!--Device-JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS = 1 << 4-End--> |
| JSVM_GC_TYPE_ALL = JSVM_GC_TYPE_SCAVENGE \| JSVM_GC_TYPE_MINOR_MARK_COMPACT \| JSVM_GC_TYPE_MARK_SWEEP_COMPACT \| JSVM_GC_TYPE_INCREMENTAL_MARKING \| JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS | 包含所有类型的GC算法。<br><!--Device-JSVM_GC_TYPE_ALL = JSVM_GC_TYPE_SCAVENGE \| JSVM_GC_TYPE_MINOR_MARK_COMPACT \| JSVM_GC_TYPE_MARK_SWEEP_COMPACT \| JSVM_GC_TYPE_INCREMENTAL_MARKING \| JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS--><!--Device-JSVM_GC_TYPE_ALL = JSVM_GC_TYPE_SCAVENGE \| JSVM_GC_TYPE_MINOR_MARK_COMPACT \| JSVM_GC_TYPE_MARK_SWEEP_COMPACT \| JSVM_GC_TYPE_INCREMENTAL_MARKING \| JSVM_GC_TYPE_PROCESS_WEAK_CALLBACKS-End--> |

### JSVM_GCCallbackFlags

```c
enum JSVM_GCCallbackFlags
```

**描述：**

GC回调函数标记。

<!--Device-enum JSVM_GCCallbackFlags--><!--Device-enum JSVM_GCCallbackFlags-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_NO_GC_CALLBACK_FLAGS | 无回调函数标记。<br><!--Device-JSVM_NO_GC_CALLBACK_FLAGS--><!--Device-JSVM_NO_GC_CALLBACK_FLAGS-End--> |
| JSVM_GC_CALLBACK_CONSTRUCT_RETAINED_OBJECT_INFOS | 垃圾回收回调中将构建保留对象信息。<br><!--Device-JSVM_GC_CALLBACK_CONSTRUCT_RETAINED_OBJECT_INFOS--><!--Device-JSVM_GC_CALLBACK_CONSTRUCT_RETAINED_OBJECT_INFOS-End--> |
| JSVM_GC_CALLBACK_FORCED | 强制执行垃圾回收回调。<br><!--Device-JSVM_GC_CALLBACK_FORCED--><!--Device-JSVM_GC_CALLBACK_FORCED-End--> |
| JSVM_GC_CALLBACK_SYNCHRONOUS_PHANTOM_CALLBACK_PROCESSING | 同步处理幽灵对象回调。<br><!--Device-JSVM_GC_CALLBACK_SYNCHRONOUS_PHANTOM_CALLBACK_PROCESSING--><!--Device-JSVM_GC_CALLBACK_SYNCHRONOUS_PHANTOM_CALLBACK_PROCESSING-End--> |
| JSVM_GC_CALLBACK_COLLECT_ALL_AVAILABLE_GARBAGE | 垃圾回收过程中会收集所有可用的垃圾对象。<br><!--Device-JSVM_GC_CALLBACK_COLLECT_ALL_AVAILABLE_GARBAGE--><!--Device-JSVM_GC_CALLBACK_COLLECT_ALL_AVAILABLE_GARBAGE-End--> |
| JSVM_GC_CALLBACK_COLLECT_ALL_EXTERNAL_MEMORY | 垃圾回收时会收集所有的外部内存。<br><!--Device-JSVM_GC_CALLBACK_COLLECT_ALL_EXTERNAL_MEMORY--><!--Device-JSVM_GC_CALLBACK_COLLECT_ALL_EXTERNAL_MEMORY-End--> |
| JSVM_GC_CALLBACK_SCHEDULE_IDLE_GARBAGE_COLLECTION | 在空闲时调度垃圾回收。<br><!--Device-JSVM_GC_CALLBACK_SCHEDULE_IDLE_GARBAGE_COLLECTION--><!--Device-JSVM_GC_CALLBACK_SCHEDULE_IDLE_GARBAGE_COLLECTION-End--> |

### JSVM_PromiseRejectEvent

```c
enum JSVM_PromiseRejectEvent
```

**描述：**

promise-reject事件。

<!--Device-enum JSVM_PromiseRejectEvent--><!--Device-enum JSVM_PromiseRejectEvent-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_PROMISE_REJECT_OTHER_REASONS = 0 | Promise被拒绝，但拒绝的原因未知或不明确。<br><!--Device-JSVM_PROMISE_REJECT_OTHER_REASONS = 0--><!--Device-JSVM_PROMISE_REJECT_OTHER_REASONS = 0-End--> |
| JSVM_PROMISE_REJECT_WITH_NO_HANDLER = 1 | Promise被拒绝但没有处理程序。<br><!--Device-JSVM_PROMISE_REJECT_WITH_NO_HANDLER = 1--><!--Device-JSVM_PROMISE_REJECT_WITH_NO_HANDLER = 1-End--> |
| JSVM_PROMISE_ADD_HANDLER_AFTER_REJECTED = 2 | Promise已被拒绝后，再添加处理程序。<br><!--Device-JSVM_PROMISE_ADD_HANDLER_AFTER_REJECTED = 2--><!--Device-JSVM_PROMISE_ADD_HANDLER_AFTER_REJECTED = 2-End--> |
| JSVM_PROMISE_REJECT_AFTER_RESOLVED = 3 | Promise已被解决后，再尝试拒绝该Promise。<br><!--Device-JSVM_PROMISE_REJECT_AFTER_RESOLVED = 3--><!--Device-JSVM_PROMISE_REJECT_AFTER_RESOLVED = 3-End--> |
| JSVM_PROMISE_RESOLVE_AFTER_RESOLVED = 4 | Promise已被解决后，再尝试解决该Promise。<br><!--Device-JSVM_PROMISE_RESOLVE_AFTER_RESOLVED = 4--><!--Device-JSVM_PROMISE_RESOLVE_AFTER_RESOLVED = 4-End--> |

### JSVM_MessageErrorLevel

```c
enum JSVM_MessageErrorLevel
```

**描述：**

message的报错级别。

<!--Device-enum JSVM_MessageErrorLevel--><!--Device-enum JSVM_MessageErrorLevel-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_MESSAGE_LOG = (1 << 0) | Log级别的信息。<br><!--Device-JSVM_MESSAGE_LOG = (1 << 0)--><!--Device-JSVM_MESSAGE_LOG = (1 << 0)-End--> |
| JSVM_MESSAGE_DEBUG = (1 << 1) | Debug级别的信息。<br><!--Device-JSVM_MESSAGE_DEBUG = (1 << 1)--><!--Device-JSVM_MESSAGE_DEBUG = (1 << 1)-End--> |
| JSVM_MESSAGE_INFO = (1 << 2) | Info级别的信息。<br><!--Device-JSVM_MESSAGE_INFO = (1 << 2)--><!--Device-JSVM_MESSAGE_INFO = (1 << 2)-End--> |
| JSVM_MESSAGE_ERROR = (1 << 3) | Error级别的信息。<br><!--Device-JSVM_MESSAGE_ERROR = (1 << 3)--><!--Device-JSVM_MESSAGE_ERROR = (1 << 3)-End--> |
| JSVM_MESSAGE_WARNING = (1 << 4) | Warning级别的信息。<br><!--Device-JSVM_MESSAGE_WARNING = (1 << 4)--><!--Device-JSVM_MESSAGE_WARNING = (1 << 4)-End--> |
| JSVM_MESSAGE_ALL = JSVM_MESSAGE_LOG \| JSVM_MESSAGE_DEBUG \| JSVM_MESSAGE_INFO \| JSVM_MESSAGE_ERROR \| JSVM_MESSAGE_WARNING | 所有级别的信息。<br><!--Device-JSVM_MESSAGE_ALL = JSVM_MESSAGE_LOG \| JSVM_MESSAGE_DEBUG \| JSVM_MESSAGE_INFO \| JSVM_MESSAGE_ERROR \| JSVM_MESSAGE_WARNING--><!--Device-JSVM_MESSAGE_ALL = JSVM_MESSAGE_LOG \| JSVM_MESSAGE_DEBUG \| JSVM_MESSAGE_INFO \| JSVM_MESSAGE_ERROR \| JSVM_MESSAGE_WARNING-End--> |

### JSVM_DefineClassOptionsId

```c
enum JSVM_DefineClassOptionsId
```

**描述：**

定义Class的选项ID。

<!--Device-enum JSVM_DefineClassOptionsId--><!--Device-enum JSVM_DefineClassOptionsId-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

| 枚举项 | 描述 |
| -- | -- |
| JSVM_DEFINE_CLASS_NORMAL | 在常规模式下定义Class。<br><!--Device-JSVM_DEFINE_CLASS_NORMAL--><!--Device-JSVM_DEFINE_CLASS_NORMAL-End--> |
| JSVM_DEFINE_CLASS_WITH_COUNT | 为所创建的Class预留指定数量的interfield槽位，在这些槽位中可以存放native-data。<br><!--Device-JSVM_DEFINE_CLASS_WITH_COUNT--><!--Device-JSVM_DEFINE_CLASS_WITH_COUNT-End--> |
| JSVM_DEFINE_CLASS_WITH_PROPERTY_HANDLER | 为所创建的Class设置监听拦截属性以及设置作为函数调用时回调函数。<br><!--Device-JSVM_DEFINE_CLASS_WITH_PROPERTY_HANDLER--><!--Device-JSVM_DEFINE_CLASS_WITH_PROPERTY_HANDLER-End--> |

### JSVM_DebugOption

```c
enum JSVM_DebugOption
```

**描述：**

调试选项。

<!--Device-enum JSVM_DebugOption--><!--Device-enum JSVM_DebugOption-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 20

| 枚举项 | 描述 |
| -- | -- |
| JSVM_SCOPE_CHECK | scope校验功能。<br><!--Device-JSVM_SCOPE_CHECK--><!--Device-JSVM_SCOPE_CHECK-End--> |


## 函数说明

### JSVM_Finalize()

```c
typedef void (JSVM_CDECL* JSVM_Finalize)(JSVM_Env env, void* finalizeData, void* finalizeHint)
```

**描述：**

函数指针类型，当native类型对象或数据与JS对象被关联时，传入该指针。该函数将会 在关联的JS对象被GC回收时被调用，用以执行native的清理动作。

<!--Device-typedef void (JSVM_CDECL* JSVM_Finalize)(JSVM_Env env, void* finalizeData, void* finalizeHint)--><!--Device-typedef void (JSVM_CDECL* JSVM_Finalize)(JSVM_Env env, void* finalizeData, void* finalizeHint)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 11

### JSVM_FinalizeArrayBuffer()

```c
#ifdef JSVM_EXPERIMENTAL
typedef void(JSVM_CDECL* JSVM_FinalizeArrayBuffer)(JSVM_Env env, void* finalizeData, void* finalizeHint, bool copied);
#endif // JSVM_EXPERIMENTAL
```

**描述：**

用于从外部内存创建的 ArrayBuffer 的 Finalize 回调函数指针类型。<br> 与 JSVM_Finalize 类似，但包含一个 copied 参数，用于指示引擎是否将外部数据拷贝到内部缓冲区 （true）或使用了零拷贝方式（false）。当 copied 为 true 时，引擎不持有对原始外部数据的引用， 调用方可在 API 调用返回后立即释放。当 copied 为 false 时，finalizeData 指向引擎正在释放 的原始外部内存，回调函数应对其进行释放。

<!--Device-typedef void(JSVM_CDECL* JSVM_FinalizeArrayBuffer)(JSVM_Env env, void* finalizeData, void* finalizeHint, bool copied)--><!--Device-typedef void(JSVM_CDECL* JSVM_FinalizeArrayBuffer)(JSVM_Env env, void* finalizeData, void* finalizeHint, bool copied)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 26.0.0

### JSVM_OutputStream()

```c
typedef bool (JSVM_CDECL* JSVM_OutputStream)(const char* data, int size, void* streamData)
```

**描述：**

输出流回调的函数指针类型。参数data是指输出的数据指针。参数size是指输出的数据大小。 空数据指针指示流的结尾。参数streamData是指与回调一起传递给API函数的指针，该API函数向输出流生成数据。

<!--Device-typedef bool (JSVM_CDECL* JSVM_OutputStream)(const char* data, int size, void* streamData)--><!--Device-typedef bool (JSVM_CDECL* JSVM_OutputStream)(const char* data, int size, void* streamData)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 12

**返回值：**

| 类型 | 说明 |
| -- | -- |
| bool | 返回true表示流可以继续接受数据，返回false将中止流。 |

### JSVM_HandlerForGC()

```c
typedef void (JSVM_CDECL* JSVM_HandlerForGC)(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void* data)
```

**描述：**

GC回调的函数指针类型。

<!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForGC)(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void* data)--><!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForGC)(JSVM_VM vm, JSVM_GCType gcType, JSVM_GCCallbackFlags flags, void* data)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

### JSVM_HandlerForOOMError()

```c
typedef void (JSVM_CDECL* JSVM_HandlerForOOMError)(const char* location, const char* detail, bool isHeapOOM)
```

**描述：**

OOM-Error回调的函数指针类型。

<!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForOOMError)(const char* location, const char* detail, bool isHeapOOM)--><!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForOOMError)(const char* location, const char* detail, bool isHeapOOM)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

### JSVM_HandlerForFatalError()

```c
typedef void (JSVM_CDECL* JSVM_HandlerForFatalError)(const char* location, const char* message)
```

**描述：**

Fatal-Error回调的函数指针类型。

<!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForFatalError)(const char* location, const char* message)--><!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForFatalError)(const char* location, const char* message)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

### JSVM_HandlerForPromiseReject()

```c
typedef void (JSVM_CDECL* JSVM_HandlerForPromiseReject)(JSVM_Env env, JSVM_PromiseRejectEvent rejectEvent, JSVM_Value rejectInfo)
```

**描述：**

Promise-Reject回调的函数指针类型。

<!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForPromiseReject)(JSVM_Env env, JSVM_PromiseRejectEvent rejectEvent, JSVM_Value rejectInfo)--><!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForPromiseReject)(JSVM_Env env, JSVM_PromiseRejectEvent rejectEvent, JSVM_Value rejectInfo)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 18

### JSVM_HandlerForHeapThreshold()

```c
typedef void (JSVM_CDECL* JSVM_HandlerForHeapThreshold)(JSVM_VM vm, uint64_t threshold, void* data)
```

**描述：**

堆阈值回调的函数指针类型。

<!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForHeapThreshold)(JSVM_VM vm, uint64_t threshold, void* data)--><!--Device-typedef void (JSVM_CDECL* JSVM_HandlerForHeapThreshold)(JSVM_VM vm, uint64_t threshold, void* data)-End-->

**系统能力：** SystemCapability.ArkCompiler.JSVM

**起始版本：** 26.0.0

**参数：**

| 参数项 | 描述 |
| -- | -- |
| )(JSVM_VM vm | 堆使用量达到阈值的VM实例。 |
| uint64_t threshold | 堆使用量阈值（以字节为单位）。 |
| void\* data | 原生指针数据。 |


