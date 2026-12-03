# @ohos.app.ability.insightIntent(意图框架基础定义)

本模块提供[意图框架](../../../application-models/insight-intent-overview.md)基础定义。

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-unnamed-declare namespace insightIntent--><!--Device-unnamed-declare namespace insightIntent-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { insightIntent } from '@kit.AbilityKit';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [AppIntentEntity](arkts-ability-insightintent-appintententity-c.md) | 定义AppIntentEntity。 |

### 接口

| 名称 | 说明 |
| --- | --- |
| [ExecuteResult](arkts-ability-insightintent-executeresult-i.md) | 意图执行的返回结果。 |
| [FileEntity](arkts-ability-insightintent-fileentity-i.md) | 定义文件实体的结构体。表示意图执行过程中涉及的关键文件对象，包括意图参数和执行结果。 |
| [InsightIntentExecutionInfo](arkts-ability-insightintent-insightintentexecutioninfo-i.md) | 表示意图执行信息。 |
| [IntentEntity](arkts-ability-insightintent-intententity-i.md) | 意图实体结构体定义，用于定义意图执行过程中涉及的关键信息对象，包括意图参数和意图执行结果等。 |
| [IntentResult](arkts-ability-insightintent-intentresult-i.md) | 意图执行的返回结果，支持[泛型类型](../../../quick-start/introduction-to-arkts.md#泛型类和接口)。 |
| [QueryEntityParam](arkts-ability-insightintent-queryentityparam-i.md) | 查询实体的参数。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ExecuteResult](arkts-ability-insightintent-executeresult-i-sys.md) | 意图执行的返回结果。 |
| [FileEntity](arkts-ability-insightintent-fileentity-i-sys.md) | 定义文件实体的结构体。表示意图执行过程中涉及的关键文件对象，包括意图参数和执行结果。 |
| [IntentResult](arkts-ability-insightintent-intentresult-i-sys.md) | 意图执行的返回结果，支持[泛型类型](../../../quick-start/introduction-to-arkts.md#泛型类和接口)。 |
| [InteractionInfo](arkts-ability-insightintent-interactioninfo-i-sys.md) | 定义当前意图执行完成后返回的交互信息，包括下一个要触发的意图和要显示的交互界面。 |
| [InteractionModalUIExtension](arkts-ability-insightintent-interactionmodaluiextension-i-sys.md) | 定义当意图执行完成时模态UIExtension要显示为交互界面的信息，不支持分布式。 |
| [InteractionText](arkts-ability-insightintent-interactiontext-i-sys.md) | 定义当意图执行完成时TEXT要显示为交互界面的信息，不支持分布式。 |
| [InteractionUI](arkts-ability-insightintent-interactionui-i-sys.md) | 定义当前意图执行完成后需要展示的交互界面的信息。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [CancelListenerCallback](arkts-ability-insightintent-cancellistenercallback-t.md) | 定义意图执行的取消监听器回调，通过[setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener)注册。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [CancelReason](arkts-ability-insightintent-cancelreason-e.md) | 意图执行取消原因的枚举。由调用方与实现方两侧共享：实现方通过[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)执行入口传入的取消信号的取消监听器接收该原因。 |
| [ExecuteMode](arkts-ability-insightintent-executemode-e.md) | 意图执行模式。表示系统入口触发意图执行时传递的模式，每个意图支持的执行模式在意图开发时定义。 |
| [QueryType](arkts-ability-insightintent-querytype-e.md) | 查询实体模式的枚举。 |
| [ReturnMode](arkts-ability-insightintent-returnmode-e.md) | 意图执行结果返回给意图拉起方的返回形式。 |

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ExecuteMode](arkts-ability-insightintent-executemode-e-sys.md) | 意图执行模式。表示系统入口触发意图执行时传递的模式，每个意图支持的执行模式在意图开发时定义。 |
<!--DelEnd-->
