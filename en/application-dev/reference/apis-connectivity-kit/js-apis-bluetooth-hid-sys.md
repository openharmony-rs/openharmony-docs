# @ohos.bluetooth.hid (Bluetooth HID Module) (System API)

<!--Kit: Connectivity Kit-->
<!--Subsystem: Communication-->
<!--Owner: @enjoy_sunshine-->
<!--Designer: @tangjia15-->
<!--Tester: @wangfeng517-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=a2cc7f7c1fbcf2a1868db7c5951217995eb49873 translatedAt=2026-11-30T07:42:46.851Z pushedAt=2026-11-30T11:24:40.355Z nl=1 -->

The **hid** module provides methods for accessing Bluetooth [human interface device (HID)](../../connectivity/bluetooth/terminology.md#hid) functions. It allows you to connect to and disconnect from the HIDHost profile, making it suitable for managing connections to human interface devices such as Bluetooth keyboards and mouse devices.

> **NOTE**
>
> The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> This topic describes only the system APIs provided by the module. For details about its public APIs, see [@ohos.bluetooth.hid (Bluetooth HID Module)](js-apis-bluetooth-hid.md).


## Modules to Import

```js
import { hid } from '@kit.ConnectivityKit';
```

## HidHostProfile

The **HidHostProfile** class provides functions such as connecting to and disconnecting from Bluetooth HID devices. It is applicable to scenarios where the system app manages Bluetooth HID devices. Before using the **HidHostProfile** APIs, you need to create an instance of this class by using [createHidHostProfile()](./js-apis-bluetooth-hid.md#hidcreatehidhostprofile).

### connect

connect(deviceId: string): void

Connects to the HidHost service of a device. Use scenarios: When an app needs to connect to HID peripherals such as Bluetooth keyboards, mouse devices, and game handle controls for input interaction, this API is called to initiate an HID connection to the host.

**System API**: This is a system API.

**Required permissions**: ohos.permission.ACCESS_BLUETOOTH and ohos.permission.MANAGE_BLUETOOTH

**System capability**: SystemCapability.Communication.Bluetooth.Core

**Parameters**

| Name   | Type    | Mandatory  | Description     |
| ------ | ------ | ---- | ------- |
| deviceId | string | Yes | Remote device address, for example, **11:22:33:44:55:66**. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Bluetooth Error Codes](errorcode-bluetoothManager.md).

| ID| Error Message|
| -------- | ---------------------------- |
|201 | Permission denied.                 |
|202 | Non-system applications are not allowed to use system APIs. |
|401 | Invalid parameter. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed.                 |
|801 | Capability not supported.          |
|2900001 | Service stopped.                         |
|2900003 | Bluetooth disabled.                 |
|2900004 | Profile not supported.                |
|2900099 | Operation failed.                        |

**Example**

```js
import { BusinessError } from '@kit.BasicServicesKit';
try {
    let hidHostProfile = hid.createHidHostProfile();
    hidHostProfile.connect('11:22:33:44:55:66');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```


### disconnect

disconnect(deviceId: string): void

Disconnects from the HidHost service of a device. Use scenarios: When the HID device is no longer used, another HID device needs to be switched, or the Bluetooth HID connection resources need to be released, call this API to terminate the HID connection to the host.

**System API**: This is a system API.

**Required permissions**: ohos.permission.ACCESS_BLUETOOTH and ohos.permission.MANAGE_BLUETOOTH

**System capability**: SystemCapability.Communication.Bluetooth.Core

**Parameters**

| Name   | Type    | Mandatory  | Description     |
| ------ | ------ | ---- | ------- |
| deviceId | string | Yes | Remote device address, for example, **11:22:33:44:55:66**. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Bluetooth Error Codes](errorcode-bluetoothManager.md).

| ID| Error Message|
| -------- | ---------------------------- |
|201 | Permission denied.                 |
|202 | Non-system applications are not allowed to use system APIs. |
|401 | Invalid parameter. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed.                 |
|801 | Capability not supported.          |
|2900001 | Service stopped.                         |
|2900003 | Bluetooth disabled.                 |
|2900004 | Profile not supported.                |
|2900099 | Operation failed.                        |

**Example**

```js
import { BusinessError } from '@kit.BasicServicesKit';
try {
    let hidHostProfile = hid.createHidHostProfile();
    hidHostProfile.disconnect('11:22:33:44:55:66');
} catch (err) {
    console.error('errCode: ' + (err as BusinessError).code + ', errMessage: ' + (err as BusinessError).message);
}
```