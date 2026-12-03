# CancelListenerCallback

```TypeScript
type CancelListenerCallback = (reason: CancelReason) => void
```

定义意图执行的取消监听器回调，通过[setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener)注册。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-insightIntent-type CancelListenerCallback = (reason: CancelReason) => void--><!--Device-insightIntent-type CancelListenerCallback = (reason: CancelReason) => void-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| reason | [CancelReason](arkts-ability-insightintent-cancelreason-e.md) | 是 | 取消执行的原因，用于差异化清理（如USER_CANCELLED回滚未完成的工作、SYSTEM释放占用的资源）。 |
