# InvokeOptions (System API)

```TypeScript
interface InvokeOptions
```

Optional parameters for Function invocation. Contains the application context information for the Function invocation.

**Since:** 26.1.0

<!--Device-functionManager-interface InvokeOptions--><!--Device-functionManager-interface InvokeOptions-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

## Modules to Import

```TypeScript
import { functionManager, FunctionHook, InvokeFunctionParam, FunctionResultWrap } from '@kit.AbilityKit';
```

## cancellationSignal

```TypeScript
cancellationSignal?: insightIntentDriver.CancellationSignal
```

Cancellation signal bound to this Function invocation. An agent can cancel the in-flight invocation through [CancellationSignal.cancel](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md#cancel). A signal can be bound to only one in-flight invocation at a time. This takes effect only when the invoked Function is an intent that declares the cancellable capability; passing a signal for a Function that does not declare the capability is a parameter error.

**Type:** [insightIntentDriver.CancellationSignal](arkts-ability-insightintentdriver-cancellationsignal-c-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InvokeOptions-cancellationSignal?: insightIntentDriver.CancellationSignal--><!--Device-InvokeOptions-cancellationSignal?: insightIntentDriver.CancellationSignal-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## taskId

```TypeScript
taskId?: string
```

Indicates the task ID for task attribution. The value must be the task ID specified in [startTask](arkts-ability-taskmanager-starttask-f-sys.md), which must contain 1 to 256 characters.

**Type:** string

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-InvokeOptions-taskId?: string--><!--Device-InvokeOptions-taskId?: string-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.
