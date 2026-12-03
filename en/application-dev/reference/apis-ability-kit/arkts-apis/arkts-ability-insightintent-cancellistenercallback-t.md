# CancelListenerCallback

```TypeScript
type CancelListenerCallback = (reason: CancelReason) => void
```

Defines the cancellation listener callback for intent execution. It is registered through [setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener).

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-insightIntent-type CancelListenerCallback = (reason: CancelReason) => void--><!--Device-insightIntent-type CancelListenerCallback = (reason: CancelReason) => void-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| reason | [CancelReason](arkts-ability-insightintent-cancelreason-e.md) | Yes | Reason for cancelling the execution, used for differentiated cleanup (for example, USER_CANCELLED rolls back unfinished work and SYSTEM releases occupied resources). |
