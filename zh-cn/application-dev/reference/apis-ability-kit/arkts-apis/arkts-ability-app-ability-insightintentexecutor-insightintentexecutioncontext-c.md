# InsightIntentExecutionContext

```TypeScript
declare class InsightIntentExecutionContext
```

框架注入到[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)和[InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md)的执行接口（onExecuteXXX）、以及意图声明了可取消能力且方法声明了尾参时被[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)装饰的静态方法的按次执行上下文。上下文仅为可取消的执行创建：未声明该能力的意图永远不会拿到上下文，声明即开启整条按次执行能力链路的唯一开关。将按执行维度的能力收敛到一个上下文对象，使执行接口签名保持稳定：未来的能力（撤销、进度上报、长时任务控制等）将作为本类的新成员加入，而不会新增尾参或新的onExecuteXXX重载。

该类是[InsightIntentContext](arkts-ability-app-ability-insightintentcontext-insightintentcontext-c.md)在按执行维度的对应物（后者绑定在执行器实例上、跨执行共享）：提供执行器实例本身不暴露的按次执行能力，尤其是取消能力。

**起始版本：** 26.1.0

<!--Device-unnamed-declare class InsightIntentExecutionContext--><!--Device-unnamed-declare class InsightIntentExecutionContext-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core

## 导入模块

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## cancellationSignal

```TypeScript
readonly cancellationSignal: InsightIntentCancellationSignal
```

系统在实现方进程重建的取消信号代理。通过[setOnCancelListener](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#setoncancellistener)注册取消监听器，接收取消通知（调用方/用户/超时/系统）；在同步循环中轮询[isCancelled](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md#iscancelled)。

**类型：** [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md)

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。

<!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal--><!--Device-InsightIntentExecutionContext-readonly cancellationSignal: InsightIntentCancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AbilityRuntime.Core
