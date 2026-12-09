# 使用profiler采集内存日志

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Lutao98-->
<!--Designer: @martin_duan-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

profiler子命令（别名`prof`）是[mem-analyzer工具](mem-analyzer-overview.md)的采集入口，通过hdc连接OpenHarmony设备，实时抓取目标进程的内存维测数据。支持采集ArkTS堆快照（snapshot）、native堆分配（nativeheap、nativeleaks）、ArkTS句柄分配（globalhandle、localhandle、allhandle）、文件描述符（fd）、DMA（dma）、线程（thread）、匿名共享内存（ashmem）共10种采集类型的内存数据，并可在采集完成后自动调用对应的分析子命令生成HTML报告。

> **说明：**
>
> profiler子命令在PC侧封装了设备侧的[hiprofiler](hiprofiler.md)、[hidumper](hidumper.md)采集命令，自动完成目标设备选择、应用拉起、数据拉取与报告生成；如需在设备侧手动执行采集命令，可直接使用hiprofiler或hidumper。
>
> profiler子命令只负责采集，是否在采集完成后自动调用对应的分析子命令生成HTML报告由`-o`参数控制（见[参数列表](#参数列表)）。采集到的文件如需单独分析，也可使用trace、tshandle或jsleak子命令，详见[使用trace分析native内存日志](mem-analyzer-trace.md)、[使用tshandle分析跨语言内存日志](mem-analyzer-tshandle.md)、[使用jsleak分析ArkTS堆快照](mem-analyzer-jsleak.md)。

## 环境要求

- **安装hdc工具**：profiler通过[hdc](hdc.md)与设备通信，需安装OpenHarmony SDK工具链并将hdc所在目录加入系统PATH环境变量。可在命令行运行`hdc version`验证是否安装成功。
- **连接设备**：通过USB连接OpenHarmony设备，并在开发者选项中开启USB调试。可在命令行运行`hdc list targets`验证设备是否连接成功，连接成功会输出设备序列号。
- **设备API版本满足要求**：各采集类型对设备API版本的要求见[采集类型说明](#采集类型说明)。
- **目标应用已安装**：采集`snapshot`和句柄类（`globalhandle`、`allhandle`、`localhandle`）数据时，目标必须是设备上已安装的应用；采集其余类型（`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`）数据时也可为系统进程，详见[参数列表](#参数列表)中`<目标应用>`的说明。可通过`mem-analyzer profiler --list-apps`查看设备上已安装的应用列表。
- **目标应用签名**：采集的目标应用仅支持[使用调试证书签名的debug应用](hiprofiler.md#使用调试证书签名的应用)。<!--Del-->已root的设备上支持采集release应用。<!--DelEnd-->

## 参数列表

profiler子命令的使用方式如下：

```bash
mem-analyzer profiler [参数] <目标应用>
```

`<目标应用>`指定待采集的应用包名（如：com.example.app）或应用名（如：内存泄漏演示）：包名须精确匹配（不区分大小写），应用名支持模糊匹配。采集`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型时，也可传入系统进程名（如：render_service）。`--list-apps`模式下可省略。

profiler子命令支持的参数及其功能如下：

| 参数名 | 功能描述 |
|---|---|
| `-c, --category <CATEGORY>` | 采集类型，默认`nativeheap`。支持的类型、缩写及各类型的设备API版本要求见[采集类型说明](#采集类型说明)。 |
| `-t <SECONDS>` | 采集时长，单位秒，默认120（对`snapshot`采集类型不生效）。`snapshot`类型不指定该参数时为单次导出；指定后进入持续采集模式。其他类型为指定[hiprofiler](hiprofiler.md)采集时长。 |
| `--device <ID>` | 目标设备序列号，取值为`hdc list targets`的输出。仅连接1台设备时可省略；连接2台及以上设备时必填；`hdc list targets`输出无法唯一确定目标设备时也需指定，详见[运行流程](#运行流程)。 |
| `-d, --out-dir <DIR>` | 输出目录，默认当前目录下的`out`目录。 |
| `-o, --auto-open` | 采集完成后自动调用对应的分析子命令生成HTML分析报告，并在默认浏览器中打开。 |
| `-S, --so-dir <DIR>` | native `.so`符号表目录，用于离线符号化。对`snapshot`类型无效，对其他类型在`-o`生成报告时透传给trace或tshandle。 |
| `--sourcemap <PATH>` | sourceMap文件或目录（含`sourceMaps.map`），用于还原混淆的源码路径。`-o`生成报告时对`snapshot`及句柄类（`globalhandle`、`allhandle`、`localhandle`）类型生效；`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型请勿指定，指定后会导致报告生成失败，原因见[分析报告说明](#分析报告说明)。 |
| `--namecache <PATH>` | nameCache文件或目录（含`nameCache.json`），用于还原混淆的函数或属性名。`-o`生成报告时对`snapshot`及句柄类（`globalhandle`、`allhandle`、`localhandle`）类型生效；`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型请勿指定，指定后会导致报告生成失败，原因见[分析报告说明](#分析报告说明)。 |
| `--list-apps` | 列出设备上已安装的应用后退出，不执行采集。 |
| `-h, --help` | 显示帮助信息。 |

### 采集类型说明

| 采集类型 | 缩写 | 功能描述 | 设备API版本要求 |
|---|---|---|---|
| `nativeheap`（默认） | nh、native | 采集native堆内存分配（malloc/free）调用栈。 | 26.0.0+ |
| `nativeleaks` | nl | 采集native堆内存分配调用栈，并额外导出不可达内存泄漏快照，用于泄漏过滤。 | 26.0.0+ |
| `snapshot` | snap、sn | 采集ArkTS虚拟机堆内存快照。 | 24+ |
| `globalhandle` | global、gh | 采集ArkTS全局句柄（Global Handle）分配。 | 26.0.0+ |
| `localhandle` | local、lh | 采集ArkTS局部句柄（Local Handle）分配，需应用冷启动。 | 26.0.0+ |
| `allhandle` | handle、ah | 同时采集ArkTS局部句柄和全局句柄分配，需应用冷启动。 | 26.0.0+ |
| `fd` | 无 | 采集文件描述符分配。 | 26.0.0+ |
| `dma` | 无 | 采集DMA/ION内存分配。 | 26.0.0+ |
| `thread` | 无 | 采集线程创建和销毁调用栈。 | 26.0.0+ |
| `ashmem` | 无 | 采集匿名共享内存分配。 | 26.0.0+ |

## 运行流程

采集开始前，工具会先检查[环境要求](#环境要求)是否满足（hdc可用且至少一台设备连接），不满足时终止采集并给出修复建议（见[报错说明](#报错说明)）。环境检查通过后的运行流程如下：

### 选择目标设备

根据`--device`参数和设备连接情况确定目标设备：

- 仅连接1台设备时，工具自动锁定该设备，无需手动指定。
- 连接2台及以上设备时，必须通过`--device`指定目标设备序列号，否则采集终止并列出当前可用设备供选择。
- 仅连接1台设备但`hdc list targets`输出中混有无法识别的行时，工具不会猜测目标，而是要求通过`--device`显式指定。

目标设备确定后，工具会输出一行`Device: <设备序列号>`，便于多设备并行采集时区分终端输出。

### 查询并匹配目标应用

工具通过`bm dump -a -l`查询设备已安装应用列表，将用户传入的`<目标应用>`与应用包名或应用名进行匹配：

- **精确匹配**：传入的名称与某个应用的包名或应用名完全一致（大小写不敏感）时，直接使用该包名。
- **模糊匹配**：传入的名称是某个应用名的子串时，匹配该应用。若匹配到多个应用，会列出候选并要求提供更精确的名称。
- **系统进程**：对于`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型，目标也可以是不在已安装应用列表中的系统进程名（如：render_service），此时按原样使用。

可使用`mem-analyzer profiler --list-apps`查看设备已安装应用的包名和应用名，辅助确定目标。

### 启动采集

根据采集类型，工具通过hdc向设备下发对应的采集命令：

- **hiprofiler类**（nativeheap、nativeleaks、globalhandle、allhandle、localhandle、fd、dma、thread、ashmem）：调用设备侧的`hiprofiler_cmd`启动nativehook等插件，按指定时长采集后停止。采集期间工具会每隔5秒打印一次倒计时和目标进程的内存占用情况。
- **snapshot类**：调用设备侧的`hidumper --mem-jsheap`导出ArkTS堆快照，命令近乎瞬时完成，之后等待设备侧快照文件写入完毕。

采集期间支持以下交互：

- 按`Ctrl+C`（macOS为Control+C）可提前结束采集，工具会正常结束hiprofiler会话并保存已采集的数据。
- 采集期间目标设备掉线（拔线、hdc断连）时，工具会立即结束采集并保存已采集的数据，不会空等到时长耗尽。

**应用运行状态处理**：

- `nativeheap`、`nativeleaks`、`globalhandle`、`fd`、`dma`、`thread`、`ashmem`类型：若目标为已安装应用且未运行，工具会通过`aa start`自动拉起；自动拉起失败时工具会提示手动启动并继续等待，采集不终止。目标为系统进程时不会被自动拉起，需确保其在采集开始前已运行。
- `localhandle`、`allhandle`类型：需要应用冷启动才能追踪到局部句柄分配，工具会在采集会话就绪后自动强制停止并重新启动目标应用。
- `snapshot`类型：需要目标应用已提前运行，否则无法采集。

### 拉取采集结果

采集结束后，工具将设备侧产生的数据文件拉取到PC：

- **htrace文件**：`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型产生`.htrace`文件，直接拉取。
- **ZIP包**：`globalhandle`、`allhandle`、`localhandle`类型产生`mem_analyzer_hiprofiler_data_*.zip`包，工具会轮询设备目录确认新产生的ZIP文件写入完成后拉取；3秒内未检测到新ZIP时，直接拉取采集命令指定的输出文件`mem_analyzer_hiprofiler_data_<时间戳>.zip`，该文件拉取失败时报`Result file export failed:`（见[报错说明](#报错说明)）。
- **ArkTS堆快照**：`snapshot`类型产生`.rawheap`文件，工具会轮询设备结果目录直到文件大小稳定后拉取。
- **泄漏快照**：`nativeleaks`类型额外拉取`memleak-native-orphansnapshot-*.txt`文件，用于后续泄漏过滤。
- **进程快照**：采集期间，工具会在采集开始和结束时各导出一份目标进程的smaps快照（进程内存映射信息）或fd列表到会话目录，用于对照分析；`snapshot`类型不导出进程快照。

### 生成分析报告

指定`-o`时，采集完成后工具会根据采集类型自动调用对应的分析子命令生成HTML报告并在默认浏览器打开。分析子命令由采集类型自动确定，不支持指定分析子命令或解析模式等分析参数，如需自定义分析，请对会话目录中的采集文件单独执行对应分析子命令，详见[分析报告说明](#分析报告说明)。

## 使用示例

当应用出现内存泄漏或内存占用异常时，可通过profiler子命令连接设备实时采集目标应用的内存维测数据，并配合`-o`参数在采集完成后自动生成HTML分析报告，帮助定位可疑泄漏点。

### 查看设备上已安装的应用

采集前可通过`--list-apps`参数查看设备上已安装应用的包名和应用名，辅助确定`<目标应用>`。示例命令如下：

```bash
mem-analyzer profiler --list-apps
```

命令执行后输出设备上已安装的应用列表，随后退出，不执行采集。

### 采集native堆内存并自动生成分析报告

当应用发生native内存泄漏时，可使用profiler子命令采集native堆内存（默认采集类型），通过`-t`指定采集时长（单位秒，默认120），指定`-o`在采集完成后自动生成HTML分析报告。示例命令如下：

```bash
mem-analyzer profiler -t 60 -o com.example.app
```

采集完成后在当前目录下的`out/nativeheap-com.example.app-<时间戳>/`会话目录中生成htrace采集文件及HTML分析报告，报告展示Top函数及其上游调用者、下游被调用者的调用链，内容参见[native内存日志分析报告](mem-analyzer-trace.md#分析模式html格式)。

> **说明：**
>
> 可省略`-c`参数：`nativeheap`为默认采集类型，省略时profiler子命令默认采集native堆内存。
>
> 可使用`-c`参数指定其他采集类型采集对应的内存数据，例如使用`-c dma`采集DMA内存。支持的采集类型及说明见[采集类型说明](#采集类型说明)。
>
> 采集期间可按`Ctrl+C`提前结束采集，工具会保存已采集的数据；指定`-o`时仍会对已采集的数据生成分析报告。

### 多设备时指定目标设备

连接2台及以上设备时，必须通过`--device`参数指定目标设备序列号（取值为`hdc list targets`的输出）。示例命令如下：

```bash
mem-analyzer profiler --device <设备序列号> -c nativeheap -t 60 com.example.app
```

显式指定`--device`时，会话目录之上会额外增加一层以设备序列号命名的目录，便于多设备并行采集时区分结果，目录结构见[输出目录结构](#输出目录结构)。

### 采集ArkTS堆快照（单次导出）

当需要分析ArkTS对象泄漏时，可将`-c`指定为`snapshot`，导出ArkTS虚拟机堆内存快照，需目标应用已运行。示例命令如下：

```bash
mem-analyzer profiler -c snapshot com.example.app
```

采集完成后在当前目录下的`out/snapshot-com.example.app-<时间戳>/`目录中生成`.rawheap`堆快照文件；指定`-o`时会调用jsleak子命令生成[ArkTS堆快照分析报告](mem-analyzer-jsleak.md#html报告)。

> **说明：**
>
> `<目标应用>`也可直接传入应用名（如：内存泄漏演示），支持模糊匹配。

### 持续采集ArkTS堆快照并生成对比报告

当需要分析一段时间内ArkTS堆内存的增长时，可为`snapshot`指定`-t`进入持续采集模式，整个会话期间会导出多份快照：

- **开始快照**：会话开始时立即导出一份，整个会话期间不会被覆盖或删除。
- **峰值快照**：峰值基线取会话开始后（开始快照导出完成后）的第一个有效内存采样值；当ArkTS堆内存连续10个采样点（每5秒采样一次，即约50秒）都比已记录峰值高出50MB以上时，导出一份峰值快照，并将峰值基线刷新为当前值。会话只保留最新一份峰值快照，峰值只会升高不会降低（进程重启也不重置，重启期间不采样，之后继续按上述规则比较）。例如峰值基线为300MB时，连续10个采样点均高于350MB即触发导出。峰值快照不参与自动对比，需要分析峰值时刻的对象分布时，可对会话目录中的峰值快照单独执行jsleak子命令分析（见[使用jsleak分析ArkTS堆快照](mem-analyzer-jsleak.md)）。
- **结束快照**：会话结束时导出一份。

配合`-o`参数可生成对比分析报告。示例命令如下：

```bash
mem-analyzer profiler -c snapshot -t 300 -o com.example.app
```

采集完成后在`out/snapshot-session-com.example.app-<时间戳>/`目录中生成多份快照文件，通过文件名末尾的`-start`、`-peak`、`-end`区分（`-peak`快照仅在满足上述峰值条件时存在）；`-o`参数以开始快照为基线、结束快照为目标生成[ArkTS堆快照对比分析报告](mem-analyzer-jsleak.md#html报告-1)。

### 采集native堆内存并过滤泄漏

当怀疑存在native内存泄漏时，可将`-c`指定为`nativeleaks`，在采集native堆分配调用栈的同时额外导出不可达内存泄漏快照，用于泄漏过滤。示例命令如下：

```bash
mem-analyzer profiler -c nativeleaks -o com.example.app
```

采集完成后生成htrace采集文件及`memleak-native-orphansnapshot-*.txt`泄漏快照文件；指定`-o`时自动调用trace子命令，并将泄漏快照以trace的`-l`参数自动传入（无需在profiler命令行指定），生成带泄漏过滤的分析报告，仅统计与可疑泄漏地址关联的调用链。

### 采集ArkTS句柄分配

当需要排查ArkTS句柄（Global Handle/Local Handle）泄漏时，可将`-c`指定为`allhandle`同时采集局部和全局句柄分配，也可单独指定`globalhandle`或`localhandle`。追踪局部句柄需应用冷启动，工具会在采集会话就绪后自动强制停止并重新启动目标应用。示例命令如下：

```bash
mem-analyzer profiler -c allhandle -o com.example.app
```

采集完成后生成`mem_analyzer_hiprofiler_data_*.zip`采集包；指定`-o`时调用tshandle子命令生成跨语言内存分析HTML报告，报告内容参见[跨语言内存日志分析报告](mem-analyzer-tshandle.md#分析模式html格式)。

### 采集文件描述符、线程或匿名共享内存

当需要排查fd泄漏、线程泄漏或匿名共享内存增长时，可通过`-c`参数将采集类型指定为`fd`、`thread`或`ashmem`。示例命令如下：

```bash
# 采集文件描述符分配
mem-analyzer profiler -c fd com.example.app

# 采集线程创建/销毁栈
mem-analyzer profiler -c thread com.example.app

# 采集匿名共享内存分配
mem-analyzer profiler -c ashmem com.example.app
```

采集完成后均生成htrace采集文件；指定`-o`时调用trace子命令（对应资源类别）生成HTML分析报告。

### 离线符号化采集

通过`-S`参数指定native `.so`符号表目录，`-o`生成分析报告时该参数透传给trace或tshandle子命令（句柄类采集类型派发tshandle时同样透传），报告中来自该目录下`.so`文件的调用栈帧会被解析为正确的函数名。示例命令如下：

```bash
mem-analyzer profiler -c nativeheap -S ./so_symbols -o com.example.app
```

> **说明：**
>
> 符号化要求`.so`与设备上实际运行的版本一致，且必须是**unstripped**（保留符号表）的版本，否则无法解析出函数名。可从应用构建产物（如DevEco Studio构建输出）中获取unstripped的`.so`。

## 输出说明

### 输出目录结构

未显式指定`--device`时，一次采集对应一个会话目录，采集的所有文件和分析报告都放在该目录内（显式指定`--device`时的目录层级见下方设备目录层）：

```bash
out/<采集类型>-<目标应用>-<时间戳>/
├── <采集文件>                    # .htrace / .zip / .rawheap，取决于采集类型
├── smaps_<时间戳>.txt            # 进程smaps快照（除snapshot、fd外的采集类型）
├── fds_<时间戳>.txt              # 进程fd列表快照（fd类型）
├── memleak-native-orphansnapshot-<pid>.txt  # 不可达内存泄漏快照（仅nativeleaks类型）
└── <采集文件名>.html             # 仅当指定-o时生成的分析报告
```

**设备目录层**：只有显式传了`--device`时，会话目录之上才会再加一层以设备序列号命名的目录；工具自动锁定单设备时不加该层，保持扁平结构：

```bash
# 显式指定--device
out/<设备序列号>/<采集类型>-<目标应用>-<时间戳>/

# 仅连接1台设备、未传--device（工具自动使用该设备）
out/<采集类型>-<目标应用>-<时间戳>/
```

**持续采集快照的目录**：`-c snapshot`指定`-t`时，目录名中会包含`session`段以区分单次导出（各快照的导出时机与峰值条件见[持续采集ArkTS堆快照并生成对比报告](#持续采集arkts堆快照并生成对比报告)）：

```bash
out/snapshot-session-<目标应用>-<时间戳>/
├── hidumper-jsheap-...-start.rawheap
├── hidumper-jsheap-...-peak.rawheap   # 仅满足峰值条件时存在
├── hidumper-jsheap-...-end.rawheap
└── hidumper-jsheap-...-start-vs-hidumper-jsheap-...-end.html   # 仅当指定-o时生成的对比分析报告
```

对比报告文件名为`<开始快照文件名>-vs-<结束快照文件名>.html`，即开始与结束快照的文件名去掉`.rawheap`扩展名后以`-vs-`拼接。

不指定`-t`时为单次导出，目录名不含`session`，只有一份不带角色后缀的快照：

```bash
out/snapshot-<目标应用>-<时间戳>/
└── hidumper-jsheap-....rawheap
```

### 采集产物说明

各采集类型对应的设备侧产物文件：

| 采集类型 | 采集产物文件 |
|---|---|
| `nativeheap`、`fd`、`dma`、`thread`、`ashmem` | `mem_analyzer_hiprofiler_data_*.htrace`，即[hiprofiler](hiprofiler.md)采集的htrace内存日志文件。 |
| `nativeleaks` | `mem_analyzer_hiprofiler_data_*.htrace`和`memleak-native-orphansnapshot-<pid>.txt`，即[hiprofiler](hiprofiler.md#开启nativeleaks特性)采集的htrace内存日志文件和不可达内存快照文件。 |
| `globalhandle`、`allhandle`、`localhandle` | `mem_analyzer_hiprofiler_data_*.zip`，即[hiprofiler](hiprofiler.md#抓取指定进程三合一维测日志)采集的跨语言内存日志压缩包（三合一维测日志，ZIP格式）。 |
| `snapshot` | `hidumper-jsheap-*.rawheap`，即[hidumper](hidumper.md)采集的堆内存快照。 |

### 分析报告说明

指定`-o`时，工具根据采集类型自动调用对应分析子命令生成HTML报告。报告的具体内容和分析能力由对应分析子命令决定，详见：

| 采集类型 | 分析子命令 | 报告内容参考 |
|---|---|---|
| `nativeheap`、`fd`、`dma`、`thread`、`ashmem` | trace（对应资源类别） | [native内存日志分析报告](mem-analyzer-trace.md#分析模式html格式)。 |
| `nativeleaks` | trace（以`-l`传入采集到的不可达内存泄漏快照，仅统计与可疑泄漏地址关联的调用链） | [native内存日志分析报告](mem-analyzer-trace.md#分析模式html格式)。 |
| `globalhandle`、`allhandle`、`localhandle` | tshandle | [跨语言内存日志分析报告](mem-analyzer-tshandle.md#分析模式html格式)。 |
| `snapshot`（单次导出） | jsleak | [ArkTS堆快照分析报告](mem-analyzer-jsleak.md#html报告)。 |
| `snapshot`（持续采集） | jsleak对比模式 | [ArkTS堆快照对比分析报告](mem-analyzer-jsleak.md#html报告-1)。 |

> **说明：**
>
> - 若采集内容为空（例如采集期间目标进程未产生对应的内存分配事件），会生成不含有效分析数据的空报告，具体行为见对应分析子命令的说明（如[trace报错说明](mem-analyzer-trace.md#报错说明)）；仅当会话内没有可分析的采集文件或报告生成失败时，才不会生成HTML报告。
> - `-o`生成的分析报告直接放在采集会话目录内，与分析的采集文件同级。
> - `-S/--so-dir`、`--sourcemap`、`--namecache`参数会根据采集类型自动透传给对应的分析子命令：`--so-dir`透传给trace和tshandle（native符号化）；`--sourcemap`和`--namecache`对`snapshot`及句柄类透传给jsleak和tshandle（ArkTS反混淆），对`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型则会透传给trace，而trace子命令不支持这两个参数，会导致报告生成失败。
> - `-o`仅按上表派发默认的HTML分析报告，不支持指定解析模式、JSON输出格式、Top N、分析范围等分析参数；如需使用，请对会话目录中的采集文件单独执行对应分析子命令。

## 报错说明

| 错误信息 | 原因 | 解决方法 |
|---|---|---|
| `Environment check failed: hdc command-line tool not found.` | hdc未安装或未加入PATH。 | 安装OpenHarmony SDK工具链，将hdc目录加入PATH。 |
| `Environment check failed: no connected device detected.` | 无设备连接。 | 通过USB连接设备，开启USB调试，运行`hdc list targets`验证。 |
| `No apps found or unable to query device.` | `--list-apps`模式下hdc不可用、无设备连接或无法查询设备应用列表（该查询发生在环境检查之前）。 | 确认hdc已安装并加入PATH、设备已连接且开启USB调试，重新执行`--list-apps`。 |
| `Error: cannot determine the target device: 'hdc list targets' returned an entry this tool cannot recognize...` | 连接1台设备但hdc输出含无法识别的行。 | 使用`--device`显式指定目标设备序列号。 |
| `[Fail]Not match target founded, check connect-key please` | `--device`指定的设备序列号不匹配当前已连接设备。 | 运行`hdc list targets`查看可用设备，使用正确的序列号。 |
| `[Fail]ExecuteCommand need connect-key? please confirm a device by help info` | 连接2台及以上设备且未通过`--device`指定目标设备。 | 通过`--device`指定目标设备序列号（报错信息中会列出当前可用设备）。 |
| `Error: --device requires a non-empty value (device serial number).` | `--device`传了空值。 | 提供有效的设备序列号，或省略`--device`由工具自动选择。 |
| `Error: invalid category '<值>'. Valid: ...` | `-c`指定了不支持的采集类型。 | 使用[采集类型说明](#采集类型说明)中列出的有效值。 |
| `Error: <bundle> is required for capture.` | 未提供目标应用。 | 在命令行补充目标应用名称或包名。 |
| `Error: no app matches '<名称>'.` | 传入的应用名未匹配到已安装应用。 | 运行`mem-analyzer profiler --list-apps`查看已安装应用，使用正确的名称。 |
| `Error: '<名称>' matches N apps:` | 传入的应用名模糊匹配到多个应用。 | 提供更精确的应用名或包名。 |
| `API version check failed: device API version is <实际值>, but this capture type requires >= <要求值>.` | 设备API版本不满足采集类型要求。 | 升级设备系统版本，或使用API版本要求更低的采集类型。 |
| `target process '<名称>' is not running; please start the app first` | snapshot采集时目标应用未运行。 | 先启动目标应用再执行采集。 |
| `Warning: failed to auto-launch '<名称>'; please start it manually.` | `aa start`自动拉起目标应用失败（如应用无启动入口或启动即退出）。 | 采集不会终止，可手动启动目标应用后继续采集。 |
| `permission check failed: the target app cannot be tuned on this device (release-signed app on a non-root phone)` | 在非root设备上采集release签名应用。 | 使用debug签名的应用，或在root设备上采集。 |
| `Failed to load config: failed to open config file: <路径>` | 配置文件缺失或无法打开。 | 确认mem-analyzer可执行文件同级`config/profiler/`目录完整。 |
| `Error: cannot create the output directory: <路径>` | 输出目录创建失败。 | 检查输出目录路径是否有写权限。 |
| `hdc execution failed: <错误>` | hdc命令执行失败。 | 错误详情说明参考[hdc命令执行异常](hdc.md#hdc命令执行异常)，确认设备连接正常、目标应用有效。 |
| `Result file export failed:` | 采集结果文件从设备拉取失败。 | 确认设备连接稳定，重新执行采集。 |
| `Snapshot file export failed: <路径> (exit code <N>)` | snapshot类型的结果文件从设备拉取失败。 | 确认设备连接稳定，重新执行采集。 |
| `Nativeleaks file export failed: <路径> (exit code <N>)` | nativeleaks的泄漏快照文件从设备拉取失败。 | 确认设备连接稳定，重新执行采集；本次`-o`生成报告时将不带`-l`泄漏过滤（见`Warning: nativeleaks orphan-snapshot file was not captured`条目）。 |
| `Report generation failed: exited with code <N>` | 报告生成时分析子命令执行失败，常见于对`nativeheap`、`nativeleaks`、`fd`、`dma`、`thread`、`ashmem`类型指定了`--sourcemap`或`--namecache`（trace不支持，会先输出`Unknown option`）。 | 移除不支持的参数重新采集，或对会话目录中的采集文件单独执行对应分析子命令。 |
| `Report: no captured file available to analyze.` | 采集未产生可分析的文件。 | 确认采集时长足够、目标进程有内存活动，重新采集。 |
| `Comparison report: could not locate start/end snapshots` | snapshot持续采集未找到开始或结束快照。 | 确认采集正常完成，检查会话目录中的快照文件。 |
| `No new nativeleaks orphan-snapshot file detected within 10s` | nativeleaks采集结束后10秒内未检测到设备侧的泄漏快照文件。 | 非致命告警，`-o`生成报告时将不带`-l`泄漏过滤（见`Warning: nativeleaks orphan-snapshot file was not captured`条目）；如需泄漏过滤，重新采集。 |
| `Warning: nativeleaks orphan-snapshot file was not captured; running trace WITHOUT -l leak filtering` | nativeleaks的泄漏快照未获取。 | 仅生成普通nativeheap报告；如需泄漏过滤，重新采集。 |
