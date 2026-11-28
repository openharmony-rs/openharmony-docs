# @ohos.PiPWindow (PiP Window) (System API)
<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @betafringe007-->
<!--Designer: @taoweihua-->
<!--Tester: @jingbotao-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=494f31a35d1b25179fe202754d9ee44d527d8ab6 translatedAt=2026-11-27T03:40:43.272Z pushedAt=2026-11-27T10:34:14.806Z nl=1 -->

This module provides basic APIs for manipulating Picture-in-Picture (PiP). For example, you can use the APIs to check whether the PiP feature is supported and create a PiP controller to start or stop a PiP window. In this way, users can continue watching videos in a small window while performing other operations, improving multitasking efficiency. This module is mainly used to display content in a small window (PiP) mode in video playback, video calls, video conferences, or in-vehicle video.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - Before <!--RP2-->OpenHarmony 6.0<!--RP2End-->, the PiP feature is supported on phones and tablets and unavailable on other devices. Since <!--RP2-->OpenHarmony 6.0<!--RP2End-->, the PiP feature is supported on phones, PCs/2-in-1 devices, and tablets and unavailable on other devices. Since OpenHarmony 7.0.0, the PiP feature is supported on phones, PCs/2-in-1 devices, tablets, and cars and unavailable on other devices.
>
> - For the system capability SystemCapability.Window.SessionManager, use [canIUse()](../common/js-apis-syscap.md#caniuse) to check whether the current device supports this system capability and the corresponding APIs.
>
> - This topic describes only the system APIs provided by this module. For details about its public APIs, see [@ohos.PiPWindow (PiP Window)](js-apis-pipWindow.md).

## Modules to Import

```ts
import { PiPWindow } from '@kit.ArkUI';
```


## PiPTemplateType

Enumerates the PiP template types.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

| Name           | Value  | Description                                  |
|---------------|-----|--------------------------------------|
| VIDEO_DRIVE   | 4   | In-vehicle video template, which is loaded when a PiP window is started on cars.<br>**Since:** 26.0.0<br>**Atomic service API:** This API can be used in atomic services since API version 26.0.0.<br> **Device behavior differences:** This template type can be properly called on cars. If it is called on other device types, error code 401 is returned.|

## PiPController

Implements a PiP controller that starts, stops, or updates a PiP window and registers callbacks.

In the following API examples, you need to call [PiPWindow.create()](js-apis-pipWindow.md#pipwindowcreate) to obtain a PiPController instance and then call the corresponding APIs through this instance.

**System capability**: SystemCapability.Window.SessionManager

### isPiPSupported<sup>18+</sup>

isPiPSupported(): boolean

Checks whether the current device supports the PiP feature. Before starting the PiP window, you are advised to call this API to check whether the device supports the PiP feature. This prevents functionality exceptions caused by calling PiP-related APIs on devices that do not support the PiP feature.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Return value**

| Type     | Description                                 |
|----------|-------------------------------------|
| boolean  | Whether the current device supports the PiP feature. **true** if supported, **false** otherwise.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Window Error Codes](errorcode-window.md).

| ID| Error Message                                   |
|-------|---------------------------------------------|
| 202   | Not System App. Interface caller is not a system app. |
| 1300014    | PiP internal error.                                    |

**Example**

```ts
try {
  if (!this.pipController) {
    return;
  }
  // Obtain pipController using PiPWindow.create().
  // Check whether the current device supports the PiP feature.
  let isSupported: boolean = this.pipController!.isPiPSupported();
  console.info('isPiPSupported: ' + isSupported);
} catch (exception) {
  console.error(`Failed to check if pip is supported. Code: ${exception.code}, message: ${exception.message}`);
}
```