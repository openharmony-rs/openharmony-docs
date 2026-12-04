# @ohos.app.ability.insightIntent(Basic Definitions of InsightIntent Framework)

This module provides basic definitions of the [InsightIntent framework](../../../application-models/insight-intent-overview.md).

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

<!--Device-unnamed-declare namespace insightIntent--><!--Device-unnamed-declare namespace insightIntent-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

## Modules to Import

```TypeScript
import { insightIntent } from '@kit.AbilityKit';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [AppIntentEntity](arkts-ability-insightintent-appintententity-c.md) | Define AppIntentEntity. |

### Interfaces

| Name | Description |
| --- | --- |
| [ExecuteResult](arkts-ability-insightintent-executeresult-i.md) | Return result of intent execution. |
| [FileEntity](arkts-ability-insightintent-fileentity-i.md) | Defines the struct of a file entity. It represents key file objects involved during intent execution, including intent parameters and execution results. |
| [InsightIntentExecutionInfo](arkts-ability-insightintent-insightintentexecutioninfo-i.md) | The insight intent execute information. |
| [IntentEntity](arkts-ability-insightintent-intententity-i.md) | Defines the struct of an intent entity. It represents key information objects involved during intent execution, including intent parameters and execution results. |
| [IntentResult](arkts-ability-insightintent-intentresult-i.md) | Defines the return result of intent execution. The [generic type](../../../quick-start/introduction-to-arkts.md#generic-class-and-interface) is supported. |
| [QueryEntityParam](arkts-ability-insightintent-queryentityparam-i.md) | Parameter for query entity. |

<!--Del-->
### Interfaces(System API)

| Name | Description |
| --- | --- |
| [ExecuteResult](arkts-ability-insightintent-executeresult-i-sys.md) | Return result of intent execution. |
| [FileEntity](arkts-ability-insightintent-fileentity-i-sys.md) | Defines the struct of a file entity. It represents key file objects involved during intent execution, including intent parameters and execution results. |
| [IntentResult](arkts-ability-insightintent-intentresult-i-sys.md) | Defines the return result of intent execution. The [generic type](../../../quick-start/introduction-to-arkts.md#generic-class-and-interface) is supported. |
| [InteractionInfo](arkts-ability-insightintent-interactioninfo-i-sys.md) | Defines the interaction information returned after the current intent execution completes, including the next intent to be triggered and the interaction UI to be displayed. |
| [InteractionModalUIExtension](arkts-ability-insightintent-interactionmodaluiextension-i-sys.md) | Defines the information of the modal UIExtension to be displayed as the interaction UI after the current intent execution completes. Does not support distributed scenarios. |
| [InteractionText](arkts-ability-insightintent-interactiontext-i-sys.md) | Defines the information of the Text to be displayed as the interaction UI after the current intent execution completes. Does not support distributed scenarios. |
| [InteractionUI](arkts-ability-insightintent-interactionui-i-sys.md) | Defines the base information of the interaction UI to be displayed after the current intent execution completes. This is a base class. Use its subclasses such as [InteractionModalUIExtension](arkts-ability-insightintent-interactionmodaluiextension-i-sys.md) in practice. |
<!--DelEnd-->

### Types

| Name | Description |
| --- | --- |
| [CancelListenerCallback](arkts-ability-insightintent-cancellistenercallback-t.md) | Defines the cancellation listener callback for intent execution. It is registered through [setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener). |

### Enums

| Name | Description |
| --- | --- |
| [CancelReason](arkts-ability-insightintent-cancelreason-e.md) | Enumerates the reasons for intent execution cancellation. The reasons are shared by both the caller and the implementer: the implementer receives the reason through the cancellation listener of the cancellation signal passed to the [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) execution entry. |
| [ExecuteMode](arkts-ability-insightintent-executemode-e.md) | Intent execution mode. Indicates the mode passed when a system entry triggers intent execution. The execution modes supported by each intent are defined during intent development. |
| [QueryType](arkts-ability-insightintent-querytype-e.md) | Enum for query entity mode. |
| [ReturnMode](arkts-ability-insightintent-returnmode-e.md) | Enumerates the modes that define how the execution result of an intent is returned to the intent initiator. |

<!--Del-->
### Enums(System API)

| Name | Description |
| --- | --- |
| [ExecuteMode](arkts-ability-insightintent-executemode-e-sys.md) | Intent execution mode. Indicates the mode passed when a system entry triggers intent execution. The execution modes supported by each intent are defined during intent development. |
<!--DelEnd-->
