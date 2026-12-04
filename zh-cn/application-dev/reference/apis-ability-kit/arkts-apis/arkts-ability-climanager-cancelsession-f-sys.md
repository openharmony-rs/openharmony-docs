# cancelSession（系统接口）

## 导入模块

```TypeScript
import { cliManager, CliHook, ExecToolParam, ExecCmdParam, ExecResultWrap } from '@kit.AbilityKit';
```

## cancelSession

```TypeScript
function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>
```

向运行中的CLI工具会话进程发送协作式取消信号。

与强制结束进程的[clearSession](arkts-ability-climanager-clearsession-f.md)不同，本接口向工具进程发送指定信号（默认SIGINT），使工具有机会完成清理、落盘并回传部分结果后自行退出。

> **说明：** 
> 
> 会话仅限创建进程管理：只有创建该会话的进程可以调用本接口。
> 会话须处于RUNNING或SPAWNING状态，且对应工具（或其子命令）已在配置中声明**cancelable**，否则抛出错误码35600037。

本接口仅保证信号已投递：不等待工具退出，不改变会话状态与订阅关系。若工具收到取消信号后未退出，应调用[clearSession](arkts-ability-climanager-clearsession-f.md)强制结束进程。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.EXEC_CLI_TOOL

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-cliManager-function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>--><!--Device-cliManager-function cancelSession(sessionId: string, signal?: CancellationSignal): Promise<void>-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| sessionId | string | 是 | 目标CLI工具进程的会话ID。 |
| signal | [CancellationSignal](arkts-ability-climanager-cancellationsignal-e-sys.md) | 否 | 发送的取消信号。<br>- 仅允许传入[CancellationSignal](arkts-ability-climanager-cancellationsignal-e-sys.md)的枚举成员，传入其他值将导致参数错误。<br>- 默认值为[SIGINT](arkts-ability-climanager-cancellationsignal-e-sys.md#sigint)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-非系统应用调用系统-api) | Permission verification failed. A non-system application calls a system API. |
| [35600032](../errorcode-ability.md#35600032-指定的session不存在) | The specified session does not exist or is not running. |
| [35600037](../errorcode-ability.md#35600037-工具不支持取消) | The tool does not support cancellation. |
| [35600038](../errorcode-ability.md#35600038-向工具进程发送信号失败) | Failed to send the signal to the tool process. |
| [35600039](../errorcode-ability.md#35600039-调用方非会话所有者) | The caller is not the session owner. |
| [35600050](../errorcode-ability.md#35600050-偶发性报错) | System Error. <br>1. Failed to connect to the system service; <br>2. The system service failed to communicate with the dependent module. |
