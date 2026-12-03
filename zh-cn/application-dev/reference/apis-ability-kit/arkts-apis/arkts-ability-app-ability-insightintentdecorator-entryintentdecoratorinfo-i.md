# EntryIntentDecoratorInfo

```TypeScript
declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo
```

EntryIntentDecoratorInfo继承自[IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)，用于描述[@InsightIntentEntry](arkts-ability-app-ability-insightintentdecorator-insightintententry-d.md#insightintententry)装饰器支持的参数。

**继承/实现关系：** EntryIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**起始版本：** 20

<!--Device-unnamed-declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface EntryIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## abilityName

```TypeScript
abilityName: string
```

表示与意图绑定的Ability名称。

**类型：** string

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-EntryIntentDecoratorInfo-abilityName: string--><!--Device-EntryIntentDecoratorInfo-abilityName: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## cancellable

```TypeScript
cancellable?: boolean
```

声明意图的可取消能力。设置为**true**时，意图纳入系统取消链路：该意图的执行可被调用方（通过[CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)）和系统（超时、资源约束）取消，且子类带[InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md)参数的[onExecute](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md#onexecute)重载在每次执行时收到上下文。不设置（默认**false**）时，该意图的执行不可被取消，直接调用无参onExecute入口。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-EntryIntentDecoratorInfo-cancellable?: boolean--><!--Device-EntryIntentDecoratorInfo-cancellable?: boolean-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## executeMode

```TypeScript
executeMode?: insightIntent.ExecuteMode[]
```

The execute mode of the intent. For UIAbility, the parameter can be set to insightIntent.ExecuteMode.UI_ABILITY_FOREGROUND or insightIntent.ExecuteMode.UI_ABILITY_UI_ABILITY_BACKGROUND or both of them.

**类型：** [insightIntent.ExecuteMode](arkts-ability-insightintent-executemode-e.md)[]

**起始版本：** 20

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本20开始，该接口支持在原子化服务中使用。

<!--Device-EntryIntentDecoratorInfo-executeMode?: insightIntent.ExecuteMode[]--><!--Device-EntryIntentDecoratorInfo-executeMode?: insightIntent.ExecuteMode[]-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## permissions

```TypeScript
permissions?: string[]
```

调用该意图所需的权限列表，为可选字段。该字段仅用于调用方查询或参考。系统不会自动校验这些权限。权限校验必须由意图提供方（服务端）实现。

**类型：** string[]

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-EntryIntentDecoratorInfo-permissions?: string[]--><!--Device-EntryIntentDecoratorInfo-permissions?: string[]-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
