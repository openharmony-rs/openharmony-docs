# 使用trace分析native内存日志

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Lutao98-->
<!--Designer: @ancimoon-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

`trace`是[mem-analyzer工具](mem-analyzer-overview.md)的子命令（别名`tr`），用于分析OpenHarmony设备侧采集的htrace内存日志文件，帮助开发者分析定位内存泄漏问题。

`trace`子命令的主要功能是解析htrace内存日志文件，提取调用栈信息，得到每个函数的内存占用情况，然后按函数进行聚合，识别出热点函数，生成上游调用者和下游被调用者等可视化分析报告。支持分析的资源类别见[参数列表](#参数列表)中`-c`参数。

`trace`子命令支持以下两种工作模式：

- **分析模式**（默认）：解析htrace日志并按函数聚合分析，识别热点函数，生成[HTML格式](#分析模式html格式)或[JSON格式](#分析模式json格式)的分析报告。
- **解析模式**（通过`-p`参数开启）：仅解析htrace日志，不做聚合分析，输出全部资源类型的调用栈数据，只支持[JSON格式](#解析模式json格式)。

> **说明：**
>
> 此功能仅识别出热点函数和上下游调用链信息。使用者需根据实际情况判断是否发生内存泄漏，以及具体泄漏点。

## 参数列表

`trace`子命令的使用方式如下：

```bash
mem-analyzer trace [参数] <文件路径>
```

`<文件路径>`指定待分析的htrace日志文件，即[hiprofiler](hiprofiler.md)采集的原生内存日志文件，包含调用栈数据。trace子命令忽略文件扩展名，默认将输入内容按htrace格式处理，且一次仅分析一个文件。若文件不是有效的htrace格式，分析流程将异常终止，错误信息和解决方案见[报错说明](#报错说明)。

trace子命令支持的参数及其功能如下：

| 参数名 | 功能描述 |
|---|---|
| `-c, --category <CATEGORY>` | 资源类别：<br>nativeheap（默认）：nativeheap堆内存分配（malloc/free）。<br>mmap：mmap内存映射（匿名映射 + 文件映射）。<br>dma：DMA/ION内存分配。<br>ashmem：匿名共享内存。<br>fd：文件描述符分配。<br>thread：线程创建/销毁。<br>**说明：**<br>`-c`参数仅在分析模式下生效，解析模式下被忽略，此时输出全部资源类型的调用栈。<br>`mmap`类别会把结果拆成两个子维度——`mmap-anon（匿名映射）`按符号分析（与`nativeheap`类似），`mmap-filepage（文件映射）`按文件聚合分析（输出Top文件）。 |
| `-s, --scope <SCOPE>` | 分析范围：app-only、system-only、app-and-system（默认）、mixed。详情见下方**scope参数详细说明**。<br>**说明：**<br>`-s`参数仅在分析模式下生效，解析模式下被忽略，此时输出全部资源类型的调用栈。 |
| `-n, --top-n <N>` | 分析报告中显示Top N符号，默认**10**。<br>**说明：**<br>`-n`参数仅在分析模式下生效，解析模式下被忽略，此时输出全部资源类型的调用栈。 |
| `-S, --so-dir <DIR>` | native `.so` 符号表目录，离线符号化，缺省不做符号化解析。`.so`文件需与设备侧实际运行版本一致，否则符号化结果可能不正确。 |
| `-l, --leaklist <FILE>` | NativeLeaks不可达内存快照文件，包含可疑泄漏地址，通过hiprofiler[开启NativeLeaks特性](hiprofiler.md#开启nativeleaks特性)后抓取。指定后仅统计与可疑泄漏地址关联的调用链。 |
| `-p, --parse-only` | 设置为解析模式，只支持[JSON格式](#解析模式json格式)。 |
| `-f, --format <FORMAT>` | 输出格式：`html`或`json`；分析模式默认输出[HTML格式](#分析模式html格式)，适用于人工分析；流水线自动化分析可使用[JSON格式](#分析模式json格式)。 |
| `-o, --auto-open` | 处理完成后自动打开结果文件。 |
| `-d, --out-dir <DIR>` | 输出目录，默认当前目录下的out目录。 |
| `-h, --help` | 显示帮助信息。 |

**scope参数详细说明：**

控制Top符号列表中包含的函数符号：

| 值 | 说明 | 适用场景 |
|---|---|---|
| `app-only` | 仅显示应用层函数符号，如`libentry.so`。 | 排查应用自身的内存泄漏。 |
| `system-only` | 仅显示系统层函数符号，如`libc.so`、`libskia.so`。 | 排查系统库或框架层泄漏。 |
| `app-and-system` | 应用层和系统层函数符号分别排行，各占一个标签页（**默认**）。 | 同时查看应用与系统两侧的Top排行。 |
| `mixed` | 应用层和系统层函数符号合并到同一榜单统一排行，显示为单个标签页。 | 关注全局Top排行，不区分符号层级。 |

## 使用示例

当应用发生资源泄漏时，可通过[hiprofiler](hiprofiler.md#抓取指定进程native堆内存调用栈数据)抓取记录分配调用栈的htrace文件，或使用mem-analyzer的[profiler子命令](mem-analyzer-profiler.md)一键采集，然后使用`trace`子命令分析，得到包含Top函数的HTML分析报告来分析定位可疑泄漏点。

### 分析nativeheap内存

当应用发生native内存泄漏时，可通过`-c`参数将资源类别指定为`nativeheap`进行分析。示例命令如下：

```bash
mem-analyzer trace -c nativeheap profile.htrace
```

分析完成后在当前目录下的`out/profile/`目录下生成[HTML报告](#分析模式html格式)，展示Top函数及其上游调用者、下游被调用者的调用链。

> **说明：**
>
> 可省略`-c`参数：`nativeheap`为默认资源类别，省略时trace子命令默认分析nativeheap内存。
>
> 可使用`-c`参数指定其他资源类别分析对应的内存，例如使用`-c dma`分析DMA内存。支持的其他资源类别及说明见[参数列表](#参数列表)中`-c`参数。
>
> 超过1GB的htrace文件分析耗时较长，请耐心等待。

### 仅分析应用函数分配

当仅关注应用层函数时，可以通过`-s`参数指定仅分析应用函数符号，分析生成的[HTML报告](#分析模式html格式)中仅显示应用层函数符号。示例命令如下：

```bash
mem-analyzer trace -c nativeheap -s app-only profile.htrace
```

### 指定报告中显示Top N函数

通过`-n`参数指定Top函数符号数量，分析生成的[HTML报告](#分析模式html格式)中的Top符号表格最多可显示指定数量个按内存大小倒序排列的函数符号。示例命令如下：

```bash
mem-analyzer trace -c nativeheap -n 20 profile.htrace
```

### 仅解析调用栈

当需要得到全部资源类型的调用栈数据时，可使用解析模式。示例命令如下：

```bash
mem-analyzer trace -p profile.htrace
```

解析完成后在当前目录下的`out/profile/`目录下生成[JSON报告](#解析模式json格式)，包含全部资源类型的调用栈数据。

### 按NativeLeaks不可达内存快照文件过滤

如果已经通过[hiprofiler](hiprofiler.md)抓取了[不可达内存快照文件](hiprofiler.md#开启nativeleaks特性)，通过`-l`参数指定快照文件，分析生成的[HTML报告](#分析模式html格式)中仅统计与不可达内存快照文件中地址关联的调用链。示例命令如下：

```bash
mem-analyzer trace -l memleak-native-orphansnapshot-<pid>.txt profile.htrace
```

### 离线符号化分析

通过`-S`参数指定`.so`符号表目录，分析生成的[HTML报告](#分析模式html格式)中，来自该目录下`.so`文件的调用栈帧会被解析为正确的函数名。示例命令如下：

```bash
mem-analyzer trace -S ./so_symbols -c nativeheap profile.htrace
```

> **说明：**
>
> 符号化要求`.so`与设备上实际运行的版本一致，且必须是**unstripped**（保留符号表）的版本，否则无法解析出函数名。可从应用构建产物（如DevEco Studio构建输出）中获取unstripped的`.so`。

### 自动打开报告

使用`-o`参数能在命令执行完成后自动使用操作系统关联的默认程序打开生成的结果文件（如默认浏览器打开HTML报告）：默认打开[HTML报告](#分析模式html格式)，使用`-p`或`-f json`时打开JSON文件。示例命令如下：

```bash
mem-analyzer trace -o -c nativeheap profile.htrace
```

### 自定义符号分类与过滤规则

默认的分类或过滤规则不满足分析需求时，例如需要将某个库归入应用层、或过滤业务噪声符号，可修改工具同级目录下的`config/htrace/trace_analyzer_config.json`配置文件实现。**由于规则配置较为复杂，请谨慎使用**。详细使用说明如下：

配置文件`trace_analyzer_config.json`用于控制符号分类和过滤规则。包含两组规则：**符号分类规则**（`symbol_classification_rules`）和**符号过滤规则**（`symbol_filter_rules`），共同决定哪些符号出现在最终的分析报告中。

**符号分类规则**

`symbol_classification_rules`为数组，可配置多条分类规则，将每个符号归类为app（应用层）或system（系统层）。归类结果用于：

- **scope分组**：`-s`参数依赖此分类决定符号进入哪个标签页。未命中任何规则的符号默认归为system。
- **TS符号标记**：匹配TS源码模式的符号在[HTML报告](#分析模式html格式)中以绿色标识，代表ArkTS/TS/JS/ETS函数。

符号分类规则默认配置如下：
```json
{
  "symbol_classification_rules": [
    {
      "type": "system",
      "lib_contains": [
        "libc++.so",
        "libc++_shared.so",
        "/data/storage/el1/bundle/arkwebcore/libs/arm64/libarkweb_engine.so"
      ]
    },
    {
      "type": "app",
      "lib_contains": [
        "/system/app/",
        "/sys_prod/app/",
        "/data/storage/el1/bundle"
      ]
    },
    {
      "type": "app",
      "require_no_vaddr": true,
      "lib_ends_with": [".hap", ".hsp", ".har"]
    },
    {
      "type": "app",
      "require_no_vaddr": true,
      "lib_ts_pattern": [".ts", ".js", ".ets"]
    }
  ]
}
```

符号分类规则字段说明：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `type` | string | 是 | 分类结果：`"app"`或`"system"`。 |
| `lib_contains` | string[] | 否 | 库**完整路径**中包含任一子串即命中（子串匹配，多值间为OR）。 |
| `lib_ends_with` | string[] | 否 | 库**完整路径**以任一后缀结尾即命中（后缀匹配，多值间为OR）。 |
| `lib_ts_pattern` | string[] | 否 | 库路径匹配`.ts:行:列`/`.js:行:列`/`.ets:行:列`格式（多值间为OR）。 |
| `require_no_vaddr` | bool | 否 | `true`时，符号有虚拟地址则不匹配此规则。用于区分TS源码符号（无虚拟地址）和native符号（有虚拟地址）。 |

多条符号分类规则匹配方式：
- 规则按数组顺序逐条检查，**第一条命中的规则生效**，后续不再检查。
- 同一条规则内，`lib_contains`、`lib_ends_with`、`lib_ts_pattern`三组条件为OR关系，任一命中即整条规则命中。

符号分类规则默认配置实际效果说明如下：

| 优先级 | type | 条件 | 实际效果 |
|---|---|---|---|
| 1 | system | `lib_contains`: `libc++.so`, `libc++_shared.so`, `libarkweb_engine.so` | C++标准库和ArkWeb引擎归系统。 |
| 2 | app | `lib_contains`: `/system/app/`, `/sys_prod/app/`, `/data/storage/el1/bundle` | 应用安装路径下的库归应用。 |
| 3 | app | `lib_ends_with`: `.hap`, `.hsp`, `.har`; `require_no_vaddr: true` | HAP/HSP/HAR包（无虚拟地址）归应用。 |
| 4 | app | `lib_ts_pattern`: `.ts`, `.js`, `.ets`; `require_no_vaddr: true` | TS/JS/ETS源码符号（无虚拟地址）归应用。 |

**符号过滤规则**

`symbol_filter_rules`为数组，可配置多条过滤规则，将噪声符号从分析结果中移除。被过滤的符号不参与Top N排行。典型用途：过滤`operator new`、`alloc size(`这类分配器桩符号，避免它们占据排行。

符号过滤规则默认配置如下：

```json
{
  "symbol_filter_rules": [
    {
      "scope": "global",
      "lib": ["unknown", ""],
      "symbol_contains": ["alloc size("]
    },
    {
      "scope": "global",
      "lib": ["libc++.so", "libc++_shared.so"],
      "symbol_contains": ["operator new"]
    },
    {
      "scope": "global",
      "lib": ["stub.an", "libuv.so", "libipc_single.z.so", "ld-musl-aarch64.so.1", "stateMgmt.js"],
      "orphan_recoverable": true
    }
  ]
}
```

符号过滤规则字段说明：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `scope` | string | 是 | 规则生效的分析范围：`"global"`（所有scope生效）、`"app"`（app-only/app-and-system/mixed）、`"system"`（system-only/app-and-system/mixed）。 |
| `lib` | string[] | 否 | 库**文件名**（非完整路径）必须完全等于其中一项（精确匹配）。 |
| `symbol_contains` | string[] | 否 | 符号名包含任一子串即命中（子串匹配，多值间为OR）。 |
| `symbol_equals` | string[] | 否 | 符号名完全等于其中一项即命中（精确匹配，多值间为OR）。 |
| `orphan_recoverable` | bool | 否 | 默认`false`。`true`时，此规则命中的噪声符号在孤儿栈兜底中可被恢复。 |

多条符号过滤规则匹配方式：
- 每条规则独立检查，**任一条命中即过滤**该符号。
- `scope`不匹配当前分析范围时，跳过该规则。
- `lib`非空时，库文件名必须精确匹配其中一项；`symbol_contains`和`symbol_equals`都为空时，仅凭`lib`匹配即过滤整库所有符号。

> **说明：**
>
> 过滤规则的`lib`匹配的是库的**文件名**（如`libc++.so`），使用精确匹配；分类规则的`lib_contains`匹配的是库的**完整路径**（如`/data/storage/el1/bundle/libentry.so`），使用子串匹配。两者匹配对象和方式不同，不可混用。

孤儿栈兜底（orphan_recoverable）：

当一条调用链中**所有符号都被过滤为噪声**时，这条链的泄漏量会从排行中丢失，称为“孤儿栈”。兜底机制会尝试恢复可回收的噪声符号：

- 符号命中的**所有**过滤规则都标记为`orphan_recoverable: true`时，该符号可被恢复。
- 只要命中任意一条`orphan_recoverable: false`（默认值）的规则，该符号不可恢复。
- 恢复的符号需达到显著度门槛（聚合泄漏量占一定比例）才会重新加入排行。

符号过滤规则默认配置实际效果说明如下：

| scope | lib | symbol匹配 | orphan_recoverable | 效果 |
|---|---|---|---|---|
| global | `unknown`, `` | contains `alloc size(` | false（默认） | 过滤未知库的分配器桩符号，不可回收。 |
| global | `libc++.so`, `libc++_shared.so` | contains `operator new` | false（默认） | 过滤C++ `operator new`，不可回收。 |
| global | `stub.an`, `libuv.so`, `libipc_single.z.so`, `ld-musl-aarch64.so.1`, `stateMgmt.js` | 无符号条件 | **true** | 过滤整库，但孤儿栈中可回收。 |

> **说明：**
>
> 第三条规则没有`symbol_contains`/`symbol_equals`，意味着这些库的所有符号都被过滤，但在孤儿栈场景下可以恢复。因为`libuv.so`、`libipc_single.z.so`等系统库虽然单独看是噪声，但它们承接的泄漏如果没被其他符号覆盖，不应凭空消失。

## 输出说明

### 分析模式HTML格式

trace生成的HTML报告为自包含的交互式报告，标题为“资源泄漏日志分析报告”，示例如下：

![mem_analyzer_htrace_analysis.png](figures/mem_analyzer_htrace_analysis.png)

**页面信息栏**：日志名、类型、时间、总内存/总个数、Trace时长、进程。

> **说明：**
>
> 进程名可能获取不到，某些htrace文件中没有进程名信息。

**标签页**（按scope显示）：

- **TOP应用函数分析报告**（scope含app时显示）
- **TOP系统函数分析报告**（scope含system时显示）
- **TOP应用与系统函数分析报告**（scope为mixed时显示）

**每个标签页包含**：

1. **Top符号表格**：列包括详情、大小、次数、占比、TOP函数、完整路径（fd/thread类别无“大小”列）。每行可点击展开详情。

2. **符号详情**（可折叠）：
   - **调用链**：展示最多3条调用链，每条以`→`连接栈帧名，附带大小（fd/thread类别为次数）与占比，支持复制。
   - **上游调用栈**：展示目标符号的上游调用者。
   - **下游调用栈**：展示目标符号的下游被调用者。

3. **图表操作**：
   - `w/s`：放大/缩小。
   - `a/d`：左/右移动。
   - 重置视图：恢复图表初始缩放状态。
   - 点击节点：下钻。
   - 右键菜单：可以拷贝函数信息、函数名和最大调用链。
   - 搜索框：按函数名搜索。
   - 颜色说明：当调用栈包含ArkTS函数时以绿色标识。
   - 宽度说明：宽度代表调用栈的内存总大小，内存越大的宽度越宽。

> **说明：**
>
> mmap类别的特殊处理：mmap类别显示两个子标签页——`mmap-anon（匿名映射）`（按符号分析）和 `mmap-filepage（文件映射）`（按文件聚合，展示Top文件及其调用栈冰柱图）。
>
> fd/thread类别：以个数而非字节大小显示。

**定位可疑泄漏问题建议**：

- 优先从“TOP应用函数分析报告”标签页（或使用`-s app-only`）入手，关注排行靠前、占比高的应用层函数。
- 展开对应行查看调用链与上游调用栈，沿调用者方向找到最贴近业务代码的栈帧（应用`.so`中的函数或绿色标识的ArkTS函数），通常即为泄漏分配点的调用方。
- 若排行靠前的是系统层函数，展开其上游调用栈向上查找应用层帧，定位业务侧的调用来源。
- 修复后在相同场景下重新采集分析，对比大小与占比变化，验证泄漏是否消除。

### 分析模式JSON格式

分析模式JSON输出Top符号、统计摘要、上游调用者和下游被调用者数据，适用于流水线自动分析处理，结构如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "name": "<文件路径>",
      "fileType": "htrace"
    }
  },
  "content": {
    "summary": {
      "htrace": {
        "isStatistics": "0 | 1（详情模式 | 统计模式）",
        "duration": "<时长>",
        "timestampFrom": "<开始时间>",
        "timestampTo": "<结束时间>",
        "processName": "<进程名>",
        "<对应类别的汇总字段>": "<汇总值>"
      }
    },
    "topSymbols": {
      "mode": "app-only | system-only | app-and-system | mixed",
      "app": {
        "<traceKey>": [
          {
            "rank": "<排名>",
            "existingSize": "<大小>",
            "existingCount": "<数量>",
            "percentage": "<占比>",
            "type": "<事件类型>",
            "name": "<符号名>",
            "lib": "<库路径>",
            "libOffset": "<库内偏移>",
            "buildId": "<build ID>",
            "flamegraph": [
              {
                "depth": "<调用栈深度>",
                "size": "<大小>",
                "count": "<数量>",
                "name": "<符号名>",
                "lib": "<库路径>",
                "libOffset": "<库内偏移>",
                "buildId": "<build ID>",
                "callers": [
                  {
                    "depth": "<调用栈深度>",
                    "size": "<大小>",
                    "count": "<数量>",
                    "name": "<符号名>",
                    "lib": "<库路径>",
                    "libOffset": "<库内偏移>",
                    "buildId": "<build ID>",
                    "callers": []
                  }
                ]
              }
            ],
            "icicle": [
              {
                "depth": "<调用栈深度>",
                "size": "<大小>",
                "count": "<数量>",
                "name": "<符号名>",
                "lib": "<库路径>",
                "libOffset": "<库内偏移>",
                "buildId": "<build ID>",
                "callees": [
                  {
                    "depth": "<调用栈深度>",
                    "size": "<大小>",
                    "count": "<数量>",
                    "name": "<符号名>",
                    "lib": "<库路径>",
                    "libOffset": "<库内偏移>",
                    "buildId": "<build ID>",
                    "callees": []
                  }
                ]
              }
            ]
          }
        ]
      },
      "system": {
        "<traceKey>": []
      }
    }
  }
}
```

每种资源类别对应的traceKey不同，对应关系如下：

| 资源类别 | traceKey说明 |
|---|---|
| `nativeheap` | `nativeHeaps`。 |
| `mmap` | 包含两种：匿名映射对应的traceKey为`mmapAnons`，文件映射对应的traceKey为`mmapFilepages`。 |
| `dma` | `dmas`。 |
| `ashmem` | `ashmems`。 |
| `fd` | `fds`。 |
| `thread` | `threads`。 |

> **说明：**
>
> - `isStatistics`标识htrace文件的采集模式：`0`为详情模式，`1`为统计模式，详细说明见[hiprofiler的native hook插件](hiprofiler.md#native-hook插件)的参数介绍。
> - `mode`为`mixed`时，Top符号数据位于`mixed`节点；未参与分析的scope节点整体缺失（如`app-only`时无`system`节点）；节点内每个traceKey恒出现，无数据时为空数组。

### 解析模式JSON格式

解析模式输出所有资源类型的调用栈，`-c` 参数不影响输出，结构如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "name": "<文件路径>",
      "fileType": "htrace"
    }
  },
  "content": {
    "summary": {
      "htrace": {
        "isStatistics": "0 | 1（详情模式 | 统计模式）",
        "duration": "<时长（秒）>",
        "timestampFrom": "<开始时间>",
        "timestampTo": "<结束时间>",
        "processName": "<进程名>",
        "existingNativeHeapSize": "<nativeheap大小>",
        "existingMmapAnonSize": "<mmap匿名映射大小>",
        "existingMmapFilepageSize": "<mmap文件映射大小>",
        "existingMmapTotalSize": "<mmap映射总大小>",
        "existingAshmemSize": "<ashmem大小>",
        "existingDMASize": "<DMA大小>",
        "existingFdCount": "<fd数量>",
        "existingThreadCount": "<线程数量>"
      }
    },
    "callStacks": [
      {
        "id": "<调用链ID>",
        "type": "<事件类型>",
        "existingSize": "<大小>",
        "existingCount": "<数量>",
        "frames": [
          {
            "depth": "<深度>",
            "symbol": "<符号名>",
            "lib": "<库名>",
            "libOffset": "<库内偏移>",
            "buildId": "<build ID>"
          }
        ]
      }
    ]
  }
}
```

> **说明：**
>
> type为`mmap-filepage`的调用链额外包含`fileName`字段，表示映射的文件名。

## 报错说明

| 错误信息 | 原因 | 解决方法 |
|---|---|---|
| `Error: trace requires a htrace file.` | 命令行未提供htrace文件。 | 在命令行参数中补充待分析的htrace文件路径。 |
| `Error: invalid type '<category>'. Valid values: nativeheap, mmap, dma, ashmem, fd, thread` | `-c` 指定了不支持的类别。 | 使用有效类别值。 |
| `Error: Format '<fmt>' is not supported in <mode> mode. Skipping.` | 分析模式或解析模式下`-f`指定了不支持的格式。 | 分析模式支持`html`和`json`格式，解析模式仅支持`json`格式。 |
| `Error: Cannot open leak file: <path>` | `-l` 指定的泄漏文件不存在或无法打开。 | 确认文件路径正确且有读取权限。 |
| `Error: Invalid leak file magic (expected NSNAP1.0): <path>`<br>`Error: Leak file too short for magic: <path>`<br>`Error: Leak file too short for count: <path>` | 泄漏文件不是通过hiprofiler开启NativeLeaks特性生成的快照文件（文件头格式不符或文件过短）。 | 重新通过开启NativeLeaks特性抓取快照文件。 |
| `Error: Leak file truncated: declared count <N> exceeds file capacity (<M> bytes): <path>`<br>`Error: Leak file truncated at entry <N> (expected <M>)`<br>`Error: Leak file too large (<N> bytes): <path>` | 泄漏文件内容不完整、损坏或超过4GiB大小上限。 | 重新抓取快照文件。 |
| `Error: Unable to launch the default browser to open <path>` | 使用`-o`打开结果文件失败。 | 手动打开输出文件。 |
| `Error: Output file path exceeds <platform> limit (<N> chars).\n  Output file: <path>\n  Please move the input file or output directory to a shorter path.` | 输出文件路径超出平台长度限制：Windows为260字符，macOS为1024字符，Linux为4096字符。 | 请缩短输入文件名或输出目录路径。 |
| `Error: Input path exceeds <platform> limit (<N> chars).\n  Input file: <path>\n  Please move the input file to a shorter path.` | 输入htrace的路径超出平台长度限制。 | 请缩短输入文件路径。 |
| `Error: invalid htrace file: signature incorrect` | htrace文件格式不正确或文件损坏。 | 确认文件为有效的htrace格式。 |
| `Error: tool broken: trace_streamer not found.` | 工具文件缺失或损坏。 | 重新下载解压工具包。 |
| `Error: trace file parse fail: trace_streamer conversion failed with code: <N>` | trace_streamer转换失败。 | 查看完整错误信息，确认htrace文件有效。 |
| `Statistic mode has no records, Generating empty report.` | 统计模式没有分配未释放的记录。 | 正常场景，生成空的分析报告。 |
| `Detail mode has no outstanding allocations, Generating empty report.` | 详情模式没有分配未释放记录。 | 正常场景，生成空的分析报告。 |
| `No valid call stack data found, Generating empty report.` | 没有申请未释放的记录。 | 正常场景，生成空的分析报告。 |
| `Error: Failed to load trace_analyzer_config.json: cannot open file: <path>` | 配置文件存在但无法打开。 | 检查文件权限。 |
| `Error: Failed to load trace_analyzer_config.json: JSON parse htrace config error: <errMsg>` | 配置文件不是合法JSON。 | 修正JSON语法，或使用对应版本的原始配置文件。 |
| `Error: Cannot write to <path>` | 输出文件写入失败。 | 检查输出目录的写入权限。 |
| `Error: cannot create output directory: <outDir>` | 输出目录创建失败。 | 检查输出目录路径是否合法，并确认具备写入权限。 |
