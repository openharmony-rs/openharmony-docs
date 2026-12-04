# InsightIntentCancellationSignal

```TypeScript
declare class InsightIntentCancellationSignal
```

Cancellation signal proxy rebuilt by the system in the implementer process and passed to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md). It is available only for intents that declare the cancellable capability; in the execution of such an intent, the cancellationSignal member reflects the cancellation state of the current execution, whether the cancellation originates from the caller (the [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md) passed through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal) of [insightIntentDriver.execute](arkts-ability-insightintentdriver-execute-f-sys.md)) or from the system (timeout and resource constraints). The implementer registers the cancellation listener in place within the execution entry: the closure captures the business context of the current execution, so there is no need to build a per-execution table on the executor instance.

- If the cancellation arrives before setOnCancelListener is registered, the listener is invoked immediately upon  
registration (an early cancellation is not lost).  
- The listener remains registered during the current execution and is unregistered by the framework when the execution  
converges.  
- The listener returns void. If the cleanup must be completed asynchronously, start a cleanup task within the listener  
and return the result through [insightIntentProvider.sendExecuteResult](arkts-ability-insightintentprovider-sendexecuteresult-f.md) (subject to the system grace period).

**Since:** 26.1.0

<!--Device-unnamed-declare class InsightIntentCancellationSignal--><!--Device-unnamed-declare class InsightIntentCancellationSignal-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## isCancelled

```TypeScript
isCancelled(): boolean
```

Checks whether the current execution has been cancelled. The flag is set by the system-side cancellation chain. Poll this method in synchronous loops where the listener cannot be delivered in time.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentCancellationSignal-isCancelled(): boolean--><!--Device-InsightIntentCancellationSignal-isCancelled(): boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Return value:**

| Type | Description |
| --- | --- |
| boolean | True if the current execution has been cancelled or a cancellation request has been received. |

## setOnCancelListener

```TypeScript
setOnCancelListener(listener: insightIntent.CancelListenerCallback): void
```

Registers a cancellation listener for the current execution. This should be done within the onExecuteXXX execution entry: the closure captures the business context of the current execution (order ID, task handle, etc.).

If the cancellation arrives before this call, the listener is invoked immediately upon registration. The listener remains registered until the execution converges.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void--><!--Device-InsightIntentCancellationSignal-setOnCancelListener(listener: insightIntent.CancelListenerCallback): void-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| listener | [insightIntent.CancelListenerCallback](arkts-ability-insightintent-cancellistenercallback-t.md) | Yes | Cancellation listener. **reason** is used for differentiated cleanup (for example, USER_CANCELLED rolls back unfinished work and SYSTEM releases occupied resources). |
