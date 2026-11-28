# @ohos.display (Display) (System API)
<!--Kit: ArkUI-->
<!--Subsystem: Window-->
<!--Owner: @oh_wangxk-->
<!--Designer: @wulong158-->
<!--Tester: @LiTongguan2026-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=494f31a35d1b25179fe202754d9ee44d527d8ab6 translatedAt=2026-11-27T03:33:04.730Z pushedAt=2026-11-27T07:49:21.901Z nl=1 -->

The **Display** module provides APIs for managing displays, such as obtaining information about the default display, obtaining information about all displays, and listening for the addition and removal of displays.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 7. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only system APIs provided by the module. For details about its public APIs, see [@ohos.display (Display)](js-apis-display.md).

## Modules to Import

```ts
import { display } from '@kit.ArkUI';
```

## display.hasPrivateWindow<sup>9+</sup>

hasPrivateWindow(displayId: number): boolean

Queries whether there is a visible privacy window on the specified display object. The window privacy mode can be set through the [setWindowPrivacyMode()](arkts-apis-window-Window.md#setwindowprivacymode9) API. The content of a privacy window cannot be captured or recorded.

**System API**: This is a system API.

**System capability**: SystemCapability.WindowManager.WindowManager.Core

**Parameters**

| Name| Type                     | Mandatory| Description      |
| ------ | ------------------------- | ---- |----------|
| displayId    | number                    | Yes  | Display ID, which must be a non-negative integer.|

**Return value**

| Type                            | Description                                                                   |
| -------------------------------- |-----------------------------------------------------------------------|
|boolean | Whether there is a visible privacy window on the display. **true** if yes, **false** otherwise.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | -------------------------------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { display } from '@kit.ArkUI';

let displayClass: display.Display | null = null;
try {
  // Obtain the default Display object.
  displayClass = display.getDefaultDisplaySync();

  let hasPrivateWindow: boolean = false;
  try {
    // Check whether there is a privacy window on the default display.
    hasPrivateWindow = display.hasPrivateWindow(displayClass.id);
  } catch (exception) {
    console.error(`Failed to check has privateWindow or not. Code: ${exception.code}, message: ${exception.message}`);
  }
  if (hasPrivateWindow) {
    console.info('There has privateWindow.');
  } else if (!hasPrivateWindow) {
    console.info('There has no privateWindow.');
  }
} catch (exception) {
  console.error(`Failed to obtain the default display object. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.on('privateModeChange')<sup>10+</sup>

on(type: 'privateModeChange', callback: Callback&lt;boolean&gt;): void

Subscribes to privacy mode changes of this display. When there is a privacy window in the foreground of the display, the display is in privacy mode, and the content in the privacy window cannot be captured or recorded.

**System API**: This is a system API.

**System capability**: SystemCapability.WindowManager.WindowManager.Core

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| type     | string                                   | Yes  | Event type. The value is fixed at **'privateModeChange'**, indicating that the privacy mode of the display is changed.|
| callback | Callback&lt;boolean&gt; | Yes | Callback invoked when the display privacy mode changes. The value **true** indicates that the display changes from the non-privacy mode to privacy mode, and **false** indicates that the display changes from the privacy mode to non-privacy mode. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |

**Example**

```ts
import { Callback } from '@kit.BasicServicesKit';

let callback: Callback<boolean> = (data: boolean) => {
  console.info(`Listening enabled. Data: ${data}`);
};
try {
  // Register the callback for listening to privacy mode changes.
  display.on('privateModeChange', callback);
} catch (exception) {
  console.error(`Failed to register callback. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.off('privateModeChange')<sup>10+</sup>

off(type: 'privateModeChange', callback?: Callback&lt;boolean&gt;): void

Unsubscribes from privacy mode changes of this display.

**System API**: This is a system API.

**System capability**: SystemCapability.WindowManager.WindowManager.Core

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| type     | string                                   | Yes  | Event type. The value is fixed at **'privateModeChange'**, indicating that the privacy mode of the display is changed.|
| callback | Callback&lt;boolean&gt; | No | Callback to unregister for the privacy mode change event. This parameter indicates whether the display privacy mode changes. The value **true** indicates that the display changes from the non-privacy mode to privacy mode, and **false** indicates that the display changes from the privacy mode to non-privacy mode. If this parameter is not specified, all callbacks registered for the display privacy mode change event are unregistered. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |

**Example**

```ts
try {
  // Unregister the callback for listening to privacy mode changes.
  display.off('privateModeChange');
} catch (exception) {
  console.error(`Failed to unregister callback. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.setFoldDisplayMode<sup>10+</sup>
setFoldDisplayMode(mode: FoldDisplayMode): void

Sets the display mode of the foldable device.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Device behavior differences**: This API can be properly called on devices that support multiple display modes (the return value of [getAllDisplayPhysicalResolution](js-apis-display.md#displaygetalldisplayphysicalresolution12) contains all display modes supported by the device), but does not take effect or returns error code 1400003 on other devices.

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| mode     | [FoldDisplayMode](js-apis-display.md#folddisplaymode10)    | Yes  | Display mode.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { display } from '@kit.ArkUI';

try {
  let mode: display.FoldDisplayMode = display.FoldDisplayMode.FOLD_DISPLAY_MODE_FULL;
  // Set the display mode to full-screen display.
  display.setFoldDisplayMode(mode);
} catch (exception) {
  console.error(`Failed to change the fold display mode. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.setFoldDisplayMode<sup>19+</sup>
setFoldDisplayMode(mode: FoldDisplayMode, reason: string): void

Sets the display mode of the foldable device, with the reason for the change specified.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Device behavior differences**: This API can be properly called on devices that support multiple display modes (the return value of [getAllDisplayPhysicalResolution](js-apis-display.md#displaygetalldisplayphysicalresolution12) contains all display modes supported by the device), but does not take effect or returns error code 1400003 on other devices.

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| mode     | [FoldDisplayMode](js-apis-display.md#folddisplaymode10)    | Yes  | Display mode.|
| reason     | string    | Yes  | Reason for changing the display mode. If this parameter is not set, the default value is an empty string.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { display } from '@kit.ArkUI';

try {
  let mode: display.FoldDisplayMode = display.FoldDisplayMode.FOLD_DISPLAY_MODE_MAIN;
  // Set the display mode to main screen display and specify the reason as "backSelfie".
  display.setFoldDisplayMode(mode, 'backSelfie');
} catch (exception) {
  console.error(`Failed to change the fold display mode. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.setFoldStatusLocked<sup>11+</sup>
setFoldStatusLocked(locked: boolean): void

Sets whether the current fold status of a foldable device is locked.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Device behavior differences:** This API can be called properly on a foldable device, but it does not take effect or report an error on other devices.

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| locked     | boolean    | Yes  | Whether to lock the current fold status of the foldable device. **true** to lock, **false** otherwise.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { display } from '@kit.ArkUI';

try {
  let locked: boolean = false;
  // Set the fold status to not locked.
  display.setFoldStatusLocked(locked);
} catch (exception) {
  console.error(`Failed to change the fold status locked mode. Code: ${exception.code}, message: ${exception.message}`);
}
```

## display.addVirtualScreenBlocklist<sup>18+</sup>
addVirtualScreenBlocklist(windowIds: Array\<number>): Promise\<void>

Adds windows to the list of windows that are not allowed to be displayed during casting. This API takes effect only for the main window of an application or system windows. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| windowIds     | Array\<number>    | Yes   | Window ID list. It does not take effect when a child window ID is passed in. The window ID is an integer greater than 0. It is recommended to use the [getWindowProperties()](arkts-apis-window-Window.md#getwindowproperties9) API to obtain the window ID.|

**Return value**

| Type| Description|
| ------------------- | ------------------------ |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801     | Capability not supported. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { UIAbility } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { display, window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  // ...
  onWindowStageCreate(windowStage: window.WindowStage) {
    // ...
    let windowId = windowStage.getMainWindowSync().getWindowProperties().id; // Obtain the window IDs.
    let windowIds = [windowId];

    // Add windows to the list of windows that are not allowed to be displayed during casting.
    let promise = display.addVirtualScreenBlocklist(windowIds);
    promise.then(() => {
      console.info('Succeeded in adding virtual screen blocklist.');
    }).catch((err: BusinessError) => {
      console.error(`Failed to add virtual screen blocklist. Code: ${err.code}, message: ${err.message}`);
    });
  }
}
```

## display.removeVirtualScreenBlocklist<sup>18+</sup>
removeVirtualScreenBlocklist(windowIds: Array\<number>): Promise\<void>

Removes windows from the list of windows that are not allowed to be displayed during casting. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Parameters**

| Name  | Type                                      | Mandatory| Description                                                   |
| -------- |------------------------------------------| ---- | ------------------------------------------------------- |
| windowIds     | Array\<number>    | Yes   | Window ID list. It does not take effect when a child window ID is passed in. The window ID is an integer greater than 0. It is recommended to use the [getWindowProperties()](arkts-apis-window-Window.md#getwindowproperties9) API to obtain the window ID.|

**Return value**

| Type| Description|
| ------------------- | ------------------------ |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 401     | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801     | Capability not supported. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { UIAbility } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { display, window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  // ...
  onWindowStageCreate(windowStage: window.WindowStage) {
    // ...
    let windowId = windowStage.getMainWindowSync().getWindowProperties().id; // Obtain the window IDs.
    let windowIds = [windowId];

    // Add windows to the list of windows that are not allowed to be displayed during casting.
    let promise = display.addVirtualScreenBlocklist(windowIds);
    promise.then(() => {
      console.info('Succeeded in adding virtual screen blocklist.');
      // Remove the window from the screen casting blocklist.
      promise = display.removeVirtualScreenBlocklist(windowIds);
      promise.then(() => {
        console.info('Succeeded in removing virtual screen blocklist.');
      }).catch((err: BusinessError) => {
        console.error(`Failed to remove virtual screen blocklist. Code: ${err.code}, message: ${err.message}`);
      });
    }).catch((err: BusinessError) => {
      console.error(`Failed to add virtual screen blocklist. Code: ${err.code}, message: ${err.message}`);
    });
  }
}
```

## display.addVirtualScreenSurface

addVirtualScreenSurface(screenId: number, surfaceId: string, surfaceRegion?: Rect): Promise&lt;void&gt;

Adds a surface for a virtual screen. This API uses a promise to return the result.

**Since:** 26.0.0

**System API:** This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name   | Type  | Mandatory| Description         |
| --------- | ------ | ---- | ------------- |
| screenId  | number | Yes  | Virtual screen ID, which must be the same as the ID of the created virtual screen, that is, the value returned when the corresponding virtual screen is successfully created using the [createVirtualScreen()](js-apis-display.md#displaycreatevirtualscreen16) API. The value of this parameter must be an integer.|
| surfaceId | string | Mandatory | Surface ID bound to the virtual screen, which is specified by the user and corresponds to an actually existing surface. It can be obtained through [getXComponentSurfaceId](../apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9). The maximum length of this parameter is 4,096 bytes. If the length exceeds the maximum, the first 4,096 bytes are used. |
| surfaceRegion | [Rect](js-apis-display.md#rect9) | No  | Rectangle area on the surface that displays the virtual screen. If the virtual screen has not been bound to a surface using [setVirtualScreenSurface()](js-apis-display.md#displaysetvirtualscreensurface16) or [addVirtualScreenSurface()](#displayaddvirtualscreensurface), the value of **surfaceRegion** is invalid and the virtual screen is displayed in full screen by default. In mirror mode, if the value of **surfaceRegion** is invalid, the virtual screen is displayed in full screen by default. In independent mode, the value of **surfaceRegion** is valid. The left vertex of the virtual screen is used as the origin. When the area specified by **surfaceRegion** does not overlap with the virtual screen, error code 1400004 is returned.|

**Return value**

| Type               | Description                   |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message |
| ------- | ----------------------- |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. |
| 1400001  | Invalid display or screen. |
| 1400003  | This display manager service works abnormally. |
| 1400004  | Parameter error. Possible cause: 1. Invalid parameter range. |

**Example**

```ts
// Index.ets
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  xComponentController: XComponentController = new XComponentController();

  addVirtualScreenSurface = () => {
    // Obtain the virtual screen ID from the return value of createVirtualScreen().
    let screenId: number = 1;
    let surfaceId = this.xComponentController.getXComponentSurfaceId();
    display.addVirtualScreenSurface(screenId, surfaceId).then(() => {
      console.info('Succeeded in adding surface for the virtual screen.');
    }).catch((err: BusinessError) => {
      console.error(`Failed to add surface for the virtual screen. Code: ${err.code}, message: ${err.message}`);
    });
  };
  build() {
    RelativeContainer() {
      XComponent({
        type: XComponentType.SURFACE,
        controller: this.xComponentController
      })
      Button('addSurface')
        .onClick((event: ClickEvent) => {
          this.addVirtualScreenSurface();
      }).width('100%')
      .height(20)
    }
    .width('100%')
    .height('100%')
  }
}
```

## display.removeVirtualScreenSurface

removeVirtualScreenSurface(screenId: number, surfaceId: string): Promise&lt;void&gt;

Removes the surface bound to a virtual screen. This API uses a promise to return the result.

**Since:** 26.0.0

**System API:** This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Model restriction:** This API can be used only in the stage model.

**Parameters**

| Name   | Type  | Mandatory| Description         |
| --------- | ------ | ---- | ------------- |
| screenId  | number | Yes  | Virtual screen ID, which must be the same as the ID of the created virtual screen, that is, the value returned when the corresponding virtual screen is successfully created using the [createVirtualScreen()](js-apis-display.md#displaycreatevirtualscreen16) API. The value of this parameter must be an integer.|
| surfaceId | string | Yes | Surface ID bound to the virtual screen, specified by the user and corresponding to an actually existing surface. It can be obtained through [getXComponentSurfaceId](../apis-arkui/arkui-ts/ts-basic-components-xcomponent.md#getxcomponentsurfaceid9). The maximum length of this parameter is 4,096 bytes. If the length exceeds the maximum, only the first 4,096 bytes are used. |

**Return value**

| Type               | Description                   |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202      | Permission verification failed. A non-system application calls a system API. |
| 801      | Capability not supported. |
| 1400001  | Invalid display or screen. |
| 1400003  | This display manager service works abnormally. |
| 1400004  | Parameter error. Possible cause: 1. Invalid parameter range. |

**Example**

```ts
// Index.ets
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  xComponentController: XComponentController = new XComponentController();

  removeVirtualScreenSurface = () => {
    // Obtain the virtual screen ID from the return value of createVirtualScreen().
    let screenId: number = 1;
    let surfaceId = this.xComponentController.getXComponentSurfaceId();
    display.removeVirtualScreenSurface(screenId, surfaceId).then(() => {
      console.info('Succeeded in removing surface for the virtual screen.');
    }).catch((err: BusinessError) => {
      console.error(`Failed to remove surface for the virtual screen. Code: ${err.code}, message: ${err.message}`);
    });
  };
  build() {
    RelativeContainer() {
      XComponent({
        type: XComponentType.SURFACE,
        controller: this.xComponentController
      })
      Button('removeSurface')
        .onClick((event: ClickEvent) => {
          this.removeVirtualScreenSurface();
      }).width('100%')
      .height(20)
    }
    .width('100%')
    .height('100%')
  }
}
```

## Display
Implements a Display instance, with properties and APIs defined.

Before calling any API in Display, you must use [getAllDisplays()](js-apis-display.md#displaygetalldisplays9) or [getDefaultDisplaySync()](js-apis-display.md#displaygetdefaultdisplaysync9) to obtain a Display instance.

### hasImmersiveWindow<sup>11+</sup>
hasImmersiveWindow(callback: AsyncCallback&lt;boolean&gt;): void

Checks whether this display contains an immersive window. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Parameters**

| Name     | Type                       | Mandatory| Description                                                        |
| ----------- | --------------------------- | ---- | ------------------------------------------------------------ |
| callback    | AsyncCallback&lt;boolean&gt;   | Yes  | Callback used to return the result. **true** if the display contains an immersive window, **false** otherwise.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 801     | Capability not supported. |
| 1400001 | Invalid display or screen. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { display } from '@kit.ArkUI';

let displayClass: display.Display | null = null;
// Obtain the default Display object.
displayClass = display.getDefaultDisplaySync();
// Check whether an immersive window is included.
displayClass.hasImmersiveWindow((err: BusinessError, data: boolean) => {
  const errCode: number = err.code;
  if (errCode) {
    console.error(`Failed to check whether there is immersive window. Code: ${err.code}, message: ${err.message}`);
    return;
  }
  console.info(`Succeeded in checking whether there is immersive window. data: ${data}`);
});
```
### hasImmersiveWindow<sup>11+</sup>
hasImmersiveWindow(): Promise&lt;boolean&gt;

Checks whether this display contains an immersive window. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability**: SystemCapability.Window.SessionManager

**Return value**

| Type               | Description                     |
| ------------------- | ------------------------- |
| Promise&lt;boolean&gt; | Promise used to return the result. **true** if the display contains an immersive window, **false** otherwise.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Display Error Codes](errorcode-display.md).

| ID| Error Message|
| ------- | ----------------------- |
| 202     | Permission verification failed. A non-system application calls a system API. |
| 801     | Capability not supported. |
| 1400001 | Invalid display or screen. |
| 1400003 | This display manager service works abnormally. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { display } from '@kit.ArkUI';

let displayClass: display.Display | null = null;
// Obtain the default Display object.
displayClass = display.getDefaultDisplaySync();
// Check whether an immersive window is included.
let promise = displayClass.hasImmersiveWindow();
promise.then((data) => {
  console.info(`Succeeded in checking whether there is immersive window. data: ${data}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to check whether there is immersive window. Code: ${err.code}, message: ${err.message}`);
});
```
