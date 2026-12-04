# enterKioskModeWithExitPolicy

## 导入模块

```TypeScript
import { kioskManager } from '@kit.AbilityKit';
```

## enterKioskModeWithExitPolicy

```TypeScript
function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>
```

进入Kiosk模式并指定退出策略。使用Promise异步回调。当exitPolicy为DEFAULT时，进入Kiosk模式的行为与enterKioskMode一致。当exitPolicy为CALLER_ONLY时，仅调用方进程退出时才退出Kiosk模式。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-kioskManager-function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>--><!--Device-kioskManager-function enterKioskModeWithExitPolicy(context: UIAbilityContext, exitPolicy: KioskExitPolicy): Promise<void>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [UIAbilityContext](arkts-ability-uiabilitycontext-c.md) | 是 | 需要进入kiosk模式的UIAbility的上下文。 |
| exitPolicy | [KioskExitPolicy](arkts-ability-kioskmanager-kioskexitpolicy-e.md) | 是 | Kiosk模式的退出策略。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 无返回结果的Promise对象。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1. The hardware does not support the capability. <br>2. The chip does not support the capability. <br>3. A dependent service feature is not supported. |
| [16000050](../errorcode-ability.md#16000050-内部错误) | Failed to connect to the system service. |
| [16000110](../errorcode-ability.md#16000110-当前应用不在kiosk模式的列表内) | The current application is not in Kiosk app list and cannot enter Kiosk mode. |
| [16000111](../errorcode-ability.md#16000111-已经有应用进入了kiosk模式) | The system is already in Kiosk mode and cannot enter Kiosk mode again. |
