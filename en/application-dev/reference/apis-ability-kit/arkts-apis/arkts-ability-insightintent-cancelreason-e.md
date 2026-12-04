# CancelReason

```TypeScript
enum CancelReason
```

Enumerates the reasons for intent execution cancellation. The reasons are shared by both the caller and the implementer: the implementer receives the reason through the cancellation listener of the cancellation signal passed to the [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) execution entry.

**Since:** 26.1.0

<!--Device-insightIntent-enum CancelReason--><!--Device-insightIntent-enum CancelReason-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## SYSTEM

```TypeScript
SYSTEM = 1
```

The execution is cancelled by the system, for example, due to a timeout, resource, or policy constraint.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-CancelReason-SYSTEM = 1--><!--Device-CancelReason-SYSTEM = 1-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## USER_CANCELLED

```TypeScript
USER_CANCELLED = 0
```

The execution is cancelled by the user, for example, when the user cancels it on the system entry UI, or when the caller (such as an intelligent assistant) cancels it on behalf of the user.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-CancelReason-USER_CANCELLED = 0--><!--Device-CancelReason-USER_CANCELLED = 0-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
