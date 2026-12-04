# FunctionIntentDecoratorInfo

```TypeScript
declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo
```

Parameter type of the [@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod) decorator. All properties inherit from [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md).

**Inheritance/Implementation:** FunctionIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**Since:** 20

<!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## cancellable

```TypeScript
cancellable?: boolean
```

Declares the cancellable capability of the intent. When set to **true**, the intent is brought into the system cancellation chain: the execution of this intent can be cancelled by the caller (through [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)) and by the system (timeout and resource constraints). If the decorated static method declares a last parameter of type [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md), the framework recognizes the signature as cancellation-aware: the trailing parameter is not included in the intent parameter schema, and the framework injects a context instance at each execution, so that the method can perceive cancellation through the context (register [setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener) or poll [isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled)). A method without the trailing parameter can still be cancelled (caller/system cancellation takes effect, and the execute() Promise is rejected with 16000139 after cancellation converges), but the method cannot perceive the cancellation and runs to completion, corresponding to the parameterless onExecute fallback behavior of entry intents. When not set (default **false**), the execution of this intent cannot be cancelled and no context is injected.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean--><!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## permissions

```TypeScript
permissions?: string[]
```

Optional list of permissions required to invoke this intent. This is for caller-side query/reference only. The system does not enforce these permissions automatically. Permission validation must be implemented on the intent provider (server side).

**Type:** string[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-FunctionIntentDecoratorInfo-permissions?: string[]--><!--Device-FunctionIntentDecoratorInfo-permissions?: string[]-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
