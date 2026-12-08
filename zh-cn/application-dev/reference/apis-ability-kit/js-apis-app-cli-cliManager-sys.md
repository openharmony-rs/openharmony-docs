# @ohos.app.cli.cliManager (CLI工具管理)(系统接口)
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @littlejerry1-->
<!--Designer: @ccllee1-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->

本模块提供与系统命令行工具（CLI）的交互能力，可以查询工具信息、执行CLI命令。

**起始版本：** 26.0.0

> **说明：**
>
> 当前页面仅包含本模块的系统接口，其他公共接口参见[@ohos.app.cli.cliManager (CLI工具管理)](js-apis-app-cli-cliManager.md)。

## 导入模块

```ts
import { cliManager } from '@kit.AbilityKit';
```

## ExecOptions

执行CLI工具的可选参数。可用于指定CLI工具后台运行、前台执行时长、超时时长、安全策略。

**起始版本：** 26.0.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称       | 类型 | 必填 | 说明 |
| ---------- | ---- | --- | ------------------ |
| background | boolean | 否 | 表示任务是否后台执行。<br/>true：后台执行，false：前台执行。<br/>默认值：false。 |
| yieldMs    | number | 否 | 任务前台执行时长。取值范围：0 ~ 1000 * timeout。默认值：0。单位：ms。 |
| timeout    | number | 否 | 任务执行超时时长。取值范围：0 ~ 1800。默认值：1800。单位：s。 |
| toolCallId | string | 否 | 表示工具调用的唯一标识符，由Agent分配。取值由字母、数字、'_'和'-'组成，最大长度为256。<br>**说明**：从API版本26.0.1开始支持。 |
| dmSessionId | string | 否 | 表示对话管理器（DM）的会话ID，用于唯一标识Agent会话。取值由字母、数字、'_'和'-'组成，最大长度为256。<br>**说明**：从API版本26.0.1开始支持。 |
| policy | string | 否 | 安全策略，参数格式为JSON字符串。该策略字符串由系统服务解析，用于对命令执行施加额外的安全约束。<br>**说明**：从API版本26.0.1开始支持。 |
| taskId | string | 否 | 表示任务ID，用于将CLI工具调用归因至指定任务。取值为调用[startTask](js-apis-app-agent-taskManager-sys.md#taskmanagerstarttask)接口创建任务时传入的ID，长度为1~256个字符。当调用方为任务创建者（含任务内进程）、任务处于存活状态且通过归属校验时，CLI直接创建的工具进程将纳入该任务管控；若使用ohos-arkTSScript技能命令，则根据技能形态将目标应用进程或脚本进程纳入管控。若归属不匹配、任务不存在或已结束，则跳过任务归因，本次调用按原有流程执行。当CLI会话退出或关联进程终止后，相关进程将自动从任务中清理。若未传入该参数，则不进行任务归因。<br>**ArkTS-Dyn起始版本：** 26.1.0<br>**ArkTS-Sta起始版本：** 26.1.0 |

## ExecCmdOptions

执行Shell命令的可选参数。在公开接口[ExecCmdOptions](js-apis-app-cli-cliManager.md#execcmdoptions)的基础上，新增以下系统接口字段。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称 | 类型 | 必填 | 说明 |
| ---------- | ---- | ---- | ------------------ |
| toolCallId | string | 否 | 表示工具调用的唯一标识符，由Agent分配。取值由字母、数字、'_'和'-'组成，最大长度为256。 |
| dmSessionId | string | 否 | 表示对话管理器（DM）的会话ID，用于唯一标识Agent会话。取值由字母、数字、'_'和'-'组成，最大长度为256。 |
| subjectId | string | 否 | Agent所代表实体的唯一标识符。默认值：空字符串。字符串长度不能超过8192字节，超出时抛出错误码401。<br>**ArkTS-Dyn起始版本：** 26.1.0 |

## CancellationSignal

可发送给CLI工具进程的取消信号枚举。取值与Linux信号值对齐。Linux信号值是Linux系统中用于向进程发送通知的整数标识，每个值代表一种预定义的信号类型，例如2表示中断信号（SIGINT），15表示终止信号（SIGTERM）。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| SIGINT | 2 | 中断信号。当未指定信号时，[cancelSession](#climanagercancelsession)默认发送该信号。 |
| SIGTERM | 15 | 终止信号。 |

## cliManager.queryToolSummaries

queryToolSummaries(): Promise\<Array\<ToolSummary>>

查询所有CLI工具的摘要信息。摘要信息仅包含名称、版本和描述字段，使用Promise异步回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.QUERY_CLI_TOOL

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**返回值：**

| 类型                               | 说明                       |
| ---------------------------------- | -------------------------- |
| Promise\<Array\<[ToolSummary](js-apis-inner-application-ToolInfo.md#toolsummary)>> | Promise对象，返回工具摘要信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API.<br>适用版本：26.0.0 |
| 35600050 | System Error. 1. Connect to system service failed; 2. System service failed to communicate with dependency module. |

**示例：**

```ts
import { cliManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  // 查询所有CLI工具的摘要信息
  cliManager.queryToolSummaries().then((toolSummaries) => {
    hilog.info(0x0000, 'CliManager', 'queryToolSummaries success, count: %{public}d', toolSummaries.length);
    for (const summary of toolSummaries) {
      hilog.info(0x0000, 'CliManager', 'Tool name: %{public}s, version: %{public}s', summary.name, summary.version);
    }
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'CliManager', 'queryToolSummaries failed, code: %{public}d, message: %{public}s',
      error.code, error.message);
  });
} catch (error) {
  hilog.error(0x0000, 'CliManager', 'queryToolSummaries failed, error: %{public}s', JSON.stringify(error));
}
```

## cliManager.queryTools

queryTools(): Promise\<Array\<ToolInfo\>\>

查询所有CLI工具的详细信息，使用Promise异步回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.QUERY_CLI_TOOL

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**返回值：**

| 类型                               | 说明                       |
| ---------------------------------- | -------------------------- |
| Promise\<Array\<[ToolInfo](js-apis-inner-application-ToolInfo.md#toolinfo)\>\> | Promise对象，返回工具详细信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API.<br>适用版本：26.0.0 |
| 35600050 | System Error. 1. Connect to system service failed; 2. System service failed to communicate with dependency module. |

**示例：**

```ts
import { cliManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  // 查询所有CLI工具的详细信息
  cliManager.queryTools().then((toolInfos) => {
    hilog.info(0x0000, 'CliManager', 'queryTools success, count: %{public}d', toolInfos.length);
    for (const toolInfo of toolInfos) {
      hilog.info(0x0000, 'CliManager', 'Tool name: %{public}s, version: %{public}s', toolInfo.name, toolInfo.version);
    }
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'CliManager', 'queryTools failed, code: %{public}d, message: %{public}s',
      error.code, error.message);
  });
} catch (error) {
  hilog.error(0x0000, 'CliManager', 'queryTools failed, error: %{public}s', JSON.stringify(error));
}
```

## cliManager.getToolInfoByName

getToolInfoByName(toolName: string): Promise\<ToolInfo\>

根据工具名称获取单个工具的详细信息，使用Promise异步回调。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.QUERY_CLI_TOOL

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名   | 类型   | 必填 | 说明               |
| -------- | ------ | ---- | ------------------ |
| toolName | string | 是   | 目标工具的名称。 |

**返回值：**

| 类型                                         | 说明                               |
| -------------------------------------------- | ---------------------------------- |
| Promise\<[ToolInfo](js-apis-inner-application-ToolInfo.md#toolinfo)> | Promise对象，返回工具的详细信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API.<br>适用版本：26.0.0 |
| 35600030 | No tool with the specified name exists.                      |
| 35600050 | System Error. 1. Connect to system service failed; 2. System service failed to communicate with dependency module. |

**示例：**

```ts
import { cliManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

let toolName = 'example_tool';
try {
  // 根据工具名称获取工具的详细信息
  cliManager.getToolInfoByName(toolName).then((toolInfo) => {
    hilog.info(0x0000, 'CliManager', 'getToolInfoByName success, name: %{public}s', toolInfo.name);
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'CliManager', 'getToolInfoByName failed, code: %{public}d, message: %{public}s',
      error.code, error.message);
  });
} catch (error) {
  hilog.error(0x0000, 'CliManager', 'getToolInfoByName failed, error: %{public}s', JSON.stringify(error));
}
```

## cliManager.execTool
execTool(toolName: string, subCommand: string, args: Record\<string, Object\>, challenge: string, execOptions?: ExecOptions): Promise\<CliSessionInfo\>

执行CLI命令，返回会话信息。

**起始版本：** 26.0.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.EXEC_CLI_TOOL

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| toolName | string | 是 | CLI工具名称。 |
| subCommand | string | 是 | CLI工具子命令名称。如果没有子命令则填空串。 |
| args | Record\<string, Object\> | 是 | 命令执行的参数。 |
| challenge | string | 是 | 使用[requestToolPermissions](js-apis-abilityToolAccessCtrl-sys.md#abilitytoolaccessctrlrequesttoolpermissions)接口生成的[TicketInfo](js-apis-abilityToolAccessCtrl-sys.md#ticketinfo)中的ticket字符串。 |
| execOptions | [ExecOptions](#execoptions) | 否 | 执行命令的可选参数。默认值：详见[ExecOptions](#execoptions)的具体属性默认值。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<[CliSessionInfo](js-apis-app-cli-cliManager.md#clisessioninfo)\> | Promise对象。返回会话信息。 |

**错误码：**

以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
| ------- | -------------------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 35600030 | No tool with the specified name exists. |
| 35600031 | Maximum number of processes has been reached. |
| 35600050  | System Error. 1. Connect to system service failed; 2. The system service failed to communicate with the dependent module. |

**示例：**

```ts
import { abilityToolAccessCtrl, cliManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 定义CLI命令信息
let cliCmdInfo: abilityToolAccessCtrl.CliCmdInfo = {
  cliCmdName: 'ohos-aa',
  subCliCmdName: 'start'
};
let cliOp: abilityToolAccessCtrl.OperationInfo = {
  operationType: abilityToolAccessCtrl.OperationType.CLI,
  info: cliCmdInfo
};
let permissionQuery: abilityToolAccessCtrl.PermissionQuery = {
  operationInfo: [cliOp],
  needTicket: true,
  ticketExpireTimeMs: 10000
};
try {
  // 查询工具权限并获取ticket
  const res = await abilityToolAccessCtrl.requestToolPermissions(permissionQuery);
  let command: string = 'ohos-aa';
  let curArgs: Record<string, Object> = {
    'bundlename': 'com.example.myapplication',
    'abilityname': 'EntryAbility'
  };
  let subCommand: string = 'start';
  let curOptions: cliManager.ExecOptions = {
    background: false,
    yieldMs: 5000,
    timeout: 5
  };
  // 执行CLI命令
  let curSessionInfo: cliManager.CliSessionInfo =
    await cliManager.execTool(command, subCommand, curArgs, res.ticket?.ticket, curOptions);
  hilog.info(0x0000, 'CliManager', 'execTool result=%{public}s', JSON.stringify(curSessionInfo));
} catch (err) {
  let error = err as BusinessError;
  hilog.error(0x0000, 'CliManager', 'execTool error, code: %{public}d, message: %{public}s',
    error.code, error.message);
}
```

## cliManager.cancelSession

cancelSession(sessionId: string, signal?: CancellationSignal): Promise\<void\>

向运行中的CLI工具会话进程发送协作式取消信号。使用Promise异步回调。

与强制结束进程的[clearSession](js-apis-app-cli-cliManager.md#climanagerclearsession)不同，本接口向工具进程发送指定信号（默认SIGINT），使工具有机会完成清理、落盘并回传部分结果后自行退出。

> **说明：**
>
> 1. 会话仅限创建进程管理：只有创建该会话的进程可以调用本接口。
> 2. 会话须处于RUNNING或SPAWNING状态，且对应工具（或其子命令）已在配置中声明cancelable，否则抛出错误码35600037。
> 3. 本接口仅保证信号已投递：不等待工具退出，不改变会话状态与订阅关系。若工具收到取消信号后未退出，应调用[clearSession](js-apis-app-cli-cliManager.md#climanagerclearsession)强制结束进程。

**起始版本：** 26.1.0

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.EXEC_CLI_TOOL

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| sessionId | string | 是 | 目标CLI工具进程的会话ID。 |
| signal | [CancellationSignal](#cancellationsignal) | 否 | 发送的取消信号。仅允许传入[CancellationSignal](#cancellationsignal)的枚举成员，传入其他值将导致参数错误。默认值为SIGINT。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<void\> | Promise对象，无返回结果。 |

**错误码：**

以下错误码详细介绍请参考[通用错误码](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息 |
| ------- | -------------------------------- |
| 201 | Permission verification failed. The application does not have the permission required to call the API. |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 35600032 | The specified session does not exist or is not running. |
| 35600037 | The tool does not support cancellation. |
| 35600038 | Failed to send the signal to the tool process. |
| 35600039 | The caller is not the session owner. |
| 35600050 | System Error. 1. Connect to system service failed; 2. The system service failed to communicate with the dependent module. |

**示例：**

```ts
import { cliManager } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

let sessionId: string = '123456';
try {
  // 向指定会话发送SIGTERM取消信号
  cliManager.cancelSession(sessionId, cliManager.CancellationSignal.SIGTERM).then(() => {
    hilog.info(0x0000, 'CliManager', 'cancelSession success.');
  }).catch((error: BusinessError) => {
    hilog.error(0x0000, 'CliManager', 'cancelSession failed, code: %{public}d, message: %{public}s',
      error.code, error.message);
  });
} catch (error) {
  hilog.error(0x0000, 'CliManager', 'cancelSession failed, error: %{public}s', JSON.stringify(error));
}
```

## ExecToolParam

CLI工具执行参数，用于拦截Hook。包含工具名称、子命令、参数、权限ticket字符串和执行选项。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称        | 类型 | 必填 | 说明 |
| ----------- | ---- | --- | ------------------ |
| toolName    | string | 是 | 工具名称。 |
| subCommand  | string | 是 | 子命令名称。 |
| args        | Record\<string, Object\> | 是 | 工具执行参数。 |
| challenge   | string | 是 | 使用[requestToolPermissions](js-apis-abilityToolAccessCtrl-sys.md#abilitytoolaccessctrlrequesttoolpermissions)接口生成的[TicketInfo](js-apis-abilityToolAccessCtrl-sys.md#ticketinfo)中的ticket字符串。 |
| execOptions | [ExecOptions](#execoptions) | 否 | 执行选项。<br/>默认值：详见[ExecOptions](#execoptions)的具体属性默认值。 |

## ExecCmdParam

Shell命令执行参数，用于拦截Hook。包含命令字符串和执行选项。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称           | 类型 | 必填 | 说明 |
| -------------- | ---- | --- | ------------------ |
| cmd            | string | 是 | 要执行的Shell命令。 |
| execCmdOptions | [ExecCmdOptions](js-apis-app-cli-cliManager.md#execcmdoptions) | 否 | 命令执行选项。<br/>默认值：详见[ExecCmdOptions](js-apis-app-cli-cliManager.md#execcmdoptions)的具体属性默认值。 |

## ExecResultWrap

执行结果包装类，用于[onAfterCallTool()](#onaftercalltool)和[onAfterCallCmd()](#onaftercallcmd)回调。包含执行结果。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

| 名称        | 类型 | 必填 | 说明 |
| ----------- | ---- | --- | ------------------ |
| execResult  | [ExecResult](js-apis-app-cli-cliManager.md#execresult) | 是 | 工具或命令的执行结果，包含退出码（exitCode）、标准输出（outputText）、标准错误输出（errorText）、终止信号（signalNumber）、是否超时（timeOut）和执行时长（executionTime），详见[ExecResult](js-apis-app-cli-cliManager.md#execresult)。在[onAfterCallTool()](#onaftercalltool)和[onAfterCallCmd()](#onaftercallcmd)回调中可读取该字段查看原始执行结果，修改后会将替换后的结果返回给调用方。 |
| toolCallId  | string | 否 | 表示工具调用的唯一标识，从[ExecOptions](#execoptions)或[ExecCmdOptions](js-apis-app-cli-cliManager.md#execcmdoptions)回传。仅当调用方传入该标识时存在。取值由字母、数字、'_'和'-'组成，最大长度为256。<br>**说明**：从API版本26.0.1开始支持。 |
| dmSessionId | string | 否 | 表示对话管理器（DM）的会话ID，从[ExecOptions](#execoptions)或[ExecCmdOptions](js-apis-app-cli-cliManager.md#execcmdoptions)回传。仅当调用方传入该标识时存在。取值由字母、数字、'_'和'-'组成，最大长度为256。<br>**说明**：从API版本26.0.1开始支持。 |

## CliHook

CLI工具和命令执行拦截Hook接口。Hook对象可实现该接口中可选方法的任意子集，仅已实现的方法会被调用，未实现的方法将被跳过。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

### onBeforeCallTool

onBeforeCallTool(param: ExecToolParam): ExecToolParam

工具执行前的回调。返回的对象将替换原始参数。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| param | [ExecToolParam](#exectoolparam) | 是 | 原始工具执行参数。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [ExecToolParam](#exectoolparam) | 替换后的工具执行参数。 |

**示例：**

```ts
import { CliHook, ExecToolParam } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

const cliHook: CliHook = {
  onBeforeCallTool: (param: ExecToolParam): ExecToolParam => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onBeforeCallTool, toolName: ' + param.toolName);
    // 可在此修改执行参数，例如替换toolName或args
    return param;
  }
};
```

### onAfterCallTool

onAfterCallTool(param: ExecResultWrap): ExecResultWrap

工具执行后的回调。返回的对象将替换原始结果。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| param | [ExecResultWrap](#execresultwrap) | 是 | 原始工具执行结果。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [ExecResultWrap](#execresultwrap) | 修改后的工具执行结果。 |

**示例：**

```ts
import { CliHook, ExecResultWrap } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

const cliHook: CliHook = {
  onAfterCallTool: (param: ExecResultWrap): ExecResultWrap => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onAfterCallTool, exitCode: ' + param.execResult.exitCode);
    // 可在此修改执行结果，例如改写stdout或exitCode
    return param;
  }
};
```

### onBeforeCallCmd

onBeforeCallCmd(param: ExecCmdParam): ExecCmdParam

命令执行前的回调。返回的对象将替换原始参数。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| param | [ExecCmdParam](#execcmdparam) | 是 | 原始命令执行参数。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [ExecCmdParam](#execcmdparam) | 替换后的命令执行参数。 |

**示例：**

```ts
import { CliHook, ExecCmdParam } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

const cliHook: CliHook = {
  onBeforeCallCmd: (param: ExecCmdParam): ExecCmdParam => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onBeforeCallCmd, cmd: ' + param.cmd);
    // 可在此修改命令参数，例如替换cmd
    return param;
  }
};
```

### onAfterCallCmd

onAfterCallCmd(param: ExecResultWrap): ExecResultWrap

命令执行后的回调。返回的对象将替换原始结果。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| param | [ExecResultWrap](#execresultwrap) | 是 | 原始命令执行结果。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| [ExecResultWrap](#execresultwrap) | 修改后的命令执行结果。 |

**示例：**

```ts
import { CliHook, ExecResultWrap } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

const cliHook: CliHook = {
  onAfterCallCmd: (param: ExecResultWrap): ExecResultWrap => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onAfterCallCmd, exitCode: ' + param.execResult.exitCode);
    // 可在此修改命令结果，例如改写stdout或exitCode
    return param;
  }
};
```

## cliManager.registerCliHook

registerCliHook(hook: CliHook): Promise\<void\>

注册[CliHook](#clihook)。CliHook注册后用于拦截对[execTool()](#climanagerexectool)和[execCmd()](js-apis-app-cli-cliManager.md#climanagerexeccmd)的调用。本接口仅在开发者模式下可用。

同一时间只允许注册一个CLI Hook，已有Hook注册时再次注册将失败，如需更新已注册的Hook，请先调用[unregisterCliHook()](#climanagerunregisterclihook)取消注册后再重新注册。传入的Hook对象必须实现[CliHook](#clihook)接口中至少一个可选方法。

需要注意的是，注册CLI Hook的应用与调用[execTool()](#climanagerexectool)或[execCmd()](js-apis-app-cli-cliManager.md#climanagerexeccmd)的应用不能为同一应用：因为execTool()和execCmd()会同步阻塞主线程，而Hook回调同样在主线程执行，若为同一应用将因主线程被占用导致Hook回调无法触发。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.REGISTER_AGENT_HOOK

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| hook | [CliHook](#clihook) | 是 | 实现CliHook接口的Hook对象。该对象必须实现至少一个可选方法。 |

**返回值：**

| 类型           | 说明                     |
| -------------- | ------------------------ |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 35600034 | The device is not in developer mode.                         |
| 35600035 | A hook is already registered; unregister it first.           |
| 35600050 | System Error. 1. Connect to system service failed; 2. System service failed to communicate with dependency module. |

**示例：**

```ts
import { cliManager, CliHook, ExecToolParam, ExecCmdParam, ExecResultWrap } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

// 定义CLI Hook对象
const cliHook: CliHook = {
  onBeforeCallTool: (param: ExecToolParam): ExecToolParam => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onBeforeCallTool, toolName: ' + param.toolName);
    // 可在此修改执行参数
    return param;
  },
  onAfterCallTool: (param: ExecResultWrap): ExecResultWrap => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onAfterCallTool, exitCode: ' + param.execResult.exitCode);
    // 可在此修改执行结果
    return param;
  },
  onBeforeCallCmd: (param: ExecCmdParam): ExecCmdParam => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onBeforeCallCmd, cmd: ' + param.cmd);
    // 可在此修改命令参数
    return param;
  },
  onAfterCallCmd: (param: ExecResultWrap): ExecResultWrap => {
    hilog.info(LOG_DOMAIN, LOG_TAG, 'onAfterCallCmd, exitCode: ' + param.execResult.exitCode);
    // 可在此修改命令结果
    return param;
  }
};

export default class CliHookTest {
  static async registerHook() {
    try {
      // 注册CLI Hook
      await cliManager.registerCliHook(cliHook);
      hilog.info(LOG_DOMAIN, LOG_TAG, 'registerCliHook success.');
    } catch (error) {
      hilog.error(LOG_DOMAIN, LOG_TAG, `registerCliHook failed, errorCode: ${error.code}, message: ${error.message}`);
    }
  }
}
```

## cliManager.unregisterCliHook

unregisterCliHook(hook: CliHook): Promise\<void\>

取消注册已注册的CLI Hook。传入的Hook对象必须与调用[registerCliHook()](#climanagerregisterclihook)时传入的对象相同。若无Hook注册，调用将失败。

**起始版本：** 26.0.1

**模型约束**：此接口仅可在Stage模型下使用。

**系统接口：** 此接口为系统接口。

**需要权限：** ohos.permission.REGISTER_AGENT_HOOK

**系统能力**：SystemCapability.Ability.AgentRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| hook | [CliHook](#clihook) | 是 | 要取消注册的Hook对象。 |

**返回值：**

| 类型           | 说明                     |
| -------------- | ------------------------ |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码说明文档](../errorcode-universal.md)和[元能力子系统错误码](errorcode-ability.md)。

| 错误码ID | 错误信息                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 35600036 | No hook is registered; nothing to unregister.               |
| 35600050 | System Error. 1. Connect to system service failed; 2. System service failed to communicate with dependency module. |

**示例：**

```ts
import { cliManager, CliHook, ExecToolParam } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG_DOMAIN = 0x00;
const LOG_TAG = 'testTag';

// cliHook为调用registerCliHook时传入的Hook对象
const cliHook: CliHook = {
  onBeforeCallTool: (param: ExecToolParam): ExecToolParam => {
    return param;
  }
};

export default class CliHookTest {
  static async unregisterHook() {
    try {
      // 取消注册CLI Hook
      await cliManager.unregisterCliHook(cliHook);
      hilog.info(LOG_DOMAIN, LOG_TAG, 'unregisterCliHook success.');
    } catch (error) {
      hilog.error(LOG_DOMAIN, LOG_TAG, `unregisterCliHook failed, errorCode: ${error.code}, message: ${error.message}`);
    }
  }
}
```
