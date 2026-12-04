# @ohos.app.ability.InsightIntentExecutor(Base Class for Intent Execution)

the application side. After the system (intent invocation entry, AI entry, or another application) initiates a call by
 intent name, the framework starts the corresponding component of the application and invokes the implementation method
 during the component lifecycle. The application completes the business logic and returns the execution result. This
 module handles the link in which intents are received and executed by the application.


## Modules to Import

```TypeScript
import { InsightIntentExecutor } from '@kit.AbilityKit';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [InsightIntentCancellationSignal](arkts-ability-app-ability-insightintentexecutor-insightintentcancellationsignal-c.md) | Cancellation signal proxy rebuilt by the system in the implementer process and passed to the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md). It is available only for intents that declare the cancellable capability; in the execution of such an intent, the cancellationSignal member reflects the cancellation state of the current execution, whether the cancellation originates from the caller (the [CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md) passed through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal) of [insightIntentDriver.execute](arkts-ability-insightintentdriver-execute-f-sys.md)) or from the system (timeout and resource constraints). The implementer registers the cancellation listener in place within the execution entry: the closure captures the business context of the current execution, so there is no need to build a per-execution table on the executor instance. |
| [InsightIntentExecutionContext](arkts-ability-app-ability-insightintentexecutor-insightintentexecutioncontext-c.md) | Per-execution context injected by the framework into the execution entry (onExecuteXXX) of [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) and [InsightIntentEntryExecutor](arkts-ability-app-ability-insightintententryexecutor-insightintententryexecutor-c.md), and into the static method decorated by [@InsightIntentFunctionMethod](arkts-ability-app-ability-insightintentdecorator-insightintentfunctionmethod-d.md#insightintentfunctionmethod) when the intent declares the cancellable capability and the method declares a trailing parameter. The context is created only for cancellable executions: intents that do not declare the capability never receive a context, and declaring the capability is the only switch that enables the entire per-execution capability chain. Converging per-execution capabilities into a single context object keeps the execution entry signature stable: future capabilities (undo, progress reporting, long-running task control, etc.) will be added as new members of this class, rather than as new trailing parameters or new onExecuteXXX overloads. |
| [InsightIntentExecutor](arkts-ability-app-ability-insightintentexecutor-insightintentexecutor-c.md) | The module provides the base class for intent execution. You can use this module to interface with the [InsightIntent framework](../../../application-models/insight-intent-overview.md) on the device side and implement intent service logic through [configuration files](../../../application-models/insight-intent-config-development.md). In addition to developing intents via configuration files, intents can also be developed using decorators. For API version 20 and later, you are advised to [develop intents using decorators](../../../application-models/insight-intent-decorator-development.md). |
