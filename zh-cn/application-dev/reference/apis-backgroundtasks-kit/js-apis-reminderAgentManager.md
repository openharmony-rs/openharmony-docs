# @ohos.reminderAgentManager (后台代理提醒)

<!--Kit: Background Tasks Kit-->
<!--Subsystem: Resourceschedule-->
<!--Owner: @cheng-shichang-->
<!--Designer: @zhouben25-->
<!--Tester: @leetestnady-->
<!--Adviser: @HelloCrease-->

本模块提供后台代理提醒的能力，即当应用被冻结或应用退出时，定时提醒功能将被系统服务代理。开发者可以调用本模块接口创建定时提醒，提醒类型支持倒计时、日历、闹钟三种。开发指导请参考[代理提醒开发指南](../../task-management/agent-powered-reminder.md)。

> **说明：**
>
> - 本模块同时支持ArkTS-Dyn、ArkTS-Sta。
>
> - 本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。


## 导入模块

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';
```

## reminderAgentManager.publishReminder

ArkTS-Dyn: publishReminder(reminderReq: ReminderRequest, callback: AsyncCallback\<number>): void

ArkTS-Sta: publishReminder(reminderReq: ReminderRequest, callback: AsyncCallback\<int>): void

发布后台代理提醒。使用callback异步回调。

> **说明：**
>
> 该接口需要申请通知弹窗权限[notificationManager.requestEnableNotification](../apis-notification-kit/js-apis-notificationManager.md#notificationmanagerrequestenablenotification10)后调用。
>
> <!--RP1--><!--RP1End-->

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

  | 参数名 | 类型 | 必填 | 说明 |
  | -------- | -------- | -------- | -------- |
  | reminderReq | [ReminderRequest](#reminderrequest) | 是 | 需要发布的代理提醒实例。 |
  | callback | ArkTS-Dyn: AsyncCallback\<number> <br> ArkTS-Sta: AsyncCallback\<int> | 是 | 回调函数，当代理提醒发布成功，err为undefined，data为当前发布提醒的id；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700001    | Notification is not enabled. |
| 1700002    | The number of reminders exceeds the limit. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

reminderAgentManager.publishReminder(timer, (err: BusinessError, reminderId: number) => {
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info("callback, reminderId = " + reminderId);
  }
});
```

ArkTS-Sta示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

// publishReminder回调
let publishCallback = (err: BusinessError | null, reminderId: int | undefined | null): void => {
  if (err) {
    console.error(`Failed to publish reminder. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in publishing reminder, id is ${JSON.stringify(reminderId)}.`);
  }
}

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

reminderAgentManager.publishReminder(timer, publishCallback);
```

## reminderAgentManager.publishReminder

ArkTS-Dyn: publishReminder(reminderReq: ReminderRequest): Promise\<number>

ArkTS-Sta: publishReminder(reminderReq: ReminderRequest): Promise\<int>

发布后台代理提醒。使用Promise异步回调。

> **说明：**
>
> 该接口需要申请通知弹窗权限[notificationManager.requestEnableNotification](../apis-notification-kit/js-apis-notificationManager.md#notificationmanagerrequestenablenotification10)后调用。
>
> <!--RP1--><!--RP1End-->

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

  | 参数名 | 类型 | 必填 | 说明 |
  | -------- | -------- | -------- | -------- |
  | reminderReq | [ReminderRequest](#reminderrequest) | 是 | 需要发布的代理提醒实例。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| ArkTS-Dyn: Promise\<number> <br> ArkTS-Sta: Promise\<int> | Promise对象，返回当前发布提醒的id。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700001    | Notification is not enabled. |
| 1700002    | The number of reminders exceeds the limit. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

reminderAgentManager.publishReminder(timer).then((reminderId: number) => {
  console.info("promise, reminderId = " + reminderId);
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

reminderAgentManager.publishReminder(timer).then((reminderId: int) => {
  console.info(`Succeeded in publishing reminder, reminderId is  ${JSON.stringify(reminderId)}.`);
}).catch((err): void => {
  console.error(`Failed to publish reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.cancelReminder

ArkTS-Dyn: cancelReminder(reminderId: number, callback: AsyncCallback\<void>): void

ArkTS-Sta: cancelReminder(reminderId: int, callback: AsyncCallback\<void>): void

取消指定id的代理提醒。使用callback异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是 | 需要取消的代理提醒的id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |
| callback | AsyncCallback\<void> | 是 | 回调函数，当取消代理提醒成功，err为undefined；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700003    | The reminder does not exist. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: number = 1;
reminderAgentManager.cancelReminder(reminderId, (err: BusinessError) => {
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info("cancelReminder callback");
  }
});
```

ArkTS-Sta示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let cancelCallback = (err: BusinessError | null): void => {
  if (err) {
    console.error(`Failed to cancel reminder. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in canceling reminder`);
  }
}

let reminderId: int = 1;
reminderAgentManager.cancelReminder(reminderId, cancelCallback);
```

## reminderAgentManager.cancelReminder

ArkTS-Dyn: cancelReminder(reminderId: number): Promise\<void>

ArkTS-Sta: cancelReminder(reminderId: int): Promise\<void>

取消指定id的代理提醒。使用Promise异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是 | 需要取消的代理提醒的id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700003    | The reminder does not exist. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: number = 1;
reminderAgentManager.cancelReminder(reminderId).then(() => {
  console.info("cancelReminder promise");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: int = 1;
reminderAgentManager.cancelReminder(reminderId).then(() => {
  console.info(`Succeeded in canceling reminder`);
}).catch((err): void => {
  console.error(`Failed to cancel reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.getValidReminders

getValidReminders(callback: AsyncCallback<Array\<ReminderRequest>>): void

获取当前应用设置的所有[有效（未过期）的代理提醒](../../task-management/agent-powered-reminder.md#约束与限制)。使用callback异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| callback | AsyncCallback\<Array\<[ReminderRequest](#reminderrequest)>> | 是 | 回调函数，当查询代理提醒成功，err为undefined，data为当前应用设置的所有有效（未过期）的代理提醒；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.getValidReminders((err: BusinessError, reminders: Array<reminderAgentManager.ReminderRequest>) => {
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
  }
});
```

ArkTS-Sta示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let getCallback = (err: BusinessError | null, reminders: Array<reminderAgentManager.ReminderRequest> | undefined | null) => {
  if (err) {
    console.error(`Failed to get reminder. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
  }
}

reminderAgentManager.getValidReminders(getCallback);
```

## reminderAgentManager.getValidReminders

getValidReminders(): Promise\<Array\<ReminderRequest>>

获取当前应用设置的所有[有效（未过期）的代理提醒](../../task-management/agent-powered-reminder.md#约束与限制)。使用Promise异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<Array\<[ReminderRequest](#reminderrequest)>> | Promise对象，返回当前应用设置的所有有效（未过期）的代理提醒。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.getValidReminders().then((reminders: Array<reminderAgentManager.ReminderRequest>) => {
  console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
}); 
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.getValidReminders().then((reminders: Array<reminderAgentManager.ReminderRequest>) => {
  console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
}).catch((err): void => {
  console.error(`Failed to get reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.cancelAllReminders

cancelAllReminders(callback: AsyncCallback\<void>): void

取消当前应用设置的所有代理提醒。使用callback异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| callback | AsyncCallback\<void> | 是 | 回调函数，当取消代理提醒成功，err为undefined；否则为错误对象。  |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.cancelAllReminders((err: BusinessError) =>{
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info("cancelAllReminders callback")
  }
});
```

ArkTS-Sta示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let cancelCallback = (err: BusinessError | null) => {
  if (err) {
    console.error(`Failed to cancel all reminder. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in canceling all reminders.`);
  }
}

reminderAgentManager.cancelAllReminders(cancelCallback);
```

## reminderAgentManager.cancelAllReminders

cancelAllReminders(): Promise\<void>

取消当前应用设置的所有代理提醒。使用Promise异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID   | 错误信息 |
| --------- | ------- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700004    | The bundle name does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.cancelAllReminders().then(() => {
  console.info("cancelAllReminders promise")
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.cancelAllReminders().then(() => {
  console.info(`Succeeded in canceling all reminders.`);
}).catch((err): void => {
  console.error(`Failed to cancel all reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.addNotificationSlot

addNotificationSlot(slot: NotificationSlot, callback: AsyncCallback\<void>): void

添加通知渠道。使用callback异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| slot | [NotificationSlot](../apis-notification-kit/js-apis-inner-notification-notificationSlot.md#notificationslot-1) | 是 | 通知渠道实例，仅支持设置其notificationType属性。 |
| callback | AsyncCallback\<void> | 是 | 回调函数，当添加NotificationSlot成功，err为undefined；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let mySlot: notificationManager.NotificationSlot = {
  notificationType: notificationManager.SlotType.SOCIAL_COMMUNICATION
}

reminderAgentManager.addNotificationSlot(mySlot, (err: BusinessError) => {
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info("addNotificationSlot callback");
  }
});
```

ArkTS-Sta示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let addCallback = (err: BusinessError | null) => {
  if (err) {
    console.error(`Failed to add slot. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in adding slot.`);
  }
}

let mySlot: notificationManager.NotificationSlot = {
  notificationType: notificationManager.SlotType.SOCIAL_COMMUNICATION
}

reminderAgentManager.addNotificationSlot(mySlot, addCallback);
```

## reminderAgentManager.addNotificationSlot

addNotificationSlot(slot: NotificationSlot): Promise\<void>

添加通知渠道。使用Promise异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| slot | [NotificationSlot](../apis-notification-kit/js-apis-inner-notification-notificationSlot.md#notificationslot-1) | 是 | 通知渠道实例，仅支持设置其notificationType属性。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let mySlot: notificationManager.NotificationSlot = {
  notificationType: notificationManager.SlotType.SOCIAL_COMMUNICATION
}
reminderAgentManager.addNotificationSlot(mySlot).then(() => {
  console.info("addNotificationSlot promise");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let mySlot: notificationManager.NotificationSlot = {
  notificationType: notificationManager.SlotType.SOCIAL_COMMUNICATION
}
reminderAgentManager.addNotificationSlot(mySlot).then(() => {
  console.info(`Succeeded in adding slot.`);
}).catch((err): void => {
  console.error(`Failed to add slot. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.removeNotificationSlot

removeNotificationSlot(slotType: notification.SlotType, callback: AsyncCallback\<void>): void

删除指定的通知渠道类型，使用callback异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| slotType | [notification.SlotType](../apis-notification-kit/js-apis-notification.md#slottype) | 是 | 通知渠道类型。 |
| callback | AsyncCallback\<void> | 是 | 回调函数，当删除成功，err为undefined；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.removeNotificationSlot(notificationManager.SlotType.CONTENT_INFORMATION,
  (err: BusinessError) => {
  if (err.code) {
    console.error("callback err code:" + err.code + " message:" + err.message);
  } else {
    console.info("removeNotificationSlot callback");
  }
});
```

ArkTS-Sta示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let removeCallback = (err: BusinessError | null) => {
  if (err) {
    console.error(`Failed to remove slot. Code is ${err.code}, message is ${err.message}`);
  } else {
    console.info(`Succeeded in removing slot.`);
  }
}

reminderAgentManager.removeNotificationSlot(notificationManager.SlotType.CONTENT_INFORMATION, removeCallback);
```

## reminderAgentManager.removeNotificationSlot

removeNotificationSlot(slotType: notification.SlotType): Promise\<void>

删除指定的通知渠道类型，使用Promise异步回调。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| -------- | -------- | -------- | -------- |
| slotType | [notification.SlotType](../apis-notification-kit/js-apis-notification.md#slottype) | 是 | 通知渠道类型。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

**示例：**

ArkTS-Dyn示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.removeNotificationSlot(notificationManager.SlotType.CONTENT_INFORMATION).then(() => {
  console.info("removeNotificationSlot promise");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { notificationManager } from '@kit.NotificationKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.removeNotificationSlot(notificationManager.SlotType.CONTENT_INFORMATION).then(() => {
  console.info(`Succeeded in removing slot.`);
}).catch((err): void => {
  console.error(`Failed to remove slot. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.getAllValidReminders

getAllValidReminders(): Promise\<Array\<ReminderInfo>>

获取当前应用设置的所有[有效（未过期）的代理提醒](../../task-management/agent-powered-reminder.md#约束与限制)。使用Promise异步回调。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**返回值：**

| 类型                                              | 说明                                                         |
| ------------------------------------------------- | ------------------------------------------------------------ |
| Promise\<Array\<[ReminderInfo](#reminderinfo)>> | Promise对象，返回当前应用设置的所有有效（未过期）的代理提醒。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息           |
| -------- | ------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.getAllValidReminders().then((reminders: Array<reminderAgentManager.ReminderInfo>) => {
  console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
}); 
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

reminderAgentManager.getAllValidReminders().then((reminders: Array<reminderAgentManager.ReminderInfo>) => {
  console.info(`Succeeded in getting reminder, info is ${JSON.stringify(reminders)}.`);
}).catch((err): void => {
  console.error(`Failed to get reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.addExcludeDate

ArkTS-Dyn: addExcludeDate(reminderId: number, date: Date): Promise\<void>

ArkTS-Sta: addExcludeDate(reminderId: int, date: Date): Promise\<void>

为指定id的周期性的日历提醒，添加不提醒日期（如每天提醒的日历，设置周二不提醒）。使用Promise异步回调。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是   | 需要添加不提醒日期的代理提醒id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |
| date       | Date   | 是   | 不提醒的日期。                     |

**返回值：**

| 类型           | 说明                      |
| -------------- | ------------------------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                                       |
| -------- | ---------------------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 1700003  | The reminder does not exist.                   |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: number = 1;
let date = new Date();
reminderAgentManager.addExcludeDate(reminderId, date).then(() => {
  console.info("addExcludeDate promise");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: int = 1;
let date = new Date();
reminderAgentManager.addExcludeDate(reminderId, date).then(() => {
  console.info(`Succeeded in adding exclude date.`);
}).catch((err): void => {
  console.error(`Failed to add exclude date. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.deleteExcludeDates

ArkTS-Dyn: deleteExcludeDates(reminderId: number): Promise\<void>

ArkTS-Sta: deleteExcludeDates(reminderId: int): Promise\<void>

为指定id的周期性的日历提醒，删除设置的所有不提醒日期。使用Promise异步回调。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是   | 需要删除不提醒日期的代理提醒id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |

**返回值：**

| 类型           | 说明                      |
| -------------- | ------------------------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 1700003  | The reminder does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: number = 1;
reminderAgentManager.deleteExcludeDates(reminderId).then(() => {
  console.info("deleteExcludeDates promise");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: int = 1;
reminderAgentManager.deleteExcludeDates(reminderId).then(() => {
  console.info(`Succeeded in deleting exclude dates`);
}).catch((err): void => {
  console.error(`Failed to delete exclude dates. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.getExcludeDates

ArkTS-Dyn: getExcludeDates(reminderId: number): Promise\<Array\<Date>>

ArkTS-Sta: getExcludeDates(reminderId: int): Promise\<Array\<Date>>

为指定id的周期性的日历提醒，查询设置的所有不提醒日期。使用Promise异步回调。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是   | 需要查询不提醒日期的代理提醒id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |

**返回值：**

| 类型                   | 说明                              |
| ---------------------- | --------------------------------- |
| Promise\<Array\<Date>> | Promise对象。返回特定日历设置的所有不提醒日期。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 1700003  | The reminder does not exist. |

**示例：**

ArkTS-Dyn示例：

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: number = 1;
reminderAgentManager.getExcludeDates(reminderId).then((dates) => {
  console.info("getExcludeDates promise length: " + dates.length);
  for (let i = 0; i < dates.length; i++) {
    console.info("getExcludeDates promise date is: " + dates[i].toString());
  }
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: int = 1;
reminderAgentManager.getExcludeDates(reminderId).then((dates: Array<Date>) => {
  console.info(`Succeeded in getting exclude dates, info is ${JSON.stringify(dates)}.`);
}).catch((err): void => {
  console.error(`Failed to get exclude dates. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.updateReminder

ArkTS-Dyn: updateReminder(reminderId: number, reminderReq: ReminderRequest): Promise\<void>

ArkTS-Sta: updateReminder(reminderId: int, reminderReq: ReminderRequest): Promise\<void>

更新指定id的代理提醒，使用Promise异步回调。仅[有效（未过期）](../../task-management/agent-powered-reminder.md#约束与限制)、未显示在通知中心的代理提醒支持更新。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是   | 需要更新的代理提醒的id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |
| reminderReq | [ReminderRequest](#reminderrequest) | 是   | 代理提醒对象实例，用于设置提醒类型、响铃时长等具体信息。 |

**返回值：**

| 类型                   | 说明                              |
| ---------------------- | --------------------------------- |
| Promise\<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)和[通用错误码](../errorcode-universal.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 1700003  | The reminder does not exist. |
| 1700007  | If the input parameter is not valid parameter. |

**示例：**

ArkTS-Dyn示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

let reminderId: number = 1;
reminderAgentManager.updateReminder(reminderId, timer).then(() => {
  console.info("update reminder succeed");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let timer: reminderAgentManager.ReminderRequestTimer = {
  reminderType: reminderAgentManager.ReminderType.REMINDER_TYPE_TIMER,
  triggerTimeInSeconds: 10
}

let reminderId: int = 1;
reminderAgentManager.updateReminder(reminderId, timer).then(() => {
  console.info(`Succeeded in updating reminder.`);
}).catch((err): void => {
  console.error(`Failed to update reminder. Code is ${err.code}, message is ${err.message}`);
});
```

## reminderAgentManager.cancelReminderOnDisplay

ArkTS-Dyn: cancelReminderOnDisplay(reminderId: number): Promise\<void>

ArkTS-Sta: cancelReminderOnDisplay(reminderId: int): Promise\<void>

取消当前通知中心内显示的通知卡片，不取消代理提醒数据。例如：每天重复的提醒，该提醒正在通知中心内显示，该接口将通知从通知中心内取消，并且会按照设定的周期，在第二天再次提醒。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| reminderId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 是   | 需要取消的代理提醒的id，代理提醒id会在调用[reminderAgentManager.publishReminder](#reminderagentmanagerpublishreminder)时作为返回值返回。 |

**返回值：**

| 类型                   | 说明                              |
| ---------------------- | --------------------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 1700003  | The reminder does not exist. |
| 1700007  | If the input parameter is not valid parameter. |

**示例：**

ArkTS-Dyn示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

let reminderId: number = 1;
reminderAgentManager.cancelReminderOnDisplay(reminderId).then(() => {
  console.info("cancel display reminder  succeed");
}).catch((err: BusinessError) => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

ArkTS-Sta示例：

```ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

let reminderId: int = 1;
reminderAgentManager.cancelReminderOnDisplay(reminderId).then(() => {
  console.info("cancel display reminder succeeded");
}).catch((err): void => {
  console.error("promise err code:" + err.code + " message:" + err.message);
});
```

## reminderAgentManager.subscribeReminderState

subscribeReminderState(callback: Callback\<Array\<ReminderState>>): Promise\<void>

订阅代理提醒状态。使用Promise异步回调。

从API版本26.1.0开始，如果应用被挂起或应用退出，系统会保存一份用户对代理提醒通知的处理结果。应用启动时，可通过本接口获取这些历史代理提醒处理结果；此外，当卡片进程刷新触发[onUpdateForm](../apis-form-kit/js-apis-app-form-formExtensionAbility.md#formextensionabilityonupdateform)回调，且该回调的wantParams参数中携带`has_reminder_agent_refresh_data`字段时，也可通过本接口获取历史处理结果。历史处理结果只会下发一次，应用需要做好应用内不同进程间的数据同步。

**需要权限：** ohos.permission.PUBLISH_AGENT_REMINDER

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| callback | Callback\<Array\<[ReminderState](#reminderstate)>> | 是   | 回调函数，返回代理提醒状态信息。 |

**返回值：**

| 类型                   | 说明                              |
| ---------------------- | --------------------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](../errorcode-universal.md)和[reminderAgentManager错误码](errorcode-reminderAgentManager.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 1700007  | If the input parameter is not valid parameter. |

**示例：**

ArkTS-Dyn示例：

``` ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

function reminderStateCallback(states: Array<reminderAgentManager.ReminderState>) {
  console.info('length is : ' + states.length);
}

reminderAgentManager.subscribeReminderState(reminderStateCallback).then(() => {
  console.info('subscribe succeed');
}).catch((err: BusinessError) => {
  console.error('promise err code:' + err.code + ' message:' + err.message);
});
```

ArkTS-Sta示例：

``` ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

function reminderStateCallback(states: Array<reminderAgentManager.ReminderState>) {
  console.info('length is : ' + states.length);
}

reminderAgentManager.subscribeReminderState(reminderStateCallback).then(() => {
  console.info('subscribe succeeded');
}).catch((err): void => {
  console.error('promise err code:' + err.code + ' message:' + err.message);
});
```

## reminderAgentManager.unsubscribeReminderState

unsubscribeReminderState(callback?: Callback\<Array\<ReminderState>>): Promise\<void>

取消订阅代理提醒状态。使用Promise异步回调。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

**参数：**

| 参数名     | 类型   | 必填 | 说明                               |
| ---------- | ------ | ---- | ---------------------------------- |
| callback | Callback\<Array\<[ReminderState](#reminderstate)>> | 否   | 回调函数。如果不传参数callback，则取消所有订阅。 |

**返回值：**

| 类型                   | 说明                              |
| ---------------------- | --------------------------------- |
| Promise\<void> | Promise对象，无返回结果。 |

**错误码：**

以下错误码的详细介绍请参见[reminderAgentManager错误码](errorcode-reminderAgentManager.md)。

| 错误码ID | 错误信息                     |
| -------- | ---------------------------- |
| 1700007  | If the input parameter is not valid parameter. |

**示例：**

ArkTS-Dyn示例：

``` ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';
import { BusinessError } from '@kit.BasicServicesKit';

function reminderStateCallback(states: Array<reminderAgentManager.ReminderState>) {
  console.info('length is : ' + states.length);
}

reminderAgentManager.unsubscribeReminderState(reminderStateCallback).then(() => {
  console.info('unsubscribe succeeded');
}).catch((err: BusinessError) => {
  console.error('promise err code:' + err.code + ' message:' + err.message);
});
```

ArkTS-Sta示例：

``` ts
import { reminderAgentManager } from '@kit.BackgroundTasksKit';

function reminderStateCallback(states: Array<reminderAgentManager.ReminderState>) {
  console.info('length is : ' + states.length);
}

reminderAgentManager.unsubscribeReminderState(reminderStateCallback).then(() => {
  console.info('unsubscribe succeeded');
}).catch((err): void => {
  console.error('promise err code:' + err.code + ' message:' + err.message);
});
```

## ActionButtonType

提醒上的按钮的类型。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| ACTION_BUTTON_TYPE_CLOSE | 0 | 表示关闭提醒的按钮。 |
| ACTION_BUTTON_TYPE_SNOOZE | 1 | 表示延时提醒的按钮，提醒次数和间隔通过[ReminderRequest](#reminderrequest)中snoozeTimes和timeInterval设置。 |

## ReminderType

提醒的类型。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| REMINDER_TYPE_TIMER | 0 | 表示提醒类型：倒计时。 |
| REMINDER_TYPE_CALENDAR | 1 | 表示提醒类型：日历。 |
| REMINDER_TYPE_ALARM | 2 | 表示提醒类型：闹钟。 |

## RingChannel

自定义提示音的音频播放通道。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 20

**ArkTS-Sta起始版本：** 23

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| RING_CHANNEL_ALARM | 0 | 闹钟通道。<br> **ArkTS-Dyn起始版本：** 20 <br> **ArkTS-Sta起始版本：** 23 |
| RING_CHANNEL_MEDIA | 1 | 媒体通道。<br> **ArkTS-Dyn起始版本：** 20 <br> **ArkTS-Sta起始版本：** 23 |
| RING_CHANNEL_NOTIFICATION | 2 | 通知通道。<br> **ArkTS-Dyn起始版本：** 23 <br> **ArkTS-Sta起始版本：** 23 |

## TimeZoneType

时区类型。用于时区变更时，按照变更后的时区重新计算提醒的目标时间。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**系统能力：** SystemCapability.Notification.ReminderAgent

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 值 | 说明 |
| -------- | -------- | -------- |
| DEFAULT | 0 | 默认。修改时区，提醒时间的计算方式与固定时区的行为相同；修改时间，提醒时间的计算方式与跟随系统时区的行为相同。建议根据业务场景，明确指定FIXED_TIME_ZONE或者SYSTEM_TIME_ZONE类型。 |
| FIXED_TIME_ZONE | 1 | 固定时区，用于抢票、开会等场景。例如：设备在东八区创建08:00的提醒，那么无论设备时区如何变化，都会在东八区的08:00提醒，即在东四区显示为04:00，修改系统时间不影响提醒目标时间。 |
| SYSTEM_TIME_ZONE | 2 | 跟随系统时区，用于早起闹钟、定点运动、睡觉等场景，例如：设备在东八区创建08:00的提醒，在东四区仍为08:00的提醒，修改系统时间不影响提醒目标时间。 |

## ActionButton

弹出的提醒中按钮的类型和标题。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| title | string | 否 | 否 | 按钮显示的标题。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| titleResource | string | 否 | 是 | 标题的资源ID，用于切换系统语言后读取对应标题信息。<br> **ArkTS-Dyn起始版本：** 11 <br> **ArkTS-Sta起始版本：** 23 |
| type | [ActionButtonType](#actionbuttontype) | 否 | 否 | 按钮的类型。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |


## WantAgent

跳转目标的ability信息。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| pkgName | string | 否 | 否 | 指明跳转目标的包名。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| abilityName | string | 否 | 否 | 指明跳转目标的ability名称。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| parameters | Record\<string, Object> | 否 | 是 | 需要传递到目标的参数。<br> **ArkTS-Dyn起始版本：** 12 <br> **ArkTS-Sta起始版本：** 23 |
| uri | string | 否 | 是 | 指明跳转目标的uri信息。<br> **ArkTS-Dyn起始版本：** 12 <br> **ArkTS-Sta起始版本：** 23 |


## MaxScreenWantAgent

通知中心弹出提醒时，全屏显示自动拉起目标的ability信息。该接口为预留接口，暂不支持使用。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| pkgName | string | 否 | 否 | 指明提醒到达时自动拉起的目标包名（如果设备在使用中，则只弹出通知横幅框）。 |
| abilityName | string | 否 | 否 | 指明提醒到达时自动拉起的目标ability名（如果设备在使用中，则只弹出通知横幅框）。 |

## NotificationRequestProxy

通知请求信息。

**ArkTS-Dyn起始版本：** 26.0.0

**ArkTS-Sta起始版本：** 26.0.0

**系统能力：** SystemCapability.Notification.ReminderAgent

**模型约束：** 此接口仅可在Stage模型下使用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| appMessageId | string | 否 | 是 | 应用发送通知携带的唯一标识字段，用于通知去重，默认为空。具体请参考[NotificationRequest.appMessageId](../apis-notification-kit/js-apis-inner-notification-notificationRequest.md#notificationrequest-1)。 |
| isAlertOnce | boolean | 否 | 是 | 发布或更新该通知时，是否只进行一次通知提醒，默认为false。具体请参考[NotificationRequest.isAlertOnce](../apis-notification-kit/js-apis-inner-notification-notificationRequest.md#notificationrequest-1)。<br/> - true：仅首次发布通知时进行提醒，后续更新该通知时，提醒方式变更为[LEVEL_LOW](../apis-notification-kit/js-apis-notificationManager.md#slotlevel)。<br/> - false：每次均按照配置的通知提醒方式进行提醒。 |

## ReminderRequest

代理提醒对象，用于设置提醒类型、响铃时长等具体信息。

在API版本26.1.0之前，倒计时和闹钟类型的代理提醒不支持在通知中心一键清除；从API版本26.1.0开始，所有代理提醒的通知都支持在通知中心一键清除。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

<!--Table: 20%; 20%; 8%; 8%; 44%-->
| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| reminderType | [ReminderType](#remindertype) | 否 | 否 | 指明代理提醒类型。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| actionButton | [[ActionButton?, ActionButton?, ActionButton?]](#actionbutton) | 否 | 是 | 弹出的提醒通知中显示的按钮。<br>针对三方应用：最多支持两个按钮。<br>针对系统应用：从API version 10开始最多支持三个按钮，API version 10之前的版本最多支持两个按钮。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| wantAgent | [WantAgent](#wantagent) | 否 | 是 | 点击通知后需要跳转的目标ability信息。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| maxScreenWantAgent | [MaxScreenWantAgent](#maxscreenwantagent) | 否 | 是 | 提醒到达时，全屏显示自动拉起目标的ability信息。如果设备正在使用中，则弹出一个通知横幅框。 <br> 说明：该接口为预留接口，暂不支持使用。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| ringDuration | ArkTS-Dyn: number <br> ArkTS-Sta: long | 否 | 是 | 指明响铃时长。<br> 单位：s，默认1s，范围：[0, 1800]。<br>值为0时：跟随系统设置中的通知铃声。 <br>值大于0时：如果设置了[ReminderRequest.customRingUri](#reminderrequest)，则在指定的通道[ReminderRequest.ringChannel](#reminderrequest)上响铃。否则使用代理提醒默认的自定义提示音。<br>响铃同时会触发振动，从API版本26.0.0开始，支持长振动，振动时长与响铃时长一致。API版本26.0.0之前版本，响铃时会快速振动一次。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| snoozeTimes | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明延时提醒次数，默认0次（不适用于倒计时提醒类型）。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| timeInterval | ArkTS-Dyn: number <br> ArkTS-Sta: long | 否 | 是 | 执行延时提醒间隔。<br> 单位：s，最少30s（不适用于倒计时提醒类型）。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| title | string | 否 | 是 | 指明提醒标题。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| titleResourceId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明提醒标题的资源ID，通过`$r(资源名称).id`方法获取。<br> **ArkTS-Dyn起始版本：** 18 <br> **ArkTS-Sta起始版本：** 23 |
| content | string | 否 | 是 | 指明提醒内容。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| contentResourceId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明提醒内容的资源ID，通过`$r(资源名称).id`方法获取。<br> **ArkTS-Dyn起始版本：** 18 <br> **ArkTS-Sta起始版本：** 23 |
| expiredContent | string | 否 | 是 | 指明提醒过期后需要显示的内容。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| expiredContentResourceId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明提醒过期后内容的资源ID，通过`$r(资源名称).id`方法获取。<br> **ArkTS-Dyn起始版本：** 18 <br> **ArkTS-Sta起始版本：** 23 |
| snoozeContent | string | 否 | 是 | 指明延时提醒时需要显示的内容（不适用于倒计时提醒类型）。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| snoozeContentResourceId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明延时提醒内容的资源ID，通过`$r(资源名称).id`方法获取。<br> **ArkTS-Dyn起始版本：** 18 <br> **ArkTS-Sta起始版本：** 23 |
| notificationId | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 指明提醒使用的通知的id号，需开发者传入，相同id号的提醒会覆盖，默认值为0。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| groupId | string | 否 | 是 | 指明提醒使用相同的组id。相同组id中，一个提醒被点击不再提醒后，组内其他提醒也会被取消。<br> **ArkTS-Dyn起始版本：** 11 <br> **ArkTS-Sta起始版本：** 23 |
| slotType | [notification.SlotType](../apis-notification-kit/js-apis-notificationManager.md#slottype) | 否 | 是 | 指明提醒的通知渠道类型。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| tapDismissed | boolean | 否 | 是 | 通知是否自动清除，默认值为true，具体请参考[NotificationRequest.tapDismissed](../apis-notification-kit/js-apis-inner-notification-notificationRequest.md#notificationrequest-1)。<br> - true：点击通知消息或通知按钮后，自动删除当前通知。<br> - false：点击通知消息或通知按钮后，保留当前通知。<br> **ArkTS-Dyn起始版本：** 10 <br> **ArkTS-Sta起始版本：** 23 |
| autoDeletedTime | ArkTS-Dyn: number <br> ArkTS-Sta: long | 否 | 是 | 自动清除的时间。<br> 数据格式：时间戳，单位：ms，具体请参考[NotificationRequest.autoDeletedTime](../apis-notification-kit/js-apis-inner-notification-notificationRequest.md#notificationrequest-1)。<br> **ArkTS-Dyn起始版本：** 10 <br> **ArkTS-Sta起始版本：** 23 |
| snoozeSlotType | [notification.SlotType](../apis-notification-kit/js-apis-notificationManager.md#slottype) | 否 | 是 | 指明延时提醒的通知渠道类型（不适用于倒计时提醒类型）。<br> **ArkTS-Dyn起始版本：** 11 <br> **ArkTS-Sta起始版本：** 23 |
| customRingUri | string | 否 | 是 | 指明自定义提示音的uri，提示音文件必须放在resources/rawfile目录下，支持m4a、aac、mp3、ogg、wav、flac、amr等格式。<br> **ArkTS-Dyn起始版本：** 11 <br> **ArkTS-Sta起始版本：** 23 |
| ringChannel | [RingChannel](#ringchannel) | 否 | 是 | 指明自定义提示音的音频播放通道，默认为闹钟通道。<br> **ArkTS-Dyn起始版本：** 20 <br> **ArkTS-Sta起始版本：** 23 |
| fixedTimeZone | [TimeZoneType](#timezonetype) | 否 | 是 | 时区类型，默认为TimeZoneType.DEFAULT。<br/>**ArkTS-Dyn起始版本：** 26.0.0 <br> **ArkTS-Sta起始版本：** 26.0.0 <br/>**模型约束：** 此接口仅可在Stage模型下使用。 |
| notificationRequestProxy | [NotificationRequestProxy](#notificationrequestproxy) | 否 | 是 | 通知请求信息，默认为空。<br/>**ArkTS-Dyn起始版本：** 26.0.0 <br> **ArkTS-Sta起始版本：** 26.0.0 <br/>**模型约束：** 此接口仅可在Stage模型下使用。 |

## ReminderRequestCalendar

日历实例对象，用于设置提醒的时间。ReminderRequestCalendar继承自[ReminderRequest](#reminderrequest)。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| dateTime | [LocalDateTime](#localdatetime) | 否 | 否 | 指明提醒的目标时间。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| repeatMonths | ArkTS-Dyn: Array\<number> <br> ArkTS-Sta: Array\<int> | 否 | 是 | 指明重复提醒的月份，范围：[1, 12]，默认为空。需和repeatDays一起使用。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| repeatDays | ArkTS-Dyn: Array\<number> <br> ArkTS-Sta: Array\<int> | 否 | 是 | 指明重复提醒的日期，范围：[1, 31]，默认为空。需和repeatMonths一起使用。<br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| daysOfWeek | ArkTS-Dyn: Array\<number> <br> ArkTS-Sta: Array\<int> | 否 | 是 | 指明每周哪几天需要重复提醒。范围为周一到周日，对应数字为1到7，默认为空。<br> **ArkTS-Dyn起始版本：** 11 <br> **ArkTS-Sta起始版本：** 23 |
| endDateTime | [LocalDateTime](#localdatetime) | 否 | 是 | 指明提醒的结束时间。<br> **ArkTS-Dyn起始版本：** 12 <br> **ArkTS-Sta起始版本：** 23 |


## ReminderRequestAlarm

闹钟实例对象，用于设置提醒的时间。ReminderRequestAlarm继承自[ReminderRequest](#reminderrequest)。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| hour | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 指明提醒的目标时刻，范围：[0, 23]。 |
| minute | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 指明提醒的目标分钟，范围：[0, 59]。 |
| daysOfWeek | ArkTS-Dyn: Array\<number> <br> ArkTS-Sta: Array\<int> | 否 | 是 | 指明每周哪几天需要重复提醒。范围为周一到周日，对应数字为1到7，默认为空。 |


## ReminderRequestTimer

倒计时实例对象，用于设置提醒的时间。ReminderRequestTimer继承自[ReminderRequest](#reminderrequest)。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| triggerTimeInSeconds | ArkTS-Dyn: number <br> ArkTS-Sta: long | 否 | 否 | 指明倒计时的秒数。<br> 单位：s <br> **ArkTS-Dyn起始版本：** 9 <br> **ArkTS-Sta起始版本：** 23 |
| repeatInterval | ArkTS-Dyn: number <br> ArkTS-Sta: long | 否 | 是 | 重复周期，无默认值，未赋值时，无重复周期。需和repeatCount一起使用。<br/>单位：s，范围：[86400, +∞)。超出范围返回错误码401。<br/> **ArkTS-Dyn起始版本：** 26.0.0 <br> **ArkTS-Sta起始版本：** 26.0.0 <br/>**模型约束：** 此接口仅可在Stage模型下使用。 |
| repeatCount | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 重复次数，默认值为0，无限次重复。需和repeatInterval一起使用。<br/>范围：[0, +∞)。超出范围返回错误码401。<br/> **ArkTS-Dyn起始版本：** 26.0.0 <br> **ArkTS-Sta起始版本：** 26.0.0 <br/>**模型约束：** 此接口仅可在Stage模型下使用。 |


## LocalDateTime

用于日历类提醒设置时指定时间信息。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 9

**ArkTS-Sta起始版本：** 23

| 名称 | 类型 | 只读 | 可选 | 说明 |
| -------- | -------- | -------- | -------- | -------- |
| year | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 年 |
| month | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 月，取值范围是[1, 12]。 |
| day | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 日，取值范围是[1, 31]。 |
| hour | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 时，取值范围是[0, 23]。 |
| minute | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 否 | 分，取值范围是[0, 59]。 |
| second | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否 | 是 | 秒，取值范围是[0, 59]。 |

## ReminderInfo

代理提醒信息，包含 ReminderRequest 和 ReminderId。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 12

**ArkTS-Sta起始版本：** 23

| 名称        | 类型                                | 只读 | 可选 | 说明                 |
| ----------- | ----------------------------------- | ---- | ---- | -------------------- |
| reminderId  | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否   | 否   | 发布提醒后返回的id。 |
| reminderReq | [ReminderRequest](#reminderrequest) | 否   | 否   | 代理提醒对象。       |

## ReminderState

代理提醒状态信息。状态信息会在如下两种情况发送通知：<br>
1. 用户点击代理提醒的通知按钮时，如果应用进程存在，则会发送用户点击的按钮类型的通知给应用。如果应用未运行，则无法收到通知。
2. 由于第1点不能保证应用可以收到通知，因此应用注册新的回调函数时，会将该应用下所有用户点击的按钮类型回调给应用。状态信息最多保存30天，应用注册新的回调函数时或者超过30天未注册回调函数，会删除缓存的状态信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Notification.ReminderAgent

**ArkTS-Dyn起始版本：** 23

**ArkTS-Sta起始版本：** 23

| 名称        | 类型                                  | 只读 | 可选 | 说明                 |
| ----------- | ------------------------------------- | ---- | ---- | -------------------- |
| reminderId  | ArkTS-Dyn: number <br> ArkTS-Sta: int | 否   | 否   | 发布提醒后返回的id。 |
| buttonType  | [ActionButtonType](#actionbuttontype) | 否   | 否   | 按钮类型。 |
| isMessageResent | boolean | 否   | 否   | 信息是否为重复发送。<br> - false：信息首次发送。具体场景包括：用户点击代理提醒的通知按钮时，应用进程存在；用户点击代理提醒的通知按钮时，应用未运行，后续应用注册新的回调函数。<br> - true：信息重复发送，具体场景为：应用进程存在，用户点击代理提醒的通知按钮后，应用注册新的回调函数。 |