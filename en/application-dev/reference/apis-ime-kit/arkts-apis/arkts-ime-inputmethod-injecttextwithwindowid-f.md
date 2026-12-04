# injectTextWithWindowId

## Modules to Import

```TypeScript
import { inputMethod } from '@kit.IMEKit';
```

## injectTextWithWindowId

```TypeScript
function injectTextWithWindowId(windowId: number, text: string): Promise<void>
```

Inject text into the current focus edit box of the foreground application to which the specified window belongs. use Promise asynchronous callbacks. <br> <br>  
> **NOTE:** <br>
> <br>
> The interface is supported only by PCs; <br>
> <br>
> If the application process where the target window is located has multiple windows, the injection can still be successful if the target window is the focus window and the application has been bound to the input method.

**Since:** 26.1.0

**Required permissions:** ohos.permission.OPERATE_TEXT_ACROSS_APPLICATION or ohos.permission.CONTROL_DEVICE

**Model restriction:** This API can be used only in the stage model.

<!--Device-inputMethod-function injectTextWithWindowId(windowId: int, text: string): Promise<void>--><!--Device-inputMethod-function injectTextWithWindowId(windowId: int, text: string): Promise<void>-End-->

**System capability:** SystemCapability.MiscServices.InputMethodFramework

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| windowId | number | Yes | ID of the target window to which text is injected.the value is an integer greater than or equal to 0. <br>When the window ID is invalid, error code 401 is returned. <br>If the window ID is valid but the window does not exist, the error code 12800030 is returned. <br>If the window ID is valid and exists but the application process has multiple window, the error code 12800031 is returned. |
| text | string | Yes | The text to inject. After UTF-8 encoding the length ranges from 0 to 512 bytes. |

**Return value:**

| Type | Description |
| --- | --- |
| Promise&lt;void&gt; | Promise object. No result is returned. |

**Error codes:**

| Error Code ID | Error Message |
| --- | --- |
| [201](../../errorcode-universal.md#201-permission-denied) | permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api-not-supported) | Capability not supported. Possible causes: <br>1.The hardware does not support the capability. <br>2.The chip does not support the capability. <br>3.A dependent service feature is not supported. |
| [12800003](../errorcode-inputmethod-framework.md#12800003-input-method-client-error) | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| [12800008](../errorcode-inputmethod-framework.md#12800008-input-method-manager-service-error) | input method manager service error. Possible cause: a system error, such as null pointer, IPC exception. |
| [12800016](../errorcode-inputmethod-framework.md#12800016-input-method-client-not-in-edit-mode) | input method client is not editable. |
| 12800030 | the specified window does not exist. |
| 12800031 | the specified window does not support this operation. Possible cause: Multiple windows exist in the same application process. |
