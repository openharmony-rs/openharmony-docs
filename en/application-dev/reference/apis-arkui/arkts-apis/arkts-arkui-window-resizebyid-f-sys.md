# resizeById (System API)

## Modules to Import

```TypeScript
import { window } from '@kit.ArkUI';
```

## resizeById

```TypeScript
function resizeById(windowId: number, width: number, height: number): Promise<void>
```

Changes the size of the window specified by windowId based on the top-left vertex of the window. This API uses a promise to return the result.

The window width and height set by this API are subject to the restrictions of the following rules:

If the window width or height is less than the minimum width or height limit, then the minimum width or height limit takes effect. However, the system window and global floating window settings are not subject to these minimum width or height restrictions.

If the window width or height is greater than the maximum width or height limit, then the maximum width or height limit takes effect.

> **NOTE:** 
> 
> - In non-[freeform window](../../../windowmanager/window-terminology.md#freeform-window) mode,this API does not work for the main window.

**Since:** 26.1.0

**Required permissions:** ohos.permission.CONTROL_DEVICE

**Model restriction:** This API can be used only in the stage model.

<!--Device-window-function resizeById(windowId: int, width: int, height: int): Promise<void>--><!--Device-window-function resizeById(windowId: int, width: int, height: int): Promise<void>-End-->

**System capability:** SystemCapability.Window.SessionManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| windowId | number | Yes | ID of the target window. The value must be a non-negative integer. |
| width | number | Yes | New width of the window, in px. The value must be an integer. If a floating-point number is passed in, the value is rounded down. A negative value is invalid, and error code 401 is thrown. |
| height | number | Yes | New height of the window, in px. The value must be an integer. If a floating-point number is passed in, the value is rounded down. A negative value is invalid, and error code 401 is thrown. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | Permission verification failed. The application does not have the permission required to call the API. |
| [202](../../errorcode-universal.md#202-permission-verification-failed-for-calling-a-system-api) | Permission verification failed. A non-system application calls a system API. |
| [1300003](../errorcode-window.md#1300003-abnormal-window-manager-service) | This window manager service works abnormally. |
| [1300010](../errorcode-window.md#1300010-unsupported-operation-in-the-current-window-mode) | The operation in the current window status is invalid. Possible cause: The window status is not FLOATING. |
