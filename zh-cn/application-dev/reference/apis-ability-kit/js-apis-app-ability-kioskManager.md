# @ohos.app.ability.kioskManager (Kiosk模式管理)
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @zhu-feimo-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

KioskManager模块提供Kiosk模式管理能力，包括系统进入/退出Kiosk模式操作。

Kiosk模式是一种特殊的设备锁定模式，可以确保设备界面只服务于特定的交互场景。在这种模式下，用户只能使用特定的应用。例如，在银行ATM机上，用户只能通过ATM软件进行操作，而不能退出该软件或切换到其他应用。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
> - 本模块首批接口从API version 20开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
> - 本模块接口仅可在Stage模型下使用。
> - 本模块接口仅适用于通过[applicationManager.setAllowedKioskApps](../apis-mdm-kit/js-apis-enterprise-applicationManager.md#applicationmanagersetallowedkioskapps20)配置的支持Kiosk模式的应用。

## 导入模块

```ts
import { kioskManager } from '@kit.AbilityKit';
```

## kioskManager.enterKioskMode

enterKioskMode(context: UIAbilityContext): Promise&lt;void&gt;

调用此接口进入Kiosk模式，采用Promise异步回调方式。若触发进入Kiosk模式的应用进程被终止，系统将自动退出该模式。

**系统能力**： SystemCapability.Ability.AbilityRuntime.Core

**设备行为差异**：该接口仅在Phone、PC/2in1和Tablet设备中可正常调用，在其他设备中返回801错误码。

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| context | [UIAbilityContext](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | 是 | 需要进入Kiosk模式的UIAbility的上下文，用于指定执行进入Kiosk模式的Ability实例。 |

**返回值：**

| 类型 | 说明 |
|------|------|
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
|---------|---------|
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported.|
| 16000050 | Failed to connect to the system service. |
| 16000110 | The current application is not in Kiosk app list and cannot enter Kiosk mode. |
| 16000111 | The system is already in Kiosk mode and cannot enter Kiosk mode again. |
| 16000113 | Current ability is not in foreground. <br>适用版本：20-26.0.0 |

**示例**：

ArkTS-Dyn示例：

```ts
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('enterKioskMode').margin({ top: 30 })
        .onClick(() => {
          kioskManager.enterKioskMode(this.uiAbilityContext)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'enterKioskMode success');
            })
            .catch((error: BusinessError) => {
              hilog.error(0x0000, 'testTag', '%{public}s', `enterKioskMode failed. Code: ${error.code}, message: ${error.message}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { Entry, Component, Column, Button } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('enterKioskMode').margin({ top: 30 })
        .onClick(() => {
          let context: common.UIAbilityContext = this.uiAbilityContext as common.UIAbilityContext;
          kioskManager.enterKioskMode(context)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'enterKioskMode success');
            })
            .catch((err: Error) => {
              let error = err as BusinessError;
              hilog.error(0x0000, 'testTag', '%{public}s', `enterKioskMode failed:${JSON.stringify(error)}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

## kioskManager.enterKioskModeWithExitPolicy

enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise&lt;void&gt;

进入Kiosk模式并指定退出策略。使用Promise异步回调。

当exitPolicy为[DEFAULT](#kioskexitpolicy)时，行为与[enterKioskMode](#kioskmanagerenterkioskmode)一致，即任一触发进入Kiosk模式的应用进程被终止时系统将自动退出该模式。

当exitPolicy为[CALLER_ONLY](#kioskexitpolicy)时，仅当调用方进程（记录的pid）退出或崩溃时才退出Kiosk模式，同应用的其他进程退出不触发退出。

**系统能力**： SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**设备行为差异**：该接口仅在Phone、PC/2in1和Tablet设备中可正常调用，在其他设备中返回801错误码。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| context | [UIAbilityContext](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | 是 | 需要进入Kiosk模式的UIAbility的上下文，用于指定执行进入Kiosk模式的Ability实例。 |
| exitPolicy | [KioskExitPolicy](#kioskexitpolicy) | 是 | Kiosk模式的退出策略。 |

**返回值：**

| 类型 | 说明 |
|------|------|
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
|---------|---------|
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported.|
| 16000050 | Failed to connect to the system service. |
| 16000110 | The current application is not in Kiosk app list and cannot enter Kiosk mode. |
| 16000111 | The system is already in Kiosk mode and cannot enter Kiosk mode again. |

**示例**：

ArkTS-Dyn示例：

```ts
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('enterKioskModeWithExitPolicy').margin({ top: 30 })
        .onClick(() => {
          kioskManager.enterKioskModeWithExitPolicy(this.uiAbilityContext, kioskManager.KioskExitPolicy.CALLER_ONLY)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'enterKioskModeWithExitPolicy success');
            })
            .catch((error: BusinessError) => {
              hilog.error(0x0000, 'testTag', '%{public}s', `enterKioskModeWithExitPolicy failed. Code: ${error.code}, message: ${error.message}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { Entry, Component, Column, Button } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('enterKioskModeWithExitPolicy').margin({ top: 30 })
        .onClick(() => {
          let context: common.UIAbilityContext = this.uiAbilityContext as common.UIAbilityContext;
          kioskManager.enterKioskModeWithExitPolicy(context, kioskManager.KioskExitPolicy.CALLER_ONLY)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'enterKioskModeWithExitPolicy success');
            })
            .catch((err: Error) => {
              let error = err as BusinessError;
              hilog.error(0x0000, 'testTag', '%{public}s', `enterKioskModeWithExitPolicy failed:${JSON.stringify(error)}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

## kioskManager.exitKioskMode

exitKioskMode(context: UIAbilityContext): Promise&lt;void&gt;

退出Kiosk模式。使用Promise异步回调。

该接口仅对已进入Kiosk模式的应用生效。

**系统能力**： SystemCapability.Ability.AbilityRuntime.Core

**设备行为差异**：该接口仅在Phone、PC/2in1和Tablet设备中可正常调用，在其他设备中返回801错误码。

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数**：

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| context | [UIAbilityContext](../apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | 是 | 需要退出Kiosk模式的UIAbility的上下文，用于指定执行退出Kiosk模式的Ability实例。 |

**返回值：**

| 类型 | 说明 |
|------|------|
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码**：

以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
|---------|---------|
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability; 2. The chip does not support the capability; 3. A dependent service feature is not supported.|
| 16000050 | Failed to connect to the system service. |
| 16000110 | The current application is not in Kiosk app list and cannot enter Kiosk mode. |
| 16000112 | The current application is not in Kiosk mode and cannot exit Kiosk mode. |

**示例**：

ArkTS-Dyn示例：

```ts
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('exitKioskMode').margin({ top: 10 })
        .onClick(() => {
          kioskManager.exitKioskMode(this.uiAbilityContext)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'exitKioskMode success');
            })
            .catch((error: BusinessError) => {
              hilog.error(0x0000, 'testTag', '%{public}s', `exitKioskMode failed. Code: ${error.code}, message: ${error.message}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

ArkTS-Sta示例：

```ts
'use static'
import { common, kioskManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { Entry, Component, Column, Button } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  private uiAbilityContext: common.UIAbilityContext | undefined =
    this.getUIContext().getHostContext() as common.UIAbilityContext;

  build() {
    Column() {
      Button('exitKioskMode').margin({ top: 10 })
        .onClick(() => {
          let context: common.UIAbilityContext = this.uiAbilityContext as common.UIAbilityContext;
          kioskManager.exitKioskMode(context)
            .then(() => {
              hilog.info(0x0000, 'testTag', '%{public}s', 'exitKioskMode success');
            })
            .catch((err: Error) => {
              let error = err as BusinessError;
              hilog.error(0x0000, 'testTag', '%{public}s', `exitKioskMode failed:${JSON.stringify(error)}`);
            });
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

## KioskExitPolicy

定义Kiosk模式的退出策略。

**系统能力**： SystemCapability.Ability.AbilityRuntime.Core

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

**ArkTS-Dyn起始版本：** 26.1.0

**ArkTS-Sta起始版本：** 26.1.0

| 名称 | 值 | 说明 |
|------|----|------|
| DEFAULT | 0 | 默认退出策略。同bundleName的任一进程退出时退出Kiosk模式，与[enterKioskMode](#kioskmanagerenterkioskmode)的行为一致。 |
| CALLER_ONLY | 1 | 仅调用方退出策略。仅当调用方进程（记录的pid）退出或崩溃时才退出Kiosk模式，同应用的其他进程退出不触发退出。 |

## KioskStatus

type KioskStatus = _KioskStatus

Kiosk状态信息，包括系统是否处于Kiosk模式以及该模式下的应用信息。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 类型 | 说明 |
| --- | --- |
| [_KioskStatus](js-apis-application-KioskStatus.md#kioskstatus) | 表示Kiosk状态信息，包括系统是否处于Kiosk模式以及该模式下的应用信息。 |
