---
kits: ["ArkTS Kit / 方舟编程语言"]
description: "介绍原生C++模块如何使用thread_local管理用途固定的线程私有数据，说明迁移判定、收益与成本评估、代码改造、调测验证及回退方法，帮助开发者减少业务显式申请的pthread key。"
keywords: [pthread key, pthread_key_create, thread_local, 线程私有数据, TSD, 线程局部存储, TLS, PTHREAD_KEYS_MAX]
doctype: guide
status: active
---

# 使用thread_local管理线程私有数据

<!--Kit: ArkTS-->
<!--Subsystem: arkcompiler-->
<!--Owner: @da_wei_li11-->
<!--Designer: @liyiming13-->
<!--Tester: @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->

## 场景介绍

原生C++模块可以使用pthread key（类型为`pthread_key_t`）保存各线程独立的计数、缓存或上下文。应用、运行时和第三方库共享进程内的key配额。同一个key可供多个线程使用，每个线程分别存取自己的关联值。

同一用途重复创建key会占用额外配额。配额用尽时，`pthread_key_create()`会返回`EAGAIN`。使用pthread key管理对象时，业务代码还需要处理初始化、访问和资源清理。

对于用途固定、由模块管理的每线程状态，可以评估改用C++ `thread_local`，减少业务显式创建的key。根据下表判断现有用法是否适合迁移，并在迁移时保持原有的访问和清理行为。

| 业务场景 | 迁移建议 |
| --- | --- |
| C++模块管理的固定用途线程计数、缓存或上下文 | 可以评估迁移，通过统一访问函数取得当前线程实例。 |
| 对象拥有内存、文件或其他资源 | 使用具有明确析构逻辑的类型或智能指针，保持原有资源所有权和清理责任。 |
| 需要在运行时按需创建数量不固定的key，或由外部调用者传入key | 保留原接口或重新设计上下文管理。固定的`thread_local`变量无法直接表达由调用者指定的key或运行时决定的key数量。 |
| 原key保存借用指针，即由外部持有并负责释放的对象指针 | 在能够维持对象有效期的前提下，保留借用关系、设置和清空接口，以及嵌套调用时旧指针的保存与恢复。 |
| 线程池任务、协程或可能跨线程调度的任务上下文 | 先判断数据是随执行线程还是随任务存续。`thread_local`绑定执行线程，随任务跨线程传递的状态应由任务上下文管理。 |

## 基本概念

| 概念 | 说明 |
| --- | --- |
| pthread key | 进程内分配的键，类型为`pthread_key_t`。多个线程可共用一个key，各自设置或读取自己的关联值。 |
| TSD（Thread-Specific Data，线程私有数据） | 通过pthread key访问线程私有数据的机制。使用`pthread_key_create()`创建key，使用`pthread_setspecific()`和`pthread_getspecific()`设置、读取当前线程的关联值。 |
| TLS（Thread-Local Storage，线程局部存储） | 为线程保存各自独立数据的存储机制。 |
| `thread_local` | C++11引入的关键字，用于声明具有线程存储期的变量。各线程的实例相互独立，已构造的对象在线程退出时析构。 |
| RAII（Resource Acquisition Is Initialization，资源获取即初始化） | 将资源的所有权与对象的生命周期绑定，由对象的析构函数释放资源。 |
| musl libc | OpenHarmony使用的C标准库实现，提供`pthread_key_create()`等POSIX线程接口。 |

## 约束与限制

- **语言和运行时支持：** 本文示例适用于C++11及以上。纯C模块可评估C11 `_Thread_local`或C++封装。使用C11 `_Thread_local`或编译器`__thread`存放线程状态时，需单独设计原析构回调负责的清理逻辑。
- **key配额：** 当前OpenHarmony musl源码中，[`PTHREAD_KEYS_MAX`](https://gitcode.com/openharmony/third_party_musl/blob/master/include/limits.h) 为128，表示进程内可同时分配的key数量上限。目标产品的实际额度以使用的源码版本和构建配置为准。该额度耗尽时，`pthread_key_create()`返回`EAGAIN`。移植到其他平台时，应核对该平台的实际额度。[`_POSIX_THREAD_KEYS_MAX`](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/limits.h.html) 规定的是实现至少应支持的数量。
- **初始化与析构：** 动态初始化和析构登记可能分配内存。涉及信号处理或分配器重入的路径，应避免在其中触发复杂对象的构造或析构。
- **模块生命周期：** `thread_local`不提供统一撤销所有线程实例的接口。需要提前回收对象时，应由各线程协作，或调整模块生命周期。涉及`dlopen()`、`dlclose()`、TLS析构回调和工作线程并存的场景，应验证目标运行时的卸载策略，保证对象及其析构代码在使用期间有效。
- **异常退出：** 崩溃、强制结束及`_exit()`等路径不能依赖常规线程析构释放业务资源。迁移也不改变多线程进程`fork()`后、`execve()`前的异步信号安全限制。

## 迁移收益与成本评估

迁移前后应在相同的目标架构、工具链、构建选项、线程数量和业务负载下比较。各项结果以目标产品的测量为准。

| 评估项 | 对比方法 |
| --- | --- |
| 业务显式创建的key | 在相同的业务路径下，统计该模块通过`pthread_key_create()`成功分配且尚未注销的key。本文计数器示例由所有线程共用一个业务key，迁移后该模块的数量由1个降为0个。线程数量不会改变这个差值。运行时内部可能使用的key单独考虑。 |
| 内存 | 用相同的线程数量运行同一业务场景，比较迁移前后的内存占用。评估时考虑TLS对象大小、实际访问对象的线程数，以及迁移前后对象和附属资源的分配。 |
| 产物体积 | 比较相同链接方式、优化和裁剪配置下的可执行文件或动态库大小。 |
| 性能 | 分别比较首次访问和后续访问的开销。涉及频繁创建和结束线程的业务，还需在相同负载下比较线程退出时的清理开销。 |
| 改造成本与兼容风险 | 盘点需要修改的调用点、主动重置路径和资源清理责任。若访问接口跨动态库使用，核对对外接口及已有调用方的兼容性。 |

同一用途出现重复创建key时，可以先修正为创建一次并复用，再评估迁移的额外收益。

## 环境准备

- 使用与目标产品版本配套的OpenHarmony SDK和现有NDK工程，将工程的C++语言标准设置为C++11或以上。构建方法请参见[使用命令行CMake构建NDK工程](build-with-ndk-cmake.md)。
- 确认目标架构、编译器和运行时支持所需的TLS初始化及析构行为。涉及线程池、动态库加载和卸载时，准备相应的业务测试场景。
- 记录现有实现的访问、清理行为和业务key使用量，作为迁移后的对照。涉及跨动态库调用时，确认需要保持的对外接口和ABI约定。

本文以只保存计数、不拥有额外资源的`ThreadContext`为例说明迁移过程。迁移前后示例是两种替代实现，应分别构建；资源清理示例用于说明按需分配和主动重置。

## 开发流程

| 阶段 | 关键动作 | 完成标准 |
| --- | --- | --- |
| 盘点key | 梳理创建、读取、设置、删除及析构回调，确认用途和所有权。 | 明确需要保留的状态和清理行为。 |
| 迁移线程状态 | 在统一访问函数中使用`thread_local`。 | 同一线程复用实例，不同线程实例独立。 |
| 保持资源清理行为 | 根据所有权选择对象、智能指针或借用指针。 | 线程退出和主动重置时的清理责任明确。 |
| 迁移调用点 | 调整读取、赋值、清空及上下文切换操作。 | 所有调用点使用新入口，错误处理符合预期。 |
| 清理旧机制 | 移除不再使用的业务key及其管理代码。 | 旧对象已妥善清理，无重复释放。 |

完成迁移操作后，按[调测验证](#调测验证)检查示例输出和业务行为。

## 开发步骤

1. 盘点现有key的使用与所有权。

   查找同一key的`pthread_key_create()`、`pthread_getspecific()`、`pthread_setspecific()`、`pthread_key_delete()`和析构回调，确认它表示用途固定的每个线程状态，并记录对象由谁创建、由谁释放、何时替换或清空。

   以下是迁移前的实现：整个模块通过`pthread_once()`只创建一个key；当前线程首次访问时分配对象，线程退出时由登记的析构回调释放。

   ```cpp
   #include <cerrno>
   #include <new>
   #include <pthread.h>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   // 整个模块共用一个 key；pthread_once 保证只创建一次。
   static pthread_once_t g_once = PTHREAD_ONCE_INIT;
   static pthread_key_t g_contextKey;
   static int g_keyError;

   // 线程退出时被调用，释放该线程关联的实例。
   static void DestroyContext(void *value)
   {
       delete static_cast<ThreadContext *>(value);
   }

   static void CreateContextKey()
   {
       g_keyError = pthread_key_create(&g_contextKey, DestroyContext);
   }

   int GetThreadContext(ThreadContext **out)
   {
       if (out == nullptr) {
           return EINVAL;
       }
       *out = nullptr;
       int ret = pthread_once(&g_once, CreateContextKey);
       if (ret != 0 || g_keyError != 0) {
           return ret != 0 ? ret : g_keyError;
       }
       auto* context = static_cast<ThreadContext *>(pthread_getspecific(g_contextKey));
       if (context == nullptr) {
           // 当前线程首次访问时创建实例。
           context = new (std::nothrow) ThreadContext{};
           if (context == nullptr) {
               return ENOMEM;
           }
           ret = pthread_setspecific(g_contextKey, context);
           if (ret != 0) {
               // 登记失败时回滚，避免泄漏。
               delete context;
               return ret;
           }
       }
       *out = context;
       return 0;
   }
   ```

   示例用`new/delete`管理对象。盘点业务代码时，应确认分配与释放方式匹配；如果不同业务实例原先各自创建key，不能直接用一个TLS变量将它们的状态合并。

2. 使用`thread_local`管理用途固定的线程状态。

   在一个`.cpp`文件中提供唯一的`GetThreadContext()`实现，将key的读取和首次分配逻辑替换为函数内的`thread_local`对象。调用方继续通过该函数获取当前线程的实例。

   以下完整示例使用主线程和两个工作线程验证状态访问，可保存为`thread_local_after.cpp`并构建为独立Native可执行程序。迁移业务模块时，将访问函数及上下文定义放入模块实现文件，验证用的`main()`放入独立测试程序。

   ```cpp
   #include <cerrno>
   #include <iostream>
   #include <thread>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   int GetThreadContext(ThreadContext **out)
   {
       if (out == nullptr) {
           return EINVAL;
       }
       static thread_local ThreadContext context{};
       *out = &context;
       return 0;
   }

   static unsigned int CountRequests()
   {
       ThreadContext *ctx = nullptr;
       if (GetThreadContext(&ctx) != 0) {
           return 0;
       }
       ctx->requestCount++;
       // 同一线程再次调用，返回同一实例，计数继续累计；此演示路径不会失败，故省略返回值检查。
       GetThreadContext(&ctx);
       ctx->requestCount++;
       return ctx->requestCount;
   }

   int main()
   {
       unsigned int countMain = CountRequests();
       unsigned int count1 = 0;
       unsigned int count2 = 0;
       std::thread t1([&count1] { count1 = CountRequests(); });
       std::thread t2([&count2] { count2 = CountRequests(); });
       t1.join();
       t2.join();

       std::cout << "main: count=" << countMain << std::endl;
       std::cout << "thread-1: count=" << count1 << std::endl;
       std::cout << "thread-2: count=" << count2 << std::endl;
       return 0;
   }
   ```

   避免将带`static`内部链接的访问函数复制到多个源文件或公共头文件中。多个动态库需要访问同一份业务状态时，将访问函数和`thread_local`变量放在同一个动态库中，让各调用方使用该动态库同一加载实例提供的入口。将同一实现分别编入多个动态库（包括通过静态库链接），可能使同一线程也获得多份独立状态。按[调测验证](#调测验证)中的跨动态库访问项确认是否共享同一实例。

   此例的上下文只包含计数，业务原有的key耗尽和堆分配失败路径随实现改变。对于具有复杂构造函数的类型，仍需核对初始化失败和异常处理策略。

3. 根据资源所有权补齐析构和主动清理逻辑。

   如果上下文拥有内存、文件或其他资源，使用能够在析构时完成清理的对象或封装。若仅将原实现替换为以下裸指针声明（片段仅为声明示意，不能独立编译），线程退出时不会自动`delete`指针指向的对象：

   ```cpp
   static thread_local ThreadContext *context;
   ```

   如果需要按需创建和提前释放，可以使用智能指针。以下为独立的资源管理示例，使用时根据业务需要调整`ThreadContext`定义：

   ```cpp
   #include <memory>
   #include <new>

   struct ThreadContext {
       unsigned int requestCount = 0;
   };

   static std::unique_ptr<ThreadContext>& CurrentContext()
   {
       // 每个线程独立持有一份，按需创建，线程退出时自动释放。
       static thread_local std::unique_ptr<ThreadContext> context;
       return context;
   }

   ThreadContext *GetOrCreateContext()
   {
       auto& context = CurrentContext();
       if (!context) {
           // 首次调用时创建实例；分配失败返回空指针，由调用方检查。
           context.reset(new (std::nothrow) ThreadContext);
       }
       return context.get();
   }

   void ResetCurrentContext()
   {
       // 只清理调用线程的实例，外部持有的指针立即失效。
       CurrentContext().reset();
   }
   ```

   调用方应检查`GetOrCreateContext()`是否返回空指针。`new (std::nothrow)`在对象存储分配失败时返回空指针；若构造函数可能抛出异常，还需遵循项目的异常处理策略。

   > **注意：**
   >
   > `ResetCurrentContext()`只清理调用线程的对象，调用后外部持有的对象指针立即失效。线程池中的线程可能长期不退出，应在请求结束或上下文切换时主动重置状态，及时清理敏感信息和资源。

   如果原key保存的是外部拥有的指针，应继续保持借用关系，并保留设置、清空以及嵌套调用时旧指针的保存与恢复。不要为借用指针引入资源所有权。

4. 迁移读取、替换和清空操作。

   将全部调用点切换到统一入口，并按下表核对行为，特别是旧值释放和调用方的错误处理。

   | 原有操作 | 迁移后的处理 |
   | --- | --- |
   | `pthread_getspecific()`读取当前线程状态 | 通过统一访问函数取得当前线程对象。 |
   | `pthread_setspecific()`设置或替换关联值 | 根据所有权执行对象赋值、智能指针重置或借用指针设置，核对旧值的释放责任。 |
   | `pthread_setspecific(key, nullptr)`清空关联值 | 调用对应的清空或重置接口，确认是否需要释放旧对象。 |
   | 析构回调清理资源 | 由对象析构函数或拥有资源的封装完成等价清理。 |

   `pthread_setspecific(key, nullptr)`只清空关联值，不会自动释放旧对象；智能指针的`reset()`会释放对象。迁移时应同步调整调用方，避免重复释放。原有调用点若依赖key耗尽或堆分配失败的返回值，也应按新实现重新核对。

5. 清理不再使用的key管理代码。

   > **注意：**
   >
   > `pthread_key_delete()`只注销进程内各线程共用的key，不会调用析构回调或释放关联对象。停用旧实现时，应先安排各线程停止访问并清理旧对象，再注销key。

   完成全部调用点迁移，并确认清理责任已由新实现覆盖后，移除不再使用的业务key、`pthread_once_t`控制对象、旧析构回调及对应的释放代码。

   线程退出时，pthread TSD机制在调用已登记的析构回调前会清空当前线程对该key的关联值。如果回调再次为该key设置非空值，后续清理轮次可能再次调用该回调。当前OpenHarmony musl实现最多进行4轮TSD析构清理（`PTHREAD_DESTRUCTOR_ITERATIONS`）。

   C++ `thread_local`对象的析构不沿用TSD的多轮回调机制，已构造的对象按构造的逆序各析构一次。迁移前应检查原回调是否依赖重复调用或其他对象的清理顺序，并在新实现中显式安排所需的清理步骤。

## 调测验证

1. 使用目标产品配套的SDK构建迁移后的代码。

   将`thread_local_after.cpp`作为独立Native可执行程序的源文件，启用C++11或以上标准，构建方式请参见[使用命令行CMake构建NDK工程](build-with-ndk-cmake.md)。C++标准库链接方式根据部署需要选择：

   - `OHOS_STL=c++_static`：静态链接C++标准库，无需额外部署`libc++_shared.so`。程序仍依赖目标设备的libc和动态加载器。
   - `OHOS_STL=c++_shared`：默认方式。可执行程序运行时依赖`libc++_shared.so`，需将其随产物一并部署；该库位于SDK的native/llvm/lib目录下与目标架构对应的子目录，具体路径以实际SDK版本为准。

   迁移前的实现和资源管理示例没有`main()`，应分别接入相应的模块或测试入口后编译。

2. 在目标设备上运行迁移后的完整示例，检查输出。

   使用hdc将可执行程序发送到设备并运行。确认产物的目标架构与设备匹配，将命令中的`thread_local_after`替换为实际产物名。详细用法请参见[hdc工具](../dfx/hdc.md)。

   采用`c++_static`构建时，运行以下命令：

   ```bash
   hdc file send thread_local_after /data/local/tmp/thread_local_after
   hdc shell "chmod +x /data/local/tmp/thread_local_after"
   hdc shell /data/local/tmp/thread_local_after
   ```

   采用`c++_shared`构建时，将同一SDK中与目标架构匹配的`libc++_shared.so`一并发送到设备，并在运行时指定库搜索目录。以下命令假定主机的当前目录包含可执行文件和对应的动态库：

   ```bash
   hdc file send thread_local_after /data/local/tmp/thread_local_after
   hdc file send libc++_shared.so /data/local/tmp/libc++_shared.so
   hdc shell "chmod +x /data/local/tmp/thread_local_after"
   hdc shell "LD_LIBRARY_PATH=/data/local/tmp /data/local/tmp/thread_local_after"
   ```

   可执行程序的预期输出如下：

   ```text
   main: count=2
   thread-1: count=2
   thread-2: count=2
   ```

   同一线程内两次调用`GetThreadContext()`返回同一实例，计数累计为2；不同线程的计数互不影响。示例在工作线程内将计数写回普通局部变量，由主线程在`join()`之后统一输出，避免在线程退出后访问已结束生命周期的TLS对象。

3. 在实际业务场景中验证迁移后的行为。

   | 验证项 | 验证方法与预期结果 |
   | --- | --- |
   | 同线程状态保持 | 在同一线程多次取得上下文，确认返回同一实例，已有状态继续保留。 |
   | 不同线程隔离 | 让多个线程同时访问并修改上下文，确认各线程状态互不影响。 |
   | 线程退出清理 | 对拥有资源的对象记录创建和释放，确认线程退出时资源只清理一次。 |
   | 主动重置 | 调用`ResetCurrentContext()`后确认旧资源释放；再次获取时得到已初始化的上下文，调用方未继续使用旧指针。 |
   | 线程池复用 | 连续执行不同请求或任务，确认切换时按业务要求重置状态，未残留上一任务的数据。 |
   | 失败处理 | 按实际类型验证分配失败、构造失败及调用方错误处理，确认无泄漏或重复释放。 |
   | 模块生命周期 | 涉及加载和卸载的模块，验证工作线程、对象和析构代码的生命周期匹配，无失效回调或对象访问。 |
   | key使用量 | 按[迁移收益与成本评估](#迁移收益与成本评估)中的口径，在相同场景下对比迁移前后的业务key数量，核对差值是否符合预期。 |
   | 跨动态库访问 | 让同一线程分别从不同动态库调用访问入口，确认返回的对象地址一致，并验证从一个模块写入的状态可由另一个模块读出。 |

## 共存与回退

- **分批迁移：** 按模块或状态用途分批迁移。不同用途可以分别使用pthread key和`thread_local`。同一份业务状态在同一部署版本中使用统一的访问入口和一套实现，确保各调用点读写的是同一份状态。若需在运行中的进程内停用旧的pthread key实现，按[开发步骤](#开发步骤)中的第5步清理旧对象并注销key。
- **回退：** 如果调测未通过或目标运行时不满足要求，按产品发布流程恢复已验证的旧构建产物及其配套依赖，重启受影响的进程。回退后在相同的业务场景下检查访问、清理及错误处理行为，确认旧实现恢复正常。

## 常见问题

### 迁移后业务显式创建的key数量未减少

**问题现象**

在相同的业务场景下，对比迁移前后业务显式创建的key数量，发现数量没有减少。

**可能原因**

旧的key创建路径仍在运行，或者统计时把运行时内部的key或其他模块的key计入了本模块的用量。

**解决方法**

检查已迁移状态的初始化路径和全部调用点，确认旧实现不再为该状态申请key。按[迁移收益与成本评估](#迁移收益与成本评估)中的口径重新统计。本示例的所有线程原本共用一个业务key，迁移后预期减少一个业务key。

### 同一业务出现多份独立状态

**问题现象**

迁移后不同源文件或不同模块访问同名上下文时，各自持有独立实例，状态互不可见。

**可能原因**

访问函数带`static`内部链接并被复制到多个源文件，或跨动态库各自定义了同名TLS变量。

**解决方法**

在单个`.cpp`文件中提供唯一的访问入口，并让全部调用点通过该入口访问。跨动态库调用时同样统一入口，不能仅凭相同变量名认为各模块共享同一份TLS定义。

## 参考资料

以下链接指向OpenHarmony musl仓的master分支，用于理解实现。key上限、TLS析构行为及运行时开销，以目标产品所用的源码版本和构建配置为准。

- [key创建、删除与TSD析构](https://gitcode.com/openharmony/third_party_musl/blob/master/src/thread/pthread_key_create.c)
- [C++ TLS析构登记](https://gitcode.com/openharmony/third_party_musl/blob/master/src/exit/cxa_thread_atexit_impl.c)：保留`CXA_THREAD_USE_TSD`和`CXA_THREAD_USE_TLS`两条实现路径，TSD路径使用一个内部key管理C++ TLS析构，并非每个`thread_local`对象各创建一个key。
- [OpenHarmony Linux线程退出](https://gitcode.com/openharmony/third_party_musl/blob/master/src/thread/linux/pthread_create.c)
- [当前key上限定义](https://gitcode.com/openharmony/third_party_musl/blob/master/include/limits.h)
