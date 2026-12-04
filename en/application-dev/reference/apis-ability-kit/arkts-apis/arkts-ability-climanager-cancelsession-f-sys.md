# cancelSession (System API)

## Modules to Import

```TypeScript
import { cliManager, CliHook, ExecToolParam, ExecCmdParam, ExecResultWrap } from '@kit.AbilityKit';
```

## cancelSession

```TypeScript
function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>
```

Sends a cooperative cancellation signal to the process of a running CLI tool session.

Unlike [clearSession](arkts-ability-climanager-clearsession-f.md), which forcibly terminates the tool process with SIGKILL, this method sends the specified signal (SIGINT by default) to the tool process so that the tool can perform cleanup, persist data, and return partial results before exiting by itself.

The session must be created by the caller and be in the RUNNING or SPAWNING state, and the corresponding tool or subcommand must be declared with **cancelable** in its configuration. This method only guarantees that the signal has been delivered: it does not wait for the tool to exit and does not change the session state. If the tool does not exit after the cancellation signal is delivered, call [clearSession](arkts-ability-climanager-clearsession-f.md) to forcibly terminate it.

**Since:** 26.1.0

**Required permissions:** ohos.permission.EXEC_CLI_TOOL

**Model restriction:** This API can be used only in the stage model.

<!--Device-cliManager-function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>--><!--Device-cliManager-function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| sessionId | string | Yes | The session id of target command process. |
| signal | [CancellationSignal](arkts-ability-climanager-cancellationsignal-e-sys.md) | No | The cancellation signal to send. <br>- Only members of [CancellationSignal](arkts-ability-climanager-cancellationsignal-e-sys.md) are allowed; any other value causes a parameter error. <br>- The default value is [SIGINT](arkts-ability-climanager-cancellationsignal-e-sys.md#sigint). |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | The promise returned by the function. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [35600032](../errorcode-ability.md#35600032-the-specified-session-does-not-exist) | The specified session does not exist or is not running. |
| 35600037 | The tool does not support cancellation. |
| 35600038 | Failed to send the signal to the tool process. |
| 35600039 | The caller is not the session owner. |
| [35600050](../errorcode-ability.md#35600050-occasional-error) | System Error. <br>1. Failed to connect to the system service; <br>2. The system service failed to communicate with the dependent module. |
