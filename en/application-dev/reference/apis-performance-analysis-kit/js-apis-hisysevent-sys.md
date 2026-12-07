# @ohos.hiSysEvent (System Event Logging) (System API)

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @buzhenwang-->
<!--Designer: @tangyyan-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=89a5a7ec320c42c9e5b9ebdc2cc2675940fb4332 translatedAt=2026-12-01T02:36:04.511Z pushedAt=2026-12-07T03:29:14.600Z nl=1 -->

This module provides the event logging capability, including instrumentation of system events, subscription to system events persisted to disk, and querying of system events that have been persisted to disk. It can be used in scenarios such as system fault diagnosis, performance monitoring, and user behavior analysis, helping developers quickly locate and resolve issues and improving system observability and O&M efficiency.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> - The APIs provided by this module are system APIs.

## Modules to Import

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
```

## EventType

Enumerates event types.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Value| Description|
| -------- | -------- | -------- |
| FAULT | 1 | Error event.|
| STATISTIC | 2 | Statistic event.|
| SECURITY | 3 | Security event.|
| BEHAVIOR | 4 | User behavior event.|

## SysEventInfo

Defines a system event.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| domain | string | No| No| Event domain.|
| name | string | No| No| Event name.|
| eventType | [EventType](#eventtype) | No| No| Event type.|
| params | object | No | Yes | Event parameters. The parameters must meet the requirements for validation, string type parameter size limits, total parameter count limits, and array type parameter count limits. For details, see [System Event Error Codes](errorcode-hisysevent-sys.md): 11200001-11200054. |


## hiSysEvent.write

write(info: SysEventInfo, callback: AsyncCallback&lt;void&gt;): void

Receives an object of the [SysEventInfo](#syseventinfo) type as an event parameter for system event logging. This API uses an asynchronous callback to return the result. It is applicable to scenarios where system events need to be logged asynchronously to avoid blocking the main thread, and can improve application response performance.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name   | Type                     | Mandatory| Description                                                        |
| --------- | ------------------------- | ---- | ------------------------------------------------------------ |
| info | [SysEventInfo](#syseventinfo) | Yes | System event information object, which contains the event domain, event name, event type, and event parameters. |
| callback  | AsyncCallback&lt;void&gt; | Yes | Callback used to process the return value of the API.<br>- **0** indicates that the event validation succeeds and the event is asynchronously written to the event file;<br>- a positive value indicates that an exception occurs during event Logging, but the event can still be written normally;<br>- a negative value indicates that event Logging fails. |

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200001 | Invalid event domain.                                                                                                                           |
| 11200002 | Invalid event name.                                                                                                                             |
| 11200003 | Abnormal environment.                                                                                                                           |
| 11200004 | The event length exceeds the limit.                                                                                                             |
| 11200051 | Invalid event parameter.                                                                                                                        |
| 11200052 | The size of the event parameter of the string type exceeds the limit.                                                                           |
| 11200053 | The number of event parameters exceeds the limit.                                                                                               |
| 11200054 | The number of event parameters of the array type exceeds the limit.                                                                             |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let customizedParams: Record<string, string | number> = {
    'PID': 487,
    'UID': 103,
    'PACKAGE_NAME': "com.ohos.hisysevent.test",
    'PROCESS_NAME': "syseventservice",
    'MSG': "no msg."
  };
  let eventInfo: hiSysEvent.SysEventInfo = {
    domain: "RELIABILITY",
    name: "STACK",
    eventType: hiSysEvent.EventType.FAULT,
    params: customizedParams
  };
  hiSysEvent.write(eventInfo, (err: BusinessError) => {
    // Handle the operation after the event is written successfully.
  });
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```


## hiSysEvent.write

write(info: SysEventInfo): Promise&lt;void&gt;

Receives an object of the [SysEventInfo](#syseventinfo) type as an event parameter for system event logging. This API uses a promise to return the result. It is applicable to scenarios where chained calls are required to handle asynchronous results, and can make the code more concise and elegant.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name   | Type                   | Mandatory| Description|
| --------- | ----------------------- | ---- | --------------- |
| info | [SysEventInfo](#syseventinfo) | Yes  | System event information.|

**Return value**

| Type               | Description                                                        |
| ------------------- | ------------------------------------------------------------ |
| Promise&lt;void&gt; | Promise used to return the result. The callback for successful writing is processed in its **then()** method, and the callback for failed writing is processed in its **catch()** method. |

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200001 | Invalid event domain.                                                                                                                           |
| 11200002 | Invalid event name.                                                                                                                             |
| 11200003 | Abnormal environment.                                                                                                                           |
| 11200004 | The event length exceeds the limit.                                                                                                             |
| 11200051 | Invalid event parameter.                                                                                                                        |
| 11200052 | The size of the event parameter of the string type exceeds the limit.                                                                           |
| 11200053 | The number of event parameters exceeds the limit.                                                                                               |
| 11200054 | The number of event parameters of the array type exceeds the limit.                                                                             |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let customizedParams: Record<string, string | number> = {
    'PID': 487,
    'UID': 103,
    'PACKAGE_NAME': "com.ohos.hisysevent.test",
    'PROCESS_NAME': "syseventservice",
    'MSG': "no msg."
  };
  let eventInfo: hiSysEvent.SysEventInfo = {
    domain: "RELIABILITY",
    name: "STACK",
    eventType: hiSysEvent.EventType.FAULT,
    params: customizedParams
  };
  // Use the Promise method to write a system event, handle the success event in then, and handle the error in catch.
  hiSysEvent.write(eventInfo).then(
    () => {
      // Handle the operation after the event is written successfully.
    }
  ).catch(
    (err: BusinessError) => {
      // Capture and print error information.
      console.error(`error code: ${err.code}, error msg: ${err.message}`);
    }
  );
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## RuleType

Enumerates matching rule types.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Value| Description|
| -------- | -------- | -------- |
| WHOLE_WORD | 1 | Whole word matching.|
| PREFIX | 2 | Prefix matching.|
| REGULAR | 3 | Regular expression matching.|

## WatchRule

Defines event subscription rules.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| domain | string | No| No| Event domain.|
| name | string | No| No| Event name.|
| tag | string | No | Yes | Event tag. If omitted, an empty string is used as the default value. |
| ruleType | [RuleType](#ruletype) | No| No| Matching rule type.|

## Watcher

Defines a watcher for event subscription.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| rules | [WatchRule](#watchrule)[] | No| No| Array of matching event subscription rules.|
| onEvent | function | No | No | Callback method for subscribing to events (info: [SysEventInfo](#syseventinfo)) => void. This callback is invoked when a subscribed event occurs, and it receives the subscribed [SysEventInfo](#syseventinfo) to process the subscribed event data.|
| onServiceDied | function | No | No | Callback method invoked when the system event service is closed () => void. It is triggered when the system event service is closed or stopped abnormally, and is used to handle service exceptions (such as logging, resubscribing to events, etc.). |

## hiSysEvent.addWatcher

addWatcher(watcher: Watcher): void

Subscribes to system events, receiving an object of type [Watcher](#watcher) as the event parameter. Applicable to scenarios that require real-time monitoring of system events.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name| Type| Mandatory| Description|
| ------ | ----------------------------- | ---- | ------------------------ |
| watcher | [Watcher](#watcher) | Yes| Watcher for event subscription.|

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200101 | The number of watchers exceeds the limit.                                                                                                       |
| 11200102 | The number of watch rules exceeds the limit.                                                                                                    |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

let watchRules: hiSysEvent.WatchRule[] = [{
    domain: "RELIABILITY",
    name: "STACK",
    tag: "STABILITY",
    ruleType: hiSysEvent.RuleType.WHOLE_WORD,
  } as hiSysEvent.WatchRule];
let watcher: hiSysEvent.Watcher = {
  rules: watchRules,
  onEvent: (info: hiSysEvent.SysEventInfo) => {
    // Handle the subscribed system events.
  },
  onServiceDied: () => {
    // Handle system event service exceptions.
  }
};
try {
  hiSysEvent.addWatcher(watcher);
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## hiSysEvent.removeWatcher

removeWatcher(watcher: Watcher): void

Unsubscribes from system events, accepting a [Watcher](#watcher) object as the event parameter. This applies to scenarios where you no longer need to monitor certain events. After successful unsubscription, events from that subscriber will no longer be received.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name| Type | Mandatory| Description |
| ------ | ------------- | ---- | ------------------------- |
| watcher | [Watcher](#watcher) | Yes| Watcher for event subscription.|

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200201 | The watcher does not exist.                                                                                                                     |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

let watchRules: hiSysEvent.WatchRule[] = [{
    domain: "RELIABILITY",
    name: "STACK",
    tag: "STABILITY",
    ruleType: hiSysEvent.RuleType.WHOLE_WORD,
  } as hiSysEvent.WatchRule ];
let watcher: hiSysEvent.Watcher = {
  rules: watchRules,
  onEvent: (info: hiSysEvent.SysEventInfo) => {
    // Handle the subscribed system events.
  },
  onServiceDied: () => {
    // Handle system event service exceptions.
  }
};
try {
  hiSysEvent.addWatcher(watcher);
  hiSysEvent.removeWatcher(watcher);
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## QueryArg

Defines arguments for an event query.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| beginTime | number | No | No | Start time of the system events to query (13-digit timestamp), which is the number of milliseconds elapsed since 00:00:00 on January 1, 1970. The value -1 indicates that the start time is not limited. When used together with **endTime**, the intersection of the two is taken. It is recommended that you set a reasonable time range to optimize query performance. |
| endTime | number | No | No | End time of the system events to query (13-digit timestamp), which is the number of milliseconds elapsed since 00:00:00 on January 1, 1970. The value -1 indicates that the end time is not limited. When used together with **beginTime**, the intersection of the two is taken. It is recommended that you set a reasonable time range to optimize query performance. |
| maxEvents | number | No | No | Maximum number of system events to query. It is recommended that you set a reasonable value to optimize query performance. |
| fromSeq<sup>10+</sup> | number | No | Yes | Start sequence number of the system events to query. The default value is **-1**, which indicates that the start sequence number is not limited. When used together with **toSeq**, the intersection of the two is taken. It is recommended that you set a reasonable sequence range to optimize query performance. |
| toSeq<sup>10+</sup> | number | No | Yes | End sequence number of the system events to query. The default value is **-1**, which indicates that the end sequence number is not limited. When used together with **fromSeq**, the intersection of the two is taken. It is recommended that you set a reasonable sequence range to optimize query performance. |

## QueryRule

Defines event query rules.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| domain | string | No| No| Event domain.|
| names | string[] | No| No| Array of event names. A **QueryRule** object contains multiple system event names.|
| condition<sup>10+</sup> | string | No | Yes | Additional parameter condition of the event. Format: {"version":"V1","condition":{"and":[{"param":"parameter","op":"operator","value":"comparison value"}]}}.<br>param: specifies the key value of the event parameter, which is of the string type.<br>op: supported operators include =, !=, <, <=, >, and >=.<br>**value**: comparison value, which can be of the string, number, or other type.<br>Multiple conditions can be configured in the "and" array, and the query result is the intersection of these conditions. It is recommended that you avoid configuring too many complex conditions to optimize query performance. By default, if this parameter is not passed, no additional parameter filtering is performed. |

## Querier

Defines an event query instance.

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

| Name| Type| Read-Only| Optional| Description|
| -------- | -------- | -------- | -------- | -------- |
| onQuery | function | No | No | Callback invoked to return the queried system events (infos: [SysEventInfo](#syseventinfo)[]) => void. Triggered when system events are queried (may be called multiple times). The callback receives the array of queried [SysEventInfo](#syseventinfo) objects to process the query results.|
| onComplete | function | No | No | Callback for query result statistics (reason: number, total: number) => void. Triggered when the query is complete (called only once). The callback receives the query result statistics: **reason** indicates the reason for query completion (such as query success or query timeout), and **total** indicates the total number of queried events.|

## hiSysEvent.query

query(queryArg: QueryArg, rules: QueryRule[], querier: Querier): void

Queries system events. Supports matching queries by time range, event domain, event name, and other query conditions.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name| Type| Mandatory| Description|
| ------ | ----------------------------- | ---- | ------------------------ |
| queryArg | [QueryArg](#queryarg) | Yes  | Arguments for event query.|
| rules | [QueryRule](#queryrule)[] | Yes  | Array of event query rules.|
| querier | [Querier](#querier) | Yes  | Event query instance.|

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200301 | The number of query rules exceeds the limit.                                                                                                    |
| 11200302 | Invalid query rule.                                                                                                                             |
| 11200303 | The number of concurrent queriers exceeds the limit.                                                                                            |
| 11200304 | The query frequency exceeds the limit.                                                                                                          |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let customizedParams: Record<string, string | number> = {
    'PID': 487,
    'UID': 103,
    'PACKAGE_NAME': "com.ohos.hisysevent.test",
    'PROCESS_NAME': "syseventservice",
    'MSG': "no msg."
  };
  let eventInfo: hiSysEvent.SysEventInfo = {
    domain: "RELIABILITY",
    name: "STACK",
    eventType: hiSysEvent.EventType.FAULT,
    params: customizedParams
  };
  hiSysEvent.write(eventInfo, (err: BusinessError) => {
    // Handle the operation after the event is written successfully.
  });

  let queryArg: hiSysEvent.QueryArg = {
    beginTime: -1,
    endTime: -1,
    maxEvents: 5,
  };
  let queryRules: hiSysEvent.QueryRule[] = [{
    domain: "RELIABILITY",
    names: ["STACK"],
    condition: '{"version":"V1","condition":{"and":[{"param":"PID","op":"=","value":487},{"param":"PROCESS_NAME","op":"=","value":"syseventservice"}]}}'
  } as hiSysEvent.QueryRule];
  let querier: hiSysEvent.Querier = {
    onQuery: (infos: hiSysEvent.SysEventInfo[]) => {
      // Handle the queried system event infos.
    },
    onComplete: (reason: number, total: number) => {
      // Handle the end of the query.
    }
  };
  hiSysEvent.query(queryArg, queryRules, querier);
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## hiSysEvent.exportSysEvents<sup>10+</sup>

exportSysEvents(queryArg: QueryArg, rules: QueryRule[]): number

Exports system events in batches, writing them to a fixed directory in the application sandbox (**/data/storage/el2/base/cache/hiview/event/**). After a successful call, the interface call timestamp is returned, which can be used to locate the exported event files.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name  | Type                     | Mandatory| Description                                      |
| -------- | ------------------------- | ---- | ------------------------------------------ |
| queryArg | [QueryArg](#queryarg)     | Yes  | Event query parameters for the export.                  |
| rules    | [QueryRule](#queryrule)[] | Yes  | Array of event query rules for the export.|

**Return value**

| Type  | Description            |
| ------ | ---------------- |
| number | Timestamp of the API call, in milliseconds (ms). |

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200301 | The number of query rules exceeds the limit.                                                                                                    |
| 11200302 | Invalid query rule.                                                                                                                             |
| 11200304 | The query frequency exceeds the limit.                                                                                                          |

**Example**

```ts
import { fileIo } from '@kit.CoreFileKit';
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let customizedParams: Record<string, string | number> = {
    'PID': 487,
    'UID': 103,
    'PACKAGE_NAME': "com.ohos.hisysevent.test",
    'PROCESS_NAME': "syseventservice",
    'MSG': "no msg."
  };
  let eventInfo: hiSysEvent.SysEventInfo = {
    domain: "RELIABILITY",
    name: "STACK",
    eventType: hiSysEvent.EventType.FAULT,
    params: customizedParams
  };
  hiSysEvent.write(eventInfo, (err: BusinessError) => {
    // Handle the operation after the event is written successfully.
  });

  let queryArg: hiSysEvent.QueryArg = {
    beginTime: -1,
    endTime: -1,
    maxEvents: 1,
  };
  let queryRules: hiSysEvent.QueryRule[] = [{
    domain: "RELIABILITY",
    names: ["STACK"],
  } as hiSysEvent.QueryRule];
  let time = hiSysEvent.exportSysEvents(queryArg, queryRules);
  console.info(`receive export task time is : ${time}`);

  // Wait for the file write to complete before reading. (It is recommended to confirm by listening to file system events or polling the file size.)
  setTimeout(() => {
    let eventDir = '/data/storage/el2/base/cache/hiview/event';
    let filenames = fileIo.listFileSync(eventDir);
    for (let i = 0; i < filenames.length; i++) {
      if (filenames[i].indexOf(time.toString()) != -1) {
        let res = fileIo.readTextSync(eventDir + '/' + filenames[i]);
        let events: string = JSON.parse('[' + res.slice(0, res.length - 1) + ']');
        console.info("read file end, events is :" + JSON.stringify(events));
      }
    }
  }, 10000);
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## hiSysEvent.subscribe<sup>10+</sup>

subscribe(rules: QueryRule[]): number

Subscribes to real-time system events (events must meet the constraint of low frequency or sporadic occurrence). When an event occurs, it is immediately written to a fixed directory in the application sandbox (**/data/storage/el2/base/cache/hiview/event/**) in file format. It is used for real-time monitoring of critical system events and alerting, such as performance anomaly alerts and security event monitoring. It is suitable for low-frequency or sporadic critical events; high-frequency events are not recommended.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Parameters**

| Name| Type                     | Mandatory| Description                                      |
| ------ | ------------------------- | ---- | ------------------------------------------ |
| rules  | [QueryRule](#queryrule)[] | Yes  | Array of event query rules for the subscription.|

**Return value**

| Type  | Description            |
| ------ | ---------------- |
| number | Timestamp of the API call, in milliseconds (ms). |

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200301 | The number of query rules exceeds the limit.                                                                                                    |
| 11200302 | Invalid query rule.                                                                                                                             |

**Example**

```ts
import { fileIo } from '@kit.CoreFileKit';
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let rules: hiSysEvent.QueryRule[] = [{
    domain: "RELIABILITY",
    names: ["STACK"],
  } as hiSysEvent.QueryRule,
  {
    domain: "BUNDLE_MANAGER",
    names: ["BUNDLE_UNINSTALL"],
  } as hiSysEvent.QueryRule];
  hiSysEvent.subscribe(rules);

  let customizedParams: Record<string, string | number> = {
    'PID': 487,
    'UID': 103,
    'PACKAGE_NAME': "com.ohos.hisysevent.test",
    'PROCESS_NAME': "syseventservice",
    'MSG': "no msg."
  };
  let eventInfo: hiSysEvent.SysEventInfo = {
    domain: "RELIABILITY",
    name: "STACK",
    eventType: hiSysEvent.EventType.FAULT,
    params: customizedParams
  };
  hiSysEvent.write(eventInfo, (err: BusinessError) => {
    // Handle the operation after the event is written successfully.
  });

  // Wait for the file write to complete and then read it. (It is recommended to confirm by listening to file system events or polling the file size.)
  setTimeout(() => {
    let eventDir = '/data/storage/el2/base/cache/hiview/event';
    let filenames = fileIo.listFileSync(eventDir);
    for (let i = 0; i < filenames.length; i++) {
      let res = fileIo.readTextSync(eventDir + '/' + filenames[i]);
      let events: string = JSON.parse('[' + res.slice(0, res.length - 1) + ']');
      console.info("read file end, events is :" + JSON.stringify(events));
    }
  }, 10000);
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

## hiSysEvent.unsubscribe<sup>10+</sup>

unsubscribe(): void

Unsubscribes from all real-time system events. After the unsubscription succeeds, real-time events will no longer be received. This API is applicable to scenarios where real-time event subscription is no longer needed, and it can release subscription resources and reduce resource usage.

**Required permission**: ohos.permission.READ_DFX_SYSEVENT

**System capability**: SystemCapability.HiviewDFX.HiSysEvent

**System API**: This is a system API.

**Error codes**

For details about the following error codes, see [HiSysEvent Error Codes](errorcode-hisysevent-sys.md).

| ID| Error Message|
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 201      | Permission denied. An attempt was made to read system event forbidden by permission: ohos.permission.READ_DFX_SYSEVENT.                         |
| 202      | System API is not allowed called by Non-system application.                                                                                     |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 11200305 | Unsubscription failed.                                                                                                                          |

**Example**

```ts
import { hiSysEvent } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  let rules: hiSysEvent.QueryRule[] = [{
    domain: "RELIABILITY",
    names: ["STACK"],
  } as hiSysEvent.QueryRule,
  {
    domain: "BUNDLE_MANAGER",
    names: ["BUNDLE_UNINSTALL"],
  } as hiSysEvent.QueryRule];
  hiSysEvent.subscribe(rules);
  hiSysEvent.unsubscribe();
} catch (err) {
  // Capture and print error information.
  console.error(`error code: ${(err as BusinessError).code}, error msg: ${(err as BusinessError).message}`);
}
```

