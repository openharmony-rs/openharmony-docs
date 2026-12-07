---
kits: ["ArkTS Kit / 方舟编程语言"]
description: "将 ArkTS 原始堆快照转换为 heapsnapshot，用于 OOM 后的离线内存分析与故障排查。"
keywords: [rawheap_translator, ArkTS内存OOM, rawheap, heapsnapshot, 离线内存分析, 双文件混合模式, 堆快照裁剪级别]
doctype: guide
status: active
---

# 使用rawheap_translator解析堆快照
<!--Kit: ArkTS-->
<!--Subsystem: ArkCompiler-->
<!--Owner: @wanghuan2022-->
<!--Designer: @wanghuan2022-->
<!--Tester: @m30041553; @zsw_zhushiwei-->
<!--Adviser: @k1ngqaquuu-->

## 解析能力与使用流程

rawheap_translator工具用于解析[rawheap文件](#基本概念与模式选择)，生成[heapsnapshot文件](#基本概念与模式选择)。开发者可将生成的文件导入DevEco Studio或Chrome开发者工具，检查对象和引用关系，辅助定位ArkTS内存不足（Out of Memory，OOM）问题。

rawheap_translator工具提供以下解析能力：

- 支持在 Windows、Linux 和 macOS 主机上离线解析`.rawheap`文件。
- 生成`.heapsnapshot`文件，供开发者导入DevEco Studio或Chrome开发者工具进行分析。
- 支持通过`--prune`裁剪输出快照中的辅助节点，以减小文件体积，具体范围请参见[裁剪范围](#裁剪范围)。使用前请按[解析命令](#解析命令)中的说明检查工具是否支持该选项。
- 支持单文件解析和双文件混合解析。双文件混合模式可将动态和静态运行时的配套快照解析并合并为一个`.heapsnapshot`文件。

基本流程：先在设备侧生成快照并导出到主机，再使用rawheap_translator转换，最后验证转换结果并将文件导入内存分析工具。

## 基本概念与模式选择

| 概念 | 含义与用途 |
| --- | --- |
| HeapDump | 将虚拟机堆中的对象和引用关系转储为快照的操作，用于后续内存分析。 |
| rawheap 文件 | 后缀为`.rawheap`的二进制原始堆快照，是工具的输入。 |
| heapsnapshot 文件 | 后缀为`.heapsnapshot`的转换结果，可导入内存分析工具。 |
| 垃圾回收根节点（GC Root） | 垃圾回收时遍历对象引用关系的起点。内存分析工具通过对象到GC Root的距离（distance）辅助展示引用关系。 |
| ArkTS-Dyn | ArkTS 动态运行时侧，Dyn 表示 Dynamic（动态）。在双文件示例中，使用`dynamic.rawheap`表示这一侧的快照。 |
| ArkTS-Sta | ArkTS 静态运行时侧，Sta 表示 Static（静态）。在双文件示例中，使用`static.rawheap`表示这一侧的快照。 |

开发者需要解析一份`.rawheap`文件时，可使用单文件模式。如果应用使用[ArkTS-Dyn 和 ArkTS-Sta](#基本概念与模式选择)混合运行，且开发者已取得两者配套的快照，可使用双文件混合模式，将两份文件解析并合并为一个`.heapsnapshot`文件。

早期版本仅支持单文件解析，后续版本增加了双文件混合模式。开发者可执行`rawheap_translator --help`查看所用工具支持的模式。如果帮助信息未提供双文件用法，请更新工具后再使用双文件混合模式。

## 获取工具与准备输入

开发者可根据主机平台（Windows、Linux 或 macOS），从对应 SDK 的`sdk/default/openharmony/toolchains`目录获取 rawheap_translator 工具。Windows 下的可执行文件为`rawheap_translator.exe`。

### 获取并导出快照

可通过以下方式在设备侧生成原始堆快照：

- OOM自动转储：应用发生ArkTS内存OOM时会触发[HeapDump](#基本概念与模式选择)。如需通过资源泄漏事件获取快照，请按[资源泄漏事件][resource-leak-events]说明，将`js_heap_logtype`设置为`event_rawheap`；设置为`event`时不传递堆快照。应用在转储过程中退出会影响快照生成，因此不能保证每次OOM都能取得完整文件。
- 接口主动转储：从API version 18开始，可调用[hidebug.dumpJsRawHeapData][dump-js-rawheap]获取当前线程的快照。该操作消耗较多资源，并受调用频率和次数限制；开发者模式下可免除调用配额限制，具体生效条件请参见接口说明。处理完文件后请及时删除设备上的原文件。
- 命令主动转储：从API version 19开始，可使用[hidumper][hidumper]的`hidumper --mem-jsheap pid [-T tid] --raw`命令获取指定进程或JS线程的快照。应用需处于前台亮屏状态。该命令可用于debug版本应用；从API版本26.0.0开始，满足`profileable`配置、`enterprise`分发类型且已打开开发者模式的release版本应用也可使用，具体要求请参见hidumper说明。

快照生成后，先将文件导出到主机，再执行转换：

1. 确认设备侧的实际保存路径。接口返回应用沙箱内路径；hidumper生成的文件位于`/data/log/faultlog/temp`目录；通过资源泄漏事件获取的文件路径请参见[订阅资源泄漏事件（ArkTS）][resource-leak-arkts]中的说明。不同采集方式的路径不能混用。
2. 使用[hdc文件接收命令][hdc-recv]将文件导出到主机。以下以设备上可读取的hidumper快照为例，在主机终端执行；请将设备路径替换为实际文件路径：

   ```shell
   hdc file recv /data/log/faultlog/temp/jsheap-64949-64949-1751075546050.rawheap ./
   ```

   对于可调试应用的沙箱文件，请按hdc说明使用`-b`参数和对应的沙箱路径。若当前设备权限不允许直接导出，请通过应用自身支持的文件导出方式取得快照。资源泄漏事件生成的文件若以`.log`结尾，请按其订阅说明在导出后改为`.rawheap`后缀。
3. 确认主机上的文件存在且非空，然后进入该文件所在目录，执行[解析示例与结果验证](#解析示例与结果验证)中的命令。

### 转换前检查

开始转换前，请检查以下条件：

| 检查项 | 要求与不满足时的影响 |
| --- | --- |
| 格式与版本 | 核对输入快照的格式版本及工具的支持范围。格式不兼容时，请按生成设备所用系统的SDK配套要求更新工具。rawheap格式版本与工具发布版本号不同，不能直接按版本号一一对应。 |
| 文件配对 | 双文件混合模式使用 ArkTS-Dyn 和 ArkTS-Sta 的配套快照。使用 hidumper 获取时，应选择同一进程、同一次转储生成的动态和静态快照，并核对进程号和时间戳一致。不能仅凭`.rawheap`后缀判断类型。使用不配套的快照可能导致引用无法解析或合并结果异常。 |
| 输入顺序 | 双文件混合模式先传入动态快照，再传入静态快照。顺序错误会导致文件格式检查或解析失败。 |
| 文件权限 | 输入文件必须可读，输出文件所在目录必须存在且可写。路径或权限不满足要求时，可能无法打开输入或保存输出。 |
| 输出名称 | 建议显式指定以`.heapsnapshot`结尾的输出文件名，具体命名规则请参见[参数说明](#参数说明)。不要把输出名写成`.rawheap`，以免被识别为双文件混合模式的第二个输入。 |

例如，在动静态混合场景下，一次转储生成动态快照`jsheap-64949-64950-1751075546050.rawheap`和静态快照`static_jsheap-64949-1751075546050.rawheap`，两份文件的进程号均为`64949`，时间戳均为`1751075546050`。快照命名和获取方式请参见[hidumper 查询虚拟机堆内存][hidumper]。

## 配置主机环境

建议将工具保存在固定目录，并将工具所在目录加入 PATH 环境变量。PATH 中应填写包含可执行文件的目录，例如`/path/to/toolchains`。也可直接使用工具的完整路径执行命令，此时无需配置 PATH。

### Windows 环境变量配置

配置路径概览：系统属性 → 高级系统设置 → 环境变量 → 用户变量 Path → 新建工具目录 → 重新打开命令提示符。

以下以 Windows 10 为例：

1. 右键单击“此电脑”，选择“属性”，打开系统属性相关设置页面。
2. 单击“高级系统设置”，进入高级系统配置。
3. 在“高级”页签中单击“环境变量”，打开变量设置窗口。
4. 在“用户变量”中选择“Path”并单击“编辑”，配置当前用户的命令查找路径。
5. 单击“新建”，增加一个目录项。
6. 填入`rawheap_translator.exe`所在目录，例如`C:\OpenHarmony\toolchains`。
7. 单击“确定”保存并关闭相关窗口。
8. 重新打开命令提示符，执行以下命令，确认系统能找到工具并查看其用法：

   ```bat
   where rawheap_translator
   rawheap_translator.exe --help
   ```

### Linux 环境变量配置

1. 打开终端，执行以下命令，查看用户默认登录 Shell，以选择对应的配置文件。如果已手动切换 Shell，请按实际使用的 Shell 选择下面的步骤。

   ```bash
   echo "$SHELL"
   ```

2. 将以下示例中的`/path/to/toolchains`替换为工具所在的实际目录。使用 Bash 交互式终端时，将目录加入`~/.bashrc`并立即加载：

   ```bash
   printf '%s\n' 'export PATH="/path/to/toolchains:$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

   使用 Zsh 交互式终端时，改为更新`~/.zshrc`，并在 Zsh 中加载：

   ```bash
   printf '%s\n' 'export PATH="/path/to/toolchains:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

3. 执行以下命令，确认工具目录已生效，并查看当前版本支持的模式。重新打开同类交互式终端后，再检查一次命令是否可用。

   ```bash
   command -v rawheap_translator
   rawheap_translator --help
   ```

### macOS 环境变量配置

1. 打开终端，执行以下命令，查看用户默认登录Shell，以选择对应的配置文件。如果已手动切换Shell，请按实际使用的Shell选择下面的步骤。

   ```bash
   echo "$SHELL"
   ```

2. 将`/path/to/toolchains`替换为工具所在的实际目录。使用 Zsh 交互式终端时，更新`~/.zshrc`，并在 Zsh 中加载：

   ```bash
   printf '%s\n' 'export PATH="/path/to/toolchains:$PATH"' >> ~/.zshrc
   source ~/.zshrc
   ```

   使用 Bash 登录终端时，更新`~/.bash_profile`并立即加载：

   ```bash
   printf '%s\n' 'export PATH="/path/to/toolchains:$PATH"' >> ~/.bash_profile
   source ~/.bash_profile
   ```

3. 执行以下命令，确认工具目录已生效，并查看工具用法。重新打开同类交互式终端后，再检查一次命令是否可用。

   ```bash
   command -v rawheap_translator
   rawheap_translator --help
   ```

## 执行解析

### 解析命令

单文件模式下，开发者传入一份`.rawheap`文件，工具将其转换为`.heapsnapshot`文件：

```text
rawheap_translator <rawheap_file> [heapsnapshot_file] [--prune]
```

双文件混合模式下，开发者依次传入动态和静态运行时的配套文件，工具合并生成一个`.heapsnapshot`文件。使用前请确认帮助信息包含此模式，并检查前文的文件配对条件：

```text
rawheap_translator <dynamic_rawheap_file> <static_rawheap_file> [heapsnapshot_file] [--prune]
```

尖括号表示必选参数，方括号表示可选参数，执行命令时不输入这些括号。Windows命令提示符中使用`rawheap_translator.exe`。

`--prune`为可选开关，无需额外填写参数值。可将它放在输入文件路径之前，或放在所有文件路径之后，例如`rawheap_translator --prune input.rawheap output.heapsnapshot`与`rawheap_translator input.rawheap output.heapsnapshot --prune`的裁剪效果相同。

执行`rawheap_translator --help`（或`-h`）可查看用法说明，执行`rawheap_translator --version`（或`-v`）可查看工具版本。选项可放在任意参数位置，按从左到右的顺序处理；遇到帮助或版本选项时，工具立即输出对应信息并退出，不执行转换。

`--prune`的支持情况取决于所用工具版本。使用前请执行`rawheap_translator --help`，确认帮助信息包含`--prune`；若未包含，请按[获取工具与准备输入](#获取工具与准备输入)更新SDK配套的工具，再重新检查帮助信息。该选项用于转换阶段的节点裁剪，与[文件参考规格](#文件参考规格)中设备侧HeapDump的裁剪级别设置不同。

### 参数说明

| 参数 | 适用模式 | 必选 | 说明 |
| --- | --- | --- | --- |
| rawheap_file | 单文件 | 是 | 需要单独解析的`.rawheap`文件路径，可为 ArkTS-Dyn 或 ArkTS-Sta 侧的快照。输入可使用 OOM 时生成的快照，也可使用主动转储得到的快照。 |
| dynamic_rawheap_file | 双文件混合 | 是 | ArkTS-Dyn 侧快照路径，必须放在静态快照参数之前。 |
| static_rawheap_file | 双文件混合 | 是 | 双文件混合解析时的 ArkTS-Sta 侧快照路径。静态快照可通过单文件模式独立解析，无需配套的动态快照。 |
| heapsnapshot_file | 两种模式 | 否 | 输出文件路径。省略时，在当前工作目录生成`hprof_<时间戳>.heapsnapshot`，例如`hprof_2026-9-18-10-20-30.heapsnapshot`。时间戳使用命令执行时的本地时间，各字段不补零。显式指定时，若名称不以`.heapsnapshot`结尾，本页所述工具会在原名称后追加该后缀，例如`out.txt`会生成`out.txt.heapsnapshot`。输出目录必须存在且可写。 |
| --prune | 两种模式 | 否 | 可选开关，默认关闭。启用后，省略[裁剪范围](#裁剪范围)中列出的辅助节点及其引用边，以减小生成的`.heapsnapshot`文件体积。适用于大体积快照因内存占用过高而无法导入分析工具的场景。真实堆对象、合成根节点和根分组不会被裁剪，未被裁剪的节点之间的引用关系不受影响。 |

合成根节点和根分组是工具生成的辅助节点，用于组织快照中的GC Root引用，展示根引用层次。

路径中包含空格时，请用双引号包围整个路径，避免路径被解析为多个参数。保存位置以本次转换日志显示的路径为准。

`--prune`按节点用途决定裁剪范围，不按节点名称匹配。即使真实堆对象与基本类型值节点同名，也不会因此被裁剪。该选项只影响本次转换结果，不修改输入的`.rawheap`文件。若需要查看被裁剪的基本类型值，请使用未启用`--prune`时生成的快照。

### 裁剪范围

动态快照中，`--prune`会省略工具为表示下列值而生成的辅助节点，以及连接到这些节点的引用边：

| 值的范围 | 快照中的节点名称 |
| --- | --- |
| 整数 | `Int` |
| 浮点数 | `Double` |
| 布尔值 | `Boolean:false`、`Boolean:true` |
| 空值 | `Null` |
| 未定义值 | `Undefined` |
| 内部特殊标记 | `Exception`、`Illegal_Primitive` |

ArkTS-Sta静态快照的裁剪范围如下，适用于静态单文件解析和双文件混合解析：

| 裁剪对象 | 具体范围 |
| --- | --- |
| 基本类型值节点 | 为`boolean`、`byte`、`char`、`short`、`int`、`long`、`float`、`double`类型的字段或数组元素生成的值节点。 |
| 特殊标记值节点 | 为`hole`、`null`、`false`、`true`、`undefined`、`exception`及其他以十六进制表示的内部标记值生成的辅助节点。 |
| 数组元素包装节点 | 工具为上述基本类型数组的元素额外生成的`std.core.Boolean`、`std.core.Byte`、`std.core.Char`、`std.core.Short`、`std.core.Int`、`std.core.Long`、`std.core.Float`、`std.core.Double`包装节点及其值节点。 |

字符串、数组等真实堆对象不会因启用该选项而被裁剪。静态快照中真实存在的装箱对象也会保留；上表的数组元素包装节点仅指工具额外生成的辅助节点。

### 命令退出码

| 退出码 | 含义 |
| --- | --- |
| 0 | 转换成功，或已输出帮助、版本信息。查询帮助或版本时不会生成快照。 |
| 1 | 转换失败、输出文件名生成失败或输出文件无法保存。 |
| 2 | 参数无效或缺少必选参数，例如未知选项、未提供输入文件。 |

命令执行结束后，应立即读取退出码，因为后续命令可能改变该值。Windows命令提示符中可执行`echo %ERRORLEVEL%`；Linux和macOS终端中可执行`echo $?`。

## 解析示例与结果验证

### Windows 解析示例

打开命令提示符，进入 rawheap 文件所在目录，执行以下命令，在当前目录生成指定文件：

```bat
rawheap_translator.exe memleak-js-com.example.myapplication-7979-7979-20241215191332.rawheap myapplication-7979-7979.heapsnapshot
```

单独解析静态快照时，执行：

```bat
rawheap_translator.exe static.rawheap static.heapsnapshot
```

合并动态和静态运行时的配套快照时，执行：

```bat
rawheap_translator.exe dynamic.rawheap static.rawheap merged.heapsnapshot
```

需要减小输出文件体积时，可在上述三种调用中加入`--prune`。以下命令依次演示动态单文件、静态单文件和双文件混合解析，使用不同的输出文件名保留未裁剪结果：

```bat
rawheap_translator.exe memleak-js-com.example.myapplication-7979-7979-20241215191332.rawheap myapplication-7979-7979-pruned.heapsnapshot --prune
rawheap_translator.exe static.rawheap static-pruned.heapsnapshot --prune
rawheap_translator.exe dynamic.rawheap static.rawheap merged-pruned.heapsnapshot --prune
```

### Linux 和 macOS 解析示例

打开终端，进入 rawheap 文件所在目录，执行以下命令，在当前目录生成指定文件。两个平台使用相同的解析命令：

```bash
rawheap_translator memleak-js-com.example.myapplication-7979-7979-20241215191332.rawheap myapplication-7979-7979.heapsnapshot
```

单独解析静态快照时，执行：

```bash
rawheap_translator static.rawheap static.heapsnapshot
```

合并动态和静态运行时的配套快照时，执行：

```bash
rawheap_translator dynamic.rawheap static.rawheap merged.heapsnapshot
```

需要减小输出文件体积时，可在上述三种调用中加入`--prune`。以下命令依次演示动态单文件、静态单文件和双文件混合解析，使用不同的输出文件名保留未裁剪结果：

```bash
rawheap_translator memleak-js-com.example.myapplication-7979-7979-20241215191332.rawheap myapplication-7979-7979-pruned.heapsnapshot --prune
rawheap_translator static.rawheap static-pruned.heapsnapshot --prune
rawheap_translator dynamic.rawheap static.rawheap merged-pruned.heapsnapshot --prune
```

### 参考输出

以下是未启用`--prune`时，动态快照单文件转换的一组参考日志。实际日志内容、数量和保存路径会随工具版本、输入文件及运行目录变化：

```text
[INFO ] ParseVersion            current metadata version is 1.0.0
[INFO ] ParseTypeEnums          total JSType count 214
[INFO ] ParseTypeList           total metadata count 220
[INFO ] SetBitField             set BitField offset 8
[INFO ] SetBitField             set BindingSize offset 32
[INFO ] SetBitField             set Length offset 8
[INFO ] SetBitField             set Data offset 16
[INFO ] ReadVersion             current rawheap version is 1.0.0
[INFO ] RawHeap                 start to translate rawheap
[INFO ] ReadRootTable           root node count 6244
[INFO ] ReadStringTable         string table count 11208
[INFO ] ReadObjTable            section objects count 96432
[INFO ] Translate               success
[INFO ] Serialize               start to serialize
[INFO ] Translate               file save to /data/local/tmp/myapplication-7979-7979.heapsnapshot
```

启用`--prune`时，也应确认转换成功并记录输出路径。验证裁剪效果时，可按下文比较输出文件大小，不以是否出现专门的裁剪日志作为判断依据。

### 验证并查看结果

1. 检查本次日志，确认没有解析或保存错误，并记录工具报告的输出路径。双文件混合模式还需检查是否存在引用未解析等合并提示。
2. 确认对应`.heapsnapshot`文件已由本次命令生成或更新，且文件非空。Windows 可执行`dir myapplication-7979-7979.heapsnapshot`；Linux 和 macOS 可执行`ls -l myapplication-7979-7979.heapsnapshot`。静态快照单独解析示例应检查`static.heapsnapshot`，双文件示例应检查`merged.heapsnapshot`。
3. 参照DevEco Studio[Snapshot模板基本操作][snapshot-operations]中的“离线导入内存快照文件”小节导入文件，或使用Chrome开发者工具的内存面板导入文件。检查对象与引用关系。文件存在并不代表转换结果一定完整；若合并存在引用未解析提示，应重新核对文件配对和工具版本。

验证裁剪效果时，先按上述示例将同一份`.rawheap`文件分别转换为未裁剪和已裁剪的快照，再比较两个输出文件的字节数。Windows可执行`dir /-C myapplication-7979-7979.heapsnapshot myapplication-7979-7979-pruned.heapsnapshot`；Linux和macOS可执行`ls -l myapplication-7979-7979.heapsnapshot myapplication-7979-7979-pruned.heapsnapshot`。

单独解析静态快照时，应比较`static.heapsnapshot`与`static-pruned.heapsnapshot`；双文件混合解析时，应使用同一对配套的动态和静态快照，比较`merged.heapsnapshot`与`merged-pruned.heapsnapshot`。

使用`--prune`转换快照后，输出文件通常比未启用该选项时更小，具体缩小幅度取决于被裁剪的节点及其引用边。如果输入快照中没有可裁剪节点，两个输出文件的大小可能相同。裁剪后的快照不再显示被裁剪的节点及其引用边，仍可用于分析真实堆对象和其他未被裁剪的节点之间的引用关系。

## 文件参考规格

rawheap文件大小取决于快照中的对象、引用关系和字符串等内容。生成耗时还受设备性能、对象结构和运行状态影响，请以实际测量结果为准。如需在应用发生ArkTS内存OOM时获取快照，请按[获取并导出快照](#获取并导出快照)中的说明配置采集，再解析实际取得的`.rawheap`文件。

从API version 20开始，虚拟机支持两种规格的HeapDump。开发者可调用[hidebug.setJsRawHeapTrimLevel][set-rawheap-trim-level]接口，设置当前进程转储虚拟机原始堆快照的裁剪级别。设置`TRIM_LEVEL_2`时，请按生成设备所用系统的SDK配套要求选择支持该快照格式的工具，并参照接口说明中的工具兼容性要求；不支持该格式的工具可能转换失败。

> **注意：**
>
> 优先使用默认的`TRIM_LEVEL_1`。需要进一步减小设备侧快照体积时，再评估是否使用`TRIM_LEVEL_2`。根据[JsRawHeapTrimLevel][rawheap-trim-level]说明，`TRIM_LEVEL_2`的转储耗时可能超过6秒，触发APP_FREEZE（冻屏事件），导致应用被系统终止。该风险发生在设备侧转储阶段，与主机上的`--prune`转换无关。

从API version 22开始，`TRIM_LEVEL_1`规格新增对象属性名解析能力，便于在分析工具中按属性名查看对象的引用关系。在相同转储场景下，与API version 22之前的结果相比，生成的rawheap文件会变大，具体增长大小与对象属性名数量和字符串大小有关。

| 规格 | 特点 |
| --- | --- |
| `TRIM_LEVEL_1` | HeapDump 速度快，生成的 rawheap 文件大。此规格为默认裁剪级别；从 API version 20 开始，可通过[hidebug.setJsRawHeapTrimLevel][set-rawheap-trim-level]切换裁剪级别。 |
| `TRIM_LEVEL_2` | HeapDump耗时相对较长，可减小rawheap文件体积，具体缩小幅度取决于快照内容。使用前请评估上述冻屏风险。 |

下表给出不同堆大小下，rawheap文件大小、生成耗时及解析耗时的示例，供评估文件上报的性能和流量开销时参考。三个样例中，`TRIM_LEVEL_2`相对`TRIM_LEVEL_1`的文件体积分别缩小约40.2%、43.9%和47.8%。实际数据及缩小比例会随应用、设备和工具版本变化。

| 规格 | 堆大小（MB） | rawheap 文件（MB） | 生成耗时（s） | 解析耗时（s） |
| --- | --- | --- | --- | --- |
| TRIM_LEVEL_1 | 690 | 629 | 2.64 | 14 |
| TRIM_LEVEL_2 | 690 | 376 | 3.47 | 14 |
| TRIM_LEVEL_1 | 653 | 618 | 2.63 | 13 |
| TRIM_LEVEL_2 | 653 | 347 | 3.36 | 13 |
| TRIM_LEVEL_1 | 576 | 563 | 3.63 | 15 |
| TRIM_LEVEL_2 | 576 | 294 | 4.53 | 15 |

## 常见问题

### 工具版本不匹配

**问题现象**：rawheap_translator 提示 rawheap 文件的格式版本与所用工具不匹配。例如，下面的日志表示此次运行的工具不能解析格式版本为`2.0.0`的 rawheap 文件：

```text
[INFO ] ParseVersion            current metadata version is 1.0.0
[INFO ] ParseTypeEnums          total JSType count 214
[INFO ] ParseTypeList           total metadata count 220
[INFO ] SetBitField             set BitField offset 8
[INFO ] SetBitField             set BindingSize offset 32
[INFO ] SetBitField             set Length offset 8
[INFO ] SetBitField             set Data offset 16
[INFO ] ReadVersion             current rawheap version is 2.0.0
[ERROR] ParseRawheap            The rawheap file's version 2.0.0 is not matched the current rawheap translator, please use the newest version of the translator!
```

**原因与处理**：所用工具不支持输入文件的格式版本。请更换支持该格式的工具，优先使用与快照生成环境匹配的 SDK 版本。日志中的 rawheap 格式版本不应直接当作工具发布版本号。

### 文件无法打开

**问题现象**：转换时提示`open file failed`。以下日志表示工具在解析完成后无法打开输出文件：

```text
[INFO ] ParseVersion            current metadata version is 1.0.0
[INFO ] ParseTypeEnums          total JSType count 214
[INFO ] ParseTypeList           total metadata count 220
[INFO ] SetBitField             set BitField offset 8
[INFO ] SetBitField             set BindingSize offset 32
[INFO ] SetBitField             set Length offset 8
[INFO ] SetBitField             set Data offset 16
[INFO ] ReadVersion             current rawheap version is 1.0.0
[INFO ] RawHeap                 start to translate rawheap
[INFO ] ReadRootTable           root node count 6244
[INFO ] ReadStringTable         string table count 11208
[INFO ] ReadObjTable            section objects count 96432
[INFO ] Translate               success
[ERROR] Initialize              open file failed
```

**原因与处理**：检查输出路径是否正确、输出目录是否存在且可写，修改路径或权限后重试。

### 文件解析失败

**问题现象**：工具未生成预期的`.heapsnapshot`文件。例如，日志停留在读取对象表阶段：

```text
[INFO ] ParseVersion            current metadata version is 1.0.0
[INFO ] ParseTypeEnums          total JSType count 214
[INFO ] ParseTypeList           total metadata count 220
[INFO ] SetBitField             set BitField offset 8
[INFO ] SetBitField             set BindingSize offset 32
[INFO ] SetBitField             set Length offset 8
[INFO ] SetBitField             set Data offset 16
[INFO ] ReadVersion             current rawheap version is 1.0.0
[INFO ] RawHeap                 start to translate rawheap
[INFO ] ReadRootTable           root node count 6244
[INFO ] ReadStringTable         string table count 11208
[INFO ] ReadObjTable            section objects count 96432
```

**原因与处理**：工具版本过低可能导致转换失败。可使用[DevEco Studio 6.1.1 Release][deveco-studio]及以上版本配套的工具重试，并核对输入快照的格式版本。若升级后仍失败，请检查输入文件是否完整。

### 双文件混合模式不可用或合并结果异常

**问题现象**：执行`rawheap_translator --help`后未显示双文件用法，或双文件转换时出现引用未解析提示、合并结果缺失。

**原因与处理**：先确认所用工具版本支持双文件混合模式，再检查动态文件在前、静态文件在后的参数顺序，以及两份文件是否为配套快照。若出现引用未解析提示，或发现合并结果缺失，请核对输入文件的来源和完整性，必要时重新获取配套快照后再解析。

### 快照中对象的 distance 显示为横杠

**问题现象**：rawheap_translator已完成转换并生成`.heapsnapshot`文件，但将该文件导入内存分析工具后，部分对象到GC Root的距离（distance）显示为“-”。本条中转换已完成；“工具版本不匹配”则是因rawheap格式不兼容而转换失败。

**原因与处理**：该问题常见于设备系统升级后，仍使用旧版rawheap_translator工具转换该设备生成的`.rawheap`文件。设备系统版本与rawheap文件的格式版本是不同的版本信息。请将工具升级至最新版本，重新转换原始`.rawheap`文件，再导入新生成的`.heapsnapshot`文件，即可解决该问题。

[dump-js-rawheap]: ../reference/apis-performance-analysis-kit/js-apis-hidebug.md#hidebugdumpjsrawheapdata18

[hidumper]: ../dfx/hidumper.md#查询虚拟机堆内存

[snapshot-operations]: https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-snapshot-basic-operations

[resource-leak-events]: ../dfx/hiappevent-watcher-resourceleak-events.md

[resource-leak-arkts]: ../dfx/hiappevent-watcher-resourceleak-events-arkts.md

[hdc-recv]: ../dfx/hdc.md#接收远端设备文件至本地

[rawheap-trim-level]: ../reference/apis-performance-analysis-kit/js-apis-hidebug.md#jsrawheaptrimlevel20

[set-rawheap-trim-level]: ../reference/apis-performance-analysis-kit/js-apis-hidebug.md#hidebugsetjsrawheaptrimlevel20

[deveco-studio]: https://developer.huawei.com/consumer/cn/download/deveco-studio
