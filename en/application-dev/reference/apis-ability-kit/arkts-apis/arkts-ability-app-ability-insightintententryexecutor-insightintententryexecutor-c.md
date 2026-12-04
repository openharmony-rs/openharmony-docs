# InsightIntentEntryExecutor

```TypeScript
declare class InsightIntentEntryExecutor<T>
```

The class of insight intent entry executor.

**Since:** 20

<!--Device-unnamed-declare class InsightIntentEntryExecutor<T>--><!--Device-unnamed-declare class InsightIntentEntryExecutor<T>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentEntryExecutor } from '@kit.AbilityKit';
```

## onExecute

```TypeScript
onExecute(): Promise<insightIntent.IntentResult<T>>
```

Called when insight intent execute.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-InsightIntentEntryExecutor-onExecute(): Promise<insightIntent.IntentResult<T>>--><!--Device-InsightIntentEntryExecutor-onExecute(): Promise<insightIntent.IntentResult<T>>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.AbilityCore

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[insightIntent.IntentResult](arkts-ability-insightintent-intentresult-i.md)&lt;T&gt;&gt; | The result of insight intent execution, support promise. |

## onExecute

```TypeScript
onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>
```

Called when the AI entry triggers intent execution. The system starts the bound Ability component, triggers this callback, and carries a per-execution context. Subclasses should override this overload to receive cancellation notifications (caller/user/timeout/system). A cancellation listener should be registered through the context within this execution entry (the closure captures the business context of the current execution).

executionContext is a per-execution context rebuilt by the system in the implementer process. It is injected only when the intent declares the cancellable capability (the **cancellable** field of [EntryIntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-entryintentdecoratorinfo-i.md)): declaring the capability brings the intent into the cancellation chain, and its cancellationSignal member reflects the cancellation state of the current execution, whether the cancellation originates from the caller (the [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md) passed through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal) of [insightIntentDriver.execute](arkts-ability-insightintentdriver-execute-f-sys.md)) or from the system (timeout and system-side cancellation still trigger the listener). Future per-execution capabilities (undo, progress reporting, long-running task control, etc.) will be added as new members of the context, keeping this signature stable.

Subclasses that do not override this overload fall back to the default implementation of [onExecute](#onexecute) (the parameterless version); existing code is unaffected and simply does not perceive cancellation. Intents that do not declare the cancellable capability do not inject a context, and the parameterless [onExecute](#onexecute) entry is invoked directly.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-InsightIntentEntryExecutor-onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>--><!--Device-InsightIntentEntryExecutor-onExecute(executionContext: InsightIntentExecutionContext): Promise<insightIntent.IntentResult<T>>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| executionContext | [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | Yes | Per-execution context rebuilt by the system in the implementer process. It is injected only when the intent declares the cancellable capability. Register a cancellation listener through [setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener) to receive cancellation notifications (caller/user/timeout/system); poll [isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled) in synchronous loops. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;[insightIntent.IntentResult](arkts-ability-insightintent-intentresult-i.md)&lt;T&gt;&gt; | Promise object that returns an [insightIntent.IntentResult<T>](arkts-ability-insightintent-intentresult-i.md) object, representing the intent execution result. |

## context

```TypeScript
context: InsightIntentContext
```

The insight intent context.

**Type:** [InsightIntentContext](arkts-ability-app-ability-insightintentcontext-insightintentcontext-c.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-InsightIntentEntryExecutor-context: InsightIntentContext--><!--Device-InsightIntentEntryExecutor-context: InsightIntentContext-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## executeMode

```TypeScript
executeMode: insightIntent.ExecuteMode
```

The insight intent execute mode.

**Type:** [insightIntent.ExecuteMode](arkts-ability-insightintent-executemode-e.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-InsightIntentEntryExecutor-executeMode: insightIntent.ExecuteMode--><!--Device-InsightIntentEntryExecutor-executeMode: insightIntent.ExecuteMode-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## uiExtensionSession

```TypeScript
uiExtensionSession?: UIExtensionContentSession
```

The UIExtension content session.

**Type:** [UIExtensionContentSession](arkts-ability-app-ability-uiextensioncontentsession-uiextensioncontentsession-c.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-InsightIntentEntryExecutor-uiExtensionSession?: UIExtensionContentSession--><!--Device-InsightIntentEntryExecutor-uiExtensionSession?: UIExtensionContentSession-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## windowStage

```TypeScript
windowStage?: window.WindowStage
```

The window stage.

**Type:** [window.WindowStage](../../apis-arkui/arkts-apis/arkts-arkui-window-windowstage-i.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-InsightIntentEntryExecutor-windowStage?: window.WindowStage--><!--Device-InsightIntentEntryExecutor-windowStage?: window.WindowStage-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
