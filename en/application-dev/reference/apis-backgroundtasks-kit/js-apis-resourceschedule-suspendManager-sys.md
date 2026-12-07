# @ohos.resourceschedule.suspendManager (Suspension Management Module) (System API)

<!--Kit: Background Tasks Kit-->
<!--Subsystem: ResourceSchedule-->
<!--Owner: @xufu7-->
<!--Designer: @zhouben25-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=a56d7bc91426189434e48aad3c0897d2b81a82a2 translatedAt=2026-12-03T10:55:25.367Z pushedAt=2026-12-04T06:53:12.962Z nl=1 -->

This module provides APIs for querying application states and registering listeners. These APIs can be used to listen for changes in the application frozen state and query the current frozen state of applications based on a list of process PIDs.

>  **NOTE**
>
> The APIs of this module are system APIs.

**Since:** 26.1.0

## Modules to Import

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';
```

## suspendManager.registerSuspendStateObserver

registerSuspendStateObserver(observer: SuspendStateObserver, stateList: Array&lt;FreezeState&gt;, pidList?: Array&lt;number&gt;): void

Registers a suspension state observer to listen for changes in the application frozen state.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**Required permission:** ohos.permission.GET_SUSPEND_STATE

**System API:** This is a system API.

**Parameters**

| Name      | Type                   | Mandatory   | Description                             |
| -------- | -------------------- | ---- | ------------------------------ |
| observer |[SuspendStateObserver](#suspendstateobserver)| Yes    | Observer to register. |
| stateList |Array&lt;[FreezeState](#freezestate)&gt; | Yes    | List of states to subscribe to. |
| pidList |Array&lt;number&gt; | No    | Optional process IDs to filter. If this parameter is not specified or null, state changes of all processes trigger the callback. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [suspendManager Error Codes](errorcode-suspendManager.md).

| ID  | Error Message             |
| ---- | --------------------- |
| 201  | Permission verification failed. The application does not have the permission required to call the API |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 31800005 | Parameter error. |
| 31800006 | Failed to get suspend manager service. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

let observer: suspendManager.SuspendStateObserver = {
  onActive: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onActive, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onDoze: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onDoze, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onFrozen: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onFrozen, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  }
};
try {
    let stateList: Array<suspendManager.FreezeState> = [suspendManager.FreezeState.FROZEN];
    suspendManager.registerSuspendStateObserver(observer, stateList);
    console.info(`Operation registerSuspendStateObserver succeeded.`);
} catch (error) {
    console.error(`registerSuspendStateObserver failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
}
```

## suspendManager.unregisterSuspendStateObserver

unregisterSuspendStateObserver(observer: SuspendStateObserver): void

Unregisters the suspension state observer registered previously.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**Required permission:** ohos.permission.GET_SUSPEND_STATE

**System API:** This is a system API.

**Parameters**

| Name      | Type                   | Mandatory   | Description                             |
| -------- | -------------------- | ---- | ------------------------------ |
| observer |[SuspendStateObserver](#suspendstateobserver)| Yes    | Observer to unregister. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [suspendManager Error Codes](errorcode-suspendManager.md).

| ID  | Error Message             |
| ---- | --------------------- |
| 201  | Permission verification failed. The application does not have the permission required to call the API |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 31800005 | Parameter error. |
| 31800006 | Failed to get suspend manager service. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

let observer: suspendManager.SuspendStateObserver = {
  onActive: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onActive, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onDoze: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onDoze, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onFrozen: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onFrozen, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  }
};
try {
    suspendManager.unregisterSuspendStateObserver(observer);
    console.info(`Operation unregisterSuspendStateObserver succeeded.`);
} catch (error) {
    console.error(`unregisterSuspendStateObserver failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
}
```

## suspendManager.getSuspendStateByPidList

getSuspendStateByPidList(pidList: Array&lt;number&gt;): Array&lt;FreezeState&gt;

Obtains the frozen state of a process based on its PID.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**Required permission:** ohos.permission.GET_SUSPEND_STATE

**System API:** This is a system API.

**Parameters**

| Name      | Type                   | Mandatory   | Description                             |
| -------- | -------------------- | ---- | ------------------------------ |
| pidList |Array&lt;number&gt; | Yes    | PID list to query. The value must be a positive integer. |

**Return value**

| Type                    | Description                                       |
| --------------------- | ---------------------------------------- |
| Array&lt;[FreezeState](#freezestate)&gt; | List of frozen states. If no matching state is found, an empty array is returned. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [suspendManager Error Codes](errorcode-suspendManager.md).

| ID  | Error Message             |
| ---- | --------------------- |
| 201  | Permission verification failed. The application does not have the permission required to call the API |
| 202 | Permission verification failed. A non-system application calls a system API. |
| 31800005 | Parameter error. |
| 31800006 | Failed to get suspend manager service. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { process } from '@kit.ArkTS';

let pidList: Array<number> = [process.pid];
try {
  let stateList: Array<suspendManager.FreezeState> = suspendManager.getSuspendStateByPidList(pidList);
  console.info('getSuspendStateByPidList result: ' + JSON.stringify(stateList));
} catch (error) {
  console.error(`getSuspendStateByPidList failed. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
}
```

## SuspendStateObserver

Defines the suspension state observer.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**System API:** This is a system API.

### onActive

onActive(pidList: Array&lt;number&gt;, uid: number): void

Called when the application state changes to the active state.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**System API:** This is a system API.

**Parameters**

| Name  | Type      | Mandatory   | Description                |
|------| ------- | ---- |-------------------|
| pidList | Array&lt;number&gt; | Yes    | List of PIDs corresponding to the UID that changes to the active state. |
| uid | number | Yes    | UID of the application that changes to the active state. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';

let observer: suspendManager.SuspendStateObserver = {
  onActive: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onActive, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onDoze: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onDoze, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onFrozen: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onFrozen, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  }
};
```

### onDoze

onDoze(pidList: Array&lt;number&gt;, uid: number): void

Called when the application enters the dozed state.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**System API:** This is a system API.

**Parameters**

| Name  | Type      | Mandatory   | Description                |
|------| ------- | ---- |-------------------|
| pidList | Array&lt;number&gt; | Yes    | List of PIDs corresponding to the UID that is dozed. |
| uid | number | Yes    | UID of the application that is dozed. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';

let observer: suspendManager.SuspendStateObserver = {
  onActive: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onActive, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onDoze: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onDoze, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onFrozen: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onFrozen, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  }
};
```

### onFrozen

onFrozen(pidList: Array&lt;number&gt;, uid: number): void

Called when the application is completely frozen.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**System API:** This is a system API.

**Parameters**

| Name  | Type      | Mandatory   | Description                |
|------| ------- | ---- |-------------------|
| pidList | Array&lt;number&gt;| Yes    | List of PIDs corresponding to the suspension UID. |
| uid | number | Yes    | UID of the frozen application. |

**Example**

```ts
import { suspendManager } from '@kit.BackgroundTasksKit';

let observer: suspendManager.SuspendStateObserver = {
  onActive: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onActive, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onDoze: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onDoze, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  },
  onFrozen: (pidList: Array<number>, uid: number) => {
    console.info('SUSPEND_MANAGER onFrozen, pidList: ' + JSON.stringify(pidList) + ', uid: ' + uid);
  }
};
```

## FreezeState

Enumerates the application states.

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.Resourceschedule.BackgroundProcessManager

**System API:** This is a system API.

|Name   |Value   |Description|
| ------------ | ------------ |--------------|
|ACTIVE    |0   |The application is in the active state.|
|DOZE    |1   |The application is in the dozed state. It has entered the freezing process but not completely frozen yet.|
|FROZEN     |2   |The application is in the frozen state.|
