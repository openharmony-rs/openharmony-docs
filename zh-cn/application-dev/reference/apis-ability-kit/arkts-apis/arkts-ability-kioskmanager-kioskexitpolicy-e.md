# KioskExitPolicy

```TypeScript
export enum KioskExitPolicy
```

定义Kiosk模式的退出策略。

**起始版本：** 26.1.0

<!--Device-kioskManager-export enum KioskExitPolicy--><!--Device-kioskManager-export enum KioskExitPolicy-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## CALLER_ONLY

```TypeScript
CALLER_ONLY = 1
```

仅调用方退出策略。仅当调用方进程（记录的pid）退出或崩溃时才退出Kiosk模式，同应用的其他进程退出不触发退出。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-KioskExitPolicy-CALLER_ONLY = 1--><!--Device-KioskExitPolicy-CALLER_ONLY = 1-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## DEFAULT

```TypeScript
DEFAULT = 0
```

默认退出策略。同bundleName的任一进程退出时退出Kiosk模式，与enterKioskMode的行为一致。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-KioskExitPolicy-DEFAULT = 0--><!--Device-KioskExitPolicy-DEFAULT = 0-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
