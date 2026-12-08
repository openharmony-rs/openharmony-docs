# 字体管理命令（ohos-fontManager）

<!--Kit: Localization Kit-->
<!--Subsystem: Global-->
<!--Owner: @OningO-->
<!--Designer: @buda_wy-->
<!--Tester: @lpw_work-->
<!--Adviser: @ningningW-->

## 简介

ohos-fontManager是OpenHarmony提供的字体管理CLI（Command Line Interface，命令行界面）工具，支持在当前登录用户下安装和卸载系统字体。该工具仅支持用户级系统字体，不支持应用级或会话级作用域字体管理、数据迁移和字体观察者注册。命令执行结果以JSON格式输出，安装路径为`/system/bin/cli_tool/executable/ohos-fontManager`。

## 环境要求

- **设备限制**：仅支持在PC/2in1和Tablet设备上使用。
- **权限要求**：调用方需具备ohos.permission.UPDATE_FONT权限。该权限的权限级别为system_basic，授权方式为system_grant。
- **系统服务**：需要font_manager_server服务（SA ID：66262）正常运行。该服务按需启动，首次调用时可能需要等待服务加载完成。

## 安装字体命令（install）

### 命令格式

```bash
ohos-fontManager install --font-path <path>
```

命令执行成功后，字体将安装到当前登录用户的系统字体目录。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。
- **字体文件约束**：字体文件必须存在且可读，支持`.ttf`、`.otf`等格式；字体文件路径长度不能超过4096个字符。
- **数量约束**：每个用户可安装的字体数量存在上限，默认最多200个。
- **重复约束**：字体全名不能与已安装字体重复。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --font-path | string | 是 | 待安装字体文件的绝对路径或相对路径。 |
| --help | flag | 否 | 显示install子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少`--font-path`参数，或参数值为空。 | 按命令格式传入字体文件路径。 |
| ERR_ARG_INVALID | 参数值无效，例如路径长度超过4096个字符。 | 检查参数格式和长度。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请ohos.permission.UPDATE_FONT权限。 |
| ERR_RESOURCE_NOT_FOUND | 字体文件不存在或不可读。 | 检查字体文件路径是否正确，以及文件是否可读。 |
| ERR_FM_FILE_VERIFY_FAIL | 字体文件格式不支持或字体校验失败。 | 使用有效的字体文件。 |
| ERR_FM_COPY_FAIL | 字体文件拷贝失败。 | 检查存储空间和字体目录的写权限。 |
| ERR_RESOURCE_EXISTS | 字体已安装。 | 先执行uninstall命令卸载字体，或更换字体文件。 |
| ERR_FM_MAX_COUNT | 已安装字体数量达到上限。 | 卸载不用的字体后重试。 |
| ERR_FM_INSTALL_FAIL | 字体服务异常，安装失败。 | 检查font_manager_server服务状态后重试。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 检查font_manager_server服务是否正常运行。 |

### 示例代码

- 安装指定路径的字体：

    ```bash
    ohos-fontManager install --font-path /data/local/tmp/custom.ttf
    ```

- 安装成功输出示例：

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "message": "Font installed successfully",
        "fontPath": "/data/local/tmp/custom.ttf"
      }
    }
    ```

- 安装失败输出示例：

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_RESOURCE_NOT_FOUND",
      "errMsg": "The font does not exist.",
      "suggestion": "Verify the font file path is correct and the file is readable"
    }
    ```

## 卸载字体命令（uninstall）

### 命令格式

```bash
ohos-fontManager uninstall --font-name <name>
```

命令执行成功后，指定名称的字体将从当前登录用户的系统字体目录中卸载。

### 约束限制

- **设备与权限要求**：详见[环境要求](#环境要求)。
- **字体名称约束**：字体名称必须与安装时注册的字体全名一致，不能传入文件路径；字体名称长度不能超过256个字符。
- **范围约束**：仅支持卸载用户级系统字体，不支持应用级或会话级作用域字体。

### 参数说明

| 参数 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| --font-name | string | 是 | 待卸载字体的名称，必须与安装时的字体全名一致。 |
| --help | flag | 否 | 显示uninstall子命令的帮助信息。 |

### 错误码

命令执行失败时，JSON输出中的`errCode`字段返回以下错误码：

| 错误码 | 说明 | 处理建议 |
| -------- | -------- | -------- |
| ERR_ARG_MISSING | 缺少`--font-name`参数，或参数值为空。 | 按命令格式传入字体名称。 |
| ERR_ARG_INVALID | 参数值无效，例如字体名称长度超过256个字符。 | 检查参数格式和长度。 |
| ERR_PERMISSION_DENIED | 权限不足。 | 申请ohos.permission.UPDATE_FONT权限。 |
| ERR_RESOURCE_NOT_FOUND | 指定名称的字体未安装。 | 检查字体名称是否正确，以及字体是否已安装。 |
| ERR_FM_REMOVE_FAIL | 字体文件删除失败。 | 检查字体目录的文件权限后重试。 |
| ERR_FM_UNINSTALL_FAIL | 字体服务异常，卸载失败。 | 检查font_manager_server服务状态后重试。 |
| ERR_INTERNAL_ERROR | 内部错误。 | 检查font_manager_server服务是否正常运行。 |

### 示例代码

- 卸载指定名称的字体：

    ```bash
    ohos-fontManager uninstall --font-name CustomFont
    ```

- 卸载成功输出示例：

    ```json
    {
      "type": "result",
      "status": "success",
      "data": {
        "message": "Font uninstalled successfully",
        "fontName": "CustomFont"
      }
    }
    ```

- 卸载失败输出示例：

    ```json
    {
      "type": "result",
      "status": "failed",
      "errCode": "ERR_RESOURCE_NOT_FOUND",
      "errMsg": "The font file does not exist.",
      "suggestion": "Verify the font name is correct and the font is installed"
    }
    ```

字体管理业务错误码的详细说明请参见[字体管理错误码](../reference/apis-localization-kit/errorcode-font-manager.md)。