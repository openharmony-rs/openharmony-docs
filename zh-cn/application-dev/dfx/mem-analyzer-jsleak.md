# 使用jsleak分析ArkTS堆快照

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Lutao98-->
<!--Designer: @ancimoon-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

`jsleak`是[mem-analyzer工具](mem-analyzer-overview.md)的子命令（别名`jl`），用于分析ArkTS虚拟机堆快照（`.heapsnapshot`/`.rawheap`），帮助开发者定位ArkUI组件与ArkTS对象的内存泄漏。jsleak可独立分析任意堆快照，也可结合[jsLeakWatcher](../reference/apis-performance-analysis-kit/js-apis-jsleakwatcher.md)泄漏检测，分析用户感兴趣的自定义ArkTS对象。

jsleak完整功能如下：

- **泄漏对象识别**：针对单份堆快照，通过ArkTS对象上特定名称的属性标签识别出嫌疑ArkUI对象（属性标签方案见[单快照HTML报告](#单快照分析)）和用户通过[jsLeakWatcher](../reference/apis-performance-analysis-kit/js-apis-jsleakwatcher.md)注册监控的自定义对象；也可以结合jsLeakWatcher产生的`.jsleaklist`文件，识别出用户关注的对象。
- **最短引用链分析**：最短引用链指从GC根到目标对象经过中间对象最少的引用路径。对GC根可达的对象计算最短引用链，按引用链累计内存从大到小输出Top N引用链；开发者可根据引用链的大小和内容信息分析是否存在泄漏。
- **快照对比**：对两份快照做差分，输出增长/缩减对象与引用链差异。以代码修复前的快照为基线、修复后的快照为目标，可验证修复效果。
- **反混淆**：结合sourceMap（源码映射索引，含`sourceMaps.map`）与nameCache（名称还原缓存，含`nameCache.json`）文件，将混淆的函数名、属性名与编译产物路径还原为原始名称与源码路径。文件在工程开启代码混淆后由编译过程生成，获取方式参见[ArkGuard混淆开启指南](../arkts-utils/source-obfuscation-guide.md)。

> **说明：**
>
> 泄漏列表需与待分析的堆快照来自同一应用进程（建议使用同一次导出的配对文件），否则登记的对象hash无法命中。sourceMap与nameCache需与被分析应用同一次构建的产物对应，版本不匹配时会将混淆名还原为错误的原始名称与源码路径。

## 参数列表

jsleak子命令的调用格式如下：

```bash
mem-analyzer jsleak [参数] <输入文件>
```

命令中的`<输入文件>`为待分析的堆快照文件，支持`.heapsnapshot`（V8 JSON格式）与`.rawheap`（原始格式，分析前自动转换）两种类型。堆快照可通过[jsLeakWatcher](../reference/apis-performance-analysis-kit/js-apis-jsleakwatcher.md)的导出接口获取，也可通过[hidumper](hidumper.md)的`--mem-jsheap`命令导出，还可通过mem-analyzer工具的[profiler子命令](mem-analyzer-profiler.md)一键采集，或收集线上的OOM快照使用此命令行分析。

各参数及其说明如下：

| 参数 | 说明 |
| --- | --- |
| `-d, --out-dir <DIR>` | 输出结果目录，不指定时默认为`out`。|
| `-f, --format <FORMAT>` | 输出格式，可选`html`或`json`，默认`html`。日常排查推荐`html`，自动化解析或CI流水线推荐`json`。|
| `-n, --top-n <N>` | 输出引用链条数。不指定时默认为`50`。|
| `-l, --leaklist <FILE>` | 泄漏列表文件路径（`.jsleaklist`格式）。对比模式下不支持，使用会报错退出，错误信息见[报错说明](#报错说明)。|
| `-m, --mode <MODE>` | 分析模式，各模式详细说明见下方。|
| `-b, --baseline <FILE>` | 基线快照A的路径。指定后进入对比模式。|
| `--sourcemap <PATH>` | sourceMap文件或目录路径（需含`sourceMaps.map`），用于还原混淆的编译产物路径。|
| `--namecache <PATH>` | nameCache文件或目录路径（需含`nameCache.json`），用于还原混淆的函数/属性名。|
| `-o, --auto-open` | 分析完成后自动打开结果文件。不指定时不自动打开。|

通过`-m, --mode`选择分析维度：

| 模式 | 说明 |
| --- | --- |
| `all`（默认） | 全量分析：属性标签分析 + 最短引用链。|
| `property-tag`/`pt` | 仅属性标签分析（ArkUI组件/ArkTS泄漏对象维度）。|
| `top-chain`/`tc` | 仅最短引用链分析。|

**对比模式**：指定`-b, --baseline`后进入对比模式，`-b`的入参为基线快照A，命令末尾为目标快照B：

```bash
mem-analyzer jsleak -b <快照A> [参数] <快照B>
```

| 参数 | 说明 |
| --- | --- |
| `-m, --mode <MODE>` | 分析模式，可选`all`（默认，输出两类对比）、`property-tag`/`pt`（仅属性标签对比）、`top-chain`/`tc`（仅最短引用链对比）。|
| `-n, --top-n <N>` | 增长与缩减两类结果各输出的条数。不指定时默认为`50`。|
| `-f, --format <FORMAT>` | 输出格式，可选`html`或`json`，默认`html`。日常排查推荐`html`，自动化解析或CI流水线推荐`json`。|
| `-d, --out-dir <DIR>` | 输出目录，与单快照模式语义一致。不指定时默认为`out`。|
| `--sourcemap`/`--namecache`/`-o` | 与单快照模式语义一致。|

## 使用示例

### 分析堆快照

对堆快照文件执行jsleak分析，生成HTML报告：

```bash
# 分析堆快照
mem-analyzer jsleak snapshot.heapsnapshot

# 分析堆快照，完成后直接打开结果文件
mem-analyzer jsleak -o snapshot.heapsnapshot
```

堆快照的获取方式见[参数列表](#参数列表)中的输入文件说明。

### 结合泄漏列表精确定位

在业务代码中通过[jsLeakWatcher](../reference/apis-performance-analysis-kit/js-apis-jsleakwatcher.md)注册待监控对象，对象生命周期结束后导出堆快照与`.jsleaklist`泄漏列表，与堆快照配套分析：

```bash
# 指定Top N和泄漏列表文件
mem-analyzer jsleak -n 20 -l my_leaks.jsleaklist snapshot.heapsnapshot
```

### 发布态或混淆工程分析

加`--sourcemap`和`--namecache`还原混淆名与路径，报告中的对象名与源码位置才可读：

```bash
# 反混淆分析：使用sourceMap与nameCache归档目录还原混淆名称后分析
mem-analyzer jsleak --sourcemap <PATH> --namecache <PATH> snapshot.heapsnapshot
```

### 修复前后对比验证

以修复前快照为基线、修复后快照为目标，验证泄漏对象是否消失或缩减：

```bash
# 对比两份堆快照（默认生成HTML报告，含属性标签与最短引用链两类对比）
mem-analyzer jsleak -b baseline.heapsnapshot target.heapsnapshot

# 生成结构化JSON对比报告（命名同HTML：<快照A>-vs-<快照B>.json）
mem-analyzer jsleak -b baseline.heapsnapshot -f json target.heapsnapshot

# 指定增长与缩减结果各输出的Top N条数
mem-analyzer jsleak -b baseline.heapsnapshot -n 20 target.heapsnapshot
```

### 输出单一维度

通过`-m`参数控制输出维度，`-m pt`仅输出泄漏对象，`-m tc`仅输出最短引用链：

```bash
# 仅属性标签分析
mem-analyzer jsleak -m pt snapshot.heapsnapshot

# 仅最短引用链分析
mem-analyzer jsleak -m tc snapshot.heapsnapshot

# 仅输出属性标签维度的对比（ArkUI组件/ArkTS泄漏对象）
mem-analyzer jsleak -b baseline.heapsnapshot -m pt target.heapsnapshot

# 仅输出最短引用链维度的对比
mem-analyzer jsleak -b baseline.heapsnapshot -m tc target.heapsnapshot
```

## 单快照分析

单快照分析结果默认输出到`out/<输入文件名>/`目录，报告文件名与输入文件名相同。例如：输入`snapshot.heapsnapshot`，输出为`out/snapshot/snapshot.html`。

### HTML报告

在浏览器中打开的交互式报告，标题为“资源泄漏日志分析报告”，含“ArkUI组件/ArkTS对象泄漏分析报告”与“快照最短引用链分析报告”两个标签页。

**“ArkUI组件/ArkTS对象泄漏分析报告”标签页**：

明细表列出识别到的嫌疑泄漏对象，按总大小（retained，对象及其引用对象的合计内存）从大到小排序，优先排查排在前面的对象。“hash值”列展示对象命中的`.jsleaklist`对象hash（未启用或未命中时显示NA），“类型”列标识对象归属。

该标签页的整体效果如下图所示：

![jsleak单快照ArkUI组件/ArkTS对象泄漏分析报告](figures/mem_analyzer_jsleak_single_leak.png)

带有jsleaklist文件的快照整体效果如下图所示：

![jsleak单快照ArkUI组件/ArkTS对象泄漏分析报告/带leaklist](figures/mem_analyzer_jsleak_with_hash.png)

明细表每行可点击“详情”展开引用链信息（如上图详情列表下方所示）。引用链是一条从GC根出发、经由中间对象、指向目标对象的链条，其中A->B表示A引用（持有）B。沿引用链排查持有该对象的代码位置，即可定位泄漏原因。

引用链中的对象名称经过展开处理，便于关联到业务代码：

- **JSObject对象**：展示对象的属性总数和最多10个非系统的属性名。系统公共属性（如`hclass`、`__proto__`、`ArkInternalHash`、`HashField`等）会被过滤。例如，某个对象共有7个属性，用户自定义的属性名为`id`、`alive`、`instance`，则显示为`JSObject(len=7, prop=id,alive,instance)`。
- **string对象**：截取真实值的前20个字符，并显示字符串长度的区间（`<10KB`、`>=10KB且<1MB`、`>=1MB`）。例如，字符串“abc”显示为`string(size:<10KB, content=abc)`。线上快照导出时会丢弃字符内容，因此显示为`string(size:<10KB, content=)`。
- **装饰器对象**：还原被装饰器（如`@Observed`、`@State`等）处理后的真实ArkTS类名。例如，类名为`Foo`的对象被装饰器处理后，引用链中名字变为`declarative_frontend/stateMgmt.js#observedClass(line:xx)`，工具将其还原为`stateMgmt.js#observedClass(Foo)`。
- **SourceTextModule对象**：展示模块的导出信息。堆快照中此类对象仅显示为`SourceTextModule`，工具会提取其模块名和导出信息，例如`SourceTextModule(nums=1, module=xx.ts)`，其中`nums`为导出条目个数，`module`为模块名。

**泄漏对象的识别原理**：ArkUI组件生命周期结束后（如页面退出），ArkUI框架会自动在组件对象上设置特定名称的属性并置为`true`。ArkTS OOM发生时，ArkTS运行时会先执行一次GC清理可回收对象，然后导出堆快照。如果快照中组件的泄漏标记属性仍为`true`，则说明该对象未按预期释放，可能仍被其他对象持有。目前支持的组件及对应标记属性如下：

| 组件类型 | 标记属性 |
| --- | --- |
| BuilderNode、FrameNode、RenderNode、XComponent | `_isDisposed` |
| Ability、Window | `isDestroyed` |
| 自定义组件Component | `isDeleting_` |
| 自定义ArkTS对象 | `__ohosDfxJsLeakMarker` |

此外，非ArkUI组件的自定义对象若恰好包含上述同名属性（如`isDestroyed`值为`true`），也会被筛选出来，类型显示为Others；通过[jsLeakWatcher](../reference/apis-performance-analysis-kit/js-apis-jsleakwatcher.md#jsleakwatchermarklifecycleended)注册监控的自定义对象，类型显示为jsleakwatcher。

**“快照最短引用链分析报告”标签页**：明细表列出最短引用链Top N（条数由`-n`控制），按累计内存从大到小排序，效果如下图所示：

![jsleak单快照最短引用链分析报告](figures/mem_analyzer_jsleak_single_chain.png)

**“引用链总览图”子视图**：以冰柱图展示全部引用链的层级结构，块的宽度代表节点的内存大小，支持搜索、缩放与点击下钻，效果如下图所示：

![jsleak单快照最短引用链总览冰柱图](figures/mem_analyzer_jsleak_single_chain_icicle.png)

### JSON报告

顶层为`{meta, content}`，适用于自动化解析。主要字段：

| 字段 | 说明 |
| --- | --- |
| `meta.sourceFileInfo` | 输入文件信息（`name`、`fileType`）。|
| `content.summary.snapshot.totalHeapSize` | 堆总大小（字节）。|
| `content.propertyTagObjects` | 属性标签对象（`tc`模式下为空对象）。|
| `content.topRefChains` | 最短引用链（`pt`模式下不输出）。|

> **说明：**
>
> 单快照JSON中，未分析维度的键处理规则为：`propertyTagObjects`始终保留（未分析时为空对象`{}`），`topRefChains`仅在分析后写入（未分析时键不存在）。

具体JSON结构示例如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "name": "<输入文件路径>",
      "fileType": "heapsnapshot | rawheap"
    }
  },
  "content": {
    "summary": {
      "snapshot": {
        "totalHeapSize": "<堆总大小（字节）>"
      }
    },
    "propertyTagObjects": {
      "<泄漏对象名>": {
        "totalRetainedSize": "<对象及其引用对象的总大小>",
        "totalNodeCount": "<命中对象节点数>",
        "propertyName": "<命中的泄漏标记属性名>",
        "displayType": "<展示类型>",
        "hashValues": ["<命中的对象hash>"],
        "referenceChains": [
          {
            "chain": ["<引用链节点名，从GC根到对象>"],
            "nodeIds": ["<命中对象的节点ID>"],
            "totalRetainedSize": "<该引用链累计retained大小>"
          }
        ]
      }
    },
    "topRefChains": [
      {
        "chain": ["<引用链节点名，从GC根到对象>"],
        "nodeIds": ["<该引用链上的节点ID>"],
        "totalRetainedSize": "<该引用链累计retained大小>"
      }
    ]
  }
}
```

## 快照对比分析

对比模式输出到`out/<快照B名称>/`目录，报告文件命名规则为`<快照A名称>-vs-<快照B名称>.html`（`-f json`时为`.json`）。例如：基线`baseline.heapsnapshot`、目标`target.heapsnapshot`，输出为`out/target/baseline-vs-target.html`。

对比在引用链分组级别进行：只统计新增与消失的节点，两份快照中大小完全相同的存活节点不参与差异统计；同一引用链通过新增与消失节点的净值呈现增长或缩减。对比结果分为两类明细：发生变化的泄漏对象和发生变化的引用链，每条明细携带差异节点ID、增量统计（大小增量、节点数增量等）与变化类型。

### HTML报告

标题为“ArkTS内存快照对比报告”，标签页结构与单快照一致，大小与节点数均以增量形式展示。

**对比的“ArkUI组件/ArkTS对象泄漏分析报告”标签页**：展开详情后展示增量总大小、增量节点数、引用链与新增节点ID，效果如下图所示：

![jsleak快照对比ArkUI组件/ArkTS对象泄漏分析报告](figures/mem_analyzer_jsleak_compare_leak.png)

**对比的“快照最短引用链分析报告”标签页**：明细按“当前快照中内存占用增长对象分析”与“当前快照中内存占用缩减对象分析”两组展示，增量以`+`/`-`前缀展示。排查泄漏时可优先查看增长组中排在前面的业务对象；以修复前快照为基线、修复后快照为目标进行对比时，相关对象转入缩减组或不再出现即表示修复生效，效果如下图所示：

![jsleak快照对比最短引用链分析报告](figures/mem_analyzer_jsleak_compare_chain.png)

### JSON报告

顶层为`{meta, content}`，适用于自动化解析。主要字段：

| 字段 | 说明 |
| --- | --- |
| `content.summary.deltaHeapSize` | 堆内存增量（目标−基线，字节）。|
| `content.baseline`/`target` | 两侧文件名与堆大小。|
| `content.propertyTagObjects` | 发生变化的泄漏对象明细（`tc`模式下为空对象）。|
| `content.topRefChains` | 发生变化的引用链明细（`pt`模式下为空数组）。|

关键字段说明：

| 字段 | 说明 |
| --- | --- |
| `change` | `new`（目标侧新增）/`removed`（基线侧消失）/`growth`（路径整体增长）/`shrink`（路径整体缩减）/`replaced`（同路径等量替换）。|
| `detailsSnapshot`/`pathSnapshot` | 明细取自哪侧快照：消失/缩减取A侧，其余取B侧。|
| `displayType` | 对象归属分类（如Component、jsleakwatcher、Others）。|
| `role` | 固定标签，标识数据所属侧：`baseline/control`为基线侧，`target/treatment`为目标侧。|
| `objectName` | 引用链对应的对象名。|
| `pathKind` | 引用链类型，当前固定为`shortest-reference`（最短引用链）。|
| `selfSizeDelta` | 对象自身大小增量（字节，不含引用对象）。|

具体JSON结构示例如下：

```json
{
  "meta": {
    "generator": "OpenHarmony Memory Analyzer",
    "generatorVersion": "<版本号>",
    "generateTimestamp": "<生成时间>",
    "command": "<命令行>",
    "sourceFileInfo": {
      "baselineFile": "<基线快照文件路径>",
      "targetFile": "<目标快照文件路径>"
    }
  },
  "content": {
    "summary": {
      "deltaHeapSize": "<堆内存增量（目标−基线，字节）>"
    },
    "baseline": {
      "role": "baseline/control",
      "file": "<基线快照文件名>",
      "heapSize": "<基线快照堆大小（字节）>"
    },
    "target": {
      "role": "target/treatment",
      "file": "<目标快照文件名>",
      "heapSize": "<目标快照堆大小（字节）>"
    },
    "propertyTagObjects": {
      "<发生变化的泄漏对象名>": {
        "totalRetainedSize": "<对象及其引用对象的总大小>",
        "totalNodeCount": "<命中对象节点数>",
        "propertyName": "<命中的泄漏标记属性名>",
        "displayType": "<展示类型>",
        "hashValues": ["<命中的对象hash>"],
        "referenceChains": [
          {
            "chain": ["<引用链节点名，从GC根到对象>"],
            "nodeIds": ["<该侧命中对象的节点ID>"],
            "totalRetainedSize": "<该引用链累计retained大小>"
          }
        ],
        "deltaNodeIds": ["<发生变化（新增或消失）的节点ID>"],
        "retainedSizeDelta": "<retained大小增量（字节）>",
        "nodeCountDelta": "<节点数增量>",
        "baselineRetainedSize": "<基线侧retained大小>",
        "targetRetainedSize": "<目标侧retained大小>",
        "baselineNodeCount": "<基线侧节点数>",
        "targetNodeCount": "<目标侧节点数>",
        "detailsSnapshot": "A | B（消失/缩减取A侧明细，其余取B侧明细）",
        "change": "new | removed | growth | shrink | replaced"
      }
    },
    "topRefChains": [
      {
        "objectName": "<对象名>",
        "change": "new | removed | growth | shrink | replaced",
        "path": "<引用链，节点名以->连接>",
        "pathKind": "shortest-reference",
        "pathSnapshot": "A | B（消失/缩减取A侧路径，其余取B侧路径）",
        "retainedSizeDelta": "<retained大小增量（字节）>",
        "selfSizeDelta": "<自身大小增量（字节）>",
        "nodeCountDelta": "<节点数增量>",
        "deltaNodeIds": ["<差异节点ID>"]
      }
    ]
  }
}
```

## 报错说明

jsleak常见错误信息及解决方法如下：

| 错误信息 | 原因 | 解决方法 |
| --- | --- | --- |
| `Error: cannot open file: <文件路径>` | 输入文件不存在或不可读。| 确认输入文件路径正确且文件存在。|
| `Error: invalid mode '<模式>'. Valid: all, property-tag/pt, top-chain/tc` | `-m`指定了不支持的分析模式。| 使用有效的模式取值。|
| `Format '<格式>' is not supported in analysis mode. Skipping.` | 单快照模式`-f`指定了不支持的输出格式。| `-f`指定`html`或`json`。|
| `Error: jsleak -b/--baseline requires a target snapshot file` | 对比模式缺少目标快照。| 命令行补充目标快照文件路径。|
| `Error: --leaklist is not supported with -b/--baseline` | 对比模式不支持`-l`参数。| 移除`-l`参数。|
| `Error: unsupported format '<格式>' for -b/--baseline. Valid: html, json` | 对比模式`-f`指定了不支持的输出格式。| `-f`指定`html`或`json`。|
| `Error: Baseline and target must use the same snapshot format` | 对比的两份快照格式不一致。| 确认基线与目标同为`.heapsnapshot`或`.rawheap`。|
| `Error: Failed to convert the file <文件路径> to heapsnapshot format!` | `.rawheap`文件损坏或发布包组件缺失。| 确认rawheap文件有效；必要时重新下载解压发布包。|
| `Error: Output file path exceeds <平台> limit (<N> chars).` | 输出文件路径超出平台限制（Windows:260、macOS:1024、Linux:4096）。| 缩短输入文件名或输出目录路径。|
| `Error: Input path exceeds <平台> limit (<N> chars).` | 输入文件路径超出平台限制。| 缩短输入文件路径。|
| `Warning: Cannot open jsleaklist file: <文件路径>` | `.jsleaklist`文件路径不可读。| 告警后继续分析；确认泄漏列表文件由jsLeakWatcher导出且路径可读。|
| `Warning: Failed to parse jsleaklist file` | `.jsleaklist`不是合法的JSON格式。| 告警后继续分析；使用jsLeakWatcher导出的有效文件。|
| `Warning: Source map index unavailable, path deobfuscation will be skipped.` | sourceMap索引文件缺失或无效。| 告警后继续分析未还原的快照；确认索引目录包含`sourceMaps.map`。|
| `Warning: nameCache index unavailable, name deobfuscation will be skipped.` | nameCache索引文件缺失或无效。| 告警后继续分析未还原的快照；确认索引目录包含`nameCache.json`。|
| `Error: cannot find "snapshot" and "nodes" fields in file header` | 输入文件不是合法的`.heapsnapshot`格式。| 确认输入文件为`.heapsnapshot`或`.rawheap`，并确认文件未损坏。|
