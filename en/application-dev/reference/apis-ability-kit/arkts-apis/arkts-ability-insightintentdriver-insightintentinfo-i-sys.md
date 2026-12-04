# InsightIntentInfo (System API)

```TypeScript
interface InsightIntentInfo
```

Defines the intent information, which is the specific parameter configuration of the intent in the device.

**Since:** 20

<!--Device-insightIntentDriver-interface InsightIntentInfo--><!--Device-insightIntentDriver-interface InsightIntentInfo-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## bundleName

```TypeScript
readonly bundleName: string
```

Bundle name of the application.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly bundleName: string--><!--Device-InsightIntentInfo-readonly bundleName: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## cancellable

```TypeScript
readonly cancellable?: boolean
```

Whether the intent declares the cancellable capability, that is, the **cancellable** field in the intent definition (the **cancellable** field of the [insight_intent.json configuration file] (../../../application-models/insight-intent-config-development.md#description-of-the-insight_intentjson-file) for a configuration-file intent, or the decorator information for a decorator intent). Only intents that declare this capability are brought into the cancellation chain: their execution can be cancelled by the caller (through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal)) and by the system (timeout and resource constraints). The caller can query this field before passing a cancellation signal to [execute](arkts-ability-insightintentdriver-execute-f-sys.md): passing a signal for an intent that does not declare the capability is synchronously rejected with 401 at the call site, and the execution is not dispatched to the implementer.

The default value is **false**. Adding this field to an existing intent definition is backward compatible: intents that do not declare this field (or declare it as **false**) behave exactly the same as before, and existing configurations remain valid without migration.

**Type:** boolean

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly cancellable?: boolean--><!--Device-InsightIntentInfo-readonly cancellable?: boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

## developType

```TypeScript
readonly developType?: DevelopType
```

Development mode of the intent.

**Type:** [DevelopType](arkts-ability-insightintentdriver-developtype-e-sys.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly developType?: DevelopType--><!--Device-InsightIntentInfo-readonly developType?: DevelopType-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## displayDescription

```TypeScript
readonly displayDescription: string
```

Description of the intent displayed in the InsightIntent framework.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly displayDescription: string--><!--Device-InsightIntentInfo-readonly displayDescription: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## displayName

```TypeScript
readonly displayName: string
```

Name of the intent displayed in the InsightIntent framework.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly displayName: string--><!--Device-InsightIntentInfo-readonly displayName: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## domain

```TypeScript
readonly domain: string
```

Vertical domain of the intent. It is used to categorize intents by vertical fields (for example, video, music, and games). For details about the value range, see the vertical domain fields in [smart distribution features in different vertical domains](https://developer.huawei.com/consumer/en/doc/service/intents-ai-distribution-characteristic-0000001901922213#section2656133582215).

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly domain: string--><!--Device-InsightIntentInfo-readonly domain: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## entities

```TypeScript
readonly entities: Array<EntityInfo>
```

Entity information contained in the intent.

**Type:** Array&lt;[EntityInfo](arkts-ability-insightintentdriver-entityinfo-i-sys.md)&gt;

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly entities: Array<EntityInfo>--><!--Device-InsightIntentInfo-readonly entities: Array<EntityInfo>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## icon

```TypeScript
readonly icon: string
```

Icon of the intent.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly icon: string--><!--Device-InsightIntentInfo-readonly icon: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## intentName

```TypeScript
readonly intentName: string
```

Intent name.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly intentName: string--><!--Device-InsightIntentInfo-readonly intentName: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## intentType

```TypeScript
readonly intentType: InsightIntentType
```

Type of intent defined by the intent decorator.

> **NOTE:** 
> 
> For intents developed using a configuration file, the return value of this field is
> @InsightIntentEntry by default.

**Type:** [InsightIntentType](arkts-ability-insightintentdriver-insightintenttype-e-sys.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly intentType: InsightIntentType--><!--Device-InsightIntentInfo-readonly intentType: InsightIntentType-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## intentVersion

```TypeScript
readonly intentVersion: string
```

Version number of the intent. It is used to distinguish and manage intents when their capabilities evolve.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly intentVersion: string--><!--Device-InsightIntentInfo-readonly intentVersion: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## keywords

```TypeScript
readonly keywords: string[]
```

Search keywords for the intent.

**Type:** string[]

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly keywords: string[]--><!--Device-InsightIntentInfo-readonly keywords: string[]-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## llmDescription

```TypeScript
readonly llmDescription: string
```

Function of an intent, which helps large language models understand the intent.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly llmDescription: string--><!--Device-InsightIntentInfo-readonly llmDescription: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## moduleName

```TypeScript
readonly moduleName: string
```

Module name.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly moduleName: string--><!--Device-InsightIntentInfo-readonly moduleName: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## parameters

```TypeScript
readonly parameters: Record<string, Object>
```

Data format of intent parameters, which is used to define the input data format during intent calls.

**Type:** Record&lt;string, Object&gt;

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly parameters: Record<string, Object>--><!--Device-InsightIntentInfo-readonly parameters: Record<string, Object>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## permissions

```TypeScript
readonly permissions?: string[]
```

Optional list of permissions required to invoke this intent. This is for caller-side query/reference only. The system does not enforce these permissions automatically. Permission validation must be implemented on the intent provider (server side).

**Type:** string[]

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly permissions?: string[]--><!--Device-InsightIntentInfo-readonly permissions?: string[]-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## result

```TypeScript
readonly result: Record<string, Object>
```

Execution result returned.

**Type:** Record&lt;string, Object&gt;

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly result: Record<string, Object>--><!--Device-InsightIntentInfo-readonly result: Record<string, Object>-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## schema

```TypeScript
readonly schema: string
```

Standard intent name. If an intent in the standard intent list matches both the **schema** and **intentVersion** fields, it is processed as a standard intent.

**Type:** string

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly schema: string--><!--Device-InsightIntentInfo-readonly schema: string-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## subIntentInfo

```TypeScript
readonly subIntentInfo: LinkIntentInfo | PageIntentInfo | FunctionIntentInfo | FormIntentInfo | EntryIntentInfo
```

Intent information for specific intent decorators.

> **NOTE:** 
> 
> For intents developed using a configuration file, the return value of this field is
> [EntryIntentInfo](arkts-ability-insightintentdriver-entryintentinfo-i-sys.md) by default.

**Type:** [LinkIntentInfo](arkts-ability-insightintentdriver-linkintentinfo-i-sys.md) &#124; [PageIntentInfo](arkts-ability-insightintentdriver-pageintentinfo-i-sys.md) &#124; [FunctionIntentInfo](arkts-ability-insightintentdriver-functionintentinfo-i-sys.md) &#124; [FormIntentInfo](arkts-ability-insightintentdriver-formintentinfo-i-sys.md) &#124; [EntryIntentInfo](arkts-ability-insightintentdriver-entryintentinfo-i-sys.md)

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly subIntentInfo: LinkIntentInfo | PageIntentInfo | FunctionIntentInfo | FormIntentInfo | EntryIntentInfo--><!--Device-InsightIntentInfo-readonly subIntentInfo: LinkIntentInfo | PageIntentInfo | FunctionIntentInfo | FormIntentInfo | EntryIntentInfo-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## subIntentInfoForConfiguration

```TypeScript
readonly subIntentInfoForConfiguration?: SubIntentInfoForConfiguration
```

Unique information about the intent developed using a configuration file.

**Type:** [SubIntentInfoForConfiguration](arkts-ability-insightintentdriver-subintentinfoforconfiguration-i-sys.md)

**Since:** 23

**Model restriction:** This API can be used only in the stage model.

<!--Device-InsightIntentInfo-readonly subIntentInfoForConfiguration?: SubIntentInfoForConfiguration--><!--Device-InsightIntentInfo-readonly subIntentInfoForConfiguration?: SubIntentInfoForConfiguration-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.
