# LaunchServiceConnectCallback

<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @jsjzju-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

定义连接LaunchService时的回调接口。作为[connectService](js-apis-app-ability-launchServiceManager.md#launchservicemanagerconnectservice)接口的callback参数，用于连接成功时接收IPC通信的IRemoteObject实例、连接失败时感知错误码、断连时接收事件。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

## 导入模块

```ts
import { launchServiceManager } from '@kit.AbilityKit';
```

## onConnect

onConnect(descriptor: LaunchServiceDescriptor, remote: rpc.IRemoteObject): void

在建立连接时调用。通过remote参数获取的IRemoteObject实例可用于与LaunchService进程进行IPC通信。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| descriptor | [LaunchServiceDescriptor](js-apis-app-ability-launchServiceDescriptor.md) | 是 | 连接的LaunchService的描述符。 |
| remote | [rpc.IRemoteObject](../apis-ipc-kit/js-apis-rpc.md#iremoteobject) | 是 | 用于与LaunchService通信的IRemoteObject实例。 |

## onDisconnect

onDisconnect(descriptor: LaunchServiceDescriptor): void

当连接中断时调用。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| descriptor | [LaunchServiceDescriptor](js-apis-app-ability-launchServiceDescriptor.md) | 是 | 断开连接的LaunchService的描述符。 |

## onFailed

ArkTS-Dyn: onFailed(code: number): void

ArkTS-Sta: onFailed(code: int): void

当连接失败时调用。

**模型约束**：此接口仅可在Stage模型下使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| code | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是 | 连接失败时返回的错误码。<br>以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。<br>16000211 - The specified service is not found.<br>16000213 - The specified service is disabled.<br>16000219 - Connection to the specified service timed out.<br>16000050 - System service connection failed.<br>取值限定为整数。 |
