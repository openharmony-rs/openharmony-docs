# @ohos.app.ability.InsightIntentExecutor(意图执行基类)

名发起调用后，框架负责拉起应用对应组件，并在组件生命周期中回调实现的方法，由应用完成业务逻辑并回传执行结果。该模块解决的是意图被
 应用承接并执行这一环。


## 导入模块

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md) | 系统在实现方进程重建的取消信号代理，传入[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)的执行接口（onExecuteXXX）。仅对声明了可取消能力的意图可用；在该能力的执行中，其cancellationSignal成员反映本次执行的取消状态——无论取消源自调用方（经[insightIntentDriver.execute](arkts-ability-insightintentdriver-execute-f-sys.md)并经[ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal)传入的[CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)）还是源自系统（超时、资源约束）。实现方在执行接口内就地注册取消监听器：闭包捕获本次执行的业务上下文，无需在执行器实例上按执行维度建表。 |
| [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | 框架注入到[InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md)和[InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md)的执行接口（onExecuteXXX）、以及意图声明了可取消能力且方法声明了尾参时被[@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod)装饰的静态方法的按次执行上下文。上下文仅为可取消的执行创建：未声明该能力的意图永远不会拿到上下文，声明即开启整条按次执行能力链路的唯一开关。将按执行维度的能力收敛到一个上下文对象，使执行接口签名保持稳定：未来的能力（撤销、进度上报、长时任务控制等）将作为本类的新成员加入，而不会新增尾参或新的onExecuteXXX重载。 |
| [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) | 本模块提供意图执行基类，开发者通过本模块对接端侧[意图框架](../../../application-models/insight-intent-overview.md)，[通过配置文件开发意图][configuration files](../../../application-models/insight-intent-config-development.md)实现意图的业务逻辑。 |
