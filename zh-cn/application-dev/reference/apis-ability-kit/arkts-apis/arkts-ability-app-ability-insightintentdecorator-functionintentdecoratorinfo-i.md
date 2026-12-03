# FunctionIntentDecoratorInfo

```TypeScript
declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo
```

[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)装饰器的参数类型，当前全部属性均继承自[IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)。

**继承/实现关系：** FunctionIntentDecoratorInfo extends [IntentDecoratorInfo](arkts-ability-app-ability-insightintentdecorator-intentdecoratorinfo-i.md)

**起始版本：** 20

<!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo--><!--Device-unnamed-declare interface FunctionIntentDecoratorInfo extends IntentDecoratorInfo-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentLink, InsightIntentPage, InsightIntentFunctionMethod, InsightIntentFunction, InsightIntentEntry, LinkParamCategory, InsightIntentForm, InsightIntentEntity } from '@kit.AbilityKit';
```

## cancellable

```TypeScript
cancellable?: boolean
```

声明意图的可取消能力。设置为**true**时，意图纳入系统取消链路：该意图的执行可被调用方（通过[CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)）和系统（超时、资源约束）取消。若被装饰的静态方法声明了[InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md)类型的最后一个参数，框架将该签名识别为可取消感知：该尾参不纳入意图参数schema，框架在每次执行时注入上下文实例——方法即可通过上下文感知取消（注册[setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener)或轮询[isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled)）。不带尾参的方法仍可被取消（调用方/系统取消生效，取消收敛后execute()的Promise以16000139拒绝），但方法感知不到取消、会运行至完成——对应入口意图的无参onExecute回退行为。不设置（默认**false**）时，该意图的执行不可被取消，也不注入上下文。

**类型：** boolean

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean--><!--Device-FunctionIntentDecoratorInfo-cancellable?: boolean-End-->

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

<!--Device-FunctionIntentDecoratorInfo-permissions?: string[]--><!--Device-FunctionIntentDecoratorInfo-permissions?: string[]-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
