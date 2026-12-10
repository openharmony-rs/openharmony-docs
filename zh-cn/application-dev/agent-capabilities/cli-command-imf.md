# 输入法框架命令（ohos-imf）
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->

## 简介

ohos-imf是OpenHarmony提供的输入法框架CLI（Command Line Interface，命令行界面）工具，用于文本交互，可向绑定输入法的焦点编辑框插入文本。该工具执行结果输出为JSON格式，并提供详细的错误码、错误原因和解决建议。ohos-imf的安装路径为`/system/bin/cli_tool/executable/ohos-imf`。

## help

查看帮助信息和所有子命令。

```bash
ohos-imf --help
```

## insert

向绑定输入法的焦点编辑框插入文本。

### 约束限制

- 需要权限：[ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device)。
- 设备限制：仅支持在PC设备上使用insert命令。
- 前置依赖：编辑框与输入法应用已绑定，且编辑框处于获焦状态。
- 文本大小限制：插入的文本最大为512字节。

### 命令格式

```bash
ohos-imf insert [options]
```

> **说明：**
>
> options不填时，调用此命令会报ERR_ARG_MISSING错误码。

### 参数说明

| 参数名 | 说明 |
|------|------|
| `--text <text>` | 必选，待插入到焦点编辑框的文本内容，文本大小最大为512字节。<br>不可与`--help`同时使用。 |
| `--help` | 可选，查看帮助信息。<br>不可与`--text <text>`同时使用。 |

### 错误码

| 错误码 | 说明 | 处理建议 |
|--------|------|------|
| ERR_CMD_INVALID | 未知命令。 | 检查命令名称是否正确，使用`ohos-imf --help`查看支持的子命令。 |
| ERR_ARG_COUNT_MISMATCH | 参数数量不匹配。 | 检查参数数量是否符合参数说明。 |
| ERR_ARG_MISSING | 缺少必需参数。 | 提供`--text`参数，如`--text "hello world"`。 |
| ERR_ARG_OUT_OF_RANGE | 参数值超出范围。 | 检查文本大小是否超过512字节，减小文本长度后重试。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 检查是否配置[ohos.permission.CONTROL_DEVICE](../security/AccessToken/restricted-permissions.md#ohospermissioncontrol_device)权限。 |
| ERR_NO_EDIT_BOX_BOUND_TO_IME_APP | 不存在与输入法应用绑定的编辑框。 | 确保编辑框已获焦并与输入法应用绑定后重试。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 请重试。 |

### 示例代码

**命令示例：**

```bash
# 向焦点编辑框中插入文本"hello world"
ohos-imf insert --text "hello world"

# 查看insert命令帮助
ohos-imf insert --help
```

**输出示例：**

```json
{
    "type": "result",
    "status": "success",
    "data": {}
}
```
