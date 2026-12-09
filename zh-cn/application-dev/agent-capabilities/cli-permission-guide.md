# 申请CLI访问权限

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

CLI命令通过系统权限机制进行访问管控，开发者在使用CLI前需了解所需权限并完成权限申请与配置。

## 权限说明与配置

CLI的权限要求与调用方式及执行的命令相关，开发者需根据实际使用场景申请对应权限：

| 调用场景 | 所需权限 | 说明 |
| -------- | -------- | -------- |
| 通过cliManager接口执行命令 | ohos.permission.EXEC_PUBLIC_CLI_TOOL | 从API版本26.0.1开始，三方应用可申请该权限并通过接口执行CLI命令。 |
| 通过cliManager接口查询工具 | ohos.permission.QUERY_PUBLIC_CLI_TOOL | 从API版本26.1.0开始支持，仅可查询public工具。 |
| 应用内通过fork+execvp直接调用ohos-aa工具 | ohos.permission.CUSTOM_SANDBOX | 权限级别为system_basic，授权方式为系统授权（system_grant），允许应用自定义沙箱。 |
| 执行具体CLI命令 | 以各命令的权限要求为准 | 各命令权限要求不同，如字体管理命令需申请ohos.permission.UPDATE_FONT、窗口管理命令需申请ohos.permission.CONTROL_DEVICE，详见对应命令文档。 |

下面以应用内通过fork+execvp调用ohos-aa工具为例，说明权限的声明与配置方法：

1. 在应用工程的[module.json5配置文件](../quick-start/module-configuration-file.md#配置文件示例)的`requestPermissions`字段中声明`ohos.permission.CUSTOM_SANDBOX`权限，详见[向应用申请权限](../security/AccessToken/determine-application-mode.md)。

    ```json5
    {
      "module": {
        "name": "entry",
        "type": "entry",
        "deviceTypes": [
          "2in1"
        ],
        "abilities": [
          {
            "name": "EntryAbility",
            "srcEntry": "./ets/entryability/EntryAbility.ets",
            "exported": true
          }
        ],
        "requestPermissions": [
          {
            "name": "ohos.permission.CUSTOM_SANDBOX"
          }
        ]
      }
    }
    ```

2. 安装应用后执行CLI命令，若返回权限校验失败错误码，需检查权限是否正确声明。


## 常见配置问题

### 应用内调用CLI报权限错误

**可能原因**：未按调用方式申请对应权限，如通过cliManager接口调用时未申请`ohos.permission.EXEC_PUBLIC_CLI_TOOL`权限，或应用内直接调用ohos-aa工具时未申请`ohos.permission.CUSTOM_SANDBOX`权限。

**处理步骤**：按"权限说明与配置"中的场景对照确认所需权限，并在module.json5的`requestPermissions`中添加对应权限声明。

### 设备类型不匹配

**可能原因**：应用的`deviceTypes`未包含`2in1`，导致应用无法在PC/2in1设备上安装运行。

**处理步骤**：在module.json5中将`deviceTypes`配置为包含`2in1`。