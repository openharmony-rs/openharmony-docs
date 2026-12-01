# 使用tshandle分析跨语言内存日志

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Lutao98-->
<!--Designer: @martin_duan-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

`tshandle`是mem-analyzer工具的子命令（别名`th`），用于分析OpenHarmony设备侧采集的跨语言内存日志文件（即三合一维测日志，ZIP格式），帮助开发者分析定位ArkTS句柄内存泄漏问题。跨语言内存日志同时记录native侧调用栈与ArkTS堆对象信息，其中ArkTS句柄指native侧通过NAPI机制持有ArkTS对象的引用，分为两类：

- **GlobalHandle**：全局引用，对应通过NAPI接口（如`napi_create_reference`）创建的[napi_ref](../napi/use-napi-life-cycle.md#napi_ref)，需手动释放。
- **LocalHandle**：局部引用，对应通过NAPI接口（如`napi_create_object`）创建的[napi_value](../napi/napi-data-types-interfaces.md#napi_value)。

`tshandle`子命令的主要功能是解析跨语言内存日志文件，提取ArkTS句柄（GlobalHandle与LocalHandle）的分配调用栈信息，并将句柄地址关联至ArkTS堆快照中的对象，得到每个ArkTS对象占用的内存大小，然后按对象进行聚合，识别出被句柄引用的热点对象，生成下游调用链等可视化分析报告。

`tshandle`子命令支持以下两种工作模式：

- **分析模式**（默认）：解析跨语言内存日志并按ArkTS对象聚合分析，识别热点对象，生成[HTML格式](#分析模式html格式)或[JSON格式](#分析模式json格式)的分析报告。
- **解析模式**（通过`-p`参数开启）：仅解析跨语言内存日志，不做聚合排行，输出ArkTS类关联数据和全部调用栈数据，只支持[JSON格式](#解析模式json格式)。

> **说明：**
>
> 此功能仅识别出被句柄引用的热点对象和调用链信息。使用者需根据实际情况判断是否发生内存泄漏，以及具体泄漏点。

## 环境要求

- 根据hdc命令行工具指导，完成[环境准备](hdc.md#环境准备)，并正常连接设备（仅采集跨语言内存日志时需要，tshandle分析本身无需连接设备）。
- 从mem-analyzer[发布件](https://gitcode.com/openharmony/developtools_profiler/releases)获取工具。
- 跨语言内存日志需在API 26.0.0及以上版本的设备上通过hiprofiler采集，低版本设备不支持，采集方法见[抓取指定进程三合一维测日志](hiprofiler.md#抓取指定进程三合一维测日志)。

## 参数列表

`tshandle`子命令的使用方式如下：

```bash
mem-analyzer tshandle [参数] <文件路径>
```

`<文件路径>`指定待分析的跨语言内存日志文件，即[hiprofiler](hiprofiler.md#抓取指定进程三合一维测日志)采集的跨语言内存日志压缩包（ZIP格式）。tshandle子命令忽略文件扩展名，默认将输入内容按ZIP格式处理，且一次仅分析一个文件。若文件不是有效的ZIP格式或缺少必需的`.htrace`文件，分析流程将异常终止，错误信息和解决方案见[报错说明](#报错说明)。

ZIP包内文件说明如下：

| 文件 | 是否必需 | 说明 |
|---|---|---|
| `*.htrace` | 必需 | ArkTS句柄分配调用栈数据，缺失时分析终止。 |
| `*.rawheap` | 可选 | ArkTS堆快照数据，用于关联ArkTS对象；缺失时跳过ArkTS对象关联分析。 |
| `*.binpb` | 可选 | protobuf格式的地址映射文件，包含句柄地址到堆快照节点ID的映射关系；缺失时跳过ArkTS对象关联分析。 |

tshandle子命令支持的参数及其功能如下：

| 参数名 | 功能描述 |
|---|---|
| `-n, --top-n <N>` | 分析报告中显示Top N ArkTS对象，默认**50**。<br>**说明：**<br>`-n`参数仅在分析模式下生效，解析模式下被忽略。 |
| `-S, --so-dir <DIR>` | native `.so` 符号表目录，离线符号化，缺省不做符号化解析。`.so`文件需与设备侧实际运行版本一致，否则符号化结果可能不正确。 |
| `--sourcemap <PATH>` | sourceMap文件或目录路径，用于还原混淆的编译产物路径。传入文件时支持`sourceMaps.map`或任意`*.map`文件，传入目录时递归查找其中的`sourceMaps.map`及`*.map`文件。|
| `--namecache <PATH>` | nameCache文件或目录路径，用于还原混淆的函数、属性名。传入文件时为`nameCache.json`，传入目录时递归查找其中文件名包含nameCache的`.json`文件。|
| `-p, --parse-only` | 设置为解析模式，只支持[JSON格式](#解析模式json格式)。 |
| `-f, --format <FORMAT>` | 输出格式：`html`或`json`；分析模式默认输出[HTML格式](#分析模式html格式)，适用于人工分析；流水线自动化分析可使用[JSON格式](#分析模式json格式)。 |
| `-o, --auto-open` | 处理完成后自动打开结果文件。 |
| `-d, --out-dir <DIR>` | 输出目录，默认当前目录下的out目录。指定后产物输出到`<DIR>/<输入文件名>/`目录下。 |
| `-h, --help` | 显示帮助信息。 |

**反混淆说明**

指定`--sourcemap`或`--namecache`时，在rawheap转换为heapsnapshot后，先对快照做反混淆处理（还原混淆的函数名、属性名与编译产物路径），再进行ArkTS类关联分析。临时产物随命令结束自动清理。反混淆仅作用于ArkTS堆快照，调用链中的栈帧符号不参与反混淆；ZIP包内缺少`.rawheap`时不执行反混淆，反混淆失败时使用原始快照继续分析。

## 使用示例

当应用发生ArkTS句柄内存泄漏（如GlobalHandle未释放导致对象无法回收）时，可通过[hiprofiler](hiprofiler.md#抓取指定进程三合一维测日志)抓取记录句柄分配调用栈的跨语言内存日志文件，然后使用`tshandle`子命令分析，得到包含Top对象的HTML分析报告来分析定位可疑泄漏点。

### 分析句柄内存

当应用发生ArkTS句柄内存泄漏时，可使用默认参数分析跨语言内存日志文件。示例命令如下：

```bash
mem-analyzer tshandle handle_data.zip
```

分析完成后在当前目录的`out/handle_data/`目录下生成[HTML报告](#分析模式html格式)，展示Top ArkTS对象及其调用链。

> **说明：**
>
> GlobalHandle按整条调用链的符号归属拆分：调用链中任一栈帧为应用层符号即计入应用栈，全部为系统层符号的计入系统栈，同一条调用链不会同时出现在两个标签页；LocalHandle不拆分，统一排行。
>
> ZIP包内缺少`.rawheap`或地址映射文件时，将跳过ArkTS对象关联分析，报告中相关标签页无数据。

### 指定报告中显示Top N对象

通过`-n`参数指定Top对象数量，分析生成的[HTML报告](#分析模式html格式)中的Top对象表格最多可显示指定数量个按内存大小倒序排列的ArkTS对象。示例命令如下：

```bash
mem-analyzer tshandle -n 20 handle_data.zip
```

### 仅解析调用栈

当需要得到全部调用栈与ArkTS类关联数据时，可使用解析模式。示例命令如下：

```bash
mem-analyzer tshandle -p handle_data.zip
```

解析完成后在当前目录的`out/handle_data/`目录下生成[JSON报告](#解析模式json格式)，包含全部调用栈与ArkTS类关联数据。

### 还原混淆的堆快照

应用开启代码混淆后，ArkTS堆快照中记录的路径与名称为混淆后的结果，可通过`--sourcemap`与`--namecache`参数指定对应文件还原。示例命令如下：

```bash
mem-analyzer tshandle --sourcemap ./sourceMaps.map --namecache ./nameCache.json handle_data.zip
```

> **说明：**
>
> 两个参数均支持传入单个文件或目录：传入目录时，`--sourcemap`递归查找其中的`sourceMaps.map`及`*.map`文件，`--namecache`递归查找其中文件名包含nameCache的`.json`文件。
>
> `sourceMaps.map`与`nameCache.json`为应用开启混淆构建时生成的映射文件，可从应用混淆构建产物（如DevEco Studio混淆构建输出）中获取。

### 离线符号化分析

通过`-S`参数指定`.so`符号表目录，分析生成的[HTML报告](#分析模式html格式)中，来自该目录下`.so`文件的调用栈帧会被解析为正确的函数名。示例命令如下：

```bash
mem-analyzer tshandle -S ./so_symbols handle_data.zip
```

> **说明：**
>
> 符号化要求`.so`与设备上实际运行的版本一致，且必须是**unstripped**（保留符号表）的版本，否则无法解析出函数名。可从应用构建产物（如DevEco Studio构建输出）中获取unstripped的`.so`。

### 自动打开报告

使用`-o`参数能在命令执行完成后自动使用操作系统关联的默认程序打开生成的结果文件（如默认浏览器打开HTML报告）：默认打开[HTML报告](#分析模式html格式)，使用`-p`或`-f json`时打开JSON文件。示例命令如下：

```bash
mem-analyzer tshandle -o handle_data.zip
```

## 输出说明

输出产物统一生成在`out/<输入文件名>/`目录下（指定`-d <DIR>`时为`<DIR>/<输入文件名>/`）：分析模式生成`<输入文件名>.html`（`-f json`时为`<输入文件名>.json`），解析模式生成`<输入文件名>.json`。若句柄地址存在异常（如地址无法映射、重复归属），另生成`addr_anomaly.txt`地址异常报告。

### 分析模式HTML格式

tshandle生成的HTML报告为自包含的交互式报告，标题为“资源泄漏日志分析报告”（沿用工具通用报告模板标题），示例如下：

![tshandle分析报告示例](figures/mem_analyzer_tshandle.png)

**页面信息栏**：日志名、类型、时间、总内存、时长、进程。总内存为GlobalHandle（应用栈与系统栈）与LocalHandle全部对象大小之和，不随标签页切换变化；表格中的占比为对象大小除以同句柄类型的对象总大小（GlobalHandle两个标签页共用GlobalHandle合计，LocalHandle标签页使用LocalHandle合计）。

> **说明：**
>
> 进程名可能获取不到，某些日志文件中没有进程名信息。

**标签页**：

- **TOP GlobalHandle（应用栈）引用ArkTS对象分析报告**：GlobalHandle调用栈中包含应用层符号的对象聚合排行。
- **TOP GlobalHandle（系统栈）引用ArkTS对象分析报告**：GlobalHandle调用栈全部为系统层符号的对象聚合排行。
- **TOP LocalHandle引用ArkTS对象分析报告**：LocalHandle调用栈的对象聚合排行。

> **说明：**
>
> GlobalHandle应用栈与系统栈的拆分依据符号分类规则（工具同级目录下`config/htrace/trace_analyzer_config.json`的`symbol_classification_rules`），与trace子命令共用，详见[自定义符号分类与过滤规则](mem-analyzer-trace.md#自定义符号分类与过滤规则)。

**每个标签页包含**：

1. **Top对象表格**：列包括详情、大小、数量、占比、TOP对象名。每行可点击展开详情。

2. **对象详情**（可折叠）：
   - **调用链**：展示最多3条调用链，每条以`→`连接栈帧名，附带大小与占比，支持复制。
   - **下游调用链**：展示目标对象的下游调用链冰柱图。

3. **图表操作**：
   - `w/s`：放大/缩小。
   - `a/d`：左/右移动。
   - 重置视图：恢复图表初始缩放状态。
   - 点击节点：下钻。
   - 右键菜单：可以拷贝节点信息、节点名称和完整调用链。
   - 搜索框：按对象名搜索。
   - 颜色说明：当调用栈包含ArkTS函数时以绿色标识。
   - 宽度说明：宽度代表调用栈的内存总大小，内存越大的宽度越宽。

> **说明：**
>
> 无数据的标签页显示“无分析数据”。
>
> 浅层大小（shallowSize）：对象自身大小，即只算对象本身，不含它引用的其它对象。
>
> 保留大小（retainedSize）：对象被删除后能释放的内存，等于对象自身的浅层大小（shallowSize）与对象独占引用的其他所有对象的保留大小（retainedSize）之和。
>
> 表格中的“大小”为对象在各引用调用链上分摊到的保留大小（retainedSize）之和（即[分析模式JSON格式](#分析模式json格式)中`topArkTsObjects`的`existingSize`字段），数量为对象实例数。
>
> 对象实例的保留大小（retainedSize）按被各条调用链持有的句柄地址数量占比分摊至各调用链。例如某对象被10个句柄引用，其中6个来自调用链A，则调用链A分摊该对象保留大小的60%。

**定位可疑泄漏问题建议**：

- 优先从“TOP GlobalHandle（应用栈）引用ArkTS对象分析报告”标签页入手，关注排行靠前、占比高的对象。
- 展开对应行查看调用链，沿调用者方向找到最贴近业务代码的栈帧（应用`.so`中的函数或绿色标识的ArkTS函数），该调用链通常即为创建句柄并持有对象的业务侧来源。
- 同一对象可能同时出现在应用栈与系统栈标签页（两部分大小之和为该对象在GlobalHandle调用链上分摊到的保留大小之和，其LocalHandle引用部分另计入LocalHandle标签页）；若排行靠前的对象集中在系统栈标签页，可结合对象名与业务场景判断是否为框架内部持有，再检查业务侧是否存在未释放的引用。
- 排查LocalHandle相关泄漏时，查看“TOP LocalHandle引用ArkTS对象分析报告”标签页并展开调用链定位来源。
- 修复后在相同场景下重新采集分析，对比对象的大小与占比变化，验证泄漏是否消除。

### 分析模式JSON格式

分析模式JSON输出Top对象、统计摘要和下游调用链数据，适用于流水线自动分析处理，结构如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "name": "<文件路径>",
      "fileType": "<文件扩展名>"
    }
  },
  "content": {
    "summary": {
      "tshandle": {
        "isStatistics": "0 | 1（详情模式 | 统计模式）",
        "duration": "<时长>",
        "timestampFrom": "<开始时间>",
        "timestampTo": "<结束时间>",
        "processName": "<进程名>",
        "global": {
          "totalCount": "<数量>",
          "totalMemory": "<总内存>",
          "totalShallowSize": "<浅层总大小>",
          "totalRetainedSize": "<保留总大小>"
        },
        "local": {
          "totalCount": "<数量>",
          "totalMemory": "<总内存>",
          "totalShallowSize": "<浅层总大小>",
          "totalRetainedSize": "<保留总大小>"
        }
      }
    },
    "global": {
      "app": {
        "totalObjects": "<对象总数>",
        "totalSize": "<总大小>",
        "totalCount": "<实例总数>",
        "totalCallStackExistingSize": "<调用链总大小>",
        "topArkTsObjects": [
          {
            "rank": "<排名>",
            "existingSize": "<大小>",
            "existingCount": "<实例数量>",
            "percentage": "<占比>",
            "name": "<对象名>",
            "icicle": [
              {
                "depth": "<调用栈深度>",
                "shallowSize": "<浅层大小>",
                "retainedSize": "<保留大小>",
                "count": "<数量>",
                "name": "<符号名>",
                "lib": "<库路径>",
                "libOffset": "<库内偏移>",
                "buildId": "<build ID>",
                "callees": [
                  {
                    "depth": "<调用栈深度>",
                    "shallowSize": "<浅层大小>",
                    "retainedSize": "<保留大小>",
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
        "totalObjects": "<对象总数>",
        "totalSize": "<总大小>",
        "totalCount": "<实例总数>",
        "totalCallStackExistingSize": "<调用链总大小>",
        "topArkTsObjects": []
      }
    },
    "local": {
      "totalObjects": "<对象总数>",
      "totalSize": "<总大小>",
      "totalCount": "<实例总数>",
      "totalCallStackExistingSize": "<调用链总大小>",
      "topArkTsObjects": []
    }
  }
}
```

> **说明：**
>
> - `isStatistics`标识htrace文件的采集模式：`0`为详情模式，`1`为统计模式，详细说明见[hiprofiler的native hook插件](hiprofiler.md#native-hook插件)的参数介绍。
>
> - `global.app`、`global.system`、`local`三个节点的结构相同。
>
> - 字段释义：`summary`中`totalCount`为该句柄类型的调用链数量，`totalMemory`为各调用链上句柄事件记录的内存大小合计，`totalShallowSize`与`totalRetainedSize`为被该类型句柄引用对象的浅层/保留大小合计（同一对象同时被GlobalHandle与LocalHandle引用时，两处均计入）；`content`中`totalObjects`为对象数量，`totalSize`为全部对象分摊保留大小之和（TopN截断前），`totalCount`为对象实例总数，`totalCallStackExistingSize`为各调用链（句柄记录大小与分摊保留大小之和）的合计；`topArkTsObjects`中`existingSize`对应HTML报告表格的“大小”，`existingCount`为实例数量，`percentage`为对象相对同句柄类型全部对象总大小的占比。

### 解析模式JSON格式

解析模式输出ArkTS类关联与全部调用栈数据，`-n`参数不影响输出，结构如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "name": "<文件路径>",
      "fileType": "<文件扩展名>"
    }
  },
  "content": {
    "summary": {
      "arkTsHandle": [
        {
          "handleType": "ark_global_handle | ark_local_handle",
          "totalCount": "<数量>",
          "totalMemory": "<总内存>",
          "totalShallowSize": "<浅层总大小>",
          "totalRetainedSize": "<保留总大小>"
        }
      ]
    },
    "arkTsClasses": [
      {
        "name": "<类名>",
        "shallowSize": "<浅层大小>",
        "retainedSize": "<保留大小>",
        "instances": [
          {
            "id": "<堆快照节点ID>",
            "shallowSize": "<浅层大小>",
            "retainedSize": "<保留大小>",
            "nativeRef": [
              {
                "handleType": "ark_global_handle | ark_local_handle",
                "callStackId": "<调用链ID>",
                "addrs": [
                  "<句柄地址>"
                ]
              }
            ]
          }
        ]
      }
    ],
    "memoryTraceInfo": {
      "callStacks": [
        {
          "id": "<调用链ID>",
          "type": "ark_global_handle | ark_local_handle",
          "existingSize": "<大小>",
          "nativeRefObjSize": "<对象关联大小>",
          "existingAddrs": [
            "<句柄地址>"
          ],
          "frames": [
            {
              "depth": "<深度>",
              "symbol": "<符号名>",
              "buildId": "<build ID>",
              "lib": "<库名>",
              "libOffset": "<库内偏移>"
            }
          ]
        }
      ]
    }
  }
}
```

> **说明：**
>
> ArkTS类关联（`arkTsClasses`）在解析阶段完成，解析模式产物中保留，`-p`仅跳过聚合排行。
>
> 字段关联：`arkTsClasses`中`instances`的`nativeRef`，其`callStackId`为`memoryTraceInfo.callStacks`中`id`的外键，标识该句柄的来源调用链；`nativeRef`的`addrs`为该调用链地址中映射到此对象的部分，`callStacks`的`existingAddrs`为调用链现存的全部句柄地址（含未能映射到对象的部分，同一地址出现在多条调用链时仅归属首条）；`callStacks`的`existingSize`为该调用链的`nativeRefObjSize`（句柄事件记录大小合计）与分摊到该链的ArkTS对象保留大小之和。

## 报错说明

| 错误信息 | 原因 | 解决方法 |
|---|---|---|
| `Error: tshandle requires a zip file.` | 命令行未提供跨语言内存日志文件。 | 在命令行参数中补充待分析的跨语言内存日志文件路径。 |
| `Error: Failed to open ZIP file: <path>` | 输入文件不存在，或不是有效的ZIP文件。 | 确认文件路径正确，且文件为有效ZIP格式。 |
| `Error: Unsafe entry path in ZIP: <entry>` | ZIP包内存在不安全的条目路径，如绝对路径或包含`..`的路径。 | 确认ZIP包来源可信且内容完整。 |
| `Error: No .htrace file found in extracted ZIP` | ZIP包内缺少必需的`.htrace`文件。 | 通过hiprofiler重新抓取跨语言内存日志文件。 |
| `Warning: No .rawheap file found in ZIP` | ZIP包内缺少`.rawheap`文件。 | 缺失时将跳过ArkTS对象关联分析；如需完整分析，请重新抓取。 |
| `Warning: No addr file found in ZIP` | ZIP包内缺少地址映射文件（即`.binpb`文件）。 | 缺失时将跳过ArkTS对象关联分析；如需完整分析，请重新抓取。 |
| `Warning: No ARK handle call stacks found (returning empty call stacks)` | htrace文件中没有ArkTS句柄事件数据。 | 确认采集时已开启ArkTS句柄采集；该警告发生时分析流程不会中断，仍会生成报告，报告中显示“无分析数据”。 |
| `Error: Format '<fmt>' is not supported in analysis mode. Skipping.` | `-f`在分析模式下指定了不支持的格式。 | 分析模式仅支持`html`和`json`格式。 |
| `Error: Format '<fmt>' is not supported in parse-only mode. Skipping.` | `-f`在解析模式下指定了不支持的格式。 | 解析模式仅支持`json`格式。 |
| `Invalid integer value: <s>` | `-n`指定了非整数值。 | `-n`指定有效的整数值。 |
| `Unknown option: <opt>` | 指定了不支持的参数。 | 使用`-h, --help`查看支持的参数。 |
| `Error: tool broken: trace_streamer not found.` | 工具文件缺失或损坏。 | 重新下载并解压工具包。 |
| `Error: trace file parse fail: trace_streamer conversion failed with code: <N>` | trace_streamer转换失败。 | 查看完整错误信息，确认ZIP包内htrace文件有效。 |
| `Error: Source map file or directory does not exist: <path>` | `--sourcemap`指定的路径不存在。 | 确认路径正确；路径错误时将跳过反混淆，并使用原始快照继续分析。 |
| `Error: nameCache file or directory does not exist: <path>` | `--namecache`指定的路径不存在。 | 确认路径正确；路径错误时将跳过反混淆，并使用原始快照继续分析。 |
| `Error: Unable to launch the default browser to open <path>` | 使用`-o`打开结果文件失败。 | 手动打开输出文件。 |
| `Error: Output file path exceeds <platform> limit (<N> chars).\n  Output file: <path>\n  Please move the input file or output directory to a shorter path.` | 输出文件路径超出平台长度限制：Windows为260字符，macOS为1024字符，Linux为4096字符。 | 请缩短输入文件名或输出目录路径。 |
| `Error: Input path exceeds <platform> limit (<N> chars).\n  Input file: <path>\n  Please move the input file to a shorter path.` | 输入路径超出平台长度限制。 | 请缩短输入文件路径。 |
| `Error: Cannot write to <path>` | 输出文件写入失败。 | 检查输出目录的写入权限。 |
| `Error: cannot create output directory: <outDir>` | 输出目录创建失败。 | 检查输出目录路径是否合法，并确认具备写入权限。 |
