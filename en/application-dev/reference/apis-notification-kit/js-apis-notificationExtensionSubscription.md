# @ohos.notificationExtensionSubscription (notificationExtensionSubscription)
<!--Kit: Notification Kit-->
<!--Subsystem: Notification-->
<!--Owner: @HuYueRong-->
<!--Designer: @wangsen1994-->
<!--Tester: @wanghong1997-->
<!--Adviser: @fang-jinxu-->
<!-- md-trans-meta sourceCommit=e332c666a85c6d05213b8e9f2c0aec0129df85ef translatedAt=2026-11-26T12:02:44.849Z pushedAt=2026-11-27T09:24:32.923Z nl=1 -->

This module provides the capabilities for managing notification extensions, including opening the notification extension subscription settings page, subscribing to and unsubscribing from notification extensions, and obtaining and setting the [notification authorization](../../notification/notification-glossary.md#notification-authorization) status.

> **NOTE**
>
> The initial APIs of this module are supported since API version 22. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> Notification extension events subscribed through this module are not delivered through the callbacks of this module's APIs. Instead, they are delivered through the callbacks (such as **onReceiveMessage**) of [NotificationSubscriberExtensionAbility](js-apis-notificationSubscriberExtensionAbility.md), and these callbacks are executed on the main thread of the **ExtensionAbility** instance.
## Modules to Import

```ts
import { notificationExtensionSubscription } from '@kit.NotificationKit';
import { BusinessError } from '@kit.BasicServicesKit';
```

## notificationExtensionSubscription.openSubscriptionSettings

openSubscriptionSettings(context: UIAbilityContext): Promise\<void\>

Opens the settings screen of notification extension subscription in a semi-modal dialog box. On this screen, the user can toggle on the **Allow access to notifications on this device** switch and grant access to notifications for specified applications. This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Parameters**

| Name  | Type                    | Mandatory| Description                |
| -------- | ------------------------ | ---- |--------------------|
| context | [UIAbilityContext](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | Yes | Context of the ability bound to the [notification setting](../../notification/notification-glossary.md#notification-setting) page. |

**Return value**

| Type    | Description| 
| ------- |--|
| Promise\<void\> | Promise that returns no value.| 

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                           |
| -------- | ----------------------------------- |
| 201      | Permission denied or current device not supported.     |  
| 1600001  | Internal error.                     |
| 1600018  | The notification settings window is already displayed.           |
| 1600023  | The application does not implement the NotificationSubscriberExtensionAbility.           |

**Example**

```ts
import { common } from '@kit.AbilityKit';

try {
  // Obtain the context from the component and ensure that the return value of this.getUIContext().getHostContext() is UIAbilityContext.
  let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  notificationExtensionSubscription.openSubscriptionSettings(context).then(() => {
    console.info(`openSubscriptionSettings success`);
  }).catch((e: Error) => {
    let error = e as BusinessError;
    console.error(`failed to call openSubscriptionSettings, code is ${error.code}, message is ${error.message}`)
  });
} catch (error) {
  console.error(`failed to call openSubscriptionSettings, code is ${error.code}, message is ${error.message}`)
}
```

## notificationExtensionSubscription.openSubscriptionSettingsWithResult

openSubscriptionSettingsWithResult(context: UIAbilityContext): Promise\<UserGrantSetting\>

Opens the settings screen of notification extension subscription in a semi-modal dialog box. On this screen, the user can toggle on the **Allow access to notifications on this device** switch and grant access to notifications for specified applications. This API uses a promise to return the result. When the semi-modal window is closed, the user-defined authorization result is returned.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Parameters**

| Name  | Type                    | Mandatory| Description                |
| -------- | ------------------------ | ---- |--------------------|
| context | [UIAbilityContext](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md) | Yes   | Context of the ability bound to the [notification setting](../../notification/notification-glossary.md#notification-setting) page. |

**Return value**

| Type    | Description|
| ------- |--|
| Promise\<[UserGrantSetting](#usergrantsetting)\> | Promise used to return the result of the authorization set by the user. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                           |
| -------- | ----------------------------------- |
| 201      | Permission denied or current device not supported.     |  
| 1600001  | Internal error.                     |
| 1600018  | The notification settings window is already displayed.           |
| 1600023  | The application does not implement the NotificationSubscriberExtensionAbility.           |

**Example**

```ts
import { common } from '@kit.AbilityKit';

try {
  // Obtain the context from the component and ensure that the return value of this.getUIContext().getHostContext() is UIAbilityContext.
  let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  notificationExtensionSubscription.openSubscriptionSettingsWithResult(context).then((data) => {
    console.info(`openSubscriptionSettingsWithResult success, data: ${JSON.stringify(data)}`);
  }).catch((e: Error) => {
    let error = e as BusinessError;
    console.error(`failed to call openSubscriptionSettingsWithResult, code is ${error.code}, message is ${error.message}`)
  });
} catch (error) {
  console.error(`failed to call openSubscriptionSettingsWithResult, code is ${error.code}, message is ${error.message}`)
}
```

## notificationExtensionSubscription.subscribe

subscribe(info: NotificationExtensionSubscriptionInfo[]): Promise\<void\>

Subscribes to the notification extension. You can subscribe to the notification extension only after obtaining the unique address of the Bluetooth device by calling the APIs related to the [Bluetooth modules](../../connectivity/connectivity-kit-intro.md#bluetooth). This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Parameters**

| Name    | Type                                       | Mandatory| Description                                       |
| -------- | ------------------------------------------- | ---- | ------------------------------------------- |
| info  | [NotificationExtensionSubscriptionInfo[]](js-apis-inner-notificationExtensionSubscriptionInfo.md) | Yes  | List of subscribed notifications (in array).|

**Return value**

| Type    | Description| 
| ------- |--|
| Promise\<void\> | Promise that returns no value.| 

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission denied or current device not supported. |
| 1600001  | Internal error.                                      |
| 1600003  | Failed to connect to the service.                    |
| 1600023  | The application does not implement the NotificationSubscriberExtensionAbility.           |

**Example**

```ts

let infos: notificationExtensionSubscription.NotificationExtensionSubscriptionInfo[] = [
  {
    addr: '01:23:45:67:89:AB', // Use the dynamically obtained Bluetooth address.
    type: notificationExtensionSubscription.SubscribeType.BLUETOOTH
  }
];
notificationExtensionSubscription.subscribe(infos).then(() => {
  console.info(`subscribe success`);
}).catch((err: BusinessError) => {
  console.error(`subscribe fail, code is ${err.code}, message is ${err.message}`);
});

```

## notificationExtensionSubscription.unsubscribe

unsubscribe(): Promise\<void\>

Unsubscribes from the notification extension. This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Return value**

| Type    | Description| 
| ------- |--|
| Promise\<void\> | Promise that returns no value.| 

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                           |
| -------- | ----------------------------------- |
| 201      | Permission denied or current device not supported. |
| 1600001  | Internal error.                     |
| 1600003  | Failed to connect to the service. |

**Example**

```ts

notificationExtensionSubscription.unsubscribe().then(() => {
  console.info(`unsubscribe success`);
}).catch((err: BusinessError) => {
  console.error(`unsubscribe fail, code is ${err.code}, message is ${err.message}`);
});
```

## notificationExtensionSubscription.getSubscribeInfo

getSubscribeInfo(): Promise\<NotificationExtensionSubscriptionInfo[]\>

Obtains the subscription information about the notification extension of this application. This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Return value**

| Type    | Description       | 
| ------- |-----------|
| Promise\<[NotificationExtensionSubscriptionInfo[]](js-apis-inner-notificationExtensionSubscriptionInfo.md)\> | Promise used to return the [NotificationExtensionSubscriptionInfo[]](js-apis-inner-notificationExtensionSubscriptionInfo.md) array.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                           |
| -------- | ----------------------------------- |
| 201      | Permission denied or current device not supported. |
| 1600001  | Internal error.                     |
| 1600003  | Failed to connect to the service. |

**Example**

```ts

notificationExtensionSubscription.getSubscribeInfo().then((data: notificationExtensionSubscription.NotificationExtensionSubscriptionInfo[]) => {
  console.info(`getSubscribeInfo successfully. Data: ${JSON.stringify(data)}`);
}).catch((err: BusinessError) => {
  console.error(`getSubscribeInfo fail, code is ${err.code}, message is ${err.message}`);
});
```

## notificationExtensionSubscription.isUserGranted

isUserGranted(): Promise\<boolean\>

Checks whether the **Allow access to notifications on this device** switch is toggled on. This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Return value**

| Type    | Description       | 
| ------- |-----------|
| Promise\<boolean\> | Promise used to return the result. The value **true** indicates that this feature is enabled, and **false** indicates the opposite.| 

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission denied or current device not supported. | 
| 1600001  | Internal error.                                      |
| 1600003  | Failed to connect to the service.                           |

**Example**

```ts

notificationExtensionSubscription.isUserGranted().then((isOpen: boolean) => {
  if (isOpen) {
    console.info('isUserGranted true');
  } else {
    console.info('isUserGranted false');
  }
}).catch((err: BusinessError) => {
  console.error(`isUserGranted fail, code is ${err.code}, message is ${err.message}`);
});
```

## notificationExtensionSubscription.getUserGrantedEnabledBundles

getUserGrantedEnabledBundles(): Promise\<GrantedBundleInfo[]\>

Obtains the applications that are allowed to access device notifications for the current application. This API uses a promise to return the result.

**System capability**: SystemCapability.Notification.Notification

**Required permissions**: ohos.permission.SUBSCRIBE_NOTIFICATION

**Return value**

| Type    | Description       |
| ------- |-----------|
| Promise\<[GrantedBundleInfo](js-apis-inner-notification-notificationCommonDef.md#grantedbundleinfo22)[]\>   | Promise used to return the list of applications that are allowed to access device notifications for the current application.        |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID| Error Message                           |
| -------- | ----------------------------------- |
| 201      | Permission denied or current device not supported.     |  
| 1600001  | Internal error.                     |
| 1600003  | Failed to connect to the service.          |

**Example**

```ts

notificationExtensionSubscription.getUserGrantedEnabledBundles().then((data: notificationExtensionSubscription.GrantedBundleInfo[]) => {
  console.info(`getUserGrantedEnabledBundles successfully. Data: ${JSON.stringify(data)}`);
}).catch((err: BusinessError) => {
  console.error(`getUserGrantedEnabledBundles fail, code is ${err.code}, message is ${err.message}`);
});
```

## notificationExtensionSubscription.getUserGrantedBundleIcon

getUserGrantedBundleIcon(bundleName: string): Promise\<image.PixelMap\>

Obtains the icons of the applications that are allowed to access device notifications in this application. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction**: This API can be used only in the stage model.

**System capability:** SystemCapability.Notification.Notification

**Required permission:** ohos.permission.SUBSCRIBE_NOTIFICATION

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | ------------------------ | ---- |--------------------|
| bundleName | string | Yes | Bundle name. |

**Return value**

| Type | Description |
| ------- |-----------|
| Promise\<[image.PixelMap](../apis-image-kit/arkts-apis-image-PixelMap.md)\> | Promise used to return the application icon. |

**Error codes**

For details about the following error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID | Error Message                            |
| -------- | ----------------------------------- |
| 201      | Permission denied.     |
| 801      | Capability not supported. |
| 1600001  | Internal error. Possible cause: 1.IPC communication failed. 2.Memory operation error. 3.Failed to obtain or decode the application icon. |
| 1600003  | Failed to connect to the service. |
| 1600022  | The specified bundle is invalid. Possible causes: 1. The application is not in the list. 2. The application is disabled. |

**Example**

```ts
import { image } from '@kit.ImageKit';

notificationExtensionSubscription.getUserGrantedBundleIcon('com.example.myapplication').then((data: image.PixelMap) => {
  console.info(`getUserGrantedBundleIcon successfully, pixel bytes number is ${data.getPixelBytesNumber()}`);
}).catch((err: BusinessError) => {
  console.error(`getUserGrantedBundleIcon fail, code is ${err.code}, message is ${err.message}`);
});
```

## notificationExtensionSubscription.disableUserGrantedByBundle

disableUserGrantedByBundle(bundle: GrantedBundleInfo): Promise\<void\>

Disables the device notification access for a specified application in this application. This API uses a promise to return the result.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

**System capability:** SystemCapability.Notification.Notification

**Required permission:** ohos.permission.SUBSCRIBE_NOTIFICATION

**Parameters**

| Name | Type | Mandatory | Description |
| -------- | ------------------------ | ---- |--------------------|
| bundle | [GrantedBundleInfo](js-apis-inner-notification-notificationCommonDef.md#grantedbundleinfo22) | Yes | Bundle information of authorized applications. |

**Return value**

| Type     | Description        |
| ------- |-----------|
| Promise\<void\> | Promise that returns no value. |

**Error codes**

For details about the following error codes, see [Universal Error Codes](../errorcode-universal.md) and [Notification Error Codes](errorcode-notification.md).

| ID | Error Message                            |
| -------- | ----------------------------------- |
| 201      | Permission verification failed. The application does not have the permission required to call the API.     |
| 801      | Capability not supported. Possible causes: <br>1. The hardware does not support the capability.<br>2. The chip does not support the capability.<br>3. A dependent service feature is not supported. |
| 1600001  | Internal error. Possible cause: 1.IPC communication failed. 2.Memory operation error. 3.Database operation failed. |
| 1600003  | Failed to connect to the service. |
| 1600022  | The specified bundle is invalid. |

**Example**

```ts
let bundle: notificationExtensionSubscription.GrantedBundleInfo = {
  bundleName: 'com.example.myapplication',
  appIndex: 0
};
notificationExtensionSubscription.disableUserGrantedByBundle(bundle).then(() => {
  console.info(`disableUserGrantedByBundle successfully`);
}).catch((err: BusinessError) => {
  console.error(`disableUserGrantedByBundle fail, code is ${err.code}, message is ${err.message}`);
});
```

## NotificationExtensionSubscriptionInfo

type NotificationExtensionSubscriptionInfo = _NotificationExtensionSubscriptionInfo

Describes the information about the notification extension subscription.

**System capability:** SystemCapability.Notification.Notification

| Type| Description|
| --- | --- |
| [_NotificationExtensionSubscriptionInfo](js-apis-inner-notificationExtensionSubscriptionInfo.md) | Describes the information about the notification extension subscription.|

## NotificationInfo

type NotificationInfo = _NotificationInfo

Defines the notification information in the [onReceiveMessage](js-apis-notificationSubscriberExtensionAbility.md#onreceivemessage) callback of the [notification subscription](../../notification/notification-glossary.md#notification-subscription) extension ability.

**System capability**: SystemCapability.Notification.Notification

| Type| Description|
| --- | --- |
| [_NotificationInfo](js-apis-inner-notification-notificationInfo.md) |Notification information delivered to the [onReceiveMessage](js-apis-notificationSubscriberExtensionAbility.md#onreceivemessage) callback of ExtensionAbility for notification subscriptions.|

## SubscribeType

Describes the type that enables notification extension subscription.

**System capability**: SystemCapability.Notification.Notification

| Name                | Value      | Description      |
| -------------------- | -------- | ---------- |
| BLUETOOTH          | 0 | Bluetooth.|

## BundleOption

type BundleOption = _BundleOption

Describes the bundle information of an application.

**System capability:** SystemCapability.Notification.Notification

| Type| Description|
| --- | --- |
| [_BundleOption](js-apis-inner-notification-notificationCommonDef.md#bundleoption) | Bundle information.|

## GrantedBundleInfo

type GrantedBundleInfo = _GrantedBundleInfo

Describes the bundle information of the authorized application.

**System capability:** SystemCapability.Notification.Notification

| Type| Description|
| --- | --- |
| [_GrantedBundleInfo](js-apis-inner-notification-notificationCommonDef.md#grantedbundleinfo22) | Bundle information of the authorized application.|

## UserGrantSetting

type UserGrantSetting = _UserGrantSetting

Describes the user authorization settings.

**Since**: 26.0.0

**Model restriction**: This API can be used only in the stage model.

**System capability:** SystemCapability.Notification.Notification

| Type| Description|
| --- | --- |
| [_UserGrantSetting](js-apis-inner-notification-notificationCommonDef.md#usergrantsetting) | User authorization settings.|
