# CancellationSignal (System API)

```TypeScript
class CancellationSignal
```

Cancellation signal used to cancel an in-flight intent execution. After creating an instance, the caller passes it through [ExecuteParam.cancellationSignal](arkts-ability-insightintentdriver-executeparam-i-sys.md#cancellationsignal) to [execute](arkts-ability-insightintentdriver-execute-f-sys.md), and can call cancel() afterwards to cancel the execution. The cancellation chain is established only when the intent declares the cancellable capability (the **cancellable** field of the intent definition): passing this signal for an intent that does not declare the capability is rejected with 401 at submission.

- cancel() is idempotent (only the first call takes effect), returns void, and does not throw: when the bound  
execution does not exist or has already ended, cancel() is a silent no-op. The final result is always converged through the execute() Promise (rejected with 16000139 after cancellation converges).  
- A signal is bound to at most one in-flight execution at a time; after the bound execution converges, the signal can  
be reused for subsequent execute() calls.  
- Once cancelled, a signal remains in the cancelled state permanently. Passing an already-cancelled signal to  
execute() is rejected immediately with 16000139 without dispatching the execution (fail fast).  
- System-side cancellation (timeout and resource constraints) does not set this signal; the caller perceives such  
cancellation through the rejection of the execute() Promise.

**Since:** 26.1.0

<!--Device-insightIntentDriver-class CancellationSignal--><!--Device-insightIntentDriver-class CancellationSignal-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

## Modules to Import

```TypeScript
import { insightIntentDriver } from '@kit.AbilityKit';
```

## cancel

```TypeScript
cancel(): void
```

Cancels the in-flight intent execution bound to this signal (if any).

This method immediately sets the local cancellation flag (isCancelled() returns true right away, without waiting for an IPC round trip), then submits a cancellation request to the system, which runs the exact same cancellation chain as a timeout. This method returns after the request is submitted: it does not wait for the implementer to finish cleaning up.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-cancel(): void--><!--Device-CancellationSignal-cancel(): void-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

## constructor

```TypeScript
constructor()
```

Creates a CancellationSignal instance.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-constructor()--><!--Device-CancellationSignal-constructor()-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |

## isCancelled

```TypeScript
isCancelled(): boolean
```

Checks whether this signal has been cancelled.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-isCancelled(): boolean--><!--Device-CancellationSignal-isCancelled(): boolean-End-->

**System capability:** SystemCapability.Ability.AbilityRuntime.Core

**System API:** This is a system API.

**Return value:**

| Type | Description |
| --- | --- |
| boolean | True if cancel() has been called. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
