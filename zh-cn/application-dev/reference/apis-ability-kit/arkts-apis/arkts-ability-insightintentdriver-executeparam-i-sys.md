# ExecuteParam（系统接口）

```TypeScript
interface ExecuteParam
```

执行意图调用的参数。

**起始版本：** 11

<!--Device-insightIntentDriver-interface ExecuteParam--><!--Device-insightIntentDriver-interface ExecuteParam-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## abilityName

```TypeScript
abilityName: string
```

意图调用Ability名称。 如果通过[@InsightIntentLink](arkts-ability-app-ability-insightintentdecorator-insightintentlink-d.md#insightintentlink)装饰器定义的意图来实现应用跳转，此字段传空字符串即可。

**类型：** string

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-abilityName: string--><!--Device-ExecuteParam-abilityName: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## bundleName

```TypeScript
bundleName: string
```

意图调用Ability所属的应用名称。

**类型：** string

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-bundleName: string--><!--Device-ExecuteParam-bundleName: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## cancellationSignal

```TypeScript
cancellationSignal?: CancellationSignal
```

与本次执行绑定的取消信号。设置本字段后，系统将其与本次执行绑定，此后调用方可通过[CancellationSignal.cancel](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md#cancel)取消在途执行。仅当意图声明了可取消能力（意图定义的**cancellable**字段）时该信号才生效：对未声明该能力的意图传入信号将在提交时以401拒绝（fail fast，不派发）。不设置本字段时，本次执行不绑定取消信号，保持既有行为：不可被调用方主动取消，但仍会被系统侧取消（超时、资源约束）。

**类型：** [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-cancellationSignal?: CancellationSignal--><!--Device-ExecuteParam-cancellationSignal?: CancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## context

```TypeScript
context?: Context
```

应用上下文。

**类型：** [Context](arkts-ability-context-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-context?: Context--><!--Device-ExecuteParam-context?: Context-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## deviceId

```TypeScript
deviceId?: string
```

连接的目标设备ID。

> **说明：** 
> 
> 如果调用方应用的设备ID与目标意图所属的设备ID不同，则需要申请权限`ohos.permission.EXECUTE_DISTRIBUTED_INTENT`。

**类型：** string

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-deviceId?: string--><!--Device-ExecuteParam-deviceId?: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## displayId

```TypeScript
displayId?: number
```

意图调用时指定的物理屏幕id，该参数应为整数，仅在executeMode为UI_ABILITY_FOREGROUND时生效。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-displayId?: long--><!--Device-ExecuteParam-displayId?: long-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## executeMode

```TypeScript
executeMode: insightIntent.ExecuteMode
```

意图调用执行模式。 如果通过[@InsightIntentLink](arkts-ability-app-ability-insightintentdecorator-insightintentlink-d.md#insightintentlink)装饰器定义的意图来实现应用跳转，此字段需填写（可填任意符合定义的值），但实际不会生效。

**类型：** [insightIntent.ExecuteMode](arkts-ability-insightintent-executemode-e.md)

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-executeMode: insightIntent.ExecuteMode--><!--Device-ExecuteParam-executeMode: insightIntent.ExecuteMode-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## flags

```TypeScript
flags?: number
```

意图调用时，意图调用方给意图执行方授权的uris的[flags](arkts-ability-wantconstant-flags-e.md)。

> **说明：** 
> 
> 该参数仅支持FLAG_AUTH_READ_URI_PERMISSION、FLAG_AUTH_WRITE_URI_PERMISSION、FLAG_AUTH_READ_URI_PERMISSION|
> FLAG_AUTH_WRITE_URI_PERMISSION。

**类型：** number

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-flags?: int--><!--Device-ExecuteParam-flags?: int-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## insightIntentName

```TypeScript
insightIntentName: string
```

意图调用名称。

**类型：** string

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-insightIntentName: string--><!--Device-ExecuteParam-insightIntentName: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## insightIntentParam

```TypeScript
insightIntentParam: Record<string, Object>
```

意图调用参数。

**类型：** Record&lt;string, Object&gt;

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-insightIntentParam: Record<string, Object>--><!--Device-ExecuteParam-insightIntentParam: Record<string, Object>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## moduleName

```TypeScript
moduleName: string
```

意图调用Ability所属的模块名称。

**类型：** string

**起始版本：** 11

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-moduleName: string--><!--Device-ExecuteParam-moduleName: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## toolCallId

```TypeScript
toolCallId?: string
```

表示工具调用ID，用于将此意图执行与某个测试步骤关联。

**类型：** string

**起始版本：** 26.0.1

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-toolCallId?: string--><!--Device-ExecuteParam-toolCallId?: string-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## uris

```TypeScript
uris?: Array<string>
```

意图调用时，意图调用方给意图执行方授权的URI列表。 如果通过[@InsightIntentLink](arkts-ability-app-ability-insightintentdecorator-insightintentlink-d.md#insightintentlink)装饰器定义的意图来实现应用跳转，此字段必选，仅读取数组第一个元素作为[openLink](arkts-ability-uiabilitycontext-c.md#openlink)的URI。

**类型：** Array&lt;string&gt;

**起始版本：** 18

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-uris?: Array<string>--><!--Device-ExecuteParam-uris?: Array<string>-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。

## userId

```TypeScript
userId?: number
```

目标意图所属的用户ID。

> **说明：** 
> 
> 如果调用方应用的用户ID与目标意图所属的用户ID不同，则需要申请权限`ohos.permission.INTERACT_ACROSS_LOCAL_ACCOUNTS`。

**类型：** number

**起始版本：** 23

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ExecuteParam-userId?: int--><!--Device-ExecuteParam-userId?: int-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

**系统接口：** 此接口为系统接口。
