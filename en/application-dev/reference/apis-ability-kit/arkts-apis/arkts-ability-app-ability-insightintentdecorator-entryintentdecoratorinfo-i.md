# EntryIntentDecoratorInfo

```TypeScript
declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo
```

Inherits from [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md) and is used to describe the parameters supported by the [@InsightIntentEntry](arkts-ability-app-ability-insightintentdecorator-insightintententry-d.md#insightintententry) decorator.

**Inheritance/Implementation:** EntryIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**Since:** 20

<!--Device-unnamed-declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## abilityName

```TypeScript
abilityName: string
```

Name of the ability bound to the intent.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-EntryIntentDecoratorInfo-abilityName: string--><!--Device-EntryIntentDecoratorInfo-abilityName: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## cancellable

```TypeScript
cancellable?: boolean
```

Declares the cancellable capability of the intent. When set to **true**, the intent is brought into the system cancellation chain: the execution of this intent can be cancelled by the caller (through [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)) and by the system (timeout and resource constraints), and the subclass [onExecute](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md#onexecute) overload with an [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) parameter receives the context at each execution. When not set (default **false**), the execution of this intent cannot be cancelled and the parameterless onExecute entry is invoked directly.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.1.0.

<!--Device-EntryIntentDecoratorInfo-cancellable?: boolean--><!--Device-EntryIntentDecoratorInfo-cancellable?: boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## executeMode

```TypeScript
executeMode: insightIntent.ExecuteMode[]
```

Execution mode of the intent call, that is, execution mode supported when the bound ability is started.

**Type:** [insightIntent.ExecuteMode](arkts-ability-insightintent-executemode-e.md)[]

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-EntryIntentDecoratorInfo-executeMode: insightIntent.ExecuteMode[]--><!--Device-EntryIntentDecoratorInfo-executeMode: insightIntent.ExecuteMode[]-End-->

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

<!--Device-EntryIntentDecoratorInfo-permissions?: string[]--><!--Device-EntryIntentDecoratorInfo-permissions?: string[]-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
