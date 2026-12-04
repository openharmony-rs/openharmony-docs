# @InsightIntentFunctionMethod

```TypeScript
export declare const InsightIntentFunctionMethod: ((intentInfo: FunctionIntentDecoratorInfo) => MethodDecorator)
```

This decorator must be used together with the [@InsightIntentFunction](arkts-ability-app-ability-insightintentdecorator-insightintentfunction-d.md#insightintentfunction) decorator. [@InsightIntentFunction](arkts-ability-app-ability-insightintentdecorator-insightintentfunction-d.md#insightintentfunction) is used to decorate a class, and this decorator is used to decorate a static function in that class. This setup defines the static function as an intent, enabling AI systems to execute it rapidly.

> **NOTE:** 
> 
> The class containing static methods must be exported using export.
> Parameter names and types of a function must align with those specified in the intent definition.
> When **cancellable** is set to **true**, the function can additionally declare an extra parameter of type
> InsightIntentExecutionContext as its last parameter to perceive the cancellation state. This trailing parameter is
> not included in the intent parameter schema and is automatically injected by the framework at each execution.

**Since:** 20

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 20.

<!--Device-unnamed-export declare const InsightIntentFunctionMethod: ((intentInfo: FunctionIntentDecoratorInfo) => MethodDecorator)--><!--Device-unnamed-export declare const InsightIntentFunctionMethod: ((intentInfo: FunctionIntentDecoratorInfo) => MethodDecorator)-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core
