# CancelReason

```TypeScript
enum CancelReason
```

意图执行取消原因的枚举。由调用方与实现方两侧共享：实现方通过[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)执行入口传入的取消信号的取消监听器接收该原因。

**起始版本：** 26.1.0

<!--Device-insightIntent-enum CancelReason--><!--Device-insightIntent-enum CancelReason-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## SYSTEM

```TypeScript
SYSTEM = 1
```

系统取消执行，例如由于超时、资源或策略约束。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-CancelReason-SYSTEM = 1--><!--Device-CancelReason-SYSTEM = 1-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## USER_CANCELLED

```TypeScript
USER_CANCELLED = 0
```

执行由用户取消，例如用户在系统入口UI上取消，或经调用方（如智能助手）代表用户取消。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-CancelReason-USER_CANCELLED = 0--><!--Device-CancelReason-USER_CANCELLED = 0-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
