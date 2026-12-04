# moveById (System API)

## Modules to Import

```TypeScript
import { window } from '@kit.ArkUI';
```

## moveById

```TypeScript
function moveById(windowId: number, x: number, y: number): Promise<void>
```

Moves the window specified by windowId to the target position. This API uses a promise to return the result.

> **NOTE:** 
> 
> - When the main window is in floating window mode, this API does not take effect or return an error if called in non-[freeform window](../../../windowmanager/window-terminology.md#freeform-window) state.
> 
> - In [freeform window](../../../windowmanager/window-terminology.md#freeform-window) mode,if the title bar of the main window or a child window is moved out of the screen's visible area,the system will automatically snap the window back to ensure the title bar is visible.

**Since:** 26.1.0

**Required permissions:** ohos.permission.CONTROL_DEVICE

**Model restriction:** This API can be used only in the stage model.

<!--Device-window-function moveById(windowId: int, x: int, y: int): Promise<void>--><!--Device-window-function moveById(windowId: int, x: int, y: int): Promise<void>-End-->

**System capability:** SystemCapability.Window.SessionManager

**System API:** This is a system API.

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| windowId | number | Yes | ID of the target window. The value must be a non-negative integer. |
| x | number | Yes | X-coordinate to which the window moves, in px, with the top-left corner of the display used as the origin. A positive value indicates that the window moves to the right, and a negative value indicates that the window moves to the left. The value must be an integer. Non-integer values are rounded down. |
| y | number | Yes | Y-coordinate to which the window moves, in px, with the top-left corner of the display used as the origin. A positive value indicates that the window moves downwards, and a negative value indicates that the window moves upwards. The value must be an integer. Non-integer values are rounded down. |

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
