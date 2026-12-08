# @ohos.hiviewdfx.hiAppEvent (应用事件打点)

<!--Kit: Performance Analysis Kit-->
<!--Subsystem: HiviewDFX-->
<!--Owner: @liujiaxing2024-->
<!--Designer: @jiangwenhao-->
<!--Tester: @gcw_KuLfPSbe-->
<!--Adviser: @jinqiuheng-->

本模块提供应用打点和事件订阅能力，包括事件存储、事件订阅、事件清理、打点配置等功能。HiAppEvent将应用运行过程中触发的事件信息统一归纳到[AppEventInfo](#appeventinfo)中，并将事件分为系统事件和应用事件两类。

系统事件来源于系统服务，是系统预先定义的事件，这类事件信息中的事件参数对象params包含的字段已由各系统事件定义，具体字段含义在各系统事件指南的介绍中，例如[崩溃事件介绍](../../dfx/hiappevent-watcher-crash-events.md)。

应用事件来源于应用，是应用开发者自己定义的事件，这类事件信息支持自定义后通过[Write](#hiappeventwrite-1)打点接口进行配置设定，具体字段含义可结合开发者需求展开。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
> - 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。


## 导入模块

```ts
import { hiAppEvent } from '@kit.PerformanceAnalysisKit';
```


## hiAppEvent.addWatcher

addWatcher(watcher: Watcher): AppEventPackageHolder

添加事件观察者。可通过事件观察者的回调函数监听事件。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名  | 类型                 | 必填 | 说明             |
| ------- | -------------------- | ---- | ---------------- |
| watcher | [Watcher](#watcher) | 是   | 事件观察者。 |

**返回值：**

| 类型                                             | 说明                                 |
| ------------------------------------------------ | ------------------------------------ |
| [AppEventPackageHolder](#appeventpackageholder) | 订阅数据持有者。订阅失败时返回null。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                        |
| -------- | ------------------------------- |
| 11102001 | Invalid watcher name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11102002 | Invalid filtering event domain. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11102003 | Invalid row value. Possibly caused by the row value is less than zero. |
| 11102004 | Invalid size value. Possibly caused by the size value is less than zero. |
| 11102005 | Invalid timeout value. Possibly caused by the timeout value is less than zero. |

> **注意：**
>
> addWatcher接口涉及I/O操作。在对性能敏感的业务场景中，开发者应根据实际需要确定该接口是在主线程还是在子线程中调用。
>
> 如果选择在子线程中调用addWatcher，需要确保该子线程在整个接口使用周期内不会被销毁，以免影响接口的正常工作。
>
> 可参考[Worker简介](../../arkts-utils/worker-introduction.md)，以实现在子线程中调用接口。
>
> 订阅接口addWatcher传入的名称name是唯一的，相同的name，后一次调用会覆盖前一次的订阅。

**示例：**

根据添加的事件观察者类型，目前有如下三种使用方法：

ArkTS-Dyn示例：

方法一：设置回调条件triggerCondition，实现onTrigger()回调。当满足回调条件时，系统将自动触发回调。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.addWatcher({
  name: "watcher1",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
  // 设置触发onTrigger回调的条件，这里是当满足事件总数量达到10个或事件总大小达到1000byte或事件发生超过30s时会触发回调
  triggerCondition: {
    row: 10,
    size: 1000,
    timeOut: 1
  },
  // 实现onTrigger回调，结合triggerCondition使用，满足回调条件触发回调，接收到回调通知后，使用takeNext()查询订阅的事件
  onTrigger: (curRow: number, curSize: number, holder: hiAppEvent.AppEventPackageHolder) => {
    if (holder == null) {
      hilog.error(0x0000, 'hiAppEvent', "holder is null");
      return;
    }
    hilog.info(0x0000, 'hiAppEvent', `curRow=${curRow}, curSize=${curSize}`);
    let eventPkg: hiAppEvent.AppEventPackage | null = null;
    while ((eventPkg = holder.takeNext()) != null) {
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.packageId=${eventPkg.packageId}`);
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.row=${eventPkg.row}`);
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.size=${eventPkg.size}`);
      for (const eventInfo of eventPkg.data) {
        hilog.info(0x0000, 'hiAppEvent', `eventPkg.data=${eventInfo}`);
      }
    }
  }
});
```

方法二：未设置回调条件参数，使用事件订阅返回的holder对象主动获取监听的事件。

针对异常退出时产生的崩溃事件（hiAppEvent.event.APP_CRASH）和应用冻屏事件（hiAppEvent.event.APP_FREEZE），系统捕获维测日志有一定耗时，典型情况下30s内完成，极端情况下2min左右完成。

在手动处理订阅事件的方法中，由于事件可能未生成或日志信息未抓取完成，建议在进程启动后延时重试调用takeNext()获取此类事件。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

let holder: hiAppEvent.AppEventPackageHolder = hiAppEvent.addWatcher({
  name: "watcher2",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
});
// 通过订阅数据持有者holder，主动获取崩溃事件
if (holder != null) {
  let eventPkg: hiAppEvent.AppEventPackage | null = null;
  while ((eventPkg = holder.takeNext()) != null) {
    hilog.info(0x0000, 'hiAppEvent', `eventPkg.packageId=${eventPkg.packageId}`);
    hilog.info(0x0000, 'hiAppEvent', `eventPkg.row=${eventPkg.row}`);
    hilog.info(0x0000, 'hiAppEvent', `eventPkg.size=${eventPkg.size}`);
    for (const eventInfo of eventPkg.data) {
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.data=${eventInfo}`);
    }
  }
}
```

方法三：实现onReceive()回调，当监听的事件发生后实时触发回调。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.addWatcher({
  name: "watcher3",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
  // 实现onReceive回调，监听到事件后实时回调
  onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
    hilog.info(0x0000, 'hiAppEvent', `domain=${domain}`);
    for (const eventGroup of appEventGroups) {
      hilog.info(0x0000, 'hiAppEvent', `eventName=${eventGroup.name}`);
      for (const eventInfo of eventGroup.appEventInfos) {
        hilog.info(0x0000, 'hiAppEvent', `event=${JSON.stringify(eventInfo)}`);
      }
    }
  }
});
```

ArkTS-Sta示例：

方法一：设置回调条件triggerCondition，实现onTrigger()回调。当满足回调条件时，系统将自动触发回调。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

hiAppEvent.addWatcher({
  name: "watcher1",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
  // 设置触发onTrigger回调的条件，这里是当满足事件总数量达到10个或事件总大小达到1000byte或事件发生超过30s时会触发回调
  triggerCondition: {
    row: 10,
    size: 1000,
    timeOut: 1
  },
  // 实现onTrigger回调，结合triggerCondition使用，满足回调条件触发回调，接收到回调通知后，使用takeNext()查询订阅的事件
  onTrigger: (curRow: int, curSize: int, holder: hiAppEvent.AppEventPackageHolder) => {
    if (holder == null) {
      hilog.error(0x0000, 'hiAppEvent', "holder is null");
      return;
    }
    hilog.info(0x0000, 'hiAppEvent', `curRow=${curRow}, curSize=${curSize}`);
    let eventPkg: hiAppEvent.AppEventPackage | null = null;
    while ((eventPkg = holder.takeNext()) !== null) {
      if (eventPkg !== null) {
        hilog.info(0x0000, 'hiAppEvent', `eventPkg.packageId=${eventPkg.packageId}`);
        hilog.info(0x0000, 'hiAppEvent', `eventPkg.row=${eventPkg.row}`);
        hilog.info(0x0000, 'hiAppEvent', `eventPkg.size=${eventPkg.size}`);
        for (const eventInfo of eventPkg.data) {
          hilog.info(0x0000, 'hiAppEvent', `eventPkg.data=${eventInfo}`);
        }
      }
    }
  }
});
```

方法二：未设置回调条件参数，使用事件订阅返回的holder对象主动获取监听的事件。

针对异常退出时产生的崩溃事件（hiAppEvent.event.APP_CRASH）和应用冻屏事件（hiAppEvent.event.APP_FREEZE），系统捕获维测日志有一定耗时，典型情况下30s内完成，极端情况下2min左右完成。

在手动处理订阅事件的方法中，由于事件可能未生成或日志信息未抓取完成，建议在进程启动后延时重试调用takeNext()获取此类事件。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

let holder: hiAppEvent.AppEventPackageHolder = hiAppEvent.addWatcher({
  name: "watcher2",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
});
// 通过订阅数据持有者holder，主动获取崩溃事件
if (holder != null) {
  let eventPkg: hiAppEvent.AppEventPackage | null = null;
  while ((eventPkg = holder.takeNext()) !== null) {
    if (eventPkg !== null) {
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.packageId=${eventPkg.packageId}`);
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.row=${eventPkg.row}`);
      hilog.info(0x0000, 'hiAppEvent', `eventPkg.size=${eventPkg.size}`);
      for (const eventInfo of eventPkg.data) {
        hilog.info(0x0000, 'hiAppEvent', `eventPkg.data=${eventInfo}`);
    }
    }
  }
}
```

方法三：实现onReceive()回调，当监听的事件发生后实时触发回调。
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.addWatcher({
  name: "watcher3",
  // 订阅过滤条件，这里是订阅了系统事件领域的应用崩溃事件
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
      names: [hiAppEvent.event.APP_CRASH]
    }
  ],
  // 实现onReceive回调，监听到事件后实时回调
  onReceive: (domain: string, appEventGroups: Array<hiAppEvent.AppEventGroup>) => {
    hilog.info(0x0000, 'hiAppEvent', `domain=${domain}`);
    for (const eventGroup of appEventGroups) {
      hilog.info(0x0000, 'hiAppEvent', `eventName=${eventGroup.name}`);
      for (const eventInfo of eventGroup.appEventInfos) {
        hilog.info(0x0000, 'hiAppEvent', `event=${JSON.stringify(eventInfo)}`);
      }
    }
  }
});
```


## hiAppEvent.removeWatcher

removeWatcher(watcher: Watcher): void

移除事件观察者。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名  | 类型                 | 必填 | 说明             |
| ------- | -------------------- | ---- | ---------------- |
| watcher | [Watcher](#watcher) | 是   | 事件观察者。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息              |
| -------- | --------------------- |
| 11102001 | Invalid watcher name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |

**示例：**

```ts
// 1. 定义一个事件观察者
let watcher: hiAppEvent.Watcher = {
  name: "watcher1",
}

// 2. 添加一个事件观察者来订阅事件
hiAppEvent.addWatcher(watcher);

// 3. 移除该事件观察者以取消订阅事件
hiAppEvent.removeWatcher(watcher);
```


## hiAppEvent.setEventParam<sup>12+</sup>

setEventParam(params: Record&lt;string, ParamType&gt;, domain: string, name?: string): Promise&lt;void&gt;

事件自定义参数设置方法，使用Promise方式作为异步回调。在同一生命周期中，可以通过事件领域和事件名称关联系统事件和应用事件。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：12

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型                           | 必填 | 说明           |
| ------ | ------------------------------ | ---- | -------------- |
| params | Record&lt;string, [ParamType](#paramtype12)&gt; | 是 | 事件自定义参数对象。参数名和参数值规格定义如下：<br>- 参数名为string类型，首字符必须为字母字符或$字符。中间字符必须为数字字符、字母字符或下划线字符。结尾字符必须为数字字符或字母字符。长度非空且不超过32个字符。<br>- 参数值为[ParamType](#paramtype12)类型，参数值长度需在1024个字符以内。<br>- 参数个数需在64个以内。 |
| domain | string                        | 是 | 事件领域。事件领域可支持关联应用事件和系统事件（hiAppEvent.domain.OS）。 |
| name   | string                        | 否 | 事件名称。默认为空字符串，空字符串表示关联事件领域下的所有事件名称。事件名称可支持关联应用事件和系统事件，其中系统事件仅支持关联：<br>- [崩溃事件](../../dfx/hiappevent-watcher-crash-events.md)（hiAppEvent.event.APP_CRASH）<br>- [应用冻屏事件](../../dfx/hiappevent-watcher-freeze-events.md)（hiAppEvent.event.APP_FREEZE）<br>- [资源泄漏事件](../../dfx/hiappevent-watcher-resourceleak-events.md)（hiAppEvent.event.RESOURCE_OVERLIMIT）。<br>**注意**：从API version 20开始，支持[资源泄漏事件](../../dfx/hiappevent-watcher-resourceleak-events.md)。 |

**返回值：**

| 类型                | 说明          |
| ------------------- | ------------- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                                      |
| -------- | --------------------------------------------- |
| 11100001 | Function disabled. Possibly caused by the param disable in ConfigOption is true. |
| 11101001 | Invalid event domain. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101002 | Invalid event name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101004 | Invalid string length of the event parameter. |
| 11101005 | Invalid event parameter name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101007 | The number of parameter keys exceeds the limit. |

**示例：**

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "int_data": 100,
  "str_data": "strValue",
};

// 给应用事件追加自定义参数
hiAppEvent.setEventParam(params, "test_domain", "test_event").then(() => {
  hilog.info(0x0000, 'hiAppEvent', `success to set event param`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', `code: ${err.code}, message: ${err.message}`);
});
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

let params: Record<string, hiAppEvent.ParamType> = {
  "int_data": 100,
  "str_data": "strValue"
};
// 给应用事件追加自定义参数
  hiAppEvent.setEventParam(params, hiAppEvent.domain.OS, hiAppEvent.event.APP_CRASH).then(() => {
    hilog.info(0x0000, 'hiAppEvent', `success to set event param`);
  }).catch((err: Error) => {
    const bErr = err as BusinessError;
    hilog.error(0x0000, 'hiAppEvent', `code: ${bErr.code}, message: ${bErr.message}`);
  });
```


## hiAppEvent.setEventConfig<sup>15+</sup>

setEventConfig(name: string, config: Record&lt;string, ParamType&gt;): Promise&lt;void&gt;

事件相关的配置参数设置方法，使用Promise方式作为异步回调。在同一生命周期中，可以通过事件名称，设置事件相关的配置参数。<br />不同的事件有不同的配置项，目前仅支持以下事件：
- MAIN_THREAD_JANK（参数配置详见[setEventConfig接口参数设置说明](../../dfx/hiappevent-watcher-mainthreadjank-events.md#seteventconfig接口参数设置说明)）
- APP_CRASH（参数配置详见[崩溃日志配置参数设置介绍](../../dfx/hiappevent-watcher-crash-events.md#自定义规格设置)）
- RESOURCE_OVERLIMIT（参数配置详见[资源泄漏事件检测](../../dfx/hiappevent-watcher-resourceleak-events.md#自定义规格设置)）

 > **说明：**
 >
 > 从API版本26.0.0开始，configEventPolicy已支持本接口所有设置，推荐使用[configEventPolicy](#hiappeventconfigeventpolicy22)。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 15开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：15

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型                           | 必填 | 说明           |
| ------ | ------------------------------ | ---- | -------------- |
| name   | string                        | 是 | 事件名称。 |
| config | Record<string, [ParamType](#paramtype12)> | 是 | 事件自定义参数对象。参数名和参数值规格定义如下：<br>- 参数名为string类型，要求非空，且参数名长度需在1024个字符以内。<br>- 参数值为ParamType类型，参数值长度需在1024个字符以内。 |

**返回值：**

| 类型                | 说明          |
| ------------------- | ------------- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                      |
| -------- | --------------------------------------------- |
| 401 | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

以下示例用于模拟配置MAIN_THREAD_JANK事件的采集堆栈自定义参数：

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let params: Record<string, hiAppEvent.ParamType> = {
  "log_type": "1",
  "sample_interval": "100",
  "ignore_startup_time": "11",
  "sample_count": "21",
  "report_times_per_app": "3"
};
hiAppEvent.setEventConfig(hiAppEvent.event.MAIN_THREAD_JANK, params).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `Successfully set sampling stack parameters.`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', `Failed to set sample stack value. Code: ${err.code}, message: ${err.message}`);
});
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

let params: Record<string, hiAppEvent.ParamType> = {
  "log_type": "1",
  "sample_interval": "100",
  "ignore_startup_time": "11",
  "sample_count": "21",
  "report_times_per_app": "3"
};
hiAppEvent.setEventConfig(hiAppEvent.event.MAIN_THREAD_JANK, params).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `Successfully set sampling stack parameters.`);
}).catch((err: Error) => {
  const bErr = err as BusinessError;
  hilog.error(0x0000, 'hiAppEvent', `Failed to set sample stack value. Code: ${bErr.code}, message: ${bErr.message}`);
});
```


## hiAppEvent.configEventPolicy<sup>22+</sup>

configEventPolicy(policy: EventPolicy): Promise&lt;void&gt;

系统事件相关的配置策略设置方法，使用Promise方式作为异步回调。

在同一生命周期中，可以通过配置策略设置系统事件相关的策略参数。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：22

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型                          | 必填 | 说明           |
| ------ | ---------------------------- | ---- | -------------- |
| policy | [EventPolicy](#eventpolicy22)  | 是   | 系统事件配置策略。 |

**返回值：**

| 类型                | 说明          |
| ------------------- | ------------ |
| Promise&lt;void&gt; | Promise对象，无返回结果。<br>各个事件的事件配置策略，详细规格见[EventPolicy](#eventpolicy22)类型说明。若配置策略设置有误，会导致接口返回失败。<br>- 参数规格设置有误，则在hilog日志输出相关错误信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                      |
| -------- | --------------------------------------------- |
| 401 | [Sync/Async] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

以下示例用于模拟设置MAIN_THREAD_JANK事件的配置策略：

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let policy: hiAppEvent.EventPolicy = {
  mainThreadJankPolicy:{
    logType: 1,
    sampleInterval: 100,
    ignoreStartupTime: 11,
    sampleCount: 21,
    reportTimesPerApp: 3,
    autoStopSampling: true,
    enableEventHandlerDump: true // 从API版本26.1.0开始支持，使能采集EventHandler任务队列信息
  }
};
hiAppEvent.configEventPolicy(policy).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `Successfully set main thread jank event policy.`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', `Failed to set main thread jank event policy. Code: ${err?.code}, message: ${err?.message}`);
});
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

let policy: hiAppEvent.EventPolicy = {
  mainThreadJankPolicy:{
    logType: 1,
    sampleInterval: 100,
    ignoreStartupTime: 11,
    sampleCount: 21,
    reportTimesPerApp: 3,
    autoStopSampling: true
  }
};
hiAppEvent.configEventPolicy(policy).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `Successfully set main thread jank event policy.`);
}).catch((err: Error) => {
  const bErr = err as BusinessError;
  hilog.error(0x0000, 'hiAppEvent', `Failed to set main thread jank event policy. Code: ${bErr.code}, message: ${bErr.message}`);
});
```

## Watcher

提供事件观察者的参数选项。用于配置和管理事件的观察者，实现对特定事件的监听和处理。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称             | 类型                                                |  只读  | 可选 | 说明                                                         |
| ---------------- | ----------------------------------------------------|------ | ---- | ------------------------------------------------------------ |
| name             | string                                              |  否   | 否   | 观察者名称，用于唯一标识观察者。首字符必须为字母字符，中间字符必须为数字字符、字母字符或下划线字符，结尾字符必须为数字字符或字母字符，长度非空且不超过32个字符。如testName1、crash_Watcher等。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23                            |
| triggerCondition | [TriggerCondition](#triggercondition)               |  否   | 是   | 订阅回调触发条件，需要与回调函数onTrigger一同传入才会生效。默认不触发。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23           |
| appEventFilters  | [AppEventFilter](#appeventfilter)[]                 |  否   | 是   | 订阅过滤条件，在需要对订阅事件进行过滤时传入。默认不过滤事件。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23               |
| onTrigger        | ArkTS-Dyn: (curRow: number, curSize: number, holder: [AppEventPackageHolder](#appeventpackageholder)) => void<br>ArkTS-Sta: (curRow: int, curSize: int, holder: [AppEventPackageHolder](#appeventpackageholder)) => void |  否   | 是   | 订阅回调函数，需要与回调触发条件triggerCondition一同传入才会生效，函数入参说明如下：<br>curRow：在本次回调触发时的订阅事件总数量； <br>curSize：在本次回调触发时的订阅事件总大小，单位为byte；  <br>holder：订阅数据持有者对象，可以通过其对订阅事件进行处理。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23 |
| onReceive<sup>11+</sup>        | (domain: string, appEventGroups: Array<[AppEventGroup](#appeventgroup11)>) => void |  否   | 是 | 订阅实时回调函数，与回调函数onTrigger同时存在时，只触发此回调，函数入参说明如下：<br>domain：回调事件的领域名称； <br>appEventGroups：回调事件集合。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23 |

> **说明：**
>
> 不建议在回调函数中执行[removeWatcher](#hiappeventremovewatcher)的操作，watcher一旦被移除，则其原有的订阅回调功能也会随之失效，可能会造成某些事件发生后无订阅回调情况。

## TriggerCondition

提供设置[Watcher](#watcher)的onTrigger回调触发条件的参数选项。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

| 名称    | 类型   | 只读 | 可选 | 说明                                   |
| ------- | ------ | ---- | ---- | -------------------------------------- |
| row     | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是   | 满足触发回调的事件总数量，正整数。默认值0，不触发回调。传入负值时，会被置为默认值。             |
| size    | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是   | 满足触发回调的事件总大小，正整数，单位为byte。默认值0，不触发回调。传入负值时，会被置为默认值。 |
| timeOut | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是   | 满足触发回调的超时时长，正整数，单位为30s。默认值0，不触发回调。传入负值时，会被置为默认值。    |


## AppEventFilter

提供设置[Watcher](#watcher)的订阅过滤条件的参数选项。用于在事件观察者中设置事件过滤条件，确保只有满足过滤条件的事件才会被监听处理。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称       | 类型                      | 只读 | 可选 | 说明                     |
| ---------- | ------------------------- | ---- | ---- | ------------------------ |
| domain     | string                    | 否 | 否   | 需要订阅的事件领域。可以是系统事件领域（hiAppEvent.domain.OS）或开发者在使用[Write](#hiappeventwrite-1)接口时传入的自定义事件信息（[AppEventInfo](#appeventinfo)）中的事件领域。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23     |
| eventTypes | [EventType](#eventtype)[] | 否 | 是   | 需要订阅的事件类型集合。默认不进行过滤。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23 |
| names<sup>11+</sup>      | string[]                  | 否 | 是   | 需要订阅的事件名称集合。默认不进行过滤。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23 |

> **说明：**
>
> 不同类型应用上，系统事件的订阅规格不同，具体规格可参见[HiAppEvent约束与限制](../../dfx/hiappevent-intro.md#约束与限制)。


## AppEventPackageHolder

订阅数据持有者类，用于对事件信息进行处理。

### constructor

constructor(watcherName: string)

类构造函数，用于创建订阅数据持有者实例。先通过[addWatcher](#hiappeventaddwatcher)添加事件观察者，再通过观察者名称关联到应用内已添加的观察者对象。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型              | 必填 | 说明                     |
| ------ | ----------------- | ---- | ------------------------ |
| watcherName | string | 是   | 已通过[addWatcher](#hiappeventaddwatcher)添加的事件观察者名称。若未通过addWatcher添加，则默认无数据。 |

**示例：**

```ts
// 添加数据观察者“Watcher1”，订阅监听系统事件
hiAppEvent.addWatcher({
  name: "Watcher1",
  appEventFilters: [
    {
      domain: hiAppEvent.domain.OS,
    }
  ],
});

// 创建订阅数据持有者实例，holder1持有的数据为上述addWatcher中添加的观察者“Watcher1”监听到的事件
let holder1: hiAppEvent.AppEventPackageHolder = new hiAppEvent.AppEventPackageHolder("Watcher1");
```

### setSize

ArkTS-Dyn: setSize(size: number): void

ArkTS-Sta: setSize(size: int): void

设置每次取出的事件包的数据大小阈值。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| size   | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 数据大小阈值，单位为byte。取值范围[0, 2^31-1]，超出范围会抛异常。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息            |
| -------- | ------------------- |
| 11104001 | Invalid size value. Possibly caused by the size value is less than or equal to zero. |

**示例：**

```ts
// 创建订阅数据持有者实例，holder2持有的数据为已通过addWatcher添加的观察者“Watcher1”监听到的事件
let holder2: hiAppEvent.AppEventPackageHolder = new hiAppEvent.AppEventPackageHolder("Watcher1");
// 设置每次取出事件包的数据大小阈值为1000byte
holder2.setSize(1000);
```

### setRow<sup>12+</sup>

ArkTS-Dyn: setRow(size: number): void

ArkTS-Sta: setRow(size: int): void

设置每次取出的事件包的数据条数，优先级高于setSize，和setSize同时调用时仅setRow生效。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：12

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| size   | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 事件条数，单位为条。取值范围(0, 2^31-1]，超出范围会抛异常。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息            |
| -------- | ------------------- |
| 11104001 | Invalid size value. Possibly caused by the size value is less than or equal to zero. |

**示例：**

```ts
// 创建订阅数据持有者实例，holder3持有的数据为已通过addWatcher添加的观察者“Watcher1”监听到的事件
let holder3: hiAppEvent.AppEventPackageHolder = new hiAppEvent.AppEventPackageHolder("Watcher1");
// 设置每次取出的事件包的数据条数为1000条
holder3.setRow(1000);
```

### takeNext

ArkTS-Dyn: takeNext(): AppEventPackage

ArkTS-Sta: takeNext(): AppEventPackage | null

获取订阅事件。

系统根据setSize设置的数据大小阈值或setRow设置的条数来取出订阅事件数据，默认取1条订阅事件。当订阅事件数据全部被取出时返回null。

当setRow和setSize同时调用时仅setRow生效。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| ArkTS-Dyn: [AppEventPackage](#appeventpackage)<br>ArkTS-Sta: [AppEventPackage](#appeventpackage) \| null | 取出的事件包对象，订阅事件数据被全部取出后会返回null。 |

**示例：**

```ts
// 创建订阅数据持有者实例，holder4持有的数据为已通过addWatcher添加的观察者“Watcher1”监听到的事件
let holder4: hiAppEvent.AppEventPackageHolder = new hiAppEvent.AppEventPackageHolder("Watcher1");
// 获取订阅事件
let eventPkg: hiAppEvent.AppEventPackage | null = holder4.takeNext();
```


## AppEventInfo

提供事件信息的参数选项。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

| 名称      | 类型                    | 只读 | 可选 | 说明                                                         |
| --------- | ----------------------- | ---- | ---- | ------------------------------------------------------------ |
| domain    | string                  | 否 | 否   | 事件领域。事件领域名称支持数字、字母、下划线字符，需要以字母开头且不能以下划线结尾，长度非空且不超过32个字符。 |
| name      | string                  | 否 | 否   | 事件名称。首字符必须为字母字符或$字符，中间字符必须为数字字符、字母字符或下划线字符，结尾字符必须为数字字符或字母字符，长度非空且不超过48个字符。 |
| eventType | [EventType](#eventtype) | 否 | 否   | 事件类型。         |
| params    | ArkTS-Dyn: object<br>ArkTS-Sta: RecordData     | 否 | 否   | 事件参数对象，包含每个事件参数的参数名和参数值。**系统事件中params包含的字段已由各系统事件定义，具体字段含义在各类系统事件指南的介绍中，例如[崩溃事件介绍](../../dfx/hiappevent-watcher-crash-events.md)。** 针对应用事件，[Write](#hiappeventwrite-1)打点写入的参数由开发者定义，其规格如下：<br>- 参数名为string类型，首字符必须为字母字符或`$`字符，中间字符必须为数字字符、字母字符或下划线字符，结尾字符必须为数字字符或字母字符，长度非空且不超过32个字符。如testName、\$123_name等。<br>- 参数值支持string、number、boolean、数组类型。string类型参数长度需在8*1024个字符以内，超出后会和对应的参数名一同被丢弃；number类型参数取值需在Number.MIN_SAFE_INTEGER~Number.MAX_SAFE_INTEGER范围内，超出可能会产生不确定值；数组类型参数中的元素类型只能全为string、number、boolean中的一种，且元素个数需在100以内，超出部分即从第101个元素开始会被丢弃。<br>- 参数个数需在32个以内，超出的参数会做丢弃处理。 |


## AppEventPackage

提供订阅返回的事件包的参数定义。可用于获取事件包的详细信息，事件包由[takeNext](#takenext)接口获得。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称      | 类型     | 只读 | 可选 | 说明                           |
| --------- | -------- | ---- | ---- | ------------------------------ |
| packageId | ArkTS-Dyn: number<br>ArkTS-Sta: int   | 否 | 否   | 事件包ID，从0开始自动递增。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23    |
| row       | ArkTS-Dyn: number<br>ArkTS-Sta: int   | 否 | 否   | 事件包的事件数量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23             |
| size      | ArkTS-Dyn: number<br>ArkTS-Sta: int   | 否 | 否   | 事件包的事件大小，单位为byte。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23 |
| data      | string[] | 否 | 否   | 事件包的事件信息。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23         |
| appEventInfos<sup>12+</sup> | Array<[AppEventInfo](#appeventinfo)> | 否 | 否   | 事件对象集合。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |


## AppEventGroup<sup>11+</sup>

提供订阅返回的事件组的参数定义。可用于获取事件组的详细信息，事件组常在[Watcher](#watcher)的onReceive回调中使用。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

| 名称          | 类型                            | 只读 | 可选  | 说明          |
| ------------- | ------------------------------- | ---- | ---- | ------------- |
| name          | string                          | 否 | 否   | 事件名称。     |
| appEventInfos | Array<[AppEventInfo](#appeventinfo)> | 否 | 否   | 事件对象集合。 |


## hiAppEvent.write

write(info: AppEventInfo, callback: AsyncCallback&lt;void&gt;): void

应用事件打点方法，将AppEventInfo类型的事件进行存储，使用callback方式作为异步回调。通过此接口写入的事件对象是开发者自定义的对象，为了避免与系统事件产生冲突混淆，不建议写入系统事件（[Event](#event)中定义的系统事件名称常量）。此接口写入的事件可通过订阅事件观察者（[addWatcher](#hiappeventaddwatcher)）进行订阅。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名   | 类型                           | 必填 | 说明           |
| -------- | ------------------------------ | ---- | -------------- |
| info     | [AppEventInfo](#appeventinfo) | 是   | 应用事件对象。其内部定义的事件名称建议避免与[Event](#event)中定义的系统事件名称常量产生冲突。 |
| callback | AsyncCallback&lt;void&gt;      | 是   | 打点回调函数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                                      |
| -------- | --------------------------------------------- |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |
| 11100001 | Function disabled. Possibly caused by the param disable in ConfigOption is true. |
| 11101001 | Invalid event domain. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101002 | Invalid event name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101003 | Invalid number of event parameters. Possibly caused by the number of parameters is over 32. |
| 11101004 | Invalid string length of the event parameter. |
| 11101005 | Invalid event parameter name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101006 | Invalid array length of the event parameter. |

> **说明：**
>
> write接口涉及I/O操作，执行时间通常在毫秒级别。因此，开发者应根据实际业务需求，确定该接口是在主线程还是在子线程中调用。
>
> 可参考[多线程并发概述](../../arkts-utils/multi-thread-concurrency-overview.md)，以实现在子线程中调用接口。

**示例：**

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let eventParams: Record<string, number | string> = {
  "int_data": 100,
  "str_data": "strValue",
};

// 应用事件打点，使用callback方式作为异步回调
hiAppEvent.write({
  domain: "test_domain",
  name: "test_event",
  eventType: hiAppEvent.EventType.FAULT,
  params: eventParams,
}, (err: BusinessError) => {
  if (err) {
    hilog.error(0x0000, 'hiAppEvent', `code: ${err.code}, message: ${err.message}`);
    return;
  }
  hilog.info(0x0000, 'hiAppEvent', `success to write event`);
});
```
ArkTS-Sta示例：
```ts
import { BusinessError } from '@ohos.base';
import { hilog } from '@kit.PerformanceAnalysisKit';

let eventParams: Record<string, int | string> = {
  "int_data": 100,
  "str_data": "strValue",
};

// 应用事件打点，使用callback方式作为异步回调
hiAppEvent.write({
  domain: "test_domain",
  name: "test_event",
  eventType: hiAppEvent.EventType.FAULT,
  params: eventParams,
}, (err: BusinessError<void>|null) => {
  if (err?.code != 0) {
    hilog.error(0x0000, 'hiAppEvent', `code: ${err?.code}, message: ${err?.message}`);
    return;
  }
  hilog.info(0x0000, 'hiAppEvent', `success to write event`);
});
```


## hiAppEvent.write

write(info: AppEventInfo): Promise&lt;void&gt;

应用事件打点方法，将AppEventInfo类型的事件进行存储，使用Promise方式作为异步回调。通过此接口写入的事件对象是开发者自定义的对象，为了避免与系统事件产生冲突混淆，不建议写入系统事件（[Event](#event)中定义的系统事件名称常量）。此接口写入的事件可通过订阅事件观察者（[addWatcher](#hiappeventaddwatcher)）进行处理。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型                           | 必填 | 说明           |
| ------ | ------------------------------ | ---- | -------------- |
| info   | [AppEventInfo](#appeventinfo) | 是   | 应用事件对象。其中的事件名称建议避免与[Event](#event)中定义的系统事件名称常量冲突混淆。 |

**返回值：**

| 类型                | 说明          |
| ------------------- | ------------- |
| Promise&lt;void&gt; | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                                      |
| -------- | --------------------------------------------- |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |
| 11100001 | Function disabled. Possibly caused by the param disable in ConfigOption is true. |
| 11101001 | Invalid event domain. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101002 | Invalid event name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101003 | Invalid number of event parameters. Possibly caused by the number of parameters is over 32. |
| 11101004 | Invalid string length of the event parameter. |
| 11101005 | Invalid event parameter name. Possible causes: 1. Contain invalid characters; 2. Length is invalid. |
| 11101006 | Invalid array length of the event parameter. |

> **说明：**
>
> write接口涉及I/O操作，执行时间通常在毫秒级别。因此，开发者应根据实际业务需求，确定该接口是在主线程还是在子线程中调用。
>
> 可参考[多线程并发概述](../../arkts-utils/multi-thread-concurrency-overview.md)，以实现在子线程中调用接口。

**示例：**

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let eventParams: Record<string, number | string> = {
  "int_data": 100,
  "str_data": "strValue",
};

// 应用事件打点，使用Promise方式作为异步回调
hiAppEvent.write({
  domain: "test_domain",
  name: "test_event",
  eventType: hiAppEvent.EventType.FAULT,
  params: eventParams,
}).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `success to write event`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', `code: ${err.code}, message: ${err.message}`);
});
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

let eventParams: Record<String, int | string> = {
  "int_data": 100,
  "str_data": "strValue",
};
// 应用事件打点，使用Promise方式作为异步回调
hiAppEvent.write({
  domain: "test_domain",
  name: "test_event",
  eventType: hiAppEvent.EventType.FAULT,
  params: eventParams,
}).then(() => {
  hilog.info(0x0000, 'hiAppEvent', `success to write event`);
}).catch((err: Error) => {
  const bErr = err as BusinessError;
  hilog.error(0x0000, 'hiAppEvent', `code: ${bErr.code}, message: ${bErr.message}`);
});
```


## hiAppEvent.addProcessor<sup>11+</sup>

ArkTS-Dyn: addProcessor(processor: Processor): number

ArkTS-Sta: addProcessor(processor: Processor): long

添加数据处理者配置信息，用于配置处理者接收的事件名等信息。事件发生后处理者可以接收事件。

该接口为同步接口，包含耗时操作。为了确保性能，建议使用[addProcessorFromConfig](#hiappeventaddprocessorfromconfig20)异步接口或者交由子线程执行。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型        | 必填 | 说明              |
| ---------  | ---------- | ---- | -------------    |
| processor  | [Processor](#processor11)  | 是   | 上报事件的数据处理者。|

**返回值：**

| 类型    | 说明                   |
| ------ | ---------------------- |
| ArkTS-Dyn: number<br>ArkTS-Sta: long | 所添加上报事件数据处理者的ID，标识唯一数据处理者，可用于移除数据处理者。 添加失败返回-1，添加成功返回大于0的值。 |

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  let processor: hiAppEvent.Processor = {
    name: 'analytics_demo'
  };
  let id: number = hiAppEvent.addProcessor(processor);
  hilog.info(0x0000, 'hiAppEvent', `addProcessor event was successful, id=${id}`);
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to addProcessor event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

try {
  let processor: hiAppEvent.Processor = {
    name: 'analytics_demo'
  };
  let id: long = hiAppEvent.addProcessor(processor);
  hilog.info(0x0000, 'hiAppEvent', `addProcessor event was successful, id = ${id}`);
} catch (error: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to addProcessor event, code = ${error.code}`);
}
```


## hiAppEvent.addProcessorFromConfig<sup>20+</sup>

ArkTS-Dyn: addProcessorFromConfig(processorName: string, configName?: string): Promise&lt;number&gt;

ArkTS-Sta: addProcessorFromConfig(processorName: string, configName?: string): Promise&lt;long&gt;

<!--RP1-->

添加数据处理者配置信息，通过配置文件配置处理者接收的事件名等信息，事件发生后处理者可以接收事件，使用Promise异步回调。
<!--RP1End-->

**原子化服务API（仅ArkTS-Dyn）：** 从API version 20开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：20

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型        | 必填 | 说明              |
| ---------  | ---------- | ---- | -------------    |
| processorName  |  string  | 是   | <!--RP2-->数据处理者的名称。名称只能包含大小写字母、数字、下划线和$，不能以数字开头，长度非空且不超过256个字符。<!--RP2End-->|
| configName  |  string  | 否   | <!--RP3-->数据处理者的配置名称，支持从配置文件中加载对应配置，默认为“SDK_OCG”。只能包含大小写字母、数字、下划线和$，不能以数字开头，长度非空且不超过256个字符。<!--RP3End-->|

**返回值：**

| 类型    | 说明                   |
| ------ | ---------------------- |
| ArkTS-Dyn: Promise&lt;number&gt;<br>ArkTS-Sta: Promise&lt;long&gt; | Promise对象。返回添加的事件数据处理者的唯一ID，可用于移除该数据处理者。 添加失败返回11105001错误码。 |

**错误码：**

以下错误码的详细介绍请参见[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息          |
| ------- | ----------------- |
| 11105001     | Invalid parameter value. Possible causes: 1. Incorrect parameter length; 2. Incorrect parameter format. |

**示例：**

ArkTS-Dyn示例：
```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.addProcessorFromConfig("test_name").then((processorId) => {
  hilog.info(0x0000, 'hiAppEvent', `Succeeded in adding processor from config, processorId=${processorId}`);
}).catch((err: BusinessError) => {
  hilog.error(0x0000, 'hiAppEvent', `Failed to add processor from config, code: ${err.code}, message: ${err.message}`);
});
```
ArkTS-Sta示例：
```ts
import { BusinessError } from '@ohos.base';
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.addProcessorFromConfig("test_name").then((processorId: long) => {
  hilog.info(0x0000, 'hiAppEvent', `Succeeded in adding processor from config, processorId=${processorId}`);
}).catch((err: Error) => {
  const bErr = err as BusinessError;
  hilog.error(0x0000, 'hiAppEvent', `Failed to add processor from config, code: ${bErr.code}, message: ${bErr.message}`);
});
```


## hiAppEvent.removeProcessor<sup>11+</sup>

ArkTS-Dyn: removeProcessor(id: number): void

ArkTS-Sta: removeProcessor(id: long): void

移除上报事件的数据处理者。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型    | 必填 | 说明                         |
| ------| ------- | ---- | --------------------------- |
| id    | ArkTS-Dyn: number<br>ArkTS-Sta: long  | 是   | 上报事件数据处理者ID。值大于0。由调用[addProcessor](#hiappeventaddprocessor11)或[addProcessorFromConfig](#hiappeventaddprocessorfromconfig20)接口返回值所得。|

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  let processor: hiAppEvent.Processor = {
    name: 'analytics_demo'
  };
  let id: number = hiAppEvent.addProcessor(processor);
  // 根据添加数据处理者返回的标识id移除特定数据处理者
  hiAppEvent.removeProcessor(id);
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to removeProcessor event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

try {
  let processor: hiAppEvent.Processor = {
    name: 'analytics_demo'
  };
  let id: long = hiAppEvent.addProcessor(processor);
  hiAppEvent.removeProcessor(id);
} catch (error: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to removeProcessor event, code=${error.code}`);
}
```


## hiAppEvent.setUserId<sup>11+</sup>

setUserId(name: string, value: string): void

设置用户ID值。用于在配置[Processor](#processor11)数据处理者时进行关联。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型                      | 必填 | 说明           |
| --------- | ------------------------- | ---- | -------------  |
| name      | string                    | 是   | 用户ID的key。只能包含大小写字母、数字、下划线和 $，不能以数字开头，长度非空且不超过256个字符。   |
| value     | string                    | 是   | 用户ID的值。长度不超过256个字符，当值为null或空字符串时，则清除用户ID。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息          |
| ------- | ----------------- |
| 401     | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  hiAppEvent.setUserId('key', 'value');
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to setUserId event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

try {
  hiAppEvent.setUserId('key', 'value');
} catch (err: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to setUserId event, code=${err.code}`);
}
```


## hiAppEvent.getUserId<sup>11+</sup>

getUserId(name: string): string

获取通过setUserId接口设置的value值。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型                    | 必填 | 说明         |
| --------- | ----------------------- | ---- | ----------  |
| name      | string                  | 是   | 用户ID的key。只能包含大小写字母、数字、下划线和 $，不能以数字开头，长度非空且不超过256个字符。|

**返回值：**

| 类型    | 说明                            |
| ------ | ------------------------------- |
| string | 用户ID的值。没有查到返回空字符串。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息          |
| ------- | ----------------- |
| 401     | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.setUserId('key', 'value');
try {
  let value: string = hiAppEvent.getUserId('key');
  hilog.info(0x0000, 'hiAppEvent', `getUserId event was successful, userId=${value}`);
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to getUserId event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

hiAppEvent.setUserId('key', 'value');
try {
  let value: string = hiAppEvent.getUserId('key');
  hilog.info(0x0000, 'hiAppEvent', `getUserId event was successful, userId=${value}`);
} catch (err: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to getUserId event, code=${err.code}`);
}
```


## hiAppEvent.setUserProperty<sup>11+</sup>

setUserProperty(name: string, value: string): void

设置用户属性值。用于在配置[Processor](#processor11)数据处理者时进行关联。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型                      | 必填 | 说明           |
| --------- | ------------------------- | ---- | -------------- |
| name      | string                    | 是   | 用户属性的key。只能包含大小写字母、数字、下划线和 $，不能以数字开头，长度非空且不超过256个字符。  |
| value     | string                    | 是   | 用户属性的值。长度不超过1024个字符，当值为null或空字符串时，则清除用户属性。  |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息          |
| ------- | ----------------- |
| 401     | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

try {
  hiAppEvent.setUserProperty('key', 'value');
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to setUserProperty event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

try {
  hiAppEvent.setUserProperty('key', 'value');
} catch (error: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to setUserProperty event, code=${error.code}`);
}
```


## hiAppEvent.getUserProperty<sup>11+</sup>

getUserProperty(name: string): string

获取通过setUserProperty接口设置的value值。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名     | 类型                    | 必填 | 说明          |
| --------- | ----------------------- | ---- | ----------    |
| name      | string                  | 是   | 用户属性的key。只能包含大小写字母、数字、下划线和 $，不能以数字开头，长度非空且不超过256个字符。|

**返回值：**

| 类型    | 说明                             |
| ------ | -------------------------------- |
| string | 用户属性的值。没有查到返回空字符串。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息          |
| ------- | ----------------- |
| 401     | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; <br>3.Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

hiAppEvent.setUserProperty('key', 'value');
try {
  let value: string = hiAppEvent.getUserProperty('key');
  hilog.info(0x0000, 'hiAppEvent', `getUserProperty event was successful, userProperty=${value}`);
} catch (error) {
  hilog.error(0x0000, 'hiAppEvent', `failed to getUserProperty event, code=${error.code}`);
}
```
ArkTS-Sta示例：
```ts
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@ohos.base';

hiAppEvent.setUserProperty('key', 'value');
try {
  let value: string = hiAppEvent.getUserProperty('key');
  hilog.info(0x0000, 'hiAppEvent', `getUserProperty event was successful, userProperty=${value}`);
} catch (error: BusinessError) {
  hilog.error(0x0000, 'hiAppEvent', `failed to getUserProperty event, code=${error.code}`);
}
```


## hiAppEvent.clearData

clearData(): void

应用事件打点数据清理方法，将当前应用存储在本地的打点数据进行清除。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**示例：**

```ts
hiAppEvent.clearData();
```


## hiAppEvent.configure

configure(config: ConfigOption): void

应用事件打点配置方法，支持配置打点开关和目录存储配额大小。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

**参数：**

| 参数名 | 类型                          | 必填 | 说明                     |
| ------ | ----------------------------- | ---- | ------------------------ |
| config | [ConfigOption](#configoption) | 是   | 应用事件打点配置项对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                         |
| -------- | -------------------------------- |
| 11103001 | Invalid max storage quota value. Possibly caused by incorrectly formatted. |

**示例：**

```ts
// 配置打点开关为关闭状态
let config1: hiAppEvent.ConfigOption = {
  disable: true,
};
hiAppEvent.configure(config1);

// 配置文件目录存储配额为100M
let config2: hiAppEvent.ConfigOption = {
  maxStorage: '100MB',
};
hiAppEvent.configure(config2);
```


## ConfigOption

提供对应用事件打点功能的配置选项。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

| 名称       | 类型    | 只读 | 可选 | 说明                                                         |
| ---------- | ------- | ---- | ---- | ------------------------------------------------------------ |
| disable    | boolean | 否 | 是   | 打点功能开关，默认值为false。true：关闭打点功能，false：开启打点功能。 |
| maxStorage | string  | 否 | 是   | 打点数据存放目录的配额大小，默认值为“10MB”。建议配额大小不超过10MB，配额过大可能会影响接口效率。<br>在目录大小超出配额后，下次打点会触发对目录的清理操作：按从旧到新的顺序逐个删除打点数据文件，直到目录大小不超出配额时结束。<br>配额值字符串规格如下：<br>- 配额值字符串只由数字字符和大小单位字符（单位字符支持[b\|k\|kb\|m\|mb\|g\|gb\|t\|tb]，不区分大小写）构成。<br>- 配额值字符串必须以数字开头，后面可以选择不传单位字符（默认使用byte作为单位），或者以单位字符结尾。 |


## EventPolicy<sup>22+</sup>

提供系统事件配置策略的定义，用于使用[configEventPolicy](#hiappeventconfigeventpolicy22)设置事件配置策略。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称       | 类型    | 只读 | 可选 | 说明                                         |
| ---------- | ------- | ---- | ---- | ------------------------------------------ |
| mainThreadJankPolicy | [MainThreadJankPolicy](#mainthreadjankpolicy22) | 否 | 是   | 主线程超时事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23 |
| cpuUsageHighPolicy | [CpuUsageHighPolicy](#cpuusagehighpolicy22) | 否 | 是   | CPU高负载事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23 |
| appCrashPolicy<sup>24+</sup> | [AppCrashPolicy](#appcrashpolicy24) | 否 | 是   | 崩溃事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24 |
| appFreezePolicy<sup>24+</sup> | [AppFreezePolicy](#appfreezepolicy24) | 否 | 是   | 应用冻屏事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24 |
| resourceOverlimitPolicy<sup>24+</sup> | [ResourceOverlimitPolicy](#resourceoverlimitpolicy24) | 否 | 是   | 资源泄漏事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24 |
| addressSanitizerPolicy<sup>24+</sup> | [AddressSanitizerPolicy](#addresssanitizerpolicy24) | 否 | 是   | 地址越界事件配置策略。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24 |


## MainThreadJankPolicy<sup>22+</sup>

提供主线程超时事件配置策略的定义。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

<!--Table: auto; auto; 10%; 10%; auto-->
| 名称       | 类型    | 只读 | 可选 | 说明                                         |
| ---------- | ------- | ---- | ---- | ------------------------------------------ |
| logType | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 采集日志的类型。默认值：0。<br>logType=0：其他选项均取默认值，主线程连续两次超时150ms~450ms，采集调用栈；主线程超时450ms，采集trace。<br>logType=1：仅采集调用栈，触发检测的阈值由用户自定义。<br>logType=2：仅采集trace。<br>**说明**：<br> - logType=0时，仅需配置autoStopSampling参数，其他参数均取默认值，无需设置。从API版本26.1.0开始，如需采集EventHandler任务队列信息，可配置enableEventHandlerDump参数。<br> - logType=2时，其他参数均不生效，无需设置。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| ignoreStartupTime | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 应用启动期间忽略主线程超时检测的时间。单位：秒，默认值：10，最小值：3。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| sampleInterval | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 主线程超时检测间隔和采样间隔。单位：毫秒，默认值：150，取值范围：[50, 500]。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| sampleCount | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是  | 主线程超时采样次数。单位：次，默认值：10，最小值：1。<br>最大值需要结合自定义的sampleInterval进行动态计算，计算公式：sampleCount &lt;= (2500 / sampleInterval - 4)。<br>**说明**：<br> - 2500的含义：根据系统规定，主线程超时事件从检测到上报的时间不可以超过2.5s（即：2500ms）。因此sampleCount的设置值不能超过系统按计算公式得出的最大值。<br> - 4的含义：第一次超时间隔检测时间 + 第二次超时间隔（系统提供两次再次发生超时事件的检测机会）时间 + 收集并上报堆栈信息的时间。<br> - 开发者要结合需求场景，进行合理的设置。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| reportTimesPerApp | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 同一个应用的PID一个生命周期内，主线程超时采样上报次数。一个生命周期内只能设置一次。<br>默认值：1，单位：次。<br>每分钟上报次数范围：[1, 3]。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| autoStopSampling | boolean | 否 | 是 | 主线程超时结束时，是否自动停止采样主线程堆栈。<br>true：超时结束或达到设置的采样次数，停止采样。<br>false：达到设置的采样次数时停止采样。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：22<br>**ArkTS-Sta起始版本**：23<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。 |
| enableEventHandlerDump | boolean | 否 | 是 | 主线程超时发生时，是否采集EventHandler任务队列信息。<br>true：使能采集EventHandler任务队列信息。<br>false：不使能采集EventHandler任务队列信息。<br>默认值：false。<br>**说明**：仅在logType为0或1时生效，logType为2时不生效。<br>**ArkTS-Dyn起始版本**：26.1.0<br>**ArkTS-Sta起始版本**：26.1.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## CpuUsageHighPolicy<sup>22+</sup>

提供CPU高负载事件配置策略的定义。

> **注意：**
> 
> 该接口被调用后，会将设置值持久化。后续重复调用该接口时，若不设置对应参数，则取上一次系统取用的值。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 22开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：22

**ArkTS-Sta起始版本**：23

| 名称       | 类型    | 只读 | 可选 | 说明     |
| ---------- | ------- | ---- | ---- | ------------- |
| foregroundLoadThreshold    | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是   | 应用前台CPU高负载异常阈值，阈值范围：[1, 100]，单位：%，默认值：30。若设置值在阈值范围外，系统将取用默认值30。<br>**说明**：建议取值小于30。 |
| backgroundLoadThreshold | ArkTS-Dyn: number<br>ArkTS-Sta: int  | 否 | 是   | 应用后台CPU高负载异常阈值，阈值范围：[1, 100]，单位：%，默认值：10。若设置值在阈值范围外，系统将取用默认值10。<br>**说明**：建议取值小于10。 |
| threadLoadThreshold | ArkTS-Dyn: number<br>ArkTS-Sta: int  | 否 | 是   | 应用线程CPU高负载异常阈值，阈值范围：[15, 100]，单位：%，默认值：70。若设置值在阈值范围外，系统将取用默认值70。 |
| perfLogCaptureCount | ArkTS-Dyn: number<br>ArkTS-Sta: int  | 否 | 是   | 采样栈每日采集次数。一旦系统检测到当前异常日志的采集次数超过设置值，系统仍会正常上报事件，但异常事件中的external_log字段，将不再附加日志文件路径信息。<br> Debug版本应用，阈值范围：[-1, 100]；<br> Release版本应用，阈值范围：[0, 20]。<br> 单位：次，默认值：1。<br> 若设置值在阈值范围外，系统将取用默认值1。<br>**说明**：<br> 1. 值为-1，表示不限制采集日志次数。<br> 2. 值为0，表示不采集日志。<br> 3. 值大于0，表示每日采集次数上限。 |
| threadLoadInterval | ArkTS-Dyn: number<br>ArkTS-Sta: int  | 否 | 是   | 应用线程CPU高负载异常检测周期，阈值范围：[5, 3600]，单位：秒，默认值：60。<br>若设置值在阈值范围外，系统将取用默认值60。 |

## AppCrashPolicy<sup>24+</sup>

提供崩溃事件配置策略的定义。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称       | 类型    | 只读 | 可选 | 说明     |
| ---------- | ------- | ---- | ---- | ------------- |
| pageSwitchLogEnable    | boolean | 否 | 是   | 是否使能崩溃事件的页面切换日志。<br>true：使能崩溃事件的页面切换日志。<br>false：不使能崩溃事件的页面切换日志。<br>默认值：false。<br>**说明**：应用每次使能行为只在应用当前生命周期生效，在同一生命周期内，以最后一次成功调用的使能状态为准。应用重启后，需要重新设置使能状态。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。 |
| extendPcLrPrinting    | boolean | 否 | 是   | 设置崩溃日志中是否打印pc和lr寄存器前后的内存值。<br>true：64位系统打印pc和lr寄存器地址向前248字节、向后256字节范围的内存值。32位系统打印pc和lr寄存器地址向前124字节、向后128字节范围的内存值。<br>false：64位系统打印pc和lr寄存器地址向前16字节、向后232字节范围的内存值。32位系统打印pc和lr寄存器地址向前8字节、向后116字节范围的内存值。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| logFileCutoffSzBytes    | number | 否 | 是   | 设置崩溃日志截断大小。单位为byte，取值范围为[0, 5242880]。默认值取0，表示不截断崩溃日志。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| simplifyVmaPrinting    | boolean | 否 | 是   | 设置崩溃日志是否打印所有VMA（Virtual Memory Area，虚拟内存空间）的映射信息，即崩溃日志中Maps。<br>true：只打印崩溃日志中出现的地址所属的VMA映射信息，以减小日志大小。<br>false：打印所有VMA映射信息。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| collectMinidump    | boolean | 否 | 是   | 是否使能[minidump](../../dfx/performance-analysis-kit-terminology.md#minidump轻量化内存转储文件)，默认值为false。<!--RP5--><br>true：[params字段说明](../../dfx/hiappevent-watcher-crash-events.md#params字段说明)中log_over_limit字段判断生成的与已存在的故障日志文件的大小总和上限调整为35MB。<br>false：log_over_limit字段判断生成的与已存在的故障日志文件的大小总和上限恢复为5MB。<!--RP5End--><br>**说明**：该配置项为持久化配置，应用未重新设置前，值不变。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| publishOnNextLaunch    | boolean | 否 | 是   | 用于配置应用收到崩溃事件回调的时机，是否固定在应用重启之后收到事件回调。<br>true：使能固定在应用重启之后收到事件回调。<br>false：不使能固定在应用重启之后收到事件回调。<br>默认值：false，不使能固定在应用重启之后收到事件回调。<br>**说明**：该配置项为持久化配置，应用未重新设置前，值不变。<br>**ArkTS-Dyn起始版本**：26.1.0<br>**ArkTS-Sta起始版本**：26.1.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。 |

## AppFreezePolicy<sup>24+</sup>

提供应用冻屏事件配置策略的定义。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：24

**ArkTS-Sta起始版本**：24

| 名称       | 类型    | 只读 | 可选 | 说明     |
| ---------- | ------- | ---- | ---- | ------------- |
| pageSwitchLogEnable    | boolean | 否 | 是   | 是否使能应用冻屏事件的页面切换日志。<br>true：使能应用冻屏事件的页面切换日志。<br>false：不使能应用冻屏事件的页面切换日志。<br>默认值：false。<br>**说明**：应用每次使能行为只在应用当前生命周期生效，在同一生命周期内，以最后一次成功调用的使能状态为准。应用重启后，需要重新设置使能状态。 |

## ResourceOverlimitPolicy<sup>24+</sup>

提供资源泄漏事件配置策略的定义。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称       | 类型    | 只读 | 可选 | 说明     |
| ---------- | ------- | ---- | ---- | ------------- |
| pageSwitchLogEnable    | boolean | 否 | 是   | 是否使能资源泄漏事件的页面切换日志。<br>true：使能资源泄漏事件的页面切换日志。<br>false：不使能资源泄漏事件的页面切换日志。<br>默认值：false。<br>**说明**：应用每次使能行为只在应用当前生命周期生效，在同一生命周期内，以最后一次成功调用的使能状态为准。应用重启后，需要重新设置使能状态。<br>**ArkTS-Dyn起始版本**：24<br>**ArkTS-Sta起始版本**：24<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。 |
| jsHeapLogtype    | string | 否 | 是   | 设置传递堆快照规格。<br>"event"：应用发生OOM时，不传递堆快照。<br>"event_rawheap"：应用发生OOM时，系统生成并传递堆快照。<br>**说明**：<br>- 当前仅接收以上二值，如果传入其他内容，方法将调用失败，不会产生任何效果。<br>- 参数值为"event_rawheap"，无法确保成功生成堆快照文件。原因是生成堆快照时，应用可能因性能问题触发冻屏而提前退出。<br>- 应用每次使能行为只在应用当前生命周期生效，在同一生命周期内，以最后一次成功调用的使能状态为准。应用重启后，需要重新设置使能状态。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| useRefinedLogFileName    | boolean | 否 | 是   | 是否使能事件日志文件名精细化开关。<br>true：使能事件日志文件名精细化开关。<br>false：不使能事件日志文件名精细化开关。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：26.0.0<br>**ArkTS-Sta起始版本**：26.0.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.0开始，该接口支持在原子化服务中使用。 |
| jsvmHeapLogEnable    | boolean | 否 | 是   | 是否使能资源泄漏事件的JSVM堆日志。<br>true：使能资源泄漏事件的JSVM堆日志。<br>false：不使能资源泄漏事件的JSVM堆日志。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：26.1.0<br>**ArkTS-Sta起始版本**：26.1.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。|
| v8HeapLogEnable    | boolean | 否 | 是   | 是否使能资源泄漏事件的V8堆日志。<br>true：使能资源泄漏事件的V8堆日志。<br>false：不使能资源泄漏事件的V8堆日志。<br>默认值：false。<br>**ArkTS-Dyn起始版本**：26.1.0<br>**ArkTS-Sta起始版本**：26.1.0<br>**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.1.0开始，该接口支持在原子化服务中使用。|

## AddressSanitizerPolicy<sup>24+</sup>

提供地址越界事件配置策略的定义。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 24开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：24

**ArkTS-Sta起始版本**：24

| 名称       | 类型    | 只读 | 可选 | 说明     |
| ---------- | ------- | ---- | ---- | ------------- |
| pageSwitchLogEnable    | boolean | 否 | 是   | 是否使能地址越界事件的页面切换日志。<br>true：使能地址越界事件的页面切换日志。<br>false：不使能地址越界事件的页面切换日志。<br>默认值：false。<br>**说明**：应用每次使能行为只在应用当前生命周期生效，在同一生命周期内，以最后一次成功调用的使能状态为准。应用重启后，需要重新设置使能状态。 |

## Processor<sup>11+</sup>

可以上报事件的数据处理者对象。用于事件的上报和管理，开发者可自定义数据处理配置，满足不同的数据处理需求。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称                | 类型                     | 只读 | 可选 | 说明                                                                                                        |
| ------------------- | ----------------------- | ---- | ---- | ---------------------------------------------------------------------------------------------------------- |
| name                | string                  | 否 | 否   | 数据处理者的名称。名称只能包含大小写字母、数字、下划线和 $，不能以数字开头，长度非空且不超过256个字符。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23                                                                                          |
| debugMode           | boolean                 | 否 | 是   | 是否开启debug模式，默认值为false。配置值为true表示开启debug模式，false表示不开启debug模式。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23         |
| routeInfo           | string                  | 否 | 是   | 服务器位置信息，默认为空字符串。传入字符串长度不能超过8KB，超过时会被置为默认值。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23          |
| appId               | string                  | 否 | 是   | 应用id，默认为空字符串。传入字符串长度不能超过8KB，超过时会被置为默认值。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23 |
| onStartReport       | boolean                 | 否 | 是   | 数据处理者在启动时是否上报事件，默认值为false。配置值为true表示上报事件，false表示不上报事件。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23           |
| onBackgroundReport  | boolean                 | 否 | 是   | 当应用程序进入后台时是否上报事件，默认值为false。配置值为true表示上报事件，false表示不上报事件。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23          |
| periodReport        | ArkTS-Dyn: number<br>ArkTS-Sta: int                  | 否 | 是   | 事件定时上报时间周期，单位为秒。传入数值必须大于或等于0，小于0时会被置为默认值0，不进行定时上报。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23       |
| batchReport         | ArkTS-Dyn: number<br>ArkTS-Sta: int                  | 否 | 是   | 事件上报阈值，当事件条数达到阈值时上报事件。传入数值必须大于0且小于1000，不在数值范围内会被置为默认值0，不进行上报。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23         |
| userIds             | string[]                | 否 | 是   | 数据处理者可以上报的用户ID的name数组。name对应[setUserId](#hiappeventsetuserid11)接口的name参数。默认为空数组。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23    |
| userProperties      | string[]                | 否 | 是   | 数据处理者可以上报的用户属性的name数组。name对应[setUserProperty](#hiappeventsetuserproperty11)接口的name参数。默认为空数组。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23   |
| eventConfigs        | [AppEventReportConfig](#appeventreportconfig11)[]  | 否 | 是   | 数据处理者可以上报的事件描述配置数组。默认为空数组。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23               |
| configId<sup>12+</sup> | ArkTS-Dyn: number<br>ArkTS-Sta: int | 否 | 是 | 数据处理者配置id。传入数值必须大于或等于0，小于0时会被置为默认值0。传入的值大于0时，与数据处理者的名称name共同唯一标识数据处理者。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| customConfigs<sup>12+</sup> | Record\<string, string> | 否 | 是 | 自定义扩展参数。传入参数名和参数值不符合规格会默认不配置扩展参数，其规格定义如下：<br>- 参数名为string类型，首字符必须为字母字符或$字符，中间字符必须为数字字符、字母字符或下划线字符，结尾字符必须为数字字符或字母字符，长度非空且不超过32个字符。<br>- 参数值为string类型，参数值长度需在1024个字符以内。<br>- 参数个数需在32个以内。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| configName<sup>20+</sup>    | string                  | 否 | 是   | <!--RP4-->数据处理者的配置名称，支持从配置文件中加载对应配置，默认为空。只能包含大小写字母、数字、下划线和$，不能以数字开头，长度非空且不超过256个字符。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 20开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：20<br>**ArkTS-Sta起始版本**：23<!--RP4End-->|


## AppEventReportConfig<sup>11+</sup>

数据处理者可以上报事件的描述配置。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

| 名称         | 类型    | 只读 | 可选 | 说明                                                          |
| ----------- | ------- | ---- | ---- | ------------------------------------------------------------ |
| domain      | string  | 否 | 是   | 事件领域。默认为空字符串，事件领域名称支持数字、字母、下划线字符，需要以字母开头且不能以下划线结尾，长度非空且不超过32个字符。 |
| name        | string  | 否 | 是   | 事件名称。默认为空字符串，首字符必须为字母字符或$字符，中间字符必须为数字字符、字母字符或下划线字符，结尾字符必须为数字字符或字母字符，长度非空且不超过48个字符。 |
| isRealTime  | boolean | 否 | 是   | 是否实时上报事件。默认值为false，配置值为true表示实时上报事件，false表示不实时上报事件。 |


## ParamType<sup>12+</sup>

ArkTS-Dyn: type ParamType = number | string | boolean | Array&lt;string&gt;

ArkTS-Sta: type ParamType = int | long | double | string | boolean | Array&lt;string&gt;

事件自定义参数值的类型。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：12

**ArkTS-Sta起始版本**：23

| 类型                       | 说明                |
|--------------------------|-------------------|
| ArkTS-Dyn: number<br>ArkTS-Sta: int \| long \| double     | 表示值类型为数字。         |
| string                   | 表示值类型为字符串。        |
| boolean                  | 表示值类型为布尔值。        |
| Array&lt;string&gt;      | 表示值类型为字符串类型的数组。   |


## EventType

事件类型枚举。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

| 名称      | 值   | 说明           |
| --------- | ---- | -------------- |
| FAULT     | 1    | 故障类型事件。 |
| STATISTIC | 2    | 统计类型事件。 |
| SECURITY  | 3    | 安全类型事件。 |
| BEHAVIOR  | 4    | 行为类型事件。 |


## domain<sup>11+</sup>

### 常量

提供领域名称常量。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：11

**ArkTS-Sta起始版本**：23

| 名称 | 类型   | 只读   | 说明       |
| ---  | ------ | ------ | ---------- |
| OS   | string | 是 | 系统领域。 |


## event

### 常量

提供事件名称常量。包含系统事件名称常量和应用事件名称常量，其中应用事件名称常量是为开发者在调用[Write](#hiappeventwrite-1)接口进行应用事件打点时预留的可选自定义事件名称。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

| 名称                      | 类型   | 只读   | 说明                 |
| ------------------------- | ------ | ------ | -------------------- |
| USER_LOGIN                | string | 是 | 用户登录事件。预留的应用事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23       |
| USER_LOGOUT               | string | 是 | 用户登出事件。预留的应用事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23       |
| DISTRIBUTED_SERVICE_START | string | 是 | 分布式服务启动事件。预留的应用事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：9<br>**ArkTS-Sta起始版本**：23 |
| APP_CRASH<sup>11+</sup>   | string | 是 | 应用崩溃事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23       |
| APP_FREEZE<sup>11+</sup>  | string | 是 | 应用冻屏事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：11<br>**ArkTS-Sta起始版本**：23       |
| APP_LAUNCH<sup>12+</sup>  | string | 是 | 应用启动耗时事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23   |
| SCROLL_JANK<sup>12+</sup> | string | 是 | 应用滑动丢帧事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23   |
| CPU_USAGE_HIGH<sup>12+</sup> | string | 是 | 应用CPU高负载事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| BATTERY_USAGE<sup>12+</sup> | string | 是 | 应用24h功耗器件分解统计事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| RESOURCE_OVERLIMIT<sup>12+</sup> | string | 是 | 应用资源泄漏事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| ADDRESS_SANITIZER<sup>12+</sup> | string | 是 | 应用地址越界事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| MAIN_THREAD_JANK<sup>12+</sup> | string | 是 | 应用主线程超时事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 12开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：12<br>**ArkTS-Sta起始版本**：23 |
| APP_KILLED<sup>20+</sup> | string | 是 | 应用终止事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 20开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：20<br>**ArkTS-Sta起始版本**：23 |
| APP_HICOLLIE<sup>21+</sup> | string | 是 | 应用任务执行超时事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 21开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：21<br>**ArkTS-Sta起始版本**：23 |
| AUDIO_JANK_FRAME<sup>21+</sup> | string | 是 | 应用音频卡顿事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 21开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：21<br>**ArkTS-Sta起始版本**：23 |
| SCROLL_ARKWEB_FLING_JANK<sup>23+</sup> | string | 是 | ArkWeb抛滑丢帧事件。系统事件名称常量。<br>**原子化服务API（仅ArkTS-Dyn）：** 从API version 23开始，该参数支持在原子化服务中使用。<br>**ArkTS-Dyn起始版本**：23<br>**ArkTS-Sta起始版本**：23 |

## param

### 常量

提供参数名称常量。

**原子化服务API（仅ArkTS-Dyn）：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**ArkTS-Dyn起始版本**：9

**ArkTS-Sta起始版本**：23

| 名称                            | 类型   | 只读   | 说明               |
| ------------------------------- | ------ | ------ | ------------------ |
| USER_ID                         | string | 是 | 用户自定义ID。     |
| DISTRIBUTED_SERVICE_NAME        | string | 是 | 分布式服务名称。   |
| DISTRIBUTED_SERVICE_INSTANCE_ID | string | 是 | 分布式服务实例ID。 |

## ExternalLogManager

external_log日志管理者类，用于对当前应用的external_log进行管理。

external_log由[addWatcher](#hiappeventaddwatcher)接口订阅到的系统事件信息获取，表示系统事件的故障日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

### onCapacityReached

onCapacityReached(container: ExternalLogContainer): void

当应用沙箱内某一个external_log目录容量达到阈值时回调此函数，用于管理给定的external_log容器中包含的external_log。

external_log目录当前规格可参考[规格](../../dfx/external-log.md#日志规格)，各目录的阈值可参考[阈值](../../dfx/external-log.md#约束与限制)。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| container   | [ExternalLogContainer](#externallogcontainer) | 是   | external_log容器类，包含当前应用所有的external_log信息。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    hilog.info(0x0000, 'testTag', `[MyLogManager] 容量达到阈值`);
  }
};
```

## ExternalLogContainer

external_log容器，包含当前应用所有的external_log信息，支持获取应用内特定规格的external_log。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

### getAllLogs

getAllLogs(): Set&lt;ExternalLogWrapper&gt;

获取当前应用内所有external_log的文件信息。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| [Set&lt;ExternalLogWrapper&gt;](#externallogwrapper) | external_log日志信息包装类的集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有日志信息详情
    let allLogs: Set<hiAppEvent.ExternalLogWrapper> = container.getAllLogs();
  }
};
```

### getAllLogFiles

getAllLogFiles(): Set&lt;string&gt;

获取当前应用内所有external_log的日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内所有的external_log日志文件路径字符串集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有external_log日志文件路径
    let allFiles: Set<string> = container.getAllLogFiles();
  }
};
```

### getLogFilesOfSysEvent

getLogFilesOfSysEvent(event: string): Set&lt;string&gt;

获取当前应用内指定事件类型的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| event  | string | 是   | 事件类型，如"APP_CRASH"。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内指定类型的external_log日志文件路径字符串集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取指定事件类型external_log日志文件路径
    let crashFiles: Set<string> = container.getLogFilesOfSysEvent('APP_CRASH');
  }
};
```

### getLogFilesGeneratedAfter

ArkTS-Dyn: getLogFilesGeneratedAfter(timePoint: number): Set&lt;string&gt;

ArkTS-Sta: getLogFilesGeneratedAfter(timePoint: long): Set&lt;string&gt;

获取当前应用内指定时间后生成的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| timePoint | ArkTS-Dyn: number<br>ArkTS-Sta: long | 是   | 精确到毫秒的时间戳。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内指定时间后生成的external_log日志文件路径字符串集合。 |

**示例：**

ArkTS-Dyn示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取指定时间后生成的external_log日志文件路径
    let timePoint: number = Date.now() - 60 * 60 * 1000; // 当前时间戳减1小时
    let files: Set<string> = container.getLogFilesGeneratedAfter(timePoint);
  }
};
```

ArkTS-Sta示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取指定时间后生成的external_log日志文件路径
    let timePoint: long = Date.now() - 60 * 60 * 1000; // 当前时间戳减1小时
    let files: Set<string> = container.getLogFilesGeneratedAfter(timePoint);
  }
};
```

### getLogFilesGeneratedBefore

ArkTS-Dyn: getLogFilesGeneratedBefore(timePoint: number): Set&lt;string&gt;

ArkTS-Sta: getLogFilesGeneratedBefore(timePoint: long): Set&lt;string&gt;

获取当前应用内指定时间前生成的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| timePoint | ArkTS-Dyn: number<br>ArkTS-Sta: long | 是   | 精确到毫秒的时间戳。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内指定时间前生成的external_log日志文件路径字符串集合。 |

**示例：**

ArkTS-Dyn示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取指定时间前生成的external_log日志文件路径
    let timePoint: number = Date.now() - 60 * 60 * 1000; // 当前时间戳减1小时
    let files: Set<string> = container.getLogFilesGeneratedBefore(timePoint);
  }
};
```

ArkTS-Sta示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取指定时间前生成的external_log日志文件路径
    let timePoint: long = Date.now() - 60 * 60 * 1000; // 当前时间戳减1小时
    let files: Set<string> = container.getLogFilesGeneratedBefore(timePoint);
  }
};
```

### getLogFilesLargerThan

ArkTS-Dyn: getLogFilesLargerThan(sizeKb: number): Set&lt;string&gt;

ArkTS-Sta: getLogFilesLargerThan(sizeKb: long): Set&lt;string&gt;

获取当前应用内大于指定大小的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| sizeKb | ArkTS-Dyn: number<br>ArkTS-Sta: long | 是   | 文件大小，单位KB。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内大于指定大小的external_log日志文件路径字符串集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取大于指定大小的external_log日志文件路径
    let files: Set<string> = container.getLogFilesLargerThan(100);
  }
};
```

### getLogFilesSmallerThan

ArkTS-Dyn: getLogFilesSmallerThan(sizeKb: number): Set&lt;string&gt;

ArkTS-Sta: getLogFilesSmallerThan(sizeKb: long): Set&lt;string&gt;

获取当前应用内小于指定大小的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| sizeKb | ArkTS-Dyn: number<br>ArkTS-Sta: long | 是   | 文件大小，单位KB。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内小于指定大小的external_log日志文件路径字符串集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取小于指定大小的external_log日志文件路径
    let files: Set<string> = container.getLogFilesSmallerThan(100);
  }
};
```

### getLogNumber

ArkTS-Dyn: getLogNumber(): number

ArkTS-Sta: getLogNumber(): int

获取当前应用内external_log目录日志文件数量。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| ArkTS-Dyn: number<br>ArkTS-Sta: int | 当前应用内external_log目录日志文件数量。 |

**示例：**

ArkTS-Dyn示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取external_log目录日志文件数量
    let num: number = container.getLogNumber();
  }
};
```

ArkTS-Sta示例：
```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取external_log目录日志文件数量
    let num: int = container.getLogNumber();
  }
};
```

### getFirstGeneratedLogFiles

ArkTS-Dyn: getFirstGeneratedLogFiles(num: number): Set&lt;string&gt;

ArkTS-Sta: getFirstGeneratedLogFiles(num: int): Set&lt;string&gt;

获取当前应用内给定数量最早生成的external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型   | 必填 | 说明                                         |
| ------ | ------ | ---- | -------------------------------------------- |
| num | ArkTS-Dyn: number<br>ArkTS-Sta: int | 是   | 给定最早生成的文件数量。 |

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Set&lt;string&gt; | 当前应用内给定数量最早生成的external_log日志文件路径字符串集合。 |

**示例：**

```ts
// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取最早生成的6个external_log日志文件路径
    let files: Set<string> = container.getFirstGeneratedLogFiles(6);
  }
};
```

## ExternalLogWrapper

external_log包装类，记录当前应用内external_log日志文件的路径、生成时间、事件类型、文件大小信息。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

### getFilePath

getFilePath(): string

获取external_log日志文件路径。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| string | 当前应用内external_log日志文件路径。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义 ExternalLogManager 实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有日志信息详情
    let allLogs: Set<hiAppEvent.ExternalLogWrapper> = container.getAllLogs();
    for (const log of Array.from(allLogs)) {
      hilog.info(0x0000, 'hiAppEvent', `[MyLogManager] 文件: ${log.getFilePath()}`);
    }
  }
};
```

### getGenerationTime

ArkTS-Dyn: getGenerationTime(): number

ArkTS-Sta: getGenerationTime(): long

获取当前应用内external_log日志文件生成时间。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| ArkTS-Dyn: number<br>ArkTS-Sta: long | external_log日志文件生成时间。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义 ExternalLogManager 实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有日志信息详情
    let allLogs: Set<hiAppEvent.ExternalLogWrapper> = container.getAllLogs();
    for (const log of Array.from(allLogs)) {
      hilog.info(0x0000, 'hiAppEvent', `[MyLogManager] 时间: ${log.getGenerationTime()}`);
    }
  }
};
```

### getSizeInKb

ArkTS-Dyn: getSizeInKb(): number

ArkTS-Sta: getSizeInKb(): long

获取当前应用内external_log日志文件大小，单位KB。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| ArkTS-Dyn: number<br>ArkTS-Sta: long | external_log日志文件大小，单位KB。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义 ExternalLogManager 实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有日志信息详情
    let allLogs: Set<hiAppEvent.ExternalLogWrapper> = container.getAllLogs();
    for (const log of Array.from(allLogs)) {
      hilog.info(0x0000, 'hiAppEvent', `[MyLogManager] 大小: ${log.getSizeInKb()}KB,`);
    }
  }
};
```

### getSysEvent

getSysEvent(): string

获取当前应用内external_log日志文件事件类型。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| string | external_log日志文件事件类型。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义 ExternalLogManager 实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
    // 获取所有日志信息详情
    let allLogs: Set<hiAppEvent.ExternalLogWrapper> = container.getAllLogs();
    for (const log of Array.from(allLogs)) {
      hilog.info(0x0000, 'hiAppEvent', `[MyLogManager] 事件: ${log.getSysEvent()}`);
    }
  }
};
```

## hiAppEvent.registerExternalLogManager

registerExternalLogManager(logMngr: ExternalLogManager): void

注册external_log日志文件管理者，只允许注册一次，已注册成功重复注册返回失败。

注册不会持久化，应用启动不会继承上一次的注册状态，需要重新注册。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**参数：**

| 参数名 | 类型                          | 必填 | 说明           |
| ------ | ---------------------------- | ---- | -------------- |
| logMngr | [ExternalLogManager](#externallogmanager)  | 是   | external_log日志管理者类。 |

**错误码：**

以下错误码的详细介绍请参见[应用事件打点错误码](errorcode-hiappevent.md)。

| 错误码ID | 错误信息                         |
| -------- | -------------------------------- |
| 11106001 | State error. Possible causes: 1. Log manager already registered. |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 定义ExternalLogManager实现
let myLogManager: hiAppEvent.ExternalLogManager = {
  onCapacityReached(container: hiAppEvent.ExternalLogContainer): void {
  }
};

// 注册管理者，当external_log目录达到阈值时，回调onCapacityReached
try {
  hiAppEvent.registerExternalLogManager(myLogManager);
  hilog.info(0x0000, 'hiAppEvent', '[App] ExternalLogManager 注册成功');
} catch (e) {
  hilog.info(0x0000, 'hiAppEvent', `[App] 注册失败: ${e.code}, ${e.message}`);
}
```

## hiAppEvent.isExternalLogManagerRegistered

isExternalLogManagerRegistered(): boolean

查询external_log日志文件管理者是否注册。

**ArkTS-Dyn起始版本**：26.0.1

**ArkTS-Sta起始版本**：26.0.1

**原子化服务API（仅ArkTS-Dyn）：** 从API版本26.0.1开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**返回值：**

| 类型                                | 说明                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| boolean | 已注册返回true，未注册返回false。 |

**示例：**

```ts
import { hilog } from '@kit.PerformanceAnalysisKit';

// 检查是否已注册
let registered: boolean = hiAppEvent.isExternalLogManagerRegistered();
hilog.info(0x0000, 'hiAppEvent', `[App] 已注册: ${registered}`);
```