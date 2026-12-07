# mem-analyzer工具

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @Lutao98-->
<!--Designer: @ancimoon-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

## 简介

mem-analyzer工具是OpenHarmony资源泄漏日志抓取与分析的命令行工具，用于帮助开发者分析内存泄漏等问题。

整体包含两大类功能：
- **内存日志采集**：通过profiler子命令连接OpenHarmony设备（需安装[hdc](hdc.md)工具），实时抓取目标进程的内存数据。
- **内存日志分析**：根据输入文件类型，工具自动进行解析与分析，支持的日志类型包括ArkTS堆快照、native内存日志和跨语言内存日志。也支持用户手动选择工具内的分析模块进行分析。

**命令总览**

mem-analyzer工具的使用方式如下：

```bash
mem-analyzer [子命令] [参数] <文件/目标应用>
```

mem-analyzer工具的子命令及其功能如下：

| 子命令 | 别名 | 功能说明 |
| ---- | ---- | --------------------------------------------- |
| `profiler` | `prof` | 多维度采集10种内存数据，详见[使用profiler采集内存日志](mem-analyzer-profiler.md)。 |
| `jsleak` | `jl` | ArkTS堆快照分析，详见[使用jsleak分析ArkTS堆快照](mem-analyzer-jsleak.md)。 |
| `trace` | `tr` | native内存日志分析，详见[使用trace分析native内存日志](mem-analyzer-trace.md)。 |
| `tshandle` | `th` | 跨语言内存日志分析，详见[使用tshandle分析跨语言内存日志](mem-analyzer-tshandle.md)。 |

**全局参数**

全局参数及其功能如下：

| 参数 | 说明 |
|---|---|
| `-h, --help` | 显示帮助信息。 |
| `-d, --out-dir <DIR>` | 输出目录，默认`out`。 |
| `-o, --auto-open` | 处理完成后自动打开结果文件。 |
| `-v, --version` | 显示版本信息并退出。 |
| `--verbose` | 启用debug级日志（打印内部调试信息）。 |
| `--keep-temp` | 保留临时目录（中间产物）。 |
| `--debug` | 排障模式，等价于`--verbose --keep-temp`。 |

## 工具获取

**下载工具二进制包**

前往[mem-analyzer releases](https://gitcode.com/openharmony/developtools_profiler/releases)下载对应平台的二进制包：

| 平台 | 压缩包格式 |
|---|---|
| Windows x64 | `mem-analyzer-{version}-win64.zip` |
| macOS arm64 | `mem-analyzer-{version}-mac-arm64.zip` |
| macOS x64 | `mem-analyzer-{version}-mac-x64.zip` |
| Linux x64 | `mem-analyzer-{version}-linux.tar.gz` |

> **说明：**
>
> 每个发布版本的工具二进制包都提供了SHA-256校验和。下载后应该计算下载的工具二进制包的校验和，并确保它与发布信息中提供的校验和一致。

**解压与运行**

- **Windows**：解压后通过命令行运行`mem-analyzer.exe`。
- **Linux**：解压后通过命令行运行`mem-analyzer`。
- **macOS**：解压后需先移除隔离属性，详见[常见问题 - macOS运行](#macos上运行mem-analyzer时提示无法打开mem-analyzer)，然后通过命令行运行`mem-analyzer`。

## 使用示例

### 采集设备内存数据

以分析native内存为例，演示使用mem-analyzer工具抓取native内存日志并自动分析TOP函数与调用链，生成可视化的HTML分析报告：

![mem-analyzer工具使用示例](figures/mem_analyzer_htrace_nativeheap.gif)

**演示步骤说明**：

设备连接后，执行`mem-analyzer profiler -c nativeheap -o com.example.app`开始采集native内存数据（不指定`-t`时默认采集120秒）；操作目标应用复现内存问题后按`Ctrl+C`提前结束采集，工具会保存已采集的数据；指定`-o`时工具在采集结束后自动生成HTML分析报告并在浏览器打开，展示TOP函数与调用链。

示例命令如下：

```bash
# 采集nativeheap堆分配栈60秒，自动生成HTML报告并打开
mem-analyzer profiler -c nativeheap -t 60 -o com.example.app

# 采集ArkTS堆快照并分析，自动生成HTML报告并打开
mem-analyzer profiler -c snapshot -o com.example.app
```

各采集类型对设备API版本也有要求，环境要求与使用说明详见[使用profiler采集内存日志](mem-analyzer-profiler.md)。

### 分析本地日志文件

```bash
# 自动检测文件类型并分析（不指定子命令）
mem-analyzer native.htrace

# 自动检测并分析跨语言内存日志ZIP包（不指定子命令）
mem-analyzer handle_data.zip

# 自动检测并分析ArkTS堆快照（不指定子命令）
mem-analyzer snapshot.rawheap
```

工具支持在不指定子命令的情况下自动检测文件类型进行分析。例如，输入`.htrace`类型文件，自动使用`trace`子命令进行处理。详细支持的文件类型如下：

| 扩展名 | 对应子命令 | 说明 |
|---|---|---|
| `.htrace` | `trace` | [hiprofiler](hiprofiler.md)抓取或[profiler子命令](mem-analyzer-profiler.md)采集的原生调用栈htrace文件。 |
| `.zip` | `tshandle` | [hiprofiler](hiprofiler.md#抓取指定进程三合一维测日志)抓取或[profiler子命令](mem-analyzer-profiler.md)采集的跨语言内存日志ZIP包（即三合一维测日志），包含调用栈trace、堆快照rawheap、地址映射文件。 |
| `.rawheap` | `jsleak` | [hidumper](hidumper.md#查询虚拟机堆内存)的`--mem-jsheap`命令导出或[profiler子命令](mem-analyzer-profiler.md)采集的ArkTS堆快照rawheap文件。 |

**使用分析子命令**

工具还支持用户指定子命令和更丰富的控制参数进行分析。此时，工具不再检查扩展名，默认输入的文件为上述表中对应的类型。例如，使用`trace`时，默认输入的文件是htrace文件，即使其扩展名非`.htrace`。

```bash
# 分析nativeheap，生成HTML报告
mem-analyzer trace -c nativeheap -f html native.htrace

# 分析ArkTS堆快照，自动打开报告
mem-analyzer jsleak -o snapshot.rawheap

# 分析跨语言内存日志ZIP包
mem-analyzer tshandle handle_data.zip
```

各分析子命令的详细参数和使用说明见对应文档：
- [使用jsleak分析ArkTS堆快照](mem-analyzer-jsleak.md)
- [使用trace分析native内存日志](mem-analyzer-trace.md)
- [使用tshandle分析跨语言内存日志](mem-analyzer-tshandle.md)

**输出目录结构**

输出目录默认为`out`（可用`-d`指定），分析结果嵌套在`out/<输入文件名>/`下，文件名与输入文件相同（仅扩展名变化）：

```bash
out/
├── native/                # 目录名 = 输入文件名
│   ├── native.html        # 分析HTML报告
│   └── native.json        # 或JSON数据
├── snapshot/
    └── snapshot.html
└── handle_data/
    └── handle_data.html
```

## 常见问题

### macOS上运行mem-analyzer时提示无法打开mem-analyzer

**问题现象**

在macOS上运行mem-analyzer工具时，提示`无法打开mem-analyzer`。

**可能原因**

受限于macOS权限管理，从网络下载的二进制文件带有隔离属性，无法直接运行。

**解决措施**

移除二进制文件的隔离属性，在工具所在目录执行如下命令：

```bash
# 解压到任意目录，例如 ~/Documents/mem-analyzer/
cd ~/Documents/mem-analyzer/
# 递归移除隔离属性
xattr -rd com.apple.quarantine ./
```

> **说明：**
>
> 针对单个二进制的授权是永久的；每次重新下载后需重新执行此命令。

### macOS上运行mem-analyzer时提示htrace文件解析失败

**问题现象**

工具使用过程中出现`Error: trace file parse fail: trace_streamer conversion failed with code: 127`错误。

**可能原因**

macOS版本过低，无法直接运行工具内置的二进制，需要安装Rosetta转译层适配。

**解决措施**

执行如下命令安装Rosetta后重新运行工具：

```bash
# 安装转译层
softwareupdate --install-rosetta
```
